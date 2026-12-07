# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: erkamyaman-unslop-anything-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "erkamyaman-unslop-anything-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-07T12:55:41.314Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-erkamyaman-unslop-anything-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [erkamyaman-unslop-anything-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-07T12:55:41.314Z`  
> **Learning ID**: `LEARN-EVO-erkamyaman-unslop-anything-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), G (Architecture Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), F (Design Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence), B (Product Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 58%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from erkamyaman-unslop-anything-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/erkamyaman-unslop-anything-learnings.md`  
> **Source**: github ([https://github.com/erkamyaman/unslop-anything](https://github.com/erkamyaman/unslop-anything))  
> **Source Version**: `88363dd5`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-07T12:55:25.432Z  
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
> **Harvest Timestamp**: 2026-12-07T12:55:25.426Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `erkamyaman/unslop-anything`
- **Description**: Your app looks AI-generated. Vincent Van Gogh noticed. An agent skill that finds and fixes AI-looking UI and UX in mobile apps, web apps, and websites.
- **Primary Language / Ecosystem**: JavaScript
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 3251 stars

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

const ours = (entry) =>
  Array.isArray(entry && entry.hooks) && entry.hooks.some((h) => typeof h.command === "string" && /unslop-anything/.test(h.command) && /hook\.js/.test(h.command));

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
  const home = os.homedir();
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
      settings = JSON.parse(fs.readFileSync(settingsPath, "utf8"));
    } catch {
      console.error(`${settingsPath} is not valid JSON, so it was left alone. Fix it, then run this again.`);
      return 1;
    }
    if (!settings || typeof settings !== "object" || Array.isArray(settings)) {
      console.error(`${settingsPath} does not hold a settings object, so it was left alone.`);
      return 1;
    }
  }

  const hooks = settings.hooks && typeof settings.hooks === "object" ? settings.hooks : {};
  const list = Array.isArray(hooks.PostToolUse) ? hooks.PostToolUse : [];
  const others = list.filter((entry) => !ours(entry));

  if (remove) {
    if (others.length === list.length) {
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
  const temp = `${settingsPath}.unslop-${process.pid}`;
  fs.writeFileSync(temp, `${JSON.stringify(settings, null, 2)}\n`);
  fs.renameSync(temp, settingsPath);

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

### Core Architecture Module: `skills/unslop-anything/scripts/hook.js`
```
#!/usr/bin/env node
"use strict";

const fs = require("fs");
const path = require("path");

function finish(output) {
  if (output) process.stdout.write(JSON.stringify(output));
  process.exit(0);
}

function inUnslopProject(file) {
  let dir = path.dirname(path.resolve(file));
  for (;;) {
    for (const name of [".unslop-anything", ".unslopovich"]) {
      try {
        if (fs.statSync(path.join(dir, name)).isDirectory()) return true;
      } catch {}
    }
    const up = path.dirname(dir);
    if (up === dir) return false;
    dir = up;
  }
}

function run() {
  let payload;
  try {
    payload = JSON.parse(fs.readFileSync(0, "utf8"));
  } catch {
    return finish();
  }
  const file = payload && payload.tool_input && payload.tool_input.file_path;
  if (typeof file !== "string" || !file) return finish();
  const { scan, stackForFile } = require("./detect.js");
  if (!stackForFile(file) || !fs.existsSync(file)) return finish();
  if (!process.argv.includes("--always") && !inUnslopProject(file)) return finish();
  let findings;
  try {
    findings = scan([file]).findings;
  } catch {
    return finish();
  }
  if (!findings.length) return finish();
  const name = path.basename(file);
  const shown = findings.slice(0, 10).map((f) => `- line ${f.line}, ${f.rule} (${f.severity}): ${f.message} Fix: ${f.fix}`);
  const more = findings.length > 10 ? `\n(${findings.length - 10} more: run the detector on the file to see them.)` : "";
  const context = `unslop-anything checked ${name} after the edit: ${findings.length} finding${findings.length === 1 ? "" : "s"}.\n${shown.join("\n")}${more}\nEach is a lead, not a verdict: confirm it in context, fix it now, or silence a false positive with an unslop-anything-ignore comment naming the rule.`;
  return finish({ hookSpecificOutput: { hookEventName: "PostToolUse", additionalContext: context } });
}

try {
  run();
} catch {
  finish();
}

```

### Core Architecture Module: `cli/install.js`
```
#!/usr/bin/env node
const fs = require("fs");
const os = require("os");
const path = require("path");

const args = process.argv.slice(2);
const root = path.join(__dirname, "..");
const skill = path.join(root, "skills", "unslop-anything");

if (args[0] === "detect") {
  process.exitCode = require(path.join(skill, "scripts", "detect.js")).main(args.slice(1));
  return;
}

if (args[0] === "record") {
  process.exitCode = require(path.join(skill, "scripts", "record.js")).main(args.slice(1));
  return;
}

if (args[0] === "hook") {
  process.exitCode = require("./hook.js")(args.slice(1));
  return;
}

if (args.includes("--version") || args.includes("-v")) {
  console.log(require(path.join(root, "package.json")).version);
  return;
}

function homeFolder() {
  const home = os.homedir();
  if (!home || !path.isAbsolute(home)) {
    console.error("Could not find your home folder. Set HOME (USERPROFILE on Windows) to an absolute path.");
    process.exit(1);
  }
  return home;
}

// Where each agent looks for skills. `global` is a folder in your home
// directory, `project` is relative to the project you run the installer in.
// Cursor and OpenCode also read ~/.claude/skills and ~/.agents/skills, so a
// global install for them goes to the shared folder.
const AGENTS = {
  claude: { name: "Claude Code", global: ".claude/skills", project: ".claude/skills", seen: [".claude"], call: "/unslop-anything" },
  codex: { name: "Codex", global: ".agents/skills", project: ".agents/skills", seen: [".codex"], call: "$unslop-anything" },
  cursor: { name: "Cursor", global: ".agents/skills", project: ".cursor/skills", seen: [".cursor"], call: "/unslop-anything" },
  opencode: { name: "OpenCode", global: ".agents/skills", project: ".opencode/skills", seen: [".config/opencode", ".opencode"], call: "/unslop-anything" },
  gemini: { name: "Gemini CLI", global: null, project: ".gemini/skills", seen: [".gemini"], call: "/unslop-anything" },
  copilot: { name: "GitHub Copilot", global: null, project: ".github/skills", seen: [], call: "/unslop-anything" },
};

const usage = `Usage:
  npx unslop-anything                      install for every agent found on this machine
  npx unslop-anything --agent codex,cursor install for these agents (${Object.keys(AGENTS).join(", ")})
  npx unslop-anything --project            install into this project instead of your home folder
  npx unslop-anything --dir <folder>       install into any skills folder
  npx unslop-anything detect [paths...]    scan mobile and web source for slop
  npx unslop-anything record [--check]     record links, fields and handlers before a treatment, then check none went missing
  npx unslop-anything hook [--project]     run the detector after each edit Claude Code makes (--remove takes it out)
  npx unslop-anything --version            print the package version`;

function option(name) {
  const i = args.indexOf(name);
  if (i === -1) return null;
  return args[i + 1];
}

if (args.includes("--help") || args.includes("-h")) {
  console.log(usage);
  return;
}

const withValue = ["--agent", "--dir"];
const known = [...withValue, "--project", "--help", "-h"];
const seen = new Set();
for (let i = 0; i < args.length; i++) {
  if (withValue.includes(args[i])) {
    if (!args[i + 1] || args[i + 1].startsWith("--")) {
      console.error(usage);
      process.exit(1);
    }
    if (seen.has(args[i])) {
      console.error(`${args[i]} was given more than once\n\n${usage}`);
      process.exit(1);
    }
    seen.add(args[i]);
    i++;
  } else if (args[i].startsWith("-") && !known.includes(args[i])) {
    console.error(`Unknown option ${args[i]}\n\n${usage}`);
    process.exit(1);
  } else if (!args[i].startsWith("-")) {
    console.error(`Unknown command ${args[i]}\n\n${usage}`);
    process.exit(1);
  }
}

if (args.includes("--dir") && (args.includes("--agent") || args.includes("--project"))) {
  console.error(`--dir cannot be combined with --agent or --project\n\n${usage}`);
  process.exit(1);
}

function removeOldSkill(base) {
  const old = path.join(base, "unslopovich");
  try {
    const front = /^---\r?\n([\s\S]*?)\r?\n---/.exec(fs.readFileSync(path.join(old, "SKILL.md"), "utf8"));
    if (front && /^name:\s*unslopovich\s*$/m.test(front[1])) {
      fs.rmSync(old, { recursive: true, force: true });
    }
  } catch {}
}

function sameFile(a, b) {
  try {
    const x = fs.statSync(a);
    const y = fs.statSync(b);
    return x.dev === y.dev && x.ino === y.ino;
  } catch {
    return false;
  }
}

function resolveExisting(p) {
  const rest = [];
  for (;;) {
    try {
      return path.join(fs.realpathSync(p), ...rest.slice().reverse());
    } catch {
      const parent = path.dirname(p);
      if (parent === p) return path.join(p, ...rest.slice().reverse());
      rest.push(path.basename(p));
      p = parent;
    }
  }
}

function overlapsSkill(lexicalDest) {
  const dest = resolveExisting(lexicalDest);
  for (let p = dest; ; p = path.dirname(p)) {
    if (sameFile(p, skill)) return true;
    if (path.dirname(p) === p) break;
  }
  for (let p = skill; ; p = path.dirname(p)) {
    if (sameFile(p, dest)) return true;
    if (path.dirname(p) === p) break;
  }
  return false;
}

function swap(stage, dest) {
  const olds = [];
  try {
    for (let attempt = 0; ; attempt++) {
      const old = `${stage}.old${attempt}`;
      try {
        fs.renameSync(dest, old);
        olds.push(old);
      } catch (e) {
        if (e.code !== "ENOENT") throw e;
      }
      try {
        fs.renameSync(stage, dest);
        break;
      } catch (e) {
        if (attempt >= 4 || !["ENOTEMPTY", "EEXIST", "ENOTDIR", "EPERM"].includes(e.code)) throw e;
      }
    }
  } catch (e) {
    for (const old of olds) {
      try {
        fs.renameSync(old, dest);
        break;
      } catch {}
    }
    throw e;
  }
  for (const old of olds) {
    try {
      fs.rmSync(old, { recursive: true, force: true });
    } catch {}
  }
}

function copySkill(base) {
  const dest = path.join(base, "unslop-anything");
  // Installing into the skill's own folder would delete each file before copying it onto itself.
  if (overlapsSkill(dest)) {
    throw new Error(`${dest} is where the skill is installed from, so there is nothing to install.`);
  }
  let found = null;
  try {
    found = fs.lstatSync(dest);
  } catch {}
  if (found && found.isSymbolicLink()) {
    throw new Error(`${dest} is a link, so it was left alone. Remove the link to install a copy there.`);
  }
  if (found && !found.isDirectory()) {
    throw new Error(`${dest} is a file, so it was left alone. Move it to install the skill there.`);
  }
  fs.mkdirSync(base, { recursive: true });
  const stage = path.join(base, `.unslop-anything-${process.pid}-${Math.random().toString(36).slice(2)}`);
  try {
    fs.cpSync(skill, stage, { recursive: true });
    swap(stage, dest);
  } catch (e) {
    fs.rmSync(stage, { recursive: true, force: true });
    throw e;
  }
  removeOldSkill(base);
  return dest;
}

const dir = option("--dir");
if (dir) {
  let dest;
  try {
    dest = copySkill(path.resolve(dir.replace(/^~(?=$|\/)/, homeFolder)));
  } catch (e) {
    console.error(e.message);
    process.exit(1);
  }
  console.log(`Dr. Unslopovich will see you now.\nInstalled to ${dest}\nNext, ask your agent: review my app with unslop-anything`);
  return;
}

const project = args.includes("--project");
const requested = option("--agent");
let agents;
if (requested) {
  agents = requested.split(",").map((a) => a.trim().toLowerCase());
  const unknown = agents.filter((a) => !Object.hasOwn(AGENTS, a));
  if (unknown.length) {
    console.error(`Unknown agent: ${unknown.join(", ")}. Choose from ${Object.keys(AGENTS).join(", ")}.`);
    process.exit(1);
  }
} else {
  agents = Object.keys(AGENTS).filter((a) => AGENTS[a].seen.some((d) => fs.existsSync(path.join(homeFolder(), d))));
  if (!agents.length) agents = ["claude"];
}

const installed = new Map();
const skipped = [];
for (const id of agents) {
  const agent = AGENTS[id];
  const folder = project ? agent.project : agent.global;
  if (!folder) {
    skipped.push(agent.name);
    continue;
  }
  const base = project ? path.resolve(folder) : path.join(homeFolder(), folder);
  if (!installed.has(base)) {
    const entry = { dest: null, error: null, agents: [] };
    try {
      entry.dest = copySkill(base);
    } catch (e) {
      entry.error = e.message;
    }
    installed.set(base, entry);
  }
  installed.get(base).agents.push(agent);
}

const done = [...installed.values()].filter((entry) => entry.dest);
if (done.length) console.log("Dr. Unslopovich will see you now.");
for (const { dest, error, agents: list } of installed.values()) {
  const names = list.map((a) => a.name).join(", ");
  if (error) {
    console.error(`\n${names}\n  not installed: ${error}`);
    continue;
  }
  console.log(`\n${names}\n  installed to ${dest}`);
  for (const a of list) console.log(`  in ${a.name}: ${a.call} review my app`);
}
if (skipped.length) {
  const note = `\n${skipped.join(", ")}: no global skills folder. Run again with --project inside your project.`;
  if (done.length) console.log(note);
  else console.error(note);
}
if (!done.length || done.length < installed.size) process.exitCode = 1;

```

### Core Architecture Module: `research/1-apps.mjs`
```
// Step 1: choose the apps. For each shared category and platform, take the US
// top-free chart and draw apps from three rank bands with a fixed seed.
// Output: data/apps.json

import fs from "node:fs";
import gplay from "google-play-scraper";
import { CATEGORIES, APPS_PER_CATEGORY, RANK_BANDS, CHART_COUNTRY, SEED } from "./config.mjs";
import { dataPath, getJson, rng, shuffle, hash, writeJson, readJson, log, sleep, args, isMain } from "./lib/util.mjs";

// chart: "free" or "paid".
async function appleChart(genre, chart = "free", country = CHART_COUNTRY) {
  const list = chart === "paid" ? "toppaidapplications" : "topfreeapplications";
  const url = `https://itunes.apple.com/${country}/rss/${list}/limit=200/genre=${genre}/json`;
  const feed = await getJson(url);
  return (feed?.feed?.entry || []).map((e, i) => ({
    id: e.id.attributes["im:id"],
    name: e["im:name"].label,
    developer: e["im:artist"]?.label ?? null,
    rank: i + 1,
  }));
}

async function playChart(category) {
  for (let attempt = 0; attempt < 4; attempt++) {
    try {
      const list = await gplay.list({ collection: gplay.collection.TOP_FREE, category, num: 200, country: CHART_COUNTRY, lang: "en" });
      return list.map((a, i) => ({ id: a.appId, name: a.title, developer: a.developer ?? null, rank: i + 1 }));
    } catch (err) {
      log(`play chart ${category} failed (${err.message}), retrying`);
      await sleep(2000 * 2 ** attempt);
    }
  }
  throw new Error(`play chart ${category} failed`);
}

// Split a quota across rank bands, then draw at random inside each band,
// skipping apps another category already took.
export function drawFromChart(chart, quota, random, taken = () => false) {
  const counts = RANK_BANDS.map((b) => Math.round(quota * b.share));
  counts[0] += quota - counts.reduce((a, b) => a + b, 0);
  const picked = [];
  RANK_BANDS.forEach((band, i) => {
    const pool = chart.filter((a) => a.rank >= band.from && a.rank <= band.to && !taken(a));
    for (const app of shuffle(pool, random).slice(0, counts[i])) picked.push({ ...app, band: band.name });
  });
  return picked;
}

// Add apps to one store without touching the ones already chosen: a second
// draw from the same charts and rank bands, skipping every app already in.
export function bandOf(rank) {
  return rank <= 10 ? "head" : rank <= 50 ? "middle" : rank <= 100 ? "tail" : "deep";
}

// Usage:
//   node 1-apps.mjs --add apple --per-category 18 [--chart paid]
//   node 1-apps.mjs --add play --all                    every chart app not yet in
//   node 1-apps.mjs --add apple --all --chart-country gb  the same, from another storefront's chart
async function extend(platform, perCategory, chart = "free", { all = false, chartCountry = CHART_COUNTRY } = {}) {
  const file = dataPath("apps.json");
  const current = readJson(file);
  const seen = new Set(current.apps.map((a) => `${a.platform}:${a.id}`));
  // Rounds are numbered per store, past any round drawn and later dropped.
  const used = [
    ...current.apps.filter((a) => a.platform === platform).map((a) => a.round || 1),
    ...(current.rounds || []).filter((r) => r.platform === platform).map((r) => r.round),
  ];
  const round = Math.max(1, ...used) + 1;
  let added = 0;
  for (const [category, stores] of Object.entries(CATEGORIES)) {
    const storeCats = stores[platform];
    const quota = Math.round(perCategory / storeCats.length);
    for (const storeCat of storeCats) {
      const list = platform === "apple" ? await appleChart(storeCat, chart, chartCountry) : await playChart(storeCat);
      const random = rng(SEED ^ hash(`${platform}:${storeCat}:round${round}`));
      const picked = all
        ? shuffle(list.filter((a) => !seen.has(`${platform}:${a.id}`)), random).map((a) => ({ ...a, band: bandOf(a.rank) }))
        : drawFromChart(list, quota, random, (a) => seen.has(`${platform}:${a.id}`));
      for (const app of picked) {
        seen.add(`${platform}:${app.id}`);
        current.apps.push({ platform, category, storeCategory: String(storeCat), chartSize: list.length, round, chart, chartCountry, ...app });
      }
      added += picked.length;
      log(`${platform} ${category}/${storeCat}: took ${picked.length} more`);
    }
  }
  current.rounds = [...(current.rounds || []), { round, platform, perCategory: all ? "all" : perCategory, chart, chartCountry, at: new Date().toISOString() }];
  writeJson(file, current);
  log(`added ${added} ${platform} apps in round ${round}`);
}

export function guardAppsFile(file, force) {
  if (!fs.existsSync(file)) return null;
  if (!force) throw new Error(`${file} already exists; running this step again would replace it and drop the apps added with --add. Pass --force to replace it (a copy is kept).`);
  const backup = `${file}.${new Date().toISOString().replace(/[:.]/g, "-")}.bak`;
  fs.copyFileSync(file, backup);
  return backup;
}

async function main() {
  const opts = args();
  if (opts.add) return extend(opts.add, Number(opts["per-category"]), opts.chart || "free", { all: !!opts.all, chartCountry: opts["chart-country"] || CHART_COUNTRY });
  const backup = guardAppsFile(dataPath("apps.json"), !!opts.force);
  if (backup) log(`kept a copy of the old apps.json at ${backup}`);
  const apps = [];
  const seen = new Set();
  for (const [category, stores] of Object.entries(CATEGORIES)) {
    for (const platform of ["apple", "play"]) {
      const storeCats = stores[platform];
      const quota = Math.round(APPS_PER_CATEGORY / storeCats.length);
      for (const storeCat of storeCats) {
        const chart = platform === "apple" ? await appleChart(storeCat) : await playChart(storeCat);
        const random = rng(SEED ^ hash(`${platform}:${storeCat}`));
        const picked = drawFromChart(chart, quota, random, (a) => seen.has(`${platform}:${a.id}`));
        for (const app of picked) {
          seen.add(`${platform}:${app.id}`);
          apps.push({ platform, category, storeCategory: String(storeCat), chartSize: chart.length, ...app });
        }
        const added = picked.length;
        log(`${platform} ${category}/${storeCat}: chart ${chart.length}, took ${added}`);
      }
    }
  }
  writeJson(dataPath("apps.json"), { collectedAt: new Date().toISOString(), chartCountry: CHART_COUNTRY, seed: SEED, apps });
  const by = (p) => apps.filter((a) => a.platform === p).length;
  log(`apps: ${apps.length} (apple ${by("apple")}, play ${by("play")})`);
}

if (isMain(import.meta.url)) await main();

```

### Core Architecture Module: `research/2-collect-apple.mjs`
```
// Step 2: App Store reviews from Apple's public customer-reviews feed.
// Output: data/raw/apple/<app id>.jsonl.gz and .meta.json, one pair per app.
// Usage: node 2-collect-apple.mjs [--limit N] [--concurrency N] [--stop-at REVIEWS]

import { APPLE_COUNTRIES, APPLE_SORTS, REQUEST_DELAY_MS } from "./config.mjs";
import { collectPlatform } from "./lib/collect.mjs";
import { getJson, args, isMain } from "./lib/util.mjs";

export function parseAppleEntry(e) {
  if (!e?.["im:rating"]) return null;
  return {
    id: `a${e.id.label}`,
    rating: Number(e["im:rating"].label),
    title: e.title?.label ?? "",
    text: e.content?.label ?? "",
    date: e.updated?.label ? new Date(e.updated.label).toISOString() : null,
    version: e["im:version"]?.label ?? null,
    votes: Number(e["im:voteCount"]?.label ?? 0),
  };
}

async function* fetchPass(app, { country, sort }) {
  for (let page = 1; page <= 10; page++) {
    const url = `https://itunes.apple.com/${country}/rss/customerreviews/page=${page}/id=${app.id}/sortby=${sort}/json`;
    const feed = await getJson(url, { minDelay: REQUEST_DELAY_MS });
    const entries = [].concat(feed?.feed?.entry ?? []);
    const reviews = entries.map(parseAppleEntry).filter(Boolean);
    if (!reviews.length) return;
    yield reviews;
    if (reviews.length < 50) return;
  }
}

if (isMain(import.meta.url)) {
  await collectPlatform("apple", { countries: APPLE_COUNTRIES, sorts: APPLE_SORTS, fetchPass, limit: args().limit, concurrency: args().concurrency, stopAt: args()["stop-at"] });
}

```

### Core Architecture Module: `research/3-collect-play.mjs`
```
// Step 3: Google Play reviews through google-play-scraper.
// Output: data/raw/play/<package>.jsonl.gz and .meta.json, one pair per app.
// Usage: node 3-collect-play.mjs [--limit N] [--concurrency N] [--stop-at REVIEWS]

import gplay from "google-play-scraper";
import { PLAY_COUNTRIES, PLAY_SORTS, REQUEST_DELAY_MS } from "./config.mjs";
import { collectPlatform } from "./lib/collect.mjs";
import { sleep, args, isMain } from "./lib/util.mjs";

export function parsePlayReview(r) {
  return {
    id: `p${r.id}`,
    rating: Number(r.score),
    title: r.title ?? "",
    text: r.text ?? "",
    date: r.date ? new Date(r.date).toISOString() : null,
    version: r.version ?? null,
    votes: Number(r.thumbsUp ?? 0),
  };
}

async function page(appId, country, sort, token) {
  for (let attempt = 0; ; attempt++) {
    await sleep(REQUEST_DELAY_MS);
    try {
      return await gplay.reviews({
        appId,
        country,
        lang: "en",
        sort: gplay.sort[sort],
        num: 150,
        paginate: true,
        nextPaginationToken: token,
      });
    } catch (err) {
      if (attempt >= 4 || /not found|404/i.test(err.message)) throw err;
      await sleep(1500 * 2 ** attempt);
    }
  }
}

async function* fetchPass(app, { country, sort }) {
  let token;
  for (let i = 0; i < 20; i++) {
    const res = await page(app.id, country, sort, token);
    const reviews = (res.data || []).map(parsePlayReview);
    if (!reviews.length) return;
    yield reviews;
    token = res.nextPaginationToken;
    if (!token) return;
  }
}

if (isMain(import.meta.url)) {
  await collectPlatform("play", { countries: PLAY_COUNTRIES, sorts: PLAY_SORTS, fetchPass, limit: args().limit, concurrency: args().concurrency, stopAt: args()["stop-at"] });
}

```

### Core Architecture Module: `research/4-sample.mjs`
```
// Step 4: define the population and draw the classification sample.
// Population: collected reviews with MAX_STARS stars or fewer and at least
// MIN_WORDS words, after removing duplicate texts within an app.
// Sample: up to SAMPLE_PER_APP reviews per app, drawn at random. Each sampled
// review carries a weight (the app's population over its sample size) so
// estimates can be made per review as well as per app.
// Reference sample: GOLD_PER_PLATFORM reviews per store, drawn uniformly from
// the store's low-rated population (LOW_STARS or fewer), and
// GOLD_FOUR_STAR_PER_PLATFORM drawn uniformly from its 4-star population, for
// labelling one by one. It measures the rule
// classifier's accuracy and gives a direct estimate of each theme's share.
// Output: data/sample.jsonl.gz, data/population.json, data/gold/sample.jsonl.gz,
//         data/gold/batch-NN.json (what a labeller reads), data/manifest.json

import { MAX_STARS, LOW_STARS, MIN_WORDS, SAMPLE_PER_APP, SEED, GOLD_PER_PLATFORM, GOLD_FOUR_STAR_PER_PLATFORM, GOLD_BATCH } from "./config.mjs";
import fs from "node:fs";
import { dataPath, writeJsonlGz, writeJson, rng, shuffle, hash, reviewKey, log, isMain } from "./lib/util.mjs";
import { corpusApps, corpusRows, corpusFingerprint, stampCorpus } from "./lib/corpus.mjs";

export const words = (s) => (s.match(/[\p{L}\p{N}']+/gu) || []).length;
export const normalize = (s) => s.toLowerCase().replace(/[^\p{L}\p{N}]+/gu, " ").trim();

export function population(rows) {
  const seen = new Set();
  const out = [];
  for (const r of rows) {
    if (!(r.rating >= 1 && r.rating <= MAX_STARS)) continue;
    if (words(r.text) < MIN_WORDS) continue;
    const key = normalize(`${r.title} ${r.text}`);
    if (seen.has(key)) continue;
    seen.add(key);
    out.push(r);
  }
  return out;
}

async function main() {
  const fingerprint = corpusFingerprint();
  const sample = [];
  const perApp = [];
  const totals = { corpus: 0, lowRated: 0, fourStar: 0, population: 0 };
  const everyone = { apple: { low: [], four: [] }, play: { low: [], four: [] } };
  for (const info of corpusApps()) {
    const platform = info.platform;
    const appId = info.id;
    const rows = corpusRows(info);
    if (!rows.length) continue;
    const pop = population(rows);
    for (const r of pop) everyone[platform][r.rating <= LOW_STARS ? "low" : "four"].push({ r, appId, info });
    const take = shuffle(pop.filter((r) => r.rating <= LOW_STARS), rng(SEED ^ hash(`sample:${platform}:${appId}`))).slice(0, SAMPLE_PER_APP);
    const weight = take.length ? pop.filter((r) => r.rating <= LOW_STARS).length / take.length : 0;
    for (const r of take) {
      sample.push({
        key: reviewKey("s", r.id),
        review: { id: r.id, platform, rating: r.rating, title: r.title, text: r.text, date: r.date, country: r.country, sort: r.sort },
        app: appId,
        platform,
        category: info.category,
        band: info.band,
        weight,
      });
    }
    const low = rows.filter((r) => r.rating <= LOW_STARS).length;
    const four = rows.filter((r) => r.rating === 4).length;
    const lowPop = pop.filter((r) => r.rating <= LOW_STARS).length;
    totals.corpus += rows.length;
    totals.lowRated += low;
    totals.fourStar += four;
    totals.population += lowPop;
    perApp.push({ platform, app: appId, category: info.category, band: info.band, corpus: rows.length, lowRated: low, fourStar: four, population: lowPop, fourStarPopulation: pop.length - lowPop, sampled: take.length });
  }
  writeJsonlGz(dataPath("sample.jsonl.gz"), sample);

  const gold = [];
  const draws = [
    ["low", "g", "gold", GOLD_PER_PLATFORM],
    ["four", "f", "gold4", GOLD_FOUR_STAR_PER_PLATFORM],
  ];
  for (const [group, prefix, seedName, size] of draws) for (const platform of ["apple", "play"]) {
    const drawn = shuffle(everyone[platform][group], rng(SEED ^ hash(`${seedName}:${platform}`))).slice(0, size);
    for (const { r, appId, info } of drawn) {
      gold.push({
        key: reviewKey(`${prefix}${platform[0]}`, r.id),
        set: group,
        review: { id: r.id, platform, rating: r.rating, title: r.title, text: r.text, date: r.date, country: r.country, sort: r.sort },
        app: appId,
        platform,
        category: info.category,
        band: info.band,
      });
    }
  }
  // Interleave stores and star groups so every labelling batch holds both.
  const order = shuffle(gold, rng(SEED ^ hash("gold:order")));
  writeJsonlGz(dataPath("gold", "sample.jsonl.gz"), order);
  for (const name of fs.readdirSync(dataPath("gold"))) if (/^batch-\d+\.json$/.test(name)) fs.rmSync(dataPath("gold", name));
  for (let i = 0; i < order.length; i += GOLD_BATCH) {
    const batch = order.slice(i, i + GOLD_BATCH).map((g) => ({ key: g.key, store: g.platform === "apple" ? "App Store" : "Google Play", stars: g.review.rating, title: g.review.title, text: g.review.text }));
    writeJson(dataPath("gold", `batch-${String(i / GOLD_BATCH).padStart(2, "0")}.json`), batch);
  }
  writeJson(dataPath("population.json"), { totals, sampled: sample.length, perApp });
  stampCorpus("sample", fingerprint);
  log(`corpus ${totals.corpus}, low-rated ${totals.lowRated}, 4-star ${totals.fourStar}, low-rated population ${totals.population}, sample ${sample.length}, reference ${gold.length}`);
}

if (isMain(import.meta.url)) await main();

```

### Core Architecture Module: `research/5-classify.mjs`
```
// Step 5: label the sample with Claude through the Message Batches API.
// Usage:
//   node 5-classify.mjs --preview      print one request, spend nothing
//   node 5-classify.mjs --try 5        label 5 reviews right away, to check the setup
//   node 5-classify.mjs                submit, wait, and collect every batch (resumable)
// Output: data/labels.jsonl.gz, data/classify-state.json

import Anthropic from "@anthropic-ai/sdk";
import { EFFORT } from "./config.mjs";
import { requestParams, parseLabel, runBatches, batchCost } from "./lib/claude.mjs";
import { dataPath, readJsonlGz, args, log, isMain } from "./lib/util.mjs";

async function main() {
  const opts = args();
  const sample = readJsonlGz(dataPath("sample.jsonl.gz"));

  if (opts.preview) {
    console.log(JSON.stringify({ custom_id: sample[0].key, params: requestParams(sample[0].review, EFFORT) }, null, 2));
  } else if (opts.try) {
    const client = new Anthropic();
    for (const item of sample.slice(0, Number(opts.try))) {
      const msg = await client.messages.create(requestParams(item.review, EFFORT));
      console.log(item.review.rating, "|", item.review.text.slice(0, 100).replace(/\n/g, " "));
      console.log("   ->", JSON.stringify(parseLabel(msg)), JSON.stringify(msg.usage));
    }
  } else {
    const { labelled, usage, missing } = await runBatches({
      items: sample,
      effort: EFFORT,
      stateFile: dataPath("classify-state.json"),
      outFile: dataPath("labels.jsonl.gz"),
    });
    log(`labelled ${labelled.size} of ${sample.length}, ${missing} missing, about $${batchCost(usage).toFixed(2)} at batch prices`);
  }
}

if (isMain(import.meta.url)) await main();

```

### Core Architecture Module: `research/5-rules.mjs`
```
// Step 5: label every review in the population with the rule classifier.
// Output: data/rules.jsonl.gz (one row per review: store, app, category,
// band, stars, English or not, themes). No text is copied.

import { population } from "./4-sample.mjs";
import { classifyByRules } from "./lib/rules.mjs";
import { dataPath, writeJsonlGz, log, isMain } from "./lib/util.mjs";
import { corpusApps, corpusRows, corpusFingerprint, stampCorpus } from "./lib/corpus.mjs";

async function main() {
  const fingerprint = corpusFingerprint();
  const out = [];
  for (const info of corpusApps()) {
    for (const r of population(corpusRows(info))) {
      const label = classifyByRules(r);
      out.push({ id: r.id, platform: info.platform, app: info.id, category: info.category, band: info.band, stars: r.rating, english: label.english, themes: label.themes });
    }
  }
  writeJsonlGz(dataPath("rules.jsonl.gz"), out);
  stampCorpus("rules", fingerprint);
  log(`labelled ${out.length} reviews by rules (${out.filter((r) => r.english).length} English)`);
}

if (isMain(import.meta.url)) await main();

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

### Incident Patch 1: `2902692d` (2026-12-06)
**Commit Message**: Blank Liquid {% comment %} blocks and {% # %} comments (#832) (#883)

* Blank Liquid {% comment %} blocks and {% # %} comments (#832)

Liquid comments were read as page copy, and an ignore comment written in one
did not silence the next line. Blank both forms in .liquid files, accept them
as comment-only ignore lines, and list the Liquid form in the README.

* Document the Liquid ignore comment in docs/detector.md (#832)

---------

Co-authored-by: Kam <[REDACTED_EMAIL]>

**File**: `docs/detector.md` (modified, +1/-1)
```diff
@@ -18,7 +18,7 @@ On the web it adds clickable divs, removed focus rings, disabled zoom, images wi
 
 It reads the nearest `package.json` to tell a phone app from a website, so hover is a problem in your Expo app and fine on your Next.js site. A plain HTML and CSS site with no `package.json` that names a framework gets every rule, phone-only ones included, until you pass `--platform web`. `--platform web`, `--platform mobile`, or `--platform universal` settles it when it guesses wrong. Use `universal` when the project ships to both phone and web (React Native Web, Expo web). Phone-only rules, such as hover-only, are skipped.
 
-Exit code `2` means findings, so it can gate a pull request. Exit code `1` means an error, a file it could not read, or no supported files to scan. `--fail-on critical|noticeable|minor` (default `minor`) raises the bar: findings below the threshold are still printed, but only findings at or above it fail the scan, so start a CI gate at `--fail-on noticeable` to report minor findings without failing on them. No detector rule is currently rated `critical`; `--fail-on critical` still reports findings but does not fail the scan because of them. Silence one line with `// unslop-anything-ignore <rule-id>` (`<!-- unslop-anything-ignore <rule-id> -->` in XML and HTML, `/* unslop-anything-ignore <rule-id> */` in CSS, `{/* unslop-anything-ignore <rule-id> */}` in JSX, `{# unslop-anything-ignore <rule-id> #}` in Twig and Nunjucks, `{{-- unslop-anything-ignore <rule-id> --}}` in Blade, `{{!-- unslop-anything-ignore <rule-id> --}}` in Handlebars, `<%# unslop-anything-ignore <rule-id> %>` in EJS and ERB). Several ids can follow the marker, separated by commas or spaces. A rule id that does not exist is not checked in a comment, so a typo silences nothing. Or silence a whole rule in `.unslop-anything/config.json`:
+Exit code `2` means findings, so it can gate a pull request. Exit code `1` means an error, a file it could not read, or no supported files to scan. `--fail-on critical|noticeable|minor` (default `minor`) raises the bar: findings below the threshold are still printed, but only findings at or above it fail the scan, so start a CI gate at `--fail-on noticeable` to report minor findings without failing on them. No detector rule is currently rated `critical`; `--fail-on critical` still reports findings but does not fail the scan because of them. Silence one line with `// unslop-anything-ignore <rule-id>` (`<!-- unslop-anything-ignore <rule-id> -->` in XML and HTML, `/* unslop-anything-ignore <rule-id> */` in CSS, `{/* unslop-anything-ignore <rule-id> */}` in JSX, `{# unslop-anything-ignore <rule-id> #}` in Twig and Nunjucks, `{% # unslop-anything-ignore <rule-id> %}` in Liquid, `{{-- unslop-anything-ignore <rule-id> --}}` in Blade, `{{!-- unslop-anything-ignore <rule-id> --}}` in Handlebars, `<%# unslop-anything-ignore <rule-id> %>` in EJS and ERB). Several ids can follow the marker, separated by commas or spaces. A rule id that does not exist is not checked in a comment, so a typo silences nothing. Or silence a whole rule in `.unslop-anything/config.json`:
 
 ```json
 { "ignoreRules": ["status-dot"], "ignorePaths": ["src/legacy/"] }
```

**File**: `skills/unslop-anything/scripts/detect.js` (modified, +30/-2)
```diff
@@ -399,13 +399,37 @@ const TEMPLATE_COMMENTS = [
 
 function blankTemplateComments(text, file) {
   const name = path.basename(file).toLowerCase();
+  if (name.endsWith(".liquid")) return blankLiquidComments(text);
   const entry = TEMPLATE_COMMENTS.find(([suffixes]) => suffixes.some((suffix) => name.endsWith(suffix)));
   if (!entry) return text;
   let out = text;
   for (const [open, close] of entry[1]) out = blankPairs(out, open, close);
   return out;
 }
 
+// Issue #832: Liquid's {% comment %}...{% endcomment %} block and inline {% # ... %} comment, also with
+// whitespace control ({%- comment -%}). Blanked like blankPairs, keeping offsets and newlines.
+function blankLiquidComments(text) {
+  const out = text.split("");
+  const open = /\{%-?\s*(?:(comment)\s*-?%\}|#)/g;
+  const endBlock = /\{%-?\s*endcomment\s*-?%\}/g;
+  for (let m = open.exec(text); m; m = open.exec(text)) {
+    let stop;
+    if (m[1]) {
+      endBlock.lastIndex = open.lastIndex;
+      if (!endBlock.exec(text)) break;
+      stop = endBlock.lastIndex;
+    } else {
+      const end = text.indexOf("%}", open.lastIndex);
+      if (end === -1) break;
+      stop = end + 2;
+    }
+    for (let j = m.index; j < stop; j++) if (out[j] !== "\n") out[j] = " ";
+    open.lastIndex = stop;
+  }
+  return out.join("");
+}
+
 // Blanks every open...close pair, keeping offsets and newlines.
 function blankPairs(text, open, close) {
   const out = text.split("");
@@ -6167,13 +6191,13 @@ function walk(target, opts, out = [], unreadableDirs = []) {
 }
 
 const IGNORE_DIRECTIVE_RE = /(?:unslop-anything|unslopovich)-ignore(?:\s+([A-Za-z](?:[\w-]*\w)?(?:(?:\s*,\s*|\s+)[A-Za-z](?:[\w-]*\w)?)*))?/;
-// Template comment openers too (issue #502): {{--, {{!, {#, <%#.
+// Template comment openers too (issue #502): {{--, {{!, {#, <%#, and Liquid's {% comment %} and {% # (issue #832).
 // A line that is ONLY a comment: the comment must close on the line with
 // only whitespace after it (CodeRabbit #537). Content after the closer
 // (e.g. `{# ... #}<p>x</p>`) means the line is not a standalone comment
 // line and must not silence the next line. `//`, `#` and `*` lines have no
 // closer, so the rest of the line is comment by definition.
-const OWN_COMMENT_ONLY_LINE_RE = /^\s*(?:\/\/.*|\/\*.*\*\/|\{\s*\/\*.*\*\/\s*\}|\{\{--.*--\}\}|\{\{!.*\}\}|\{#.*#\}|<%#.*%>|\*.*|<!--.*-->|#.*)\s*$/;
+const OWN_COMMENT_ONLY_LINE_RE = /^\s*(?:\/\/.*|\/\*.*\*\/|\{\s*\/\*.*\*\/\s*\}|\{\{--.*--\}\}|\{\{!.*\}\}|\{#.*#\}|<%#.*%>|\{%-?\s*comment\s*-?%\}.*\{%-?\s*endcomment\s*-?%\}|\{%-?\s*#.*%\}|\*.*|<!--.*-->|#.*)\s*$/;
 const OPENING_TAG_LINE_RE = /^\s*<([A-Za-z][\w:.-]*)(?=[\s/<>]|$)/;
 
 // True when the text before a directive ends inside a template comment
@@ -6202,6 +6226,10 @@ function lineMatchesIgnoreDirective(lineText, ruleId) {
   if (/^\s*(?:--}}|}})/.test(rest) && (insideTemplateComment(before, "{{!", "}}") || insideTemplateComment(before, "{{!--", "--}}") || insideTemplateComment(before, "{{--", "--}}"))) return true;
   if (/^\s*#\}/.test(rest) && insideTemplateComment(before, "{#", "#}")) return true;
   if (/^\s*%>/.test(rest) && insideTemplateComment(before, "<%#", "%>")) return true;
+  // Liquid (issue #832): {% endcomment %} closes a {% comment %} block, and %} closes an inline {% # comment.
+  const liquidTag = before.slice(before.lastIndexOf("{%"));
+  if (/^\s*\{%-?\s*endcomment\s*-?%\}/.test(rest) && /^\{%-?\s*comment\s*-?%\}/.test(liquidTag)) return true;
+  if (/^\s*-?%\}/.test(rest) && /^\{%-?\s*#/.test(liquidTag) && !liquidTag.includes("%}")) return true;
   return false;
 }
 
```

**File**: `test/detect.test.js` (modified, +18/-0)
```diff
@@ -256,6 +256,9 @@ test("a template ignore comment on its own line silences the next line (issue #5
     ["{{! unslop-anything-ignore oops-error }}", "page.hbs"],
     ["<%# unslop-anything-ignore oops-error %>", "page.ejs"],
     ["<%# unslop-anything-ignore oops-error %>", "page.html.erb"],
+    ["{% comment %} unslop-anything-ignore oops-error {% endcomment %}", "page.liquid"],
+    ["{%- comment -%} unslop-anything-ignore oops-error {%- endcomment -%}", "page.liquid"],
+    ["{% # unslop-anything-ignore oops-error %}", "page.liquid"],
   ];
   for (const [comment, file] of cases) {
     assert.deepStrictEqual(scanSource(`${comment}\n<p>Oops</p>\n`, file, { kind: "web" }), []);
@@ -267,6 +270,8 @@ test("a template ignore comment on its own line silences the next line (issue #5
     ["{{!-- unslop-anything-ignore --}}", "page.hbs"],
     ["{{! unslop-anything-ignore }}", "page.hbs"],
     ["<%# unslop-anything-ignore %>", "page.ejs"],
+    ["{% comment %} unslop-anything-ignore {% endcomment %}", "page.liquid"],
+    ["{% # unslop-anything-ignore %}", "page.liquid"],
   ];
   for (const [comment, file] of bare) {
     assert.deepStrictEqual(scanSource(`${comment}\n<p>Oops</p>\n`, file, { kind: "web" }), []);
@@ -276,6 +281,11 @@ test("a template ignore comment on its own line silences the next line (issue #5
     scanSource("{# unslop-anything-ignore img-no-alt #}\n<p>Oops</p>\n", "page.twig", { kind: "web" }).map((f) => `${f.rule}:${f.line}`),
     ["oops-error:2"],
   );
+  // A Liquid comment followed by markup on the same line is not a comment-only line.
+  assert.deepStrictEqual(
+    scanSource("{% # unslop-anything-ignore oops-error %}<p>safe</p>\n<p>Oops</p>\n", "page.liquid", { kind: "web" }).map((f) => `${f.rule}:${f.line}`),
+    ["oops-error:2"],
+  );
 });
 
 test("an ignore comment sharing its line with code does not silence the next line (CodeRabbit #537)", () => {
@@ -2643,13 +2653,21 @@ test("template comments are blanked like HTML comments (issue #472)", () => {
     ["page.handlebars", "{{! <p>Oops! Something went wrong</p> }}"],
     ["page.ejs", "<%# <p>Oops! Something went wrong</p> %>"],
     ["page.html.erb", "<%# <p>Oops! Something went wrong</p> %>"],
+    ["page.liquid", "{% comment %}\n<p>Oops! Something went wrong</p>\n{% endcomment %}"],
+    ["page.liquid", "{%- comment -%} <p>Oops! Something went wrong</p> {%- endcomment -%}"],
+    ["page.liquid", "{% # <p>Oops! Something went wrong</p> %}"],
+    ["page.liquid", "{%# <p>Oops! Something went wrong</p> -%}"],
   ];
   for (const [file, comment] of cases) {
     const quiet = scanSource(`${comment}\n<p>Saved.</p>\n`, file).filter((f) => f.rule === "oops-error");
     assert.deepStrictEqual(quiet, [], file);
     const loud = scanSource(`${comment}\n<p>Oops! Something went wrong</p>\n`, file).filter((f) => f.rule === "oops-error");
     assert.deepStrictEqual(loud.map((f) => f.line), [comment.split("\n").length + 1], file);
   }
+  // Other Liquid tags are not comments, and an unclosed comment blanks nothing.
+  const liquid = (src) => scanSource(src, "page.liquid").filter((f) => f.rule === "oops-error").map((f) => f.line);
+  assert.deepStrictEqual(liquid("{% if error %}\n<p>Oops! Something went wrong</p>\n{% endif %}\n"), [2]);
+  assert.deepStrictEqual(liquid("{% comment %}\n<p>Oops! Something went wrong</p>\n"), [2]);
 });
 
 test("a directory scan reads server-rendered templates and skips bare .php", () => {
```

---

### Incident Patch 2: `83fa06a2` (2026-12-06)
**Commit Message**: fix(detect): read a CommonJS Lucide import and the rest of the stock set (#931)

Two gaps in default-lucide:

- The import was read only in its bare form, so a CommonJS or transpiled
  file writes the same three icons as
  const { Zap, Rocket, Shield } = require("lucide-react"); and passed
  clean.
- Flame, Gauge, Blocks, Boxes, Component and Puzzle draw the same feature
  grid as Zap, Rocket and Shield, and neither the import nor the Iconify
  string form read them.

Both are read now. Two icons stay quiet, since the tell is a grid of three,
and another package is not Lucide.

Co-authored-by: XiaoBinGan <[REDACTED_EMAIL]>
Co-authored-by: Kam <[REDACTED_EMAIL]>

**File**: `skills/unslop-anything/scripts/detect.js` (modified, +7/-2)
```diff
@@ -3530,11 +3530,16 @@ const rules = [
       // Nuxt UI and Iconify name the same icons as strings: "i-lucide-zap", "lucide:shield-check" (#653).
       const iconify = /^(?:i-lucide-|lucide:)(zap|rocket|shield|shield-check|trending-up|target|award|layers|cpu)$/;
       const feature = /^(?:Lucide)?(Zap|Rocket|Shield|ShieldCheck|TrendingUp|Target|Award|Layers|Cpu)(?:Icon)?$/;
-      const re = /\bimport\s+(?:type\s+)?(?:[\w$]+\s*,\s*)?\{([^}]*)\}\s*from\s*["'](?:lucide-(?:react|react-native|vue-next|svelte|angular|preact|solid)|@lucide\/(?:vue|svelte|astro))["']/;
+      // The same names come in through require() in a CommonJS or transpiled file.
+      const iconPkg = "(?:lucide-(?:react|react-native|vue-next|svelte|angular|preact|solid)|@lucide\\/(?:vue|svelte|astro))";
+      const re = new RegExp(
+        `\\bimport\\s+(?:type\\s+)?(?:[\\w$]+\\s*,\\s*)?\\{([^}]*)\\}\\s*from\\s*["']${iconPkg}["']` +
+        `|\\b(?:const|let|var)\\s+\\{([^}]*)\\}\\s*=\\s*require\\s*\\(\\s*["']${iconPkg}["']\\s*\\)`,
+      );
       const names = new Set();
       let first = -1;
       for (const m of matches(re, code)) {
-        for (const specifier of m[1].split(",")) {
+        for (const specifier of (m[1] ?? m[2]).split(",")) {
           const name = /^\s*(?:type\s+)?([\w$]+)/.exec(specifier)?.[1];
           const base = name && feature.exec(name)?.[1];
           if (base) {
```

**File**: `test/detect.test.js` (modified, +8/-0)
```diff
@@ -8366,6 +8366,14 @@ test("default-lucide flags three stock feature icons once, on the import line",
   assert.deepStrictEqual(rulesFor('import { Users, Lock, Globe, Bell, Star, Heart, CheckCircle } from "lucide-react";\n'), []);
 });
 
+test("default-lucide reads a CommonJS require of three stock feature icons", () => {
+  const rulesFor = (src) => scanSource(src, "a.tsx").map((f) => f.rule);
+  assert.deepStrictEqual(rulesFor('const { Zap, Rocket, Shield } = require("lucide-react");\n<Zap /><Rocket /><Shield />\n'), ["default-lucide"]);
+  // Two icons are not a grid, and another package is not Lucide.
+  assert.deepStrictEqual(rulesFor('const { Zap, Rocket } = require("lucide-react");\n<Zap /><Rocket />\n'), []);
+  assert.deepStrictEqual(rulesFor('const { Zap, Rocket, Shield } = require("some-icons");\n<Zap /><Rocket /><Shield />\n'), []);
+});
+
 test("default-lucide counts Lucide icons named as Iconify strings (issue #653)", () => {
   const lucideLines = (src, file = "Features.vue") => scanSource(src, file, { kind: "web" }).filter((f) => f.rule === "default-lucide").map((f) => f.line);
   const nuxt = '<script setup>\nconst features = [\n  { icon: "i-lucide-zap", title: "Fast" },\n  { icon: "i-lucide-rocket", title: "Launch" },\n  { icon: "i-lucide-shield-check", title: "Secure" },\n];\n</script>\n';
```

---

### Incident Patch 3: `d90ed2ac` (2026-12-06)
**Commit Message**: fix(detect): read click handlers on inline text and card components in clickable-div (#929)

clickable-div's tag list has div, span, article, section, the headings, p,
the table cells and a few others, but no inline text element and no card
component. A "Show more" or "Reply" written as <small onClick={...}> or
<strong onClick={...}> is the same unreachable control as a clickable div:
the browser does not focus small, strong, em, b, mark, code, time,
blockquote, abbr, cite, kbd, samp, sub, sup, del or ins. A clickable <Card>
or <Paper> from MUI or Chakra renders a div underneath, with the same
keyboard problem.

All of them are read now. A role with a tabIndex, an anchor, an Alpine
component, a card with no handler and a hyphenated custom element such as
<small-print> stay quiet.

Co-authored-by: XiaoBinGan <[REDACTED_EMAIL]>
Co-authored-by: Kam <[REDACTED_EMAIL]>

**File**: `skills/unslop-anything/scripts/detect.js` (modified, +4/-2)
```diff
@@ -5050,12 +5050,14 @@ const rules = [
       // attribute (`onKeyDown={(e) => ...}`) does not hide the click handler after it.
       // An icon written as <i> (Font Awesome, Bootstrap Icons) or an inline <svg> with a click
       // handler is just as unreachable by keyboard (#358); <input>, <iframe> and <svgIcon> are other tags.
+      // A tiny text link is often an inline <small> or <strong> with the handler on it, which the
+      // browser does not focus either. A clickable <Card> or <Paper> renders a div too.
       const budget = { spent: 0 };
       const quoted = [];
       let quotedIdx = 0;
       // MUI and Chakra layout components (Box, Stack, Flex, Grid, Typography) render a div, p or span (#713).
       // A list or description list (an FAQ as <dt onClick>) is no more reachable than an <li> (#849).
-      for (const m of matches(/<(?:div|span|li|ul|ol|dl|dt|dd|td|th|tr|img|a|article|section|h[1-6]|p|header|footer|figure|i|svg|Box|Stack|Flex|Grid|Typography)(?=[\s/>])/, code)) {
+      for (const m of matches(/<(?:div|span|li|ul|ol|dl|dt|dd|td|th|tr|img|a|article|section|h[1-6]|p|header|footer|figure|small|strong|em|b|i|svg|mark|code|time|blockquote|abbr|cite|kbd|samp|sub|sup|del|ins|Box|Stack|Flex|Grid|Typography|Card|Paper)(?=[\s/>])/, code)) {
         while (quotedIdx < quoted.length && quoted[quotedIdx][1] <= m.index) quotedIdx++;
         if (quotedIdx < quoted.length && m.index >= quoted[quotedIdx][0]) continue;
         if (budget.spent > SCAN_BUDGET) break;
@@ -5091,7 +5093,7 @@ const rules = [
         if (/^<a\b/.test(tag) && /(?:^|[\s{:[])(?:href|routerLink)\]?\s*=/.test(top)) continue;
         // MUI `component` and Chakra `as` pick the element rendered: a button, or an anchor with href, is a real control (#713).
         if (
-          /^<(?:Box|Stack|Flex|Grid|Typography)\b/.test(tag) &&
+          /^<(?:Box|Stack|Flex|Grid|Typography|Card|Paper)\b/.test(tag) &&
           /\s(?:component|as)\s*=/.test(top) &&
           (/\s(?:component|as)\s*=\s*(?:\{\s*)?["'`]button["'`]/.test(tag) ||
             /\s(?:component|as)\s*=\s*\{\s*(?:\w*(?:Button|ButtonBase|Link)|CardActionArea|\w+\.button)\s*\}/.test(tag) ||
```

**File**: `test/detect.test.js` (modified, +47/-0)
```diff
@@ -6769,6 +6769,53 @@ test("clickable-div flags onClick on MUI and Chakra layout components like Box a
   }
 });
 
+test("clickable-div flags click handlers on inline text elements like small and strong", () => {
+  const lines = (src, file = "ReviewCard.tsx") =>
+    scanSource(src, file).filter((f) => f.rule === "clickable-div").map((f) => f.line);
+
+  // A "Show more" or "Reply" written as inline text is a link without a link: the browser
+  // does not focus a <small> or a <strong>, so the handler is mouse-only.
+  const repro = [
+    "export function ReviewCard({ expanded, onToggle }) {",
+    "  return (",
+    '    <p className="review">',
+    "      Ate here twice, still good.",
+    '      <small onClick={onToggle}>{expanded ? "Show less" : "Show more"}</small>',
+    "      <strong onClick={onToggle}>Reply</strong>",
+    "    </p>",
+    "  );",
+    "}",
+    "",
+  ].join("\n");
+  assert.deepStrictEqual(lines(repro), [5, 6]);
+
+  for (const tag of ["small", "strong", "em", "b"]) {
+    assert.deepStrictEqual(lines(`<${tag} onClick={toggle}>More</${tag}>\n`), [1], tag);
+    assert.deepStrictEqual(lines(`<${tag} @click="toggle">More</${tag}>\n`, "More.vue"), [1], tag);
+    // An interactive role with a tabIndex keeps it quiet, like a div.
+    assert.deepStrictEqual(lines(`<${tag} onClick={toggle} role="button" tabIndex={0}>More</${tag}>\n`), [], tag);
+    // Without a click handler there is nothing to report.
+    assert.deepStrictEqual(lines(`<${tag}>More</${tag}>\n`), [], tag);
+  }
+
+  // Longer custom tags that only start the same way are not inline text.
+  for (const tag of ["small-print", "strong-bar", "em-card", "b-chip"]) {
+    assert.deepStrictEqual(lines(`<${tag} onClick={toggle} />\n`), [], tag);
+  }
+  // The other inline text elements are the same unreachable control.
+  for (const tag of ["mark", "code", "time", "blockquote", "abbr", "cite", "kbd", "samp", "sub", "sup", "del", "ins"]) {
+    assert.deepStrictEqual(scanSource(`<${tag} onClick={go}>x</${tag}>\n`, "a.tsx").map((f) => f.rule), ["clickable-div"], tag);
+  }
+
+  // A clickable <Card> or <Paper> renders a div too.
+  assert.deepStrictEqual(scanSource('<Card onClick={() => go()}>Open</Card>\n', "a.tsx").map((f) => f.rule), ["clickable-div"]);
+  assert.deepStrictEqual(scanSource('<Paper onClick={go}>x</Paper>\n', "a.tsx").map((f) => f.rule), ["clickable-div"]);
+  assert.deepStrictEqual(scanSource('<Card className="p-4">x</Card>\n', "a.tsx").map((f) => f.rule), []);
+  assert.deepStrictEqual(scanSource('<Card as={Link} onClick={go}>x</Card>\n', "a.tsx").map((f) => f.rule), []);
+  assert.deepStrictEqual(scanSource('<Card component={Link} onClick={go}>x</Card>\n', "a.tsx").map((f) => f.rule), []);
+  assert.deepStrictEqual(scanSource('<Paper component="button" onClick={go}>x</Paper>\n', "a.tsx").map((f) => f.rule), []);
+});
+
 test("clickable-div does not read data-role and data-tabindex as a role and a tab stop (issue #323)", () => {
   const linesFor = (src, file = "Row.tsx") =>
     scanSource(src, file)
```

#### Recent Merged Pull Requests:
- **PR #1003** (closed): fix(detect): read a label carried by the form item in placeholder-label (@XiaoBinGan)
- **PR #973** (2026-12-06): Page tells, a wiring record, an edit-time hook and an RTL guide (@erkamyaman)
- **PR #972** (closed): fix(detect): read .mdx files with the jsx rules (@XiaoBinGan)
- **PR #971** (2026-12-06): fix(detect): read Inter Display in default-font (@XiaoBinGan)
- **PR #970** (2026-12-06): fix(detect): read adjustsFontForContentSizeCategory = false in fixed-text-size (@XiaoBinGan)
- **PR #969** (2026-12-06): fix(detect): read the Vite, Vue CLI, Angular 17 and Astro starter leftovers in template-theme (@XiaoBinGan)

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

## X. Blank Liquid {% comment %} blocks and {% # %} comments

**RULE**:
When implementing operations in `docs/detector.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in erkamyaman/unslop-anything. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `2902692d`: Blank Liquid {% comment %} blocks and {% # %} comments. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing JavaScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `docs/detector.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```javascript
// Verified production-grade fix pattern:
Exit code `2` means findings, so it can gate a pull request. Exit code `1` means an error, a file it could not read, or no supported files to scan. `--fail-on critical|noticeable|minor` (default `minor`) raises the bar: findings below the threshold are still printed, but only findings at or above it fail the scan, so start a CI gate at `--fail-on noticeable` to report minor findings without failing on them. No detector rule is currently rated `critical`; `--fail-on critical` still reports findings but does not fail the scan because of them. Silence one line with `// unslop-anything-ignore <rule-id>` (`<!-- unslop-anything-ignore <rule-id> -->` in XML and HTML, `/* unslop-anything-ignore <rule-id> */` in CSS, `{/* unslop-anything-ignore <rule-id> */}` in JSX, `{# unslop-anything-ignore <rule-id> #}` in Twig and Nunjucks, `{% # unslop-anything-ignore <rule-id> %}` in Liquid, `{{-- unslop-anything-ignore <rule-id> --}}` in Blade, `{{!-- unslop-anything-ignore <rule-id> --}}` in Handlebars, `<%# unslop-anything-ignore <rule-id> %>` in EJS and ERB). Several ids can follow the marker, separated by commas or spaces. A rule id that does not exist is not checked in a comment, so a typo sile
```

**NEGATIVE CONSTRAINT**:
```javascript
// Induced defect failure mode:
Exit code `2` means findings, so it can gate a pull request. Exit code `1` means an error, a file it could not read, or no supported files to scan. `--fail-on critical|noticeable|minor` (default `minor`) raises the bar: findings below the threshold are still printed, but only findings at or above it fail the scan, so start a CI gate at `--fail-on noticeable` to report minor findings without failing on them. No detector rule is currently rated `critical`; `--fail-on critical` still reports findings but does not fail the scan because of them. Silence one line with `// unslop-anything-ignore <rule-id>` (`<!-- unslop-anything-ignore <rule-id> -->` in XML and HTML, `/* unslop-anything-ignore <rule-id> */` in CSS, `{/* unslop-anything-ignore <rule-id> */}` in JSX, `{# unslop-anything-ignore <rule-id> #}` in Twig and Nunjucks, `{{-- unslop-anything-ignore <rule-id> --}}` in Blade, `{{!-- unslop-anything-ignore <rule-id> --}}` in Handlebars, `<%# unslop-anything-ignore <rule-id> %>` in EJS and ERB). Several ids can follow the marker, separated by commas or spaces. A rule id that does not exist is not checked in a comment, so a typo silences nothing. Or silence a whole rule in `.unslop-anyt
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `2902692d` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
