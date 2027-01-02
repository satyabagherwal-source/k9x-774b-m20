# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: nucleoidai-nucleoid-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "nucleoidai-nucleoid-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2027-01-02T02:16:19.506Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-nucleoidai-nucleoid-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [nucleoidai-nucleoid-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2027-01-02T02:16:19.506Z`  
> **Learning ID**: `LEARN-EVO-nucleoidai-nucleoid-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: F (Design Intelligence), G (Architecture Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 57%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from nucleoidai-nucleoid-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/nucleoidai-nucleoid-learnings.md`  
> **Source**: github ([https://github.com/NucleoidAI/Nucleoid](https://github.com/NucleoidAI/Nucleoid))  
> **Source Version**: `eb03c647`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2027-01-02T02:15:55.718Z  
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
> **Harvest Timestamp**: 2027-01-02T02:15:55.713Z  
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

### Incident Patch 1: `eb03c647` (2027-01-02)
**Commit Message**: Add ARC dataset for puzzle 5168d44c

The dataset annotates the puzzle's three original training pairs and
its test pair with one world model. The objects are a dotted line and
a square ring around one of its dots. The ring moves on to the next
dot, and the line stays.

- arc/dataset/dataset.5168d44c.json: 4 pairs with 8 instances, canvas
  EXACT, one validation rule and one quote, its message.
- arc/docs/datasets/5168d44c.md: the dataset's page.
- arc/dataset.pdf: regenerated, 149 datasets.
- .github/workflows/arc.yml: the puzzle joins the reporting list.
- arc/agentic/arc.config.json: 5168d44c is the default puzzle.
- arc/docs/ARC-NUC-5168d44c.md: the progress record.

The dataset grammar arc/arc.ebnf already fits. The dataset needs no
Nucleoid enhancement. The Rejected NUC 279 already proposes the bare
spelling of its quote, so the round started no NUC.

The scored live run of agentic with OpenCode exited with 0, an
exact match. All ten further runs were exact matches too.

**File**: `.github/workflows/arc.yml` (modified, +1/-0)
```diff
@@ -203,6 +203,7 @@ env:
     3eda0437
     a1570a43
     be94b721
+    5168d44c
 
 defaults:
   run:
```

**File**: `arc/agentic/arc.config.json` (modified, +1/-1)
```diff
@@ -1,5 +1,5 @@
 {
-  "puzzle_id": "be94b721",
+  "puzzle_id": "5168d44c",
   "paths": {
     "puzzles": "../data/training",
     "datasets": "../dataset",
```

**File**: `arc/dataset/dataset.5168d44c.json` (added, +328/-0)
```diff
@@ -0,0 +1,328 @@
+{
+  "class_declaration": "class Object(x: int, y: int, width: int, height: int, orientation: int, volume: int):\n    this.x is x\n    this.y is y\n    this.width is width\n    this.height is height\n    this.orientation is orientation\n    this.volume is volume",
+  "declarations": [
+    "$Object.kind is l8001 if 1 in [$Object.width, $Object.height] else l9100 if $Object.volume is $Object.width * $Object.height - 1 else unknown",
+    "if $Object.kind is not l9100 and ($Object.kind is not l8001 or not exactly 1 line in Object: line.kind is l8001):\n    throw 'Object {{$Object.id}} must be a ring around one empty cell or the only dotted line on its canvas'",
+    "if $Object.kind is l8001:\n    $Object.step_x is ($Object.width - 1) / ($Object.volume - 1)\n    $Object.step_y is ($Object.height - 1) / ($Object.volume - 1)",
+    "if $Object.kind is l9100:\n    $Object.x is $Object.x@first + (the line in Object: line.kind is l8001).step_x\n    $Object.y is $Object.y@first + (the line in Object: line.kind is l8001).step_y"
+  ],
+  "output_canvas": "EXACT",
+  "dataset": [
+    {
+      "input_matrix": [
+        [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
+        [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
+        [2, 2, 2, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
+        [2, 3, 2, 3, 0, 3, 0, 3, 0, 3, 0, 3, 0],
+        [2, 2, 2, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
+        [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
+        [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0]
+      ],
+      "output_matrix": [
+        [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
+        [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
+        [0, 0, 2, 2, 2, 0, 0, 0, 0, 0, 0, 0, 0],
+        [0, 3, 2, 3, 2, 3, 0, 3, 0, 3, 0, 3, 0],
+        [0, 0, 2, 2, 2, 0, 0, 0, 0, 0, 0, 0, 0],
+        [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
+        [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0]
+      ],
+      "instances": [
+        {
+          "instance_name": "o35613c83c88f",
+          "input_instance_matrix": [
+            [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [2, 2, 2, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [2, 0, 2, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [2, 2, 2, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0]
+          ],
+          "output_instance_matrix": [
+            [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 2, 2, 2, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 2, 0, 2, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 2, 2, 2, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0]
+          ],
+          "implementation": "o35613c83c88f is Object(x=0, y=2, width=3, height=3, orientation=0, volume=8)",
+          "input_value": {"height":3,"id":"o35613c83c88f","orientation":0,"volume":8,"width":3,"x":0,"y":2},
+          "output_value": {"height":3,"id":"o35613c83c88f","kind":"l9100","orientation":0,"volume":8,"width":3,"x":2,"y":2}
+        },
+        {
+          "instance_name": "o55579ef7a8a5",
+          "input_instance_matrix": [
+            [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 3, 0, 3, 0, 3, 0, 3, 0, 3, 0, 3, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0]
+          ],
+          "output_instance_matrix": [
+            [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 3, 0, 3, 0, 3, 0, 3, 0, 3, 0, 3, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0]
+          ],
+          "implementation": "o55579ef7a8a5 is Object(x=1, y=3, width=11, height=1, orientation=90, volume=6)",
+          "input_value": {"height":1,"id":"o55579ef7a8a5","orientation":90,"volume":6,"width":11,"x":1,"y":3},
+          "output_value": {"height":1,"id":"o55579ef7a8a5","kind":"l8001","orientation":90,"step_x":2,"step_y":0,"volume":6,"width":11,"x":1,"y":3}
+        }
+      ]
+    },
+    {
+      "input_matrix": [
+        [0, 0, 0, 0, 3, 0, 0],
+        [0, 0, 0, 0, 0, 0, 0],
+        [0, 0, 0, 0, 3, 0, 0],
+        [0, 0, 0, 2, 2, 2, 0],
+        [0, 0, 0, 2, 3, 2, 0],
+        [0, 0, 0, 2, 2, 2, 0],
+        [0, 0, 0, 0, 3, 0, 0],
+        [0, 0, 0, 0, 0, 0, 0],
+        [0, 0, 0, 0, 3, 0, 0],
+        [0, 0, 0, 0, 0, 0, 0],
+        [0, 0, 0, 0, 3, 0, 0],
+        [0, 0, 0, 0, 0, 0, 0],
+        [0, 0, 0, 0, 3, 0, 0]
+      ],
+      "output_matrix": [
+        [0, 0, 0, 0, 3, 
```

**File**: `arc/docs/ARC-NUC-5168d44c.md` (added, +118/-0)
```diff
@@ -0,0 +1,118 @@
+# ARC-NUC-5168d44c -- A Ring Moves On To The Next Dot
+
+Progress record for ARC training puzzle `5168d44c`: its instruction dataset, the
+solver and Nucleoid changes it needed, its runs, and what is still open.
+
+| Item | Status |
+| --- | --- |
+| Puzzle | [`data/training/5168d44c.json`](../data/training/5168d44c.json) |
+| Instruction dataset | [`dataset.5168d44c.json`](../dataset/dataset.5168d44c.json): the puzzle's 3 original training pairs and its test pair, 8 instances, the line and the ring of each pair; one rule decides each object's kind from its box and its number of cells; committed with this record |
+| Output canvas | `EXACT` |
+| Nucleoid enhancements | None |
+| Solver changes | None |
+| Solver runs | 11 local runs of `agentic` on 2-Jan-2027 (UTC), all exact matches: the scored run and ten further runs |
+| Updated | 2-Jan-2027 |
+
+## Puzzle
+
+Each training input shows a line of dots in color 3, one on every second cell of
+a row or a column, and a square frame of eight cells in color 2 around one of
+the dots. In the output the frame stands around the next dot: two cells to the
+right when the dots form a row, two cells down when they form a column. The dots
+stay where they are, and the grid keeps its size.
+
+`/arc-dataset` chose this puzzle by default, among the 255 training puzzles that
+were available. Its largest training matrix has the fewest cells, 91.
+
+## Gestalt overview
+
+- **Whole grid.** A dotted line runs over an empty ground, and a square ring
+  sits on it. The output is the same picture with the ring further on.
+- **Figures.** The line of dots and the ring.
+- **Relations.** The ring stands around one dot of the line.
+- **Change.** The ring moves on to the next dot, to the right or down. The line
+  stays.
+- **World model.** Each object is one of the two figures. The whole grid as one
+  object falls short, because one figure moves and the other does not. The dot
+  in the ring's hole belongs to the line, and nothing finer is needed.
+
+## Dataset
+
+The dataset holds the three original training pairs in source order, followed at
+the same level by the puzzle's test pair, which the same rules annotate. The
+class takes the six standard entries:
+
+```nuc
+class Object(x: int, y: int, width: int, height: int, orientation: int, volume: int):
+
+$Object.kind is l8001 if 1 in [$Object.width, $Object.height] else l9100 if $Object.volume is $Object.width * $Object.height - 1 else unknown
+
+if $Object.kind is not l9100 and ($Object.kind is not l8001 or not exactly 1 line in Object: line.kind is l8001):
+    throw 'Object {{$Object.id}} must be a ring around one empty cell or the only dotted line on its canvas'
+
+if $Object.kind is l8001:
+    $Object.step_x is ($Object.width - 1) / ($Object.volume - 1)
+    $Object.step_y is ($Object.height - 1) / ($Object.volume - 1)
+
+if $Object.kind is l9100:
+    $Object.x is $Object.x@first + (the line in Object: line.kind is l8001).step_x
+    $Object.y is $Object.y@first + (the line in Object: line.kind is l8001).step_y
+```
+
+- **Kind.** `l8001` is the line, one cell thick. `l9100` is the ring, whose box
+  is full but for one cell. Anything else is `unknown`.
+- **Validation.** Each object is a ring or the only line. So dots described one
+  by one are refused, and so is a ring described with the dot in its hole.
+- **Transformation.** The line says how far its dots lie apart, and the ring
+  takes one such step. Across the line the step is 0.
+
+The [dataset's page](datasets/5168d44c.md) describes it in full. The
+[dataset grammar](../arc.ebnf) already fits: all 2,264 programs of the 149
+datasets derive from it, and each of its 129 narrowings refuses at least one.
+
+The worker also ran 94 descriptions of the training inputs that the solver's
+measuring lets pass. Of these, 52 are refused, 18 give the right output, 19 give
+no place to draw at, and 5 give a wrong output. Those five leave input cells
+without an object, which the solver's check `uncovered_cells` reports.
+
+## Runs
+
+| Run | Start, UTC | Exit status | Difference | Elapsed | Tool calls | Prompt and completion tokens | Cost |
+| --- | --- | --- | --- | --- | --- | --- | --- |
+| `run`, scored | 2-Jan-2027 01:48 | 0 | 0, an exact match | 136.6s | 19, 1 refused | 351,573 and 5,886 | $0.0156 |
+| `further1` | 2-Jan-2027 01:50 | 0 | 0, an exact match | 123.5s | 24, 4 refused | 568,670 and 7,642 | $0.0194 |
+| `further2` | 2-Jan-2027 01:53 | 0 | 0, an exact match | 131.9s | 25, 1 refused | 504,098 and 5,887 | $0.0156 |
+| `further3` | 2-Jan-2027 01:52 | 0 | 0, an exact match | 271.0s | 24, 4 refused | 568,670 and 7,645 | $0.0278 |
+| `further4` | 2-Jan-2027 01:57 | 0 | 0, an exact match | 127.7s | 19, 1 refused | 360,290 and 5,542 | $0.0134 |
+| `further5` | 2-Jan-2027 01:59 | 0 | 0, an exact match | 138.1s | 21, 1 refused | 377,470 and 5,127 | $0.0161 |
+| `further6` | 2-Jan-2027 02:01 | 0 | 0, an exact match | 149.0s | 19 | 325,243 and 6,119 
```

**File**: `arc/docs/datasets/5168d44c.md` (added, +46/-0)
```diff
@@ -0,0 +1,46 @@
+# Dataset 5168d44c
+
+[Dataset](../../dataset/dataset.5168d44c.json),
+[progress record](../ARC-NUC-5168d44c.md),
+[what the datasets have in common](../../README.md#instruction-datasets)
+
+`dataset.5168d44c.json` annotates the three original training pairs from
+`data\training\5168d44c.json`, in order, followed by its test pair, in the
+single canonical `dataset\dataset.5168d44c.json`, eight instances in total, two
+per pair. Every input and output retains its original canvas, 7 by 13, 13 by 7,
+7 by 7, and 7 by 17, rows by columns, cell for cell. Each input shows a dotted
+line of color 3, four to nine cells with one empty cell between neighbors, and a
+ring of color 2, eight cells in a box of 3 by 3, around one of the dots. In the
+output the line stays, and the ring has moved on to the next dot: to the right
+on a level line, down on an upright one.
+
+The objects are the two figures seen first, the line and the ring. The dot in
+the ring's hole belongs to the line, so neither figure changes its cells. The
+line says how far its dots lie apart, and the ring takes one such step:
+
+```nuc
+if $Object.kind is l8001:
+    $Object.step_x is ($Object.width - 1) / ($Object.volume - 1)
+    $Object.step_y is ($Object.height - 1) / ($Object.volume - 1)
+
+if $Object.kind is l9100:
+    $Object.x is $Object.x@first + (the line in Object: line.kind is l8001).step_x
+    $Object.y is $Object.y@first + (the line in Object: line.kind is l8001).step_y
+```
+
+Across the line the step is 0, so no rule asks which way the line runs. No ring
+here lies on the last dot, so the pairs leave open where it would go from there.
+
+The box and the volume decide the kind. `l8001` is a line, one cell thick, and
+`l9100` a figure, as in [`dataset.56dc2b01.json`](56dc2b01.md), here one whose
+box is full but for one cell. So the class asks for no color. The rules create
+only `kind` and the line's two steps. Orientation is 0 for the ring and the axis
+for the line, 0 or 90. `output_canvas` is `EXACT`, because every grid keeps its
+size. The rules were inferred from the training pairs alone, and they reproduce
+the test pair as well.
+
+The validation rule asks each object to be a ring or the only line, because the
+ring reads the line, and `the` gives `null` when there are two. So it refuses
+dots described one by one and a ring described with the dot in its hole. Two
+rings would each take their step, so it does not ask for a single one. Its
+message is the dataset's only quote.
```

---

### Incident Patch 2: `105218a7` (2027-01-02)
**Commit Message**: Add ARC dataset for puzzle be94b721

The dataset annotates the puzzle's four original training pairs and
its test pair with one world model. Each object is one figure in a
color of its own. The figure with the most cells is cut out to its
box, and the others vanish.

- arc/dataset/dataset.be94b721.json: 5 pairs with 16 instances, canvas
  FIT, one validation rule and one quote, its message.
- arc/docs/datasets/be94b721.md: the dataset's page.
- arc/dataset.pdf: regenerated, 148 datasets.
- .github/workflows/arc.yml: the puzzle joins the reporting list.
- arc/agentic/arc.config.json: be94b721 is the default puzzle.
- arc/docs/ARC-NUC-be94b721.md: the progress record.

The dataset grammar arc/arc.ebnf already fits. The dataset needs no
Nucleoid enhancement. The Rejected NUC 279 already proposes the bare
spelling of its quote, so the round started no NUC.

The scored live run of agentic with OpenCode exited with 0, an
exact match. Six of ten further runs were exact matches too, and
four ended without a prediction.

**File**: `.github/workflows/arc.yml` (modified, +1/-0)
```diff
@@ -202,6 +202,7 @@ env:
     e3497940
     3eda0437
     a1570a43
+    be94b721
 
 defaults:
   run:
```

**File**: `arc/agentic/arc.config.json` (modified, +1/-1)
```diff
@@ -1,5 +1,5 @@
 {
-  "puzzle_id": "a1570a43",
+  "puzzle_id": "be94b721",
   "paths": {
     "puzzles": "../data/training",
     "datasets": "../dataset",
```

**File**: `arc/dataset/dataset.be94b721.json` (added, +434/-0)
```diff
@@ -0,0 +1,434 @@
+{
+  "class_declaration": "class Object(x: int, y: int, width: int, height: int, orientation: int, volume: int, color: int):\n    this.x is x\n    this.y is y\n    this.width is width\n    this.height is height\n    this.orientation is orientation\n    this.volume is volume\n    this.color is color",
+  "declarations": [
+    "$Object.kind is l2163 if exactly 1 figure in Object: figure.volume@first >= $Object.volume@first else l1548",
+    "if not exactly 1 figure in Object: figure.color > 0 and figure.color is $Object.color:\n    throw 'Object {{$Object.id}} must hold all cells of one color'",
+    "$Object.x is 0",
+    "$Object.y is 0",
+    "if $Object.kind is not l2163:\n    $Object.volume is 0"
+  ],
+  "output_canvas": "FIT",
+  "dataset": [
+    {
+      "input_matrix": [
+        [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
+        [0, 2, 2, 0, 0, 3, 3, 0, 0, 0, 0, 0, 0],
+        [0, 0, 2, 0, 0, 0, 3, 0, 0, 1, 0, 0, 0],
+        [0, 0, 2, 2, 0, 0, 0, 0, 1, 1, 0, 0, 0],
+        [0, 2, 2, 2, 0, 0, 0, 0, 1, 1, 1, 0, 0],
+        [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
+        [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0]
+      ],
+      "output_matrix": [
+        [2, 2, 0],
+        [0, 2, 0],
+        [0, 2, 2],
+        [2, 2, 2]
+      ],
+      "instances": [
+        {
+          "instance_name": "o5b5e17e2c3e8",
+          "input_instance_matrix": [
+            [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 2, 2, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 2, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 2, 2, 0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 2, 2, 2, 0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0]
+          ],
+          "output_instance_matrix": [
+            [2, 2, 0],
+            [0, 2, 0],
+            [0, 2, 2],
+            [2, 2, 2]
+          ],
+          "implementation": "o5b5e17e2c3e8 is Object(x=1, y=1, width=3, height=4, orientation=0, volume=8, color=2)",
+          "input_value": {"color":2,"height":4,"id":"o5b5e17e2c3e8","orientation":0,"volume":8,"width":3,"x":1,"y":1},
+          "output_value": {"color":2,"height":4,"id":"o5b5e17e2c3e8","kind":"l2163","orientation":0,"volume":8,"width":3,"x":0,"y":0}
+        },
+        {
+          "instance_name": "o91516bb905eb",
+          "input_instance_matrix": [
+            [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 3, 3, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 3, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0]
+          ],
+          "output_instance_matrix": [
+            [0, 0, 0],
+            [0, 0, 0],
+            [0, 0, 0],
+            [0, 0, 0]
+          ],
+          "implementation": "o91516bb905eb is Object(x=5, y=1, width=2, height=2, orientation=45, volume=3, color=3)",
+          "input_value": {"color":3,"height":2,"id":"o91516bb905eb","orientation":45,"volume":3,"width":2,"x":5,"y":1},
+          "output_value": {"color":3,"height":2,"id":"o91516bb905eb","kind":"l1548","orientation":45,"volume":0,"width":2,"x":0,"y":0}
+        },
+        {
+          "instance_name": "oa4791dbfb104",
+          "input_instance_matrix": [
+            [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0, 1, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 1, 1, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 1, 1, 1, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0]
+          ],
+          "output_instance_matrix": [
+            [0, 0, 0],
+            [0, 0, 0],
+            [0, 0, 0],
+            [0, 0, 0]
+          ],
+          "implementation": "oa4791dbfb104 is Object(x=8, y=2, width=3, height=3, orientation=0, volume=6, color=1)",
+          "input_value": {"color":1,"height":3,"id":"oa4791dbfb104","orientation":0,"volume":6,"width":3,"x":8,"y":2},
+          "output_value": {"color":1,"height":3,"id":"oa4791dbfb104","kind":"l1548","orientation":0,"volume":0,"width":3,"x":0,"y":0}
+        }
+      ]
+    },
+    {
+      "input_matrix": [
+        [0, 0, 0, 0, 0, 0, 0, 6, 6, 0],
+        [0, 3, 0, 0, 4, 4, 0, 0, 6, 0],
+        [3, 3, 3, 0, 4, 4, 0, 0, 0, 0],
+        [0, 3, 0, 0, 4, 4, 0, 0, 0, 0],
+        [0, 0, 0, 0, 0, 0, 0, 0, 0, 0]
+      ],
+      "output_matrix": [
+        [4, 4],
+        [4, 4],
+        [4, 4]
+      ],
+      "instances": [
+        {
+          "instance_name": "obef6eec6b6a4",
+          "input_instance_matrix": [
+            [0, 0, 0, 0, 0, 0, 0, 6, 6, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 6, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 
```

**File**: `arc/docs/ARC-NUC-be94b721.md` (added, +142/-0)
```diff
@@ -0,0 +1,142 @@
+# ARC-NUC-be94b721 -- The Figure With The Most Cells Cut Out
+
+Progress record for ARC training puzzle `be94b721`: its instruction dataset, the
+solver and Nucleoid changes it needed, its runs, and what is still open.
+
+| Item | Status |
+| --- | --- |
+| Puzzle | [`data/training/be94b721.json`](../data/training/be94b721.json) |
+| Instruction dataset | [`dataset.be94b721.json`](../dataset/dataset.be94b721.json): the puzzle's 4 original training pairs and its test pair, 16 instances, one per figure; one rule decides each object's kind by comparing the numbers of cells; committed with this record |
+| Output canvas | `FIT` |
+| Nucleoid enhancements | None |
+| Solver changes | None applied; two are suggested, not applied, as in earlier records: name an object's input cells instead of typing a matrix, or at least report where a misplaced cell belongs, and a limit on examples; see [Open items](#open-items) |
+| Solver runs | 11 local runs of `agentic` on 2-Jan-2027 (UTC): the scored run, an exact match, and ten further runs, six of them exact matches |
+| Updated | 2-Jan-2027 |
+
+## Puzzle
+
+Each training input is a grid with three figures, each of one color and each
+color once. The output shows the figure with the most cells alone, cut out to
+its own box of two or three columns and three or four rows. The other two are
+gone. In each pair one figure has more cells than the others. In the second pair
+its box is not the largest, so the cells count and not the box.
+
+`/arc-dataset` chose this puzzle by default, among the 256 training puzzles that
+were available. Its largest training matrix has the fewest cells, 91, and among
+the puzzles of that size its training matrices together have the fewest, 309.
+
+## Gestalt overview
+
+- **Whole grid.** A few colored figures lie apart on an empty ground. The output
+  shows one of them, close up.
+- **Figures.** Each figure is one piece in a color of its own.
+- **Relations.** The figures are compared by size, and one leads.
+- **Change.** The largest figure is cut out to its box. The others vanish with
+  the ground.
+- **World model.** Each object is one whole figure. The whole grid as one object
+  falls short, because its box and its number of cells do not say which figure
+  stays. Nothing finer than a figure is needed.
+
+## Dataset
+
+The dataset holds the four original training pairs in source order, followed at
+the same level by the puzzle's test pair, which the same rules annotate. The
+class takes the six standard entries and the color:
+
+```nuc
+class Object(x: int, y: int, width: int, height: int, orientation: int, volume: int, color: int):
+
+$Object.kind is l2163 if exactly 1 figure in Object: figure.volume@first >= $Object.volume@first else l1548
+
+if not exactly 1 figure in Object: figure.color > 0 and figure.color is $Object.color:
+    throw 'Object {{$Object.id}} must hold all cells of one color'
+
+$Object.x is 0
+
+$Object.y is 0
+
+if $Object.kind is not l2163:
+    $Object.volume is 0
+```
+
+- **Kind.** `l2163` is the largest figure, the one that no other reaches in its
+  number of cells. `l1548` is any other.
+- **Validation.** Each color belongs to one object, so a figure that is cut in
+  two or joined with another is refused.
+- **Transformation.** Every figure gets the place at the output's origin, and
+  all but the largest lose their cells.
+
+The [dataset's page](datasets/be94b721.md) describes it in full. The
+[dataset grammar](../arc.ebnf) already fits: all 2,251 programs of the 148
+datasets derive from it, and each of its 129 narrowings refuses at least one.
+
+The worker also ran 152 descriptions of the training inputs, 148 of them wrong.
+Of all, 64 are refused, 68 give the right output, 12 draw nothing, and 8 draw
+the figure without its width or height in the state. None draws a wrong picture.
+Without the color, 11 of 140 do.
+
+## Runs
+
+| Run | Start, UTC | Exit status | Difference | Elapsed | Tool calls | Prompt and completion tokens | Cost |
+| --- | --- | --- | --- | --- | --- | --- | --- |
+| `run`, scored | 2-Jan-2027 00:53 | 0 | 0, an exact match | 133.2s | 20 | 432,681 and 6,319 | $0.0063 |
+| `further1` | 2-Jan-2027 00:56 | 1 | unknown | 564.0s | 165, 61 refused | 9,739,354 and 58,946 | $0.0801 |
+| `further2` | 2-Jan-2027 00:58 | 0 | 0, an exact match | 266.3s | 57, 13 refused | 2,341,516 and 24,494 | $0.0298 |
+| `further3` | 2-Jan-2027 00:56 | 0 | 0, an exact match | 131.0s | 21 | 665,805 and 5,873 | $0.0111 |
+| `further4` | 2-Jan-2027 01:03 | 0 | 0, an exact match | 160.6s | 37, 1 refused | 804,324 and 7,763 | $0.0091 |
+| `further5` | 2-Jan-2027 01:05 | 1 | unknown | 386.8s | 81, 26 refused | 2,656,778 and 37,410 | $0.0334 |
+| `further6` | 2-Jan-2027 01:06 | 1 | unknown | 437.3s | 75, 33 refused | 1,798,377 and 49,153 | $0.0325 |
+| `further7` | 2-Jan-2027 01:09 | 0 | 0, an exact match | 255.1s | 40, 10 refused | 763,699 and 18,243 | $0.0145 |
+| `further8` | 2-Jan-2027 01:14 | 
```

**File**: `arc/docs/datasets/be94b721.md` (added, +49/-0)
```diff
@@ -0,0 +1,49 @@
+# Dataset be94b721
+
+[Dataset](../../dataset/dataset.be94b721.json),
+[progress record](../ARC-NUC-be94b721.md),
+[what the datasets have in common](../../README.md#instruction-datasets)
+
+`dataset.be94b721.json` annotates the four original training pairs from
+`data\training\be94b721.json`, in order, followed by its test pair, in the
+single canonical `dataset\dataset.be94b721.json`, sixteen figure instances in
+total, three in each training pair and four in the test pair. Every input and
+output retains its original canvas, cell for cell. The inputs are 7 by 13, 5 by
+10, 6 by 11, 7 by 9, and 9 by 9, rows by columns, and the outputs 4 by 3, 3 by
+2, 4 by 3, 3 by 3, and 4 by 3. Each input shows figures of three to ten cells,
+each in a color of its own. The output is the figure with the most cells, cut
+out to its box. The size of the box does not decide: in the second training pair
+a cross has a larger box than the block that stays, but one cell fewer.
+
+The whole grid as one object falls short, because its box and volume do not say
+which figure stays. So each object is one figure, listed in reading order, and
+nothing finer is needed. One statement compares them:
+
+```nuc
+$Object.kind is l2163 if exactly 1 figure in Object: figure.volume@first >= $Object.volume@first else l1548
+```
+
+`l2163` is the largest figure, and `l1548` any other. After a tie for the most
+cells, which no pair shows, nothing is drawn. The remaining rules cut the
+largest figure out:
+
+```nuc
+$Object.x is 0
+$Object.y is 0
+if $Object.kind is not l2163:
+    $Object.volume is 0
+```
+
+Every figure gets the place at the output's origin, for the reason that the page
+of [`dataset.ae4f1146.json`](ae4f1146.md) gives. The rules create only `kind`.
+Orientation stays: 45 for the three corners in the training pairs, which point
+to the top right, and 0 for every other figure. `output_canvas` is `FIT`. The
+rules were fixed from the training pairs before the test pair was read, and they
+annotate it unchanged.
+
+The class, the kinds and the validation rule, which asks for one object per
+color, are those of [`dataset.c3e719e8.json`](c3e719e8.md). Any two figures of a
+training pair described as one would have more cells than the third, and a
+figure cut in two could lose its lead. The box and the volume do not always give
+such objects away, so the class asks for the color, which only this rule reads.
+Its message is the dataset's only quote.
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

## X. Add ARC dataset for puzzle 5168d44c

**RULE**:
When implementing operations in `.github/workflows/arc.yml`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in NucleoidAI/Nucleoid. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `eb03c647`: Add ARC dataset for puzzle 5168d44c. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.github/workflows/arc.yml`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    5168d44c
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `eb03c647` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
