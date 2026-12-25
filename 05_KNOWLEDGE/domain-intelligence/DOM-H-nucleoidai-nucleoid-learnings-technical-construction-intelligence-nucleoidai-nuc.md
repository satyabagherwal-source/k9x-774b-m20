# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: nucleoidai-nucleoid-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "nucleoidai-nucleoid-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-25T20:01:00.904Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-nucleoidai-nucleoid-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [nucleoidai-nucleoid-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-25T20:01:00.904Z`  
> **Learning ID**: `LEARN-EVO-nucleoidai-nucleoid-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence), B (Product Intelligence)
- **Confidence Rating**: 65%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from nucleoidai-nucleoid-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/nucleoidai-nucleoid-learnings.md`  
> **Source**: github ([https://github.com/NucleoidAI/Nucleoid](https://github.com/NucleoidAI/Nucleoid))  
> **Source Version**: `46752a2a`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-25T20:00:19.048Z  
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
> **Harvest Timestamp**: 2026-12-25T20:00:19.044Z  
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

### Incident Patch 1: `275283fc` (2026-12-25)
**Commit Message**: Add a retry loop to the agentic ARC solver, and a switch for it

When something fails in Nucleoid, on the training pairs or on the test
input, the agent now tries up to three different sets of instances before
it writes a different declaration. After three different declarations in
training, the closest one comes back. A synthesized pair that fails is
skipped, never repeated, and at least one has to pass before the rules run
over the test input, unless every training pair has been skipped. The
workbench keeps the loop, so it is the same with OpenCode, Pi and Qwen
Code.

--loop and --no-loop, or workbench.loop, switch it, and the ARC Benchmark
form offers the same choice as "Retry loop". It is on by default. Without
it the agent reads solver-without-loop.md, and the solver works as it did
before.

Checked without a model: the same 5,293 calls went to the workbench without
the loop and to the solver from before it, and every answer had the same
text. Whole runs of a scripted model matched too, with each harness. The
choices of the form were followed on this machine down to the settings that
the solver gets, but GitHub has not run the workflow yet.

Paid runs show no gain in solved pu

**File**: `.claude/agents/arc-improver.agent.md` (modified, +14/-4)
```diff
@@ -23,12 +23,18 @@ a finding to start from. Otherwise the evidence decides.
      training pairs. Then figure out the objects of each pair and run the
      rules over them.
   2. **Synthesize.** Move and turn copies of the training objects, and draw
-     what the rules make of them. This stays optional, and a copy that fails
-     never stops a run.
+     what the rules make of them. At least one training pair's copies have to
+     pass before the rules run over the test input. A pair that fails is
+     skipped, never tried again, and never stops a run.
   3. **Predict.** Figure out the objects of the test input, run the rules over
      them, draw each object and compose the drawings.
   4. **Score.** This is the first use of the expected output.
 
+  In `agentic`, [the loop](../../arc/agentic/README.md#the-loop) between these
+  parts is the user's decision too: when a training pair or the test input
+  fails in Nucleoid, up to three different sets of instances follow, and then a
+  different declaration.
+
   Improve how `agentic` carries out these parts. Report an idea that needs
   another algorithm, such as a model that writes the answer grid, a search
   over programs or a vote among predictions.
@@ -54,8 +60,12 @@ Paths start from `arc/agentic/`.
 
 - It is in `agent/agents/solver.md` (the working steps, the rules, and `steps`,
   the model requests of one turn), in `src/conductor/harness.ts` (the turns,
-  the time limit and the message that sends the agent on), and in `remaining`
-  and `status` of `src/workbench/progress.ts`.
+  the time limit and the message that sends the agent on), in
+  `src/workbench/loop.ts` (the order of the steps, `remaining` and `status`),
+  and in `src/workbench/attempts.ts` (the failed tries).
+- `--no-loop` runs a puzzle [without the loop](../../arc/agentic/README.md#without-the-loop),
+  with the instructions in `solver-without-loop.md`. A change to a part that both
+  files share goes into both.
 - Look for a call repeated unchanged, the same refusal twice, a turn that ends
   at the step limit, a step the agent skips and a submission over open checks.
 - A higher limit does not fix a loop that goes in circles.
```

**File**: `.claude/rules/arc.instructions.md` (modified, +2/-1)
```diff
@@ -123,7 +123,8 @@ evaluation intact; these are solver data and benchmarking, not automated tests.
   concatenate labels, raw source, Markdown, or pseudo-JSON around them.
 - An agent cannot work from JSON alone. These exceptions, and no others, are
   prose:
-  - the agent's instructions, `arc/agentic/agent/agents/solver.md`;
+  - the agent's instructions, `arc/agentic/agent/agents/solver.md`, or
+    `solver-without-loop.md` beside it for a run with `--no-loop`;
   - the descriptions of the workbench's tools and of their arguments;
   - what the harness that runs the agent writes itself: its note about the run,
     such as the model's name, the date and the working directory, and its own
```

**File**: `.github/workflows/arc.yml` (modified, +16/-2)
```diff
@@ -1,5 +1,5 @@
 name: ARC Benchmark
-run-name: ARC Benchmark ${{ inputs.version }}${{ inputs.version == 'agentic' && format(' {0}', inputs.conductor) || '' }}
+run-name: ARC Benchmark ${{ inputs.version }}${{ inputs.version == 'agentic' && format(' {0} {1}', inputs.conductor, inputs.loop) || '' }}
 
 on:
   workflow_dispatch:
@@ -19,13 +19,21 @@ on:
           - opencode
           - pi
           - qwen-code
+      loop:
+        description: Retry loop (agentic only)
+        type: choice
+        default: with loop
+        options:
+          - with loop
+          - without loop
 
 permissions:
   contents: read
 
 env:
   ARC_VERSION: ${{ inputs.version }}
   ARC_CONDUCTOR: ${{ inputs.version == 'agentic' && inputs.conductor || '' }}
+  ARC_LOOP: ${{ inputs.version == 'agentic' && inputs.loop || '' }}
   ARC_CONCURRENCY: "5"
   ARC_PUZZLES: >-
     3aa6fb7a
@@ -176,8 +184,14 @@ jobs:
           mkdir -p reports
           started_at=$SECONDS
           exit_code=0
+          loop_option=
+          case "$ARC_LOOP" in
+            'with loop') loop_option=--loop ;;
+            'without loop') loop_option=--no-loop ;;
+          esac
           timeout --signal=TERM --kill-after=30s 30m bun --no-env-file run "$ARC_VERSION" "$PUZZLE_ID" \
             ${ARC_CONDUCTOR:+--conductor "$ARC_CONDUCTOR"} \
+            ${loop_option:+"$loop_option"} \
             > "reports/$PUZZLE_ID.log" 2>&1 || exit_code=$?
           duration=$(( SECONDS - started_at ))
           printf '%s\t%s\n' "$exit_code" "$duration" > "reports/$PUZZLE_ID.tsv"
@@ -212,7 +226,7 @@ jobs:
           fail_count=0
           not_run_count=0
           {
-            echo "## ARC Benchmark $ARC_VERSION${ARC_CONDUCTOR:+ $ARC_CONDUCTOR}"
+            echo "## ARC Benchmark $ARC_VERSION${ARC_CONDUCTOR:+ $ARC_CONDUCTOR}${ARC_LOOP:+ $ARC_LOOP}"
             echo
             echo 'PASS means an exact grid match. FAIL means a mismatch, error, or timeout. NOT RUN means no completed solver result was recorded.'
             echo
```

**File**: `arc/README.md` (modified, +50/-12)
```diff
@@ -21,7 +21,9 @@ or in the process environment. Existing process variables take precedence.
 
 OpenCode runs the agent of `agentic`. With `--conductor pi` or
 `--conductor qwen-code`, Pi or Qwen Code runs it instead, under the
-[same settings](agentic/README.md#conductors).
+[same settings](agentic/README.md#conductors). `--no-loop` runs it
+[without the loop](agentic/README.md#without-the-loop) that decides what follows
+a failure.
 
 The ARC agents run `agentic` without asking for approval and without a limit on
 number or cost. They never run `static` on a puzzle. Both rules are in the
@@ -210,13 +212,17 @@ automated ARC tests.
 The `version` input picks the solver that runs the listed puzzles: `agentic`,
 the default, or `static`. The `conductor` input, **Agent harness** in the form,
 picks the [harness](agentic/README.md#conductors) of `agentic`: `opencode`, the
-default, `pi` or `qwen-code`. The run's name and the heading of its table name
-both. A run of `static` ignores the harness. From the command line, these start
-a run of the agentic solver with OpenCode and one with Pi:
+default, `pi` or `qwen-code`. The `loop` input, **Retry loop** in the form, runs
+`agentic` `with loop`, the default, or `without loop`, which passes
+[`--no-loop`](agentic/README.md#without-the-loop). The run's name and the heading
+of its table name all three. A run of `static` ignores the harness and the loop.
+From the command line, these start a run of the agentic solver with OpenCode, one
+with Pi, and one with OpenCode and without the loop:
 
 ```powershell
 gh workflow run arc.yml
 gh workflow run arc.yml -f conductor=pi
+gh workflow run arc.yml -f "loop=without loop"
 ```
 
 The agentic solver allows a run one hour, so the workflow's thirty minutes end
@@ -4017,7 +4023,8 @@ We've found that using an intermediate, ubiquitous language is highly effective
 ### Process Flow
 
 The reference solver goes through fixed stages. In the agentic solver, an
-agent chooses the order of its workbench calls. Both use `data/training`,
+agent chooses its workbench calls, and the workbench keeps the order of the
+steps and counts how often each fails. Both use `data/training`,
 `dataset/`, `arc.ebnf` and the same Nucleoid executable. The expected test
 grid is for scoring, not an input to a solver step.
 
@@ -4219,7 +4226,7 @@ flowchart LR
         subgraph CALL["One MCP request"]
             direction LR
             srv["MCP SERVER<br/><b>WorkbenchServer</b><br/>127.0.0.1, path /mcp, only<br/>with the token. tools/list:<br/>the tools and their schemas"]
-            disp["CODE · <b>Workbench.call</b><br/>One call at a time. Checks the tool's name, its JSON arguments and whether its step is possible now. Counts repeats"]
+            disp["CODE · <b>Workbench.call</b><br/>One call at a time. Checks the tool's name, its JSON arguments and whether its step is open now. Counts repeats"]
             srv --> disp
         end
         subgraph TOOLS["The tool runs"]
@@ -4228,12 +4235,27 @@ flowchart LR
             tnuc[["NUCLEOID<br/><b>define</b>: class, rules<br/><b>instances</b>:<br/>input states<br/><b>execute</b>:<br/>output states<br/><b>synthesize</b>: copies"]]
             tsub["CODE<br/><b>render</b>: one drawing<br/><b>submit</b>: every step<br/>done, no open check<br/>or override. Merges,<br/>frames and freezes<br/>the prediction"]
         end
+        subgraph LOOP["The loop · loop.ts, attempts.ts · left out with --no-loop"]
+            direction TB
+            learn["CODE · <b>1 · Training pairs</b><br/>instances, execute. After an error of Nucleoid or a wrong state: up to 3 different sets of instances"]
+            redo["CODE · <b>define</b><br/>A different declaration, in training at most 3: the tries start again"]
+            back["CODE · <b>The closest one</b><br/>The declaration with the fewest wrong states is in force again"]
+            copy["CODE · <b>2 · Synthesized pair</b><br/>synthesize, render. At least 1 must pass. A failed one is skipped for good, another is next"]
+            predict["CODE · <b>3 · Test input</b><br/>instances, execute, render. After an error of Nucleoid: up to 3 different sets of instances"]
+            last["CODE · <b>4 · submit</b>"]
+            learn --> copy --> predict --> last
+            learn -.->|"all sets<br/>failed"| redo
+            predict -.->|"all sets<br/>failed"| redo
+            redo --> learn
+            redo -.->|"3 failed in<br/>training"| back
+            back --> copy
+        end
         subgraph ANSWER["One JSON answer"]
             direction TB
             yes["CODE · <b>ok: true</b><br/>Result, open checks, remaining steps"]
-            no["CODE · <b>ok: false</b><br/>Refused: error, issues. Nothing changes"]
+            no["CODE · <b>ok: false</b><br/>Refused: error, issues. At most it uses up a try, skips a synthesized pair or ends the loop"]
         end
-        CALL --> TOOLS --> ANSWER
+        CALL --> TOOLS --> LOOP --> ANSWER
     end
```

**File**: `arc/agentic/README.md` (modified, +255/-78)
```diff
@@ -14,14 +14,16 @@ by [Qwen Code](https://github.com/QwenLM/qwen-code):
   test objects as their output states describe them, and the program
   composes the prediction.
 
-Between learning and predicting, the agent can also **synthesize**: the
+Between learning and predicting, the agent also **synthesizes**: the
 workbench moves and turns the objects of a training pair, and the agent
-applies its world model to those copies as it will to the test input.
+applies its world model to those copies as it will to the test input. At
+least one such pair has to pass.
 
 The program no longer calls a model. It offers a **workbench**: eleven tools
 that hold the puzzle, run Nucleoid, measure, check, synthesize and compose.
 The agent decides which tool to use next, reads what does not agree with the
-puzzle yet, and goes back as far as it needs to.
+puzzle yet, and goes back as far as it needs to. The workbench keeps
+[the loop](#the-loop): the order of the steps, and how often each may fail.
 
 ```
  arc.ts ─► flow ─► conductor ─► coding agent ─► model
@@ -62,13 +64,14 @@ harness runs the agent; `conductor.use` in `arc.config.json` holds
 | `bun --no-env-file run lint`                        | Checks with ESLint and Prettier                       |
 | `bun --no-env-file run format`                      | Formats with Prettier                                 |
 
-| Option                    | Meaning                                                           |
-| ------------------------- | ----------------------------------------------------------------- |
-| `--config <file>`         | Another configuration file than `arc.config.json`                 |
-| `--conductor <name>`      | Another harness: `opencode`, `pi` or `qwen-code`                  |
-| `--model <provider/name>` | Another model, as the harness's file in `agent/` names it         |
-| `--agent <name>`          | Another agent file from `agent/agents/`                           |
-| `--only-puzzle-dataset`   | Offers the genesis examples and the puzzle's own, not all of them |
+| Option                    | Meaning                                                                                        |
+| ------------------------- | ---------------------------------------------------------------------------------------------- |
+| `--config <file>`         | Another configuration file than `arc.config.json`                                              |
+| `--conductor <name>`      | Another harness: `opencode`, `pi` or `qwen-code`                                               |
+| `--model <provider/name>` | Another model, as the harness's file in `agent/` names it                                      |
+| `--agent <name>`          | Another agent file from `agent/agents/`                                                        |
+| `--loop`, `--no-loop`     | With [the loop](#the-loop) or [without it](#without-the-loop), whatever the configuration says |
+| `--only-puzzle-dataset`   | Offers the genesis examples and the puzzle's own, not all of them                              |
 
 The solver exits with the number of cells in which the result differs from
 the expected output, at most 255, so `0` is an exact match. A run that fails
@@ -147,13 +150,15 @@ tools as `arc_<tool>`, and in Qwen Code as `mcp__arc__<tool>`.
 
 An accepted call answers `{"ok": true, …}`. Where it applies, the answer lists
 `checks`, what does not agree with the puzzle yet, and `remaining`, the
-operations that still have work. `remaining` is data, not an order: the agent
-decides. A submission does not wait for an operation marked `optional`.
+operations that come next in [the loop](#the-loop). Nothing waits for an
+operation marked `optional`.
 
 A refused call answers `{"ok": false, "error": …, "issues": [{"code", "path",
-"expected"?, "actual"?}]}` and changes nothing. When Nucleoid is what failed,
-the answer also carries its `diagnostic` and the `program` it ran, so the line
-and column of the diagnostic can be read.
+"expected"?, "actual"?}]}` and leaves the world model and the objects as they
+were, unless it ends [the loop](#the-loop). When Nucleoid is what failed, the
+answer also carries its `diagnostic` and the `program` it ran, so the line and
+column of the diagnostic can be read. A refusal that comes from the loop or uses
+up a try carries `remaining` too.
 
 ### Examples
 
@@ -198,6 +203,108 @@ dataset: in the rules, the implementations and the states. So the kind of
 - **The files** keep their codes. The run log holds every answer with the
   names of its run.
 
+### The loop
+
+The work goes through four steps, the same with every harness: the training
+pairs, a synthesized pair, the test input and the submission. The workbench
+keeps their order and counts what fails. A step that is not open yet is refused
+as `incomplete`, and its issues name what is missing.
+
+| Step               | It is done when                                                | When it
```

**File**: `arc/agentic/agent/agents/solver-without-loop.md` (added, +71/-0)
```diff
@@ -0,0 +1,71 @@
+---
+description: Solves one ARC puzzle at the Nucleoid workbench
+mode: primary
+steps: 60
+permissions:
+  - action: "*"
+    resource: "*"
+    effect: deny
+  - action: "arc_*"
+    resource: "*"
+    effect: allow
+---
+
+You solve one ARC puzzle. You do not write the answer grid yourself: you build a small world model in Nucleoid, a declarative logic language, and the workbench applies it. Your only tools are the `arc_*` tools of that workbench, and you decide which one to use next.
+
+## Messages and answers
+
+Each message you receive is one JSON document. `{"operation":"solve",...}` gives you the puzzle. `{"operation":"continue",...}` means you stopped before submitting: read its `status` and go on from there.
+
+Every tool takes JSON and answers with one JSON document:
+
+- `{"ok": true, ...}` carries the result. `checks` lists what does not agree with the puzzle yet, and `remaining` lists the operations that still have work. The operation `X` is the tool `arc_X`. A submission does not wait for an operation marked `optional`.
+- `{"ok": false, "error": ..., "issues": [...]}` refuses the call and changes nothing. Each issue has a `code` and the `path` of the argument it is about, sometimes with `expected` and `actual`. A `nucleoid_error` also carries Nucleoid's `diagnostic` and the `program` it ran. Correct what the issues name and call again. The same call gets the same refusal, so change it before you repeat it.
+
+`arc_status` tells you at any time what is done, what remains and which checks are open.
+
+## How to work
+
+Work from the whole to the parts.
+
+1. **See the puzzle as figures.** `arc_puzzle` returns the training pairs and the test input. Take in each input as a whole: the objects in it, their shapes, colors and places, and how they relate to each other. Then see what the output does with them, and find the one transformation that all pairs share. Go down to single cells only where the whole does not explain a pair. `arc_components` separates a grid into connected components and measures them, when that helps you see the objects.
+
+2. **Find the related solved puzzles.** `arc_examples` lists solved puzzles. The `changes` of each count what becomes of its objects: `moved`, `turned`, `mirrored`, `recolored`, `grown`, `shrunk`, `reshaped`, `removed`, `added` or `unchanged`. `input_size` and `output_size` show whether the grid keeps its size.
+   - Choose the examples whose objects change as the objects of this puzzle do. Choose several, not only the closest one: one may show the change you need, and another the relation between objects that decides it.
+   - Read the world model of each one you chose, with its `id` and `view: "model"`. That is its class and its rules, and it shows whether the example is really related.
+   - Read the two or three closest ones in full, without `view`. They show how objects are named and constructed, and the conventions the workbench expects.
+   - Come back for more whenever you need it: when you do not know how to write a rule, when calls keep being refused, or when the rules do not reproduce a pair. Look in the list for an example that does what you are trying to do, and read it before you go on.
+
+   Leave the examples that are not related unread. `arc_grammar` returns the grammar of the code.
+
+3. **Generalize.** `arc_define` sets the world model:
+   - `class_declaration` is the class `Object`. Its constructor takes what describes one object.
+   - `declarations` are declarative rules over `$Object`. They hold for every object and turn its input state into its output state. State the transformation once, for all objects: no rule names an instance, and no object is treated by its place in a list.
+   - `output_canvas` frames the output. The objects are laid on a canvas that starts as large as the input and grows where an object reaches past it. `EXACT` keeps that canvas as it is; `FIT` crops it to what is drawn.
+
+4. **Figure out the instances.** For each training pair, `arc_instances` with `scope: "train"` sets the pair's objects. Each object has
+   - `input_instance_matrix`: its cells in the input, as a matrix of the input's size with `0` everywhere else;
+   - `output_instance_matrix`: its cells in the output, with `0` everywhere else, and all `0` when the object leaves the output;
+   - `implementation`: one Nucleoid statement that constructs it, `<name> is Object(...)`, under a name of its own.
+
+   Every nonzero cell of the input belongs to an object. What an implementation says about place and size must be what the object's input cells measure: `x` and `y` are the column and row of the top-left cell of its bounding box, counted from 0, `width` and `height` are that box's size, and `volume` counts the cells. A `color` given as a number must be the one color of those cells. Every nonzero cell of an output matrix must be the output grid's own cell, unless a later object of the call covers it.
+
+5. **Apply the rules.** `ar
```

**File**: `arc/agentic/agent/agents/solver.md` (modified, +10/-4)
```diff
@@ -50,16 +50,22 @@ Work from the whole to the parts.
 
    Every nonzero cell of the input belongs to an object. What an implementation says about place and size must be what the object's input cells measure: `x` and `y` are the column and row of the top-left cell of its bounding box, counted from 0, `width` and `height` are that box's size, and `volume` counts the cells. A `color` given as a number must be the one color of those cells. Every nonzero cell of an output matrix must be the output grid's own cell, unless a later object of the call covers it.
 
-5. **Apply the rules.** `arc_execute` with `scope: "train"` runs the rules over the objects of every training pair and returns their output states. Its `checks` compare each output state with the object's cells in the training output, and the output objects together with the pair's output. An open check says that the rules, the instances or the canvas are not right yet. `state_mismatch` at `orientation` says that an object's cells turn by another angle than its `orientation` does: `expected` lists the orientations that fit, counted clockwise. For an output state that disagrees, the workbench also tries the object under the other kinds: `kind_mismatch` lists in `expected` the kinds under which the rules give the state its cells measure, so the object's `kind` is what to change; `rule_mismatch` says that no kind does, so the rules or the rest of the object are. Change them with `arc_define` or `arc_instances` and execute again. A new world model keeps the instances.
+5. **Apply the rules.** `arc_execute` with `scope: "train"` runs the rules over the objects of every training pair and returns their output states. Its `checks` compare each output state with the object's cells in the training output, and the output objects together with the pair's output. An open check says that the rules, the instances or the canvas are not right yet. `state_mismatch` at `orientation` says that an object's cells turn by another angle than its `orientation` does: `expected` lists the orientations that fit, counted clockwise. For an output state that disagrees, the workbench also tries the object under the other kinds: `kind_mismatch` lists in `expected` the kinds under which the rules give the state its cells measure, so the object's `kind` is what to change; `rule_mismatch` says that no kind does, so the rules or the rest of the object are.
+
+   A pair has failed when Nucleoid refuses its objects or their run, or when an output state disagrees. `remaining` then says what to change:
+   - `arc_instances`: set different instances for that pair, and execute again. Take other objects, other cells for them, another `kind` or another statement. `tries_left` counts how many different sets the pair still takes under this declaration. Where the entry says `"afterwards": "define"`, `arc_define` is refused as `instances_first` until a failed pair has no tries left. That is no judgement on the declaration you sent, which has not run yet: send it again when `remaining` names `arc_define`. Where the entry says `"or": "define"`, you may define a different declaration instead.
+   - `arc_define`: a pair has no tries left, so define a different declaration. `declarations_left` counts how many more you may define. The instances stay, and every pair gets its tries again. Execute the training pairs again.
+
+   What has failed is refused when you send it again. When the different declarations are used up as well, the answer carries `kept`: the world model that came closest, which is in force again. Go on with it.
 
 6. **Try the rules on variations.** When `arc_synthesize` is among your tools, test the world model on objects the puzzle does not show, before you predict. `arc_synthesize` with a `pair` returns a copy of each of that pair's objects, moved and turned: each copy's `instance_name`, its place and size, and its cells as `crop`.
    - Figure out each copy as you figured out the training objects, and call `arc_synthesize` again with `implementations`: one statement for each copy, under the copy's `instance_name`. Describe the copy as it is now. It has moved and turned, so its place, its size and its cells have changed, and so has whatever else your class says about its shape or direction.
-   - The answer returns the copies' output states. No expected output stands beside them, so judge them yourself: is this what the transformation does to such an object? An error from Nucleoid, or a state you did not expect, shows that the rules rely on something that only holds in the training pairs. Correct the world model, execute the training pairs again, and hand the copies' statements in again.
+   - The answer returns the copies' output states. No expected output stands beside them.
    - Draw each copy that is marked `drawn` with `arc_render`, under its `instance_name`, as you will draw the test objects. The answer says whether the drawing is `validated`: once placed, it has the place, size, 
```

**File**: `arc/agentic/arc.config.json` (modified, +6/-2)
```diff
@@ -24,7 +24,7 @@
   "conductor": {
     "use": "opencode",
     "options": {
-      "agent": "solver",
+      "agent": null,
       "model": "openrouter/qwen/qwen4-35b-a3b",
       "config": "agent",
       "home": null,
@@ -49,9 +49,13 @@
       "status"
     ],
     "gate": "override",
+    "loop": true,
+    "retries": 3,
+    "instances_first": true,
     "repeats": 5,
     "synthesis": {
-      "routines": [{ "x": 1, "y": 1, "rotation": 90 }]
+      "routines": [{ "x": 1, "y": 1, "rotation": 90 }],
+      "minimum": 1
     }
   }
 }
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

## X. Add a retry loop to the agentic ARC solver, and a switch for it

**RULE**:
When implementing operations in `.claude/agents/arc-improver.agent.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in NucleoidAI/Nucleoid. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `275283fc`: Add a retry loop to the agentic ARC solver, and a switch for it. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.claude/agents/arc-improver.agent.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
     what the rules make of them. At least one training pair's copies have to
     pass before the rules run over the test input. A pair that fails is
     skipped, never tried again, and never stops a run.
  In `agentic`, [the loop](../../arc/agentic/README.md#the-loop) between these
  parts is the user's decision too: when a training pair or the test input
  fails in Nucleoid, up to three different sets of instances follow, and then a
  different declaration.

  the time limit and the message that sends the agent on), in
  `src/workbench/loop.ts` (the order of the steps, `remaining` and `status`),
  and in `src/workbench/attempts.ts` (the failed tries).
- `--no-loop` runs a puzzle [without the loop](../../arc/agentic/README.md#without-the-loop),
  with the instructions in `solver-without-loop.md`. A change to a part that both
  files share goes into both.
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
     what the rules make of them. This stays optional, and a copy that fails
     never stops a run.
  the time limit and the message that sends the agent on), and in `remaining`
  and `status` of `src/workbench/progress.ts`.
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `275283fc` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
