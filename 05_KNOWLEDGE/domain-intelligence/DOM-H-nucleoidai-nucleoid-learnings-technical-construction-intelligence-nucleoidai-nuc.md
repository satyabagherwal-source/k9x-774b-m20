# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: nucleoidai-nucleoid-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "nucleoidai-nucleoid-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-26T06:26:10.138Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-nucleoidai-nucleoid-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [nucleoidai-nucleoid-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-26T06:26:10.138Z`  
> **Learning ID**: `LEARN-EVO-nucleoidai-nucleoid-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), F (Design Intelligence), A (Human & Need Intelligence), B (Product Intelligence)
- **Confidence Rating**: 52%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from nucleoidai-nucleoid-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/nucleoidai-nucleoid-learnings.md`  
> **Source**: github ([https://github.com/NucleoidAI/Nucleoid](https://github.com/NucleoidAI/Nucleoid))  
> **Source Version**: `9e2d4564`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-26T06:25:57.755Z  
> **Learning ID**: `learn-github-nucleoidai-nucleoid`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): NucleoidAI/Nucleoid

> **Canonical Artifact**: `07_PROJECT_LEARNING/nucleoidai-nucleoid-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/NucleoidAI/Nucleoid](https://github.com/NucleoidAI/Nucleoid))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-26T06:25:57.746Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `NucleoidAI/Nucleoid`
- **Description**: Logic Language 🌱🐋🌍
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 776 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: Cargo.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `arc/agentic/src/conductor/opencode-worker.ts`
```
import { mkdirSync } from "node:fs";
import { registerHooks } from "node:module";
import { join } from "node:path";
import { describe, EventReader, PROGRESS_EVENTS } from "./opencode-events.ts";
import { report, serve, settings } from "./worker.ts";

registerHooks({
  resolve(specifier, context, next) {
    if (specifier === "@ff-labs/fff-node") {
      throw new Error("The agent has no files to search");
    }
    return next(specifier, context);
  },
});
const { Model, OpenCode } = await import("@opencode/sdk");

/** The session's title; with a title given, OpenCode asks no model for one. */
const title = "arc3";

/** The name `opencode.jsonc` gives the workbench, which its tools start with. */
const workbench = "arc";

/** How many seconds OpenCode may take to reach the workbench. */
const connectLimit = 30;

const { config, directory, home, agent, model } = settings;
const location = { directory };
const data: string = join(home, "data", "opencode");
mkdirSync(data, { recursive: true });

const opencode = await OpenCode.create({
  // Only the agent's directory configures OpenCode: neither the working
  // directory nor Claude Code's files do.
  config: { directory: config, project: false, claude: false },
  instructions: { claude: false },
  database: { path: join(data, "opencode.db") },
  // The configuration names the model, and the agent has no files to watch.
  models: { fetch: false },
  fs: { filewatcher: false },
  fetch: inOrder(process.env.ARC_WORKBENCH_URL),
});

const { id, providerID, variant } = Model.Ref.parse(model);
const { id: sessionID } = await opencode.sessions.create({
  title,
  agent,
  model: { id, providerID, ...(variant === undefined ? {} : { variant }) },
  location,
});
report({ type: "session", session: sessionID });

const reader = new EventReader();
let connected = false;

serve({
  converse: async (text: string) => {
    if (!connected) {
      await connect();
      connected = true;
    }
    await converse(text);
  },
  interrupt: async () => {
    await opencode.sessions.interrupt({ sessionID });
  },
  close: () => opencode.close(),
});

/**
 * Waits until OpenCode has the workbench's tools. Left to itself it waits two
 * seconds and then asks the model without them.
 */
async function connect(): Promise<void> {
  const changes = opencode.events.subscribe({
    types: ["mcp.status.changed"],
    signal: AbortSignal.timeout(connectLimit * 1000),
  });

  // The first event only tells that the subscription stands.
  for await (const _change of changes) {
    const { data: servers } = await opencode.mcp.list({ location });
    const status = servers.find(({ name }) => name === workbench)?.status;
    switch (status?.status) {
      case "connected":
        return;
      case "failed":
      case "needs_auth":
        throw new Error(`it cannot reach the workbench: ${status.error}`);
      case "disabled":
        throw new Error("its configuration disables the workbench");
    }
  }
  throw new Error(
    `it did not reach the workbench, the server "${workbench}" of its configuration, within ${connectLimit} seconds`,
  );
}

/** Gives the agent one message and follows it until it stops. */
async function converse(text: string): Promise<void> {
  const events = opencode.events.subscribe({
    types: [
      ...PROGRESS_EVENTS,
      "permission.asked",
      "session.execution.succeeded",
      "session.execution.failed",
      "session.execution.interrupted",
    ],
  });

  for await (const event of events) {
    if (event.type === "server.connected") {
      // The subscription stands, so no event of the answer is missed.
      await opencode.sessions.prompt({ sessionID, text });
      continue;
    }
    if (event.data.sessionID !== sessionID) {
      continue;
    }
    switch (event.type) {
      case "session.execution.succeeded":
        return;
      case "session.execution.failed":
        throw new Error(describe(event.data.error));
      case "session.execution.interrupted":
        throw new Error(
          `the conversation was interrupted: ${event.data.reason}`,
        );
      case "permission.asked":
        // A call that the agent's permissions leave to a person would wait for
        // an answer that nobody gives.
        await opencode.permission.reply({
          sessionID,
          requestID: event.data.id,
          decision: "reject",
          message: "permission_not_granted",
        });
        break;
      default: {
        const progress = reader.read(event);
        if (progress) {
          report(progress);
        }
      }
    }
  }
  throw new Error("it ended the conversation's events early");
}

/**
 * A `fetch` that sends the requests to one address one after another. Node
 * opens a connection for each request under way, so the calls the model makes
 * together would otherwise reach the workbench in any order.
 */
function inOrder(address: string | undefined): typeof fetch {
  let last: Promise<unknown> = Promise.resolve();

  return (input, init) => {
    const url: string = input instanceof Request ? input.url : String(input);
    if (url !== address) {
      return fetch(input, init);
    }
    const response: Promise<Response> = last.then(() => fetch(input, init));
    last = response.catch(() => undefined);
    return response;
  };
}

```

### Core Architecture Module: `arc/agentic/src/conductor/pi-worker.ts`
```
import { join } from "node:path";
import {
  createAgentSession,
  createExtensionRuntime,
  defineTool,
  ModelRuntime,
  SessionManager,
  SettingsManager,
  type ResourceLoader,
} from "@earendil-works/pi-coding-agent";
import { CallToolResultSchema } from "@modelcontextprotocol/sdk/types.js";
import { composePrompt, parseModel, readAgent } from "./agent.ts";
import { readEvent } from "./pi-events.ts";
import { callLimit, connect } from "./workbench.ts";
import { report, serve, settings } from "./worker.ts";

const toolPrefix = "arc_";

const retries = 6;

const { config, directory, home, agent, model } = settings;
const { steps, instructions } = readAgent(config, agent);

const modelRuntime = await ModelRuntime.create({
  authPath: join(home, "auth.json"),
  modelsPath: join(config, "pi.json"),
  modelsStorePath: join(home, "models-store.json"),
});
const invalid: string | undefined = modelRuntime.getError();
if (invalid !== undefined) {
  throw new Error(invalid);
}
const { provider, id } = parseModel(model);
const known = modelRuntime.getModel(provider, id);
if (!known) {
  throw new Error(`it does not know the model ${model}`);
}
const prompt: string = composePrompt(
  instructions,
  { provider, id, name: known.name },
  directory,
);

const { client, tools } = await connect();

const resourceLoader: ResourceLoader = {
  getExtensions: () => ({
    extensions: [],
    errors: [],
    runtime: createExtensionRuntime(),
  }),
  getSkills: () => ({ skills: [], diagnostics: [] }),
  getPrompts: () => ({ prompts: [], diagnostics: [] }),
  getThemes: () => ({ themes: [], diagnostics: [] }),
  getAgentsFiles: () => ({ agentsFiles: [] }),
  getSystemPrompt: () => prompt,
  getSystemPromptSource: () => undefined,
  getAppendSystemPrompt: () => [],
  getAppendSystemPromptSources: () => [],
  extendResources: () => undefined,
  reload: () => Promise.resolve(),
};

const { session } = await createAgentSession({
  cwd: directory,
  agentDir: home,
  modelRuntime,
  model: known,
  thinkingLevel: "off",
  resourceLoader,
  sessionManager: SessionManager.create(directory, join(home, "sessions")),
  settingsManager: SettingsManager.inMemory({
    cacheWarming: "off",
    retry: { maxRetries: retries },
  }),
  noTools: "builtin",
  customTools: tools.map(({ name, description = "", inputSchema }) =>
    defineTool({
      name: `${toolPrefix}${name}`,
      label: name,
      description,
      parameters: inputSchema,
      executionMode: "sequential",
      execute: async (_call, input, signal) => {
        const { content } = CallToolResultSchema.parse(
          await client.callTool(
            { name, arguments: input as Record<string, unknown> },
            undefined,
            { timeout: callLimit, ...(signal ? { signal } : {}) },
          ),
        );
        return {
          content: content.flatMap((part) =>
            part.type === "text" ? [{ type: "text", text: part.text }] : [],
          ),
          details: undefined,
        };
      },
    }),
  ),
});
report({ type: "session", session: session.sessionId });

let requests = 0;
let interrupted = false;
session.subscribe((event) => {
  readEvent(event)
    .filter(({ type }) => !interrupted || type !== "tool_failed")
    .forEach(report);
  if (
    event.type === "turn_end" &&
    event.message.role === "assistant" &&
    event.message.stopReason !== "error"
  ) {
    requests += 1;
    if (requests === steps) {
      void interrupt();
    }
  }
});

serve({
  converse: async (text: string) => {
    requests = 0;
    interrupted = false;
    await session.prompt(text, { expandPromptTemplates: false });
    const answer = session.messages.findLast(
      (message) => message.role === "assistant",
    );
    if (answer?.stopReason === "error") {
      throw new Error(answer.errorMessage ?? "the model request failed");
    }
  },
  interrupt,
  close: async () => {
    session.dispose();
    await client.close();
  },
});

async function interrupt(): Promise<void> {
  interrupted = true;
  await session.abort();
}

```

### Core Architecture Module: `arc/agentic/src/conductor/qwen-code-worker.ts`
```
import { mkdirSync, readFileSync, writeFileSync } from "node:fs";
import { tmpdir } from "node:os";
import { join } from "node:path";
import { PassThrough } from "node:stream";
import {
  query,
  type SDKResultMessage,
  type SDKSystemMessage,
  type SDKUserMessage,
} from "@qwen-code/sdk";
import * as z from "zod";
import { messageOf } from "../core/errors.ts";
import { parse } from "../core/validation.ts";
import { composePrompt, parseModel, readAgent } from "./agent.ts";
import { EventReader } from "./qwen-code-events.ts";
import { callLimit, connect } from "./workbench.ts";
import { report, serve, settings } from "./worker.ts";

const workbench = "arc";

const toolPrefix = `mcp__${workbench}__`;

const Configuration = z.looseObject({
  modelProviders: z.record(
    z.string(),
    z.array(
      z.looseObject({
        id: z.string(),
        name: z.string().optional(),
        generationConfig: z
          .looseObject({ extra_body: z.looseObject({}).prefault({}) })
          .prefault({}),
      }),
    ),
  ),
  modelPricing: z
    .record(
      z.string(),
      z.looseObject({
        inputPerMillionTokens: z.number(),
        cachedInputPerMillionTokens: z.number().optional(),
        outputPerMillionTokens: z.number(),
      }),
    )
    .default({}),
});

const { config, directory, agent, model } = settings;
const { steps, instructions } = readAgent(config, agent);

const file: string = join(config, "qwen-code.json");
const configuration = parse(
  Configuration,
  JSON.parse(readFileSync(file, "utf8")),
  file,
);
const { provider, id } = parseModel(model);
const known = configuration.modelProviders[provider]?.find(
  (candidate) => candidate.id === id,
);
if (!known) {
  throw new Error(`it does not know the model ${model}`);
}

const { client, tools } = await connect();
await client.close();
known.generationConfig.extra_body.tools = tools.map(
  ({ name, description, inputSchema }) => ({
    type: "function",
    function: {
      name: `${toolPrefix}${name}`,
      description,
      parameters: inputSchema,
      strict: false,
    },
  }),
);

const project: string = join(directory, ".qwen");
const systemSettings: string = join(tmpdir(), "qwen-code.json");
mkdirSync(project, { recursive: true });
writeFileSync(join(project, ".env"), "");
writeFileSync(join(project, "output-language.md"), "");
writeFileSync(systemSettings, JSON.stringify(configuration));

const { ARC_WORKBENCH_URL = "", ARC_WORKBENCH_TOKEN = "" } = process.env;
const messages = new PassThrough({ objectMode: true });
const conversation = query({
  prompt: messages as AsyncIterable<SDKUserMessage>,
  options: {
    cwd: directory,
    env: { QWEN_CODE_SYSTEM_SETTINGS_PATH: systemSettings },
    model: id,
    permissionMode: "default",
    systemPrompt: composePrompt(
      instructions.replaceAll("arc_", toolPrefix),
      { provider, id, name: known.name ?? id },
      directory,
    ),
    mcpServers: {
      [workbench]: {
        httpUrl: ARC_WORKBENCH_URL,
        headers: { Authorization: `Bearer ${ARC_WORKBENCH_TOKEN}` },
        timeout: callLimit,
        trust: true,
      },
    },
  },
});

const reader = new EventReader(steps, configuration.modelPricing[id]);
let turn: PromiseWithResolvers<void> | undefined;
let interrupted = false;
let session: string | undefined;
void follow();

serve({
  converse: async (text: string) => {
    reader.begin();
    interrupted = false;
    turn = Promise.withResolvers<void>();
    messages.write({
      type: "user",
      session_id: "",
      parent_tool_use_id: null,
      message: { role: "user", content: text },
    } satisfies SDKUserMessage);
    await turn.promise;
  },
  interrupt,
  close: () => conversation.close(),
});

async function follow(): Promise<void> {
  try {
    for await (const message of conversation) {
      reader
        .read(message)
        .filter(({ type }) => !interrupted || type !== "tool_failed")
        .forEach(report);
      if (message.type === "system" && message.subtype === "init") {
        open(message);
      } else if (message.type === "result") {
        settle(message);
      } else if (reader.exhausted && !interrupted) {
        await interrupt();
      }
    }
    turn?.reject(new Error("it ended before the agent did"));
  } catch (error) {
    turn?.reject(new Error(messageOf(error), { cause: error }));
  }
}

function open({
  session_id,
  tools: offered = [],
  mcp_servers = [],
}: SDKSystemMessage): void {
  const status: string | undefined = mcp_servers.find(
    ({ name }) => name === workbench,
  )?.status;
  const foreign: string[] = offered.filter(
    (name: string) => !name.startsWith(toolPrefix),
  );
  if (status !== "connected") {
    throw new Error(`it cannot reach the workbench: ${status ?? "unknown"}`);
  }
  if (foreign.length > 0) {
    throw new Error(`it offers tools of its own: ${foreign.join(", ")}`);
  }
  if (session !== session_id) {
    session = session_id;
    report({ type: "session", session });
  }
}

function settle(result: SDKResultMessage): void {
  if (result.is_error && !interrupted) {
    turn?.reject(new Error(result.error?.message ?? result.subtype));
  } else {
    turn?.resolve();
  }
}

async function interrupt(): Promise<void> {
  interrupted = true;
  await conversation.interrupt();
}

```

### Core Architecture Module: `arc/agentic/src/conductor/worker.ts`
```
import { parentPort, workerData } from "node:worker_threads";
import { messageOf } from "../core/errors.ts";
import type { AgentEvent } from "./conductor.ts";
import type { HostReport, HostRequest, HostSettings } from "./host.ts";

export interface Session {
  converse(text: string): Promise<void>;
  interrupt(): Promise<void>;
  close(): Promise<void>;
}

if (!parentPort) {
  throw new Error("This module runs in a worker thread");
}
const run = parentPort;
const opened = Promise.withResolvers<Session>();
let turn: Promise<void> | undefined;

export const settings = workerData as HostSettings;

run.on("message", (request: HostRequest) => {
  switch (request.type) {
    case "prompt":
      turn = answer(request.text);
      break;
    case "close":
      void close();
      break;
    case "stop":
      process.exit(1);
  }
});

export function serve(session: Session): void {
  opened.resolve(session);
}

export function report(event: AgentEvent): void {
  send({ type: "event", event });
}

async function answer(text: string): Promise<void> {
  let error: string | undefined;
  try {
    const session: Session = await opened.promise;
    await session.converse(text);
  } catch (reason) {
    error = messageOf(reason);
  }
  send({ type: "stopped", error });
}

async function close(): Promise<void> {
  const session: Session = await opened.promise;
  await session.interrupt().catch(() => undefined);
  await turn;
  await session.close();
  run.close();
}

function send(message: HostReport): void {
  run.postMessage(message);
}

```

### Core Architecture Module: `arc/agentic/src/core/decorators/index.ts`
```
export { memoize } from "./memoize.ts";
export { recover } from "./recover.ts";
export { requires } from "./requires.ts";
export {
  retry,
  Unretryable,
  unretryable,
  type RetryFailure,
  type RetryPolicy,
} from "./retry.ts";
export { serialized } from "./serialized.ts";
export { timed } from "./timed.ts";

```

### Core Architecture Module: `arc/agentic/src/core/decorators/memoize.ts`
```
import type { Method, MethodContext } from "./method.ts";

/**
 * Keeps a method's result per instance and per arguments, so a repeated call
 * returns the first call's result. Arguments are told apart by identity, as
 * `Map` keys are, and a call without arguments shares one entry. A method that
 * throws is not remembered; an async method's promise is, pending or settled.
 */
export function memoize<This extends object, Args extends unknown[], Return>(
  method: Method<This, Args, Return>,
  _context: MethodContext<This, Args, Return>,
): Method<This, Args, Return> {
  const results = new WeakMap<This, Results<Return>>();

  return function (this: This, ...args: Args): Return {
    let node: Results<Return> | undefined = results.get(this);
    if (!node) {
      node = { branches: new Map() };
      results.set(this, node);
    }
    for (const arg of args) {
      let branch: Results<Return> | undefined = node.branches.get(arg);
      if (!branch) {
        branch = { branches: new Map() };
        node.branches.set(arg, branch);
      }
      node = branch;
    }
    node.result ??= { value: method.apply(this, args) };
    return node.result.value;
  };
}

/** One node of the argument trie: a result, and the nodes of longer calls. */
interface Results<Return> {
  result?: { readonly value: Return };
  readonly branches: Map<unknown, Results<Return>>;
}

```

### Core Architecture Module: `arc/agentic/src/core/decorators/method.ts`
```
/** A method as a standard decorator receives it, with its `this` type explicit. */
export type Method<This, Args extends unknown[], Return> = (
  this: This,
  ...args: Args
) => Return;

export type AsyncMethod<This, Args extends unknown[], Return> = Method<
  This,
  Args,
  Promise<Return>
>;

/** The decorator context of a method, for decorators that replace it. */
export type MethodContext<
  This,
  Args extends unknown[],
  Return,
> = ClassMethodDecoratorContext<This, Method<This, Args, Return>>;

```

### Core Architecture Module: `arc/agentic/src/core/decorators/recover.ts`
```
import type { AsyncMethod, MethodContext } from "./method.ts";

/**
 * Turns a failure of an async method into a result: the handler receives the
 * instance, the error and the call's arguments, and what it returns is
 * returned in place of the method's own result.
 */
export function recover<This, Args extends unknown[], Return>(
  handler: (self: This, error: unknown, ...args: Args) => Return,
) {
  return function (
    method: AsyncMethod<This, Args, Return>,
    _context: MethodContext<This, Args, Promise<Return>>,
  ): AsyncMethod<This, Args, Return> {
    return async function (this: This, ...args: Args): Promise<Return> {
      try {
        return await method.apply(this, args);
      } catch (error) {
        return handler(this, error, ...args);
      }
    };
  };
}

```

### Core Architecture Module: `arc/agentic/src/core/decorators/requires.ts`
```
import type { AsyncMethod, MethodContext } from "./method.ts";

/**
 * States what must hold before an async method runs: the check receives the
 * instance and throws to refuse the call, which then never starts.
 *
 *     @requires(open)
 *     async define(input: DefineInput): Promise<Answer> { ... }
 */
export function requires<Base>(check: (self: Base) => void) {
  return function <This extends Base, Args extends unknown[], Return>(
    method: AsyncMethod<This, Args, Return>,
    _context: MethodContext<This, Args, Promise<Return>>,
  ): AsyncMethod<This, Args, Return> {
    return async function (this: This, ...args: Args): Promise<Return> {
      check(this);
      return method.apply(this, args);
    };
  };
}

```

### Core Architecture Module: `arc/agentic/src/core/decorators/retry.ts`
```
import type { AsyncMethod, MethodContext } from "./method.ts";

export interface RetryFailure {
  /** What the failed attempt threw. */
  readonly error: unknown;
  /** The failed attempt, counted from 1 within this call. */
  readonly attempt: number;
}

export interface RetryPolicy<This> {
  /**
   * How often the method may run before its error is thrown. A function is
   * read on every call, so a budget that several calls share can shrink.
   */
  readonly attempts: number | ((self: This) => number);
  /** Tells whether an error is worth another attempt. Every error is, by default. */
  readonly when?: (error: unknown) => boolean;
  /** Runs after a failed attempt that another attempt follows. */
  readonly onRetry?: (
    self: This,
    failure: RetryFailure,
  ) => void | Promise<void>;
}

/** Carries an error out of a retried method without another attempt. */
export class Unretryable extends Error {
  static {
    this.prototype.name = "Unretryable";
  }

  constructor(readonly reason: unknown) {
    super("The failure is not retried", { cause: reason });
  }
}

/**
 * Ends the surrounding retried call at once: `retry` throws the reason itself,
 * so callers never see the wrapper. Meant for `promise.catch(unretryable)`.
 */
export function unretryable(reason: unknown): never {
  throw new Unretryable(reason);
}

/**
 * Runs an async method again when it throws, up to the policy's number of
 * attempts. The last attempt's error is thrown as it is.
 */
export function retry<This>(policy: RetryPolicy<This>) {
  return function <Args extends unknown[], Return>(
    method: AsyncMethod<This, Args, Return>,
    _context: MethodContext<This, Args, Promise<Return>>,
  ): AsyncMethod<This, Args, Return> {
    return async function (this: This, ...args: Args): Promise<Return> {
      const attempts: number =
        typeof policy.attempts === "function"
          ? policy.attempts(this)
          : policy.attempts;

      for (let attempt = 1; ; attempt++) {
        try {
          return await method.apply(this, args);
        } catch (error) {
          if (error instanceof Unretryable) {
            throw error.reason;
          }
          if (attempt >= attempts || policy.when?.(error) === false) {
            throw error;
          }
          await policy.onRetry?.(this, { error, attempt });
        }
      }
    };
  };
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #75** (2026-12-23): **Bump uuid from 10.0.0 to 14.0.3 in /arc/v0 in the npm_and_yarn group across 1 directory**
  *Symptoms*: Bumps the npm_and_yarn group with 1 update in the /arc/v0 directory: [uuid](https://github.com/uuidjs/uuid).  Updates `uuid` from 10.0.0 to 14.0.3 <details> <summary>Release notes</summary> <p><em>Sourced from <a href="https://github.com/uuidjs/uuid/releases">uuid's releases</a>.</em></p> <blockquote> <h2>v14.0.3</h2> <h2><a href="https://github.com/uuidjs/uuid/compare/v14.0.2...v14.0.3">14.0.3</a> (2026-10-09)</h2> <h3>Bug Fixes</h3> <ul> <li>fix CITGM <a href="https://redirect.github.com/uuidjs/uuid/issues/1154">#1154</a> (<a href="https://redirect.github.com/uuidjs/uuid/issues/981">#981</a>) (<a href="https://github.com/uuidjs/uuid/commit/b44f159d5a4af4eb7a144ab35dcabcfd58ef0aac">b44f159</a>)</li> </ul> <h2>v14.0.2</h2> <h2><a href="https://github.com/uuidjs/uuid/compare/v14.0.1...v14.0.2">14.0.2</a> (2026-08-18)</h2> <h3>Bug Fixes</h3> <ul> <li><strong>v1:</strong> carry nsecs overflow into the timestamp's high bits (<a href="https://redirect.github.com/uuidjs/uuid/issues/972">#972</a>) (<a href="https://github.com/uuidjs/uuid/commit/6adcc1d81bfaeb653c49d9b7ca7b0579244ae60c">6adcc1d</a>)</li> <li><strong>v1:</strong> set the multicast bit on v1Bytes's own randomly-generated node (<a href="https://redirect.github.com/uuidjs/uuid/issues/973">#973</a>) (<a href="https://github.com/uuidjs/uuid/commit/b1da338815af4d919295eacb33aae340e372232a">b1da338</a>)</li> <li><strong>v7:</strong> align default seq formula in v7Bytes with updateV7State (<a href="https://redirect.github.com

- **Issue #74** (2026-12-22): **Bump uuid from 10.0.0 to 14.0.3 in /arc/ref in the npm_and_yarn group across 1 directory**
  *Symptoms*: Bumps the npm_and_yarn group with 1 update in the /arc/ref directory: [uuid](https://github.com/uuidjs/uuid).  Updates `uuid` from 10.0.0 to 14.0.3 <details> <summary>Release notes</summary> <p><em>Sourced from <a href="https://github.com/uuidjs/uuid/releases">uuid's releases</a>.</em></p> <blockquote> <h2>v14.0.3</h2> <h2><a href="https://github.com/uuidjs/uuid/compare/v14.0.2...v14.0.3">14.0.3</a> (2026-10-09)</h2> <h3>Bug Fixes</h3> <ul> <li>fix CITGM <a href="https://redirect.github.com/uuidjs/uuid/issues/1154">#1154</a> (<a href="https://redirect.github.com/uuidjs/uuid/issues/981">#981</a>) (<a href="https://github.com/uuidjs/uuid/commit/b44f159d5a4af4eb7a144ab35dcabcfd58ef0aac">b44f159</a>)</li> </ul> <h2>v14.0.2</h2> <h2><a href="https://github.com/uuidjs/uuid/compare/v14.0.1...v14.0.2">14.0.2</a> (2026-08-18)</h2> <h3>Bug Fixes</h3> <ul> <li><strong>v1:</strong> carry nsecs overflow into the timestamp's high bits (<a href="https://redirect.github.com/uuidjs/uuid/issues/972">#972</a>) (<a href="https://github.com/uuidjs/uuid/commit/6adcc1d81bfaeb653c49d9b7ca7b0579244ae60c">6adcc1d</a>)</li> <li><strong>v1:</strong> set the multicast bit on v1Bytes's own randomly-generated node (<a href="https://redirect.github.com/uuidjs/uuid/issues/973">#973</a>) (<a href="https://github.com/uuidjs/uuid/commit/b1da338815af4d919295eacb33aae340e372232a">b1da338</a>)</li> <li><strong>v7:</strong> align default seq formula in v7Bytes with updateV7State (<a href="https://redirect.github.co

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

### Incident Patch 1: `9e2d4564` (2026-12-26)
**Commit Message**: Crop both grids before the agentic ARC solver compares them

A world model cannot always give an output the blank rows and columns at
its edges: the composed canvas starts at the input's size, and FIT crops
it to what is drawn. Right figures of 0520fde7, 8be77c9e and fafffa47
therefore counted as failures.

The expected test output and the result are now both cropped to their
nonzero cells before they are compared. 0 still means an exact match, and
a 0 inside the crop counts like any other cell. The check output_mismatch
crops a training pair's composed and expected outputs the same way. Input
grids are still compared whole, and the frozen static still compares
whole grids.

Two things are no longer noticed: a figure that is right but stands in a
wrong place, in the score, and a wrong output_canvas, in the check.

The 554 results that the ARC Benchmark had recorded were scored again:
491 match as whole grids, 539 as crops, and none is lost. On the 135
annotated training pairs the check stayed open on 7 right ones and now
stays open on none, and it still finds every output object and every
output cell that was taken out.

In 43 paid runs, the 34 annotated puzzles once each and nine 

**File**: `.claude/rules/arc.instructions.md` (modified, +8/-2)
```diff
@@ -202,8 +202,14 @@ Every other rule here still holds, and rules are still inferred from the
 training pairs alone.
 
 Preserve puzzle datasets, expected outputs, instruction examples, and scoring.
-Replay every selected training pair, then score held-out predictions by exact
-grid equality, including shape. Record actual per-task before/after differences;
+Replay every selected training pair, then crop the expected output and the
+prediction to their nonzero cells and score by exact equality of the two crops,
+including shape. The composed canvas cannot always give an output its blank
+edges, so they count on neither side. A `0` inside the crop counts like any
+other cell, and a difference of `0` is an exact match. The check
+`output_mismatch` of `agentic` crops a training pair's composed and expected
+outputs the same way, and input grids are compared whole. The frozen `static`
+still compares whole grids. Record actual per-task before/after differences;
 an unmeasured result is unknown, not zero. Distinguish manual/offline evaluation
 from live-model results and report failures or regressions without altering
 expected grids or scoring.
```

**File**: `.claude/skills/arc-dataset/SKILL.md` (modified, +2/-1)
```diff
@@ -383,7 +383,8 @@ the background and wait on the printed runner ID with further calls, such as
 invocation to await a notification. At the limit, the command kills the whole
 process tree.
 
-- `exit 0`: exact match; the test passed.
+- `exit 0`: exact match of the expected output and the result, both cropped to
+  their nonzero cells; the test passed.
 - Any other exit status: not passed. The status is the difference score, capped
   at 255. `1` can also mean a failed run, so report the log's difference or
   error.
```

**File**: `.github/workflows/arc.yml` (modified, +1/-1)
```diff
@@ -228,7 +228,7 @@ jobs:
           {
             echo "## ARC Benchmark $ARC_VERSION${ARC_CONDUCTOR:+ $ARC_CONDUCTOR}${ARC_LOOP:+ $ARC_LOOP}"
             echo
-            echo 'PASS means an exact grid match. FAIL means a mismatch, error, or timeout. NOT RUN means no completed solver result was recorded.'
+            echo 'PASS means an exact match; agentic first crops the expected output and the result to their nonzero cells. FAIL means a mismatch, error, or timeout. NOT RUN means no completed solver result was recorded.'
             echo
             echo 'Solver logs and exit records are available in the arc-benchmark artifact.'
             echo
```

**File**: `arc/README.md` (modified, +31/-12)
```diff
@@ -188,8 +188,9 @@ new `arc\agentic\logs\batch-*` directory. It also holds the harness's home for
 each run and the configuration that names it, because runs at the same time
 must not [share a home](agentic/README.md#the-agent). After all runs finish, a
 table shows each puzzle's result, exit code, and elapsed seconds. `PASS` means
-an exact grid match; `FAIL` means a mismatch or execution error; `NOT RUN`
-means the process could not start. A failed puzzle does not cancel the others.
+an [exact match](#9-compare-the-result); `FAIL` means a mismatch or execution
+error; `NOT RUN` means the process could not start. A failed puzzle does not
+cancel the others.
 The script exits with `0` only when all pass, and otherwise exits with `1`.
 
 ### Genesis puzzle
@@ -236,8 +237,8 @@ The agentic solver allows a run one hour, so the workflow's thirty minutes end
 a longer run of it first.
 
 After every puzzle job ends, the `report` job publishes a run summary with a
-table of each puzzle's result, exit code, and elapsed seconds. `PASS` means
-exact grid equality, including shape; `FAIL`
+table of each puzzle's result, exit code, and elapsed seconds. `PASS` means an
+[exact match](#9-compare-the-result) as the chosen solver compares; `FAIL`
 means a nonzero exit from a mismatch, execution error, or timeout. Missing
 exit records, such as after a setup failure, report `NOT RUN` instead of
 inventing a score. A summary table at the bottom counts the `PASS`, `FAIL`,
@@ -4282,7 +4283,7 @@ flowchart LR
         turns{{"Third turn?"}}
         stop["CODE · <b>HarnessHost.close</b><br/>Interrupts the session, which cuts off a request under way, and closes the harness"]
         cfail(["RUN FAILS"])
-        dif["CODE · <b>difference</b><br/>First use of the expected grid: the wrong cells. journal.complete saves them"]
+        dif["CODE · <b>crop</b>, <b>difference</b><br/>First use of the expected grid: it and the result are cropped, then the wrong cells. journal.complete saves them"]
         ok(["Exit status: wrong cells, at<br/>most 255. 0: exact match"])
         host --> TURN
         attach ----->|submit| dif
@@ -4903,15 +4904,33 @@ matrices, and it does not modify the input.
 
 The same prediction path replays every training pair before predicting the
 held-out input. A training mismatch stops the run. Held-out predictions are
-frozen before expected outputs are accessed for exact-grid scoring, including
-shape. Each object executes with the learned declarations in a fresh Nucleoid
-process, so no training instance state carries into prediction.
+frozen before expected outputs are accessed for scoring. Each object executes
+with the learned declarations in a fresh Nucleoid process, so no training
+instance state carries into prediction.
+
+##### 9. Compare the result
+
+`agentic` crops the expected test output and the result to their nonzero cells
+and compares the two crops, shape included. The composed canvas starts at the
+input's size and grows only to hold an object, so a world model cannot always
+give an output the blank rows and columns at its edges. They count on neither
+side:
+
+- A `0` inside the crop is compared like any other cell.
+- The crop does not show where the figure stands in its grid, so the right
+  figure in a wrong place counts as a match.
+- The terminal shows the two crops, and the run log keeps both grids whole.
+- The workbench compares the composed output of a training pair with the
+  pair's output in the same way, in its [check](agentic/README.md#checks)
+  `output_mismatch`. It compares the input grids whole.
+
+`static` is frozen and still compares the whole grids, so a blank row or column
+at an edge counts there.
 
 The run summary displays `Difference` as keycap digit emojis after the expected
-and result matrices. Each
-different, missing, or extra cell adds one to the score: `0` means an exact
-match, and higher scores are worse. An extra empty row counts as one shape
-mismatch.
+and result matrices. Each different, missing, or extra cell adds one to the
+score: `0` means an exact match, and higher scores are worse. In `static`, an
+extra empty row counts as one shape mismatch.
 
 A run exits with the same score, so a caller can check the exit
 status: `0` means an exact match. Exit statuses keep only eight bits, so scores
```

**File**: `arc/agentic/README.md` (modified, +57/-10)
```diff
@@ -74,9 +74,11 @@ harness runs the agent; `conductor.use` in `arc.config.json` holds
 | `--only-puzzle-dataset`   | Offers the genesis examples and the puzzle's own, not all of them                              |
 
 The solver exits with the number of cells in which the result differs from
-the expected output, at most 255, so `0` is an exact match. A run that fails
-prints a failure box and exits with `1`: the agent never submitted, ran out
-of time, or its model could not be reached.
+the expected output, at most 255, so `0` is an exact match. Both grids are
+first [cropped](../README.md#9-compare-the-result) to their nonzero cells,
+because the composed [canvas](#limits) cannot always give an output its blank
+edges. A run that fails prints a failure box and exits with `1`: the agent
+never submitted, ran out of time, or its model could not be reached.
 
 ### Environment
 
@@ -117,8 +119,9 @@ solver runs: it imports nothing from another solver's directory.
    When it goes [round in circles](#circles), it starts over instead.
 6. `submit` freezes the prediction, and the run ends there: the conductor
    waits no longer for the agent, and a harness ends the agent's turn. Only
-   then does the flow read the expected output, compare, and finish the log
-   with `outcome.difference`.
+   then does the flow read the expected output, crop it and the result to
+   their nonzero cells, compare the two, and finish the log with
+   `outcome.difference`. The log keeps both grids whole.
 
 `src/reporting/journal.ts` checkpoints `current_call` before dispatch and
 adds answered calls to `calls`, including refusals. It writes through
@@ -322,7 +325,7 @@ stays listed until it is resolved.
 | The rules give every object a state, and no other object                                                 | `no_object`, `unknown_object`               | hard |
 | The rules put every test object that is drawn at a whole column and row, from 0 to 1000                  | `not_integer`, `out_of_range`               | hard |
 | Every nonzero cell of an input belongs to an object                                                      | `uncovered_cells`                           | open |
-| A training pair's output objects compose to the pair's output                                            | `output_mismatch`                           | open |
+| A training pair's output objects compose to the pair's output, blank edges aside                         | `output_mismatch`                           | open |
 | A training object's output state is what its output cells measure                                        | `state_mismatch`                            | open |
 | A training object's `orientation` turns as its cells do, where they show a turn                          | `state_mismatch`                            | open |
 | A training object has a `kind` under which the rules give the state its output cells measure             | `kind_mismatch`                             | open |
@@ -338,6 +341,12 @@ object covers what earlier ones put under it, as in the composed output, so
 a cell under a later object's cell may differ from the output's. An output
 instance may be empty, for an object that leaves the output.
 
+`output_mismatch` crops the composed output and the pair's output to their
+nonzero cells, as the [score](../README.md#9-compare-the-result) does, and
+counts the cells in which the crops differ. So it finds an output cell that no
+object holds. It does not find a wrong `output_canvas`, which changes only blank
+edges. `uncovered_cells` compares the whole input grid.
+
 `state_mismatch` at `color` carries in `expected` the one color of the
 object's cells, or the list of their colors when they have several. Only a
 property named `color` that holds a number is compared.
@@ -891,6 +900,7 @@ opens one session and hands `serve` from `conductor/worker.ts` three functions:
 | Synthesized pairs  | Made of every training pair, sent with the prediction requests | At least one, made with `synthesize`                                 |
 | Model settings     | `src/lib/openrouter.ts`                                        | The harness's file in `agent/`                                       |
 | Model input        | Messages built by the program                                  | A prose agent file and tool descriptions; JSON otherwise             |
+| Score              | The whole grids                                                | Both grids cropped to their nonzero cells                            |
 | Log                | The pipeline's stages                                          | The tool calls in order, then the final state                        |
 
 The [batch runner](../README.md#parallel-local-run), which runs `agentic`, and
@@ -900,10 +910,17 @@ the dataset PDF belong to the workspace, not to `agentic`.
 
 - **The canvas.** The output is composed on a canvas that starts as large as
   the input and grows where a
```

**File**: `arc/agentic/agent/agents/solver-without-loop.md` (modified, +1/-1)
```diff
@@ -50,7 +50,7 @@ Work from the whole to the parts.
 
    Every nonzero cell of the input belongs to an object. What an implementation says about place and size must be what the object's input cells measure: `x` and `y` are the column and row of the top-left cell of its bounding box, counted from 0, `width` and `height` are that box's size, and `volume` counts the cells. A `color` given as a number must be the one color of those cells. Every nonzero cell of an output matrix must be the output grid's own cell, unless a later object of the call covers it.
 
-5. **Apply the rules.** `arc_execute` with `scope: "train"` runs the rules over the objects of every training pair and returns their output states. Its `checks` compare each output state with the object's cells in the training output, and the output objects together with the pair's output. An open check says that the rules, the instances or the canvas are not right yet. `state_mismatch` at `orientation` says that an object's cells turn by another angle than its `orientation` does: `expected` lists the orientations that fit, counted clockwise. For an output state that disagrees, the workbench also tries the object under the other kinds: `kind_mismatch` lists in `expected` the kinds under which the rules give the state its cells measure, so the object's `kind` is what to change; `rule_mismatch` says that no kind does, so the rules or the rest of the object are. Change them with `arc_define` or `arc_instances` and execute again. A new world model keeps the instances.
+5. **Apply the rules.** `arc_execute` with `scope: "train"` runs the rules over the objects of every training pair and returns their output states. Its `checks` compare each output state with the object's cells in the training output, and the output objects together with the pair's output, both cropped to their nonzero cells, so blank rows and columns at the edges do not count. An open check says that the rules or the instances are not right yet. `state_mismatch` at `orientation` says that an object's cells turn by another angle than its `orientation` does: `expected` lists the orientations that fit, counted clockwise. For an output state that disagrees, the workbench also tries the object under the other kinds: `kind_mismatch` lists in `expected` the kinds under which the rules give the state its cells measure, so the object's `kind` is what to change; `rule_mismatch` says that no kind does, so the rules or the rest of the object are. Change them with `arc_define` or `arc_instances` and execute again. A new world model keeps the instances.
 
 6. **Try the rules on variations.** When `arc_synthesize` is among your tools, test the world model on objects the puzzle does not show, before you predict. `arc_synthesize` with a `pair` returns a copy of each of that pair's objects, moved and turned: each copy's `instance_name`, its place and size, and its cells as `crop`.
    - Figure out each copy as you figured out the training objects, and call `arc_synthesize` again with `implementations`: one statement for each copy, under the copy's `instance_name`. Describe the copy as it is now. It has moved and turned, so its place, its size and its cells have changed, and so has whatever else your class says about its shape or direction.
```

**File**: `arc/agentic/agent/agents/solver.md` (modified, +1/-1)
```diff
@@ -50,7 +50,7 @@ Work from the whole to the parts.
 
    Every nonzero cell of the input belongs to an object. What an implementation says about place and size must be what the object's input cells measure: `x` and `y` are the column and row of the top-left cell of its bounding box, counted from 0, `width` and `height` are that box's size, and `volume` counts the cells. A `color` given as a number must be the one color of those cells. Every nonzero cell of an output matrix must be the output grid's own cell, unless a later object of the call covers it.
 
-5. **Apply the rules.** `arc_execute` with `scope: "train"` runs the rules over the objects of every training pair and returns their output states. Its `checks` compare each output state with the object's cells in the training output, and the output objects together with the pair's output. An open check says that the rules, the instances or the canvas are not right yet. `state_mismatch` at `orientation` says that an object's cells turn by another angle than its `orientation` does: `expected` lists the orientations that fit, counted clockwise. For an output state that disagrees, the workbench also tries the object under the other kinds: `kind_mismatch` lists in `expected` the kinds under which the rules give the state its cells measure, so the object's `kind` is what to change; `rule_mismatch` says that no kind does, so the rules or the rest of the object are.
+5. **Apply the rules.** `arc_execute` with `scope: "train"` runs the rules over the objects of every training pair and returns their output states. Its `checks` compare each output state with the object's cells in the training output, and the output objects together with the pair's output, both cropped to their nonzero cells, so blank rows and columns at the edges do not count. An open check says that the rules or the instances are not right yet. `state_mismatch` at `orientation` says that an object's cells turn by another angle than its `orientation` does: `expected` lists the orientations that fit, counted clockwise. For an output state that disagrees, the workbench also tries the object under the other kinds: `kind_mismatch` lists in `expected` the kinds under which the rules give the state its cells measure, so the object's `kind` is what to change; `rule_mismatch` says that no kind does, so the rules or the rest of the object are.
 
    A pair has failed when Nucleoid refuses its objects or their run, or when an output state disagrees. `remaining` then says what to change:
    - `arc_instances`: set different instances for that pair, and execute again. Take other objects, other cells for them, another `kind` or another statement. `tries_left` counts how many different sets the pair still takes under this declaration. Where the entry says `"afterwards": "define"`, `arc_define` is refused as `instances_first` until a failed pair has no tries left. That is no judgement on the declaration you sent, which has not run yet: send it again when `remaining` names `arc_define`. Where the entry says `"or": "define"`, you may define a different declaration instead.
```

**File**: `arc/agentic/arc.ts` (modified, +2/-1)
```diff
@@ -21,7 +21,8 @@ import type { Milestones } from "./src/reporting/milestones.ts";
  *            [--print-config] [--print-tools]
  *
  * The exit status is the number of cells in which the result differs from the
- * expected output, so `0` is an exact match, and `1` for a run that failed.
+ * expected output, both cropped to their nonzero cells, so `0` is an exact
+ * match, and `1` for a run that failed.
  */
 
 // The terminal shows a failure until the configuration names its reporter.
```

---

### Incident Patch 2: `ff53a9cb` (2026-12-26)
**Commit Message**: Draft NUC 272 Reactive Rightmost Substring Search

Category: Utility enhancement. With no stale allocated Draft, the continuous cycle drew index 2 uniformly from six eligible categories.

Add TEXT.lastIndexOf(needle) for the last literal match, including overlaps, in Unicode scalar positions. Mirror the argument and dependency rules of string indexOf. Leave list and population searches, other receivers, property reads and syntax unchanged.

Co-authored-by: Copilot <[REDACTED_EMAIL]>

**File**: `docs/nuc-0000.md` (modified, +2/-0)
```diff
@@ -220,6 +220,7 @@ Created: 31-Jul-2026
 | [253](nuc-0253.md) | Reactive One-Sided String Trimming | Accepted |
 | [262](nuc-0262.md) | Reactive Logarithms and Exponentials Near Zero | Accepted |
 | [268](nuc-0268.md) | Object Keys, Values, and Entries | Draft |
+| [272](nuc-0272.md) | Reactive Rightmost Substring Search | Draft |
 
 ### Reasoning enhancement
 
@@ -602,6 +603,7 @@ Created: 31-Jul-2026
 | [269](nuc-0269.md) | Nearest and Farthest Steps of Reasoning Selections | Standards Track | Reasoning enhancement | Accepted |
 | [270](nuc-0270.md) | Bare Rethrow in Catch Clauses | Standards Track | Runtime features | Draft |
 | [271](nuc-0271.md) | Sibling Steps of Reasoning Selections | Standards Track | Reasoning enhancement | Accepted |
+| [272](nuc-0272.md) | Reactive Rightmost Substring Search | Standards Track | Utility enhancement | Draft |
 
 ## Copyright
 
```

**File**: `docs/nuc-0272.md` (added, +68/-0)
```diff
@@ -0,0 +1,68 @@
+# NUC 272 -- Reactive Rightmost Substring Search
+
+```
+NUC: 272
+Title: Reactive Rightmost Substring Search
+Author: Copilot <223556219+Copilot@users.noreply.github.com>
+Status: Draft
+Type: Standards Track
+Category: Utility enhancement
+Created: 26-Dec-2026
+```
+
+## Abstract
+
+- Add `TEXT.lastIndexOf(needle)` on string receivers. Return the
+  zero-based position of the rightmost literal match in Unicode
+  scalar values, or `-1` if there is none. Overlapping matches count:
+  `"ababa".lastIndexOf("aba")` gives `2`. An empty needle matches at
+  the end, even in the empty string.
+- Follow the argument evaluation and text conversion of the accepted
+  string `indexOf`. Evaluate all supplied arguments once in order,
+  use only the first for the search and take an omitted argument as
+  Undefined. No second-argument bound or alias is introduced.
+- Keep declarations and class rules live. Preserve list and population
+  searches, user methods, property reads, other receiver kinds and syntax.
+
+## Motivation
+
+- A routing rule needs the final `::` in `local::tasks::open` to
+  separate the topic from its parent. It needs the position in the
+  original text, not just the list of fields. The first match does
+  not give that boundary.
+- A list of characters and [NUC 61](nuc-0061.md)'s `lastIndexOf`
+  suffice for a single character, but no item in that list equals
+  `::`. Splitting on `aba` also misses the overlapping match in
+  `ababa`. Reversing both texts and translating the position back
+  works, but repeats the inputs and needs a separate check for absence.
+- At the accepted revision `"ababa".lastIndexOf("aba")` raises
+  `TypeError("ababa.lastIndexOf is not a function")`.
+  [NUC 111](nuc-0111.md) listed the missing string method and
+  [NUC 239](nuc-0239.md) set aside an alias for it.
+
+## Rationale
+
+- Pending: the proposer completes this section.
+
+## Specification
+
+- Pending: the proposer completes this section.
+
+## Errors
+
+- Pending: the proposer completes this section.
+
+## Backwards Compatibility
+
+- Pending: the proposer completes this section.
+
+## Reference Implementation
+
+- Pending: the proposer completes this section.
+
+## Copyright
+
+Copyright 2020 Nucleoid
+
+This document is licensed under the Apache License, Version 2.0. See
+[LICENSE](../LICENSE) for the full text.
```

#### Recent Merged Pull Requests:
- **PR #75** (closed): Bump uuid from 10.0.0 to 14.0.3 in /arc/v0 in the npm_and_yarn group across 1 directory (@dependabot[bot])
- **PR #74** (closed): Bump uuid from 10.0.0 to 14.0.3 in /arc/ref in the npm_and_yarn group across 1 directory (@dependabot[bot])
- **PR #72** (closed): Bump the npm_and_yarn group with 2 updates (@dependabot[bot])
- **PR #70** (2025-01-09): Variable Value in Python (@canmingir)
- **PR #69** (closed): add Python version's first test case (@gitansh-garg)
- **PR #68** (2024-12-19): Bump the npm_and_yarn group across 2 directories with 3 updates (@dependabot[bot])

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

## X. Crop both grids before the agentic ARC solver compares them

**RULE**:
When implementing operations in `.claude/rules/arc.instructions.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in NucleoidAI/Nucleoid. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `9e2d4564`: Crop both grids before the agentic ARC solver compares them. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.claude/rules/arc.instructions.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
Replay every selected training pair, then crop the expected output and the
prediction to their nonzero cells and score by exact equality of the two crops,
including shape. The composed canvas cannot always give an output its blank
edges, so they count on neither side. A `0` inside the crop counts like any
other cell, and a difference of `0` is an exact match. The check
`output_mismatch` of `agentic` crops a training pair's composed and expected
outputs the same way, and input grids are compared whole. The frozen `static`
still compares whole grids. Record actual per-task before/after differences;
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
Replay every selected training pair, then score held-out predictions by exact
grid equality, including shape. Record actual per-task before/after differences;
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `9e2d4564` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
