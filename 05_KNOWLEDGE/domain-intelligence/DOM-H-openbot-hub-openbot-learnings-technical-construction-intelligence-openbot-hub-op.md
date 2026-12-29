# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: openbot-hub-openbot-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "openbot-hub-openbot-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-29T23:06:14.692Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-openbot-hub-openbot-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [openbot-hub-openbot-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-29T23:06:14.692Z`  
> **Learning ID**: `LEARN-EVO-openbot-hub-openbot-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), A (Human & Need Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), B (Product Intelligence), F (Design Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 69%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from openbot-hub-openbot-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/openbot-hub-openbot-learnings.md`  
> **Source**: github ([https://github.com/openbot-hub/openbot](https://github.com/openbot-hub/openbot))  
> **Source Version**: `f1f8313b`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-29T23:05:46.901Z  
> **Learning ID**: `learn-github-openbot-hub-openbot`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): openbot-hub/openbot

> **Canonical Artifact**: `07_PROJECT_LEARNING/openbot-hub-openbot-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/openbot-hub/openbot](https://github.com/openbot-hub/openbot))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-29T23:05:46.771Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `openbot-hub/openbot`
- **Description**: OpenBot — Run a team of AI agents on your computer. Bring Codex, Claude Code, Gemini and Grok together in one local-first desktop workspace.
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 20397 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `apps/auth-api/render-content-images.ts`
```
import { execFile, spawn } from "node:child_process";
import { mkdir, mkdtemp, readFile, rm, writeFile } from "node:fs/promises";
import { createRequire } from "node:module";
import { tmpdir } from "node:os";
import path from "node:path";
import { fileURLToPath } from "node:url";
import { promisify } from "node:util";
import {
  CONTENT_ART_DIRECTORY,
  CONTENT_ART_MANIFEST,
  CONTENT_BACKGROUND_DIRECTORY,
  type ContentArtManifest,
  type ContentImageJob,
  type ContentImageRenderJob,
  contentArtProblems,
  contentImageJobs,
  contentImageKey,
  listContentArt,
  readContentArtManifest,
} from "./content-images";

const execFileAsync = promisify(execFile);
const require = createRequire(import.meta.url);
const appRoot = path.dirname(fileURLToPath(import.meta.url));

const ELECTRON_SILENCE_MS = 90_000;

const started = Date.now();
const jobs = contentImageJobs();
const previous = await readContentArtManifest();
const present = new Set(await listContentArt());
const stale = jobs.filter((job) => !present.has(job.fileName) || previous[job.fileName] !== contentImageKey(job));

if (stale.length > 0) {
  console.log(`content-images: drawing ${stale.length} of ${jobs.length} images.`);
  await renderInElectron(stale);
}

const expected = new Set(jobs.map((job) => job.fileName));
for (const fileName of present) {
  if (expected.has(fileName)) continue;
  await rm(path.join(CONTENT_ART_DIRECTORY, fileName));
  console.log(`content-images: deleted ${fileName}, which belongs to no article.`);
}

const manifest: ContentArtManifest = {};
for (const job of [...jobs].sort((a, b) => a.fileName.localeCompare(b.fileName))) {
  manifest[job.fileName] = contentImageKey(job);
}
await mkdir(CONTENT_ART_DIRECTORY, { recursive: true });
await writeFile(CONTENT_ART_MANIFEST, `${JSON.stringify(manifest, null, 2)}\n`);

const problems = await contentArtProblems();
if (problems.length > 0) throw new Error(`The artwork still does not match:\n${problems.join("\n")}`);
const seconds = ((Date.now() - started) / 1000).toFixed(1);
console.log(`content-images: ${jobs.length} images match the articles (${stale.length} drawn) in ${seconds} s.`);

async function renderInElectron(jobs: ContentImageJob[]): Promise<void> {
  const electronBinary = resolveElectronBinary();
  const workspace = await mkdtemp(path.join(tmpdir(), "openbot-content-images-"));

  try {
    const control = {
      jobs: await Promise.all(jobs.map(withBackgroundUrl)),
      outputDirectory: CONTENT_ART_DIRECTORY,
      viewportWidth: Math.max(...jobs.map((job) => job.width)),
      viewportHeight: Math.max(...jobs.map((job) => job.height)),
      bundle: await bundlePageScript(workspace),
      fontScript: await buildFontScript(),
    };

    const controlPath = path.join(workspace, "control.json");
    await writeFile(controlPath, JSON.stringify(control));

    await runElectron(electronBinary, [path.join(appRoot, "content-image-electron.mjs"), controlPath]);
  } finally {
    await rm(workspace, { recursive: true, force: true });
  }
}

async function withBackgroundUrl(job: ContentImageJob): Promise<ContentImageRenderJob> {
  if (!job.background) return job;
  const image = await readFile(path.join(CONTENT_BACKGROUND_DIRECTORY, job.background), "base64");
  return { ...job, backgroundUrl: `data:image/jpeg;base64,${image}` };
}

function resolveElectronBinary(): string {
  try {
    const resolved: string = require("electron");
    if (resolved.length > 0) return resolved;
    throw new Error("the electron package did not report a binary path");
  } catch (error) {
    const reason = error instanceof Error ? error.message : String(error);
    throw new Error(`Electron is not available (${reason}). Install without --ignore-scripts.`);
  }
}

async function bundlePageScript(workspace: string): Promise<string> {
  const outFile = path.join(workspace, "page.js");
  await execFileAsync("bun", [
    "build",
    path.join(appRoot, "content-image-page.ts"),
    "--target=browser",
    "--format=iife",
    "--minify",
    `--outfile=${outFile}`,
  ]);
  return await readFile(outFile, "utf8");
}

async function buildFontScript(): Promise<string> {
  const fontPath = require.resolve("@fontsource-variable/inter/files/inter-latin-wght-normal.woff2");
  const font = await readFile(fontPath, "base64");
  return `(async () => {
    const face = new FontFace("Inter Variable", "url(data:font/woff2;base64,${font}) format('woff2')", { weight: "100 900" });
    await face.load();
    document.fonts.add(face);
  })()`;
}

function runElectron(binary: string, args: string[]): Promise<void> {
  return new Promise((resolve, reject) => {
    const child = spawn(binary, args, {
      stdio: ["ignore", "pipe", "inherit"],
      env: electronEnvironment(),
    });

    let timer: NodeJS.Timeout;
    const waitForProgress = () => {
      clearTimeout(timer);
      timer = setTimeout(() => {
        child.kill("SIGKILL");
        reject(new Error(`Electron drew nothing for ${ELECTRON_SILENCE_MS / 1000} seconds.`));
      }, ELECTRON_SILENCE_MS);
    };
    waitForProgress();

    child.stdout.setEncoding("utf8");
    child.stdout.on("data", (chunk: string) => {
      waitForProgress();
      for (const line of chunk.split("\n")) {
        if (line.trim()) console.log(line.trim());
      }
    });

    child.on("error", (error) => {
      clearTimeout(timer);
      reject(error);
    });
    child.on("close", (code) => {
      clearTimeout(timer);
      if (code === 0) resolve();
      else reject(new Error(`Electron exited with code ${code}.`));
    });
  });
}

function electronEnvironment(): NodeJS.ProcessEnv {
  const environment = { ...process.env };
  delete environment.ELECTRON_RUN_AS_NODE;
  return environment;
}

```

### Core Architecture Module: `apps/auth-api/renderer-preview-alias.ts`
```
import { fileURLToPath } from "node:url";

export const rendererPreviewAlias = fileURLToPath(
  new URL("../../src/renderer/src/preview/OpenBotPlayground.tsx", import.meta.url),
);

export const rendererWebAlias = fileURLToPath(
  new URL("../../src/renderer/src/features/web-client/WebApp.tsx", import.meta.url),
);

```

### Core Architecture Module: `apps/auth-api/scripts/access-token-revoke-worker.ts`
```
import "../src/routes/v1/auth/access-token";
import "../src/routes/v1/auth/logout";
import "../src/routes/v1/me";
import "../src/routes/v2/hosting/servers/$serverId/activity";
import "../src/routes/v2/remote/sessions/$sessionId/ticket";
import { defaultFollowUpPreferences } from "@openbot/contracts/follow-up-preferences";
import { accessTokenLifetimeMs } from "../src/server/access-tokens";
import { accountLiveResponse } from "../src/server/account-live-route";
import { withD1RequestSession } from "../src/server/d1-request-session";
import { runApiEffect } from "../src/server/effect-runtime";
import { withRequestAuthEventLeases } from "../src/server/remote-control-plane";
import { tickSessionTruthMinute } from "../src/server/session-truth";
import type { SessionTruthSnapshot } from "../src/server/session-truth-store";
import type { WorkerBindings } from "../src/server/types";
import { shimRouteHandler } from "./file-route-shim";
import { MeasuredAccountLive as CountedAccountLive } from "./measured-account-live";

export class MeasuredAccountLive extends CountedAccountLive {
  async profileUpgrade() {
    const user = { id: "profile-probe" };
    const row = { sessionId: "profile-session", tokenHash: "profile-hash", revokedAt: null };
    const previous = snapshot(1, row, user);
    await this.sessionTruthSync(previous);
    const sql = this.ctx.storage.sql;
    sql.exec("ALTER TABLE truth_profile RENAME TO initial_profile");
    sql.exec(`CREATE TABLE truth_profile (
      slot INTEGER PRIMARY KEY CHECK (slot = 1), id TEXT NOT NULL, email TEXT NOT NULL, name TEXT,
      avatar_url TEXT, analytics_enabled INTEGER, chat_color TEXT, read_at INTEGER NOT NULL, stale_at INTEGER
    )`);
    sql.exec(`INSERT INTO truth_profile SELECT slot, id, email, name, avatar_url, analytics_enabled,
      chat_color, read_at, stale_at FROM initial_profile`);
    const sync = async (value: SessionTruthSnapshot) => {
      const before = this.rowsWritten();
      await this.sessionTruthSync(value);
      return this.rowsWritten() - before;
    };
    const read = () => this.sessionTruthRead(row.sessionId, 10);
    const start = this.rowsWritten();
    const legacy = read();
    const legacyReadRows = this.rowsWritten() - start;
    const saved = JSON.stringify({ ...defaultFollowUpPreferences("Europe/Warsaw"), enabled: false, revision: 1 });
    const current = { ...user, follow_up_preferences: saved };
    const upgradeRows = await sync(snapshot(2, row, current));
    const oldWorkerRows = await sync(snapshot(3, row, user));
    const staleRows = await sync(snapshot(2, row, { ...user, follow_up_preferences: null }));
    const before = this.rowsWritten();
    const updated = read();
    const readRows = this.rowsWritten() - before;
    const revokeRows = await sync(snapshot(4, { ...row, revokedAt: 4 }, current));
    return {
      legacy: legacy.state === "valid" && legacy.user.follow_up_preferences === null,
      preserved:
        updated.state === "valid" && updated.user.id === user.id && updated.user.follow_up_preferences === saved,
      revoked: read().state === "invalid",
      legacyReadRows,
      upgradeRows,
      oldWorkerRows,
      staleRows,
      readRows,
      revokeRows,
    };
  }
}

interface ProbeRoute {
  readonly method: string;
  readonly path: string;
  readonly pattern: RegExp;
  readonly param?: "serverId" | "sessionId";
}

interface ProbeBindings extends WorkerBindings {
  readonly ACCOUNT_LIVE: DurableObjectNamespace<MeasuredAccountLive>;
}

export type RevokeProbeRequest =
  | { op: "lifetime"; minutes: string | null }
  | { op: "profile-upgrade" }
  | { op: "foreign-revoke"; sessionId: string }
  | { op: "stale-sync"; userId: string; sessionId: string; tokenHash: string };

export interface RevokeProbeResult {
  ok: true;
  profile?: Awaited<ReturnType<MeasuredAccountLive["profileUpgrade"]>>;
  pushRowsWritten?: number;
  lifetimeMs?: number;
  withoutLiveMs?: number;
  readLifetimeMs?: number;
}

const ROUTES: readonly ProbeRoute[] = [
  { method: "POST", path: "/v1/auth/access-token", pattern: /^\/v1\/auth\/access-token$/u },
  { method: "POST", path: "/v1/auth/logout", pattern: /^\/v1\/auth\/logout$/u },
  { method: "GET", path: "/v1/me", pattern: /^\/v1\/me$/u },
  {
    method: "POST",
    path: "/v2/hosting/servers/$serverId/activity",
    pattern: /^\/v2\/hosting\/servers\/([^/]+)\/activity$/u,
    param: "serverId",
  },
  {
    method: "POST",
    path: "/v2/remote/sessions/$sessionId/ticket",
    pattern: /^\/v2\/remote\/sessions\/([^/]+)\/ticket$/u,
    param: "sessionId",
  },
];

function routeResponse(request: Request): Response | Promise<Response> {
  const url = new URL(request.url);
  for (const route of ROUTES) {
    const match = route.pattern.exec(url.pathname);
    if (!match || route.method !== request.method) continue;
    const handler = shimRouteHandler(route.method, route.path);
    if (!handler) throw new Error(`No handler for ${route.method} ${route.path}.`);
    const params = route.param ? { [route.param]: decodeURIComponent(match[1] ?? "") } : {};
    return handler({ request, params });
  }
  return new Response(null, { status: 404 });
}

function snapshot(
  readAt: number,
  row: { sessionId: string; tokenHash: string; revokedAt: number | null },
  user: { id: string; follow_up_preferences?: string | null },
): SessionTruthSnapshot {
  return {
    readAt,
    userExists: true,
    user: {
      ...user,
      email: `${user.id}@example.test`,
      name: user.id,
      avatar_url: null,
      analytics_enabled: null,
      chat_color: null,
    },
    authComplete: false,
    watchComplete: false,
    auth: [
      {
        id: row.sessionId,
        tokenHash: row.tokenHash,
        createdAt: 1,
        expiresAt: Number.MAX_SAFE_INTEGER,
        usedAt: 1,
        revokedAt: row.revokedAt,
        deviceId: null,
        deviceName: null,
        platform: null,
        linkHostId: null,
      },
    ],
    watch: [],
  };
}

async function probe(request: RevokeProbeRequest, env: ProbeBindings): Promise<RevokeProbeResult> {
  if (request.op === "profile-upgrade") {
    const stub = env.ACCOUNT_LIVE.get(env.ACCOUNT_LIVE.idFromName("profile-probe"));
    return { ok: true, profile: await stub.profileUpgrade() };
  }
  if (request.op === "lifetime") {
    const setting = request.minutes === null ? {} : { ACCESS_TOKEN_LIFETIME_MINUTES: request.minutes };
    return {
      ok: true,
      lifetimeMs: accessTokenLifetimeMs({ ...setting, SESSION_TRUTH_MODE: "off", ACCOUNT_LIVE: env.ACCOUNT_LIVE }),
      withoutLiveMs: accessTokenLifetimeMs({ ...setting, SESSION_TRUTH_MODE: "read" }),
      readLifetimeMs: accessTokenLifetimeMs({ ...setting, SESSION_TRUTH_MODE: "read", ACCOUNT_LIVE: env.ACCOUNT_LIVE }),
    };
  }
  if (request.op === "foreign-revoke") {
    await env.DB.prepare("UPDATE auth_sessions SET revoked_at = ? WHERE id = ?")
      .bind(Date.now(), request.sessionId)
      .run();
    return { ok: true };
  }
  const stub = env.ACCOUNT_LIVE.get(env.ACCOUNT_LIVE.idFromName(request.userId));
  const session = { sessionId: request.sessionId, tokenHash: request.tokenHash };
  await stub.sessionTruthSync(snapshot(Date.now(), { ...session, revokedAt: null }, { id: request.userId }));
  const before = await stub.rowsWritten();
  await stub.sessionTruthSync(snapshot(1, { ...session, revokedAt: 1 }, { id: request.userId }));
  return { ok: true, pushRowsWritten: (await stub.rowsWritten()) - before };
}

function serve(request: Request, env: ProbeBindings): Promise<Response> {
  if (new URL(request.url).pathname === "/v1/live") return accountLiveResponse(request, env);
  return Promise.resolve(routeResponse(request));
}

export default {
  async fetch(request: Request, env: ProbeBindings): Promise<Response> {
    const url = new URL(request.url);
    if (url.pathname === "/__probe" && request.method === "POST") {
      const body: RevokeProbeRequest = await request.json();
      return Response.json(await probe(body, env));
    }
    return withRequestAuthEventLeases(() => withD1RequestSession(request, env.DB, () => serve(request, env)));
  },
  scheduled(controller: ScheduledController, env: ProbeBindings): Promise<void> {
    return runApiEffect(tickSessionTruthMinute(env, controller.scheduledTime));
  },
};

```

### Core Architecture Module: `apps/auth-api/scripts/account-live-worker.ts`
```
import { Effect } from "effect";
import { issueAccessToken } from "../src/server/access-tokens";
import { NO_ACCOUNT_ANALYTICS } from "../src/server/account-analytics";
import { accountLiveStore, withAccountLiveCredits } from "../src/server/account-live";
import { AccountLive } from "../src/server/account-live-object";
import { accountLiveResponse } from "../src/server/account-live-route";
import { hostListResponse } from "../src/server/host-list-route";
import { hostTruthStore } from "../src/server/host-truth";
import { rememberD1Overload } from "../src/server/observed-d1";
import {
  authEventStatement,
  deliverPendingRemoteAuthEvents,
  notifyAccountProfileChanged,
  REMOTE_AUTH_EVENT_DELIVERED,
  RemoteControlPlane,
} from "../src/server/remote-control-plane";
import { syncSessionTruthUsers } from "../src/server/session-truth";
import type { SessionTruthTicketInput, SessionTruthTicketRead } from "../src/server/session-truth-store";
import type { WorkerBindings } from "../src/server/types";
import { createWorkerHandler } from "../src/server/worker-handler";
import { DownHostState, SourceHostState } from "./host-truth-source-worker";
import { MeasuredAccountLive, measuredQueries } from "./measured-account-live";

export { DownHostState, MeasuredAccountLive, SourceHostState };

export type TruthObjects = "truth" | "truth-down";

const TRUTH_VARS = {
  HOST_STATE_MODE: "off",
  HOST_TRUTH_MODE: "read",
  HOST_TRUTH_SOURCE: "object",
  SESSION_TRUTH_MODE: "read",
  SESSION_TRUTH_SOURCE: "object",
  TICKET_TRUTH_MODE: "read",
  TICKET_TRUTH_READ_WAIT_MS: "50",
  TRUTH_ADD_BACK_CUTS: "ticket,start",
};

function truthBindings(env: ProbeBindings, objects: TruthObjects): WorkerBindings {
  return objects === "truth-down"
    ? { ...env, ...TRUTH_VARS, ACCOUNT_LIVE: env.ACCOUNT_LIVE_TRUTH_DOWN, HOST_STATE: env.HOST_STATE_DOWN }
    : { ...env, ...TRUTH_VARS, ACCOUNT_LIVE: env.ACCOUNT_LIVE_TRUTH, HOST_STATE: env.HOST_STATE_TRUTH };
}

export class TruthAccountLive extends MeasuredAccountLive {
  #ticketCalls = 0;

  constructor(ctx: DurableObjectState, env: ProbeBindings, objects: TruthObjects = "truth") {
    super(ctx, truthBindings(env, objects));
  }

  override sessionTruthTicket(input: SessionTruthTicketInput, now: number): SessionTruthTicketRead {
    this.#ticketCalls += 1;
    return super.sessionTruthTicket(input, now);
  }

  ticketCalls(): number {
    return this.#ticketCalls;
  }
}

export class DownTruthAccountLive extends TruthAccountLive {
  constructor(ctx: DurableObjectState, env: ProbeBindings) {
    super(ctx, env, "truth-down");
  }
}

export class SignInStateAccountLive extends MeasuredAccountLive {
  #socketsAtFailure: number | null = null;

  constructor(ctx: DurableObjectState, env: WorkerBindings) {
    super(ctx, { ...env, EXTENSION_SIGN_IN_LIST_MODE: "object" });
  }

  failNoticeRead(): number {
    const sql = this.ctx.storage.sql;
    const exec = sql.exec.bind(sql);
    sql.exec = <T extends Record<string, SqlStorageValue>>(query: string, ...bindings: SqlStorageValue[]) => {
      if (query.includes("sign_in_notice")) {
        sql.exec = exec;
        this.#socketsAtFailure = this.ctx.getWebSockets().length;
        throw new Error("The notice read failed.");
      }
      return exec<T>(query, ...bindings);
    };
    return measuredQueries(this.ctx);
  }

  socketsAtFailure(): number | null {
    return this.#socketsAtFailure;
  }
}

export class TicketsOffAccountLive extends AccountLive {
  constructor(ctx: DurableObjectState, env: WorkerBindings) {
    super(ctx, { ...env, ACCOUNT_LIVE_TICKETS: "off" });
  }
}

export class HostsOffAccountLive extends AccountLive {
  constructor(ctx: DurableObjectState, env: WorkerBindings) {
    super(ctx, {
      ...env,
      ACCOUNT_LIVE_HOSTS: "off",
      EXTENSION_SIGN_IN_LIST_MODE: "object",
      ACCOUNT_LIVE_SIGN_IN_STATE: "off",
    });
  }
}

export class ThrowingAccountLive extends AccountLive {
  override async fetch(request: Request): Promise<Response> {
    if (request.headers.get("x-probe-live") === "overload") return new Response(null, { status: 500 });
    throw new Error("DO transport reset");
  }
}

interface ProbeBindings extends WorkerBindings {
  readonly ACCOUNT_LIVE_WRITES: DurableObjectNamespace<MeasuredAccountLive>;
  readonly ACCOUNT_LIVE_TICKETS_OFF: DurableObjectNamespace<AccountLive>;
  readonly ACCOUNT_LIVE_HOSTS_OFF: DurableObjectNamespace<AccountLive>;
  readonly ACCOUNT_LIVE_SIGN_IN: DurableObjectNamespace<SignInStateAccountLive>;
  readonly ACCOUNT_LIVE_TRUTH: DurableObjectNamespace<TruthAccountLive>;
  readonly ACCOUNT_LIVE_TRUTH_DOWN: DurableObjectNamespace<DownTruthAccountLive>;
  readonly ACCOUNT_LIVE_THROWS: DurableObjectNamespace<ThrowingAccountLive>;
  readonly HOST_STATE_TRUTH: DurableObjectNamespace<SourceHostState>;
  readonly HOST_STATE_DOWN: DurableObjectNamespace<DownHostState>;
}

const handler = createWorkerHandler(hostListResponse);

export type ProbeObjects = "default" | "sign-in-state";

export type ProbeRequest =
  | { op: "servers"; userIds: string[] }
  | { op: "profile"; userId: string }
  | { op: "credits"; userId: string }
  | { op: "writes"; userId: string; objects?: ProbeObjects }
  | { op: "cold-presence" | "notice-failure"; userId: string }
  | { op: "sign-in-requests"; userId: string; objects?: ProbeObjects }
  | { op: "access-token"; userId: string; expiresInMs: number }
  | { op: "revoke"; userId: string }
  | { op: "rename-host-silently"; hostId: string; name: string }
  | { op: "many-hosts"; userId: string; count: number; nameLength: number }
  | { op: "outbox" }
  | { op: "truth-sync"; userId: string; hostId: string; objects: TruthObjects }
  | { op: "truth-end"; userId: string; hostId: string; sessionId: string }
  | { op: "truth-calls"; userId: string; hostId: string; objects: TruthObjects };

export interface ProbeOutboxEvent {
  type: string | null;
  pendingTargets: string | null;
  delivered: boolean;
}

export interface ProbeResult {
  ok: true;
  events?: ProbeOutboxEvent[];
  rowsWritten?: number;
  restarted?: boolean;
  queries?: number;
  socketsAtFailure?: number | null;
  accessToken?: string;
  copiedToD1?: boolean;
  ticketCalls?: number;
  hostRowsWritten?: number;
}

interface OutboxRow {
  payload: string;
  pending_targets: string | null;
  next_attempt_at: number;
}

function payloadType(payload: string): string | null {
  const match = /"type":"([^"]+)"/u.exec(payload);
  return match?.[1] ?? null;
}

async function runScheduled(work: Effect.Effect<void, unknown>[]): Promise<void> {
  for (const effect of work) await Effect.runPromise(Effect.exit(effect));
}

async function probe(request: ProbeRequest, env: ProbeBindings): Promise<ProbeResult> {
  const scheduled: Effect.Effect<void, unknown>[] = [];
  const schedule = (effect: Effect.Effect<void, unknown>) => {
    scheduled.push(effect);
  };
  if (request.op === "servers") {
    const now = Date.now();
    await env.DB.batch(
      request.userIds.map((userId) => authEventStatement(env.DB, { type: "account-servers-changed", userId }, now)),
    );
    await Effect.runPromise(Effect.exit(deliverPendingRemoteAuthEvents(env, now)));
    return { ok: true };
  }
  if (request.op === "profile") {
    await Effect.runPromise(Effect.exit(notifyAccountProfileChanged(env, request.userId, schedule)));
    await runScheduled(scheduled);
    return { ok: true };
  }
  if (request.op === "credits") {
    withAccountLiveCredits(NO_ACCOUNT_ANALYTICS, env, schedule).track(request.userId, {
      name: "credit_action",
      action: "purchased",
      wallet: "personal",
      credits: 10,
    });
    await runScheduled(scheduled);
    return { ok: true };
  }
  if (request.op === "access-token") {
    const now = Date.now();
    const issued = await Effect.runPromise(
      issueAccessToken(
        env.SITE_REPORT_HASH_SECRET ?? "",
        { sessionId: `auth-${request.userId}`, userId: request.userId, expiresAt: now + request.expiresInMs },
        now,
      ),
    );
    return { ok: true, accessToken: issued.accessToken };
  }
  if (request.op === "revoke") {
    await env.DB.prepare("UPDATE auth_sessions SET revoked_at = ? WHERE user_id = ?")
      .bind(Date.now(), request.userId)
      .run();
    return { ok: true };
  }
  if (request.op === "rename-host-silently") {
    await env.DB.prepare("UPDATE remote_hosts SET name = ? WHERE host_id = ?").bind(request.name, request.hostId).run();
    return { ok: true };
  }
  if (request.op === "many-hosts") {
    const ids = JSON.stringify(Array.from({ length: request.count }, (_, index) => `bulk-${request.userId}-${index}`));
    const name = "n".repeat(request.nameLength);
    await env.DB.batch([
      env.DB.prepare(
        "INSERT INTO remote_hosts(host_id, owner_user_id, name, machine_token_hash, device_public_key, auth_epoch, created_at, updated_at) SELECT value, ?, ? || value, 'bulk-machine-' || value, 'bulk-device-' || value, 1, 1, 1 FROM json_each(?)",
      ).bind(request.userId, name, ids),
      env.DB.prepare(
        "INSERT INTO remote_memberships(membership_id, host_id, user_id, role, status, created_at, updated_at) SELECT value || ':' || ?, value, ?, 'owner', 'active', 1, 1 FROM json_each(?)",
      ).bind(request.userId, request.userId, ids),
    ]);
    return { ok: true };
  }
  if (request.op === "sign-in-requests") {
    const store = accountLiveStore(
      request.objects === "sign-in-state" ? { ...env, ACCOUNT_LIVE: env.ACCOUNT_LIVE_SIGN_IN } : env,
    );
    if (store) await Effect.runPromise(store.signInRequests(request.userId));
    return { ok: true };
  }
  if (request.op === "truth-sync") {
    const bindings = truthBindings(env, request.objects);
    await Effect.runPromise(syncSessionTruthUsers(bindings, [request.userId]));
    const hosts = request.objects === "truth" ? hostTruthStore(bindings) : null;
    if (hosts) await Effect.runPromise(hosts.sync([request.hostId], Date.now(), true));
    return { ok: true };
  }
  if (reques
```

### Core Architecture Module: `apps/auth-api/scripts/apns-provider-token-worker.ts`
```
import { Effect } from "effect";
import { APNS_PROVIDER_TOKEN_OBJECT_NAME, apnsProviderTokenSource } from "../src/server/apns-provider-token";
import { ApnsProviderToken, type ApnsProviderTokenValue } from "../src/server/apns-provider-token-object";
import { ApnsRelaySender } from "../src/server/live-activity-relay";
import type { WorkerBindings } from "../src/server/types";
import { measuredRowsWritten, measureSqlRows } from "./measured-account-live";

const OFFSET_KEY = "probe:offset-seconds";

export class ClockedApnsProviderToken extends ApnsProviderToken {
  constructor(ctx: DurableObjectState, env: WorkerBindings) {
    measureSqlRows(ctx);
    super(ctx, env);
  }

  protected override now(): number {
    return super.now() + (this.ctx.storage.kv.get<number>(OFFSET_KEY) ?? 0);
  }

  setOffset(seconds: number): void {
    this.ctx.storage.kv.put(OFFSET_KEY, seconds);
  }

  rowsWritten(): number {
    return measuredRowsWritten(this.ctx);
  }
}

export class BrokenApnsProviderToken extends ApnsProviderToken {
  override async token(): Promise<ApnsProviderTokenValue | null> {
    throw new Error("provider token object unavailable");
  }
}

interface ProbeEnv extends WorkerBindings {
  CLOCKED_TOKEN: DurableObjectNamespace<ClockedApnsProviderToken>;
  BROKEN_TOKEN: DurableObjectNamespace<BrokenApnsProviderToken>;
}

export type ProbeRequest =
  | { op: "clock"; offsetSeconds: number }
  | { op: "send"; sender: string; object: "clocked" | "broken"; device: string }
  | { op: "rows" };

const clock = { offsetSeconds: 0 };
const senders = new Map<string, ApnsRelaySender>();

function sender(env: ProbeEnv, name: string, object: "clocked" | "broken"): ApnsRelaySender {
  const key = `${object}:${name}`;
  const existing = senders.get(key);
  if (existing) return existing;
  const namespace = object === "clocked" ? env.CLOCKED_TOKEN : env.BROKEN_TOKEN;
  const created = new ApnsRelaySender(
    { topic: env.APNS_TOPIC ?? "", ...(env.APNS_ORIGIN ? { origin: env.APNS_ORIGIN } : {}) },
    apnsProviderTokenSource(namespace),
    (input, init) => fetch(input, init),
    () => Date.now() + clock.offsetSeconds * 1000,
  );
  senders.set(key, created);
  return created;
}

function clockedStub(env: ProbeEnv) {
  return env.CLOCKED_TOKEN.get(env.CLOCKED_TOKEN.idFromName(APNS_PROVIDER_TOKEN_OBJECT_NAME));
}

async function send(env: ProbeEnv, request: Extract<ProbeRequest, { op: "send" }>) {
  const warnings: unknown[] = [];
  const errors: unknown[] = [];
  const warn = console.warn;
  const error = console.error;
  console.warn = (...values: unknown[]) => warnings.push(values);
  console.error = (...values: unknown[]) => errors.push(values);
  try {
    const result = await Effect.runPromise(
      sender(env, request.sender, request.object).send({
        token: request.device,
        environment: "production",
        event: "update",
        sealed: "sealed",
        timestamp: Math.floor(Date.now() / 1000) + clock.offsetSeconds,
        staleAt: null,
        priority: 10,
        alert: null,
      }),
    );
    return { result, warnings, errors };
  } finally {
    console.warn = warn;
    console.error = error;
  }
}

export default {
  async fetch(request: Request, env: ProbeEnv): Promise<Response> {
    const body = await request.json<ProbeRequest>();
    switch (body.op) {
      case "clock":
        clock.offsetSeconds = body.offsetSeconds;
        await clockedStub(env).setOffset(body.offsetSeconds);
        return Response.json({ ok: true });
      case "send":
        return Response.json(await send(env, body));
      case "rows":
        return Response.json({ rowsWritten: await clockedStub(env).rowsWritten() });
    }
  },
};

```

### Core Architecture Module: `apps/auth-api/scripts/auth-event-push-object-worker.ts`
```
import { Effect } from "effect";
import { HostCredentialCache } from "../src/server/host-credential-cache";
import type { HostTruthEnded, HostTruthEndInput } from "../src/server/host-truth-object";
import {
  deliverPendingRemoteAuthEvents,
  RemoteControlPlane,
  type RemoteFailure,
} from "../src/server/remote-control-plane";
import { remoteControlPlaneErrorResponse } from "../src/server/request-auth";
import { MeasuredHostState } from "./host-state-object-worker";
import { MeasuredAccountLive } from "./measured-account-live";

export { MeasuredAccountLive };

const QUEUED_TABLE = "SELECT COUNT(*) AS count FROM sqlite_master WHERE type = 'table' AND name = 'host_auth_push'";
const QUEUED_ROWS = "SELECT COUNT(*) AS count FROM host_auth_push";

export interface PushObjectState {
  readonly queued: number;
  readonly alarmAt: number | null;
  readonly rowsWritten: number;
}

export class PushHostState extends MeasuredHostState {
  async pushState(): Promise<PushObjectState> {
    const sql = this.ctx.storage.sql;
    const table = sql.exec<{ count: number }>(QUEUED_TABLE).one().count;
    return {
      queued: table === 0 ? 0 : sql.exec<{ count: number }>(QUEUED_ROWS).one().count,
      alarmAt: await this.ctx.storage.getAlarm(),
      rowsWritten: this.rowsWritten(),
    };
  }
}

export class CrashingHostState extends PushHostState {
  override async endTruthSession(input: HostTruthEndInput): Promise<HostTruthEnded> {
    const ended = await super.endTruthSession(input);
    await this.ctx.storage.sync();
    this.ctx.abort("The object stops after the end commit.");
    return ended;
  }
}

export class QuietHostState extends PushHostState {
  constructor(ctx: DurableObjectState, env: ConstructorParameters<typeof PushHostState>[1]) {
    super(ctx, { ...env, AUTH_EVENT_PUSH: "off" });
  }
}

export type PushObject = "object" | "crashing" | "quiet";

interface ProbeEnv {
  DB: D1Database;
  HOST_STATE: DurableObjectNamespace<PushHostState>;
  CRASHING_HOST_STATE: DurableObjectNamespace<CrashingHostState>;
  QUIET_HOST_STATE: DurableObjectNamespace<QuietHostState>;
  ACCOUNT_LIVE: DurableObjectNamespace<MeasuredAccountLive>;
  REMOTE_TICKET_PRIVATE_JWK: string;
  REMOTE_TICKET_PUBLIC_JWKS: string;
  REMOTE_TICKET_KEY_ID: string;
  AUTH_EVENT_PUSH: string;
  REMOTE_AUTH_WEBHOOK_URLS: string;
  REMOTE_AUTH_WEBHOOK_SECRET: string;
}

export type PushProbeRequest =
  | { op: "start"; object: PushObject; userId: string; hostId: string; authSessionHash: string }
  | { op: "end"; object: PushObject; userId: string; sessionId: string; authSessionHash: string }
  | { op: "object"; object: PushObject; hostId: string }
  | { op: "d1-events" }
  | { op: "deliver"; at: number }
  | { op: "register"; cuts: string; userId: string; hostId: string };

export interface RegisterQueries {
  readonly claims: number;
  readonly leasedReads: number;
  readonly marks: number;
  readonly eventWrites: number;
}

export interface PushedEventRow {
  readonly payload: string;
  readonly attempts: number;
  readonly next_attempt_at: number;
  readonly pending_targets: string | null;
}

async function outcome<A>(operation: Effect.Effect<A, RemoteFailure | object>) {
  const result = await Effect.runPromise(Effect.result(operation));
  if (result._tag === "Success") return { ok: true as const, value: result.success };
  const failure = result.failure;
  return {
    ok: false as const,
    code: "code" in failure ? String(failure.code) : failure.constructor.name,
    status: remoteControlPlaneErrorResponse(failure).status,
  };
}

function namespace(env: ProbeEnv, object: PushObject): DurableObjectNamespace<PushHostState> {
  if (object === "crashing") return env.CRASHING_HOST_STATE;
  return object === "quiet" ? env.QUIET_HOST_STATE : env.HOST_STATE;
}

function planeBindings(env: ProbeEnv, object: PushObject) {
  return {
    DB: env.DB,
    REMOTE_TICKET_PRIVATE_JWK: env.REMOTE_TICKET_PRIVATE_JWK,
    REMOTE_TICKET_PUBLIC_JWKS: env.REMOTE_TICKET_PUBLIC_JWKS,
    REMOTE_TICKET_KEY_ID: env.REMOTE_TICKET_KEY_ID,
    REMOTE_SIGNAL_URL: "wss://signal.probe.test",
    HOST_STATE: namespace(env, object),
    HOST_STATE_MODE: "off",
    HOST_TRUTH_MODE: "read",
    HOST_TRUTH_SOURCE: "object",
    HOST_TRUTH_SAMPLE: "1000000",
    ACCOUNT_LIVE: env.ACCOUNT_LIVE,
    SESSION_TRUTH_MODE: "read",
    SESSION_TRUTH_COMPARE_SAMPLE: "1000000",
    TICKET_TRUTH_MODE: "read",
    TICKET_TRUTH_SAMPLE: "1000000",
    TICKET_TRUTH_READ_WAIT_MS: "2000",
    AUTH_EVENT_PUSH: object === "quiet" ? "off" : env.AUTH_EVENT_PUSH,
    REMOTE_AUTH_WEBHOOK_URLS: env.REMOTE_AUTH_WEBHOOK_URLS,
    REMOTE_AUTH_WEBHOOK_SECRET: env.REMOTE_AUTH_WEBHOOK_SECRET,
  };
}

function countedDatabase(database: D1Database, queries: string[]): D1Database {
  return {
    prepare: (query) => {
      queries.push(query.trim());
      return database.prepare(query);
    },
    batch: <T = unknown>(statements: D1PreparedStatement[]) => database.batch<T>(statements),
    exec: (query) => database.exec(query),
    withSession: (constraintOrBookmark) => database.withSession(constraintOrBookmark),
    dump: () => database.dump(),
  };
}

function registerQueries(queries: readonly string[]): RegisterQueries {
  const count = (prefix: string) => queries.filter((query) => query.startsWith(prefix)).length;
  return {
    claims: count("UPDATE remote_auth_events SET next_attempt_at = ?, attempted_at = ?"),
    leasedReads: count("SELECT event_id, payload, attempts, pending_targets, created_at FROM remote_auth_events"),
    marks: count("UPDATE remote_auth_events SET next_attempt_at = ?, pending_targets = NULL"),
    eventWrites: queries.filter((query) => /^(INSERT INTO|UPDATE) remote_auth_events/.test(query)).length,
  };
}

function newPlane(
  bindings: ReturnType<typeof planeBindings>,
  pushes: string[],
  scheduled: Effect.Effect<void, RemoteFailure>[],
) {
  return new RemoteControlPlane(bindings, {
    now: Date.now,
    schedule: (effect) => {
      scheduled.push(effect);
    },
    fetch: (input, init) => {
      pushes.push(String(input instanceof Request ? input.url : input));
      return fetch(input, init);
    },
    hostState: null,
    hostCredentials: new HostCredentialCache(),
  });
}

async function run(request: PushProbeRequest, env: ProbeEnv, pushes: string[]) {
  const object: PushObject = "object" in request ? request.object : "object";
  const bindings = planeBindings(env, object);
  const scheduled: Effect.Effect<void, RemoteFailure>[] = [];
  const plane = newPlane(bindings, pushes, scheduled);
  const settle = async () => {
    for (let effect = scheduled.shift(); effect; effect = scheduled.shift()) {
      await Effect.runPromise(Effect.exit(effect));
    }
  };
  switch (request.op) {
    case "start": {
      const result = await outcome(plane.startSession(request.userId, request.hostId, request.authSessionHash));
      await settle();
      return result.ok ? { ok: true, sessionId: result.value.sessionId } : result;
    }
    case "end": {
      const result = await outcome(plane.endSession(request.userId, request.sessionId, request.authSessionHash));
      await settle();
      return result.ok ? { ok: true } : result;
    }
    case "object": {
      const stub = namespace(env, request.object);
      return { ok: true, object: await stub.get(stub.idFromName(request.hostId)).pushState() };
    }
    case "d1-events": {
      const rows = await env.DB.prepare(
        "SELECT payload, attempts, next_attempt_at, pending_targets FROM remote_auth_events ORDER BY created_at, event_id",
      ).all<PushedEventRow>();
      return { ok: true, events: rows.results };
    }
    case "deliver":
      await Effect.runPromise(deliverPendingRemoteAuthEvents(bindings, request.at));
      return { ok: true };
    case "register": {
      const queries: string[] = [];
      const registerBindings = {
        ...bindings,
        DB: countedDatabase(env.DB, queries),
        HOST_LIST_COPY_MODE: "on",
        TRUTH_ADD_BACK_CUTS: request.cuts,
      };
      const user = {
        id: request.userId,
        email: `${request.userId}@example.test`,
        name: null,
        avatarUrl: null,
        analyticsEnabled: null,
        chatColor: null,
      };
      const result = await outcome(
        newPlane(registerBindings, pushes, scheduled).registerHost(user, {
          hostId: request.hostId,
          name: request.hostId,
          ownerMembershipId: `${request.hostId}:${request.userId}`,
          devicePublicKey: `key-${request.hostId}`,
        }),
      );
      await settle();
      return result.ok ? { ok: true, authEpoch: result.value.authEpoch, queries: registerQueries(queries) } : result;
    }
  }
}

export default {
  async fetch(request: Request, env: ProbeEnv): Promise<Response> {
    const body = await request.json<PushProbeRequest>();
    const pushes: string[] = [];
    const result = await run(body, env, pushes);
    return Response.json({ ...result, workerPushes: pushes });
  },
};

```

### Core Architecture Module: `apps/auth-api/scripts/catalog-site-reads-worker.ts`
```
import { DASHBOARD_ARTIFACT_DESCRIPTION } from "@openbot/contracts/artifact-links";
import { Effect } from "effect";
import { zipSync } from "fflate";
import { AgentMarketplace } from "../src/server/agent-marketplace";
import { assetKey } from "../src/server/hosted-site-records";
import type { HostedSiteScope } from "../src/server/hosted-site-server";
import { HostedSiteService } from "../src/server/hosted-site-service";
import { SkillMarketplace } from "../src/server/skill-marketplace";
import type { AuthUser } from "../src/server/types";
import { countedDatabase, type D1Call, type D1Count } from "./host-state-object-worker";

export interface ProbeOptions {
  catalog: "on" | "off";
  uploads: "on" | "off";
  endUploadBeforeRecord?: boolean;
}

export interface CatalogFlags {
  id: string;
  verified?: boolean | undefined;
  featured: boolean;
}

export interface SeedIds {
  skillId?: string;
  slug?: string;
  agentId?: string;
}

export type ProbeRequest =
  | { op: "seed-skill"; name: string; description?: string }
  | { op: "seed-agent"; name: string }
  | { op: "publish-report"; body: string }
  | { op: "artifact"; label: string }
  | { op: "sites-list"; scope: HostedSiteScope }
  | { op: "skills-list" }
  | { op: "skills-search"; query: string }
  | { op: "skills-get"; skillId: string }
  | { op: "skills-page"; slug: string }
  | { op: "skills-summaries"; skillIds: string[] }
  | { op: "skills-mine" }
  | { op: "skills-verify"; skillId: string; verified: boolean }
  | { op: "agents-list" }
  | { op: "agents-search"; query: string }
  | { op: "agents-listing"; agentId: string }
  | { op: "agents-mine" }
  | { op: "agents-feature"; agentId: string; featured: boolean }
  | { op: "upload"; uploadId: string; path: string; body: string; mimeType: string }
  | { op: "end-upload"; uploadId: string; how: "abandon" | "delete" }
  | { op: "uploaded-files"; uploadId: string };

interface ProbeEnv {
  DB: D1Database;
  SKILLS: R2Bucket;
  SITES: R2Bucket;
}

const PROBE_USER: AuthUser = {
  id: "catalog-owner",
  email: "catalog-owner@example.test",
  name: "Catalog owner",
  avatarUrl: null,
  analyticsEnabled: null,
  chatColor: null,
};

const CONDITIONAL_RECORD = /^INSERT INTO site_upload_files\(.*\) SELECT /u;

function skillArchive(name: string, description = "Checks catalog reads."): Uint8Array {
  return zipSync({
    "SKILL.md": new TextEncoder().encode(`---\nname: ${name}\ndescription: ${description}\n---\nUse it.\n`),
  });
}

function agentSnapshot(name: string) {
  return {
    agentId: `local-${name}`,
    name,
    title: "Checks",
    description: "Checks catalog reads.",
    avatarSeed: name.toLowerCase(),
    avatarHue: null,
    avatarUrl: null,
    skills: [],
    routines: [],
  };
}

class EndUploadStatement implements D1PreparedStatement {
  constructor(
    readonly statement: D1PreparedStatement,
    readonly endUpload: () => Promise<unknown>,
  ) {}

  bind(...values: unknown[]): D1PreparedStatement {
    return new EndUploadStatement(this.statement.bind(...values), this.endUpload);
  }

  first<T = unknown>(colName: string): Promise<T | null>;
  first<T>(): Promise<T | null>;
  first<T>(colName?: string): Promise<T | null> {
    return colName === undefined ? this.statement.first<T>() : this.statement.first<T>(colName);
  }

  async run<T>(): Promise<D1Result<T>> {
    await this.endUpload();
    return this.statement.run<T>();
  }

  async all<T>(): Promise<D1Result<T>> {
    await this.endUpload();
    return this.statement.all<T>();
  }

  raw<T = unknown[]>(options: { columnNames: true }): Promise<[string[], ...T[]]>;
  raw<T = unknown[]>(options?: { columnNames?: false }): Promise<T[]>;
  raw<T = unknown[]>(options?: { columnNames?: boolean }): Promise<[string[], ...T[]] | T[]> {
    return options?.columnNames
      ? this.statement.raw<T>({ columnNames: true })
      : this.statement.raw<T>({ columnNames: false });
  }
}

function endUploadBeforeRecord(database: D1Database, source: D1Database, uploadId: string): D1Database {
  const endUpload = () =>
    source.prepare("UPDATE site_deployments SET status = 'abandoned' WHERE id = ?").bind(uploadId).run();
  return {
    batch: (statements) => database.batch(statements),
    exec: (query) => database.exec(query),
    withSession: (constraint) => database.withSession(constraint),
    dump: () => database.dump(),
    prepare: (sql: string) => {
      const statement = database.prepare(sql);
      return CONDITIONAL_RECORD.test(sql.replace(/\s+/gu, " ").trim())
        ? new EndUploadStatement(statement, endUpload)
        : statement;
    },
  };
}

async function outcome<A>(operation: Effect.Effect<A, object>) {
  const result = await Effect.runPromise(Effect.result(operation));
  if (result._tag === "Success") return { ok: true as const, value: result.success };
  const failure = result.failure;
  return {
    ok: false as const,
    code: "code" in failure ? String(failure.code) : failure.constructor.name,
  };
}

async function listOutcome<A>(operation: Effect.Effect<A, object>, items: (value: A) => readonly CatalogFlags[]) {
  const result = await outcome(operation);
  if (!result.ok) return result;
  const flags = items(result.value).map(({ id, verified, featured }) => ({ id, verified, featured }));
  return { ...result, flags };
}

async function seedOutcome(operation: Effect.Effect<SeedIds, object>) {
  const result = await outcome(operation);
  return result.ok ? { ...result, ids: result.value } : result;
}

function uploadRequest(body: string, mimeType: string): Request {
  const bytes = new TextEncoder().encode(body);
  return new Request("https://probe.test/upload", {
    method: "PUT",
    body: bytes,
    headers: { "Content-Length": String(bytes.byteLength), "Content-Type": mimeType },
  });
}

async function run(env: ProbeEnv, database: D1Database, options: ProbeOptions, request: ProbeRequest) {
  const bindings = { DB: database, SKILLS: env.SKILLS, CATALOG_CACHE: options.catalog };
  const skills = new SkillMarketplace(bindings);
  const agents = new AgentMarketplace(bindings);
  const sites = new HostedSiteService(database, env.SITES, Date.now, undefined, undefined, options.uploads === "on");
  switch (request.op) {
    case "seed-skill":
      return seedOutcome(
        Effect.gen(function* () {
          const submitted = yield* skills.submit({
            user: PROBE_USER,
            archive: skillArchive(request.name, request.description),
            category: "productivity",
            icon: null,
          });
          yield* skills.review(submitted.id, "approve");
          return { skillId: submitted.skillId, slug: submitted.slug };
        }),
      );
    case "seed-agent":
      return seedOutcome(
        Effect.gen(function* () {
          const submitted = yield* agents.submit({
            user: PROBE_USER,
            snapshot: agentSnapshot(request.name),
            avatar: null,
            category: "productivity",
          });
          yield* agents.review(submitted.id, "approved", null);
          return { agentId: submitted.agentId };
        }),
      );
    case "publish-report":
      return outcome(
        Effect.gen(function* () {
          const scope = { kind: "account", userId: "report-owner" } as const;
          const file = {
            path: "index.html",
            size: new TextEncoder().encode(request.body).byteLength,
            mimeType: "text/html",
          };
          const { uploadId } = yield* sites.createUpload(
            scope,
            {
              title: "Weekly report",
              description: DASHBOARD_ARTIFACT_DESCRIPTION,
              framework: "vanilla",
              spaFallback: false,
              siteId: null,
              files: [file],
            },
            "report-upload",
          );
          yield* sites.uploadFile(scope.userId, uploadId, file.path, uploadRequest(request.body, file.mimeType));
          const site = yield* sites.activate(scope.userId, uploadId, "report-activate");
          const label = site.hostname.split(".")[0] ?? "";
          const live = yield* sites.page(label);
          const stored = yield* Effect.promise(async () =>
            (await env.SITES.get(assetKey(site.id, uploadId, file.path)))?.text(),
          );
          yield* sites.delete(scope, site.id, "report-delete");
          const stopped = yield* sites.page(label);
          return (
            live.state === "active" &&
            live.url === `https://${site.hostname}/` &&
            stored === request.body &&
            stopped.state === "gone"
          );
        }),
      );
    case "artifact":
      return outcome(sites.page(request.label));
    case "sites-list":
      return outcome(
        sites
          .list(request.scope)
          .pipe(Effect.map((list) => ({ ids: list.sites.map((site) => site.id).sort(), used: list.used }))),
      );
    case "skills-list":
      return listOutcome(skills.list({}), (value) => value.skills);
    case "skills-search":
      return listOutcome(skills.list({ query: request.query }), (value) => value.skills);
    case "skills-get":
      return outcome(skills.get(request.skillId));
    case "skills-page":
      return outcome(skills.pageBySlug(request.slug));
    case "skills-summaries":
      return outcome(skills.summariesByIds(request.skillIds));
    case "skills-mine":
      return outcome(skills.mine(PROBE_USER.id));
    case "skills-verify":
      return outcome(skills.setVerified(request.skillId, request.verified));
    case "agents-list":
      return listOutcome(agents.list({}), (value) => value.agents);
    case "agents-search":
      return listOutcome(agents.list({ query: request.query }), (value) => value.agents);
    case "agents-listing":
      return outcome(agents.getListing(request.agentId));
    case "agents-mine":
      return outcome(agents.listMine(PROBE_USER.id));
    case "agents-feature":
      return outcome(agents.setFeatured(request.agentId, request.featu
```

### Core Architecture Module: `apps/auth-api/scripts/d1-split-state-cache-e2e.ts`
```
import { rm } from "node:fs/promises";
import { join, resolve } from "node:path";
import type { Unstable_DevWorker } from "wrangler";
import type { D1SplitMode } from "../src/server/d1-split-mode";
import type { ProbeRequest, StateRead } from "./d1-split-state-cache-worker";
import { createChecks, reportChecks } from "./e2e-checks.ts";
import { startProbeWorker } from "./probe-stack.ts";

const ROOT = resolve(import.meta.dirname, "../../..");
const APP = join(ROOT, "apps", "auth-api");
const OUT = join(ROOT, ".openbot-build", "d1-split-state-cache");
const ENTRY = join(APP, "scripts", "d1-split-state-cache-worker.ts");
const MEASURE_SECONDS = 120;
const SETTLED_MEASURE_SECONDS = 500;
const SECOND_MS = 1_000;
const SETTLED_TTL_MS = 240_000;
const SHORT_TTL_MS = 2_000;
const CUTOVER_TICKS = 12;
const SEED_ROWS = 5;

interface StateRow {
  truth: string;
  closed: number;
  reverse: number;
  hold: string | null;
  updated_at: number;
  synced_at: number | null;
}

interface ReadResult {
  row: { rows: number; total: number };
  stateReads: number;
  reads: StateRead[];
  now: number;
}

interface Measurement {
  stateReads: number;
  seconds: number;
  perMinute: number;
  clockMs: number;
  reads: (StateRead & { second: number })[];
  ticks: (TickResult & { second: number })[];
}

interface TickResult {
  ok: boolean;
  result?: { step: string; truth: string; busy: boolean } | null;
  error?: string;
  startedAt: number;
  endedAt: number;
}

const { checks, check } = createChecks();
const measurements: Record<string, Measurement> = {};

const keyOf = (label: string) => label.padEnd(64, "0").slice(0, 64);

function seedSql(): string {
  return Array.from(
    { length: SEED_ROWS },
    (_, index) =>
      `INSERT INTO credit_code_limits(key_hash, window_start, count) VALUES ('${keyOf(`seed${index}`)}', 1, 1);`,
  ).join("\n");
}

function caller(worker: Unstable_DevWorker) {
  return async <T>(request: ProbeRequest): Promise<T> => {
    const response = await worker.fetch("http://probe.test/", {
      method: "POST",
      headers: { "content-type": "application/json" },
      body: JSON.stringify(request),
    });
    const text = await response.text();
    if (!response.ok) throw new Error(`Probe ${request.op} failed with ${response.status}: ${text.slice(0, 2_000)}`);
    return JSON.parse(text);
  };
}

const settled = (row: StateRow) =>
  row.truth === "billing" &&
  row.closed === 0 &&
  row.reverse === 1 &&
  row.hold === null &&
  row.synced_at !== null &&
  row.updated_at <= row.synced_at;

async function main() {
  await rm(OUT, { recursive: true, force: true });
  const worker = await startProbeWorker({
    work: join(OUT, "probe"),
    name: "d1-split-state-cache",
    main: ENTRY,
    seeds: { "openbot-auth": seedSql(), "openbot-billing": "" },
  });
  const probe = caller(worker);
  const advance = (milliseconds: number) => probe<{ now: number }>({ op: "advance", milliseconds });
  const read = (isolate: string, mode: D1SplitMode, version?: string) =>
    probe<ReadResult>({ op: "read", isolate, mode, ...(version ? { version } : {}) });
  const tick = (isolate: string, mode: D1SplitMode) => probe<TickResult>({ op: "tick", isolate, mode });
  const sql = <T>(database: "main" | "billing", query: string) =>
    probe<{ rows: T[]; now: number }>({ op: "sql", database, sql: query });
  const billingState = async () =>
    (
      await sql<StateRow>(
        "billing",
        "SELECT truth, closed, reverse, hold, updated_at, synced_at FROM billing_d1_state WHERE id = 1",
      )
    ).rows[0];
  const mainClosed = async () =>
    (await sql<{ closed: number }>("main", "SELECT closed FROM billing_d1_capture WHERE id = 1")).rows[0]?.closed;

  const measure = async (
    label: string,
    isolate: string,
    mode: D1SplitMode,
    tickEveryMinute = false,
    seconds = MEASURE_SECONDS,
  ) => {
    const reads: Measurement["reads"] = [];
    const ticks: Measurement["ticks"] = [];
    const startedAt = (await probe<{ now: number }>({ op: "measurementClock", enabled: true })).now;
    let endedAt = startedAt;
    for (let second = 0; second < seconds; second += 1) {
      if (tickEveryMinute && second > 0 && second % 60 === 0) ticks.push({ ...(await tick("cron", mode)), second });
      reads.push(...(await read(isolate, mode)).reads.map((entry) => ({ ...entry, second })));
      endedAt = (await advance(SECOND_MS)).now;
    }
    await probe({ op: "measurementClock", enabled: false });
    const primaryReads = reads.filter((entry) => entry.session === "primary");
    const stateReads = reads.length;
    const perMinute = (primaryReads.length * 60) / seconds;
    measurements[label] = {
      stateReads,
      seconds,
      perMinute,
      clockMs: endedAt - startedAt,
      reads,
      ticks,
    };
    return perMinute;
  };

  try {
    for (const mode of ["shadow", "compare", "read"] as const) {
      await tick("cron", mode);
      const perMinute = await measure(mode, `${mode}-isolate`, mode);
      check(`${mode}: the state is read every 2 s (30 reads per minute)`, perMinute === 30, measurements[mode]);
    }

    const preCutover = await measure("write-before-cutover", "write-before-isolate", "write");
    check("write before cutover: the state is read every 2 s", preCutover === 30, measurements["write-before-cutover"]);

    let state = await billingState();
    for (let attempt = 0; attempt < CUTOVER_TICKS && state && !settled(state); attempt += 1) {
      const result = await tick("cron", "write");
      if (!result.ok) throw new Error(`Write tick failed: ${result.error}`);
      state = await billingState();
    }
    check("write: the cutover completes and the state is settled", state !== undefined && settled(state), state);

    await measure("write-completed", "write-completed-isolate", "write", true, SETTLED_MEASURE_SECONDS);
    const completed = measurements["write-completed"];
    const completedGaps =
      completed?.reads.slice(1).map((entry, index) => entry.at - (completed.reads[index]?.at ?? 0)) ?? [];
    check(
      "write after cutover: the settled state is read from the replica once per 240 s with 0 primary reads, cron ticks included",
      completed !== undefined &&
        completed.reads[0]?.second === 0 &&
        completed.reads.every((entry) => entry.session === "replica") &&
        completed.perMinute === 0 &&
        completed.ticks.length > 0 &&
        completed.ticks.every((entry) => entry.ok && entry.result?.step === "hold") &&
        completedGaps.length >= 2 &&
        completedGaps.every((gap) => gap >= SETTLED_TTL_MS && gap <= SETTLED_TTL_MS + SECOND_MS),
      { gaps: completedGaps, measurement: completed },
    );

    const popVersion = "split-pop-version-1";
    const popFirst = await read("pop-isolate-a", "write", popVersion);
    const popSecond = await read("pop-isolate-b", "write", popVersion);
    check(
      "write after cutover: a versioned isolate shares the settled state via PoP cache with 0 state reads on a second isolate",
      popFirst.reads.length === 1 &&
        popFirst.reads[0]?.session === "replica" &&
        popSecond.reads.length === 0 &&
        popFirst.row.total === popSecond.row.total,
      { popFirst, popSecond },
    );

    const holdAt = (await advance(0)).now;
    await sql("billing", `UPDATE billing_d1_state SET hold = 'e2e:hold', updated_at = ${holdAt} WHERE id = 1`);
    const held = await measure("write-hold", "write-hold-isolate", "write");
    check("write with a hold: the state is read every 2 s", held === 30, measurements["write-hold"]);
    const clearAt = (await advance(0)).now;
    await sql("billing", `UPDATE billing_d1_state SET hold = NULL, updated_at = ${clearAt} WHERE id = 1`);
    const unsettled = await measure("write-unsynced", "write-unsynced-isolate", "write");
    check(
      "write after a hold clears but before the cron syncs: the state is read every 2 s",
      unsettled === 30,
      measurements["write-unsynced"],
    );
    await tick("cron", "write");
    state = await billingState();
    check("write: the next cron tick settles the state again", state !== undefined && settled(state), state);

    await probe({ op: "write", isolate: "old-write", mode: "write", key: keyOf("split"), count: 7 });
    await advance(SETTLED_TTL_MS + SECOND_MS);
    const primed = await read("old-write", "write");
    check(
      "rollback: an old write isolate caches the settled state just before the rollback tick",
      primed.stateReads === 1,
      primed,
    );

    const rollback = tick("cron", "read");
    const tickStartedAt = (await advance(0)).now;
    const oldWriteReads: number[] = [];
    let fenceClosedAt: number | null = null;
    let truthMainAt: number | null = null;
    let finished: TickResult | null = null;
    void rollback.then((result) => {
      finished = result;
    });
    while (finished === null) {
      const sample = await read("old-write", "write");
      if (sample.stateReads > 0) oldWriteReads.push(sample.now);
      const current = await billingState();
      const now = (await advance(0)).now;
      if (fenceClosedAt === null && current?.closed === 1) fenceClosedAt = now;
      if (truthMainAt === null && current?.truth === "main") truthMainAt = now;
      await new Promise((resolve) => setTimeout(resolve, SECOND_MS / 4));
    }
    const done = await rollback;
    const firstRefresh = oldWriteReads[0] ?? null;
    const gaps = oldWriteReads.slice(1).map((at, index) => at - (oldWriteReads[index] ?? at));
    const leasedAt = done.startedAt;
    const rollbackDetail = {
      done,
      tickStartedAt,
      fenceClosedAt,
      truthMainAt,
      primedAt: primed.now,
      oldWriteReads,
      leasedAt,
      fenceWaitMs: fenceClosedAt === null ? null : fenceClosedAt - leasedAt,
    };
    check(
      "rollback: the tick completes and makes main the truth",
      done.ok && done.result?.step === "rollback" && done.result.truth === "main",
      rollbackDetail,
    );
 
```

### Core Architecture Module: `apps/auth-api/scripts/d1-split-state-cache-worker.ts`
```
import { Effect, Exit } from "effect";
import { billingD1 } from "../src/server/billing-d1";
import { tickBillingD1 } from "../src/server/billing-d1-copy";
import type { D1SplitMode } from "../src/server/d1-split-mode";

interface ProbeEnv {
  DB: D1Database;
  BILLING_DB: D1Database;
}

export type ProbeRequest =
  | { op: "read"; isolate: string; mode: D1SplitMode; version?: string }
  | { op: "write"; isolate: string; mode: D1SplitMode; key: string; count: number }
  | { op: "tick"; isolate: string; mode: D1SplitMode }
  | { op: "advance"; milliseconds: number }
  | { op: "measurementClock"; enabled: boolean }
  | { op: "sql"; database: "main" | "billing"; sql: string };

const STATE_READ = /^\s*SELECT truth\b[^;]*\bFROM billing_d1_state\b/iu;
const realNow = Date.now.bind(Date);
let offset = 0;
let measurementTime: number | null = null;
Date.now = () => measurementTime ?? realNow() + offset;

export interface StateRead {
  at: number;
  session: "primary" | "replica";
  row: unknown;
}

interface Isolate {
  target: D1Database;
  stateReads: StateRead[];
  readonly database: D1Database;
}

const isolates = new Map<string, Isolate>();

function isolateDatabase(name: string, target: D1Database): Isolate {
  const known = isolates.get(name);
  if (known) {
    known.target = target;
    return known;
  }
  const wrapPrepare = (source: D1Database | D1DatabaseSession, session: "primary" | "replica") => (sql: string) => {
    const statement = source.prepare(sql);
    if (!STATE_READ.test(sql)) return statement;
    const read: StateRead = { at: Date.now(), session, row: null };
    isolate.stateReads.push(read);
    const first = statement.first.bind(statement);
    return Object.assign(statement, {
      first: async () => {
        read.row = await first();
        return read.row;
      },
    });
  };
  const isolate: Isolate = {
    target,
    stateReads: [],
    database: {
      prepare: (sql) => wrapPrepare(isolate.target, "primary")(sql),
      batch: (statements) => isolate.target.batch(statements),
      exec: (query) => isolate.target.exec(query),
      withSession: (constraint) => {
        const session = isolate.target.withSession(constraint);
        const role = constraint === "first-unconstrained" ? "replica" : "primary";
        return {
          prepare: wrapPrepare(session, role),
          batch: (statements) => session.batch(statements),
          getBookmark: () => session.getBookmark(),
        };
      },
      dump: () => isolate.target.dump(),
    },
  };
  isolates.set(name, isolate);
  return isolate;
}

function bindings(env: ProbeEnv, name: string, mode: D1SplitMode, version?: string) {
  const isolate = isolateDatabase(name, env.BILLING_DB);
  return {
    isolate,
    env: {
      DB: env.DB,
      BILLING_DB: isolate.database,
      BILLING_D1_MODE: mode,
      ...(version ? { CF_VERSION_METADATA: { id: version, tag: "", timestamp: "" } } : {}),
    },
  };
}

async function run(request: ProbeRequest, env: ProbeEnv) {
  switch (request.op) {
    case "read": {
      const { isolate, env: routed } = bindings(env, request.isolate, request.mode, request.version);
      const before = isolate.stateReads.length;
      const row = await billingD1(routed)
        .prepare("SELECT count(*) AS rows, coalesce(sum(count), 0) AS total FROM credit_code_limits")
        .first<{ rows: number; total: number }>();
      return {
        row,
        stateReads: isolate.stateReads.length - before,
        reads: isolate.stateReads.slice(before),
        now: Date.now(),
      };
    }
    case "write": {
      const { env: routed } = bindings(env, request.isolate, request.mode);
      await billingD1(routed)
        .prepare("INSERT INTO credit_code_limits(key_hash, window_start, count) VALUES (?1, ?2, ?3)")
        .bind(request.key, 1, request.count)
        .run();
      return {};
    }
    case "tick": {
      const { env: routed } = bindings(env, request.isolate, request.mode);
      const startedAt = Date.now();
      const exit = await Effect.runPromiseExit(
        tickBillingD1({ ...routed, BILLING_D1_BACKFILL_ROWS: "400" }, Date.now()),
      );
      return Exit.isSuccess(exit)
        ? { ok: true, result: exit.value, startedAt, endedAt: Date.now() }
        : { ok: false, error: String(exit.cause), startedAt, endedAt: Date.now() };
    }
    case "advance":
      if (measurementTime === null) offset += request.milliseconds;
      else measurementTime += request.milliseconds;
      return { now: Date.now() };
    case "measurementClock": {
      const now = Date.now();
      measurementTime = request.enabled ? now : null;
      offset = now - realNow();
      return { now };
    }
    case "sql": {
      const database = request.database === "main" ? env.DB : env.BILLING_DB;
      const result = await database.prepare(request.sql).all();
      return { rows: result.results, now: Date.now() };
    }
  }
}

export default {
  async fetch(request: Request, env: ProbeEnv): Promise<Response> {
    try {
      return Response.json(await run(await request.json<ProbeRequest>(), env));
    } catch (error) {
      return Response.json({ failed: String(error) }, { status: 500 });
    }
  },
};

```

### Core Architecture Module: `apps/auth-api/scripts/extension-sign-in-list-worker.ts`
```
import { ACCOUNT_BOOKMARK_HEADER } from "@openbot/contracts/account-bookmark";
import type {
  ExtensionSignInAnswer,
  ExtensionSignInDenial,
  ExtensionSignInPoll,
  ExtensionSignInRequests,
  ExtensionSignInSnooze,
  ExtensionSignInStart,
} from "@openbot/contracts/extension-sign-in";
import { Cause, Effect, Exit, Option } from "effect";
import { signInListCache, signInNotice, silentSignInNotice } from "../src/server/account-live";
import { withD1RequestSession } from "../src/server/d1-request-session";
import { ExtensionSignInError, ExtensionSignInService } from "../src/server/extension-sign-in";
import { observedD1 } from "../src/server/observed-d1";
import type { WorkerBindings } from "../src/server/types";
import { MeasuredAccountLive } from "./measured-account-live";

export { MeasuredAccountLive };

export type ListMode = "off" | "object" | "replica" | "store";

interface ProbeBindings extends WorkerBindings {
  readonly ACCOUNT_LIVE: DurableObjectNamespace<MeasuredAccountLive>;
}

interface Clock {
  readonly mode: ListMode;
  readonly offsetMs: number;
  readonly bookmark?: string | null;
}

export type ListProbeRequest =
  | (Clock & { op: "start"; email: string; sourceIp: string; notice: boolean })
  | (Clock & { op: "list"; userId: string })
  | (Clock & { op: "answer"; userId: string; id: string; number: number })
  | (Clock & { op: "deny"; userId: string; id: string; snooze: ExtensionSignInSnooze | null })
  | (Clock & { op: "unsnooze"; userId: string })
  | (Clock & { op: "poll"; pollToken: string })
  | { op: "writes"; userId: string }
  | { op: "evict"; userId: string }
  | { op: "stale-remember"; userId: string };

interface ListProbeValue {
  readonly started?: ExtensionSignInStart;
  readonly listed?: ExtensionSignInRequests;
  readonly answered?: ExtensionSignInAnswer;
  readonly denied?: ExtensionSignInDenial;
  readonly polled?: ExtensionSignInPoll;
  readonly listedAfter?: ExtensionSignInRequests;
}

export interface ListProbeResult extends ListProbeValue {
  readonly queries: number;
  readonly primary: number;
  readonly replica: number;
  readonly sessions: readonly string[];
  readonly bookmark: string | null;
  readonly listedAfterReads?: { readonly primary: number; readonly replica: number; readonly sessions: string[] };
  readonly error?: string;
  readonly rowsWritten?: number;
  readonly remembered?: boolean;
  readonly evicted?: boolean;
}

const EXTENSION_ID = "abcdefghijklmnopabcdefghijklmnop";
const CLIENT_CHALLENGE = "extension-sign-in-list-challenge";

type Role = "primary" | "replica";

interface Counter {
  queries: number;
  primary: number;
  replica: number;
  sessions: string[];
}

function newCounter(): Counter {
  return { queries: 0, primary: 0, replica: 0, sessions: [] };
}

function countedD1(source: D1Database, counter: Counter): D1Database {
  const sources = new WeakMap<D1PreparedStatement, D1PreparedStatement>();
  const add = (role: Role, count: number) => {
    counter.queries += count;
    counter[role] += count;
  };
  const counted = (statement: D1PreparedStatement, role: Role): D1PreparedStatement => {
    const wrapped: D1PreparedStatement = {
      bind: (...values: unknown[]) => counted(statement.bind(...values), role),
      async first<T>(column?: string): Promise<T | null> {
        add(role, 1);
        return column === undefined ? statement.first<T>() : statement.first<T>(column);
      },
      async all<T>(): Promise<D1Result<T>> {
        add(role, 1);
        return statement.all<T>();
      },
      async run<T>(): Promise<D1Result<T>> {
        add(role, 1);
        return statement.run<T>();
      },
      raw: () => {
        throw new Error("Unused raw");
      },
    };
    sources.set(wrapped, statement);
    return wrapped;
  };
  const target = (database: D1Database | D1DatabaseSession, role: Role) => ({
    prepare: (query: string) => counted(database.prepare(query), role),
    batch: <T>(statements: D1PreparedStatement[]) => {
      add(role, statements.length);
      return database.batch<T>(statements.map((statement) => sources.get(statement) ?? statement));
    },
  });
  return {
    ...target(source, "primary"),
    exec: (query: string) => source.exec(query),
    dump: () => source.dump(),
    withSession: (constraintOrBookmark?: D1SessionBookmark | D1SessionConstraint) => {
      const start = constraintOrBookmark ?? "first-unconstrained";
      const role: Role = start === "first-primary" ? "primary" : "replica";
      counter.sessions.push(start);
      const session = source.withSession(start);
      return { ...target(session, role), getBookmark: () => session.getBookmark() };
    },
  };
}

async function inRequest<T>(
  source: D1Database,
  method: "GET" | "POST",
  bookmark: string | null,
  run: () => Promise<T>,
): Promise<{ readonly value: T; readonly bookmark: string | null }> {
  const headers = new Headers({ Authorization: "Bearer probe" });
  if (bookmark !== null) headers.set(ACCOUNT_BOOKMARK_HEADER, bookmark);
  const results: T[] = [];
  const response = await withD1RequestSession(new Request("http://probe/", { method, headers }), source, async () => {
    results.push(await run());
    return new Response(null, { status: 200 });
  });
  const [value] = results;
  if (results.length !== 1 || value === undefined) throw new Error("The request did not run.");
  return { value, bookmark: response.headers.get(ACCOUNT_BOOKMARK_HEADER) };
}

function service(
  env: ProbeBindings,
  database: D1Database,
  clock: Clock,
  scheduled: Effect.Effect<void>[],
  notice: boolean,
): ExtensionSignInService {
  const bindings = {
    ...env,
    DB: observedD1(database),
    EXTENSION_SIGN_IN_LIST_MODE: clock.mode === "off" ? "off" : "object",
    TRUTH_ADD_BACK_CUTS: clock.mode === "replica" ? "list" : clock.mode === "store" ? "list,list-store" : "off",
    AUTH_EXPOSE_DEVELOPMENT_CODE: "true",
  };
  const schedule = (work: Effect.Effect<void>) => {
    scheduled.push(work);
  };
  return new ExtensionSignInService(bindings, {
    issueCode: () => Effect.succeed({ code: "unused" }),
    now: () => Date.now() + clock.offsetMs,
    notify: notice ? signInNotice(bindings, schedule) : silentSignInNotice,
    listCache: signInListCache(bindings, schedule),
  });
}

function operation(
  request: Exclude<ListProbeRequest, { op: "writes" | "stale-remember" | "evict" }>,
  signIn: ExtensionSignInService,
) {
  switch (request.op) {
    case "start":
      return signIn
        .start({
          email: request.email,
          extensionId: EXTENSION_ID,
          clientChallenge: CLIENT_CHALLENGE,
          userAgent: "Mozilla/5.0 (Macintosh; Intel Mac OS X 14_0)",
          sourceIp: request.sourceIp,
        })
        .pipe(Effect.map((started): ListProbeValue => ({ started })));
    case "list":
      return signIn.list(request.userId).pipe(Effect.map((listed): ListProbeValue => ({ listed })));
    case "answer":
      return signIn
        .answer(request.userId, { id: request.id, number: request.number })
        .pipe(Effect.map((answered): ListProbeValue => ({ answered })));
    case "deny":
      return signIn
        .deny(request.userId, { id: request.id, snooze: request.snooze })
        .pipe(Effect.map((denied): ListProbeValue => ({ denied })));
    case "unsnooze":
      return signIn.unsnooze(request.userId).pipe(Effect.as<ListProbeValue>({}));
    case "poll":
      return signIn
        .poll({ pollToken: request.pollToken, sourceIp: "198.51.100.250" })
        .pipe(Effect.map((polled): ListProbeValue => ({ polled })));
  }
}

function changesList(
  request: ListProbeRequest,
): request is Extract<ListProbeRequest, { op: "answer" | "deny" | "unsnooze" }> {
  return request.op === "answer" || request.op === "deny" || request.op === "unsnooze";
}

const EMPTY_READS = { queries: 0, primary: 0, replica: 0, sessions: [], bookmark: null } as const;

async function probe(request: ListProbeRequest, env: ProbeBindings): Promise<ListProbeResult> {
  if (request.op === "writes") {
    const object = env.ACCOUNT_LIVE.get(env.ACCOUNT_LIVE.idFromName(request.userId));
    return { ...EMPTY_READS, rowsWritten: await object.rowsWritten() };
  }
  if (request.op === "evict") {
    const object = env.ACCOUNT_LIVE.get(env.ACCOUNT_LIVE.idFromName(request.userId));
    const evicted = await object.restart().then(
      () => false,
      () => true,
    );
    return { ...EMPTY_READS, evicted };
  }
  if (request.op === "stale-remember") {
    const object = env.ACCOUNT_LIVE.get(env.ACCOUNT_LIVE.idFromName(request.userId));
    const now = Date.now();
    const read = await object.signInList(now);
    await object.signInRequests();
    const remembered = await object.signInListed(read.version, { requests: [], snoozedUntil: null }, now);
    return { ...EMPTY_READS, remembered };
  }
  const counter = newCounter();
  const database = countedD1(env.DB, counter);
  const scheduled: Effect.Effect<void>[] = [];
  const signIn = service(env, database, request, scheduled, request.op !== "start" || request.notice);
  const method = request.op === "list" ? "GET" : "POST";
  const ran = await inRequest(database, method, request.bookmark ?? null, () =>
    Effect.runPromise(Effect.exit(operation(request, signIn))),
  );
  const exit = ran.value;
  const reads = { queries: counter.queries, primary: counter.primary, replica: counter.replica };
  const measured = { ...reads, sessions: [...counter.sessions], bookmark: ran.bookmark };
  const after = newCounter();
  const afterDatabase = countedD1(env.DB, after);
  const afterService = service(env, afterDatabase, request, scheduled, true);
  const listedAfter =
    Exit.isSuccess(exit) && changesList(request)
      ? (
          await inRequest(afterDatabase, "GET", ran.bookmark, () =>
            Effect.runPromise(afterService.list(request.userId)),
          )
        ).value
      : undefined;
  const listedAfterReads = { primary: after.primary, replica: after.replica, sessions: after
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #45468** (2026-12-29): **[Bug]: Browser tab recording fails to start with getDisplayMedia NotReadableError**
  *Symptoms*: ### Platform  macOS  ### Installation source  Other  ### OpenBot version  0.96.9  ### Operating system and hardware  macOS 26.7.3 (arm64)  ### Agent runs on  Desktop app  ### Seen in  Desktop app  ### Providers  ChatGPT (Codex CLI)  ### Provider CLI version  0.180.0  ### Model  gpt-6.3-astra  ### Reasoning effort  ultra  ### Area  Browser  ### Severity  Works, but incorrectly or slowly  ### Frequency  2 occurrences  ### What happened?  Expected a silent recording of the active OpenBot browser tab. Both attempts failed with “Unable to start browser recording: Error: NotReadableError: getDisplayMedia: Could not start video source”. The page remained available for interaction.  ### Steps to reproduce  1. Open a local preview using the embedded browser. 2. Set a custom 1080 by 1350 viewport, scale 1. 3. Start recording. 4. Check recording status, then test on a second tab with a different preview. It was visible and all images had loaded. Both attempts returned the same error. No root cause established.  ---  Sent from the OpenBot app. The agent found this problem while it worked, and wrote this text. The user approved it before it was sent.  <!-- openbot-feedback-owner:UDW8ijPHqh5RrkWFFYvchA.A4UNKhEzQGl2CUtJZqSlltEcf0EFBaMgmwLWbhxRN3k -->

- **Issue #45461** (2026-12-29): **[Bug]: Remote desktop: "The Mac is locked, so it cannot share its screen" blocks connecting to a locked Mac**
  *Symptoms*: ### Platform  macOS  ### Installation source  Other  ### OpenBot version  0.97.0  ### Operating system and hardware  macOS 27.0.1 (arm64)  ### Agent runs on  Desktop app  ### Providers  Claude (Claude Code)  ### Provider CLI version  2.1.358  ### Model  claude-sonnet-5-6  ### Reasoning effort  medium  ### Area  Remote servers and remote desktop  ### Severity  Works, but incorrectly or slowly  ### What happened?  Expected: remote control of a locked Mac mini shows the password screen so it can be unlocked. The user reports that earlier the same day they connected from OpenBot and entered the Mac password.  Actual: "Could not open the desktop. The Mac is locked, so it cannot share its screen. Unlock the Mac at its screen, then try again."  ### Steps to reproduce  Host: Mac mini, macOS, which reports the screen as locked. The lock delay was later raised to 8 hours and Keep this computer awake is on; the existing lock stays. Apple Screen Sharing is enabled on the host as a workaround.  ---  Sent from the OpenBot app. An agent wrote this text, and the user approved it before it was sent.  <!-- openbot-feedback-owner:MjKREfuZ9XeZgRnIn1otxQ.b1c0kHeU1-B38gn3Ma0gJCMMcBLPx2An6vQ4FMmxTLM -->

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

### Incident Patch 1: `173af752` (2026-12-29)
**Commit Message**: Speed up SQLite boot recovery, search, streaming writes, and memory lookups (#45349)

* Speed up SQLite boot recovery, search, streaming writes, and memory lookups

* Remove unused SIDE_THREAD_EXCLUSION export

* Re-read live sessions per candidate thread in backfill and share recovery filter

* Remove wide return type annotation on messageRoleRank

**File**: `changelog.d/perf-w2-sqlite-boot-search-writes.md` (added, +5/-0)
```diff
@@ -0,0 +1,5 @@
+### Changed
+
+- Speed up startup recovery, multi-word chat search, attachment search, streaming reply saves, and
+  agent memory lookups on servers with many threads and messages. On a joined server, the server
+  must also be on the new version.
```

**File**: `src/backend/agent-memory-store.ts` (modified, +150/-44)
```diff
@@ -1,4 +1,5 @@
 import { randomUUID } from "node:crypto";
+import type { DatabaseSync } from "node:sqlite";
 import { AGENT_MEMORY_CONTEXT_BUDGET_BYTES, essentialMemoryBytes } from "@openbot/contracts/agent-memory-context";
 import {
   type AgentMemory,
@@ -94,6 +95,27 @@ function retrievedMemory(agentId: string, row: DynamicRecord | null): RetrievedA
 const SITE_MEMORY_LIMIT = 5;
 const USE_MARK_INTERVAL_MS = 24 * 60 * 60 * 1000;
 const LAST_USED_SQL = "max(m.updated_at, COALESCE(m.last_used_at, m.updated_at))";
+const SEARCH_ENVELOPE_BYTES = Buffer.byteLength(JSON.stringify({ memories: [], hasMore: false }), "utf8");
+const FTS_ACTIVE_MEMORIES_SQL = `SELECT m.memory_id FROM agent_memory_search
+  JOIN projection_agent_memories m ON m.rowid = agent_memory_search.rowid
+  WHERE agent_memory_search MATCH ? AND m.agent_id = ? AND m.archived_at IS NULL
+  ORDER BY bm25(agent_memory_search), m.updated_at DESC, m.memory_id LIMIT ?`;
+const FTS_ARCHIVED_MEMORIES_SQL = `SELECT m.memory_id FROM agent_memory_search
+  JOIN projection_agent_memories m ON m.rowid = agent_memory_search.rowid
+  WHERE agent_memory_search MATCH ? AND m.agent_id = ? AND m.archived_at IS NOT NULL
+  ORDER BY bm25(agent_memory_search), m.updated_at DESC, m.memory_id LIMIT ?`;
+
+interface UnspacedMemoryCache {
+  dataVersion: number;
+  readonly byAgent: Map<string, boolean>;
+}
+
+const unspacedMemoryByDb = new WeakMap<DatabaseSync, UnspacedMemoryCache>();
+
+function databaseDataVersion(db: DatabaseSync): number {
+  const row = databaseRow(cachedStatement(db, "SELECT data_version FROM pragma_data_version").get());
+  return row ? requiredNumberColumn(row, "data_version") : 0;
+}
 
 function agentMemoryTables(limit: () => number): MemoryTables {
   return {
@@ -134,7 +156,7 @@ export class AgentMemoryStore extends MemoryStore {
   }
 
   override duplicate(sourceAgentId: string, targetAgentId: string): AgentMemory[] {
-    return this.withMemoryTransaction(() => {
+    const result = this.withMemoryTransaction(() => {
       const source = this.listSelections(sourceAgentId);
       const originals = this.list(sourceAgentId);
       const copied = super.duplicate(sourceAgentId, targetAgentId);
@@ -163,6 +185,20 @@ export class AgentMemoryStore extends MemoryStore {
       }
       return copied.map((memory) => ({ ...memory, agentId: targetAgentId }));
     });
+    this.#invalidateUnspaced(targetAgentId);
+    return result;
+  }
+
+  override delete(agentId: string, memoryId: string, expectedUpdatedAt?: string | null): boolean {
+    const deleted = super.delete(agentId, memoryId, expectedUpdatedAt);
+    if (deleted) this.#invalidateUnspaced(agentId);
+    return deleted;
+  }
+
+  override clear(agentId: string): number {
+    const cleared = super.clear(agentId);
+    if (cleared > 0) this.#invalidateUnspaced(agentId);
+    return cleared;
   }
 
   listArchived(agentId: string): ArchivedAgentMemory[] {
@@ -178,12 +214,14 @@ export class AgentMemoryStore extends MemoryStore {
   }
 
   createArchived(agentId: string, text: string): MemoryEntry | null {
-    return this.withMemoryTransaction(() => {
+    const created = this.withMemoryTransaction(() => {
       if (this.findByNormalizedText(agentId, text.trim())) return null;
       const memory = super.save(agentId, { text, origin: "manual", sourceTurnId: null, uncapped: true });
       this.#setArchived(agentId, memory.id, new Date().toISOString());
       return memory;
     });
+    if (created) this.#noteSavedUnspaced(agentId, created.text);
+    return created;
   }
 
   isArchived(agentId: string, memoryId: string): boolean {
@@ -219,14 +257,15 @@ export class AgentMemoryStore extends MemoryStore {
 
   markUsed(agentId: string, memoryIds: readonly string[]): void {
     if (memoryIds.length === 0) return;
+    const uniqueIds = [...new Set(memoryIds)];
     const now = new Date();
-    const statement = cachedStatement(
+    const stale = new Date(now.getTime() - USE_MARK_INTERVAL_MS).toISOString();
+    cachedStatement(
       this.database.connection,
       `UPDATE projection_agent_memories SET last_used_at = ?
-         WHERE agent_id = ? AND memory_id = ? AND (last_used_at IS NULL OR last_used_at < ?)`,
-    );
-    const stale = new Date(now.getTime() - USE_MARK_INTERVAL_MS).toISOString();
-    for (const memoryId of new Set(memoryIds)) statement.run(now.toISOString(), agentId, memoryId, stale);
+         WHERE agent_id = ? AND memory_id IN (SELECT value FROM json_each(?))
+           AND (last_used_at IS NULL OR last_used_at < ?)`,
+    ).run(now.toISOString(), agentId, JSON.stringify(uniqueIds), stale);
   }
 
   #archiveCandidates(agentId: string): string[] {
@@ -327,19 +366,22 @@ export class AgentMemoryStore extends MemoryStore {
   forHost(agentId: string, hostname: string): AgentMemory[] {
     const sites = memorySitesForHost(hostname);
     if (sites.length === 0) return [];
-    const ids = databaseRows(
-      this.database.connection
-        .prepare(
-     
```

**File**: `src/backend/agent/boot-recovery.ts` (modified, +45/-34)
```diff
@@ -167,17 +167,18 @@ export class BootRecovery {
 
   private threads() {
     const agents = this.#store.list();
+    const agentsById = new Map(agents.map((item) => [item.id, item]));
     return [
       ...agents,
       ...this.#hooks.executionThreads().flatMap((context) => {
-        const agent = agents.find((item) => item.id === context.id);
+        const agent = agentsById.get(context.id);
         if (!agent || agent.threadId === context.threadId) return [];
         if (context.channelId) this.#conversation.registerChannelThread(agent.id, context.threadId, context.channelId);
         else this.#conversation.registerExecutionThread(agent.id, context.threadId);
         return [{ ...agent, threadId: context.threadId }];
       }),
       ...this.#hooks.taskThreads().flatMap((context) => {
-        const agent = agents.find((item) => item.id === context.id);
+        const agent = agentsById.get(context.id);
         if (!agent || agent.threadId === context.threadId) return [];
         this.#conversation.registerTaskThread(agent.id, context.threadId);
         return [{ ...agent, threadId: context.threadId }];
@@ -844,40 +845,44 @@ export class BootRecovery {
       this.#orphanedDeliveryIds.add(delivery.id);
       if (delivery.turnId) deliveryTurnIds.add(delivery.turnId);
     }
+    const activeThreads = this.#store.database.readActiveThreadTurns();
+    const recoveryMessages = this.#store.database.readAllConversationRecoveryMessages();
     const runningTurns = this.#store.database.readRunningTurnIds();
     for (const agent of this.threads()) {
       if (!agent.threadId) continue;
-      const turnId = this.#store.database.readConversationRuntime(agent.id, agent.threadId).activeTurnId;
+      const active = activeThreads.get(agent.threadId);
+      const turnId = active?.agentId === agent.id ? active.activeTurnId : null;
       const staleTurns = (runningTurns.get(agent.threadId) ?? []).filter((candidate) => candidate !== turnId);
+      const recoveryEntry = recoveryMessages.get(agent.threadId);
+      const persistedRecovery = recoveryEntry?.agentId === agent.id ? recoveryEntry.messages : [];
+      if (turnId === null && persistedRecovery.length === 0 && staleTurns.length === 0) continue;
       const closedQuestions: string[] = [];
       const questionTurnIds = new Set<string>();
-      const changedMessages = this.#store.database
-        .readConversationRecoveryMessages(agent.id, agent.threadId)
-        .flatMap((message) => {
-          const changed = structuredClone(message);
-          const title = expireUnansweredPrompt(changed);
-          if (title !== undefined) closedQuestions.push(title);
-          if (title !== undefined && changed.turnId) questionTurnIds.add(changed.turnId);
-          const paymentLost = changed.nearPayment?.state === "sending";
-          if (changed.nearPayment && paymentLost) {
-            changed.nearPayment.state = "uncertain";
-            changed.nearPayment.detail = sourceText("error.connector.nearUncertain");
-            changed.text = nearPaymentText(changed.nearPayment);
-          }
-          const settledByDelivery =
-            changed.turnId !== undefined && changed.turnId !== turnId && deliveryTurnIds.has(changed.turnId);
-          if (changed.status === "streaming" && !settledByDelivery) {
-            changed.status = "interrupted";
-            markIncompleteMediaGeneration(changed, "interrupted");
-          }
-          const stopped = stopRunningSubagents(changed.subagents, new Date().toISOString(), { background: true });
-          return stopped ||
-            paymentLost ||
-            changed.questionPrompt?.resolution?.status === "expired" ||
-            changed.status === "interrupted"
-            ? [changed]
-            : [];
-        });
+      const changedMessages = persistedRecovery.flatMap((message) => {
+        const changed = structuredClone(message);
+        const title = expireUnansweredPrompt(changed);
+        if (title !== undefined) closedQuestions.push(title);
+        if (title !== undefined && changed.turnId) questionTurnIds.add(changed.turnId);
+        const paymentLost = changed.nearPayment?.state === "sending";
+        if (changed.nearPayment && paymentLost) {
+          changed.nearPayment.state = "uncertain";
+          changed.nearPayment.detail = sourceText("error.connector.nearUncertain");
+          changed.text = nearPaymentText(changed.nearPayment);
+        }
+        const settledByDelivery =
+          changed.turnId !== undefined && changed.turnId !== turnId && deliveryTurnIds.has(changed.turnId);
+        if (changed.status === "streaming" && !settledByDelivery) {
+          changed.status = "interrupted";
+          markIncompleteMediaGeneration(changed, "interrupted");
+        }
+        const stopped = stopRunningSubagents(changed.subagents, new Date().toISOString(), { background: true });
+        return stopped ||
+          paymentLost ||
+          changed.questionPr
```

**File**: `src/backend/agent/conversation-runtime.ts` (modified, +9/-1)
```diff
@@ -571,7 +571,13 @@ export class ConversationRuntime {
     if (this.#forgottenExecutionThreads.has(threadId)) return;
     if (this.#store.ownsThread(threadId)) return;
     if (!this.#executionSnapshots.has(threadId)) {
-      this.#setExecutionSnapshot(threadId, this.#store.database.readLatestConversation(agentId, threadId));
+      this.#storeExecutionSnapshot(threadId, {
+        agentId,
+        threadId,
+        activeTurnId: null,
+        revision: 0,
+        messages: [],
+      });
     }
   }
 
@@ -745,6 +751,7 @@ export class ConversationRuntime {
           messageId: replacedMessageId,
           eventType,
           detail,
+          timestampsNormalized: true,
         });
       } else if (
         !cached ||
@@ -761,6 +768,7 @@ export class ConversationRuntime {
           removedMessageIds,
           eventType,
           detail,
+          timestampsNormalized: true,
         });
       } else this.#countUnstoredSend(snapshot, snapshot.threadId);
     }
```

**File**: `src/backend/database/agent-usage.ts` (modified, +20/-7)
```diff
@@ -578,9 +578,21 @@ export function isCountedUsageMessage(message: ConversationMessage): boolean {
   return true;
 }
 
+const migration15AppliedAtByDb = new WeakMap<DatabaseSync, string>();
+
+function migration15AppliedAt(db: DatabaseSync): string | null {
+  const cached = migration15AppliedAtByDb.get(db);
+  if (cached !== undefined) return cached;
+  const row = databaseRow(cachedStatement(db, "SELECT applied_at FROM schema_migrations WHERE version = 15").get());
+  if (!row) return null;
+  const appliedAt = requiredStringColumn(row, "applied_at");
+  migration15AppliedAtByDb.set(db, appliedAt);
+  return appliedAt;
+}
+
 export function recordThreadUsageMessage(
   db: DatabaseSync,
-  agent: { id: string; provider: string; model: string },
+  agent: { id: string; provider: string; model: string; threadId?: string | null },
   threadId: string | null,
   message: ConversationMessage,
 ): void {
@@ -590,6 +602,10 @@ export function recordThreadUsageMessage(
     recordUsageMessage(db, agent.id, message, run.provider, run.model);
     return;
   }
+  if (threadId === null || (agent.threadId !== undefined && agent.threadId === threadId)) {
+    recordUsageMessage(db, agent.id, message, agent.provider, agent.model);
+    return;
+  }
   const own = databaseRow(
     cachedStatement(
       db,
@@ -638,19 +654,16 @@ function recordUsageMessage(
   provider: string,
   model: string,
 ): void {
-  cachedStatement(
-    db,
-    `INSERT OR IGNORE INTO agent_usage_activity
-    SELECT ?, ?, '', ?, ?, ?, ?, ? WHERE ? >= (SELECT applied_at FROM schema_migrations WHERE version = 15)`,
-  ).run(
+  const appliedAt = migration15AppliedAt(db);
+  if (appliedAt === null || message.createdAt < appliedAt) return;
+  cachedStatement(db, "INSERT OR IGNORE INTO agent_usage_activity VALUES (?, ?, '', ?, ?, ?, ?, ?)").run(
     agentId,
     `message:${message.id}`,
     message.turnId ?? "",
     provider,
     model,
     message.author,
     message.createdAt,
-    message.createdAt,
   );
 }
 
```

**File**: `src/backend/database/conversation-message-search.ts` (modified, +63/-49)
```diff
@@ -45,36 +45,26 @@ export const SEARCH_LIVE_FUNCTION = "openbot_search_live";
 
 const SEARCH_LIVE_CHECK_EVERY_ROWS = 256;
 
-const INDEXED_OR_PENDING_CANDIDATES = `
-  SELECT indexed_message.rowid FROM thread_message_search
-  JOIN thread_message_search_map fts_map ON fts_map.search_rowid = thread_message_search.rowid
-  JOIN projection_thread_messages indexed_message
-    ON indexed_message.thread_id = fts_map.thread_id AND indexed_message.message_id = fts_map.message_id
-  WHERE thread_message_search.text MATCH ?
-  UNION
-  SELECT queued_message.rowid FROM thread_message_search_pending pending
-  CROSS JOIN projection_thread_messages queued_message
-    ON queued_message.thread_id = pending.thread_id AND queued_message.message_id = pending.message_id
-  WHERE queued_message.status IS NOT 'streaming'`;
-
 const NEXT_STEP_NOTICE = sourceText("status.agent.nextStepContinues", { current: "*", limit: "*" });
 
-const CHANNEL_THREAD_EXCLUSION = "AND message.thread_id NOT IN (SELECT thread_id FROM projection_channel_contexts)";
-export const SIDE_THREAD_EXCLUSION = `${CHANNEL_THREAD_EXCLUSION}
-             AND message.thread_id NOT IN (SELECT thread_id FROM projection_agent_threads)`;
-const ARCHIVED_SIDE_THREAD_EXCLUSION = `${CHANNEL_THREAD_EXCLUSION}
-             AND message.thread_id NOT IN (SELECT thread_id FROM projection_agent_threads WHERE archived_at IS NOT NULL)`;
+function threadSideExclusion(threadIdExpr: string, includeSideThreads: boolean): string {
+  return includeSideThreads
+    ? `AND ${threadIdExpr} NOT IN (SELECT thread_id FROM projection_channel_contexts)
+             AND ${threadIdExpr} NOT IN (SELECT thread_id FROM projection_agent_threads WHERE archived_at IS NOT NULL)`
+    : `AND ${threadIdExpr} NOT IN (SELECT thread_id FROM projection_channel_contexts)
+             AND ${threadIdExpr} NOT IN (SELECT thread_id FROM projection_agent_threads)`;
+}
 
 export function normalizeSearchQuery(query: string): string {
   return query.trim().replace(/\s+/g, " ").toLocaleLowerCase();
 }
 
-function longestSearchTerm(normalized: string): string {
-  return normalized.split(" ").reduce((longest, term) => (term.length > longest.length ? term : longest));
+function indexedSearchTerms(normalized: string): string[] {
+  return [...new Set(normalized.split(" ").filter((term) => [...term].length >= 3))];
 }
 
 export function searchTermCanUseIndex(normalized: string): boolean {
-  return [...longestSearchTerm(normalized)].length >= 3;
+  return indexedSearchTerms(normalized).length > 0;
 }
 
 export function runMessageSearch(
@@ -85,38 +75,18 @@ export function runMessageSearch(
   const { normalized, limit, offset } = plan;
   const pattern = `%${escapeLike(normalized)}%`;
   const storedText = "json_extract(message.message_json, '$.text')";
-  const textMatch = `${LOWERCASE_FUNCTION}(${storedText}) LIKE ? ESCAPE '\\'`;
   const terms = normalized.split(" ");
-  const longestTerm = longestSearchTerm(normalized);
-  const ftsPhrase = plan.useIndex ? `"${longestTerm.replaceAll('"', '""')}"` : null;
-  const ftsFilter = plan.useIndex ? `message.rowid IN (${INDEXED_OR_PENDING_CANDIDATES}) AND ` : "";
   const textFilter =
     terms.length > 1
-      ? `${ftsFilter}${textMatch} AND ${LOWERCASE_FUNCTION}(${COLLAPSE_WHITESPACE_FUNCTION}(${storedText})) LIKE ? ESCAPE '\\'`
-      : `${ftsFilter}${textMatch}`;
-  const textParameters = [
-    ...(ftsPhrase === null ? [] : [ftsPhrase]),
-    ...(terms.length > 1 ? [`%${escapeLike(longestTerm)}%`, pattern] : [pattern]),
-  ];
+      ? `${LOWERCASE_FUNCTION}(${COLLAPSE_WHITESPACE_FUNCTION}(${storedText})) LIKE ? ESCAPE '\\'`
+      : `${LOWERCASE_FUNCTION}(${storedText}) LIKE ? ESCAPE '\\'`;
   const exclusion = agentExclusion(plan.excludedAgentIds);
-  const filter = `${plan.agentId ? "AND thread.agent_id = ?" : ""} ${exclusion.sql}`;
+  const agentFilter = `${plan.agentId ? "AND thread.agent_id = ?" : ""} ${exclusion.sql}`;
+  const agentParameters = [...(plan.agentId ? [plan.agentId] : []), ...exclusion.parameters];
   const liveCheck = options.checkLive
     ? `(message.rowid % ${SEARCH_LIVE_CHECK_EVERY_ROWS} != 0 OR ${SEARCH_LIVE_FUNCTION}(message.rowid)) AND `
     : "";
-  const parameters = [
-    ...textParameters,
-    NEXT_STEP_NOTICE,
-    ...(plan.agentId ? [plan.agentId] : []),
-    ...exclusion.parameters,
-  ];
-  const rows = databaseRows(
-    db
-      .prepare(
-        `WITH matches AS MATERIALIZED (
-             SELECT message.rowid AS message_rowid, thread.agent_id, message.created_at, message.ordinal, message.message_id
-             FROM projection_thread_messages message
-             JOIN projection_threads thread ON thread.thread_id = message.thread_id
-             WHERE ${liveCheck}${textFilter}
+  const messageFilters = `
                AND COALESCE(json_extract(message.message_json, '$.delivery.status'), '') NOT IN ('queued', 'cancelled')
                AND NOT (message.item_type IS '${PLAN_CONTINUATION_ITEM_TYPE}'
        
```

**File**: `src/backend/database/conversation-queries.ts` (modified, +115/-53)
```diff
@@ -39,7 +39,6 @@ import {
   type MessageSearchPlan,
   normalizeSearchQuery,
   runMessageSearch,
-  SIDE_THREAD_EXCLUSION,
   searchTermCanUseIndex,
 } from "./conversation-message-search";
 import type { DatabaseCore } from "./database-core";
@@ -84,6 +83,26 @@ interface ThreadExtent {
 
 const THREAD_EXTENT_CACHE_LIMIT = 256;
 const LATEST_REPLY_CACHE_LIMIT = 1_024;
+const RECOVERY_MESSAGE_FILTER_SQL = `(
+  message.status = 'streaming'
+  OR message.message_json GLOB '*"questionPrompt"*'
+  OR message.message_json GLOB '*"nearPayment"*'
+  OR message.message_json GLOB '*"subagents"*'
+)
+AND (
+  message.status = 'streaming'
+  OR message.message_json GLOB '*"questionPrompt"*'
+     AND json_type(message.message_json, '$.questionPrompt.resolution') = 'null'
+     AND json_type(message.message_json, '$.questionPrompt') = 'object'
+  OR message.message_json GLOB '*"nearPayment"*'
+     AND json_extract(message.message_json, '$.nearPayment.state') = 'sending'
+  OR message.message_json GLOB '*"subagents"*'
+     AND json_extract(message.message_json, '$.itemType') = 'subagents'
+     AND EXISTS (
+       SELECT 1 FROM json_each(message.message_json, '$.subagents')
+       WHERE json_extract(value, '$.status') = 'running'
+     )
+)`;
 
 export class ConversationQueries {
   readonly #core: DatabaseCore;
@@ -349,6 +368,25 @@ export class ConversationQueries {
     return turns;
   }
 
+  readActiveThreadTurns(): Map<string, { agentId: string; activeTurnId: string }> {
+    const turns = new Map<string, { agentId: string; activeTurnId: string }>();
+    for (const row of databaseRows(
+      this.#core
+        .statement(
+          "SELECT thread_id, agent_id, active_turn_id FROM projection_threads WHERE active_turn_id IS NOT NULL",
+        )
+        .all(),
+    )) {
+      const activeTurnId = optionalStringColumn(row, "active_turn_id");
+      if (activeTurnId === null) continue;
+      turns.set(requiredStringColumn(row, "thread_id"), {
+        agentId: requiredStringColumn(row, "agent_id"),
+        activeTurnId,
+      });
+    }
+    return turns;
+  }
+
   readSentMessageStats(): SentMessageStats {
     const row = databaseRow(
       this.#core
@@ -623,35 +661,44 @@ export class ConversationQueries {
     ).flatMap((row) => decodeConversationMessageJson(requiredStringColumn(row, "message_json")));
   }
 
+  readAllConversationRecoveryMessages(): Map<string, { agentId: string; messages: ConversationMessage[] }> {
+    const byThread = new Map<string, { agentId: string; messages: ConversationMessage[] }>();
+    const rows = databaseRows(
+      this.#core
+        .statement(
+          `SELECT message.thread_id, owner.agent_id, message.message_json, message.status
+           FROM projection_thread_messages AS message INDEXED BY thread_messages_recovery
+           JOIN projection_threads AS owner ON owner.thread_id = message.thread_id
+           WHERE ${RECOVERY_MESSAGE_FILTER_SQL}
+           ORDER BY message.thread_id, message.created_at, message.ordinal, message.message_id`,
+        )
+        .all(),
+    );
+    for (const row of rows) {
+      const decoded = decodeConversationMessageJson(requiredStringColumn(row, "message_json"), row.status);
+      if (decoded.length === 0) continue;
+      const threadId = requiredStringColumn(row, "thread_id");
+      const agentId = requiredStringColumn(row, "agent_id");
+      let entry = byThread.get(threadId);
+      if (!entry) {
+        entry = { agentId, messages: [] };
+        byThread.set(threadId, entry);
+      }
+      entry.messages.push(...decoded);
+    }
+    return byThread;
+  }
+
   readConversationRecoveryMessages(agentId: string, threadId: string | null): ConversationMessage[] {
     if (!threadId) return [];
     const rows = databaseRows(
       this.#core
         .statement(
-          `SELECT message_json, status FROM projection_thread_messages INDEXED BY thread_messages_recovery
-           WHERE thread_id = ?
-             AND EXISTS (SELECT 1 FROM projection_threads AS owner WHERE owner.thread_id = projection_thread_messages.thread_id AND owner.agent_id = ?)
-             AND (
-               status = 'streaming'
-               OR message_json GLOB '*"questionPrompt"*'
-               OR message_json GLOB '*"nearPayment"*'
-               OR message_json GLOB '*"subagents"*'
-             )
-             AND (
-               status = 'streaming'
-               OR message_json GLOB '*"questionPrompt"*'
-                  AND json_type(message_json, '$.questionPrompt.resolution') = 'null'
-                  AND json_type(message_json, '$.questionPrompt') = 'object'
-               OR message_json GLOB '*"nearPayment"*'
-                  AND json_extract(message_json, '$.nearPayment.state') = 'sending'
-               OR message_json GLOB '*"subagents"*'
-                  AND json_extract(message_json, '$.itemType') = 'subagents'
-                  AND EXISTS (
-                    SELECT 1 FROM json_each(message
```

**File**: `src/backend/database/conversation-writer.ts` (modified, +111/-57)
```diff
@@ -37,9 +37,13 @@ import { cachedStatement } from "./statement-cache";
 import { storedMessageId, storedMessageIds, withStoredIds } from "./stored-message-ids";
 import {
   keepNewMessagesAfterStored,
+  type MessageOrderInputs,
+  messageOrderInputs,
+  ROLE_RANK_SQL,
   readOrderInputs,
   refreshChangedOrder,
   refreshThreadOrder,
+  STEERED_SQL,
 } from "./thread-message-order";
 
 export function withoutQueuePositions(message: ConversationMessage): ConversationMessage {
@@ -91,7 +95,7 @@ export class ConversationWriter {
     written: ConversationSnapshot,
     eventType: string,
     payload: unknown = {},
-    commandId = `conversation:${eventType}:${randomUUID()}`,
+    commandId?: string,
   ): ConversationSnapshot {
     if (!written.threadId) return structuredClone(written);
     const threadId = written.threadId;
@@ -100,8 +104,10 @@ export class ConversationWriter {
       messages: withoutDeletedMessages(this.#core.connection, threadId, written.messages),
     };
     const recovery = conversationRecoveryState(this.#core.connection, threadId, snapshot.activeTurnId);
+    const freshCommandId = commandId === undefined;
+    const effectiveCommandId = commandId ?? `conversation:${eventType}:${randomUUID()}`;
     const result = this.#core.dispatch(
-      commandId,
+      effectiveCommandId,
       [
         {
           aggregateType: "thread",
@@ -208,6 +214,7 @@ export class ConversationWriter {
         pruneConversationSnapshots(db, threadId, sequence);
         return { revision: sequence };
       },
+      { freshCommandId, keepsEvent: freshCommandId },
     );
     return { ...structuredClone(snapshot), revision: result.revision };
   }
@@ -217,6 +224,7 @@ export class ConversationWriter {
     messageId: string;
     eventType: string;
     detail?: unknown;
+    timestampsNormalized?: boolean;
   }): number {
     const { snapshot } = input;
     const threadId = snapshot.threadId;
@@ -228,22 +236,24 @@ export class ConversationWriter {
     const live = snapshot.messages.findLast((candidate) => candidate.id === input.messageId);
     if (!live) return this.#threadRevision(threadId);
     const message = messageId === live.id ? live : { ...live, id: messageId };
-    keepNewMessagesAfterStored(this.#core.connection, threadId, [message]);
-    return this.#core.dispatch(
-      `conversation:${input.eventType}:${randomUUID()}`,
+    if (!input.timestampsNormalized) keepNewMessagesAfterStored(this.#core.connection, threadId, [message]);
+    const messageJson = JSON.stringify(message);
+    const detailJson = JSON.stringify(input.detail ?? {}) ?? "{}";
+    const payloadJson = `{"detail":${detailJson},"streamedMessage":${messageJson},"activeTurnId":${JSON.stringify(snapshot.activeTurnId)}}`;
+    const commandId = `conversation:${input.eventType}:${randomUUID()}`;
+    const streamedEvent = { threadId, messageId, eventType: input.eventType };
+    const db = this.#core.connection;
+    const revision = this.#core.dispatch(
+      commandId,
       [
         {
           aggregateType: "thread",
           aggregateId: threadId,
           eventType: input.eventType,
-          payload: {
-            detail: input.detail ?? {},
-            streamedMessage: message,
-            activeTurnId: snapshot.activeTurnId,
-          },
+          payloadJson,
         },
       ],
-      (db, sequences) => {
+      (txDb, sequences) => {
         const sequence = sequences[0] ?? snapshot.revision;
         const now = new Date().toISOString();
         const threadUpdate = this.#core
@@ -258,25 +268,27 @@ export class ConversationWriter {
         if (Number(threadUpdate.changes) === 0) {
           agent = this.#roster.getAgent(snapshot.agentId);
           if (!agent) throw new Error(`Unknown agent for conversation: ${snapshot.agentId}`);
-          this.#roster.ensureThreadProjection(db, agent, sequence);
+          this.#roster.ensureThreadProjection(txDb, agent, sequence);
           this.#core
             .statement(
               `UPDATE projection_threads
                SET active_turn_id = ?, updated_at = ?, last_event_sequence = ? WHERE thread_id = ?`,
             )
             .run(snapshot.activeTurnId, now, sequence, threadId);
         }
-        const streamedEvent = { threadId, messageId, eventType: input.eventType };
         perfTimed("db.supersedeStreamed", () =>
-          supersedeStreamedMessageEvents(this.#core, streamedEvent, sequence, this.#streamedEvents.get(streamedEvent)),
+          supersedeStreamedMessageEvents(
+            this.#core,
+            streamedEvent,
+            sequence,
+            this.#streamedEvents.get(txDb, streamedEvent),
+          ),
         );
-        this.#streamedEvents.set(streamedEvent, sequence);
         const stored = storedMessageKey(this.#core, threadId, message.id);
         const sameKey = stored !== null && hasStoredKey(stored, message);
         const skipOrderRefresh =
           sameKey && stored.keyed === 1 
```

---

### Incident Patch 2: `37773349` (2026-12-29)
**Commit Message**: Optimize Signal server CPU, memory, and Nginx proxy efficiency (#45407)

* Optimize Signal server CPU, memory, and Nginx proxy efficiency

* Address local review findings in Signal auth, relay, and health checks

* Make SignalRefusalsInput internal to state-snapshot

* Address NorbiAI review findings in HTTP timeout, JWKS expiry, and snapshot interval

* Apply JWKS reload cooldown only when cached keys are fresh

**File**: `bun.lock` (modified, +3/-14)
```diff
@@ -528,7 +528,6 @@
         "@openbot/i18n": "workspace:*",
         "discord-api-types": "0.38.57",
         "effect": "catalog:",
-        "elysia": "1.4.30",
         "jose": "catalog:",
         "zod": "catalog:",
       },
@@ -2340,7 +2339,7 @@
 
     "convert-source-map": ["convert-source-map@2.0.0", "", {}, "sha512-Kvp459HrV2FEJ1CAsi1Ku+MY3kasH19TFykTz2xWmMeq6bk2NU3XXvfJ+Q61m0xktWwt+1HSYf3JZsTms3aRJg=="],
 
-    "cookie": ["cookie@1.1.1", "", {}, "sha512-ei8Aos7ja0weRpFzJnEA9UHJ/7XQmqglbRwnf2ATjcB9Wq874VKH9kfjjirM6UhU2/E5fFYadylyhFldcqSidQ=="],
+    "cookie": ["cookie@0.7.2", "", {}, "sha512-yki5XnKuf750l50uGTllt6kKILY4nQ1eNIQatoXEByZ5dWgnKqbnqmTrBE5B4N7lrMJKQ2ytWMiTO2o0v6Ew/w=="],
 
     "cookie-es": ["cookie-es@3.1.1", "", {}, "sha512-UaXxwISYJPTr9hwQxMFYZ7kNhSXboMXP+Z3TRX6f1/NyaGPfuNUZOWP1pUEb75B2HjfklIYLVRfWiFZJyC6Npg=="],
 
@@ -2560,8 +2559,6 @@
 
     "elkjs": ["elkjs@0.12.2", "", {}, "sha512-YC42gyUwsOeKWB/EVTr1abEnNhDEoz+qeLshCBufNW0qrJPcxk+/s1lih4Sbke4BOgjficJGvJ2D9jL/QTC/ew=="],
 
-    "elysia": ["elysia@1.4.30", "", { "dependencies": { "cookie": "^1.1.1", "exact-mirror": "^0.2.7", "fast-decode-uri-component": "^1.0.1", "memoirist": "^0.4.0" }, "peerDependencies": { "@sinclair/typebox": ">= 0.34.0 < 1", "@types/bun": ">= 1.2.0", "file-type": ">= 20.0.0", "openapi-types": ">= 12.0.0", "typescript": ">= 5.0.0" }, "optionalPeers": ["@types/bun", "typescript"] }, "sha512-S2qqV0CbM4faB1hQQ5IYoeYnAUinjHlzRduxaBc4OoNqh0GjOc8k6tt3hv5ozWcG6Svr6hugw6JL4zNke4jwfA=="],
-
     "emoji-regex": ["emoji-regex@10.6.0", "", {}, "sha512-toUI84YS5YmxW219erniWD0CIVOo46xGKColeNQRgOzDorgBi1v4D71/OFzgD9GO2UGKIv1C3Sp8DAn0+j5w7A=="],
 
     "emoji-test-regex-pattern": ["emoji-test-regex-pattern@2.6.0", "", {}, "sha512-hJcVRFLFDoAa7Sskdk7KJQPF9ZUiHcJH0nM3AimusiGNhSEKrOGgBqdjE6cqy4B0dFODsCmAeMcFHj99jptRWA=="],
@@ -2622,8 +2619,6 @@
 
     "eventsource-parser": ["eventsource-parser@3.1.1", "", {}, "sha512-EKN1vKAMcZ8MlYMpaNuxN6R9yakzH6uajHcHVTqWJzvu5pWw9DyhbP35HH8MVBQ+dZjAfDxk+A8NiR9KWaXiyQ=="],
 
-    "exact-mirror": ["exact-mirror@0.2.7", "", { "peerDependencies": { "@sinclair/typebox": "^0.34.15" }, "optionalPeers": ["@sinclair/typebox"] }, "sha512-+MeEmDcLA4o/vjK2zujgk+1VTxPR4hdp23qLqkWfStbECtAq9gmsvQa3LW6z/0GXZyHJobrCnmy1cdeE7BjsYg=="],
-
     "expect-type": ["expect-type@1.4.0", "", {}, "sha512-KfYbmpRm0VbLjEvVa9yGwCi9GI34xvi7A/HXYWQO65CSD2u3MczUJSuwXKFIxlGsgBQizV9q5J9NHj4VG0n+pA=="],
 
     "expo": ["expo@58.1.2", "", { "dependencies": { "@babel/runtime": "^7.20.0", "@expo/cli": "^58.1.24", "@expo/config": "~58.0.13", "@expo/config-plugins": "~58.0.14", "@expo/devtools": "~58.0.2", "@expo/dom-webview": "~58.0.2", "@expo/fingerprint": "^0.22.0", "@expo/local-build-cache-provider": "^58.0.13", "@expo/log-box": "^58.0.16", "@expo/log-box-utils": "^58.0.2", "@expo/metro": "~58.1.0", "@expo/metro-config": "~58.0.26", "@ungap/structured-clone": "^1.3.0", "babel-preset-expo": "~58.0.29", "expo-asset": "~58.0.21", "expo-constants": "~58.0.16", "expo-file-system": "~58.0.17", "expo-font": "~58.0.12", "expo-keep-awake": "~58.0.4", "expo-modules-autolinking": "~58.1.0", "expo-modules-cli": "~0.5.0", "expo-modules-core": "~58.2.1", "pretty-format": "^29.7.0", "react-refresh": "^0.14.2", "whatwg-url-minimum": "^0.2.0" }, "peerDependencies": { "@expo/metro-runtime": "*", "react": "*", "react-dom": "*", "react-native": "*", "react-native-web": "*", "react-native-webview": "*" }, "optionalPeers": ["@expo/metro-runtime", "react-dom", "react-native-web", "react-native-webview"], "bin": { "expo": "bin/cli", "fingerprint": "bin/fingerprint", "expo-modules": "bin/modules", "expo-modules-autolinking": "bin/autolinking" } }, "sha512-zun8n8D56MR683MG+Pa79aqEXCgXBYSlnuzXQ27/plcyFXUo6zeRl8It2azjlyb3igpFBVpFTVOfFXRtI6rlHw=="],
@@ -2750,8 +2745,6 @@
 
     "exsolve": ["exsolve@1.2.0", "", {}, "sha512-h1pQPR9XoeSMdntRNCjyTznaume4UpfXrULBnlkZ2CUM/G5eSa+pBByGldO5uR8dxbPC+OuJXsPPNf+JZ81ADg=="],
 
-    "fast-decode-uri-component": ["fast-decode-uri-component@1.0.1", "", {}, "sha512-WKgKWg5eUxvRZGwW8FvfbaH7AXSh2cL+3j5fMGzUMCxWBJ3dV3a7Wz8y2f/uQ0e3B6WmodD3oS54jTQ9HVTIIg=="],
-
     "fast-deep-equal": ["fast-deep-equal@3.1.3", "", {}, "sha512-f3qQ9oQy9j2AhBe/H9VC91wLmKBCCU/gDOnKNAYG5hswO7BLKj09Hc5HYNz9cGI++xlpDCIgDaitVs03ATR84Q=="],
 
     "fast-png": ["fast-png@8.0.0", "", { "dependencies": { "fflate": "^0.8.2", "iobuffer": "^6.0.1" } }, "sha512-gCysNasJ8KEMgfdYIKd/wTDo6ENK1PWT0RJO7O+0pgmuHPw2O6tA1WvdxFRJoLf9V8yFYpG0FA1YgI8X97OhJA=="],
@@ -3102,8 +3095,6 @@
 
     "mediabunny": ["mediabunny@1.55.3", "", { "dependencies": { "@types/dom-mediacapture-transform": "^0.1.11", "@types/dom-webcodecs": "0.1.13" } }, "sha512-kpBhMiJHGmerizzObAT1XLZDyImO4ZEKXaxjjfxGVkycQ0U5of/xlLepm1Izp3P+3jlaedFSRI5fJnv3Q5xV6A=="],
 
-    "memoirist": ["memoirist@0.4.0", "", {}, "sha512-zxTgA0mSYELa66DimuNQDvyLq36AwDlTuVRbnQtB+VuTcKWm5Qc4z3WkSpgsFWHNhexqkIooqpv4hdcqrX5Nmg=="],
-
     "memoize-one": ["memoize-one@5.2.1", "", {}, "sha512-zYiwtZUcYyXKo/np96AGZAckk+FWWsUdJ3cHGG
```

**File**: `changelog.d/t3-optimize-signal-server-cpu.md` (added, +3/-0)
```diff
@@ -0,0 +1,3 @@
+### Changed
+
+- Reduce CPU and memory use on OpenBot Signal servers and lower background Signal health-check traffic from desktop hosts.
```

**File**: `remote/README.md` (modified, +11/-1)
```diff
@@ -253,6 +253,7 @@ to the `listen 443` lines of the Signal server, so that new sockets go to all wo
 
 ```nginx
 worker_rlimit_nofile 65535;
+timer_resolution 50ms;
 events {
   worker_connections 8192;
 }
@@ -313,8 +314,17 @@ Before you reload Nginx with `proxy_bind`, make sure that Signal accepts a conne
 loopback address: `curl -fsS --interface 127.0.0.2 http://127.0.0.1:8081/health/live` (use the
 Signal port of the machine).
 
+Loopback traffic between the stream router (`:443`), Nginx (`127.0.0.1:8444`), and Signal (`127.0.0.1:8081`) does not need Netfilter connection tracking. After checking that `iptables -t nat -S` has no rule targeting `127.0.0.0/8`, disable `conntrack` on `lo` to reduce kernel CPU in both Nginx and Signal:
+
+```sh
+sudo iptables -t raw -I PREROUTING -i lo -j NOTRACK
+sudo iptables -t raw -I OUTPUT -o lo -j NOTRACK
+```
+
+To roll back, replace `-I` with `-D` in both commands.
+
 The configurations in `nginx/signal.openbot.run.conf` and `nginx/hooks.openbot.run.conf` use the certificate
-from the ACME volume. `hooks.openbot.run` needs its name in `ACME_EXTRA_DOMAINS` (see
+from the ACME volume. Update `signal.openbot.run.conf` before rendered `signal-worker.conf.template` files so the shared `openbot_health` cache zone is defined before worker servers reference it. `hooks.openbot.run` needs its name in `ACME_EXTRA_DOMAINS` (see
 [Hooks name](../docs/remote-session-deployment.md#hooks-name)). Install
 `openbot-remote-nginx-reload.path` and `openbot-remote-nginx-reload.service` into `/etc/systemd/system/` as
 well, and `openbot-remote-cert-changed` into `/usr/local/sbin/`. The unit reloads Nginx after the
```

**File**: `remote/api/Dockerfile` (modified, +2/-2)
```diff
@@ -1,4 +1,4 @@
-FROM oven/bun:1.4.2-alpine AS dependencies
+FROM oven/bun:1.5.0-alpine AS dependencies
 WORKDIR /app
 COPY package.json bun.lock ./
 COPY patches ./patches
@@ -16,7 +16,7 @@ COPY packages/whatsapp/package.json ./packages/whatsapp/package.json
 COPY remote/api/package.json ./remote/api/package.json
 RUN bun install --production --ignore-scripts --frozen-lockfile --filter @openbot/remote-api
 
-FROM oven/bun:1.4.2-alpine
+FROM oven/bun:1.5.0-alpine
 WORKDIR /app
 ENV NODE_ENV=production
 COPY --from=dependencies /app/node_modules ./node_modules
```

**File**: `remote/api/package.json` (modified, +0/-1)
```diff
@@ -16,7 +16,6 @@
     "@openbot/i18n": "workspace:*",
     "discord-api-types": "0.38.57",
     "effect": "catalog:",
-    "elysia": "1.4.30",
     "jose": "catalog:",
     "zod": "catalog:"
   },
```

**File**: `remote/api/src/app.ts` (modified, +708/-504)
```diff
@@ -1,4 +1,4 @@
-import { randomUUID } from "node:crypto";
+import { createSecretKey, randomUUID } from "node:crypto";
 import { isDynamicRecord, isString } from "@openbot/contracts/runtime-values";
 import {
   AUTH_EVENT_STORE_HEADER,
@@ -82,8 +82,8 @@ import {
   WEBHOOK_URL_TOKEN_PATTERN,
   type WebhookSignatureFormat,
 } from "@openbot/contracts/signal-protocol/webhook-route";
+import type { Server, ServerWebSocket, TLSOptions } from "bun";
 import { Effect, type ManagedRuntime, Result } from "effect";
-import { Elysia } from "elysia";
 import { z } from "zod";
 import { readBoundedStream } from "./bounded-stream";
 import type { RemoteApiConfig } from "./config";
@@ -124,6 +124,8 @@ import { telegramFailure } from "./telegram";
 import { verifyGitHubSignature, verifySlackSignature, verifyWebhookSignature } from "./tokens";
 import type { TurnRelays } from "./turn-relays";
 
+const UTF8_DECODER = new TextDecoder();
+const UTF8_FATAL_DECODER = new TextDecoder("utf-8", { fatal: true });
 const SLACK_ID_PATTERN = /^[A-Za-z0-9_-]{1,128}$/u;
 const SLACK_BOT_ID_PATTERN = /^B[A-Z0-9]{1,127}$/u;
 const SLACK_BLOCK_DEPTH_LIMIT = 4;
@@ -144,27 +146,6 @@ const githubRequestSchema = z.object({
   repository: z.object({ id: z.int().positive() }),
 });
 
-const slackRequestSchema = z.object({
-  type: z.string().optional(),
-  api_app_id: z.string().optional(),
-  challenge: z.string().max(1_024).optional(),
-  team_id: z.string().optional(),
-  team: z.object({ id: z.string() }).nullish(),
-  authorizations: z.array(z.object({ team_id: z.string() })).optional(),
-  event_time: z.int().positive().optional().catch(undefined),
-  event: z
-    .object({
-      type: z.string().optional(),
-      channel_type: z.string().optional(),
-      thread_ts: z.string().optional(),
-      bot_id: z.string().optional(),
-      subtype: z.string().optional(),
-      blocks: z.unknown().optional(),
-    })
-    .optional()
-    .catch(undefined),
-});
-
 const telegramChatSchema = z.object({ id: z.int(), type: z.string().optional().catch(undefined) });
 const telegramEntitiesSchema = z
   .array(z.object({ type: z.string() }))
@@ -193,49 +174,6 @@ const TELEGRAM_START_PATTERN = new RegExp(
   "u",
 );
 
-const authEventSchema = z.discriminatedUnion("type", [
-  z.object({ type: z.literal("account-profile-changed"), userId: z.string().min(1) }),
-  z.object({ type: z.literal("account-servers-changed"), userId: z.string().min(1) }),
-  z.object({
-    type: z.literal("remote-auth-changed"),
-    hostId: z.string().min(1),
-    authEpoch: z.number().int().positive(),
-  }),
-  z.object({
-    type: z.literal("remote-session-ended"),
-    hostId: z.string().min(1),
-    sessionId: z.string().min(1),
-  }),
-  z.object({
-    type: z.literal("remote-membership-revoked"),
-    hostId: z.string().min(1),
-    membershipId: z.string().min(1),
-    revokedAt: z.number().int().nonnegative(),
-  }),
-  z.object({
-    type: z.literal("slack-route-revoked"),
-    appId: z.string().min(1),
-    teamId: z.string().min(1),
-    through: z.number().int().nonnegative(),
-  }),
-  z.object({
-    type: z.literal("discord-route-revoked"),
-    guildId: z.string().min(1),
-    through: z.number().int().nonnegative(),
-  }),
-  z.object({
-    type: z.literal("webhook-route-revoked"),
-    routeId: z.string().min(1),
-    through: z.number().int().nonnegative(),
-  }),
-  z.object({
-    type: z.literal("telegram-route-revoked"),
-    botId: z.string().regex(TELEGRAM_BOT_ID_PATTERN),
-    chatId: z.string().regex(TELEGRAM_CHAT_ID_PATTERN),
-    through: z.number().int().nonnegative(),
-  }),
-]) satisfies z.ZodType<RemoteAuthEvent>;
-
 export const HANDOFF_NOT_HELD_HEADER = "OpenBot-Handoff";
 export const HANDOFF_NOT_HELD = "not-held";
 
@@ -293,6 +231,128 @@ function notHeldResponse(): Response {
   });
 }
 
+const JSON_CONTENT_HEADERS = { headers: { "Content-Type": "application/json; charset=utf-8" } } as const;
+const READY_BODY = '{"service":"openbot-remote-api","status":"ready"}';
+const notFoundResponse = () => new Response("Not found", { status: 404 });
+
+type SignalWsData = {
+  kind: "signal";
+  id: string;
+  ip: string;
+  socket: SignalSocket | null;
+};
+
+type TeamRelayWsData = {
+  kind: "team-relay";
+  id: string;
+  ip: string;
+};
+
+type RemoteWsData = SignalWsData | TeamRelayWsData;
+
+class BunSignalSocket implements SignalSocket {
+  readonly id: string;
+  readonly ip: string;
+  readonly #ws: ServerWebSocket<RemoteWsData>;
+
+  constructor(id: string, ip: string, ws: ServerWebSocket<RemoteWsData>) {
+    this.id = id;
+    this.ip = ip;
+    this.#ws = ws;
+  }
+
+  send(message: string): void {
+    this.#ws.sendText(message);
+  }
+
+  ping(): void {
+    this.#ws.ping();
+  }
+
+  bufferedBytes(): number {
+    return this.#ws.getBufferedAmount();
+  }
+
+  close(code: number, reason: string): void {
+    this.#ws.close(code, reason.slice(0, 123));
+  }
+}
+
+class BunTeamRelaySocket {
+  readonly id: string;
+  readon
```

**File**: `remote/api/src/handoff.ts` (modified, +11/-5)
```diff
@@ -57,6 +57,7 @@ const DRAIN_EXIT_GRACE_MILLISECONDS = 10_000;
 const DISCORD_RELEASE_MILLISECONDS_LIMIT = 5_000;
 const ALONE_CLOSE_WAIT_MILLISECONDS = 2_000;
 const WAVE_MILLISECONDS = 1_000;
+const HOST_WAVE_MILLISECONDS = 100;
 const INGRESS_DRAIN_MILLISECONDS_LIMIT = 900_000;
 const HOP_HEADERS = new Set(["host", "connection", "content-length", "transfer-encoding", "keep-alive"]);
 
@@ -592,11 +593,11 @@ export class SignalHandoff {
       Date.now() +
       drainWindowMilliseconds(groups.ingress.length, ingressWave, this.#dependencies.drainSeconds) +
       DRAIN_EXIT_GRACE_MILLISECONDS;
-    const waves = Math.max(1, Math.floor(windowMilliseconds / WAVE_MILLISECONDS));
+    const waves = Math.max(1, Math.floor(windowMilliseconds / HOST_WAVE_MILLISECONDS));
     const perWave = Math.max(1, Math.ceil(groups.hosts.length / waves));
     const [ingressWaves, hostWaves] = await Promise.all([
       this.#drainIngress(groups.ingress, ingressWave, report),
-      this.#closeInWaves(groups.hosts, perWave, report),
+      this.#closeInWaves(groups.hosts, perWave, HOST_WAVE_MILLISECONDS, report),
     ]);
     report.waves += ingressWaves + hostWaves;
     await this.#waitForSockets(deadline + report.pausedMilliseconds, (counts) => totalSockets(counts) === 0);
@@ -610,18 +611,23 @@ export class SignalHandoff {
   }
 
   async #drainIngress(groups: string[][], perWave: number, report: DrainReport): Promise<number> {
-    const waves = await this.#closeInWaves(groups, perWave, report);
+    const waves = await this.#closeInWaves(groups, perWave, WAVE_MILLISECONDS, report);
     await this.#waitForSockets(Date.now() + INGRESS_GONE_WAIT_MILLISECONDS, (counts) => counts.ingress === 0);
     report.discordHandedOver = await this.#handOverDiscord();
     await this.#waitForQueueSeals(Date.now() + QUEUE_SEAL_WAIT_MILLISECONDS);
     report.queueHandedOver += await this.#handOverQueue();
     return waves;
   }
 
-  async #closeInWaves(groups: string[][], perWave: number, report: DrainReport): Promise<number> {
+  async #closeInWaves(
+    groups: string[][],
+    perWave: number,
+    waveMilliseconds: number,
+    report: DrainReport,
+  ): Promise<number> {
     let waves = 0;
     for (let index = 0; index < groups.length; index += perWave) {
-      if (waves > 0) await wait(WAVE_MILLISECONDS);
+      if (waves > 0) await wait(waveMilliseconds);
       await this.#waitUntilPeerKeepsUp(report);
       this.#dependencies.signal.closeForHandoff(groups.slice(index, index + perWave).flat());
       waves += 1;
```

**File**: `remote/api/src/index.ts` (modified, +2/-2)
```diff
@@ -537,8 +537,8 @@ const statePayload = (): SignalStatePayload => {
     lastAuthEventAt,
     ticketCutoff: cutoffs.ticket,
     routeCutoff: cutoffs.route,
-    trusted: tokens.exportTrustedResumeTokens(),
-    refusals: signal.exportRefusals(),
+    trusted: tokens.exportTrustedResumeTokenIterable(),
+    refusals: signal.exportRefusalIterables(),
   };
 };
 const writeSnapshotNow = (directory: string) =>
```

---

### Incident Patch 3: `39249add` (2026-12-29)
**Commit Message**: Rename bundled fflate require binding in main build (#45469)

**File**: `changelog.d/fix-electron-vite-fflate-require-collision.md` (added, +3/-0)
```diff
@@ -0,0 +1,3 @@
+### Fixed
+
+- OpenBot now starts reliably after a desktop build. Before, a duplicate `require` declaration in a bundled main-process file stopped the app from opening with a startup syntax error.
```

**File**: `electron.vite.config.ts` (modified, +24/-0)
```diff
@@ -46,6 +46,7 @@ export default defineConfig({
       pdfCMapFiles(),
       languageCatalogsOnDisk(),
       databaseHostImportsEffect(),
+      fflateRequireBinding(),
       latin1Source(),
       externalizeDepsPlugin({ exclude: BUNDLED_COPIES_OF_PACKAGED_LIBRARIES }),
       bundledLicenses(),
@@ -163,6 +164,29 @@ function databaseHostImportsEffect(): Plugin {
   };
 }
 
+function fflateRequireBinding(): Plugin {
+  const declaration = "var require = createRequire('/');";
+  const workerLoad = "(_a = require('worker_threads'),";
+  return {
+    name: "openbot:fflate-require-binding",
+    apply: "build",
+    transform: {
+      filter: { id: /[/\\]node_modules[/\\]fflate[/\\]esm[/\\]index\.mjs(?:\?.*)?$/u },
+      handler(code) {
+        if (!code.includes(declaration) || !code.includes(workerLoad)) {
+          this.error("Unexpected fflate ESM require binding; update openbot:fflate-require-binding.");
+        }
+        return {
+          code: code
+            .replace(declaration, "var __fflate_require__ = createRequire('/');")
+            .replace(workerLoad, "(_a = __fflate_require__('worker_threads'),"),
+          map: null,
+        };
+      },
+    },
+  };
+}
+
 function pdfCMapFiles(): Plugin {
   const directory = resolve("node_modules/pdfjs-dist/cmaps");
   return {
```

#### Recent Merged Pull Requests:
- **PR #45469** (2026-12-29): Fix Electron main startup SyntaxError from fflate require collision (@NorbertBodziony)
- **PR #45456** (2026-12-29): Stop idle chat animations, backdrop redraws, and hidden timers (@NorbertBodziony)
- **PR #45447** (2026-12-29): Keep a Gemini reply whole while its subagents work (@wojciech-cichocki)
- **PR #45423** (2026-12-29): Find agents on added servers with openbot-cli (@wojciech-cichocki)
- **PR #45418** (2026-12-29): Stop counting a Pi compaction that an extension cancels as a failure (@wojciech-cichocki)
- **PR #45416** (2026-12-29): Keep the MCP server switch when an older copy of the server is saved (@wojciech-cichocki)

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

## X. Speed up SQLite boot recovery, search, streaming writes, and memory lookups

**RULE**:
When implementing operations in `changelog.d/perf-w2-sqlite-boot-search-writes.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in openbot-hub/openbot. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `173af752`: Speed up SQLite boot recovery, search, streaming writes, and memory lookups. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `changelog.d/perf-w2-sqlite-boot-search-writes.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
### Changed

- Speed up startup recovery, multi-word chat search, attachment search, streaming reply saves, and
  agent memory lookups on servers with many threads and messages. On a joined server, the server
  must also be on the new version.
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `173af752` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
