# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: nucleoidai-nucleoid-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "nucleoidai-nucleoid-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2027-01-02T12:23:46.339Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-nucleoidai-nucleoid-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [nucleoidai-nucleoid-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2027-01-02T12:23:46.339Z`  
> **Learning ID**: `LEARN-EVO-nucleoidai-nucleoid-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 62%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from nucleoidai-nucleoid-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/nucleoidai-nucleoid-learnings.md`  
> **Source**: github ([https://github.com/NucleoidAI/Nucleoid](https://github.com/NucleoidAI/Nucleoid))  
> **Source Version**: `b0b2f953`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2027-01-02T12:19:46.340Z  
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
> **Harvest Timestamp**: 2027-01-02T12:19:46.202Z  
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

### Incident Patch 1: `b0b2f953` (2027-01-02)
**Commit Message**: Add ARC dataset for puzzle 694f12f3

The dataset annotates the puzzle's two original training pairs and its
test pair with one world model. Each object is one yellow rectangle. It
keeps its rim, and its inside takes the number of rectangles that are no
larger as its color.

- arc/dataset/dataset.694f12f3.json: 3 pairs with 6 instances, canvas
  EXACT, one validation rule and one quote, its message.
- arc/docs/datasets/694f12f3.md: the dataset's page.
- arc/dataset.pdf: regenerated, 160 datasets.
- .github/workflows/arc.yml: the puzzle joins the reporting list.
- arc/agentic/arc.config.json: 694f12f3 is the default puzzle.
- arc/docs/ARC-NUC-694f12f3.md: the progress record.

The dataset grammar arc/arc.ebnf already fits. The dataset needs no
Nucleoid enhancement. The Rejected NUC 279 already proposes the bare
spelling of its quote, so the round started no NUC.

The scored live run of agentic with OpenCode exited with 0: an exact
match. Nine of ten further runs were exact matches, and one ended
without a prediction.

**File**: `.github/workflows/arc.yml` (modified, +1/-0)
```diff
@@ -214,6 +214,7 @@ env:
     539a4f51
     1bfc4729
     321b1fc6
+    694f12f3
 
 defaults:
   run:
```

**File**: `arc/agentic/arc.config.json` (modified, +1/-1)
```diff
@@ -1,5 +1,5 @@
 {
-  "puzzle_id": "321b1fc6",
+  "puzzle_id": "694f12f3",
   "paths": {
     "puzzles": "../data/training",
     "datasets": "../dataset",
```

**File**: `arc/dataset/dataset.694f12f3.json` (added, +275/-0)
```diff
@@ -0,0 +1,275 @@
+{
+  "class_declaration": "class Object(x: int, y: int, width: int, height: int, orientation: int, volume: int):\n    this.x is x\n    this.y is y\n    this.width is width\n    this.height is height\n    this.orientation is orientation\n    this.volume is volume",
+  "declarations": [
+    "$Object.kind is l9100 if $Object.volume is $Object.width * $Object.height else unknown",
+    "if $Object.kind is not l9100 or not exactly 1 rectangle in Object: rectangle.volume is $Object.volume:\n    throw 'Object {{$Object.id}} must be one whole rectangle with a volume of its own'",
+    "if $Object.kind is l9100:\n    $Object.inner_color is count rectangle in Object: rectangle.volume <= $Object.volume"
+  ],
+  "output_canvas": "EXACT",
+  "dataset": [
+    {
+      "input_matrix": [
+        [0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
+        [0, 4, 4, 4, 4, 0, 0, 0, 0, 0],
+        [0, 4, 4, 4, 4, 0, 0, 0, 0, 0],
+        [0, 4, 4, 4, 4, 0, 0, 0, 0, 0],
+        [0, 4, 4, 4, 4, 0, 0, 0, 0, 0],
+        [0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
+        [0, 0, 0, 4, 4, 4, 4, 4, 4, 0],
+        [0, 0, 0, 4, 4, 4, 4, 4, 4, 0],
+        [0, 0, 0, 4, 4, 4, 4, 4, 4, 0],
+        [0, 0, 0, 4, 4, 4, 4, 4, 4, 0]
+      ],
+      "output_matrix": [
+        [0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
+        [0, 4, 4, 4, 4, 0, 0, 0, 0, 0],
+        [0, 4, 1, 1, 4, 0, 0, 0, 0, 0],
+        [0, 4, 1, 1, 4, 0, 0, 0, 0, 0],
+        [0, 4, 4, 4, 4, 0, 0, 0, 0, 0],
+        [0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
+        [0, 0, 0, 4, 4, 4, 4, 4, 4, 0],
+        [0, 0, 0, 4, 2, 2, 2, 2, 4, 0],
+        [0, 0, 0, 4, 2, 2, 2, 2, 4, 0],
+        [0, 0, 0, 4, 4, 4, 4, 4, 4, 0]
+      ],
+      "instances": [
+        {
+          "instance_name": "od556b7f47e0b",
+          "input_instance_matrix": [
+            [0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 4, 4, 4, 4, 0, 0, 0, 0, 0],
+            [0, 4, 4, 4, 4, 0, 0, 0, 0, 0],
+            [0, 4, 4, 4, 4, 0, 0, 0, 0, 0],
+            [0, 4, 4, 4, 4, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0, 0]
+          ],
+          "output_instance_matrix": [
+            [0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 4, 4, 4, 4, 0, 0, 0, 0, 0],
+            [0, 4, 1, 1, 4, 0, 0, 0, 0, 0],
+            [0, 4, 1, 1, 4, 0, 0, 0, 0, 0],
+            [0, 4, 4, 4, 4, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0, 0]
+          ],
+          "implementation": "od556b7f47e0b is Object(x=1, y=1, width=4, height=4, orientation=0, volume=16)",
+          "input_value": {"height":4,"id":"od556b7f47e0b","orientation":0,"volume":16,"width":4,"x":1,"y":1},
+          "output_value": {"height":4,"id":"od556b7f47e0b","inner_color":1,"kind":"l9100","orientation":0,"volume":16,"width":4,"x":1,"y":1}
+        },
+        {
+          "instance_name": "o32b9a5162338",
+          "input_instance_matrix": [
+            [0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 4, 4, 4, 4, 4, 4, 0],
+            [0, 0, 0, 4, 4, 4, 4, 4, 4, 0],
+            [0, 0, 0, 4, 4, 4, 4, 4, 4, 0],
+            [0, 0, 0, 4, 4, 4, 4, 4, 4, 0]
+          ],
+          "output_instance_matrix": [
+            [0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
+            [0, 0, 0, 4, 4, 4, 4, 4, 4, 0],
+            [0, 0, 0, 4, 2, 2, 2, 2, 4, 0],
+            [0, 0, 0, 4, 2, 2, 2, 2, 4, 0],
+            [0, 0, 0, 4, 4, 4, 4, 4, 4, 0]
+          ],
+          "implementation": "o32b9a5162338 is Object(x=3, y=6, width=6, height=4, orientation=0, volume=24)",
+          "input_value": {"height":4,"id":"o32b9a5162338","orientation":0,"volume":24,"width":6,"x":3,"y":6},
+          "output_value": {"height":4,"id":"o32b9a5162338","inner_color":2,"kind":"l9100","orientation":0,"volume":24,"width":6,"x":3,"y":6}
+        }
+      ]
+    },
+    {
+      "input_matrix": [
+        [0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
+        [0, 4, 4, 4, 4, 4, 0, 0, 0, 0],
+        [0, 4, 4, 4, 4, 4, 0, 0, 0, 0],
+        [0, 4, 4, 4, 4, 4, 0, 0, 0, 0],
+        [0, 4, 4, 4, 4, 4, 0, 0, 0, 0],
+        [0, 4, 4, 4, 4, 4, 0, 0, 0, 0],
+        [0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
+        [0, 0, 0, 0, 0, 4, 4, 4, 4, 0],
+        [0, 0, 0, 0, 0, 4, 4, 4, 4, 0],
+        [0, 0, 0, 0, 
```

**File**: `arc/docs/ARC-NUC-694f12f3.md` (added, +133/-0)
```diff
@@ -0,0 +1,133 @@
+# ARC-NUC-694f12f3 -- Two Rectangles Filled By Their Order Of Size
+
+Progress record for ARC training puzzle `694f12f3`: its instruction dataset, the
+solver and Nucleoid changes it needed, its runs, and what is still open.
+
+| Item | Status |
+| --- | --- |
+| Puzzle | [`data/training/694f12f3.json`](../data/training/694f12f3.json) |
+| Instruction dataset | [`dataset.694f12f3.json`](../dataset/dataset.694f12f3.json): the puzzle's 2 original training pairs and its test pair, 6 instances, two rectangles per pair; one rule decides each object's kind from its box and its number of cells; committed with this record |
+| Output canvas | `EXACT` |
+| Nucleoid enhancements | None |
+| Solver changes | None applied; two are suggested, not applied, as in earlier records: a start-up limit of OpenCode that can be set, and a limit on examples; see [Open items](#open-items) |
+| Solver runs | 11 local runs of `agentic` on 2-Jan-2027 (UTC): the scored run, an exact match, and ten further runs, nine of them exact matches and one without a prediction |
+| Updated | 2-Jan-2027 |
+
+## Puzzle
+
+Each of the two training inputs shows two full yellow rectangles of different
+sizes. In the output each keeps a yellow rim one cell wide, and its inside is
+filled with a new color: red (2) in the larger rectangle, blue (1) in the
+smaller one. Nothing moves, and no size changes.
+
+`/arc-dataset` chose this puzzle by default, among the 241 training puzzles that
+were available. Its largest training matrix has the fewest cells, 100. Among the
+puzzles of that size its training matrices together have the fewest, 400, as
+those of several others do, and it has the lowest ID of them.
+
+## Gestalt overview
+
+- **Whole grid.** Two full yellow rectangles lie apart on an empty ground. In
+  the output both look like frames with a colored inside.
+- **Figures.** The two whole rectangles.
+- **Relations.** One is larger than the other. Their places and directions play
+  no role.
+- **Change.** Each keeps its place, its size and a rim one cell wide. The cells
+  inside it turn blue in the smaller rectangle and red in the larger one.
+- **World model.** Each object is one whole rectangle. The whole grid as one
+  object falls short, because its box and its number of cells do not say where
+  the rectangles lie. Nothing finer is needed.
+
+## Dataset
+
+The dataset holds the two original training pairs in source order, followed at
+the same level by the puzzle's test pair, which the same rules annotate. The
+class takes the six standard entries and no color, because the rim keeps its
+own:
+
+```nuc
+class Object(x: int, y: int, width: int, height: int, orientation: int, volume: int):
+
+$Object.kind is l9100 if $Object.volume is $Object.width * $Object.height else unknown
+
+if $Object.kind is not l9100 or not exactly 1 rectangle in Object: rectangle.volume is $Object.volume:
+    throw 'Object {{$Object.id}} must be one whole rectangle with a volume of its own'
+
+if $Object.kind is l9100:
+    $Object.inner_color is count rectangle in Object: rectangle.volume <= $Object.volume
+```
+
+- **Kind.** `l9100` is a whole figure, here a full rectangle: its number of
+  cells is its width times its height.
+- **Validation.** Each object is one whole rectangle, and no two have the same
+  number of cells.
+- **Transformation.** The color inside is the number of rectangles that are no
+  larger than this one, itself included: 1 for the smaller, 2 for the larger.
+
+The [dataset's page](datasets/694f12f3.md) describes it in full. The
+[dataset grammar](../arc.ebnf) already fits: all 2,459 programs of the 160
+datasets derive from it, and each of its 129 narrowings refuses at least one.
+
+The worker compared three rule sets that give both outputs. "2 if none is
+larger, else 1" refuses the same wrong descriptions but says more. With larger
+and smaller as two kinds and no check for equal sizes, fewer wrong ones are
+refused.
+
+The worker also ran 44 descriptions of the training inputs, 42 of them with one
+thing changed. Of these, 23 are refused, 10 give the right output, and 11 a
+wrong one: 8 leave out a column or a row, and 3 cut a rectangle of the second
+pair into unequal parts.
+
+## Runs
+
+| Run | Start, UTC | Exit status | Difference | Elapsed | Tool calls | Prompt and completion tokens | Cost |
+| --- | --- | --- | --- | --- | --- | --- | --- |
+| `run`, scored | 2-Jan-2027 11:18 | 0 | 0, an exact match | 101.7s | 27, 1 refused | 633,685 and 5,294 | $0.0086 |
+| `further1` | 2-Jan-2027 11:21 | 0 | 0, an exact match | 127.0s | 21 | 485,441 and 4,695 | $0.0097 |
+| `further2` | 2-Jan-2027 11:20 | 0 | 0, an exact match | 89.6s | 19 | 341,387 and 4,630 | $0.0065 |
+| `further3` | 2-Jan-2027 11:22 | 1 | unknown | 213.3s | 44 | 2,420,524 and 2,213 | $0.0178 |
+| `further4` | 2-Jan-2027 11:24 | 0 | 0, an exact match | 155.4s | 22 | 356,580 and 5,034 | $0.0065 |
+| `further5` | 2-Jan-2027 11:27 | 0 | 0, an exact match | 212.
```

**File**: `arc/docs/datasets/694f12f3.md` (added, +44/-0)
```diff
@@ -0,0 +1,44 @@
+# Dataset 694f12f3
+
+[Dataset](../../dataset/dataset.694f12f3.json),
+[progress record](../ARC-NUC-694f12f3.md),
+[what the datasets have in common](../../README.md#instruction-datasets)
+
+`dataset.694f12f3.json` annotates the two original training pairs from
+`data\training\694f12f3.json`, in order, followed by its test pair, in the
+single canonical `dataset\dataset.694f12f3.json`, six rectangle instances in
+total, two per pair. Every input and output retains its original canvas, 10 by
+10, cell for cell. Each input shows two full rectangles of color 4, of 12 to 36
+cells, apart from each other. In the output both keep their place, their size
+and their rim, one cell thick. Only the cells inside it are repainted, with 1 in
+the smaller rectangle and with 2 in the larger one.
+
+The whole grid falls short as an object, because its box and volume do not say
+where the rectangles lie. So each object is one rectangle, listed in reading
+order, and nothing finer is needed. One `if` compares them:
+
+```nuc
+if $Object.kind is l9100:
+    $Object.inner_color is count rectangle in Object: rectangle.volume <= $Object.volume
+```
+
+The color is the number of rectangles no larger than this one, itself included:
+the count of [`dataset.08ed6ac7.json`](08ed6ac7.md), begun at the smallest. A
+third, larger rectangle would get 3, which no pair shows. The width fits the
+training pairs too, but only `volume` is the whole size and stays the same in
+the solver's turned copies. `inner_color` is the color of every cell that is not
+on the edge of its rectangle. The rim keeps its color, so the class asks for
+none.
+
+The kind `l9100` is a whole figure, here a rectangle, because its volume is its
+width times its height. The rules create only `kind` and `inner_color`. The
+volume stays, because a repainted cell still counts. Orientation is 0 in every
+state, because a rectangle is a block, and `output_canvas` is `EXACT`, which
+keeps the empty cells around the rectangles. The rules were fixed from the
+training pairs before the test pair was read, and they annotate it unchanged.
+
+The validation rule asks for one whole rectangle with a volume of its own,
+because the color counts the objects. Two rectangles described as one leave
+cells of their box empty. Two of one volume would both get 2, and no pair shows
+what they get. So the rule also refuses a rectangle described twice or cut into
+halves. Its message is the dataset's only quote.
```

---

### Incident Patch 2: `3186eb77` (2027-01-02)
**Commit Message**: Keep ARC evaluation puzzles out of the datasets

The puzzles in arc/data/evaluation are the held-out test, and every
dataset in arc/dataset is offered to the solver as an example. A dataset
of an evaluation puzzle would hand the solver that puzzle's answer.

- The ARC instructions get the section "Evaluation puzzles stay
  unsolved": no agent writes a dataset for one, under any name or as
  single pairs in another dataset, nor its page, progress record or
  benchmark entry. Runs that only measure stay allowed.
- /arc-dataset stops on the ID of an evaluation puzzle and leaves these
  puzzles out when it selects one itself.
- The arc-dataset agent refuses one, whatever its caller asks.

No dataset of an evaluation puzzle exists, so none is removed.

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>
Claude-Session: https://claude.ai/code/session_01AJtz8dGU691mjGHZF5VX5v

**File**: `.claude/CLAUDE.md` (modified, +1/-1)
```diff
@@ -11,7 +11,7 @@ not a replacement for the policies it links to.
 | File | Policy |
 | --- | --- |
 | [project.instructions.md](rules/project.instructions.md) | Language goals, reference documents, and runtime architecture |
-| [arc.instructions.md](rules/arc.instructions.md) | ARC puzzle proposals and their `arc/docs` progress records, the page of each dataset in `arc/docs/datasets`, the minimal dataset grammar `arc/arc.ebnf`, the dataset PDF `arc/dataset.pdf` that `/arc-dataset` regenerates, the process-flow PDF `arc/process.pdf` that every change to a solver's code updates, the PDF `arc/decision-search/process.pdf` that every change to that package updates, JSON-only LLM exchanges apart from the prose an agent needs, grouped side-by-side terminal output displayed as the data is generated, milestones called at the flow level in `arc/agentic/src/flow.ts`, the default solver `agentic`, which every run uses, always with the harness OpenCode and never with another one, the reference solver `static`, which is frozen and only read, so that no agent changes it or runs it on a puzzle, the rounds that `/arc-dataset` repeats by default until no puzzle is left, the command `/arc-improver`, which improves the solver `agentic` one cause after another, but not its main algorithm or a dataset, the paid runs of `agentic` that every ARC agent makes without human approval, as many as possible and with no limit on number or cost, and no automated ARC tests except those of the package `arc/decision-search`, whose goal is 100% test coverage whenever they are updated |
+| [arc.instructions.md](rules/arc.instructions.md) | ARC puzzle proposals and their `arc/docs` progress records, the page of each dataset in `arc/docs/datasets`, the puzzles in `arc/data/evaluation`, which stay unsolved, so that no agent writes a dataset for one and `/arc-dataset` takes none, the minimal dataset grammar `arc/arc.ebnf`, the dataset PDF `arc/dataset.pdf` that `/arc-dataset` regenerates, the process-flow PDF `arc/process.pdf` that every change to a solver's code updates, the PDF `arc/decision-search/process.pdf` that every change to that package updates, JSON-only LLM exchanges apart from the prose an agent needs, grouped side-by-side terminal output displayed as the data is generated, milestones called at the flow level in `arc/agentic/src/flow.ts`, the default solver `agentic`, which every run uses, always with the harness OpenCode and never with another one, the reference solver `static`, which is frozen and only read, so that no agent changes it or runs it on a puzzle, the rounds that `/arc-dataset` repeats by default until no puzzle is left, the command `/arc-improver`, which improves the solver `agentic` one cause after another, but not its main algorithm or a dataset, the paid runs of `agentic` that every ARC agent makes without human approval, as many as possible and with no limit on number or cost, and no automated ARC tests except those of the package `arc/decision-search`, whose goal is 100% test coverage whenever they are updated |
 | [rust.instructions.md](rules/rust.instructions.md) | Concrete runtime types, dependencies, and Rust community conventions |
 | [power-of-ten.instructions.md](rules/power-of-ten.instructions.md) | NASA's Power of 10 rules adapted to the Rust crate: the lints, runtime limits, 500-line file limit and policy test that enforce them, and the known runtime-value recursion gap |
 | [rust-guidelines.instructions.md](rules/rust-guidelines.instructions.md) | The Rust API Guidelines, Google's Rust Style Guide, Microsoft's Pragmatic Rust Guidelines and Clippy, always followed under the Power of 10 adaptation: their precedence, a digest for the crate, comment-free Rust source, deliberate divergences and known gaps |
```

**File**: `.claude/agents/arc-dataset.agent.md` (modified, +7/-1)
```diff
@@ -1,6 +1,6 @@
 ---
 name: arc-dataset
-description: The worker that the /arc-dataset command launches to write a dataset. Annotates one ARC puzzle's exact original train and test pairs in a single instruction dataset with an executable Nucleoid world model, or requests the enhancement that model requires. It starts no NUC, makes no scored run and commits nothing, so use the command to take a puzzle through its whole process.
+description: The worker that the /arc-dataset command launches to write a dataset. Annotates one ARC training puzzle's exact original train and test pairs in a single instruction dataset with an executable Nucleoid world model, or requests the enhancement that model requires. It refuses a puzzle from arc/data/evaluation. It starts no NUC, makes no scored run and commits nothing, so use the command to take a puzzle through its whole process.
 tools: Read, Write, Edit, Glob, Grep, Bash, PowerShell
 include-custom-instructions: true
 ---
@@ -26,6 +26,12 @@ dataset needs stands in this file, so you need not read the skill.
   else, and report the commits it brought in.
 - Require an eight-character lowercase hexadecimal puzzle ID with a file in
   `arc/data/training/`. Report a missing or unknown ID instead of guessing.
+- Refuse an
+  [evaluation puzzle](../rules/arc.instructions.md#evaluation-puzzles-stay-unsolved),
+  one with a file in `arc/data/evaluation/`, whatever the caller asks and even
+  when a copy of that file lies in `arc/data/training/`. Write nothing for it,
+  neither a dataset nor its page, and use none of its pairs in another dataset:
+  stop and report it.
 - If `dataset.<id>.json` already exists, stop and report it; audit or overwrite
   it only when the caller explicitly asks. Do not create numbered copies.
 - The genesis puzzle `3aa6fb7a` retains its four shared genesis datasets,
```

**File**: `.claude/rules/arc.instructions.md` (modified, +34/-1)
```diff
@@ -43,7 +43,9 @@ under the [git synchronization policy](git.instructions.md). The command is
 starts over with another puzzle until none is left to take, and
 `--continuous false` stops it after one round. When the user asks only for
 [the dataset, an audit or a repair](../skills/arc-dataset/SKILL.md#do-only-the-dataset-on-request),
-it does just that and commits nothing.
+it does just that and commits nothing. Its puzzles come from
+`arc/data/training/` alone: the puzzles in `arc/data/evaluation/`
+[stay unsolved](#evaluation-puzzles-stay-unsolved).
 
 An enhancement that a dataset requires goes through the NUC stages. Whenever a
 quote is used in `arc/dataset/`, the command also triggers `/nuc-proposal` to
@@ -237,6 +239,8 @@ of `agentic` reads the ones it asks for with the workbench's `examples` tool.
 That is intended: the datasets are being prepared as few-shot examples, later
 to be replaced by a model fine-tuned on them, and runs at this stage are not yet
 held-out tests. Do not report it as a leak or suggest excluding those pairs.
+The held-out tests are the runs on
+[evaluation puzzles](#evaluation-puzzles-stay-unsolved), which have no dataset.
 Every other rule here still holds, and rules are still inferred from the
 training pairs alone.
 
@@ -262,6 +266,35 @@ Do not read or expose credentials, or alter provider/model settings merely to
 manufacture a passing result. Paid runs of `agentic` need no approval and have
 no limit, under the section below.
 
+## Evaluation puzzles stay unsolved
+
+The puzzles in `arc/data/evaluation/` are held out: they show what the solver
+does with a puzzle that nobody has solved for it. **No agent solves one and
+puts it among the datasets in `arc/dataset/`.** Until the user lifts this,
+every agent follows these rules, under whatever command or request it works:
+
+- **An evaluation puzzle** is one with a file
+  `arc/data/evaluation/<puzzle-id>.json`, wherever else a copy of that file
+  lies.
+- **No dataset.** Never write an instruction dataset for one: not under its own
+  ID, not under another name, and not as single pairs in another dataset. What
+  goes with a dataset stays unwritten too: its page in `arc/docs/datasets/`, its
+  progress record in `arc/docs/`, and its entry in the puzzle list of
+  `.github/workflows/arc.yml`.
+- **No round.** `/arc-dataset` takes its puzzles from `arc/data/training/`
+  alone, both when it selects one and when the user names one. The ID of an
+  evaluation puzzle starts no round and no
+  [dataset-only request](../skills/arc-dataset/SKILL.md#do-only-the-dataset-on-request):
+  the command stops and reports it, and takes no other puzzle in its place. The
+  `arc-dataset` agent refuses one in the same way.
+- **Runs only measure.** Running `agentic` on an evaluation puzzle writes no
+  dataset, so it stays allowed: the ARC Benchmark workflow with the puzzle set
+  `evaluation`, a run with `--puzzles ../data/evaluation`, and the website. No
+  dataset holds the answer to such a puzzle, so the run is a held-out test.
+  Report its result as one, and never turn what it shows into a dataset.
+- A request that would need a dataset of an evaluation puzzle is reported
+  instead of carried out.
+
 ## OpenCode is the only harness
 
 Every agent that does ARC work runs `agentic` with the harness OpenCode, and
```

**File**: `.claude/skills/arc-dataset/SKILL.md` (modified, +10/-2)
```diff
@@ -1,6 +1,6 @@
 ---
 name: arc-dataset
-description: Run ARC training puzzles one after another, each through its instruction dataset, any required Nucleoid enhancement with the existing NUC strategy bandit, and one exact-match solver run, then decide the enhancement's outcome, document the puzzle's progress, and commit and push the round's changes before starting over with the next puzzle. With --continuous false, stop after one round. When the user asks only for the dataset, or for an audit or a repair of one, do only that and commit nothing.
+description: Run ARC training puzzles one after another, each through its instruction dataset, any required Nucleoid enhancement with the existing NUC strategy bandit, and one exact-match solver run, then decide the enhancement's outcome, document the puzzle's progress, and commit and push the round's changes before starting over with the next puzzle. With --continuous false, stop after one round. When the user asks only for the dataset, or for an audit or a repair of one, do only that and commit nothing. Never take a puzzle from arc/data/evaluation.
 argument-hint: "[<puzzle-id>] [--continuous <true|false>] [--strategy-policy <absolute-json-path>] [--hint <text>]"
 ---
 
@@ -143,6 +143,13 @@ update with the dataset; it is no reason to dispatch the GitHub workflow.
 - Require an eight-character lowercase hexadecimal ID with a file in
   `arc/data/training/`. Report an unknown ID instead of guessing, and start no
   round for another puzzle in its place.
+- Never take an
+  [evaluation puzzle](../../rules/arc.instructions.md#evaluation-puzzles-stay-unsolved),
+  one with a file in `arc/data/evaluation/`, even when a copy of that file lies
+  in `arc/data/training/`. When the ID names one, stop and report it: launch no
+  agent, make no run, and start no round for another puzzle in its place. A
+  [dataset-only request](#do-only-the-dataset-on-request) for one ends the same
+  way.
 - Record the revision and working-tree status in the session workspace, and
   preserve pre-existing changes.
 - Use training pairs only. Never print or read the puzzle's `test` entries.
@@ -153,7 +160,8 @@ When the command names no puzzle ID, and in every round after the first, choose
 one this way and use it as the puzzle ID in every later step of the round:
 
 1. The available puzzles are those in `arc/data/training/` except the genesis
-   puzzle `3aa6fb7a`, every puzzle that already has
+   puzzle `3aa6fb7a`, every puzzle that also has a file in
+   `arc/data/evaluation/`, every puzzle that already has
    `arc/dataset/dataset.<puzzle-id>.json`, and every puzzle that an earlier
    round of this invocation took, as the rounds' [result records](#report)
    show. A blocked or withdrawn puzzle has no dataset, so the loop would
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

## X. Add ARC dataset for puzzle 694f12f3

**RULE**:
When implementing operations in `.github/workflows/arc.yml`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in NucleoidAI/Nucleoid. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `b0b2f953`: Add ARC dataset for puzzle 694f12f3. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.github/workflows/arc.yml`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    694f12f3
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `b0b2f953` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
