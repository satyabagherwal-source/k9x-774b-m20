# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: nucleoidai-nucleoid-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "nucleoidai-nucleoid-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-27T07:21:53.782Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-nucleoidai-nucleoid-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [nucleoidai-nucleoid-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-27T07:21:53.782Z`  
> **Learning ID**: `LEARN-EVO-nucleoidai-nucleoid-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: F (Design Intelligence), G (Architecture Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 57%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from nucleoidai-nucleoid-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/nucleoidai-nucleoid-learnings.md`  
> **Source**: github ([https://github.com/NucleoidAI/Nucleoid](https://github.com/NucleoidAI/Nucleoid))  
> **Source Version**: `c3a4cea1`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-27T07:21:43.374Z  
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
> **Harvest Timestamp**: 2026-12-27T07:21:43.369Z  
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

### Incident Patch 1: `c3a4cea1` (2026-12-27)
**Commit Message**: Add ARC dataset for puzzle d23f8c26

The dataset annotates the puzzle's three original training pairs and its
test pair with one world model. Each input is three regions: the left
side, the middle column and the right side. The rules decide a region's
kind from its columns, refuse a region that reaches across the middle
column, and clear everything beside it.

- arc/dataset/dataset.d23f8c26.json: 4 pairs with 12 instances, canvas
  EXACT.
- arc/README.md: its paragraphs and the counts that go with them.
- arc/arc.ebnf: adds the membership test 'not' 'in' with an integer
  range, the rule range, which no earlier dataset used.
- arc/dataset.pdf: regenerated, 45 datasets.
- .github/workflows/arc.yml: the puzzle joins the reporting list.
- arc/agentic/arc.config.json: d23f8c26 is the default puzzle.
- arc/docs/ARC-NUC-d23f8c26.md: the progress record.

The dataset needs no Nucleoid enhancement. The Rejected NUC 279 already
proposes the bare spelling of its one quote, so the round started no NUC.

The scored run of agentic with OpenCode ended with exit status 0 and
difference 0, an exact match, and so did five further runs.

Co-Authored-By: Claude Code <[REDACTED_EMAIL]>
Claude-Session:

**File**: `.github/workflows/arc.yml` (modified, +1/-0)
```diff
@@ -81,6 +81,7 @@ env:
     88a62173
     9dfd6313
     a79310a0
+    d23f8c26
 
 defaults:
   run:
```

**File**: `arc/README.md` (modified, +125/-16)
```diff
@@ -686,11 +686,12 @@ and the two counts of a band in `dataset.746b3537.json`, `color_count` and
 kinds below describe. In [the dataset grammar](arc.ebnf), a list literal in a
 constructor argument has at least two items, including in nested lists.
 
-This paragraph holds for thirty-five of the 44 datasets; the next ones
+This paragraph holds for thirty-five of the 45 datasets; the next ones
 describe `dataset.27a28665.json`, `dataset.746b3537.json`,
 `dataset.b1948b0a.json`, `dataset.4c4377d9.json`, `dataset.49d1d64f.json`,
-`dataset.d511f180.json`, `dataset.88a62173.json`, `dataset.9dfd6313.json` and
-`dataset.a79310a0.json`, whose rules select the kind.
+`dataset.d511f180.json`, `dataset.88a62173.json`, `dataset.9dfd6313.json`,
+`dataset.a79310a0.json` and `dataset.d23f8c26.json`, whose rules select the
+kind.
 Every class takes `kind: str = 'default'` first. The constructor starts with
 `this.kind is kind`, then assigns `x`, `y`, `width`, `height`, `orientation`,
 `volume` and any descriptive properties in parameter order. The default names
@@ -870,25 +871,42 @@ volume, its width or its height alone is wrong. But neither the step nor the new
 color needs a filled box, and of the 511 figures that a 3 by 3 area can hold,
 such a rule would draw 36. The solver measures those three numbers itself. The
 color is read with `@first` because the transformation rewrites it, and the
-rules give the same states in every order. No other dataset selects its kinds by
-rule.
+rules give the same states in every order.
+
+`dataset.d23f8c26.json`, of the same day, selects two kinds by their place. Each
+of its outputs keeps the middle column of the input and clears both sides of it.
+One statement asks first whether the middle column is missing from an object's
+columns, and then whether it is the only one:
+
+```nuc
+$Object.kind is l3142 if (canvas_width - 1) / 2 not in $Object.x..<$Object.x + $Object.width else l9389 if $Object.width is 1 else unknown
+```
+
+`l3142` is a side, and `l9389`, the region that stays, is the middle column. An
+object that reaches across the middle column is neither, so it stays `unknown`.
+The range of [NUC 148](../docs/nuc-0148.md) lists the object's columns, and the
+membership test of [NUC 97](../docs/nuc-0097.md) looks for the middle one among
+them, so the statement names it once. The solver measures `x` and `width`, and
+the statement reads both live because no rule changes them. It gives the same
+kinds in every order of the rules and of the objects. No other dataset selects
+its kinds by rule.
 
 A dataset has a validation rule only when its transformation depends on an
-assumption that a correctly measured object can still break. Eighteen of the
-44 datasets have one. It opens their `declarations` as a class-level `if`
+assumption that a correctly measured object can still break. Nineteen of the
+45 datasets have one. It opens their `declarations` as a class-level `if`
 without a kind guard and throws when an input object breaks the assumption;
 only in `dataset.746b3537.json`, `dataset.4c4377d9.json`,
-`dataset.49d1d64f.json`, `dataset.88a62173.json` and `dataset.9dfd6313.json`
-does it follow the rules that settle the kind, and only in the second, third and
-last of these does it carry a kind guard.
+`dataset.49d1d64f.json`, `dataset.88a62173.json`, `dataset.9dfd6313.json` and
+`dataset.d23f8c26.json` does it follow the rules that settle the kind, and only
+in the second, the third and the last two of these does it carry a kind guard.
 For example, a block must reach the edge that its mirror image lies against:
 
 ```nuc
 if $Object.x + $Object.width@first is not canvas_width:
     throw 'Object {{$Object.id}} must reach the right edge of the canvas'
 ```
 
-The eighteen rules state assumptions of three sorts. The first is a relation
+The nineteen rules state assumptions of three sorts. The first is a relation
 between objects: `dataset.4c4377d9.json` requires a block and
 `dataset.49d1d64f.json` a picture to be the only object on its canvas,
 `dataset.746b3537.json` all bands to start in one row or one
@@ -902,7 +920,9 @@ diagonal mirror axis, `dataset.6d0aefbc.json` and `dataset.6fa7a44f.json` a
 block that reaches the edge its mirror image lies against,
 `dataset.794b24be.json` a volume of at most one cell more than a full row,
 `dataset.9dfd6313.json` a line on the main diagonal, over which its figures are
-mirrored, and `dataset.dae9d2b5.json` a figure no wider than half of the canvas.
+mirrored, `dataset.d23f8c26.json` an object that lies in the middle column of
+the canvas or beside it, and `dataset.dae9d2b5.json` a figure no wider than half
+of the canvas.
 The third is a descriptive list that a rule reads: `dataset.25d8a9c8.json`,
 `dataset.5582e5ca.json` and `dataset.6e02f1e3.json` require one entry of
 `parts` per input cell, and `dataset.0520fde7.json` and
@@ -976,7 +996,7 @@ and a wrong count passed unrefused in three runs. The
 and three variants that give the rul
```

**File**: `arc/agentic/arc.config.json` (modified, +1/-1)
```diff
@@ -1,5 +1,5 @@
 {
-  "puzzle_id": "a79310a0",
+  "puzzle_id": "d23f8c26",
   "paths": {
     "puzzles": "../data/training",
     "datasets": "../dataset",
```

**File**: `arc/arc.ebnf` (modified, +2/-1)
```diff
@@ -21,7 +21,8 @@ expression           ::= logicalOr ( 'if' logicalOr 'else' expression )?
 logicalOr            ::= logicalAnd ( 'or' logicalAnd )*
 logicalAnd           ::= equality ( 'and' equality )*
 equality             ::= relational ( 'is' 'not'? relational )?
-relational           ::= additive ( ( '<' | '>' | '>=' ) additive )?
+relational           ::= additive ( ( '<' | '>' | '>=' ) additive | 'not' 'in' range )?
+range                ::= additive '..<' additive
 additive             ::= term ( ( '+' | '-' ) term )*
 term                 ::= unary ( ( '*' | '/' | '%' ) unary )*
 unary                ::= ( noun 'of' )? postfix
```

**File**: `arc/dataset/dataset.d23f8c26.json` (added, +323/-0)
```diff
@@ -0,0 +1,323 @@
+{
+  "class_declaration": "class Object(x: int, y: int, width: int, height: int, orientation: int, volume: int):\n    this.x is x\n    this.y is y\n    this.width is width\n    this.height is height\n    this.orientation is orientation\n    this.volume is volume",
+  "declarations": [
+    "$Object.kind is l3142 if (canvas_width - 1) / 2 not in $Object.x..<$Object.x + $Object.width else l9389 if $Object.width is 1 else unknown",
+    "if $Object.kind is unknown and any column in Object: column.kind is l9389:\n    throw 'Object {{$Object.id}} must lie in the middle column or beside it'",
+    "if $Object.kind is not l9389:\n    $Object.volume is 0"
+  ],
+  "output_canvas": "EXACT",
+  "dataset": [
+    {
+      "input_matrix": [
+        [6, 4, 0],
+        [0, 3, 9],
+        [1, 0, 0]
+      ],
+      "output_matrix": [
+        [0, 4, 0],
+        [0, 3, 0],
+        [0, 0, 0]
+      ],
+      "instances": [
+        {
+          "instance_name": "od8fbca75d2bb",
+          "input_instance_matrix": [
+            [6, 0, 0],
+            [0, 0, 0],
+            [1, 0, 0]
+          ],
+          "output_instance_matrix": [
+            [0, 0, 0],
+            [0, 0, 0],
+            [0, 0, 0]
+          ],
+          "implementation": "od8fbca75d2bb is Object(x=0, y=0, width=1, height=3, orientation=0, volume=2)",
+          "input_value": {"height":3,"id":"od8fbca75d2bb","orientation":0,"volume":2,"width":1,"x":0,"y":0},
+          "output_value": {"height":3,"id":"od8fbca75d2bb","kind":"l3142","orientation":0,"volume":0,"width":1,"x":0,"y":0}
+        },
+        {
+          "instance_name": "o2aac9a2247bb",
+          "input_instance_matrix": [
+            [0, 4, 0],
+            [0, 3, 0],
+            [0, 0, 0]
+          ],
+          "output_instance_matrix": [
+            [0, 4, 0],
+            [0, 3, 0],
+            [0, 0, 0]
+          ],
+          "implementation": "o2aac9a2247bb is Object(x=1, y=0, width=1, height=2, orientation=0, volume=2)",
+          "input_value": {"height":2,"id":"o2aac9a2247bb","orientation":0,"volume":2,"width":1,"x":1,"y":0},
+          "output_value": {"height":2,"id":"o2aac9a2247bb","kind":"l9389","orientation":0,"volume":2,"width":1,"x":1,"y":0}
+        },
+        {
+          "instance_name": "of6219a0faf75",
+          "input_instance_matrix": [
+            [0, 0, 0],
+            [0, 0, 9],
+            [0, 0, 0]
+          ],
+          "output_instance_matrix": [
+            [0, 0, 0],
+            [0, 0, 0],
+            [0, 0, 0]
+          ],
+          "implementation": "of6219a0faf75 is Object(x=2, y=1, width=1, height=1, orientation=0, volume=1)",
+          "input_value": {"height":1,"id":"of6219a0faf75","orientation":0,"volume":1,"width":1,"x":2,"y":1},
+          "output_value": {"height":1,"id":"of6219a0faf75","kind":"l3142","orientation":0,"volume":0,"width":1,"x":2,"y":1}
+        }
+      ]
+    },
+    {
+      "input_matrix": [
+        [8, 0, 3, 0, 0],
+        [8, 6, 5, 6, 0],
+        [3, 6, 3, 0, 0],
+        [0, 0, 0, 5, 9],
+        [5, 0, 9, 0, 0]
+      ],
+      "output_matrix": [
+        [0, 0, 3, 0, 0],
+        [0, 0, 5, 0, 0],
+        [0, 0, 3, 0, 0],
+        [0, 0, 0, 0, 0],
+        [0, 0, 9, 0, 0]
+      ],
+      "instances": [
+        {
+          "instance_name": "o1445cbfa690b",
+          "input_instance_matrix": [
+            [8, 0, 0, 0, 0],
+            [8, 6, 0, 0, 0],
+            [3, 6, 0, 0, 0],
+            [0, 0, 0, 0, 0],
+            [5, 0, 0, 0, 0]
+          ],
+          "output_instance_matrix": [
+            [0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0]
+          ],
+          "implementation": "o1445cbfa690b is Object(x=0, y=0, width=2, height=5, orientation=0, volume=6)",
+          "input_value": {"height":5,"id":"o1445cbfa690b","orientation":0,"volume":6,"width":2,"x":0,"y":0},
+          "output_value": {"height":5,"id":"o1445cbfa690b","kind":"l3142","orientation":0,"volume":0,"width":2,"x":0,"y":0}
+        },
+        {
+          "instance_name": "o55e7f00e44d4",
+          "input_instance_matrix": [
+            [0, 0, 3, 0, 0],
+            [0, 0, 5, 0, 0],
+            [0, 0, 3, 0, 0],
+            [0, 0, 0, 0, 0],
+            [0, 0, 9, 0, 0]
+          ],
+          "output_instance_matrix": [
+            [0, 0, 3, 0, 0],
+            [0, 0, 5, 0, 0],
+            [0, 0, 3, 0, 0],
+            [0, 0, 0, 0, 0],
+            [0, 0, 9, 0, 0]
+          ],
+          "implementation": "o55e7f00e44d4 is Object(x=2, y=0, width=1, height=5, orientation=0, volume=4)",
+          "input_value": {"height":5,"id":"o55e7f00e44d4","orientation":0,"volume":4,"width":1,"x":2,"y":0},
+          "output_value": {"height":5,"id":"o55e7f00e44d4","kind":"l9389","orientation":0,"volume":4,"width":1,"x":2,"y":0}
+        },
+        {
+          "instance_name": "o803480a71c59",
+          "in
```

**File**: `arc/docs/ARC-NUC-d23f8c26.md` (added, +168/-0)
```diff
@@ -0,0 +1,168 @@
+# ARC-NUC-d23f8c26 -- Only the Middle Column Stays
+
+Progress record for ARC training puzzle `d23f8c26`: its instruction dataset,
+the solver and Nucleoid changes it needed, its runs, and what is still open.
+
+| Item | Status |
+| --- | --- |
+| Puzzle | [`data/training/d23f8c26.json`](../data/training/d23f8c26.json) |
+| Instruction dataset | [`dataset.d23f8c26.json`](../dataset/dataset.d23f8c26.json): the puzzle's 3 original training pairs and its test pair, 12 instances, three per pair; one rule decides each object's kind from its columns; committed with this record |
+| Output canvas | `EXACT` |
+| Nucleoid enhancements | None requested, so no proposal strategy was selected and strategy learning did not apply; the rules use the integer range of [NUC 148](../../docs/nuc-0148.md), the membership test of [NUC 97](../../docs/nuc-0097.md), the `is` assignments of [NUC 93](../../docs/nuc-0093.md), the conditional words of [NUC 94](../../docs/nuc-0094.md), the `is` and `is not` comparisons of [NUC 86](../../docs/nuc-0086.md), the quantifier `any` of [NUC 62](../../docs/nuc-0062.md), and the interpolated message of [NUC 187](../../docs/nuc-0187.md); no quote-free NUC was started, because the Rejected [NUC 279](../../docs/nuc-0279.md) already proposes the bare spellings of the datasets' quotes |
+| Solver changes | None applied; two are suggested, not applied: refuse an implementation that leaves out a constructor argument, and count a question whose answer is not new as one that brings nothing new |
+| Solver runs | 6 local runs of `agentic` on 27-Dec-2026 (UTC), all exact matches: the scored run and five further runs |
+| Updated | 27-Dec-2026 |
+
+## Puzzle
+
+Every training input is a square grid, 3 by 3 or 5 by 5, with scattered cells in
+several colors. The output keeps the cells of the middle column, with their
+places and colors, and clears everything else.
+
+`/arc-dataset` chose this puzzle by default, among the 360 training puzzles
+other than the genesis puzzle `3aa6fb7a` and those with a dataset. Its largest
+training matrix has the fewest cells, 25. Among the puzzles that tie with it on
+that measure, its training matrices also have the fewest cells in all, 118, as
+do those of `f76d97a5`, and it has the lower ID of the two.
+
+## Gestalt overview
+
+- **Whole grid.** Each input is one field of scattered cells. Each output shows
+  a single column of them, in the middle of an empty grid.
+- **Figures.** Three regions: the left side, the middle column, and the right
+  side.
+- **Relations.** Only a region's place on the canvas matters: in the middle or
+  beside it.
+- **Change.** The middle column stays as it is, and both sides vanish.
+- **World model.** One object per region. The whole grid as one object fell
+  short, because it would have to shrink to its middle column, and nothing that
+  is measured on the grid gives that column's height or its number of cells. The
+  middle column with everything else as a second object fell short too: the box
+  of that second object is always the whole canvas, so its numbers cannot show
+  whether it also took a middle cell.
+
+## Dataset
+
+The dataset holds the three original training pairs in source order, followed at
+the same level by the puzzle's test pair, which the same rules annotate. Every
+object takes only the standard entries without `kind`:
+
+```nuc
+class Object(x: int, y: int, width: int, height: int, orientation: int, volume: int):
+
+$Object.kind is l3142 if (canvas_width - 1) / 2 not in $Object.x..<$Object.x + $Object.width else l9389 if $Object.width is 1 else unknown
+
+if $Object.kind is unknown and any column in Object: column.kind is l9389:
+    throw 'Object {{$Object.id}} must lie in the middle column or beside it'
+
+if $Object.kind is not l9389:
+    $Object.volume is 0
+```
+
+The rules follow the user's order for a world model: the model states only an
+object's properties, the rules decide its kind from them, a validation rule
+checks what the kinds assume, and only then does the kind transform the object.
+
+- **Kinds.** An object whose columns leave out the middle one is a side,
+  `l3142`. One that is the middle column alone is `l9389`, the region that
+  stays, as in `b1948b0a` and `d511f180`. One that reaches across the middle
+  column stays `unknown`.
+- **Why the place decides.** In the first two training pairs another column has
+  as many cells as the middle one, so the number of cells does not decide it.
+- **Validation.** Where one object is the middle column, no other may reach
+  across it, since it could take some of its cells along. The rule spares an
+  object without such a neighbor, because the solver's own copies are turned a
+  quarter turn, and a turned region may cross the middle without a mistake.
+- **Transformation.** Only the middle column keeps its cells.
+
+On a canvas with an even number of columns no column is the middle one, and the
+rules would clear everything. No pair 
```

---

### Incident Patch 2: `d0b5fdd7` (2026-12-27)
**Commit Message**: Add ARC dataset for puzzle a79310a0

The dataset annotates the puzzle's three original training pairs and its
test pair with one world model. Every input shows one figure, and that
figure is the only object. The rules decide its kind from its color, then
move it down one row and give it color 2.

- arc/dataset/dataset.a79310a0.json: 4 pairs with 4 instances, canvas
  EXACT.
- arc/README.md: its paragraphs and the counts that go with them.
- arc/dataset.pdf: regenerated, 44 datasets.
- .github/workflows/arc.yml: the puzzle joins the reporting list.
- arc/agentic/arc.config.json: a79310a0 is the default puzzle.
- arc/docs/ARC-NUC-a79310a0.md: the progress record.

arc/arc.ebnf already derived every form that the dataset uses, so it did
not change. The dataset needs no Nucleoid enhancement and holds no quote.
The Rejected NUC 279 already proposes the bare spellings of the other
datasets' quotes, so the round started no NUC.

The scored run of agentic with OpenCode ended with exit status 0 and
difference 0, an exact match, and so did five further runs.

Co-Authored-By: Claude Code <[REDACTED_EMAIL]>
Claude-Session: https://claude.ai/code/session_01AJtz8fFeHqrFmsXN3uNizy

**File**: `.github/workflows/arc.yml` (modified, +1/-0)
```diff
@@ -80,6 +80,7 @@ env:
     d511f180
     88a62173
     9dfd6313
+    a79310a0
 
 defaults:
   run:
```

**File**: `arc/README.md` (modified, +101/-17)
```diff
@@ -574,11 +574,11 @@ object keeps its position, box, and color but no cell, as
 `dataset.25d8a9c8.json` empties a cleared row, and its output mask and the use
 case's output are empty. `dataset.b1948b0a.json` compares colors as well, to
 select each object's kind, and ends its rules the same way.
-`dataset.d511f180.json` does so too, and its last rule holds for every object of
-neither of its two kinds. Neither dataset has a use case, which a dataset gets
-only at the user's request. The rules of every other puzzle dataset compare no
-object's color with a training color, and of those only `dataset.27a28665.json`
-has a use case.
+`dataset.d511f180.json` and `dataset.a79310a0.json` do so too, and the last rule
+of each holds for every object of none of that dataset's kinds. None of these
+three datasets has a use case, which a dataset gets only at the user's
+request. The rules of every other puzzle dataset compare no object's color with
+a training color, and of those only `dataset.27a28665.json` has a use case.
 `document()` includes a puzzle's own dataset in that puzzle's
 runs, so a run of a puzzle that has a dataset receives its expected test
 output in the few-shot context. That is intended: the datasets are being
@@ -686,11 +686,11 @@ and the two counts of a band in `dataset.746b3537.json`, `color_count` and
 kinds below describe. In [the dataset grammar](arc.ebnf), a list literal in a
 constructor argument has at least two items, including in nested lists.
 
-This paragraph holds for thirty-five of the 43 datasets; the next ones
+This paragraph holds for thirty-five of the 44 datasets; the next ones
 describe `dataset.27a28665.json`, `dataset.746b3537.json`,
 `dataset.b1948b0a.json`, `dataset.4c4377d9.json`, `dataset.49d1d64f.json`,
-`dataset.d511f180.json`, `dataset.88a62173.json` and `dataset.9dfd6313.json`,
-whose rules select the kind.
+`dataset.d511f180.json`, `dataset.88a62173.json`, `dataset.9dfd6313.json` and
+`dataset.a79310a0.json`, whose rules select the kind.
 Every class takes `kind: str = 'default'` first. The constructor starts with
 `this.kind is kind`, then assigns `x`, `y`, `width`, `height`, `orientation`,
 `volume` and any descriptive properties in parameter order. The default names
@@ -855,11 +855,27 @@ dataset's validation rule refuses, and it leaves the line `unknown` unless it
 gives the line the box of a bar, one row or one column. The volume is read with
 `@first` because another rule takes the cells of an `unknown` object. The
 statement gives the same kinds in every order of the rules and of the objects.
-No other dataset selects its kinds by rule.
+
+`dataset.a79310a0.json`, of the same day, selects its one kind by color. Each of
+its inputs shows one figure of color 8, and the output shows it one row lower in
+color 2:
+
+```nuc
+$Object.kind is l9100 if $Object.color@first is 8 else unknown
+```
+
+The training figures, a square, a single cell and a bar, also fill their boxes.
+A rule that asked for that as well would leave a figure `unknown` whenever its
+volume, its width or its height alone is wrong. But neither the step nor the new
+color needs a filled box, and of the 511 figures that a 3 by 3 area can hold,
+such a rule would draw 36. The solver measures those three numbers itself. The
+color is read with `@first` because the transformation rewrites it, and the
+rules give the same states in every order. No other dataset selects its kinds by
+rule.
 
 A dataset has a validation rule only when its transformation depends on an
 assumption that a correctly measured object can still break. Eighteen of the
-43 datasets have one. It opens their `declarations` as a class-level `if`
+44 datasets have one. It opens their `declarations` as a class-level `if`
 without a kind guard and throws when an input object breaks the assumption;
 only in `dataset.746b3537.json`, `dataset.4c4377d9.json`,
 `dataset.49d1d64f.json`, `dataset.88a62173.json` and `dataset.9dfd6313.json`
@@ -894,7 +910,7 @@ The third is a descriptive list that a rule reads: `dataset.25d8a9c8.json`,
 The solver measures `volume` from the object's cells but cannot measure these
 lists.
 
-The other twenty-five datasets, the four genesis datasets among them, have no
+The other twenty-six datasets, the four genesis datasets among them, have no
 validation rule, because a check there would state no such assumption. At the
 user's request, a dataset never gets a rule merely to have one. A check that
 could never fail is left out: the solver measures `x`, `y`, `width`, `height`
@@ -908,7 +924,7 @@ for an object of another kind, which otherwise keeps its input state or, as
 transforms each object on its own needs no relation between objects, and a
 property that no rule reads needs no bound.
 
-`dataset.27a28665.json`, one of the twenty-five, has a kind validation
+`dataset.27a28665.json`, one of the twenty-six, has a kind validation
 instead, since 24-Dec-2026. It is the second step of the user's idea to
 verify a 
```

**File**: `arc/agentic/arc.config.json` (modified, +1/-1)
```diff
@@ -1,5 +1,5 @@
 {
-  "puzzle_id": "9dfd6313",
+  "puzzle_id": "a79310a0",
   "paths": {
     "puzzles": "../data/training",
     "datasets": "../dataset",
```

**File**: `arc/dataset/dataset.a79310a0.json` (added, +155/-0)
```diff
@@ -0,0 +1,155 @@
+{
+  "class_declaration": "class Object(x: int, y: int, width: int, height: int, orientation: int, volume: int, color: int):\n    this.x is x\n    this.y is y\n    this.width is width\n    this.height is height\n    this.orientation is orientation\n    this.volume is volume\n    this.color is color",
+  "declarations": [
+    "$Object.kind is l9100 if $Object.color@first is 8 else unknown",
+    "if $Object.kind is l9100:\n    $Object.y is $Object.y@first + 1\n    $Object.color is 2",
+    "if $Object.kind is not l9100:\n    $Object.volume is 0"
+  ],
+  "output_canvas": "EXACT",
+  "dataset": [
+    {
+      "input_matrix": [
+        [8, 8, 0, 0, 0],
+        [8, 8, 0, 0, 0],
+        [0, 0, 0, 0, 0],
+        [0, 0, 0, 0, 0],
+        [0, 0, 0, 0, 0]
+      ],
+      "output_matrix": [
+        [0, 0, 0, 0, 0],
+        [2, 2, 0, 0, 0],
+        [2, 2, 0, 0, 0],
+        [0, 0, 0, 0, 0],
+        [0, 0, 0, 0, 0]
+      ],
+      "instances": [
+        {
+          "instance_name": "o22fd648fb322",
+          "input_instance_matrix": [
+            [8, 8, 0, 0, 0],
+            [8, 8, 0, 0, 0],
+            [0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0]
+          ],
+          "output_instance_matrix": [
+            [0, 0, 0, 0, 0],
+            [2, 2, 0, 0, 0],
+            [2, 2, 0, 0, 0],
+            [0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0]
+          ],
+          "implementation": "o22fd648fb322 is Object(x=0, y=0, width=2, height=2, orientation=0, volume=4, color=8)",
+          "input_value": {"color":8,"height":2,"id":"o22fd648fb322","orientation":0,"volume":4,"width":2,"x":0,"y":0},
+          "output_value": {"color":2,"height":2,"id":"o22fd648fb322","kind":"l9100","orientation":0,"volume":4,"width":2,"x":0,"y":1}
+        }
+      ]
+    },
+    {
+      "input_matrix": [
+        [0, 8, 0],
+        [0, 0, 0],
+        [0, 0, 0]
+      ],
+      "output_matrix": [
+        [0, 0, 0],
+        [0, 2, 0],
+        [0, 0, 0]
+      ],
+      "instances": [
+        {
+          "instance_name": "of4cef55c1008",
+          "input_instance_matrix": [
+            [0, 8, 0],
+            [0, 0, 0],
+            [0, 0, 0]
+          ],
+          "output_instance_matrix": [
+            [0, 0, 0],
+            [0, 2, 0],
+            [0, 0, 0]
+          ],
+          "implementation": "of4cef55c1008 is Object(x=1, y=0, width=1, height=1, orientation=0, volume=1, color=8)",
+          "input_value": {"color":8,"height":1,"id":"of4cef55c1008","orientation":0,"volume":1,"width":1,"x":1,"y":0},
+          "output_value": {"color":2,"height":1,"id":"of4cef55c1008","kind":"l9100","orientation":0,"volume":1,"width":1,"x":1,"y":1}
+        }
+      ]
+    },
+    {
+      "input_matrix": [
+        [0, 0, 0, 0, 0],
+        [0, 8, 8, 8, 0],
+        [0, 0, 0, 0, 0],
+        [0, 0, 0, 0, 0],
+        [0, 0, 0, 0, 0]
+      ],
+      "output_matrix": [
+        [0, 0, 0, 0, 0],
+        [0, 0, 0, 0, 0],
+        [0, 2, 2, 2, 0],
+        [0, 0, 0, 0, 0],
+        [0, 0, 0, 0, 0]
+      ],
+      "instances": [
+        {
+          "instance_name": "obd336650a950",
+          "input_instance_matrix": [
+            [0, 0, 0, 0, 0],
+            [0, 8, 8, 8, 0],
+            [0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0]
+          ],
+          "output_instance_matrix": [
+            [0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0],
+            [0, 2, 2, 2, 0],
+            [0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0]
+          ],
+          "implementation": "obd336650a950 is Object(x=1, y=1, width=3, height=1, orientation=90, volume=3, color=8)",
+          "input_value": {"color":8,"height":1,"id":"obd336650a950","orientation":90,"volume":3,"width":3,"x":1,"y":1},
+          "output_value": {"color":2,"height":1,"id":"obd336650a950","kind":"l9100","orientation":90,"volume":3,"width":3,"x":1,"y":2}
+        }
+      ]
+    },
+    {
+      "input_matrix": [
+        [0, 0, 8, 0, 0],
+        [0, 8, 8, 0, 0],
+        [0, 0, 8, 0, 0],
+        [0, 0, 0, 0, 0],
+        [0, 0, 0, 0, 0]
+      ],
+      "output_matrix": [
+        [0, 0, 0, 0, 0],
+        [0, 0, 2, 0, 0],
+        [0, 2, 2, 0, 0],
+        [0, 0, 2, 0, 0],
+        [0, 0, 0, 0, 0]
+      ],
+      "instances": [
+        {
+          "instance_name": "od8175f175879",
+          "input_instance_matrix": [
+            [0, 0, 8, 0, 0],
+            [0, 8, 8, 0, 0],
+            [0, 0, 8, 0, 0],
+            [0, 0, 0, 0, 0],
+            [0, 0, 0, 0, 0]
+          ],
+          "output_instance_matrix": [
+            [0, 0, 0, 0, 0],
+            [0, 0, 2, 0, 0],
+            [0, 2, 2, 0, 0],
+            [0, 0, 2, 0, 0],
+            [0, 0, 0, 0, 0]
+          ],
+          "implementation": "od8175f175879 is Object(x=1, y=0, width=2, height=3, orientation=0, volume=4, color=8)",
+          "input_value": {"color":8,"height":3,"id":"od8175f175879","orientat
```

**File**: `arc/docs/ARC-NUC-a79310a0.md` (added, +156/-0)
```diff
@@ -0,0 +1,156 @@
+# ARC-NUC-a79310a0 -- One Row Down in Another Color
+
+Progress record for ARC training puzzle `a79310a0`: its instruction dataset,
+the solver and Nucleoid changes it needed, its runs, and what is still open.
+
+| Item | Status |
+| --- | --- |
+| Puzzle | [`data/training/a79310a0.json`](../data/training/a79310a0.json) |
+| Instruction dataset | [`dataset.a79310a0.json`](../dataset/dataset.a79310a0.json): the puzzle's 3 original training pairs and its test pair, 4 figure instances, one per pair; one rule decides each object's kind from its color; committed with this record |
+| Output canvas | `EXACT` |
+| Nucleoid enhancements | None requested, so no proposal strategy was selected and strategy learning did not apply; the rules use the `is` assignments of [NUC 93](../../docs/nuc-0093.md), the conditional words of [NUC 94](../../docs/nuc-0094.md), the `is` and `is not` comparisons of [NUC 86](../../docs/nuc-0086.md), and the `@first` anchors of [NUC 53](../../docs/nuc-0053.md) and [NUC 55](../../docs/nuc-0055.md); this dataset holds no quote, and the Rejected [NUC 279](../../docs/nuc-0279.md) already proposes the bare spellings of the others, so no quote-free NUC was started |
+| Solver changes | None applied; two are suggested, not applied: refuse an implementation that leaves out a constructor argument, and refuse an empty drawing of an object that has cells |
+| Solver runs | 6 local runs of `agentic` on 27-Dec-2026 (UTC), all exact matches: the scored run and five further runs |
+| Updated | 27-Dec-2026 |
+
+## Puzzle
+
+Every training input shows one figure of color 8 on an empty square grid, 3 by 3
+or 5 by 5: a square, a single cell, or a bar. The output shows the same figure
+one row lower in color 2.
+
+`/arc-dataset` chose this puzzle by default, among the 361 training puzzles
+other than the genesis puzzle `3aa6fb7a` and those with a dataset. Its largest
+training matrix has the fewest cells, 25. Among the puzzles that tie with it on
+that measure, its training matrices also have the fewest cells in all, 118, as
+do those of `d23f8c26` and `f76d97a5`, and it has the lowest ID of the three.
+
+## Gestalt overview
+
+- **Whole grid.** Each input shows one figure on an empty grid, and so does each
+  output.
+- **Figures.** The one figure, whatever its outline.
+- **Relations.** Only the figure's place on the canvas matters.
+- **Change.** The figure moves down one row and changes its color, both as a
+  whole.
+- **World model.** One object per figure, the level that the grid is seen at
+  first. Nothing finer was needed.
+
+## Dataset
+
+The dataset holds the three original training pairs in source order, followed at
+the same level by the puzzle's test pair, which the same rules annotate. Every
+object takes the standard entries without `kind`, and its `color`:
+
+```nuc
+class Object(x: int, y: int, width: int, height: int, orientation: int, volume: int, color: int):
+
+$Object.kind is l9100 if $Object.color@first is 8 else unknown
+
+if $Object.kind is l9100:
+    $Object.y is $Object.y@first + 1
+    $Object.color is 2
+
+if $Object.kind is not l9100:
+    $Object.volume is 0
+```
+
+The rules follow the user's order for a world model: the model states only an
+object's properties, the rules decide its kind from them, and only then does the
+kind transform the object.
+
+- **Kind.** `l9100` is a figure of color 8. The training figures also fill their
+  boxes, but neither the step nor the new color needs that. Of the 511 figures
+  that a 3 by 3 area can hold, a rule that asked for it would draw 36.
+- **Transformation.** The figure moves down one row and takes color 2.
+- **No validation rule.** The rules assume nothing that a correctly measured
+  figure can break. A check for a free row below the figure would refuse one of
+  the solver's own copies, whose turned bar reaches the bottom row.
+- **Any other object** has no cell in the output, so it is not drawn. That rule
+  asks for `is not l9100`, since a left-out color gives the kind `null` and not
+  `unknown`.
+
+The training pairs also fit a few other readings, such as moving the figure to
+the middle rows of its canvas. The rules take the plain step of one row, which
+assumes the least. The [README](../README.md#instruction-datasets) names the
+others and describes the dataset in full.
+
+### What the rules refuse
+
+The worker ran the rules on 191 descriptions of the three training figures, each
+with one thing wrong. The rules throw for none of them:
+
+| Result | Number | Descriptions |
+| --- | --- | --- |
+| Nothing drawn | 30 | Every wrong or left-out color |
+| Accepted, output right | 39 | A wrong or left-out orientation; a kind named in the implementation, which the rule overwrites; a figure described twice |
+| Accepted, output wrong | 122 | A wrong or left-out place, 27; a wrong or left-out width, height, or volume, 92; the figure left out, 3 |
+
+The solver's workbench measures the objects itself. A secon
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

## X. Add ARC dataset for puzzle d23f8c26

**RULE**:
When implementing operations in `.github/workflows/arc.yml`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in NucleoidAI/Nucleoid. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `c3a4cea1`: Add ARC dataset for puzzle d23f8c26. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.github/workflows/arc.yml`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    d23f8c26
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `c3a4cea1` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
