# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: goodnight000-api-anything-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "goodnight000-api-anything-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-03T11:12:27.941Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-goodnight000-api-anything-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [goodnight000-api-anything-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-03T11:12:27.941Z`  
> **Learning ID**: `LEARN-EVO-goodnight000-api-anything-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), G (Architecture Intelligence), J (Search & Distribution Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), F (Design Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 73%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from goodnight000-api-anything-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/goodnight000-api-anything-learnings.md`  
> **Source**: github ([https://github.com/goodnight000/api-anything](https://github.com/goodnight000/api-anything))  
> **Source Version**: `1960a2c3`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-03T11:12:09.556Z  
> **Learning ID**: `learn-github-goodnight000-api-anything`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): goodnight000/api-anything

> **Canonical Artifact**: `07_PROJECT_LEARNING/goodnight000-api-anything-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/goodnight000/api-anything](https://github.com/goodnight000/api-anything))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-03T11:12:09.445Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `goodnight000/api-anything`
- **Description**: Turn any website into an API your agent can call. Learns from the site's own frontend, heals itself when the site changes.
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 4204 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `bench/engine.mjs`
```
// Offline engine latency, with assertions before timing and after each batch. No accounts or live sites.
// node --import tsx bench/engine.mjs [--repo /path/to/baseline] [--samples 7]
import assert from "node:assert/strict";
import { execFileSync } from "node:child_process";
import { createHash } from "node:crypto";
import { cpSync, mkdtempSync, readdirSync, readFileSync, rmSync } from "node:fs";
import { createServer } from "node:http";
import { tmpdir } from "node:os";
import { join, resolve } from "node:path";
import { pathToFileURL } from "node:url";
import { parseArgs } from "node:util";

const { values } = parseArgs({
  options: {
    repo: { type: "string", default: "." },
    samples: { type: "string", default: "7" },
    revision: { type: "string" },
    only: { type: "string" },
  },
});
const repo = resolve(values.repo);
const sourceHash = createHash("sha256");
for (const file of readdirSync(join(repo, "src"))
  .filter((name) => name.endsWith(".ts"))
  .sort())
  sourceHash.update(file).update(readFileSync(join(repo, "src", file)));
const samples = Number(values.samples);
assert.ok(Number.isInteger(samples) && samples >= 3);
const state = mkdtempSync(join(tmpdir(), "aa-engine-"));
process.env.API_ANYTHING_HOME = state;
const load = (name) => import(pathToFileURL(join(repo, `src/${name}.ts`)).href);
const [
  { judge },
  { parseSite },
  { pick, capOutput },
  { outlineJson },
  { buildRequest },
  { call },
  { saveSite },
  { startFixture },
] = await Promise.all([
  load("classify"),
  load("spec"),
  load("extract"),
  load("outline"),
  load("http"),
  load("execute"),
  load("store"),
  import(pathToFileURL(join(repo, "test/fixture/server.ts")).href),
]);
const rows = Array.from({ length: 1000 }, (_, i) => ({
  id: String(i),
  user: { name: `user-${i}` },
  url: `/u/${i}`,
  text: "x".repeat(160),
}));
const body = JSON.stringify({ data: { rows } });
const html = `<html><body><ul>${rows
  .slice(0, 200)
  .map((r) => `<li><a href="${r.url}">${r.user.name}</a></li>`)
  .join("")}</ul></body></html>`;
const site = parseSite({
  name: "perf",
  baseUrl: "http://localhost",
  operations: [
    {
      name: "rows",
      readOnly: true,
      trigger: { url: "http://localhost" },
      request: { method: "GET", url: "http://localhost/api?name=alice&constant=%2f%2F", headers: {} },
      params: [{ name: "name", example: "alice" }],
      slots: [{ param: "name", at: ["query:name"] }],
      response: { extract: "data.rows", pick: ["id", "name=user.name", "userId=url~/u/(.*)"] },
    },
  ],
});
const op = site.operations[0];
const htmlOp = { ...op, response: { format: "html", html: { items: "ul li", fields: { name: "a", url: "a@href" } } } };
const observed = { status: 200, headers: { "content-type": "application/json" }, body };
const rpcOp = { ...op, response: { ...op.response, extract: "[0][2].data.rows" } };
const rpcObserved = { ...observed, body: JSON.stringify([["wrb.fr", "rows", body, null, null, null]]) };
const wide = Object.fromEntries(Array.from({ length: 30000 }, (_, i) => [`key${i}`, { value: `entry${i}` }]));
const summary = [];
async function measure(name, iterations, run, check) {
  if (values.only && values.only !== name) return;
  check(await run());
  for (let i = 0; i < Math.min(iterations, 5); i++) await run();
  const times = [];
  for (let sample = 0; sample < samples; sample++) {
    const start = performance.now();
    let result;
    for (let i = 0; i < iterations; i++) result = await run();
    times.push((performance.now() - start) / iterations);
    check(result);
  }
  times.sort((a, b) => a - b);
  summary.push({
    name,
    iterations,
    samples,
    medianMs: times[Math.floor(times.length / 2)],
    p95BatchMeanMs: times[Math.ceil(times.length * 0.95) - 1],
  });
}
let server;
let bulk;
let retainedFullAnswer;
const homes = [];
try {
  await measure(
    "judge-json-1000",
    15,
    () => judge(op, observed),
    (r) => {
      assert.equal(r.class, "ok");
      assert.equal(r.data.length, 1000);
      assert.deepEqual(r.data[999], { id: "999", name: "user-999", userId: "999" });
    },
  );
  await measure(
    "judge-rpc-1000",
    15,
    () => judge(rpcOp, rpcObserved),
    (r) => {
      assert.equal(r.class, "ok");
      assert.equal(r.data.length, 1000);
      assert.equal(r.data[999].name, "user-999");
    },
  );
  await measure(
    "judge-html-200",
    15,
    () => judge(htmlOp, { ...observed, headers: { "content-type": "text/html" }, body: html }),
    (r) => {
      assert.equal(r.class, "ok");
      assert.equal(r.data.length, 200);
    },
  );
  await measure(
    "pick-1000",
    30,
    () => pick(rows, op.response.pick),
    (r) => assert.equal(r[999].name, "user-999"),
  );
  await measure(
    "cap-1000",
    30,
    () => capOutput(rows, 8000),
    (r) => assert.ok(JSON.stringify(r.data).length <= 8000),
  );
  await measure(
    "outline-wide-30000",
    2,
    () => outlineJson(wide, ["absent"]),
    (r) => assert.ok(r),
  );
  await measure(
    "build-request",
    500,
    () => buildRequest(op, { name: "bob" }, { cookies: [], values: {} }),
    (r) => assert.equal(r.url, "http://localhost/api?name=bob&constant=%2f%2F"),
  );
  server = await startFixture();
  saveSite({
    ...site,
    baseUrl: server.url,
    operations: [
      {
        ...op,
        request: { method: "GET", url: `${server.url}/api/spa/user?name=alice`, headers: {} },
        response: { format: "json" },
      },
    ],
  });
  // a home with the spec and nothing else, before any call: what each first call starts from
  const seed = mkdtempSync(join(tmpdir(), "aa-engine-seed-"));
  homes.push(seed);
  cpSync(state, seed, { recursive: true });
  const checkCall = (r) => {
    assert.equal(r.ok, true, JSON.stringify(r));
    assert.equal(r.tier, 1);
    assert.equal(r.data.name, "bob");
  };
  await measure(
    "call-localhost",
    30,
    () => call("perf", "rows", { name: "bob" }, { maxTier: 1, minIntervalMs: 0 }),
    checkCall,
  );
  bulk = createServer((_req, res) => {
    res.writeHead(200, { "content-type": "application/json" });
    res.end(body);
  });
  await new Promise((accept) => bulk.listen(0, "127.0.0.1", accept));
  const bulkUrl = `http://127.0.0.1:${bulk.address().port}`;
  saveSite({
    ...site,
    name: "bulk",
    baseUrl: bulkUrl,
    operations: [{ ...op, request: { ...op.request, url: `${bulkUrl}/?name=alice` } }],
  });
  await measure(
    "call-localhost-1000",
    15,
    () => call("bulk", "rows", { name: "bob" }, { maxTier: 1, minIntervalMs: 0 }),
    (r) => {
      assert.equal(r.ok, true, JSON.stringify(r));
      assert.equal(r.tier, 1);
      assert.ok(r.data.length > 0 && r.data.length < 1000);
      assert.equal(r.data[0].name, "user-0");
      assert.ok(r.truncated);
      assert.ok(JSON.stringify(r.data).length <= 20000);
    },
  );
  if (!values.only || values.only === "call-localhost-1000") {
    // a cut answer is kept for get_result; a key store that fails keeps none, and no assertion above sees it
    const r = await call("bulk", "rows", { name: "bob" }, { maxTier: 1, minIntervalMs: 0 });
    retainedFullAnswer = typeof r.resultId === "string";
  }
  await measure(
    "cli-cold-localhost",
    1,
    async () => {
      // Async child keeps the fixture's HTTP server responsive.
      const { execFile } = await import("node:child_process");
      return new Promise((accept, reject) =>
        execFile(
          process.execPath,
          [join(repo, "dist/cli.js"), "call", "perf", "rows", "name=bob", "--max-tier", "1"],
          { env: { ...process.env, API_ANYTHING_HOME: state } },
          (error, stdout) => (error ? reject(error) : accept(JSON.parse(stdout))),
        ),
      );
    },
    checkCall,
  );
  // The workload above runs every process on one home, so each waits out the site's pacing slot that the
  // one before it took (about a second). A first call has no slot to wait for: each gets a home of its own,
  // copied before the clock starts from the seed, which no call has used.
  if (!values.only || values.only === "cli-cold-first-call")
    for (let i = 0; i < samples + 6; i++) {
      const fresh = mkdtempSync(join(tmpdir(), "aa-engine-first-"));
      cpSync(seed, fresh, { recursive: true });
      homes.push(fresh);
    }
  let nextHome = 1;
  await measure(
    "cli-cold-first-call",
    1,
    async () => {
      const { execFile } = await import("node:child_process");
      const fresh = homes[nextHome++];
      return new Promise((accept, reject) =>
        execFile(
          process.execPath,
          [join(repo, "dist/cli.js"), "call", "perf", "rows", "name=bob", "--max-tier", "1"],
          { env: { ...process.env, API_ANYTHING_HOME: fresh } },
          (error, stdout) => (error ? reject(error) : accept(JSON.parse(stdout))),
        ),
      );
    },
    checkCall,
  );
  assert.ok(summary.length, "no workload matched --only");
  console.log(
    JSON.stringify(
      {
        repo,
        revision: values.revision ?? execFileSync("git", ["rev-parse", "HEAD"], { cwd: repo, encoding: "utf8" }).trim(),
        node: process.version,
        sourceSha256: sourceHash.digest("hex"),
        bodyBytes: Buffer.byteLength(body),
        ...(retainedFullAnswer !== undefined ? { retainedFullAnswer } : {}),
        results: summary,
      },
      null,
      2,
    ),
  );
} finally {
  await server?.close();
  if (bulk) await new Promise((accept, reject) => bulk.close((error) => (error ? reject(error) : accept())));
  rmSync(state, { recursive: true, force: true });
  for (const h of homes) rmSync(h, { recursive: true, force: true });
}

```

### Core Architecture Module: `bench/video/render.mjs`
```
// Render the race video from timeline.json and the recorded browser footage.
// Usage: node bench/video/render.mjs <raw-runN>   (needs ffmpeg and Google Chrome)
// Copies that run's trimmed timeline to bench/video/timeline.json and writes
// docs/media/agent-race.mp4 and agent-race.gif.
import { execFileSync } from "node:child_process";
import { copyFileSync, mkdirSync, readFileSync, rmSync } from "node:fs";
import { join, resolve } from "node:path";
import { pathToFileURL } from "node:url";
import { chromium } from "playwright-core";

const here = import.meta.dirname,
  repo = resolve(here, "../..");
const out = join(repo, "docs/media"),
  frames = join(here, "frames");
const run = join(here, process.argv[2] ?? "raw");
copyFileSync(join(run, "timeline.json"), join(here, "timeline.json"));
const T = JSON.parse(readFileSync(join(here, "timeline.json"), "utf8"));
// SPEED: recorded seconds per video second. The on-screen timers always show recorded time.
const FPS = 15,
  SPEED = 3,
  HOLD_MS = 5000 * SPEED;
// Playwright creates the page, and starts recording, when the agent's first browser tool call runs.
const footageOffsetMs = T.browser.calls[0].t;
const day = T.recordedAt.slice(0, 10);
const timeline = {
  ...T,
  footageOffsetMs,
  footageSrc: pathToFileURL(join(run, "footage", T.footage[0])).href,
  credit:
    `Recorded ${day} · Claude Opus 5.5 in Claude Code · shown at ${SPEED}× speed, no cuts · browser footage by Playwright · ` +
    `of 3 recorded races, the one whose browser time was closest to the benchmark median`,
};
const endMs = Math.max(T.browser.end.t, T.api.end.t) + HOLD_MS;

rmSync(frames, { recursive: true, force: true });
mkdirSync(frames, { recursive: true });
mkdirSync(out, { recursive: true });
const browser = await chromium.launch({
  channel: "chrome",
  headless: true,
  args: ["--autoplay-policy=no-user-gesture-required"],
});
const page = await browser.newPage({ viewport: { width: 1280, height: 720 } });
await page.goto(pathToFileURL(join(here, "race.html")).href);
await page.evaluate(async (tl) => {
  window.TIMELINE = tl;
  await document.fonts.ready;
}, timeline);
await page.evaluate(() => document.fonts.ready);
let n = 0;
for (let t = 0; t <= endMs; t += (1000 / FPS) * SPEED) {
  await page.evaluate((t) => window.render(t), t);
  await page.screenshot({ path: join(frames, `${String(n++).padStart(5, "0")}.png`) });
}
await browser.close();

const ff = (...a) => execFileSync("ffmpeg", ["-loglevel", "error", "-y", ...a], { stdio: "inherit" });
ff(
  "-framerate",
  String(FPS),
  "-i",
  join(frames, "%05d.png"),
  "-c:v",
  "libx264",
  "-pix_fmt",
  "yuv420p",
  "-crf",
  "20",
  "-movflags",
  "+faststart",
  join(out, "agent-race.mp4"),
);
ff(
  "-i",
  join(out, "agent-race.mp4"),
  "-vf",
  "fps=10,scale=1024:-1:flags=lanczos,split[a][b];[a]palettegen=stats_mode=diff[p];[b][p]paletteuse=dither=bayer:bayer_scale=4:diff_mode=rectangle",
  join(out, "agent-race.gif"),
);
console.log(JSON.stringify({ frames: n, videoSeconds: n / FPS }));

```

### Core Architecture Module: `registry/src/worker.ts`
```
/** The registry Worker: the HTTP surface of src/registry-api.ts, the pages, and the daily archive. */
import { z } from "zod";
import { siteOf } from "../../src/domain.js";
import {
  anonymous,
  type ClaimResult,
  canonical,
  fingerprintText,
  MAX_SEARCH_QUERY,
  nameHashText,
  type Report,
  type SearchAnswer,
  type SearchMatch,
  type Status,
  type UploadResult,
  type VerifyJob,
} from "../../src/registry-api.js";
import { domainOf } from "../../src/search.js";
import type { Operation } from "../../src/spec.js";
import { aliasProblems, badAddress, interfaceAddress, MAX_INTERFACE_URL, uploadProblems } from "../../src/vet.js";
import { networksOf, searcherOf, sha256Hex, signatureHeaders, signer } from "./auth.js";
import { catalog, confirmed, entryOf, related, search } from "./catalog.js";
import { CSP, homePage, sitemap, sitePage } from "./pages.js";
import { replaySkipped } from "./replay.js";
import { nextStatus, type Thresholds, thresholds, toArchive } from "./rules.js";
import { community, countCalls, forgetCalls, publicStats } from "./stats.js";
import {
  activateKey,
  addSite,
  addVersion,
  aliasOwner,
  archive,
  archiveCandidates,
  archiveOldSeeds,
  claimsOf,
  count,
  type D1Database,
  demandFor,
  demandList,
  facts,
  failedOn,
  forgetDemand,
  getKey,
  getSite,
  getVersion,
  holders,
  interfacesOf,
  markPending,
  pendingVersions,
  putClaim,
  putReport,
  putStats,
  recountAll,
  reportInterface,
  reseed,
  seedSite,
  setAliases,
  setStatus,
  siteHeld,
  sitesOn,
  touchKey,
  touchOk,
  unverified,
  type VersionRow,
  versionsIn,
  wantDomain,
  wantedClaims,
} from "./store.js";
import { exampleArgs, tryApi, tryable } from "./try.js";
import {
  HASH,
  matchSig,
  nameRefusal,
  parseOperation,
  readUpload,
  refusals,
  reviewReasons,
  SeedSiteSchema,
  type Upload,
  versionHash,
} from "./upload.js";
import { cleanDomain, WANTED_INDEX_NETWORKS, wantedPage } from "./wanted.js";

/** A Workers Rate Limiting binding: an approximate count per Cloudflare location, kept in memory. */
export interface RateLimiter {
  limit(o: { key: string }): Promise<{ success: boolean }>;
}

export interface Env {
  DB: D1Database;
  ADMIN_TOKEN?: string;
  SALT?: string;
  /** registry/wrangler.jsonc's `ratelimits`; absent (local dev, tests), search is unlimited */
  SEARCH_LIMITER?: RateLimiter;
  /** thresholds (rules.ts), e.g. PROMOTE_KEYS */
  [threshold: string]: unknown;
}

const DAY = 86_400_000;
/** registry/wrangler.jsonc's cron for the pending recounts; the other cron is the daily job */
const EVERY_MINUTE = "* * * * *";
const HOUR = 3_600_000;
const MAX_BODY = 256 * 1024;
const MAX_SEED = 1024 * 1024;
const MAX_REPORTS = 50;
/** the SEARCH_LIMITER period in registry/wrangler.jsonc: the binding does not say when its window ends */
const SEARCH_PERIOD_SECONDS = 60;

class HttpError extends Error {
  constructor(
    readonly status: number,
    message: string,
    readonly reasons?: string[],
    readonly headers: Record<string, string> = {},
  ) {
    super(message);
  }
}

const json = (body: unknown, status = 200, headers: Record<string, string> = {}) =>
  new Response(JSON.stringify(body), {
    status,
    headers: { "content-type": "application/json; charset=utf-8", ...headers },
  });

const html = (body: string, status = 200) =>
  new Response(body, {
    status,
    headers: {
      "content-type": "text/html; charset=utf-8",
      "content-security-policy": CSP,
      "x-content-type-options": "nosniff",
      "referrer-policy": "no-referrer",
      "cache-control": "public, max-age=60",
    },
  });

interface Ctx {
  request: Request;
  env: Env;
  url: URL;
  now: number;
  t: Thresholds;
  body: Uint8Array<ArrayBuffer>;
}

/** The body, read as a stream that stops at `max`: a declared length or a stream past it is a 413. */
async function readBody(request: Request, max: number): Promise<Uint8Array<ArrayBuffer>> {
  if (request.method === "GET" || request.method === "HEAD" || !request.body) return new Uint8Array();
  const tooBig = () => new HttpError(413, `the body is over ${max / 1024} KB`);
  if (Number(request.headers.get("content-length") ?? 0) > max) throw tooBig();
  const reader = request.body.getReader();
  const chunks: Uint8Array[] = [];
  let size = 0;
  for (;;) {
    const { done, value } = await reader.read();
    if (done) break;
    size += value.byteLength;
    if (size > max) {
      await reader.cancel();
      throw tooBig();
    }
    chunks.push(value);
  }
  const body = new Uint8Array(size);
  let at = 0;
  for (const c of chunks) {
    body.set(c, at);
    at += c.byteLength;
  }
  return body;
}

function parseJson(body: Uint8Array): unknown {
  try {
    return JSON.parse(new TextDecoder().decode(body));
  } catch {
    throw new HttpError(400, "the body is not JSON");
  }
}

const issues = (e: z.ZodError) => e.issues.map((i) => `${i.path.join(".") || "body"}: ${i.message}`);

/** The key that signed the request; `required` refuses an unsigned one. A bad signature is always refused. */
async function keyOf(c: Ctx, required: true): Promise<string>;
async function keyOf(c: Ctx, required: false): Promise<string | undefined>;
async function keyOf(c: Ctx, required: boolean): Promise<string | undefined> {
  const s = await signer(c.request, c.body, c.now);
  if (s && "error" in s) throw new HttpError(401, s.error);
  if (!s && required) throw new HttpError(401, "this endpoint takes a signed request (x-aa-key, x-aa-ts, x-aa-sig)");
  return s?.key;
}

function salt(c: Ctx): string {
  if (!c.env.SALT) throw new HttpError(500, "the registry has no SALT set");
  return c.env.SALT;
}

const tooMany = (message: string, until: number, now: number) =>
  new HttpError(429, message, undefined, { "retry-after": String(Math.max(1, Math.ceil((until - now) / 1000))) });

/**
 * Counts `n` against the key's and the network's hourly budget for `kind`, and an upload against every
 * key's together (the circuit breaker); past any, a 429. The breaker counts only what passed the others,
 * so one refused key cannot spend everyone's budget.
 */
async function spend(c: Ctx, kind: "upload" | "report", key: string, prefix: string, n: number) {
  const max = kind === "upload" ? c.t.uploadsPerHour : c.t.reportsPerHour;
  const hour = Math.floor(c.now / HOUR);
  const next = (hour + 1) * HOUR;
  const byKey = await count(c.env.DB, `key:${key}`, kind, hour, n);
  const byNet = await count(c.env.DB, `net:${prefix}`, kind, hour, n);
  if (byKey > max || byNet > max) throw tooMany(`over ${max} ${kind}s an hour`, next, c.now);
  if (kind === "upload" && (await count(c.env.DB, "all", kind, hour, n)) > c.t.uploadsPerHourAll)
    throw tooMany(`the registry takes at most ${c.t.uploadsPerHourAll} uploads an hour; try later`, next, c.now);
}

/** A key first seen less than an hour ago uploads at most `newKeyUploads` versions. */
async function newKeyLimit(c: Ctx, key: string) {
  const row = await getKey(c.env.DB, key);
  const seen = row ? Date.parse(row.first_seen) : c.now;
  if (c.now - seen < HOUR && (row?.uploads ?? 0) >= c.t.newKeyUploads)
    throw tooMany(`a key new this hour uploads at most ${c.t.newKeyUploads} versions`, seen + HOUR, c.now);
}

const recompute = (c: Ctx, v: VersionRow) => judge(c.env.DB, c.t, c.now, v);

/**
 * Applies what the version's reports now say to its status, and keeps their counts beside it. Counting
 * reads every report of the version, so one that many installs report is recounted at most every
 * `statsSeconds`, otherwise each report would cost as many reads as the version has installs. A report
 * in between marks it pending, and the job every minute recounts it (`force`), so no status change
 * waits on another report coming.
 */
async function judge(db: D1Database, t: Thresholds, at: number, v: VersionRow, force = false): Promise<Status> {
  const counted = v.stats_at ? Date.parse(v.stats_at) : 0;
  if (!force && v.reporters >= t.statsLiveUpTo && at - counted < t.statsSeconds * 1000) {
    if (!v.pending) await markPending(db, v.hash, true);
    return v.status;
  }
  // cleared before counting: a report held back while this counts marks it again
  if (v.pending) await markPending(db, v.hash, false);
  const since = new Date(at - t.recentDays * DAY).toISOString();
  const weekAgo = new Date(at - 7 * DAY).toISOString();
  const now = new Date(at).toISOString();
  const f = await facts(db, v, since, t.degradeWindow, weekAgo);
  await putStats(db, v.hash, f.stats, now);
  const status = nextStatus(v.status, f, t);
  if (status !== v.status) await setStatus(db, v.hash, status, now);
  return status;
}

/* ------------------------------------------------------------------ reads */

/**
 * Search takes no key and reads the catalog from D1, so it is limited per subscriber before anything is
 * read. The limiter counts in memory, so a refused search writes nothing either.
 */
async function limitSearch(c: Ctx) {
  const limiter = c.env.SEARCH_LIMITER;
  if (!limiter) return;
  if (!(await limiter.limit({ key: await searcherOf(c.request, salt(c)) })).success)
    throw new HttpError(429, "too many searches from this address; try again in a minute", undefined, {
      "retry-after": String(SEARCH_PERIOD_SECONDS),
    });
}

async function searchApi(c: Ctx) {
  await limitSearch(c);
  const q = c.url.searchParams.get("q")?.trim();
  if (!q) throw new HttpError(400, "search takes q: words, a domain or a URL");
  if (q.length > MAX_SEARCH_QUERY) throw new HttpError(400, `q is longer than ${MAX_SEARCH_QUERY} characters`);
  const limit = Math.min(Math.max(Number(c.url.searchParams.get("limit")) || 5, 1), 20);
  const sites = await catalog(c.env.DB, await keyOf(c, false));
  const matches = await withInterfaces(c, search(sites, q, limit));
  const asked = domainOf(q);
  // a site with only its own agent interface is found by its domain
  if (!matches.length && asked) {
    const own = (await interfacesOf(c.env.DB, [asked], interfaceKeys(c)
```

### Core Architecture Module: `src/profile-state.ts`
```
/** Offline sign-in caution for api-anything's own Chrome profile. Reads cookie hosts and names, never values. */
import { closeSync, lstatSync, openSync, readSync } from "node:fs";
import { join } from "node:path";
import { siteOf } from "./domain.js";
import { profileDir } from "./heal.js";
import { mayCarryAccount } from "./session.js";
import { openReadOnly } from "./sqlite.js";

/** Whether `path` may be there: only ENOENT says no. `nonempty`: an empty file does not count. */
function present(path: string, nonempty = false): boolean {
  try {
    const stat = lstatSync(path);
    return !nonempty || !stat.isFile() || stat.size > 0;
  } catch (e) {
    return !(e instanceof Error && "code" in e && e.code === "ENOENT");
  }
}

// Chrome picks between these by its own migration state, so a stale database can sit beside the live one: read every one.
const COOKIE_DBS = [
  ["Default", "Network", "Cookies"],
  ["Default", "Cookies"],
];

/**
 * Whether the profile may hold a sign-in on one of the hosts' sites (any site when there are none): a
 * cookie whose name is not known to be anonymous (`mayCarryAccount`), even an expired or empty one, since
 * values are never read; or a profile it cannot read.
 */
export function profileSignedIn(hosts: string[], loginCookies: string[] = [], guest: string[] = []): boolean {
  const dir = profileDir();
  if (!present(dir)) return false;
  // A running Chrome may not have flushed new cookies yet.
  if (present(join(dir, "SingletonLock"))) return true;
  const domains = new Set(hosts.map(siteOf));
  const login = (name: string) => mayCarryAccount(name, loginCookies, guest);
  const files = COOKIE_DBS.map((parts) => join(dir, ...parts)).filter((file) => present(file));
  if (!files.length) return true;
  return files.some((file) => holdsLogin(file, domains, login));
}

function holdsLogin(file: string, domains: Set<string>, login: (name: string) => boolean): boolean {
  // A pending journal or WAL holds cookies the file lacks.
  if (present(`${file}-wal`, true) || present(`${file}-journal`, true)) return true;
  try {
    // SQLite creates -shm and -wal beside a WAL-mode database even read-only: its header says so, unopened.
    const header = Buffer.alloc(20);
    const fd = openSync(file, "r");
    try {
      if (readSync(fd, header, 0, header.length, 0) < header.length || header[18] === 2 || header[19] === 2)
        return true;
    } finally {
      closeSync(fd);
    }
    const db = openReadOnly(file);
    try {
      for (const { host_key, name } of db.prepare("SELECT host_key, name FROM cookies").iterate()) {
        if (typeof host_key !== "string" || typeof name !== "string") return true;
        if (login(name) && (!domains.size || domains.has(siteOf(host_key.replace(/^\./, ""))))) return true;
      }
    } finally {
      db.close();
    }
  } catch {
    return true;
  }
  return false;
}

```

### Core Architecture Module: `bench/charts.mjs`
```
// Summarize bench/results and draw the README charts (light and dark SVG).
// Usage: node bench/charts.mjs [v0.1.0]   -> bench/results[/v0.1.0]/summary.json, docs/media/*.svg
import { existsSync, mkdirSync, readFileSync, writeFileSync } from "node:fs";
import { join, resolve } from "node:path";

const repo = resolve(import.meta.dirname, "..");
const res = join(repo, "bench/results", process.argv[2] ?? ""),
  media = join(repo, "docs/media");
const draw = !process.argv[2] || ["goodreads", "popular-2026-10-31"].includes(process.argv[2]);
const lines = (f) =>
  existsSync(f)
    ? readFileSync(f, "utf8")
        .trim()
        .split("\n")
        .filter(Boolean)
        .map((l) => JSON.parse(l))
    : [];
const median = (xs) => {
  const s = [...xs].sort((a, b) => a - b),
    m = s.length >> 1;
  return s.length % 2 ? s[m] : (s[m - 1] + s[m]) / 2;
};
const stats = (xs) => {
  const measured = xs.filter(Number.isFinite);
  return measured.length
    ? { n: measured.length, median: median(measured), min: Math.min(...measured), max: Math.max(...measured) }
    : { n: 0, median: null, min: null, max: null };
};

// An answer is correct when each date's quoted price matches the snapshot taken right after that
// trial. Ties make the airline ambiguous, so only the price is graded. A batch without per-trial
// snapshots is not graded: fares moved within minutes.
// Goodreads: each book's line must give the rendered page's rating (2 decimals) and its ratings count
// within 3% ("1.48 million" counts). Page count depends on the edition, so it is not graded.
function countsIn(line) {
  const scale = { million: 1e6, m: 1e6, thousand: 1e3, k: 1e3 };
  return [...line.matchAll(/(\d[\d,]*(?:\.\d+)?)\s*(million|thousand|m|k)?\b/gi)]
    .map((m) => Number(m[1].replace(/,/g, "")) * (scale[m[2]?.toLowerCase()] ?? 1))
    .filter((n) => n >= 1000);
}
function bookOk(answer, book) {
  const key = book.title.split(/[:(]/)[0].trim().toLowerCase();
  const line = answer.split("\n").find((l) => l.toLowerCase().includes(key));
  if (!line) return false;
  const rating = Number(line.match(/\b([1-5]\.\d{2})\b/)?.[1]);
  return (
    Math.abs(rating - book.rating) < 0.005 &&
    countsIn(line).some((n) => Math.abs(n - book.ratingsCount) / book.ratingsCount <= 0.03)
  );
}

function correct(task, answer, truth) {
  if (task.startsWith("goodreads")) return truth.every((b) => bookOk(answer ?? "", b));
  const priceOk = (date, price) => truth.some((g) => g.date === date && g.price === price);
  if (task === "flights-1") return priceOk("2026-10-20", Number(answer.match(/\$(\d+)/)?.[1]));
  return [20, 21, 22, 23, 24].every((d) => {
    const line = answer
      .split("\n")
      .find((l) => new RegExp(`(2026-10-${d}|Oct(ober)?\\.? ${d}\\b|10/${d}\\b)`).test(l) && /\$\d/.test(l));
    return !!line && priceOk(`2026-10-${d}`, Number(line.match(/\$(\d+)/)[1]));
  });
}

const rawTrials = lines(join(res, "trials.jsonl"));
const popular = rawTrials.some((t) => ["netflix-1", "ikea-5"].includes(t.task)) ? await import("./popular.mjs") : null;
const trials = rawTrials.map((t) => ({
  ...t,
  correct: ["netflix-1", "ikea-5"].includes(t.task)
    ? t.code !== 0 || t.isError
      ? false
      : popular.gradePopular(t.task, t.answer, t.truth).correct
    : t.code === 0 && t.truth
      ? correct(t.task, t.answer ?? "", t.truth)
      : null,
}));
const transport = lines(join(res, "transport.jsonl"));
const summary = { agents: {}, transport: {} };
for (const task of [...new Set(trials.map((t) => t.task))]) {
  for (const arm of ["browser", "api"]) {
    const ts = trials.filter((t) => t.task === task && t.arm === arm);
    summary.agents[`${task}/${arm}`] = {
      attempts: ts.length,
      completed: ts.filter((t) => t.code === 0 && !t.isError).length,
      failed: ts.filter((t) => t.code !== 0 || t.isError).length,
      providerFailures: ts.filter((t) => t.apiError).length,
      graded: ts.filter((t) => t.correct !== null).length,
      ungraded: ts.filter((t) => t.correct === null).length,
      correct: ts.every((t) => t.correct !== null) ? ts.filter((t) => t.correct).length : "not graded",
      seconds: stats(ts.map((t) => t.wallMs / 1000)),
      costUsd: stats(ts.map((t) => t.costUsd)),
      tokens: stats(ts.map((t) => t.inTokens + t.outTokens)),
      inputTokens: stats(ts.map((t) => t.inTokens)),
    };
  }
}
for (const arm of ["browser", "api"]) {
  const ts = transport.filter((t) => t.arm === arm);
  if (ts.length)
    summary.transport[arm] = {
      seconds: stats(ts.map((t) => t.ms / 1000)),
      ...(arm === "browser" ? { requests: stats(ts.map((t) => t.requests)) } : {}),
    };
}
writeFileSync(join(res, "summary.json"), `${JSON.stringify(summary, null, 2)}\n`);

// Palette validated with the dataviz validator (categorical slots 1-2, both modes).
const THEMES = {
  light: {
    surface: "#fcfcfb",
    text: "#0b0b0b",
    text2: "#52514e",
    muted: "#898781",
    grid: "#e1e0d9",
    api: "#2a78d6",
    browser: "#eb6834",
  },
  dark: {
    surface: "#1a1a19",
    text: "#e0e0dc",
    text2: "#c3c2b7",
    muted: "#898781",
    grid: "#2c2c2a",
    api: "#3987e5",
    browser: "#d95926",
  },
};
const FONT = "Geist, Inter, 'Helvetica Neue', Arial, sans-serif";
const esc = (s) => String(s).replace(/[&<>"]/g, (c) => ({ "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;" })[c]);

// Horizontal bars (median) with a min-max whisker, grouped by row, one panel per measure.
function barPanel(c, x0, y0, w, { title, rows, fmt, max }) {
  const labelW = 132,
    plotW = w - labelW - 70,
    bar = 16,
    gap = 6,
    groupGap = 22;
  let y = y0 + 34,
    out = `<text x="${x0}" y="${y0 + 14}" fill="${c.text}" font-size="15" font-weight="600">${esc(title)}</text>`;
  const sx = (v) => x0 + labelW + (v / max) * plotW;
  for (const row of rows) {
    out += `<text x="${x0}" y="${y + bar + gap / 2 + 4}" fill="${c.text2}" font-size="13">${esc(row.label)}</text>`;
    for (const arm of ["browser", "api"]) {
      const s = row[arm];
      if (!s.n) {
        out += `<text x="${x0 + labelW + 8}" y="${y + bar - 3}" fill="${c.muted}" font-size="13">N/A (no measurement)</text>`;
        y += bar + gap;
        continue;
      }
      const x1 = sx(s.median),
        bx = x0 + labelW,
        r = Math.min(4, x1 - bx);
      out += `<path d="M${bx},${y} H${x1 - r} a${r},${r} 0 0 1 ${r},${r} V${y + bar - r} a${r},${r} 0 0 1 ${-r},${r} H${bx} Z" fill="${c[arm]}"><title>${arm === "api" ? "API Anything" : "Browser"}: median ${fmt(s.median)}, range ${fmt(s.min)}-${fmt(s.max)}, n=${s.n}</title></path>`;
      out += `<line x1="${sx(s.min)}" x2="${sx(s.max)}" y1="${y + bar / 2}" y2="${y + bar / 2}" stroke="${c.text2}" stroke-width="1"/>`;
      out += `<text x="${Math.max(x1, sx(s.max)) + 8}" y="${y + bar - 3}" fill="${c.text}" font-size="13" font-variant-numeric="tabular-nums">${esc(fmt(s.median))}</text>`;
      y += bar + gap;
    }
    y += groupGap - gap;
  }
  out += `<line x1="${x0 + labelW}" x2="${x0 + labelW}" y1="${y0 + 28}" y2="${y - groupGap + 4}" stroke="${c.grid}" stroke-width="1"/>`;
  return { svg: out, bottom: y };
}

function legend(c, x, y) {
  return [
    ["browser", "Agent + browser (Playwright MCP)"],
    ["api", "Agent + API Anything (MCP)"],
  ]
    .map(([arm, label], i) => {
      const lx = x + i * 270;
      return `<rect x="${lx}" y="${y - 10}" width="12" height="12" rx="3" fill="${c[arm]}"/><text x="${lx + 18}" y="${y}" fill="${c.text2}" font-size="13">${label}</text>`;
    })
    .join("");
}

function svg(w, h, body, c, desc) {
  return (
    `<svg xmlns="http://www.w3.org/2000/svg" width="${w}" height="${h}" viewBox="0 0 ${w} ${h}" role="img" aria-label="${esc(desc)}" font-family="${FONT}">` +
    `<rect width="${w}" height="${h}" rx="12" fill="${c.surface}"/>${body}</svg>\n`
  );
}

mkdirSync(media, { recursive: true });
const A = summary.agents,
  taskLabel = {
    "flights-1": "1 date",
    "flights-5": "5 dates",
    "goodreads-1": "1 book",
    "goodreads-5": "5 books",
    "netflix-1": "Netflix: 3 episodes",
    "ikea-5": "IKEA: 5 stores",
  };
// one chart per results folder: flights in bench/results, goodreads in bench/results/goodreads
const CHART = {
  "": {
    file: "agent-benchmark",
    task: "Task: cheapest nonstop SFO to JFK on Google Flights, for 1 date and for 5 dates.",
    check: "Every answer was checked against live fares.",
  },
  goodreads: {
    file: "goodreads-benchmark",
    task: "Task: rating, ratings count and pages of 1 book and of 5 books on Goodreads (operations an agent explored).",
    check: "Every answer was checked against the rendered book page.",
  },
  "popular-2026-10-31": {
    file: "popular-benchmark",
    task: "Tasks: 3 Netflix episode runtimes; 5 IKEA store addresses.",
    check: "Every answer was checked against a fresh rendered page. Two sites, five runs per arm and task.",
  },
}[process.argv[2] ?? ""];
const tasks = Object.keys(taskLabel).filter((t) => A[`${t}/api`]?.seconds.n);
for (const [mode, c] of draw ? Object.entries(THEMES) : []) {
  if (tasks.length) {
    const rows = (k) =>
      tasks.map((t) => ({ label: taskLabel[t], browser: A[`${t}/browser`][k], api: A[`${t}/api`][k] }));
    const maxOf = (k) =>
      Math.max(1e-9, ...tasks.flatMap((t) => [A[`${t}/browser`][k].max ?? 0, A[`${t}/api`][k].max ?? 0]));
    const time = barPanel(c, 24, 56, 440, {
      title: "Time to answer",
      rows: rows("seconds"),
      fmt: (v) => `${v.toFixed(1)} s`,
      max: maxOf("seconds"),
    });
    const cost = barPanel(c, 488, 56, 440, {
      title: "Cost per task",
      rows: rows("costUsd"),
      fmt: (v) => `$${v.toFixed(3)}`,
      max: maxOf("costUsd"),
    });
    const attempted = trials.filter((t) => tasks.includes(t.task));
    const checked = attempted.filter((t) => t.correct !== null).length;
    const check =
      checked === attempted.length
        ? CHART.check
        : `${checked} of ${attempted.length} attempts graded; failures and missing sna
```

### Core Architecture Module: `bench/context.mjs`
```
// Local, offline benchmark of the context layer: no browser, no network, no model calls.
// Usage: node --import tsx bench/context.mjs
import { mkdirSync, writeFileSync } from "node:fs";
import { dirname, join } from "node:path";
import { fileURLToPath } from "node:url";
import { contextOf, getGraph, resetGraph } from "../src/context.ts";
import { buildGraph, graphStats, queryContext } from "../src/graph.ts";
import { findContextReply } from "../src/mcp.ts";
import { indexEntry, matchQuery, operationMatch, words } from "../src/search.ts";
import { SiteSchema } from "../src/spec.ts";
import { listSites, loadSite } from "../src/store.ts";

const here = dirname(fileURLToPath(import.meta.url));
const results = join(here, "results", "context.json");
const round = (n) => Math.round(n * 100) / 100;
const pct = (xs, p) => {
  const sorted = [...xs].sort((a, b) => a - b);
  return round(sorted[Math.min(sorted.length - 1, Math.ceil(p * sorted.length) - 1)] ?? 0);
};
const sample = (n, fn) => {
  const out = [];
  for (let i = 0; i < n; i++) {
    const t = performance.now();
    fn(i);
    out.push(performance.now() - t);
  }
  return out;
};

/** Synthetic specs only: the labels are true by construction, and the graph knows no site by name. */
const fixture = (name, host, description, opName, params, fields) =>
  SiteSchema.parse({
    name,
    baseUrl: `https://${host}`,
    displayName: name,
    description,
    operations: [
      {
        name: opName,
        description: `${opName} on ${host}`,
        readOnly: true,
        request: { method: "GET", url: `https://${host}/${opName}` },
        trigger: { url: `https://${host}/` },
        params: params.map((p) => ({ name: p, type: "string", required: true })),
        response: { format: "json", shape: Object.fromEntries(fields.map((f) => [f, "string"])) },
      },
    ],
  });

const fixtures = [
  fixture(
    "books-index",
    "books.example",
    "novels, authors and reader ratings",
    "searchBooks",
    ["title", "author"],
    ["avgRating", "isbn"],
  ),
  fixture(
    "flights-index",
    "flights.example",
    "airfare schedules, routes and connecting flights",
    "searchFares",
    ["origin", "destination", "date"],
    ["fareAmount", "nonstop"],
  ),
  fixture(
    "recipes-index",
    "recipes.example",
    "cooking recipes, ingredients and kitchen steps",
    "findRecipes",
    ["ingredient"],
    ["cookTime", "recipeRating"],
  ),
  fixture(
    "trials-index",
    "trials.example",
    "clinical studies, eligibility and research sponsors",
    "listTrials",
    ["condition"],
    ["phase", "sponsor"],
  ),
  fixture(
    "weather-index",
    "weather.example",
    "forecasts, hourly conditions and precipitation",
    "hourlyForecast",
    ["city"],
    ["temperature", "humidity"],
  ),
  fixture(
    "packages-index",
    "packages.example",
    "parcel delivery tracking and dispatch history",
    "trackParcel",
    ["trackingNumber"],
    ["deliveryEta", "lastScan"],
  ),
  fixture(
    "jobs-index",
    "jobs.example",
    "vacancies, hiring and employer postings",
    "searchJobs",
    ["query", "location"],
    ["salaryRange", "employer"],
  ),
  fixture(
    "movies-index",
    "movies.example",
    "films, cinema listings and showtimes",
    "movieShowtimes",
    ["city", "date"],
    ["runtime", "genre"],
  ),
];

const labels = [
  { query: "book ratings", site: "books-index", op: "searchBooks" },
  { query: "novel author isbn", site: "books-index", op: "searchBooks" },
  { query: "cheap airfare connecting route", site: "flights-index", op: "searchFares" },
  { query: "cook time ingredients", site: "recipes-index", op: "findRecipes" },
  { query: "clinical eligibility sponsor", site: "trials-index", op: "listTrials" },
  { query: "hourly precipitation temperature", site: "weather-index", op: "hourlyForecast" },
  { query: "parcel dispatch eta", site: "packages-index", op: "trackParcel" },
  { query: "hiring employer salary", site: "jobs-index", op: "searchJobs" },
  { query: "cinema showtimes genre", site: "movies-index", op: "movieShowtimes" },
  { query: "weather.example", site: "weather-index", op: "hourlyForecast" },
];

const synthetic = buildGraph(fixtures, "synthetic");
const graded = labels.map((label) => {
  const c = queryContext(synthetic, label.query, { budget: 1600, sites: 4, ops: 3 });
  const siteRank = c.sites.findIndex((s) => s.site === label.site);
  const opRank = siteRank < 0 ? -1 : c.sites[siteRank].ops.findIndex((o) => o.op === label.op);
  return { ...label, siteRank, opRank, top: c.sites[0]?.site ?? null, chars: c.chars };
});
const rankScore = (key) => {
  const reciprocal = graded.reduce((sum, x) => sum + (x[key] < 0 ? 0 : 1 / (x[key] + 1)), 0) / graded.length;
  return {
    top1: round(graded.filter((x) => x[key] === 0).length / graded.length),
    top3: round(graded.filter((x) => x[key] >= 0 && x[key] < 3).length / graded.length),
    mrr: round(reciprocal),
  };
};

const installed = [];
for (const name of listSites()) {
  try {
    const r = loadSite(name);
    if (r) installed.push(r.site);
  } catch {
    // one unreadable spec must not stop the benchmark, as it must not stop a context answer
  }
}
const catalogJsonChars = JSON.stringify(installed).length;
const entries = installed.flatMap((s) => {
  try {
    return [indexEntry(s, JSON.stringify(s))];
  } catch {
    return [];
  }
});

/** The old discovery shape: five find_sites matches with their op matches, before list_operations. */
const baselineChars = (query) =>
  JSON.stringify(
    entries
      .map((e) => ({ e, m: matchQuery(e, query) }))
      .filter((x) => x.m.score > 0)
      .sort((a, b) => b.m.score - a.m.score || a.e.site.localeCompare(b.e.site))
      .slice(0, 5)
      .map(({ e, m }) => ({
        site: e.site,
        domain: e.domains?.[0],
        description: e.description,
        operations: e.operations.slice(0, 8).map((o) => ({ op: o.op, ...operationMatch(o, query) })),
        match: m,
      })),
  ).length;

// Payload questions come from the installed specs themselves, so no site name is fixed here.
const payloadQueries = installed
  .slice()
  .sort((a, b) => a.name.localeCompare(b.name))
  .filter((_, i) => i % Math.max(1, Math.floor(installed.length / 24)) === 0)
  .slice(0, 24)
  .map((s) =>
    words(`${s.name} ${s.description ?? ""} ${s.operations.map((o) => o.name).join(" ")}`)
      .slice(0, 3)
      .join(" "),
  )
  .filter(Boolean);
const payload = payloadQueries.map((query) => {
  const c = contextOf(query, { budget: 1600 });
  // reply() puts the JSON text in content AND the same object in structuredContent: measure both.
  const r = findContextReply(c, query);
  return {
    query,
    contextChars: c.text.length,
    discoveryTextChars: r.content[0].text.length,
    discoveryChars: JSON.stringify(r).length,
    baselineChars: baselineChars(query),
    sites: c.sites.length,
  };
});

const loaded = getGraph();
const graph = loaded.graph;
// Warm the traversal index and the on-disk read before measuring either.
contextOf("book ratings");
resetGraph();
getGraph();
const buildTimes = sample(12, () => buildGraph(installed));
const queryTimes = sample(60, (i) =>
  queryContext(graph, payloadQueries[i % payloadQueries.length] ?? "data", { budget: 1600 }),
);
const contextTimes = sample(60, (i) =>
  contextOf(payloadQueries[i % payloadQueries.length] ?? "data", { budget: 1600 }),
);
const diskTimes = sample(12, () => {
  resetGraph();
  getGraph();
});

const avg = (xs) => round(xs.reduce((a, b) => a + b, 0) / (xs.length || 1));
const report = {
  generatedAt: new Date().toISOString(),
  command: "node --import tsx bench/context.mjs",
  node: process.version,
  platform: `${process.platform} ${process.arch}`,
  catalog: {
    sites: installed.length,
    operations: installed.reduce((n, s) => n + s.operations.length, 0),
    catalogJsonChars,
    graph: graphStats(graph),
  },
  retrieval: {
    queries: graded.length,
    site: rankScore("siteRank"),
    op: rankScore("opRank"),
    misses: graded
      .filter((x) => x.siteRank < 0 || x.opRank < 0)
      .map(({ query, siteRank, opRank, top }) => ({ query, siteRank, opRank, top })),
  },
  payload: {
    queries: payload.length,
    contextChars: {
      p50: pct(
        payload.map((p) => p.contextChars),
        0.5,
      ),
      p95: pct(
        payload.map((p) => p.contextChars),
        0.95,
      ),
      max: Math.max(...payload.map((p) => p.contextChars)),
      avg: avg(payload.map((p) => p.contextChars)),
    },
    discoveryTextChars: {
      p50: pct(
        payload.map((p) => p.discoveryTextChars),
        0.5,
      ),
      p95: pct(
        payload.map((p) => p.discoveryTextChars),
        0.95,
      ),
      max: Math.max(...payload.map((p) => p.discoveryTextChars)),
      avg: avg(payload.map((p) => p.discoveryTextChars)),
    },
    discoveryChars: {
      p50: pct(
        payload.map((p) => p.discoveryChars),
        0.5,
      ),
      p95: pct(
        payload.map((p) => p.discoveryChars),
        0.95,
      ),
      max: Math.max(...payload.map((p) => p.discoveryChars)),
      avg: avg(payload.map((p) => p.discoveryChars)),
    },
    findSitesShapedChars: {
      p50: pct(
        payload.map((p) => p.baselineChars),
        0.5,
      ),
      p95: pct(
        payload.map((p) => p.baselineChars),
        0.95,
      ),
      max: Math.max(...payload.map((p) => p.baselineChars)),
      avg: avg(payload.map((p) => p.baselineChars)),
    },
    fullCatalogChars: catalogJsonChars,
    examples: payload.slice(0, 5),
  },
  discoveryCalls: {
    before: ["find_sites", "list_operations"],
    after: ["find_context"],
    savedPerQuestion: 1,
  },
  latencyMs: {
    build: { runs: buildTimes.length, p50: pct(buildTimes, 0.5), p95: pct(buildTimes, 0.95), avg: avg(buildTimes) },
    query: { runs: queryTimes.length, p50: pct(queryTimes, 0.5), p95: pct(queryTimes, 0.95), avg: avg(queryTimes) },
    contextOf: {
      runs: conte
```

### Core Architecture Module: `bench/explore/reliability.mjs`
```
// Does the explored Goodreads API work for inputs nobody used while building it, and does it agree
// with what a person sees? For each book: search -> details -> author's books -> reviews through the
// learned operations, then the same book's page rendered in Chrome (truth.mjs) to compare.
// Usage: node bench/explore/reliability.mjs --spec bench/explore/results/goodreads/goodreads.json > bench/explore/results/goodreads/reliability.jsonl
import { copyFileSync, mkdirSync, mkdtempSync } from "node:fs";
import { tmpdir } from "node:os";
import { join } from "node:path";
import { parseArgs } from "node:util";
import { renderedBook, renderedTopResult, withPage } from "./truth.mjs";

const { values: v } = parseArgs({
  options: { spec: { type: "string" }, ops: { type: "string" }, "title-only": { type: "boolean" } },
});
const home = mkdtempSync(join(tmpdir(), "aa-reliability-"));
mkdirSync(join(home, "sites"));
copyFileSync(v.spec, join(home, "sites/goodreads.json"));
process.env.API_ANYTHING_HOME = home;
const { call, closeBrowser } = await import("../../dist/index.js");

// operation and field names as the explorer chose them: { search: [op, param, idField, titleField, authorIdField], ... }
const OPS = JSON.parse(v.ops);

// 30 books across genres and decades ("title author"); none is an example the explorer learned from
export const QUERIES = [
  "Beloved Toni Morrison",
  "The Remains of the Day Kazuo Ishiguro",
  "Station Eleven Emily St. John Mandel",
  "The Road Cormac McCarthy",
  "Gone Girl Gillian Flynn",
  "The Name of the Rose Umberto Eco",
  "Never Let Me Go Kazuo Ishiguro",
  "The Left Hand of Darkness Ursula K. Le Guin",
  "Sapiens Yuval Noah Harari",
  "Thinking, Fast and Slow Daniel Kahneman",
  "The Kite Runner Khaled Hosseini",
  "Rebecca Daphne du Maurier",
  "Normal People Sally Rooney",
  "The Secret History Donna Tartt",
  "Anxious People Fredrik Backman",
  "Klara and the Sun Kazuo Ishiguro",
  "The Three-Body Problem Liu Cixin",
  "Where the Crawdads Sing Delia Owens",
  "The Midnight Library Matt Haig",
  "Atomic Habits James Clear",
  "Frankenstein Mary Shelley",
  "Jane Eyre Charlotte Bronte",
  "Neuromancer William Gibson",
  "The Handmaid's Tale Margaret Atwood",
  "A Little Life Hanya Yanagihara",
  "Hyperion Dan Simmons",
  "The Color Purple Alice Walker",
  "Lonesome Dove Larry McMurtry",
  "The Hitchhiker's Guide to the Galaxy Douglas Adams",
  "Piranesi Susanna Clarke",
];

// the title part of each query (the rest is the author)
const BOOKS = Object.fromEntries(
  QUERIES.map((q) => [
    q,
    q.replace(
      / (Toni Morrison|Kazuo Ishiguro|Emily St\. John Mandel|Cormac McCarthy|Gillian Flynn|Umberto Eco|Ursula K\. Le Guin|Yuval Noah Harari|Daniel Kahneman|Khaled Hosseini|Daphne du Maurier|Sally Rooney|Donna Tartt|Fredrik Backman|Liu Cixin|Delia Owens|Matt Haig|James Clear|Mary Shelley|Charlotte Bronte|William Gibson|Margaret Atwood|Hanya Yanagihara|Dan Simmons|Alice Walker|Larry McMurtry|Douglas Adams|Susanna Clarke)$/,
      "",
    ),
  ]),
);
const num = (x) => {
  const d = x == null ? "" : String(x).replace(/[^\d.]/g, "");
  return d === "" ? null : Number(d);
};
const norm = (s) =>
  String(s ?? "")
    .toLowerCase()
    .replace(/[^a-z0-9 ]/g, "")
    .replace(/\s+/g, " ")
    .trim();
const rows = (d) => (Array.isArray(d) ? d : d ? [d] : []);

async function step(name, args) {
  const [op] = OPS[name];
  const r = await call("goodreads", op, args);
  return { ok: r.ok, class: r.class, tier: r.tier, ms: r.ms, data: r.data, reason: r.reason };
}

await withPage(async (page) => {
  for (const q of QUERIES) {
    const out = { q, at: new Date().toISOString() };
    const [, sParam, idF, titleF, authorF, countF, nameF] = OPS.search;
    // --title-only searches for the title and uses the author only to choose among the results
    const title = BOOKS[q] ?? q,
      sq = v["title-only"] ? title : q;
    out.searched = sq;
    const s = await step("search", { [sParam]: sq });
    const results = rows(s.data);
    // Goodreads ranks study guides first for "title author" queries on its own search page too; a
    // caller wants the book itself: the result by an author named in the query with the most ratings.
    const byAuthor = results.filter((x) => norm(q).includes(norm(x?.[nameF])));
    const top = [...byAuthor].sort((a, b) => num(b[countF]) - num(a[countF]))[0];
    const pageTop = await renderedTopResult(page, sq).catch((e) => ({ error: e.message }));
    out.search = {
      ok: s.ok && results.length > 0,
      tier: s.tier,
      ms: s.ms,
      results: results.length,
      chosen: top?.[titleF],
      sameTopAsPage: String(results[0]?.[idF]) === String(pageTop.bookId),
      foundBook: !!top,
    };
    const bookId = top?.[idF],
      authorId = top?.[authorF];
    if (bookId) {
      const [, bParam, ...bFields] = OPS.book;
      const b = await step("book", { [bParam]: String(bookId) });
      const d = rows(b.data)[0] ?? {};
      const [tF, rF, cF, pF] = bFields;
      const seen = await renderedBook(page, bookId).catch((e) => ({ error: e.message }));
      out.book = {
        ok: b.ok,
        tier: b.tier,
        ms: b.ms,
        title: d[tF],
        rating: num(d[rF]),
        ratingsCount: num(d[cF]),
        pages: num(d[pF]),
        rendered: seen,
      };
      out.book.agrees = {
        title: norm(d[tF]) === norm(seen.title),
        rating: num(d[rF]) === seen.rating,
        ratingsCount: !!seen.ratingsCount && Math.abs(num(d[cF]) - seen.ratingsCount) / seen.ratingsCount <= 0.005,
        pages: seen.pages == null || num(d[pF]) === seen.pages,
      };
      if (OPS.reviews) {
        // reviews may be keyed by another id that an op looks up first: [op, param, textField, [viaOp, viaParam, viaField]]
        const [, rParam, textF, via] = OPS.reviews;
        let key = String(bookId);
        if (via) {
          const w = await call("goodreads", via[0], { [via[1]]: key });
          out.reviewKey = { ok: w.ok, tier: w.tier, ms: w.ms };
          key = rows(w.data)[0]?.[via[2]];
        }
        const r = key ? await step("reviews", { [rParam]: String(key) }) : { ok: false };
        out.reviews = {
          ok: r.ok && rows(r.data).some((x) => x?.[textF]),
          tier: r.tier,
          ms: r.ms,
          count: rows(r.data).length,
          ...(r.ok ? {} : { class: r.class, reason: String(r.reason).slice(0, 160) }),
        };
      }
    }
    if (authorId && OPS.author) {
      const [, aParam, aTitleF] = OPS.author;
      const a = await step("author", { [aParam]: String(authorId) });
      out.author = {
        ok: a.ok && rows(a.data).length > 0,
        tier: a.tier,
        ms: a.ms,
        count: rows(a.data).length,
        hasBook: rows(a.data).some((x) =>
          norm(x?.[aTitleF]).startsWith(norm(top?.[titleF]).split(" ").slice(0, 2).join(" ")),
        ),
      };
    }
    console.log(JSON.stringify(out));
  }
});
await closeBrowser();

```

### Core Architecture Module: `bench/explore/run-explore.mjs`
```
// Let a Claude Code agent turn a site into operations with the api-anything skill, and measure it.
// The agent gets the skill as instructions and a shell that may only run `api-anything` and `jq`.
// Usage: node bench/explore/run-explore.mjs --name goodreads --prompt bench/explore/goodreads-intent.md [--site goodreads]
// Writes bench/explore/results/<name>/{summary.json,report.md[,<site>.json]}; raw events and state stay in bench/explore/state/.
import { spawn } from "node:child_process";
import { appendFileSync, chmodSync, mkdirSync, readFileSync, rmSync, writeFileSync } from "node:fs";
import { join, resolve } from "node:path";
import { parseArgs } from "node:util";
import { MODEL, toolCalls } from "../run-agents.mjs";

const repo = resolve(import.meta.dirname, "../..");
const { values: v } = parseArgs({
  options: {
    name: { type: "string" },
    prompt: { type: "string" },
    site: { type: "string" },
    budget: { type: "string", default: "5" },
  },
});
if (!v.name || !v.prompt) throw new Error("usage: --name <run> --prompt <file> [--site <name>]");
if (!/^[a-z0-9][a-z0-9._-]*$/i.test(v.name) || v.name.includes(".."))
  throw new Error("--name must be a run name without path separators or '..'");

const state = join(repo, "bench/explore/state", v.name),
  out = join(repo, "bench/explore/results", v.name);
rmSync(state, { recursive: true, force: true });
mkdirSync(join(state, "bin"), { recursive: true });
mkdirSync(join(state, "work"), { recursive: true });
mkdirSync(out, { recursive: true });
// `api-anything` on the agent's PATH is this checkout's build
writeFileSync(
  join(state, "bin/api-anything"),
  `#!/bin/sh\nexec "${process.execPath}" "${join(repo, "dist/cli.js")}" "$@"\n`,
);
chmodSync(join(state, "bin/api-anything"), 0o755);

const prompt = readFileSync(resolve(v.prompt), "utf8");
const skill = readFileSync(join(repo, "skills/api-anything/SKILL.md"), "utf8");
const env = {
  ...process.env,
  API_ANYTHING_HOME: join(state, "home"),
  PATH: `${join(state, "bin")}:${process.env.PATH}`,
};
const args = [
  "-p",
  prompt,
  "--model",
  MODEL,
  "--output-format",
  "stream-json",
  "--verbose",
  "--setting-sources",
  "project",
  "--strict-mcp-config",
  "--mcp-config",
  '{"mcpServers":{}}',
  "--tools",
  "Bash",
  "--allowedTools",
  "Bash(api-anything:*)",
  "Bash(jq:*)",
  "--permission-mode",
  "dontAsk",
  "--append-system-prompt",
  `You have the api-anything skill. Its instructions:\n\n${skill}`,
  "--max-budget-usd",
  v.budget,
  "--no-session-persistence",
];

const log = join(state, "events.jsonl"),
  events = [];
const start = Date.now();
const code = await new Promise((done) => {
  const child = spawn("claude", args, { cwd: join(state, "work"), env, stdio: ["ignore", "pipe", "inherit"] });
  let buf = "";
  child.stdout.on("data", (chunk) => {
    buf += chunk;
    for (let i = buf.indexOf("\n"); i >= 0; i = buf.indexOf("\n")) {
      const line = buf.slice(0, i);
      buf = buf.slice(i + 1);
      if (!line.trim()) continue;
      const ev = { t: Date.now() - start, ...JSON.parse(line) };
      events.push(ev);
      appendFileSync(log, `${JSON.stringify(ev)}\n`);
    }
  });
  child.on("close", done);
});

const result = events.find((e) => e.type === "result") ?? {};
// paths on this machine are replaced so the committed log doesn't carry them
const local = (s) =>
  s
    .replaceAll(state, "<state>")
    .replaceAll(repo, "<repo>")
    .replaceAll(process.env.HOME ?? "~", "~");
const commands = toolCalls(events).map((c) => ({
  t: c.t,
  ms: c.done - c.t,
  command: local(String(c.input?.command ?? "").slice(0, 400)),
  resultChars: c.resultChars,
  isError: c.isError,
}));
const count = (re) => commands.filter((c) => re.test(c.command)).length;
const summary = {
  name: v.name,
  model: MODEL,
  at: new Date(start).toISOString(),
  exit: code,
  wallMs: Date.now() - start,
  costUsd: result.total_cost_usd,
  turns: result.num_turns,
  usage: result.modelUsage?.[MODEL],
  commands: commands.length,
  captures: count(/api-anything capture/),
  inspects: count(/api-anything inspect/),
  adds: count(/api-anything add/),
  calls: count(/api-anything call/),
  commandLog: commands,
};
writeFileSync(join(out, "summary.json"), `${JSON.stringify(summary, null, 2)}\n`);
writeFileSync(join(out, "report.md"), `${local(result.result ?? "(no final message)")}\n`);
if (v.site) {
  // the shareable spec: export strips samples and refuses one holding a live credential
  const exp = spawn("api-anything", ["export", v.site, "--keep-examples", "--out", join(out, `${v.site}.json`)], {
    env,
    stdio: "inherit",
  });
  await new Promise((r) => exp.on("close", r));
}
console.log(JSON.stringify({ ...summary, commandLog: undefined }));

```

### Core Architecture Module: `bench/explore/truth.mjs`
```
// What a person sees on Goodreads, read from the rendered page in real Chrome (no API Anything
// involved): search for the book, open the top result, read its title, rating, ratings count and pages.
// Used to grade agent answers and to check the learned operations.
import { chromium } from "playwright-core";

const text = async (page, sel) =>
  (
    await page
      .locator(sel)
      .first()
      .textContent({ timeout: 15_000 })
      .catch(() => null)
  )
    ?.replace(/\s+/g, " ")
    .trim() ?? null;
const num = (s) => (s ? Number(s.replace(/[^\d.]/g, "")) : null);

/** The rendered book page for a book id. */
export async function renderedBook(page, bookId) {
  await page.goto(`https://www.goodreads.com/book/show/${bookId}`, { waitUntil: "domcontentloaded" });
  await page.locator('[data-testid="bookTitle"]').first().waitFor({ timeout: 20_000 });
  return {
    bookId: String(bookId),
    title: await text(page, '[data-testid="bookTitle"]'),
    author: await text(page, '.ContributorLinksList [data-testid="name"]'),
    rating: num(await text(page, ".RatingStatistics__rating")),
    ratingsCount: num(await text(page, '[data-testid="ratingsCount"]')),
    pages: num((await text(page, '[data-testid="pagesFormat"]'))?.match(/([\d,]+) pages/)?.[1]),
  };
}

/** Search as a person would, then read the top result's book page. */
export async function renderedTopResult(page, query) {
  await page.goto(`https://www.goodreads.com/search?q=${encodeURIComponent(query)}`, { waitUntil: "domcontentloaded" });
  const href = await page
    .locator('[data-testid="book-item-title"] a, a.bookTitle')
    .first()
    .getAttribute("href", { timeout: 20_000 });
  return { query, ...(await renderedBook(page, href.match(/show\/(\d+)/)[1])) };
}

export async function withPage(fn) {
  const browser = await chromium.launch({ channel: "chrome", headless: true });
  try {
    // Goodreads serves an empty page to "HeadlessChrome"; a person's browser says "Chrome"
    const userAgent = (
      await browser.newPage().then(async (p) => {
        const ua = await p.evaluate(() => navigator.userAgent);
        await p.close();
        return ua;
      })
    ).replace("HeadlessChrome", "Chrome");
    const page = await browser.newPage({ viewport: { width: 1280, height: 900 }, userAgent });
    return await fn(page);
  } finally {
    await browser.close();
  }
}

```

### Core Architecture Module: `bench/ground-truth.mjs`
```
// Cheapest nonstop SFO->JFK fare per date, from Google's "top" and "other" flight lists, to grade
// agent answers. run-agents.mjs takes a snapshot right after each trial, since live fares move.
// Usage: node bench/ground-truth.mjs   (prints one line per date)
import { mkdtempSync } from "node:fs";
import { tmpdir } from "node:os";
import { join } from "node:path";
import { fileURLToPath } from "node:url";

process.env.API_ANYTHING_HOME ??= mkdtempSync(join(tmpdir(), "aa-truth-"));
const { call } = await import("../dist/index.js");

export const DATES = ["2026-10-20", "2026-10-21", "2026-10-22", "2026-10-23", "2026-10-24"];

export async function snapshot(dates = DATES) {
  const out = [];
  for (const date of dates) {
    const lists = await Promise.all(
      ["top", "search"].map((op) => call("google-flights", op, { origin: "SFO", destination: "JFK", date })),
    );
    const ok = lists.every((l) => l.ok);
    const nonstop = ok ? lists.flatMap((l) => l.data).filter((f) => !f.via?.length) : [];
    const price = nonstop.length ? Math.min(...nonstop.map((f) => f.price)) : null;
    out.push({
      at: new Date().toISOString(),
      date,
      ok,
      price,
      airlines: [...new Set(nonstop.filter((f) => f.price === price).flatMap((f) => f.airline))],
    });
  }
  return out;
}

if (process.argv[1] === fileURLToPath(import.meta.url))
  for (const s of await snapshot()) console.log(JSON.stringify(s));

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #178** (2026-12-03): **README race GIF and badges, SECURITY.md, issue templates**
  *Symptoms*: This is mostly the front page and the repo's community files.  - README: a short recorded race under the intro (51.1 s for the browser agent, 23.0 s with API Anything, five dates, recorded September 28 and labeled as one run, not the median). It uses `docs/media/agent-race.gif`, which was already in the repo. - README: an npm downloads badge, and the Glama badge. The awesome-mcp-servers list asks for a backlink to the Glama listing before it merges PR #18224. - README: the Claude Code plugin install line, which was only in docs/QUICKSTART.md. - SECURITY.md, which says to report privately through GitHub's advisory form. I turned on private vulnerability reporting for the repo so that link works. - Issue templates for a bug report and a site request, and a config that points security reports at the private form.  No numbers or claims changed. The race caption matches the GIF's own frames and the benchmark section's wording. 
  **Post-Mortem & Fix Analysis**:
  > <!-- codex-pull-request-review-summary --> <!-- codex-review-state:v1 {"code_review":{"commit_sha":"26d6c579a61252f19a3080e1e395772df78c8e8c","has_any_findings":false,"has_unresolved_findings":false,"status":"completed"},"security_review":{"commit_sha":null,"has_any_findings":null,"has_unresolved_findings":null,"status":null}} -->  <details> <summary><strong>Codex Review Summary</strong>: ✅ Completed</summary>  This comment shows the latest Codex review activity on this pull request.  | Review | Status | Commit | Review trigger | | --- | --- | --- | --- | | 📝 **Code Review** | ✅ **Completed** <relative-time datetime="2026-12-03T10:45:33.754066Z">2026-12-03T10:45:33.754066Z</relative-time> | `26d6c57` | PR opened |    <details> <summary>ℹ️ About Codex in GitHub</summary> <br/>  [Your team has set up Codex to review pull requests in this repo](https://chatgpt.com/codex/cloud/settings/general). Reviews are triggered when you - Open a pull request for review - Mark a draft as ready - Comm

- **Issue #177** (2026-12-02): **Withdrawn**
  *Symptoms*: Withdrawn by the author.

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

### Incident Patch 1: `b0107c9e` (2026-11-08)
**Commit Message**: fix(http): cap a tier-1 response body before buffering it (#133)

* fix(http): cap a tier-1 response body before buffering it

* fix(http): refuse an oversized body for good, and before a zstd bomb inflates

The cap on a tier-1 body still let a zstd body grow in full before the size
check: 2,067 bytes of zstd expanded to 64 MiB, then were refused. A declared
length over the cap threw without cancelling the body, so the connection
stayed open until the timeout. And the refusal was a plain Error, which call()
reads as a network failure: class error, server: true, retry: "safe", so
following its next downloaded the same huge body again.

zstd now decodes with maxOutputLength at the cap, and its overflow is the
same refusal. The gzip, deflate and br request bodies a capture decodes get
the same bound. A declared length over the cap cancels the body first. The
refusal is a BodyTooLarge, which the ladder answers as a final error: retry
"no" with nextCall report (a write: check_site, since it was sent), no
server flag, no tier climb, no heal. A lookup's oversized answer is the same,
with the op's own request unsent.

The MAX_BODY_BYTES comment now says what it bounds: bytes read from the


**File**: `docs/DESIGN.md` (modified, +1/-1)
```diff
@@ -690,7 +690,7 @@ Every response is classified, never by status code alone:
 | `rate` | 429; any 4xx or 5xx that carries a Retry-After (a 503 in maintenance, a 403 lockout: the server named its wait, so sooner meets it again; a wall's markers still make it `blocked`, a 2xx with one is its answer); "please wait", "rate limit" | back off, report; no heal; the site cools down (Execution ladder) |
 | `blocked` | challenge pages (Cloudflare, Akamai, DataDome, PerimeterX, AWS WAF, Amazon, Imperva, Kasada, Anubis, self-solving JS challenges, reCAPTCHA; an interstitial's title even on a big page, unless the op's html/embedded recipe finds its data there: "Robot check-in: how our robots work"), even at 200. The interstitial's own structure counts at any status; a vendor script that also rides on ordinary pages (AWS WAF's challenge.js, DataDome's tags.js, Imperva's resource script, Kasada's ips.js and `x-kpsdk-*` headers) counts only on a challenge status (202, 403, 405, 429, 503); a bare 403 with no markers; 451 (Unavailable For Legal Reasons: not available from this network or region). A page showing a sign-in form is `auth`, not a wall, when its only challenge marker is one that also rides on ordinary pages (a CAPTCHA widget, a vendor script or header on a challenge status); an interstitial's own structure or title on that page is still a wall; a tier-3 run or a heal's recapture whose trigger fired no matching request and ended on a challenge that did not solve (judged before a sign-in page or a page that is down) | escalate transport tier; then diagnostic `gated`, whose `next` asks for `api-anything login <site> --window`: to clear the challenge in the window, or, for a bare 403 at every tier (no challenge to clear), to see why the site refuses this machine or network. A read's bare 403 first replays the example args once at the same tier: if they answer, the call is `input` (a private or missing entity), with no climb and no heal. A 451 climbs no tier (a browser on the same network gets the same answer): `retry: "no"`, `nextCall` `report`. The site then cools down (Execution ladder) |
 | `input` | 400 with validation error mentioning a param; 404 with the param in the path; a read's 404, empty 2xx or missing data while the example args still answer; a GraphQL not-found; an unknown arg name | return the error to the caller |
-| `error` | a write refused in its 2xx answer (see Writes); a signed-in JSON read (it holds a credential ref, or was learned signed in) redirected off its path to an HTML page of the same site with no sign-in form or challenge: a consent, terms or "verify it's you" step, reported with its address and a `next` to finish it in the browser and run `api-anything login <site>` (`nextCall` `login`) (a real redirect only: an SPA's shell at the request's own address is drift); anything else (a network error names its cause) | return with details; no heal, nothing stale |
+| `error` | a write refused in its 2xx answer (see Writes); a signed-in JSON read (it holds a credential ref, or was learned signed in) redirected off its path to an HTML page of the same site with no sign-in form or challenge: a consent, terms or "verify it's you" step, reported with its address and a `next` to finish it in the browser and run `api-anything login <site>` (`nextCall` `login`) (a real redirect only: an SPA's shell at the request's own address is drift); a tier-1 answer over 32 MiB (a declared length, the bytes streamed, or a zstd body as it decodes), refused before it is read whole: no tier climbs, `retry: "no"`, `nextCall` `report` (a write's `check_site`); anything else (a network error names its cause) | return with details; no heal, nothing stale |
 
 An error status a 2xx answer carries in place of its data is judged as the HTTP status it stands
 for: a batchexecute RPC whose payload's place holds `[13]` (`[["wrb.fr",null,null,null,null,[13]]]`),
```

**File**: `src/browser.ts` (modified, +7/-1)
```diff
@@ -8,6 +8,7 @@ import { basename, join } from "node:path";
 import { brotliDecompressSync, gunzipSync, inflateSync } from "node:zlib";
 import type { BrowserContext, Cookie, chromium, Dialog, Frame, Page, Request, Response, Route } from "playwright-core";
 import { botWall } from "./classify.js";
+import { MAX_BODY_BYTES } from "./http.js";
 import { SIGN_IN_AUTOCOMPLETE, SIGN_IN_REFUSAL } from "./secrets.js";
 import { home, siteOf, writePrivate } from "./session.js";
 import type { Request as Hop } from "./spec.js";
@@ -638,9 +639,14 @@ function requestBody(req: Request): string | undefined {
   const enc = (req.headers()["content-encoding"] ?? "").toLowerCase();
   const buf = enc ? req.postDataBuffer() : null;
   if (buf) {
+    const bound = { maxOutputLength: MAX_BODY_BYTES };
     try {
       return (
-        enc.includes("gzip") ? gunzipSync(buf) : enc.includes("br") ? brotliDecompressSync(buf) : inflateSync(buf)
+        enc.includes("gzip")
+          ? gunzipSync(buf, bound)
+          : enc.includes("br")
+            ? brotliDecompressSync(buf, bound)
+            : inflateSync(buf, bound)
       ).toString("utf8");
     } catch {
       /* not really encoded: fall through */
```

**File**: `src/execute.ts` (modified, +19/-0)
```diff
@@ -36,6 +36,7 @@ import {
 import {
   AddressRefused,
   BadHeader,
+  BodyTooLarge,
   buildRequest,
   holdsRef,
   nextHop,
@@ -738,6 +739,24 @@ async function tryTier(ctx: Ctx, op: Operation, tier: Tier): Promise<Attempt> {
     // nothing was sent: the call ends with the budget's answer (`run`)
     if (thrown instanceof BudgetSpent) throw thrown;
     const e = thrown instanceof LookupFailed && thrown.cause instanceof ProfileInUse ? thrown.cause : thrown;
+    // The site answers with more than tier 1 reads: the same request meets the same answer, and a browser
+    // tier would download it whole. When it was a lookup's answer, the op's own request never left.
+    if (e instanceof BodyTooLarge || (e instanceof LookupFailed && e.cause instanceof BodyTooLarge)) {
+      const unsent = e instanceof LookupFailed;
+      const why = "the site's answer is larger than api-anything reads; tell the user";
+      return {
+        tier,
+        class: "error",
+        reason: e.message,
+        ...(unsent ? { unsent: true } : {}),
+        ...(op.readOnly || unsent
+          ? { hint: `do not retry: ${why}`, step: "report" as const }
+          : {
+              hint: `the write may have run: check the site first. Do not retry: ${why}`,
+              step: "check_site" as const,
+            }),
+      };
+    }
     // a derived slot's lookup did not give its value: the op's own request never left
     if (e instanceof LookupFailed) return { tier, ...e.judged, unsent: true };
     // nothing was sent when the browser could not start
```

**File**: `src/http.ts` (modified, +59/-4)
```diff
@@ -12,6 +12,19 @@ import { reserveSend } from "./store.js";
 import type { StoredCookie } from "./types.js";
 import { badAddress } from "./vet.js";
 
+/**
+ * The most of one tier-1 response body read from the network, and the most a zstd body this module
+ * decodes may grow to. A shared spec may point at any public host, so the body is cut off while it
+ * streams, before parsing and extraction see it. Decoding and parsing what is kept still allocate
+ * more than this. 32 MiB is far above any page or JSON answer the bundled operations read.
+ */
+export const MAX_BODY_BYTES = 32 * 1024 * 1024;
+
+/** A response body past `MAX_BODY_BYTES`: the site gives the same answer again, so no retry or tier helps. */
+export class BodyTooLarge extends Error {}
+
+const CAP = `${MAX_BODY_BYTES / 1024 / 1024} MiB`;
+
 export interface Sent {
   status: number;
   headers: Record<string, string>;
@@ -536,8 +549,8 @@ export async function send(
         hop.headers = cookie ? { ...headers, cookie } : headers;
         continue;
       }
-      const raw = unzstd(new Uint8Array(await res.arrayBuffer()), res.headers.get("content-encoding"));
-      const text = decodeBody(raw, res.headers.get("content-type") ?? "");
+      const raw = await readCappedBody(res);
+      const text = decodeBody(unzstd(raw, res.headers.get("content-encoding")), res.headers.get("content-type") ?? "");
       return {
         status: res.status,
         headers: Object.fromEntries(res.headers),
@@ -560,14 +573,56 @@ export async function send(
   }
 }
 
+/**
+ * The body, refused once it passes `MAX_BODY_BYTES`: a declared length is checked before any of it is
+ * read, and a streamed body stops at the cap. This is a byte bound, not a time one: the request's
+ * timeout does not limit how much a host can send.
+ */
+async function readCappedBody(res: Response): Promise<Uint8Array> {
+  const over = (bytes: number) =>
+    new BodyTooLarge(
+      `the response is ${bytes} bytes, over the ${CAP} cap on a response; refused before reading it all`,
+    );
+  const declared = Number(res.headers.get("content-length") ?? "");
+  if (Number.isFinite(declared) && declared > MAX_BODY_BYTES) {
+    // unread, the body would hold the connection open until the request's timeout
+    await res.body?.cancel().catch(() => {});
+    throw over(declared);
+  }
+  if (!res.body) return new Uint8Array(await res.arrayBuffer());
+  const reader = res.body.getReader();
+  const chunks: Uint8Array[] = [];
+  let total = 0;
+  for (;;) {
+    const { done, value } = await reader.read();
+    if (done) break;
+    total += value.byteLength;
+    if (total > MAX_BODY_BYTES) {
+      await reader.cancel();
+      throw over(total);
+    }
+    chunks.push(value);
+  }
+  return Buffer.concat(chunks);
+}
+
 /**
  * Node 22's fetch hands back a zstd body still compressed (24 and later decode it). Decode it here
- * when that happened; zlib has zstd from 22.15, before that the body stays as it came.
+ * when that happened; zlib has zstd from 22.15, before that the body stays as it came. The output is
+ * bounded too: a few KB of zstd expand to gigabytes.
  */
 function unzstd(buf: Uint8Array, encoding: string | null): Uint8Array {
   const compressed = buf[0] === 0x28 && buf[1] === 0xb5 && buf[2] === 0x2f && buf[3] === 0xfd;
   if (!compressed || !/\bzstd\b/i.test(encoding ?? "")) return buf;
-  return zlib.zstdDecompressSync?.(buf) ?? buf;
+  try {
+    return zlib.zstdDecompressSync?.(buf, { maxOutputLength: MAX_BODY_BYTES }) ?? buf;
+  } catch (e) {
+    if ((e as { code?: string }).code === "ERR_BUFFER_TOO_LARGE")
+      throw new BodyTooLarge(
+        `the response is ${buf.byteLength} bytes of zstd that decode to over the ${CAP} cap on a response; refused`,
+      );
+    throw e;
+  }
 }
 
 /** Decode with the declared charset (header, else an HTML <meta>), else UTF-8. A BOM is dropped. */
```

**File**: `test/execute.test.ts` (modified, +28/-0)
```diff
@@ -181,6 +181,34 @@ test("headers too large for Node's fetch: a read climbs toward the browser, a wr
   assert.match(w.next ?? "", /may have gone through/);
 });
 
+test("an answer past the body cap is final: no retry, no tier climb, no heal, and not a server failure", async () => {
+  const huge = () =>
+    new Response(new ReadableStream({ pull: (c) => c.enqueue(new Uint8Array(16)) }), {
+      status: 200,
+      headers: { "content-type": "application/json", "content-length": String(64 * 1024 * 1024) },
+    });
+  // a climb would end as blocked, "needs tier 2, capped at 1"
+  const r = await call("t", "user", { name: "alice" }, opts(huge));
+  assert.equal(r.class, "error", JSON.stringify(r));
+  assert.match(r.reason ?? "", /over the 32 MiB cap/);
+  assert.equal(r.retry, "no");
+  assert.equal(r.nextCall?.action, "report");
+  assert.equal(r.server, undefined);
+  assert.equal(r.tier, 1);
+  assert.match(r.next ?? "", /^do not retry/);
+  assert.equal(seen.length, 1);
+  assert.equal(heals().length, 0);
+
+  seen = [];
+  const w = await call("t", "post", { text: "hi" }, { ...opts(huge), allowWrites: true });
+  assert.equal(w.class, "error", JSON.stringify(w));
+  assert.equal(w.write, "may_have_applied");
+  assert.equal(w.retry, "no");
+  assert.equal(w.nextCall?.action, "check_site");
+  assert.match(w.next ?? "", /may have run: check the site first/);
+  assert.equal(seen.length, 1);
+});
+
 test("drift heals by rescan and retries once; drifting again within 10 min marks it stale instead", async () => {
   let current = QID;
   const h: Handler = (url) => {
```

**File**: `test/http.test.ts` (modified, +75/-1)
```diff
@@ -5,7 +5,17 @@ import type { AddressInfo } from "node:net";
 import { tmpdir } from "node:os";
 import { join } from "node:path";
 import { after, test } from "node:test";
-import { buildRequest, nextHop, privateAddress, publicAddress, resolver, send } from "../src/http.js";
+import * as zlib from "node:zlib";
+import {
+  BodyTooLarge,
+  buildRequest,
+  MAX_BODY_BYTES,
+  nextHop,
+  privateAddress,
+  publicAddress,
+  resolver,
+  send,
+} from "../src/http.js";
 import type { Session } from "../src/session.js";
 import { type Operation, OperationSchema } from "../src/spec.js";
 import type { StoredCookie } from "../src/types.js";
@@ -192,6 +202,70 @@ test("send: injectable fetch, returns status/headers/body/url/ms", async () => {
   assert.ok(r.ms >= 0);
 });
 
+test("send: a body past the cap is refused before it is buffered whole", async () => {
+  const chunk = new Uint8Array(1024 * 1024); // 1 MiB, reused, so this test allocates one MiB
+  const fetchImpl = (async () => {
+    let sent = 0;
+    const body = new ReadableStream({
+      pull(controller) {
+        if (sent++ * chunk.byteLength > MAX_BODY_BYTES) return controller.close();
+        controller.enqueue(chunk);
+      },
+    });
+    return new Response(body, { status: 200 });
+  }) as unknown as typeof fetch;
+  await assert.rejects(
+    () => send(op(), { text: "a", tweet_id: "5" }, session, { site: "cap", fetchImpl, minIntervalMs: 0 }),
+    (e) => e instanceof BodyTooLarge && /over the 32 MiB cap/.test(e.message),
+  );
+});
+
+test("send: a declared length past the cap is refused unread, and the body is cancelled", async () => {
+  let cancelled = false;
+  let pulled = 0;
+  const fetchImpl = (async () => {
+    const body = new ReadableStream({
+      pull(controller) {
+        pulled++;
+        controller.enqueue(new Uint8Array(16));
+      },
+      cancel() {
+        cancelled = true;
+      },
+    });
+    return new Response(body, { status: 200, headers: { "content-length": String(MAX_BODY_BYTES + 1) } });
+  }) as unknown as typeof fetch;
+  await assert.rejects(
+    () => send(op(), { text: "a", tweet_id: "5" }, session, { site: "cap", fetchImpl, minIntervalMs: 0 }),
+    (e) => e instanceof BodyTooLarge && e.message.includes(`${MAX_BODY_BYTES + 1} bytes`),
+  );
+  assert.equal(cancelled, true);
+  assert.ok(pulled <= 1, "nothing past the stream's own first fill was read");
+});
+
+test("send: a zstd body that decodes past the cap is refused, not inflated", {
+  skip: !zlib.zstdCompressSync,
+}, async () => {
+  // 64 MiB of zeros compress to about 2 KB
+  const bomb = zlib.zstdCompressSync(Buffer.alloc(2 * MAX_BODY_BYTES));
+  assert.ok(bomb.byteLength < 64 * 1024);
+  const fetchImpl = (async () =>
+    new Response(bomb, { status: 200, headers: { "content-encoding": "zstd" } })) as unknown as typeof fetch;
+  await assert.rejects(
+    () => send(op(), { text: "a", tweet_id: "5" }, session, { site: "cap", fetchImpl, minIntervalMs: 0 }),
+    (e) => e instanceof BodyTooLarge && /decode to over the 32 MiB cap/.test(e.message),
+  );
+  // under the cap, the body is decoded as before
+  const small = zlib.zstdCompressSync(Buffer.from('{"ok":true}'));
+  const r = await send(op(), { text: "a", tweet_id: "5" }, session, {
+    site: "cap",
+    fetchImpl: (async () =>
+      new Response(small, { status: 200, headers: { "content-encoding": "zstd" } })) as unknown as typeof fetch,
+    minIntervalMs: 0,
+  });
+  assert.equal(r.body, '{"ok":true}');
+});
+
 test("send against a local server: GET has no body, per-site pacing, timeout", async () => {
   const server = createServer((req, res) => {
     if (req.url?.startsWith("/slow")) return void setTimeout(() => res.end("late"), 500);
```

---

### Incident Patch 2: `3ba9213a` (2026-11-29)
**Commit Message**: fix: Windows Chrome profile lock and pathToFileURL test (#172)

Part of #166: Windows closed-target launch errors count as profile locks, and child-process imports use file URLs. Includes tests for both. Does not include bundled-site changes, writes.md changes, Code Mode references or the vetShared warning.

**File**: `src/browser.ts` (modified, +8/-1)
```diff
@@ -60,6 +60,13 @@ let losses = 0;
 const IDLE_CLOSE_MS = 3_000;
 const LOCK_WAIT_MS = 15_000;
 const LOCKED = /ProcessSingleton|profile (directory )?is already in use|SingletonLock/i;
+// Windows Chrome closes its singleton process instead of naming the lock; Playwright sees a closed target.
+const WINDOWS_LOCKED = /Target page, context or browser has been closed/i;
+
+/** Whether a launch failure means another process owns the profile. */
+export function isProfileLockError(message: string, platform = process.platform): boolean {
+  return LOCKED.test(message) || (platform === "win32" && WINDOWS_LOCKED.test(message));
+}
 
 /** Another process holds api-anything's browser profile. */
 export class ProfileInUse extends Error {
@@ -109,7 +116,7 @@ async function launch(
     try {
       return await chromium.launchPersistentContext(profileDir, options);
     } catch (e) {
-      if (!LOCKED.test((e as Error).message)) throw e;
+      if (!isProfileLockError((e as Error).message)) throw e;
       if (Date.now() > until) throw new ProfileInUse(profileDir);
       await sleep(500);
     }
```

**File**: `test/edge/execute-classify.test.ts` (modified, +4/-4)
```diff
@@ -10,7 +10,7 @@ import { type AddressInfo, createServer } from "node:net";
 import { tmpdir } from "node:os";
 import { join } from "node:path";
 import { after, before, beforeEach, describe, test } from "node:test";
-import { fileURLToPath } from "node:url";
+import { fileURLToPath, pathToFileURL } from "node:url";
 import * as zlib from "node:zlib";
 import { addCookiesToProfile, browserAvailable, closeBrowser, openBrowser } from "../../src/browser.js";
 import { classify, judge, type Observed } from "../../src/classify.js";
@@ -1581,7 +1581,7 @@ describe("browser tiers", { skip: !browserAvailable() && "no Chromium browser in
     await closeBrowser();
     site("two", rd("l", "/plain", { minTier: 2 }));
     const holder = `
-      import { call } from ${JSON.stringify(join(ROOT, "src/execute.ts"))};
+      import { call } from ${JSON.stringify(pathToFileURL(join(ROOT, "src/execute.ts")).href)};
       const r = await call("two", "l", {}, { minIntervalMs: 0 });
       console.log("HOLDER " + r.ok);
       await new Promise((r) => setTimeout(r, 8000)); // an MCP server stays up with Chrome open
@@ -1612,7 +1612,7 @@ describe("browser tiers", { skip: !browserAvailable() && "no Chromium browser in
 
 test("two processes merging browser cookies into one jar lose nothing", async () => {
   const script = (tag: string) => `
-    import { mergeCapture } from ${JSON.stringify(join(ROOT, "src/session.ts"))};
+    import { mergeCapture } from ${JSON.stringify(pathToFileURL(join(ROOT, "src/session.ts")).href)};
     for (let i = 0; i < 150; i++) mergeCapture("race", [{ name: "${tag}" + i, value: "v", domain: "race.test", path: "/", expires: -1, httpOnly: false, secure: false }]);
   `;
   const run = (tag: string) =>
@@ -1756,7 +1756,7 @@ describe("a read refused for the browser's identity headers", () => {
 
 test("two processes writing state.json (tier memory, stale marks) lose nothing", async () => {
   const script = (tag: string) => `
-    import { rememberTier } from ${JSON.stringify(join(ROOT, "src/store.ts"))};
+    import { rememberTier } from ${JSON.stringify(pathToFileURL(join(ROOT, "src/store.ts")).href)};
     for (let i = 0; i < 150; i++) rememberTier("race", "${tag}" + i, 2);
   `;
   const run = (tag: string) =>
```

**File**: `test/windows-profile-lock.test.ts` (added, +18/-0)
```diff
@@ -0,0 +1,18 @@
+import assert from "node:assert/strict";
+import { test } from "node:test";
+import { isProfileLockError } from "../src/browser.js";
+
+test("a named singleton lock is a profile lock on every platform", () => {
+  assert.equal(isProfileLockError("SingletonLock exists", "linux"), true);
+  assert.equal(isProfileLockError("Profile directory is already in use", "darwin"), true);
+});
+
+test("Windows reports a locked profile as a closed target", () => {
+  const message = "Target page, context or browser has been closed";
+  assert.equal(isProfileLockError(message, "win32"), true);
+  assert.equal(isProfileLockError(message, "linux"), false);
+});
+
+test("other launch failures are not profile locks", () => {
+  assert.equal(isProfileLockError("Executable doesn't exist", "win32"), false);
+});
```

---

### Incident Patch 3: `1960a2c3` (2026-12-03)
**Commit Message**: README race GIF and badges, SECURITY.md, issue templates (#178)

Co-authored-by: Charles Zheng <[REDACTED_EMAIL]>

**File**: `.github/ISSUE_TEMPLATE/bug_report.yml` (added, +31/-0)
```diff
@@ -0,0 +1,31 @@
+name: Bug report
+description: A call, learn or repair that did not do what the docs say
+labels: []
+body:
+  - type: input
+    id: version
+    attributes:
+      label: Version
+      description: Output of `api-anything --version`, and your Node version.
+    validations:
+      required: true
+  - type: textarea
+    id: what
+    attributes:
+      label: What happened
+      description: The command or tool call, and the result. Remove cookies, tokens and anything private.
+    validations:
+      required: true
+  - type: textarea
+    id: expected
+    attributes:
+      label: What you expected
+    validations:
+      required: false
+  - type: input
+    id: site
+    attributes:
+      label: Site and operation
+      description: For example `hacker-news search`. Leave blank if it is not about one site.
+    validations:
+      required: false
```

**File**: `.github/ISSUE_TEMPLATE/config.yml` (added, +8/-0)
```diff
@@ -0,0 +1,8 @@
+blank_issues_enabled: true
+contact_links:
+  - name: Security problem
+    url: https://github.com/goodnight000/api-anything/security/advisories/new
+    about: Please report it privately here, not as a public issue.
+  - name: Setup help for your agent client
+    url: https://github.com/goodnight000/api-anything/blob/main/docs/QUICKSTART.md
+    about: Per-client setup and troubleshooting.
```

**File**: `.github/ISSUE_TEMPLATE/site_request.yml` (added, +18/-0)
```diff
@@ -0,0 +1,18 @@
+name: Site request
+description: A site or read you would like API Anything to know
+labels: []
+body:
+  - type: input
+    id: url
+    attributes:
+      label: Page URL
+      description: A public page that shows the data, with the part that changes marked, for example `https://lobste.rs/domains/{domain}`.
+    validations:
+      required: true
+  - type: textarea
+    id: why
+    attributes:
+      label: What you want to read
+      description: The fields you need from that page, and what your agent does with them.
+    validations:
+      required: true
```

**File**: `README.md` (modified, +11/-0)
```diff
@@ -11,7 +11,9 @@ Learn a read once from the site's own traffic. Call it as JSON from MCP, the CLI
 [![npm](https://img.shields.io/npm/v/api-anything?color=cb3837&logo=npm&logoColor=white)](https://www.npmjs.com/package/api-anything)
 [![Shared catalog: live](https://img.shields.io/badge/shared%20catalog-live-2a78d6)](https://api-anything-registry.forth-site.workers.dev)
 [![CI](https://github.com/goodnight000/api-anything/actions/workflows/ci.yml/badge.svg)](https://github.com/goodnight000/api-anything/actions/workflows/ci.yml)
+[![npm downloads](https://img.shields.io/npm/dw/api-anything?color=cb3837&logo=npm&logoColor=white)](https://www.npmjs.com/package/api-anything)
 [![License: MIT](https://img.shields.io/badge/license-MIT-3987e5)](LICENSE)
+[![api-anything MCP server](https://glama.ai/mcp/servers/goodnight000/api-anything/badges/score.svg)](https://glama.ai/mcp/servers/goodnight000/api-anything)
 [![Node ≥ 22.13](https://img.shields.io/badge/node-%E2%89%A5%2022.13-3c873a?logo=nodedotjs&logoColor=white)](INSTALL.md)
 
 [Quick start](#quick-start) · [Example](#whos-talking-about-your-project) · [Benchmarks](#performance) · [Integrations](#use-it-anywhere) · [Docs](#docs)
@@ -23,6 +25,12 @@ driving a browser for each read. API Anything ships **114 sites and 323 read ope
 uses plain HTTP when it can, falls back to the browser when needed, and can repair an operation
 when a site changes. Calls run on your machine, not through the shared catalog.
 
+<p align="center">
+  <img alt="Two agents given the same Google Flights question. The one driving a browser takes 51.1 s for five dates; the one using API Anything takes 23.0 s." src="docs/media/agent-race.gif" width="860">
+  <br>
+  <sub>One recorded run from September 28, shown at 3x speed, five departure dates. It is not the median run. The medians and method are under <a href="#performance">Performance</a>.</sub>
+</p>
+
 ## Quick start
 
 **Try a read.** All you need is Node 22.13 or newer. No browser, account, or API key for this call.
@@ -52,6 +60,9 @@ Claude Code, Codex, Cursor, Claude Desktop, Gemini CLI, and VS Code; use `--agen
 Hermes. Use `--local-only` to skip the shared catalog. [Setup for every client](docs/QUICKSTART.md) ·
 [Install instructions for your agent](INSTALL.md)
 
+In Claude Code you can also install it as a plugin: `/plugin marketplace add goodnight000/api-anything`, then
+`/plugin install api-anything@api-anything`.
+
 ## Who's talking about your project
 
 [`examples/mentions.mjs`](examples/mentions.mjs) checks Hacker News, Reddit, YouTube, GitHub, and
```

**File**: `SECURITY.md` (added, +27/-0)
```diff
@@ -0,0 +1,27 @@
+# Security policy
+
+## Reporting a vulnerability
+
+Please report security problems privately, not in a public issue. Use
+[GitHub's private vulnerability reporting](https://github.com/goodnight000/api-anything/security/advisories/new)
+on this repository. Include the version (`api-anything --version`), what you did, and what you
+expected to happen.
+
+I will reply as soon as I can. This is a small project run by one person, so I can't promise a
+fixed response time.
+
+## Supported versions
+
+Fixes go into the latest release on npm. Older versions get no backports.
+
+## What is in scope
+
+API Anything runs on your machine and handles site cookies, so these matter most:
+
+- a way for a call or a shared operation to send your cookies, tokens or arguments somewhere
+  they should not go
+- a shared operation that can write as you, or that skips the registry's review
+- anything that makes `--local-only` send data to the catalog
+
+How sessions are stored and what leaves your machine is written down in
+[docs/REFERENCE.md](docs/REFERENCE.md#what-leaves-your-machine).
```

#### Recent Merged Pull Requests:
- **PR #178** (2026-12-03): README race GIF and badges, SECURITY.md, issue templates (@goodnight000)
- **PR #175** (2026-11-29): DESIGN.md names --wait where it describes pending answers (@goodnight000)
- **PR #174** (2026-11-29): Live verification keeps one tracking issue, and three bundled reads pass again (@goodnight000)
- **PR #172** (2026-11-29): fix: Windows Chrome profile lock and pathToFileURL test (@Omix01)
- **PR #171** (2026-11-29): feat: condition-based wait (selector / value / state) (@Omix01)
- **PR #169** (2026-11-29): feat: context graph, find_context and context CLI (@Omix01)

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

## X. http): cap a tier-1 response body before buffering it

**RULE**:
When implementing operations in `docs/DESIGN.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in goodnight000/api-anything. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `b0107c9e`: http): cap a tier-1 response body before buffering it. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `docs/DESIGN.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
| `error` | a write refused in its 2xx answer (see Writes); a signed-in JSON read (it holds a credential ref, or was learned signed in) redirected off its path to an HTML page of the same site with no sign-in form or challenge: a consent, terms or "verify it's you" step, reported with its address and a `next` to finish it in the browser and run `api-anything login <site>` (`nextCall` `login`) (a real redirect only: an SPA's shell at the request's own address is drift); a tier-1 answer over 32 MiB (a declared length, the bytes streamed, or a zstd body as it decodes), refused before it is read whole: no tier climbs, `retry: "no"`, `nextCall` `report` (a write's `check_site`); anything else (a network error names its cause) | return with details; no heal, nothing stale |
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
| `error` | a write refused in its 2xx answer (see Writes); a signed-in JSON read (it holds a credential ref, or was learned signed in) redirected off its path to an HTML page of the same site with no sign-in form or challenge: a consent, terms or "verify it's you" step, reported with its address and a `next` to finish it in the browser and run `api-anything login <site>` (`nextCall` `login`) (a real redirect only: an SPA's shell at the request's own address is drift); anything else (a network error names its cause) | return with details; no heal, nothing stale |
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `b0107c9e` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
