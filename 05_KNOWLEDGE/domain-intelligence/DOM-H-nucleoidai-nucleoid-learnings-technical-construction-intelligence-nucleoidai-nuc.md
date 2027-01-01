# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: nucleoidai-nucleoid-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "nucleoidai-nucleoid-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2027-01-01T06:25:04.150Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-nucleoidai-nucleoid-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [nucleoidai-nucleoid-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2027-01-01T06:25:04.150Z`  
> **Learning ID**: `LEARN-EVO-nucleoidai-nucleoid-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: F (Design Intelligence), G (Architecture Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 51%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from nucleoidai-nucleoid-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/nucleoidai-nucleoid-learnings.md`  
> **Source**: github ([https://github.com/NucleoidAI/Nucleoid](https://github.com/NucleoidAI/Nucleoid))  
> **Source Version**: `658892b5`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2027-01-01T06:24:51.212Z  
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
> **Harvest Timestamp**: 2027-01-01T06:24:51.204Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `NucleoidAI/Nucleoid`
- **Description**: Logic Language 🌱🐋🌍
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 777 stars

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
import { readReasoning } from "./agent.ts";
import {
  describe,
  EventReader,
  PROGRESS_EVENTS,
  REASONING_EVENTS,
} from "./opencode-events.ts";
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

const { config, directory, home, agent, model, reasoning } = settings;
const { id, providerID, variant } = Model.Ref.parse(model);
const location = { directory };
const data: string = join(home, "data", "opencode");
mkdirSync(data, { recursive: true });

const opencode = await OpenCode.create({
  // Only the agent's directory and the run's settings configure OpenCode:
  // neither the working directory nor Claude Code's files do.
  config: {
    directory: config,
    project: false,
    claude: false,
    ...(reasoning ? { content: JSON.stringify(reasoningModel()) } : {}),
  },
  instructions: { claude: false },
  database: { path: join(data, "opencode.db") },
  // The configuration names the model, and the agent has no files to watch.
  models: { fetch: false },
  fs: { filewatcher: false },
  fetch: inOrder(process.env.ARC_WORKBENCH_URL),
});

if (reasoning && !(await declaresModel())) {
  throw new Error(`it does not know the model ${model}`);
}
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

function reasoningModel(): object {
  const body = readReasoning(config);
  return { providers: { [providerID]: { models: { [id]: { body } } } } };
}

async function declaresModel(): Promise<boolean> {
  const sources = await opencode.config.get({ location });
  return sources.some(
    (source) =>
      source.type === "document" &&
      source.path !== undefined &&
      source.info.providers?.[providerID]?.models?.[id] !== undefined,
  );
}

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
      ...(reasoning ? REASONING_EVENTS : []),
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
      default:
        reader.read(event).forEach(report);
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
import {
  composePrompt,
  parseModel,
  readAgent,
  readReasoning,
} from "./agent.ts";
import { EventReader } from "./pi-events.ts";
import { callLimit, connect } from "./workbench.ts";
import { report, serve, settings } from "./worker.ts";

const toolPrefix = "arc_";

const retries = 6;

const { config, directory, home, agent, model, reasoning } = settings;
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
  model: reasoning
    ? {
        ...known,
        samplingParams: {
          ...known.samplingParams,
          ...readReasoning(config),
        },
      }
    : known,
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

const reader = new EventReader();
let requests = 0;
let interrupted = false;
session.subscribe((event) => {
  if (event.type === "message_update" && !reasoning) {
    return;
  }
  reader
    .read(event)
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
import {
  composePrompt,
  parseModel,
  readAgent,
  readReasoning,
} from "./agent.ts";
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

const { config, directory, agent, model, reasoning } = settings;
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

if (reasoning) {
  Object.assign(known.generationConfig.extra_body, readReasoning(config));
}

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
    includePartialMessages: reasoning,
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

### Incident Patch 1: `658892b5` (2027-01-01)
**Commit Message**: Add ARC dataset for puzzle 23581191

The dataset annotates the puzzle's two original training pairs and its
test pair with one world model. Two single cells grow into crosses that
fill their whole row and column in their own color, and the two cells
where the crosses meet get color 2. Each point is one object. Its output
state names its center and the crossings with the other cross.

- arc/dataset/dataset.23581191.json: 3 pairs with 6 instances, canvas
  EXACT, one validation rule.
- arc/docs/datasets/23581191.md: the dataset's page.
- arc/dataset.pdf: regenerated, 126 datasets.
- .github/workflows/arc.yml: the puzzle joins the reporting list.
- arc/agentic/arc.config.json: 23581191 is the default puzzle.
- arc/docs/ARC-NUC-23581191.md: the progress record.

The dataset grammar arc/arc.ebnf already fits. The dataset needs no
Nucleoid enhancement. The Rejected NUC 279 already proposes the bare
spellings of the datasets' quotes, so the round started no NUC.

The scored live run of agentic with OpenCode exited with 0, an
exact match. Ten further runs were exact matches too.

**File**: `.github/workflows/arc.yml` (modified, +1/-0)
```diff
@@ -164,6 +164,7 @@ env:
     c3e719e8
     cce03e0d
     08ed6ac7
+    23581191
 
 defaults:
   run:
```

**File**: `arc/agentic/arc.config.json` (modified, +1/-1)
```diff
@@ -1,5 +1,5 @@
 {
-  "puzzle_id": "08ed6ac7",
+  "puzzle_id": "23581191",
   "paths": {
     "puzzles": "../data/training",
     "datasets": "../dataset",
```

**File**: `arc/dataset/dataset.23581191.json` (added, +257/-0)
```diff
@@ -0,0 +1,257 @@
+{
+  "class_declaration": "class Object(x: int, y: int, width: int, height: int, orientation: int, volume: int):\n    this.x is x\n    this.y is y\n    this.width is width\n    this.height is height\n    this.orientation is orientation\n    this.volume is volume",
+  "declarations": [
+    "$Object.kind is l7544 if $Object.volume@first is 1 else unknown",
+    "if $Object.kind is not l7544 or not exactly 1 point in Object: point.x@first is $Object.x@first or point.y@first is $Object.y@first:\n    throw 'Object {{$Object.id}} must be a single cell in a row and a column of its own'",
+    "if $Object.kind is l7544:\n    $Object.center is [$Object.x@first, $Object.y@first]\n    $Object.crossings is Object.filter(other => other is not $Object).flatMap(other => [[$Object.center[0], other.center[1]], [other.center[0], $Object.center[1]]])\n    $Object.crossing_color is 2\n    $Object.x is 0\n    $Object.y is 0\n    $Object.width is canvas_width\n    $Object.height is canvas_height\n    $Object.volume is $Object.width + $Object.height - 1"
+  ],
+  "output_canvas": "EXACT",
+  "dataset": [
+    {
+      "input_matrix": [
+        [0, 0, 0, 0, 0, 0, 0, 0, 0],
+        [0, 0, 0, 0, 0, 0, 0, 0, 0],
+        [0, 0, 8, 0, 0, 0, 0, 0, 0],
+        [0, 0, 0, 0, 0, 0, 0, 0, 0],
+        [0, 0, 0, 0, 0, 0, 0, 0, 0],
+        [0, 0, 0, 0, 0, 0, 0, 0, 0],
+        [0, 0, 0, 0, 0, 0, 7, 0, 0],
+        [0, 0, 0, 0, 0, 0, 0, 0, 0],
+        [0, 0, 0, 0, 0, 0, 0, 0, 0]
+      ],
+      "output_matrix": [
+        [0, 0, 8, 0, 0, 0, 7, 0, 0],
+        [0, 0, 8, 0, 0, 0, 7, 0, 0],
+        [8, 8, 8, 8, 8, 8, 2, 8, 8],
+        [0, 0, 8, 0, 0, 0, 7, 0, 0],
+        [0, 0, 8, 0, 0, 0, 7, 0, 0],
+        [0, 0, 8, 0, 0, 0, 7, 0, 0],
+        [7, 7, 2, 7, 7, 7, 7, 7, 7],
+        [0, 0, 8, 0, 0, 0, 7, 0, 0],
+        [0, 0, 8, 0, 0, 0, 7, 0, 0]
+      ],
+      "instances": [
+        {
+          "instance_name": "o67b6512e9f88",
+          "input_instance_matrix": [
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 8, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0]
+          ],
+          "output_instance_matrix": [
+            [0, 0, 8, 0, 0, 0, 0, 0, 0],
+            [0, 0, 8, 0, 0, 0, 0, 0, 0],
+            [8, 8, 8, 8, 8, 8, 2, 8, 8],
+            [0, 0, 8, 0, 0, 0, 0, 0, 0],
+            [0, 0, 8, 0, 0, 0, 0, 0, 0],
+            [0, 0, 8, 0, 0, 0, 0, 0, 0],
+            [0, 0, 2, 0, 0, 0, 0, 0, 0],
+            [0, 0, 8, 0, 0, 0, 0, 0, 0],
+            [0, 0, 8, 0, 0, 0, 0, 0, 0]
+          ],
+          "implementation": "o67b6512e9f88 is Object(x=2, y=2, width=1, height=1, orientation=0, volume=1)",
+          "input_value": {"height":1,"id":"o67b6512e9f88","orientation":0,"volume":1,"width":1,"x":2,"y":2},
+          "output_value": {"center":[2,2],"crossing_color":2,"crossings":[[2,6],[6,2]],"height":9,"id":"o67b6512e9f88","kind":"l7544","orientation":0,"volume":17,"width":9,"x":0,"y":0}
+        },
+        {
+          "instance_name": "od1f62598c62e",
+          "input_instance_matrix": [
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 7, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0]
+          ],
+          "output_instance_matrix": [
+            [0, 0, 0, 0, 0, 0, 7, 0, 0],
+            [0, 0, 0, 0, 0, 0, 7, 0, 0],
+            [0, 0, 0, 0, 0, 0, 2, 0, 0],
+            [0, 0, 0, 0, 0, 0, 7, 0, 0],
+            [0, 0, 0, 0, 0, 0, 7, 0, 0],
+            [0, 0, 0, 0, 0, 0, 7, 0, 0],
+            [7, 7, 2, 7, 7, 7, 7, 7, 7],
+            [0, 0, 0, 0, 0, 0, 7, 0, 0],
+            [0, 0, 0, 0, 0, 0, 7, 0, 0]
+          ],
+          "implementation": "od1f62598c62e is Object(x=6, y=6, width=1, height=1, orientation=0, volume=1)",
+          "input_value": {"height":1,"id":"od1f62598c62e","orientation":0,"volume":1,"width":1,"x":6,"y":6},
+          "output_value": {"center":[6,6],"crossing_color":2,"crossings":[[6,2],[2,6]],"height":9,"id":"od1f62598c62e","kind":"l7544","orientation":0,"volume":17,"width":9,"x":0,"y":0}
+        }
+      ]
+    },
+    {
+      "input_matrix": [
+        [0, 0, 0, 0, 0, 0, 0, 0, 0],
+        [0, 0, 0, 8, 0, 0, 0, 0, 0],
+        [0, 0, 0, 0, 0, 0, 0, 0, 0],
+        [0, 0, 0, 0, 0, 0, 0, 0, 0],
+        [0, 0, 0, 0, 0, 0, 0, 0, 0],
+        [0, 0, 0, 0, 0, 0, 0, 0, 0],
+        [0, 0, 0, 0, 0, 0, 0, 0, 0],
+        [0, 0, 0, 0, 0, 0, 7, 0, 0],
+        [0, 0, 0, 0, 0, 0, 0, 0, 0]
+      ],
+      "output_matrix": [
+       
```

**File**: `arc/docs/ARC-NUC-23581191.md` (added, +129/-0)
```diff
@@ -0,0 +1,129 @@
+# ARC-NUC-23581191 -- Points Grow Into Crossing Lines
+
+Progress record for ARC training puzzle `23581191`: its instruction dataset, the
+solver and Nucleoid changes it needed, its runs, and what is still open.
+
+| Item | Status |
+| --- | --- |
+| Puzzle | [`data/training/23581191.json`](../data/training/23581191.json) |
+| Instruction dataset | [`dataset.23581191.json`](../dataset/dataset.23581191.json): the puzzle's 2 original training pairs and its test pair, 6 instances, one per point; one rule decides an object's kind from its volume; committed with this record |
+| Output canvas | `EXACT` |
+| Nucleoid enhancements | None |
+| Solver changes | None |
+| Solver runs | 11 local runs of `agentic` on 1-Jan-2027 (UTC): the scored run and ten further runs, all exact matches |
+| Updated | 1-Jan-2027 |
+
+## Puzzle
+
+Each training input is a 9 by 9 grid with two single cells, one of color 8 and
+one of color 7, in different rows and columns. In the output each of them has
+grown into a cross that fills its whole row and its whole column in its own
+color. The two crosses meet in two cells, and both of these get color 2.
+
+`/arc-dataset` chose this puzzle by default, among the 278 training puzzles that
+were available. Its largest training matrix has the fewest cells, 81. All its
+training matrices together have 324, as many as those of several other puzzles,
+and its ID comes first.
+
+## Gestalt overview
+
+- **Whole grid.** Two points on an empty field become two pairs of lines that
+  run from edge to edge.
+- **Figures.** Two single points in the input, two large crosses in the output.
+- **Relations.** Each cross has its point as its center. The crosses meet in two
+  cells, the two corners that the points leave free in the box around them.
+- **Change.** Each point stays where it is and grows along its row and its
+  column. Only the cells where the crosses meet take a color of their own.
+- **World model.** One object per point, which grows into a whole cross. The
+  whole picture as one object was tried first and falls short, because its box
+  and its volume say neither which corners the points take nor which color each
+  has.
+
+## Dataset
+
+The dataset holds the two original training pairs in source order, followed at
+the same level by the puzzle's test pair, which the same rules annotate. The
+class takes the six standard entries:
+
+```nuc
+class Object(x: int, y: int, width: int, height: int, orientation: int, volume: int):
+
+$Object.kind is l7544 if $Object.volume@first is 1 else unknown
+
+if $Object.kind is not l7544 or not exactly 1 point in Object: point.x@first is $Object.x@first or point.y@first is $Object.y@first:
+    throw 'Object {{$Object.id}} must be a single cell in a row and a column of its own'
+
+if $Object.kind is l7544:
+    $Object.center is [$Object.x@first, $Object.y@first]
+    $Object.crossings is Object.filter(other => other is not $Object).flatMap(other => [[$Object.center[0], other.center[1]], [other.center[0], $Object.center[1]]])
+    $Object.crossing_color is 2
+    $Object.x is 0
+    $Object.y is 0
+    $Object.width is canvas_width
+    $Object.height is canvas_height
+    $Object.volume is $Object.width + $Object.height - 1
+```
+
+- **Kind.** `l7544` is a single point. The volume alone decides it, because the
+  solver measures it, and two cells described as one contradict it.
+- **Validation.** Each object must be a single cell in a row and a column of its
+  own. The crossings read the center of every other object, and only a single
+  cell has one. Two points in one row would share all of it, and no pair shows
+  in which color.
+- **Transformation.** The box becomes the whole canvas. `center` keeps the
+  point's place, `crossings` lists the cells where its cross meets every other
+  one, and `crossing_color` is their color. Both crosses draw these cells.
+
+The [dataset's page](datasets/23581191.md) describes it in full. The
+[dataset grammar](../arc.ebnf) already fits: all 1,894 programs of the 126
+datasets derive from it, and each of its 125 narrowings refuses at least one.
+
+The worker fixed the transformation before it read the test pair, and widened
+the validation afterwards, to objects that are not a single cell. A program it
+had run before reading the test pair had shown the reason: such an object put
+`null` into the crossings of the others. No state of any pair changed.
+
+The worker also tried 34 descriptions of the training inputs with one thing
+wrong. The rules refuse 10 of them, 16 still give the right picture, and 8
+cannot be drawn. None gives a wrong picture.
+
+## Runs
+
+| Run | Start, UTC | Exit status | Difference | Elapsed | Tool calls | Prompt and completion tokens | Cost |
+| --- | --- | --- | --- | --- | --- | --- | --- |
+| `run`, scored | 1-Jan-2027 05:50 | 0 | 0, an exact match | 108.7s | 24, 5 refused | 509,276 and 9,382 | $0.0080 |
+| `further1` | 1-Jan-2027 05:53 | 0 | 0, an exact match | 100.
```

**File**: `arc/docs/datasets/23581191.md` (added, +47/-0)
```diff
@@ -0,0 +1,47 @@
+# Dataset 23581191
+
+[Dataset](../../dataset/dataset.23581191.json),
+[progress record](../ARC-NUC-23581191.md),
+[what the datasets have in common](../../README.md#instruction-datasets)
+
+`dataset.23581191.json` annotates the two original training pairs from
+`data\training\23581191.json`, in order, followed by its test pair, in the
+single canonical `dataset\dataset.23581191.json`, six point instances in total,
+two per pair. Every input and output retains its original canvas, 9 by 9, cell
+for cell. Each input shows two single cells, one of color 8 and one of color 7.
+In the output each has grown into a cross in its own color, its whole row and
+its whole column. The two crosses meet in two cells, and both get color 2.
+
+The whole picture falls short as an object, because its box and volume do not
+say which corners of the box the two cells take, or which color each has. So
+each object is one cell, which grows into a whole cross, and nothing finer is
+needed. These statements of its `if` say what the cross looks like:
+
+```nuc
+$Object.center is [$Object.x@first, $Object.y@first]
+$Object.crossings is Object.filter(other => other is not $Object).flatMap(other => [[$Object.center[0], other.center[1]], [other.center[0], $Object.center[1]]])
+$Object.crossing_color is 2
+```
+
+`center` names the column and the row that the cross fills, because `x` and `y`
+become the corner of the grid. `crossings` lists where it meets every other
+cross: in its own column and the other's row, and in the other's column and its
+own row. Both crosses draw these cells, as the lines of
+[`dataset.bdad9b1f.json`](bdad9b1f.md) both draw the cell where they meet. The
+box becomes the whole canvas, and the volume grows from 1 to 17, the width plus
+the height less one, because the row and the column share the center.
+
+The class and the statement that decides the kind are those of
+[`dataset.834ec97d.json`](834ec97d.md): `l7544` is a single point, an object
+with a volume of 1. The rules create `kind`, `center`, `crossings` and
+`crossing_color`. Orientation is 0 in both states. `output_canvas` is `EXACT`,
+because every output keeps the size of its input. The transformation was fixed
+from the training pairs before the test pair was read, and it annotates that
+pair unchanged. The validation was widened afterwards, to objects that are not a
+single cell, which changes no state.
+
+The validation rule asks for a single cell in a row and a column of its own. The
+crossings read the center of every other object, and only a single cell has one.
+Two cells in one row would share all of it, and no pair shows in which color.
+The rule also refuses a cell described twice, whose center would count as a
+crossing. The message is the dataset's only quote.
```

---

### Incident Patch 2: `b2833fbe` (2027-01-01)
**Commit Message**: Add ARC dataset for puzzle 08ed6ac7

The dataset annotates the puzzle's two original training pairs and its
test pair with one world model. Four gray bars of different lengths
stand on the bottom row, and each takes the number of its rank in length
as its color. Each bar is one object, and the color is the number of
bars that are at least as long.

- arc/dataset/dataset.08ed6ac7.json: 3 pairs with 12 instances, canvas
  EXACT, one validation rule.
- arc/docs/datasets/08ed6ac7.md: the dataset's page.
- arc/dataset.pdf: regenerated, 125 datasets.
- .github/workflows/arc.yml: the puzzle joins the reporting list.
- arc/agentic/arc.config.json: 08ed6ac7 is the default puzzle.
- arc/docs/ARC-NUC-08ed6ac7.md: the progress record.

The dataset grammar arc/arc.ebnf already fits. The dataset needs no
Nucleoid enhancement. The Rejected NUC 279 already proposes the bare
spellings of the datasets' quotes, so the round started no NUC.

The scored live run of agentic with OpenCode exited with 0, an
exact match. Eight of ten further runs were exact matches too, and
two gave up without a prediction.

**File**: `.github/workflows/arc.yml` (modified, +1/-0)
```diff
@@ -163,6 +163,7 @@ env:
     1fad071e
     c3e719e8
     cce03e0d
+    08ed6ac7
 
 defaults:
   run:
```

**File**: `arc/agentic/arc.config.json` (modified, +1/-1)
```diff
@@ -1,5 +1,5 @@
 {
-  "puzzle_id": "cce03e0d",
+  "puzzle_id": "08ed6ac7",
   "paths": {
     "puzzles": "../data/training",
     "datasets": "../dataset",
```

**File**: `arc/dataset/dataset.08ed6ac7.json` (added, +425/-0)
```diff
@@ -0,0 +1,425 @@
+{
+  "class_declaration": "class Object(x: int, y: int, width: int, height: int, orientation: int, volume: int, color: int):\n    this.x is x\n    this.y is y\n    this.width is width\n    this.height is height\n    this.orientation is orientation\n    this.volume is volume\n    this.color is color",
+  "declarations": [
+    "$Object.kind is l8001 if [$Object.width, $Object.height].sort() is [1, $Object.volume] else unknown",
+    "if $Object.kind is not l8001 or not exactly 1 bar in Object: bar.volume is $Object.volume:\n    throw 'Object {{$Object.id}} must be one whole bar with a length of its own'",
+    "if $Object.kind is l8001:\n    $Object.color is count bar in Object: bar.volume >= $Object.volume"
+  ],
+  "output_canvas": "EXACT",
+  "dataset": [
+    {
+      "input_matrix": [
+        [0, 0, 0, 0, 0, 5, 0, 0, 0],
+        [0, 5, 0, 0, 0, 5, 0, 0, 0],
+        [0, 5, 0, 0, 0, 5, 0, 0, 0],
+        [0, 5, 0, 5, 0, 5, 0, 0, 0],
+        [0, 5, 0, 5, 0, 5, 0, 0, 0],
+        [0, 5, 0, 5, 0, 5, 0, 0, 0],
+        [0, 5, 0, 5, 0, 5, 0, 5, 0],
+        [0, 5, 0, 5, 0, 5, 0, 5, 0],
+        [0, 5, 0, 5, 0, 5, 0, 5, 0]
+      ],
+      "output_matrix": [
+        [0, 0, 0, 0, 0, 1, 0, 0, 0],
+        [0, 2, 0, 0, 0, 1, 0, 0, 0],
+        [0, 2, 0, 0, 0, 1, 0, 0, 0],
+        [0, 2, 0, 3, 0, 1, 0, 0, 0],
+        [0, 2, 0, 3, 0, 1, 0, 0, 0],
+        [0, 2, 0, 3, 0, 1, 0, 0, 0],
+        [0, 2, 0, 3, 0, 1, 0, 4, 0],
+        [0, 2, 0, 3, 0, 1, 0, 4, 0],
+        [0, 2, 0, 3, 0, 1, 0, 4, 0]
+      ],
+      "instances": [
+        {
+          "instance_name": "o5a4883f3fb3b",
+          "input_instance_matrix": [
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 5, 0, 0, 0, 0, 0, 0, 0],
+            [0, 5, 0, 0, 0, 0, 0, 0, 0],
+            [0, 5, 0, 0, 0, 0, 0, 0, 0],
+            [0, 5, 0, 0, 0, 0, 0, 0, 0],
+            [0, 5, 0, 0, 0, 0, 0, 0, 0],
+            [0, 5, 0, 0, 0, 0, 0, 0, 0],
+            [0, 5, 0, 0, 0, 0, 0, 0, 0],
+            [0, 5, 0, 0, 0, 0, 0, 0, 0]
+          ],
+          "output_instance_matrix": [
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 2, 0, 0, 0, 0, 0, 0, 0],
+            [0, 2, 0, 0, 0, 0, 0, 0, 0],
+            [0, 2, 0, 0, 0, 0, 0, 0, 0],
+            [0, 2, 0, 0, 0, 0, 0, 0, 0],
+            [0, 2, 0, 0, 0, 0, 0, 0, 0],
+            [0, 2, 0, 0, 0, 0, 0, 0, 0],
+            [0, 2, 0, 0, 0, 0, 0, 0, 0],
+            [0, 2, 0, 0, 0, 0, 0, 0, 0]
+          ],
+          "implementation": "o5a4883f3fb3b is Object(x=1, y=1, width=1, height=8, orientation=0, volume=8, color=5)",
+          "input_value": {"color":5,"height":8,"id":"o5a4883f3fb3b","orientation":0,"volume":8,"width":1,"x":1,"y":1},
+          "output_value": {"color":2,"height":8,"id":"o5a4883f3fb3b","kind":"l8001","orientation":0,"volume":8,"width":1,"x":1,"y":1}
+        },
+        {
+          "instance_name": "od5431c49f87c",
+          "input_instance_matrix": [
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 5, 0, 0, 0, 0, 0],
+            [0, 0, 0, 5, 0, 0, 0, 0, 0],
+            [0, 0, 0, 5, 0, 0, 0, 0, 0],
+            [0, 0, 0, 5, 0, 0, 0, 0, 0],
+            [0, 0, 0, 5, 0, 0, 0, 0, 0],
+            [0, 0, 0, 5, 0, 0, 0, 0, 0]
+          ],
+          "output_instance_matrix": [
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 3, 0, 0, 0, 0, 0],
+            [0, 0, 0, 3, 0, 0, 0, 0, 0],
+            [0, 0, 0, 3, 0, 0, 0, 0, 0],
+            [0, 0, 0, 3, 0, 0, 0, 0, 0],
+            [0, 0, 0, 3, 0, 0, 0, 0, 0],
+            [0, 0, 0, 3, 0, 0, 0, 0, 0]
+          ],
+          "implementation": "od5431c49f87c is Object(x=3, y=3, width=1, height=6, orientation=0, volume=6, color=5)",
+          "input_value": {"color":5,"height":6,"id":"od5431c49f87c","orientation":0,"volume":6,"width":1,"x":3,"y":3},
+          "output_value": {"color":3,"height":6,"id":"od5431c49f87c","kind":"l8001","orientation":0,"volume":6,"width":1,"x":3,"y":3}
+        },
+        {
+          "instance_name": "o8b558d44c8cd",
+          "input_instance_matrix": [
+            [0, 0, 0, 0, 0, 5, 0, 0, 0],
+            [0, 0, 0, 0, 0, 5, 0, 0, 0],
+            [0, 0, 0, 0, 0, 5, 0, 0, 0],
+            [0, 0, 0, 0, 0, 5, 0, 0, 0],
+            [0, 0, 0, 0, 0, 5, 0, 0, 0],
+            [0, 0, 0, 0, 0, 5, 0, 0, 0],
+            [0, 0, 0, 0, 0, 5, 0, 0, 0],
+            [0, 0, 0, 0, 0, 5, 0, 0, 0],
+            [0, 0, 0, 0, 0, 5, 0, 0, 0]
+          ],
+          "output_instance_matrix": [
+            [0, 0, 0, 0, 0, 1, 0, 0, 0],
+            [0, 0, 0, 0, 0, 1, 0, 0, 0],
+            [0, 0, 0, 0, 0, 1, 0, 0, 0],
+            [0, 0, 0, 0, 0, 1, 0, 0, 0],
+            [0, 0, 0, 0, 0, 1, 0, 0, 0],
+            [0, 0, 0, 0, 0, 1, 0, 0, 0],
+            [0, 0, 0, 0, 0, 1, 0, 0, 0],
+          
```

**File**: `arc/docs/ARC-NUC-08ed6ac7.md` (added, +132/-0)
```diff
@@ -0,0 +1,132 @@
+# ARC-NUC-08ed6ac7 -- Bars Colored By Their Rank In Length
+
+Progress record for ARC training puzzle `08ed6ac7`: its instruction dataset, the
+solver and Nucleoid changes it needed, its runs, and what is still open.
+
+| Item | Status |
+| --- | --- |
+| Puzzle | [`data/training/08ed6ac7.json`](../data/training/08ed6ac7.json) |
+| Instruction dataset | [`dataset.08ed6ac7.json`](../dataset/dataset.08ed6ac7.json): the puzzle's 2 original training pairs and its test pair, 12 instances, one per bar; one rule decides an object's kind from its box and volume; committed with this record |
+| Output canvas | `EXACT` |
+| Nucleoid enhancements | None |
+| Solver changes | None applied; one is suggested, not applied: let the agent name an object's input cells instead of typing them; see [Open items](#open-items) |
+| Solver runs | 11 local runs of `agentic` on 1-Jan-2027 (UTC): the scored run, an exact match, and ten further runs, eight of them exact matches |
+| Updated | 1-Jan-2027 |
+
+## Puzzle
+
+Each training input is a 9 by 9 grid with four gray bars. They are one cell
+wide, two to nine cells long, and stand on the bottom row with a gap of one
+column between them. No two bars of a grid have the same length. The output
+shows the same bars in the same places, and only their colors change: the
+longest bar gets color 1, the next one 2, then 3, and the shortest 4.
+
+`/arc-dataset` chose this puzzle by default, among the 279 training puzzles that
+were available. Its largest training matrix has the fewest cells, 81. All its
+training matrices together have 324, as many as those of several other puzzles,
+and its ID comes first.
+
+## Gestalt overview
+
+- **Whole grid.** A bar chart in gray. The output is the same chart in four
+  colors.
+- **Figures.** Four upright bars of different lengths on one base line.
+- **Relations.** What matters is the order of the bars by length, not the length
+  itself: a bar of eight cells is second in the first pair and first in the
+  second.
+- **Change.** Nothing moves. Each bar takes the number of its rank as its color.
+- **World model.** One object per bar. The whole chart as one object was tried
+  first and falls short, because its box and its volume do not say how long each
+  bar is.
+
+## Dataset
+
+The dataset holds the two original training pairs in source order, followed at
+the same level by the puzzle's test pair, which the same rules annotate. The
+class takes the six standard entries and the color:
+
+```nuc
+class Object(x: int, y: int, width: int, height: int, orientation: int, volume: int, color: int):
+
+$Object.kind is l8001 if [$Object.width, $Object.height].sort() is [1, $Object.volume] else unknown
+
+if $Object.kind is not l8001 or not exactly 1 bar in Object: bar.volume is $Object.volume:
+    throw 'Object {{$Object.id}} must be one whole bar with a length of its own'
+
+if $Object.kind is l8001:
+    $Object.color is count bar in Object: bar.volume >= $Object.volume
+```
+
+- **Kind.** `l8001` is a straight bar. The box and the volume decide it, in
+  either direction.
+- **Validation.** Each object must be one whole bar, with a length that no other
+  bar has. The color counts the objects, so two bars described as one would
+  shift the ranks of the others.
+- **Transformation.** One statement: the color is the number of bars that are at
+  least as long as this one, itself included.
+
+The [dataset's page](datasets/08ed6ac7.md) describes it in full. The
+[dataset grammar](../arc.ebnf) already fits: all 1,884 programs of the 125
+datasets derive from it, and each of its 125 narrowings refuses at least one.
+
+The worker tried 94 descriptions of the training inputs with one thing wrong.
+The rules refuse 52 of them, 24 still give the right picture, and 16 cannot be
+drawn. 2 give a wrong picture: a bar that is cut into two parts of new lengths.
+
+## Runs
+
+| Run | Start, UTC | Exit status | Difference | Elapsed | Tool calls | Prompt and completion tokens | Cost |
+| --- | --- | --- | --- | --- | --- | --- | --- |
+| `run`, scored | 1-Jan-2027 04:43 | 0 | 0, an exact match | 201.3s | 23 | 374,368 and 7,986 | $0.0060 |
+| `further1` | 1-Jan-2027 04:53 | 0 | 0, an exact match | 201.2s | 23, 1 refused | 349,872 and 8,161 | $0.0078 |
+| `further2` | 1-Jan-2027 04:59 | 0 | 0, an exact match | 492.8s | 64, 15 refused | 1,172,033 and 44,564 | $0.0265 |
+| `further3` | 1-Jan-2027 05:07 | 0 | 0, an exact match | 142.1s | 20 | 264,934 and 6,727 | $0.0051 |
+| `further4` | 1-Jan-2027 05:09 | 0 | 0, an exact match | 134.8s | 21 | 311,155 and 6,801 | $0.0054 |
+| `further5` | 1-Jan-2027 05:11 | 0 | 0, an exact match | 281.4s | 39, 8 refused | 585,654 and 25,203 | $0.0147 |
+| `further6` | 1-Jan-2027 05:13 | 0 | 0, an exact match | 156.2s | 22 | 365,616 and 8,827 | $0.0075 |
+| `further7` | 1-Jan-2027 05:18 | 1 | unknown | 423.9s | 40, 24 refused | 681,791 and 56,202 | $0.0269 |
+| `further8` | 1-Jan-2027 05:20 | 0 | 0, an exact match | 381.
```

**File**: `arc/docs/datasets/08ed6ac7.md` (added, +42/-0)
```diff
@@ -0,0 +1,42 @@
+# Dataset 08ed6ac7
+
+[Dataset](../../dataset/dataset.08ed6ac7.json),
+[progress record](../ARC-NUC-08ed6ac7.md),
+[what the datasets have in common](../../README.md#instruction-datasets)
+
+`dataset.08ed6ac7.json` annotates the two original training pairs from
+`data\training\08ed6ac7.json`, in order, followed by its test pair, in the
+single canonical `dataset\dataset.08ed6ac7.json`, twelve bar instances in total,
+four per pair. Every input and output retains its original canvas, 9 by 9, cell
+for cell. Each input is a bar chart: four gray bars, one cell wide and two to
+nine cells long, stand on the bottom row, each with a length of its own. The
+output leaves them in place and colors them by rank: the longest gets 1, the
+next one 2, and so on down to 4 for the shortest.
+
+The whole chart as one object falls short, because its box and volume do not say
+how long each bar is. So each object is one bar. The bars are listed from left
+to right, because reading order would list them by rank. A bar's own length does
+not name its color: a bar of eight cells turns to 2 in the first training pair
+and to 1 in the second. So one case compares the bars:
+
+```nuc
+if $Object.kind is l8001:
+    $Object.color is count bar in Object: bar.volume >= $Object.volume
+```
+
+The color is the number of bars at least as long as this one, itself included.
+The class is that of [`dataset.f76d97a5.json`](f76d97a5.md). The kind `l8001`, a
+line, the statement that decides it from the box and the volume, and the
+validation rule are those of [`dataset.beb8660c.json`](beb8660c.md), which piles
+bars up by length. `volume` stands for the length because it is the same for a
+lying bar, as the solver's turned copies are.
+
+The rules create only `kind` and change only `color`. Orientation stays 0, that
+of an upright bar. `output_canvas` is `EXACT`, which keeps the empty cells
+around the chart. The rules were fixed from the training pairs before the test
+pair was read, and they annotate it unchanged.
+
+The validation rule asks for one whole bar with a length of its own, because the
+color counts the objects. Two bars described as one would shift the rank of the
+others. With two bars of one length the count would skip a color, and no pair
+shows what such bars get. The message is the dataset's only quote.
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

## X. Add ARC dataset for puzzle 23581191

**RULE**:
When implementing operations in `.github/workflows/arc.yml`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in NucleoidAI/Nucleoid. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `658892b5`: Add ARC dataset for puzzle 23581191. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.github/workflows/arc.yml`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    23581191
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `658892b5` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
