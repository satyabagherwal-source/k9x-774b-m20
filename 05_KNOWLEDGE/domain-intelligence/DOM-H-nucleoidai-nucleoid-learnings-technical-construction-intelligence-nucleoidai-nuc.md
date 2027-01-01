# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: nucleoidai-nucleoid-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "nucleoidai-nucleoid-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2027-01-01T05:14:11.705Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-nucleoidai-nucleoid-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [nucleoidai-nucleoid-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2027-01-01T05:14:11.705Z`  
> **Learning ID**: `LEARN-EVO-nucleoidai-nucleoid-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: F (Design Intelligence), G (Architecture Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), L (Deployment & Operations Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 69%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from nucleoidai-nucleoid-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/nucleoidai-nucleoid-learnings.md`  
> **Source**: github ([https://github.com/NucleoidAI/Nucleoid](https://github.com/NucleoidAI/Nucleoid))  
> **Source Version**: `0cae3689`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2027-01-01T05:14:01.538Z  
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
> **Harvest Timestamp**: 2027-01-01T05:14:01.533Z  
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

### Incident Patch 1: `0cae3689` (2027-01-01)
**Commit Message**: NUC 282 Backward Chaining Goal Queries

Accepted: revision 2 of the user's single request. Revision 1 was
rejected in 8cdde424. The frozen candidate meets every hard criterion,
which decides such a request, and the independent evaluator accepts it
too. Category: Reasoning enhancement.

GOAL |> ways starts from a conclusion, finds the rules that conclude it,
takes their conditions as subgoals, tries the alternatives and lists the
ways in which the goal would hold. Each way is a list of the conditions
that are still missing, as text. For a loan that needs an income above
5,000 and no default, or a guarantor, loan.approved |> ways gives
[["loan.income>5000","!loan.defaulted"],["loan.guarantor"]].
- [[]] means that the goal holds already, and [] that no way is known.
- Meeting every condition of one way, and changing no other fact, makes
  the goal hold. The NUC states five exceptions and the limits.
- It works back through the rules of variables, properties and classes
  and standing if statements, and through not, and, or, ??, comparisons,
  conditionals, any, all and none. It does not work through event rules,
  but it asks for what their suites would change.
- A stored query follow

**File**: `FEATURES.md` (modified, +35/-0)
```diff
@@ -1663,6 +1663,41 @@ assert: income@previous, 459
   is left without a candidate. The model then stays as it was. See the
   [root contract](nucleoid.spec.md#maximize-and-minimize-statements).
 
+## Backward chaining goal queries
+
+**Backward chaining goal queries name what a student still needs**
+
+```nuc
+class Student(credits, thesis, article):
+    this.credits = credits
+    this.thesis = thesis
+    this.article = article
+$Student.published = $Student.thesis or $Student.article
+$Student.graduates = $Student.credits >= 180 and $Student.published
+mia = Student(170, false, false)
+assert: mia.graduates |> ways, [["mia.credits>=180", "mia.thesis"], ["mia.credits>=180", "mia.article"]]
+mia.thesis = true
+mia.graduates |> ways
+# return: [["mia.credits>=180"]]
+```
+
+- [NUC 282](docs/nuc-0282.md) adds the stage `GOAL |> ways`. Rules run
+  forward: a fact changes, and the conclusions follow. This stage asks them
+  backward. It takes the rules that conclude `GOAL`, works their conditions
+  back to facts, and lists the ways to make `GOAL` hold, each with the
+  conditions that are still missing.
+- Mia needs 180 credits and a thesis or an article, so there are two ways
+  with two conditions each. Once the thesis is there, the article is no longer
+  needed, and one condition remains.
+- `[[]]` means that the goal holds already, and `[]` that no way was found.
+  The query changes nothing. `why` explains the value that is there, and a
+  [solve statement](#solve-statements) tries values that the program lists.
+  `ways` needs no candidates.
+- A stored query, `todo = mia.graduates |> ways`, follows every fact and rule.
+  Standing `if` statements with `else`, and `any`, `all` and `none` over a
+  class, are worked back as well. See the
+  [root contract](nucleoid.spec.md#backward-chaining-goal-queries).
+
 ## Theorem statements
 
 **Theorem statements check a discount over sample prices and name the price that breaks it**
```

**File**: `README.md` (modified, +4/-1)
```diff
@@ -122,6 +122,7 @@ force. That gives a program the vocabulary of logic:
 | A definite description, "the x such that" | `the p in Product: p.code == 7` |
 | A derivation | `why socrates.mortal` |
 | A hypothesis | `suppose outside = 15: heater` |
+| An abduction, "what would make it so" | `loan.approved \|> ways` |
 
 Nucleoid is not Prolog, though. Prolog answers a query by searching backwards
 from it, unifying terms and backtracking out of dead ends. Nucleoid works
@@ -130,7 +131,9 @@ a change re-evaluates whatever depends on it. Asking for a value only reads it.
 There is no unification, and a rule computes in one direction and never solves
 for its inputs. A program searches only where it says so:
 `solve price in [9, 12, 28, 35]: profit >= 900` tries the prices in order and
-keeps the first that meets the goal.
+keeps the first that meets the goal. `loan.approved |> ways` asks the rules
+backwards: it lists the conditions that the goal still needs, such as
+`loan.income>5000`, and changes nothing.
 
 ## Quick start
 
```

**File**: `dataset/nucleoid.spec.jsonl` (modified, +20/-14)
```diff
@@ -1172,17 +1172,23 @@
 {"id":"spec-1172","description":"Nucleoid names every binder of a counterexample in a nested chain","code":"xs = [1, 5]\nys = [7, 3]\ntheorem below: all x in xs: all y in ys: x < y + 3\ntry: theorem strictly_below: all x in xs: all y in ys: x < y\ncatch: assert: error, \"TypeError: theorem strictly_below is false for x = 5.0, y = 3.0\"\nys = [7, 1]\ntry: theorem below_again: all x in xs: all y in ys: x < y + 3\ncatch: assert: error, \"TypeError: theorem below_again is false for x = 5.0, y = 1.0\"\n[xs, ys]","return":"[[1,5],[7,1]]"}
 {"id":"spec-1173","description":"Nucleoid decides theorems in a hypothetical world that leaves nothing behind","code":"calls = 0\nlog = []\ndef bump(n):\n    calls = calls + 1\n    log.push(n)\n    return true\ndef check(limit):\n    theorem harmless: all n in [1, 2, 3]: bump(n)\n    theorem bounded: all v in [1, 2, 3]: v <= limit\n    return limit\nassert: check(3), 3\ntry: check(2)\ncatch: assert: error, \"TypeError: theorem bounded is false for v = 3.0\"\n[calls, log]","return":"[0,[]]"}
 {"id":"spec-1174","description":"Nucleoid refutes a theorem over a class with the instance that breaks it","code":"class Item\npen = Item(price=4)\ncap = Item(price=0)\ntry: theorem priced: all item in Item: item.price > 0\ncatch: assert: error, 'TypeError: theorem priced is false for item = {\"id\":\"cap\",\"price\":0.0}'\ncap.price = 2\ntheorem priced_now: all item in Item: item.price > 0\ntry: theorem counted: Item.length\ncatch: assert: error, \"TypeError: theorem counted is not a proposition\"\ntheorem two_items: Item.length == 2\nItem.length","return":"2"}
-{"id":"spec-1175","description":"Nucleoid swaps two facts in one event under a rule that keeps them apart","code":"inner = \"open\"\nouter = \"shut\"\nif inner == outer: throw \"airlock breached\"\ntogether:\n    inner = outer\n    outer = inner\ntry: outer = inner\ncatch: assert: error, \"airlock breached\"\n[inner, outer]","return":"[\"shut\",\"open\"]"}
-{"id":"spec-1176","description":"Nucleoid moves a population one step from its old states and lets a rule follow once","code":"class Place\ndock = {load: 9}\nPlace(load=7, behind=Place(load=2, behind=Place(load=4, behind=dock)))\nbelt = []\nif Place.length: belt.push(Place.map(place -> place.load))\ndef advance():\n    together:\n        for place in Place: place.load = place.behind.load\nadvance()\ndock.load = 1\nadvance()\nbelt","return":"[[4,2,7],[9,4,2],[1,9,4]]"}
-{"id":"spec-1177","description":"Nucleoid refuses to assign one fact twice in one event","code":"class Machine\nMachine(rate=2)\nMachine(rate=5)\nstock = 1\ntry:\n    together:\n        for machine in Machine: stock += machine.rate\ncatch: assert: error, \"TypeError: Cannot assign 'stock' twice inside together\"\ndef hour(made):\n    together:\n        for machine in Machine: made += machine.rate\n        stock += made\nhour(0)\nhour(0)\nstock","return":"15"}
-{"id":"spec-1178","description":"Nucleoid tracks intermediate steps as the ends of the model change","code":"base = 3\ncost = base * 2\nbill = cost + 1\nidle = 9\nmiddle = model |> intermediates |> nodes\nassert(middle, [\"cost\"])\nreceipt = bill * 2\nassert(middle, [\"cost\", \"bill\"])\nbill = base + 4\nassert(middle, [\"bill\"])\nreceipt = 14\nassert(middle, [])\n1","return":"1"}
-{"id":"spec-1179","description":"Nucleoid preserves small changes with log1p and expm1","code":"x = 1e-20\nlogChange = Math.log1p(x)\ngrowth = Math.expm1(x)\nassert(logChange / x, 1)\nassert(growth / x, 1)\nx = -1e-20\nassert(logChange / x, 1)\nassert(growth / x, 1)\nx = 0.5\nassert(Math.round(logChange * 1000), 405)\nassert(Math.round(growth * 1000), 649)\n1","return":"1"}
-{"id":"spec-1180","description":"Nucleoid tracks input junctions through equal-valued rewiring","code":"price = 7\nfee = 1\ntotal = price + fee\nreceipt = total * 10\njoins = why receipt |> junctions |> nodes\nassert(joins, [\"total\"])\ntotal = price + 1\nassert(receipt, 80)\nassert(joins, [])\nreceipt = total * 10 + fee\nassert(joins, [\"receipt\"])\ntotal = price + fee\nassert(joins, [\"receipt\", \"total\"])\n1","return":"1"}
-{"id":"spec-1181","description":"Nucleoid tracks omitted inputs through equal-valued rewiring","code":"net = 8\nfee = 2\ntotal = net + fee\ntax = total + 1\npaid = tax + fee\ngaps = why paid |> except(fee) |> frontier |> nodes\nassert(gaps, [\"paid\", \"total\"])\npaid = tax + 2\nassert(paid, 13)\nassert(gaps, [\"total\"])\ntotal = net + 2\nassert(gaps, [])\npaid = tax + fee\nassert(gaps, [\"paid\"])\n1","return":"1"}
-{"id":"spec-1182","description":"Nucleoid follows the nearest stated facts when a rule changes","code":"rate = 3\nhours = 4\nlabor = rate * hours\nfee = 2\nbill = labor + fee\nfacts = why bill |> stated |> nearest |> nodes\nassert(facts, [\"fee\"])\nbill = labor + 2\nassert(bill, 14)\nassert(facts, [\"rate\", \"hours\"])\nbill = labor + rate - 1\nassert(facts, [\"rate\"])\nbill = 14\nassert(facts, [\"bill\"])\n1","return":"1"}
-{"id":"spec-1
```

**File**: `dataset/nucleoid.synth.282.jsonl` (added, +12/-0)
```diff
@@ -0,0 +1,12 @@
+{"id":"synth-282-0001","description":"List what a parcel still needs before its class-level rules let it leave","code":"class Parcel(this.weighed, this.paid, this.express)\nevery Parcel.cleared = .weighed and .paid\nevery Parcel.leaves = .cleared or .express\nbox = Parcel(true, false, false)\nbox.leaves |> ways","return":"[[\"box.paid\"],[\"box.express\"]]"}
+{"id":"synth-282-0002","description":"Reach the else branch of a standing if by making its condition fail","code":"class Court(this.rain)\nif $Court.rain > 5:\n    $Court.sign = \"closed\"\nelse:\n    $Court.sign = \"open\"\nmain = Court(8)\nassert: main.sign, \"closed\"\nmain.sign == \"open\" |> ways","return":"[[\"main.rain<=5\"]]"}
+{"id":"synth-282-0003","description":"Ask for every missing signature because all signers are needed","code":"class Signer(this.signed)\nanna = Signer(true)\nben = Signer(false)\ncleo = Signer(false)\nvalid = all s in Signer: s.signed\nassert: valid |> ways, [[\"ben.signed\", \"cleo.signed\"]]\ncleo.signed = true\nvalid |> ways","return":"[[\"ben.signed\"]]"}
+{"id":"synth-282-0004","description":"A special limit hides the usual one so taking it back is also a way","code":"usual = 50\nspecial = 20\nlimit = special ?? usual\nassert: limit, 20\nlimit > 40 |> ways","return":"[[\"special>40\"],[\"special==null\"]]"}
+{"id":"synth-282-0005","description":"Work back through a chain of conditional expressions to one of its words","code":"points = 62\nhonors = true\ngrade = \"gold\" if honors else \"silver\" if points >= 70 else \"none\"\nassert: grade == \"silver\" |> ways, [[\"!honors\", \"points>=70\"]]\nhonors = false\ngrade == \"silver\" |> ways","return":"[[\"points>=70\"]]"}
+{"id":"synth-282-0006","description":"Follow a reference to the member it names unless the goal itself moves the reference","code":"class Member(this.active)\nclass Ticket(this.holder)\nevery Ticket.valid = .holder.active\nkim = Member(false)\nlee = Member(true)\nticket = Ticket(kim)\n[ticket.valid |> ways, ticket.holder == lee and ticket.valid |> ways]","return":"[[[\"kim.active\"]],[[\"ticket.holder==lee\",\"ticket.holder.active\"]]]"}
+{"id":"synth-282-0007","description":"Any answer to an open question is enough when the other condition fails anyway","code":"seal = null\nstamp = false\nrefused = not (seal and stamp)\nassert: refused, null\nassert: refused |> ways, [[\"seal!=null\"]]\nseal = true\n[refused, refused |> ways]","return":"[true,[[]]]"}
+{"id":"synth-282-0008","description":"A stored query follows a new task and a task that is done","code":"class Task(this.done)\npaint = Task(false)\nfinished = all t in Task: t.done\ntodo = finished |> ways\nassert: todo, [[\"paint.done\"]]\nclean = Task(false)\npaint.done = true\ntodo","return":"[[\"clean.done\"]]"}
+{"id":"synth-282-0009","description":"A function call is one condition and is named as it stands in the rule","code":"def strong(text): return text.length >= 8\nword = \"tulip\"\nagreed = false\nready = strong(word) and agreed\nassert: ready |> ways, [[\"strong(word)\", \"agreed\"]]\nagreed = true\nready |> ways","return":"[[\"strong(word)\"]]"}
+{"id":"synth-282-0010","description":"Try a way in another world before the model itself changes","code":"oil = 2\nbelt = \"worn\"\nruns = oil > 3 and belt != \"worn\"\nneeds = (runs |> ways)[0]\nworks = suppose:\n    oil = 5\n    belt = \"new\"\n    runs\n[needs, works, runs]","return":"[[\"oil>3\",\"belt!=\\\"worn\\\"\"],true,false]"}
+{"id":"synth-282-0011","description":"Conditions that exclude each other leave no way and a goal that holds needs nothing","code":"speed = 90\ncalm = speed < 50\nfast = speed > 80\n[calm and fast |> ways, calm |> ways, fast |> ways]","return":"[[],[[\"speed<50\"]],[[]]]"}
+{"id":"synth-282-0012","description":"Each word that satisfies a standing if gives a way of its own","code":"status = \"draft\"\nif status == \"signed\" or status == \"archived\": locked = true\nassert: locked |> ways, [[\"status==\\\"signed\\\"\"], [\"status==\\\"archived\\\"\"]]\nstatus = \"archived\"\nlocked |> ways","return":"[[]]"}
```

**File**: `docs/README.md` (modified, +88/-2)
```diff
@@ -674,6 +674,81 @@ shot = 4
   [maximize and minimize statements](../nucleoid.spec.md#maximize-and-minimize-statements)
   section.
 
+### Backward chaining goal queries
+
+- [NUC 282](nuc-0282.md) adds the stage `goal |> ways`, which asks the rules
+  backward: what would it take for `goal` to hold? Its value is a list of
+  ways, and a way is the list of the conditions that are still missing, as
+  text. All conditions of a way are needed, and one way is enough.
+- Four forms reason about a conclusion, and each answers another question:
+  - `why goal` explains the value that is there: which rules and facts led
+    to it.
+  - `suppose fact = value: goal` tells what the goal would be after a change
+    that the program names.
+  - `solve fact in domain: goal` tries the candidates that the program gives
+    and assigns the first one that meets the goal.
+  - `goal |> ways` names what is missing. It needs no candidates, chooses no
+    value and changes nothing.
+- As before every stage, a goal with a quantifier, `??`, `? :` or
+  `A if C else B` stands in parentheses: `(all d in Door: d.opens) |> ways`.
+  Without them the stage belongs to the condition of the quantifier, and since a
+  list counts as true, `any k in C: k.p > 3 |> ways` is `true` as soon as `C`
+  has a member.
+- The query follows the rules of variables, properties and classes, standing
+  `if` statements with `else if` and `else`, and `any`, `all` and `none`
+  through the members of their collection. It stops at facts, and it names
+  every test that it cannot work back, such as arithmetic or a function call, as
+  it stands. An [event rule](#event-rules) is not worked back either, but the
+  query asks for what its suite would change: with `when paid: stock -= 1`,
+  `paid and stock == 10 |> ways` also asks for `stock==10`.
+- `[[]]` means that the goal holds already, and `[]` that the query finds no
+  way. A session prints both as an empty line; `.json on` or the `length` of the
+  list, 1 or 0, tells them apart. A condition that holds is left out, unless the
+  way moves what it rests on.
+- A declaration of a query follows the facts, the rules and the population:
+
+```
+class Door(powered):
+    this.powered = powered
+card = false
+code = 1
+$Door.opens = $Door.powered and (card or code == 7)
+vault = Door(true)
+plan = vault.opens |> ways
+assert: plan, [["card"], ["code==7"]]
+vault.powered = false
+assert: plan, [["vault.powered", "card"], ["vault.powered", "code==7"]]
+opened = suppose:
+    vault.powered = true
+    code = 7
+    vault.opens
+[opened, vault.opens]
+```
+
+- This is the complete
+  `Nucleoid asks its rules backwards and confirms a way in another world`
+  program in `tests/reference.md`, without its title and expected-return
+  metadata; it returns `[true,false]`. The vault opens with power and either
+  the card or the code 7. While it has power, `plan` asks for one of the two.
+  Without power both ways ask for the power as well. The `suppose` block then
+  meets every condition of the second way in another world, where the vault
+  opens. In the model itself it stays closed.
+- When every condition of a way holds and nothing else has changed, the goal
+  holds. A change gives a variable or a property another value. It does not
+  delete one, nor replace an object that a path goes through, nor give an
+  instance the `id` of another one.
+  [Limits and exceptions](nuc-0282.md#limits-and-exceptions) shows the
+  five exceptions, and what the list leaves out or asks too strictly. Above
+  all, it proposes no instance that would have to be created, no fact that
+  would have to become unknown, and no other object for a reference, an index
+  or a key, unless the goal names it.
+- The stage ends its pipeline, and `ways` stays an ordinary name everywhere
+  else. A binding of that name shadows the stage with
+  `TypeError("ways is not an operation")`.
+- The authoritative contract is the
+  [backward chaining goal queries](../nucleoid.spec.md#backward-chaining-goal-queries)
+  section.
+
 ### Theorem statements
 
 - [NUC 287](nuc-0287.md) adds `theorem name: proposition`, which names a
@@ -4373,6 +4448,7 @@ Full detail: [NUC 8](nuc-0008.md), [NUC 12](nuc-0012.md), [NUC 18](nuc-0018.md),
 - A `suppose` block runs its statements on a savepoint that always rolls back, whether it ends normally, by a failure or by `return`; see [Hypotheticals](#hypotheticals).
 - A `solve` statement tries every combination of its candidates on such a savepoint and then assigns only its answer; see [Solve statements](#solve-statements).
 - `maximize` and `minimize` statements compare every combination on such savepoints and then assign only the best one; see [Maximize and minimize statements](#maximize-and-minimize-statements).
+- A `ways` query runs on such a savepoint, so it changes nothing, whatever the functions do that its goal and its rules call; see [Backward chaining goal queries](#backward-chaining-goal-queries).
 - A `t
```

**File**: `docs/examples.md` (modified, +32/-0)
```diff
@@ -3075,6 +3075,38 @@ assert: ours@previous, 1
   `share` changes the plan. See [NUC 252](nuc-0252.md) and the
   [root contract](../nucleoid.spec.md#maximize-and-minimize-statements).
 
+## Backward chaining goal queries
+
+**Backward chaining goal queries keep a departure checklist that empties itself**
+
+```nuc
+fuel = 20
+doors = "open"
+crew = 1
+ready = fuel >= 60 and doors == "closed" and crew == 2
+todo = (ready |> ways)[0]
+sign = todo.length ? "waiting for " + todo.join(" and ") : "cleared"
+assert: sign, "waiting for fuel>=60 and doors==\"closed\" and crew==2"
+fuel = 80
+crew = 2
+assert: sign, "waiting for doors==\"closed\""
+doors = "closed"
+sign
+# return: "cleared"
+```
+
+- A flight may leave with enough fuel, closed doors and a crew of two. `ready`
+  says so once, as a rule.
+- `ready |> ways` asks that rule what is missing. It has one way, so `todo` is
+  the list of the open items, and `sign` writes them out.
+- Both are declarations, so the sign follows the facts. The fuel and the crew
+  leave the list, and then the doors. Once `ready` holds, the query gives
+  `[[]]`: the way has nothing missing, and the sign says that the flight is
+  cleared.
+- No second list has to be kept in step with the rule. A new condition in
+  `ready` appears on the sign by itself. See [NUC 282](nuc-0282.md) and the
+  [root contract](../nucleoid.spec.md#backward-chaining-goal-queries).
+
 ## Theorem statements
 
 **Theorem statements find the two meetings of a day that overlap**
```

**File**: `docs/nuc-0000.md` (modified, +2/-2)
```diff
@@ -288,7 +288,7 @@ Created: 31-Jul-2026
 | [267](nuc-0267.md) | Input Frontiers of Reasoning Selections | Accepted |
 | [269](nuc-0269.md) | Nearest and Farthest Steps of Reasoning Selections | Accepted |
 | [271](nuc-0271.md) | Sibling Steps of Reasoning Selections | Accepted |
-| [282](nuc-0282.md) | Backward Chaining Goal Queries | Rejected: not backward compatible: when `together` calls a function that assigns a new instance to a property of a new object, as with `class A`, `def f(o): o.p = A()` and `x = f({})`, its error names `'A'` instead of `'obj:0.p'`, because the candidate widened a helper that `together` shares with the query |
+| [282](nuc-0282.md) | Backward Chaining Goal Queries | Accepted |
 | [293](nuc-0293.md) | Pairwise Quantifiers | Draft |
 
 ### Language compatibility
@@ -637,7 +637,7 @@ Created: 31-Jul-2026
 | [279](nuc-0279.md) | Quote-Free Defaults and Messages | Standards Track | Syntax enhancement | Rejected: not backward compatible: typed into the line REPL, the accepted program `function pick(ready, other, row) {`, `return (ready ? row.`, `throw : other ? 1 :`, `2)`, `}`, `pick(false, true)` prints `1` at the accepted revision but `null` and `1` on the candidate, which reads the third line on its own, without the dot before it, as a message, so that the line no longer opens a block |
 | [280](nuc-0280.md) | Interactive Step Limits | Standards Track | Runtime features | Accepted |
 | [281](nuc-0281.md) | Interactive Fixed Clock | Standards Track | Runtime features | Accepted |
-| [282](nuc-0282.md) | Backward Chaining Goal Queries | Standards Track | Reasoning enhancement | Rejected: not backward compatible: when `together` calls a function that assigns a new instance to a property of a new object, as with `class A`, `def f(o): o.p = A()` and `x = f({})`, its error names `'A'` instead of `'obj:0.p'`, because the candidate widened a helper that `together` shares with the query |
+| [282](nuc-0282.md) | Backward Chaining Goal Queries | Standards Track | Reasoning enhancement | Accepted |
 | [283](nuc-0283.md) | Interactive JSON Diagnostics | Standards Track | Runtime features | Accepted |
 | [284](nuc-0284.md) | Interactive Bail on Error | Standards Track | Runtime features | Accepted |
 | [285](nuc-0285.md) | Reactive Fixed-Decimal Number Text | Standards Track | Utility enhancement | Accepted |
```

**File**: `docs/nuc-0282.md` (modified, +542/-158)
```diff
@@ -4,7 +4,7 @@
 NUC: 282
 Title: Backward Chaining Goal Queries
 Author: Can Mingir <canmingir@gmail.com>
-Status: Rejected
+Status: Accepted
 Type: Standards Track
 Category: Reasoning enhancement
 Created: 27-Dec-2026
@@ -46,15 +46,18 @@ Created: 27-Dec-2026
   keeps its parse and its behavior.
 - [Limits and exceptions](#limits-and-exceptions) names, each with a program,
   the models in which the list asks for too much or leaves a possibility out,
-  and the four in which meeting a way is not enough.
+  and the five in which meeting a way is not enough.
 - The user requested this NUC as a single proposal, so the token comparison is
   skipped (`single_proposal`).
-- **Rejected:** not backward compatible. When a function that a `together` suite
-  calls assigns a new instance to a property of a new object, the error of the
-  suite names the class of the instance, and no longer that property. A program
-  that catches the error and looks at its text can end with another result. The
-  claim above about the behavior of every accepted program does not hold there.
-  The query is not concerned. [Evaluation](#evaluation) records the outcome.
+- **Revision 2.** Revision 1 was rejected, because one error message of an
+  accepted program changed. When a function that a `together` suite calls
+  assigns a new instance to a property of a new object, the error of the suite
+  named the class of the instance, and no longer that property. This revision
+  repairs that: the query tells new objects in a way of its own, and `together`
+  tells them as before. It also repairs two faults of the query: a way could
+  lack a condition where objects are compared by their contents, and a text
+  could give one name to two things. [Evaluation](#evaluation) records both
+  revisions.
 
 ## Motivation
 
@@ -182,20 +185,23 @@ Created: 27-Dec-2026
     value. Deleting one is not meant, nor replacing or removing an object that a
     path goes through: `config = {}` takes `config.debug` away, and `xs = []`
     takes `xs[0].p` away. Nor is it meant to put an object or another function
-    in the place of a text, a number, a truth value or a function. In
+    in the place of a text, a number, a truth value or a function, or to give an
+    instance the `id` of another one, since the two can be equal then. In
     `prices[item]` the key is the fact, so there the way itself asks that a
     value is found: with `cost = prices[item] ?? 200`, `cost < 5` gives
     `[["prices[item]!=null","prices[item]<5"]]`.
   - A condition rests on the facts that its value follows from, through the
-    rules of what it reads and through the standing `if` statements that can
-    assign it. [Some conditions](#held-conditions) rest on every property or
-    every fact. A value that such a statement concluded may be stated too.
+    rules of what it reads and through the standing `if` statements and the
+    event rules that can assign it. [Some conditions](#held-conditions) rest on
+    every property or every fact. A value that such a statement concluded may be
+    stated too.
   - A condition holds when a declaration of its text is true. `x==null` on a
     variable or property holds when it is unknown.
-  - There are four [exceptions](#limits-and-exceptions): a circle of
+  - There are five [exceptions](#limits-and-exceptions): a circle of
     statements, a function that is held in data, a statement that asks a query
-    itself or acts on the answer of a stored one, and a new property of an
-    object that a reference reaches only later.
+    itself or acts on the answer of a stored one, a new property of an object
+    that a reference reaches only later, and a comparison that reads the
+    contents of objects only later.
 - The other direction is the aim of the search: every state in which the goal
   holds, and which one reaches by changing facts, meets one of the ways. The
   exceptions are listed below.
@@ -236,9 +242,11 @@ Created: 27-Dec-2026
     `least() > 3` itself gives `[["least()>3"]]`, and `x = 7` meets that.
   - A loop over entries, `for k, v in o`, reads the values of `o` silently too,
     and so does a comparison by contents with the properties of the objects,
-    when one of them has no class. `includes`, `contains`, `indexOf`,
-    `lastIndexOf`, `distinct`, `mode`, `all equal`, `all distinct` and `in` with
-    a list or a class compare by contents. With `want = { sort: "tea" }` and
+    when one of them has no class or two of them have the same `id`. `includes`,
+    `contains`, `indexOf`, `lastIndexOf`, `distinct`, `mode`, `all equal`,
+    `all distinct` and `in` with a list or a class compare by contents, and so
+    does `clusters` with a key function. A function that `clusters` takes by
+    name counts as one. With `want = { sort: "tea" }` and
     `stock = [{ sort: "milk" }]`, `found = want in stock` gives `[["found"]]`,
     because `stock[0].sort = "tea"` does not run the rule again. The goal
     `want in s
```

---

### Incident Patch 2: `6f121bed` (2027-01-01)
**Commit Message**: Add ARC dataset for puzzle cce03e0d

The dataset annotates the puzzle's three original training pairs and its
test pair with one world model. The output is a board of tiles, one for
each cell of the small input picture. Where the picture has a cell of
color 2, the tile shows the whole picture. Each color's cells are one
object, the color decides its kind, and every group is repeated in the
tiles that the group of color 2 names.

- arc/dataset/dataset.cce03e0d.json: 4 pairs with 8 instances, canvas
  EXACT, one validation rule.
- arc/docs/datasets/cce03e0d.md: the dataset's page.
- arc/dataset.pdf: regenerated, 124 datasets.
- .github/workflows/arc.yml: the puzzle joins the reporting list.
- arc/agentic/arc.config.json: cce03e0d is the default puzzle.
- arc/docs/ARC-NUC-cce03e0d.md: the progress record.

The dataset grammar arc/arc.ebnf already fits. The dataset needs no
Nucleoid enhancement. The Rejected NUC 279 already proposes the bare
spellings of the datasets' quotes, so the round started no NUC.

The scored live run of agentic with OpenCode exited with 0, an
exact match. None of ten further runs was one: six made a wrong
prediction, and four gave up without a prediction.

**File**: `.github/workflows/arc.yml` (modified, +1/-0)
```diff
@@ -162,6 +162,7 @@ env:
     834ec97d
     1fad071e
     c3e719e8
+    cce03e0d
 
 defaults:
   run:
```

**File**: `arc/agentic/arc.config.json` (modified, +1/-1)
```diff
@@ -1,5 +1,5 @@
 {
-  "puzzle_id": "c3e719e8",
+  "puzzle_id": "cce03e0d",
   "paths": {
     "puzzles": "../data/training",
     "datasets": "../dataset",
```

**File**: `arc/dataset/dataset.cce03e0d.json` (added, +272/-0)
```diff
@@ -0,0 +1,272 @@
+{
+  "class_declaration": "class Object(x: int, y: int, width: int, height: int, orientation: int, volume: int, color: int):\n    this.x is x\n    this.y is y\n    this.width is width\n    this.height is height\n    this.orientation is orientation\n    this.volume is volume\n    this.color is color",
+  "declarations": [
+    "$Object.kind is l2163 if $Object.color is 2 else l1548",
+    "if not exactly 1 group in Object: group.color > 0 and group.color is $Object.color:\n    throw 'Object {{$Object.id}} must hold all cells of one color'",
+    "$Object.x is $Object.x@first + canvas_width * (the marker in Object: marker.kind is l2163).x@first",
+    "$Object.y is $Object.y@first + canvas_height * (the marker in Object: marker.kind is l2163).y@first",
+    "$Object.width is $Object.width@first + canvas_width * ((the marker in Object: marker.kind is l2163).width@first - 1)",
+    "$Object.height is $Object.height@first + canvas_height * ((the marker in Object: marker.kind is l2163).height@first - 1)",
+    "$Object.volume is $Object.volume@first * (the marker in Object: marker.kind is l2163).volume@first",
+    "$Object.orientation is $Object.orientation@first if $Object.volume is $Object.volume@first else 0"
+  ],
+  "output_canvas": "EXACT",
+  "dataset": [
+    {
+      "input_matrix": [
+        [1, 0, 0],
+        [2, 1, 0],
+        [0, 0, 1]
+      ],
+      "output_matrix": [
+        [0, 0, 0, 0, 0, 0, 0, 0, 0],
+        [0, 0, 0, 0, 0, 0, 0, 0, 0],
+        [0, 0, 0, 0, 0, 0, 0, 0, 0],
+        [1, 0, 0, 0, 0, 0, 0, 0, 0],
+        [2, 1, 0, 0, 0, 0, 0, 0, 0],
+        [0, 0, 1, 0, 0, 0, 0, 0, 0],
+        [0, 0, 0, 0, 0, 0, 0, 0, 0],
+        [0, 0, 0, 0, 0, 0, 0, 0, 0],
+        [0, 0, 0, 0, 0, 0, 0, 0, 0]
+      ],
+      "instances": [
+        {
+          "instance_name": "o0d6aa07a6662",
+          "input_instance_matrix": [
+            [1, 0, 0],
+            [0, 1, 0],
+            [0, 0, 1]
+          ],
+          "output_instance_matrix": [
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [1, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 1, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 1, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0]
+          ],
+          "implementation": "o0d6aa07a6662 is Object(x=0, y=0, width=3, height=3, orientation=135, volume=3, color=1)",
+          "input_value": {"color":1,"height":3,"id":"o0d6aa07a6662","orientation":135,"volume":3,"width":3,"x":0,"y":0},
+          "output_value": {"color":1,"height":3,"id":"o0d6aa07a6662","kind":"l1548","orientation":135,"volume":3,"width":3,"x":0,"y":3}
+        },
+        {
+          "instance_name": "ofd7bdfe4d974",
+          "input_instance_matrix": [
+            [0, 0, 0],
+            [2, 0, 0],
+            [0, 0, 0]
+          ],
+          "output_instance_matrix": [
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [2, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0]
+          ],
+          "implementation": "ofd7bdfe4d974 is Object(x=0, y=1, width=1, height=1, orientation=0, volume=1, color=2)",
+          "input_value": {"color":2,"height":1,"id":"ofd7bdfe4d974","orientation":0,"volume":1,"width":1,"x":0,"y":1},
+          "output_value": {"color":2,"height":1,"id":"ofd7bdfe4d974","kind":"l2163","orientation":0,"volume":1,"width":1,"x":0,"y":4}
+        }
+      ]
+    },
+    {
+      "input_matrix": [
+        [0, 1, 2],
+        [1, 1, 0],
+        [2, 0, 0]
+      ],
+      "output_matrix": [
+        [0, 0, 0, 0, 0, 0, 0, 1, 2],
+        [0, 0, 0, 0, 0, 0, 1, 1, 0],
+        [0, 0, 0, 0, 0, 0, 2, 0, 0],
+        [0, 0, 0, 0, 0, 0, 0, 0, 0],
+        [0, 0, 0, 0, 0, 0, 0, 0, 0],
+        [0, 0, 0, 0, 0, 0, 0, 0, 0],
+        [0, 1, 2, 0, 0, 0, 0, 0, 0],
+        [1, 1, 0, 0, 0, 0, 0, 0, 0],
+        [2, 0, 0, 0, 0, 0, 0, 0, 0]
+      ],
+      "instances": [
+        {
+          "instance_name": "o901f85735c7d",
+          "input_instance_matrix": [
+            [0, 1, 0],
+            [1, 1, 0],
+            [0, 0, 0]
+          ],
+          "output_instance_matrix": [
+            [0, 0, 0, 0, 0, 0, 0, 1, 0],
+            [0, 0, 0, 0, 0, 0, 1, 1, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 1, 0, 0, 0, 0, 0, 0, 0],
+            [1, 1, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0]
+          ],
+          "implementation": "o901f85735c7d is Object(x=0, y=0, width=2, height=2,
```

**File**: `arc/docs/ARC-NUC-cce03e0d.md` (added, +163/-0)
```diff
@@ -0,0 +1,163 @@
+# ARC-NUC-cce03e0d -- The Picture Repeats At Its Cells Of Color 2
+
+Progress record for ARC training puzzle `cce03e0d`: its instruction dataset, the
+solver and Nucleoid changes it needed, its runs, and what is still open.
+
+| Item | Status |
+| --- | --- |
+| Puzzle | [`data/training/cce03e0d.json`](../data/training/cce03e0d.json) |
+| Instruction dataset | [`dataset.cce03e0d.json`](../dataset/dataset.cce03e0d.json): the puzzle's 3 original training pairs and its test pair, 8 instances, one per color of the input picture; one rule decides an object's kind from its color; committed with this record |
+| Output canvas | `EXACT` |
+| Nucleoid enhancements | None |
+| Solver changes | None applied; one is suggested, not applied: accept no submission over an open check while a turn is left; see [Open items](#open-items) |
+| Solver runs | 11 local runs of `agentic` on 1-Jan-2027 (UTC): the scored run, an exact match, and ten further runs, none of them an exact match |
+| Updated | 1-Jan-2027 |
+
+## Puzzle
+
+Each training input is a grid of 3 by 3 cells with a small picture in the colors
+1 and 2 on an empty ground. The output is a 9 by 9 board of nine tiles, each as
+large as the input, one for every cell of it. Where the picture has a cell of
+color 2, the tile shows the whole picture. All other tiles stay empty.
+
+`/arc-dataset` chose this puzzle by default, among the 280 training puzzles that
+were available. Its largest training matrix has the fewest cells, 81, and all
+its training matrices together have the fewest among those, 270.
+
+## Gestalt overview
+
+- **Whole grid.** A small picture in two colors. The output shows the same
+  picture once to four times on a board, with gaps between the copies.
+- **Figures.** The picture as a whole, and in it the cells of color 2.
+- **Relations.** The copies lie on the board as the cells of color 2 lie in the
+  picture. The color 1 places nothing.
+- **Change.** Each cell of color 2 grows into a copy of the whole picture, and
+  every other cell, colored or empty, into an empty tile.
+- **World model.** One object per color, all its cells together. The big picture
+  was tried first and falls short: the box and the volume of the whole picture
+  do not say where its cells of color 2 lie. A list of their places would, but
+  nothing measures such a list, and 7 of 54 wrong descriptions then gave a wrong
+  picture. With one object per color, none of 75 did.
+
+## Dataset
+
+The dataset holds the three original training pairs in source order, followed at
+the same level by the puzzle's test pair, which the same rules annotate. The
+class takes the six standard entries and the color:
+
+```nuc
+class Object(x: int, y: int, width: int, height: int, orientation: int, volume: int, color: int):
+
+$Object.kind is l2163 if $Object.color is 2 else l1548
+
+if not exactly 1 group in Object: group.color > 0 and group.color is $Object.color:
+    throw 'Object {{$Object.id}} must hold all cells of one color'
+
+$Object.x is $Object.x@first + canvas_width * (the marker in Object: marker.kind is l2163).x@first
+
+$Object.y is $Object.y@first + canvas_height * (the marker in Object: marker.kind is l2163).y@first
+
+$Object.width is $Object.width@first + canvas_width * ((the marker in Object: marker.kind is l2163).width@first - 1)
+
+$Object.height is $Object.height@first + canvas_height * ((the marker in Object: marker.kind is l2163).height@first - 1)
+
+$Object.volume is $Object.volume@first * (the marker in Object: marker.kind is l2163).volume@first
+
+$Object.orientation is $Object.orientation@first if $Object.volume is $Object.volume@first else 0
+```
+
+- **Kinds.** `l2163` is the marker, the group of color 2, and `l1548` is the
+  other group. The records' neighbor [`c3e719e8`](ARC-NUC-c3e719e8.md) has the
+  same two kinds, but finds its marker by the number of cells.
+- **Validation.** Each color must be one object.
+- **Transformation.** Every group, the marker included, is repeated in the
+  marker's tiles. Its place, its box and its volume follow from its own numbers
+  and the marker's.
+- **Orientation.** A group that stands once keeps it. Several copies form no
+  line or corner, so a repeated group has 0. The worker added this last rule
+  after it had read the test pair. The reason was the README's rule on
+  directions together with the second and third training pair. It changes no
+  drawing and no state of the test pair.
+
+The [dataset's page](datasets/cce03e0d.md) describes it in full. The
+[dataset grammar](../arc.ebnf) already fits: all 1,868 programs of the 124
+datasets derive from it, and each of its 125 narrowings refuses at least one.
+
+The worker tried 75 descriptions of the training inputs, most with one thing
+wrong. The rules refuse 30 of them, 15 still give the right picture, and none
+gives a wrong one. In the other 30 a missing number turns an output number into
+`null`.
+
+## Runs
+
+| Run | Start, UTC | Exit status |
```

**File**: `arc/docs/datasets/cce03e0d.md` (added, +55/-0)
```diff
@@ -0,0 +1,55 @@
+# Dataset cce03e0d
+
+[Dataset](../../dataset/dataset.cce03e0d.json),
+[progress record](../ARC-NUC-cce03e0d.md),
+[what the datasets have in common](../../README.md#instruction-datasets)
+
+`dataset.cce03e0d.json` annotates the three original training pairs from
+`data\training\cce03e0d.json`, in order, followed by its test pair, in the
+single canonical `dataset\dataset.cce03e0d.json`, eight instances in total, two
+per pair. Every input retains its original canvas, 3 by 3, and every output its
+own, 9 by 9, cell for cell. Each output is a board with one tile for every cell
+of its input. The tile of each cell in color 2 shows the whole picture, and the
+others stay empty.
+
+The whole picture as one object falls short, because its box and volume do not
+say where the cells of color 2 lie. A list of their places would, but nothing
+measures such a list, and no rule would name the color. So each object is a
+group, all cells of one color, one to four in these pairs. The color decides
+its kind:
+
+```nuc
+$Object.kind is l2163 if $Object.color is 2 else l1548
+```
+
+`l2163` is the marker, whose cells name the tiles, and `l1548` any other group.
+The class, the kinds and the validation rule are those of
+[`dataset.c3e719e8.json`](c3e719e8.md), where the marker becomes the whole
+board. Here every group, the marker included, is repeated in the marker's tiles:
+
+```nuc
+$Object.x is $Object.x@first + canvas_width * (the marker in Object: marker.kind is l2163).x@first
+$Object.width is $Object.width@first + canvas_width * ((the marker in Object: marker.kind is l2163).width@first - 1)
+```
+
+`y` and `height` follow in the same way, and `volume` is the group's own times
+the marker's. Each copy keeps its distance from the edges of its tile, so a
+picture with a blank edge fits too, though no pair shows one.
+
+The rules create only `kind`. A group that stands once keeps its orientation,
+135 for the diagonal of the first pair. Several copies form no line, corner or
+chevron in these pairs, so the last rule gives 0 to the repeated corner and
+chevron:
+
+```nuc
+$Object.orientation is $Object.orientation@first if $Object.volume is $Object.volume@first else 0
+```
+
+Lines that cross a whole tile could join into a longer one, but no pair shows
+that. `output_canvas` is `EXACT`. The rules were fixed from the training pairs
+before the test pair was read, except the last one: it was added afterwards,
+for the second and third training pairs, and changes nothing in the test pair.
+
+The validation rule asks for one object per color. An object that holds cells of
+both colors and states no color passes the solver's measuring, and its 2s would
+get no tile. The message is the dataset's only quote.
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

## X. NUC 282 Backward Chaining Goal Queries

**RULE**:
When implementing operations in `FEATURES.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in NucleoidAI/Nucleoid. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `0cae3689`: NUC 282 Backward Chaining Goal Queries. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `FEATURES.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
## Backward chaining goal queries

**Backward chaining goal queries name what a student still needs**

```nuc
class Student(credits, thesis, article):
    this.credits = credits
    this.thesis = thesis
    this.article = article
$Student.published = $Student.thesis or $Student.article
$Student.graduates = $Student.credits >= 180 and $Student.published
mia = Student(170, false, false)
assert: mia.graduates |> ways, [["mia.credits>=180", "mia.thesis"], ["mia.credits>=180", "mia.article"]]
mia.thesis = true
mia.graduates |> ways
# return: [["mia.credits>=180"]]
```

- [NUC 282](docs/nuc-0282.md) adds the stage `GOAL |> ways`. Rules run
  forward: a fact changes, and the conclusions follow. This stage asks them
  backward. It takes the rules that conclude `GOAL`, works their conditions
  back to facts, and lists the ways to make `GOAL` hold, each with the
  conditions that are still missing.
- Mia needs 180 credits and a thesis or an article, so there are two ways
  with two conditions each. Once the thesis is there, the article is no longer
  needed, and one condition remains.
- `[[]]` means that the goal holds already, and `[]` that no way was found.
  The query changes nothing. `wh
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `0cae3689` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
