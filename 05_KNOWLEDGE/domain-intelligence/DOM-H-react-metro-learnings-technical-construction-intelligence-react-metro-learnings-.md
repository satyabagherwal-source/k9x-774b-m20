# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: react-metro-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "react-metro-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-12T02:46:37.816Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-react-metro-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [react-metro-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-12T02:46:37.816Z`  
> **Learning ID**: `LEARN-EVO-react-metro-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), G (Architecture Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence), F (Design Intelligence)
- **Confidence Rating**: 88%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from react-metro-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/react-metro-learnings.md`  
> **Source**: github ([https://github.com/react/metro](https://github.com/react/metro))  
> **Source Version**: `96f30232`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-12T02:46:25.245Z  
> **Learning ID**: `learn-github-react-metro`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): react/metro

> **Canonical Artifact**: `07_PROJECT_LEARNING/react-metro-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/react/metro](https://github.com/react/metro))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-12T02:46:25.240Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `react/metro`
- **Description**: 🚇 The JavaScript bundler for React Native
- **Primary Language / Ecosystem**: JavaScript
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 5665 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `flow-typed/environment/utility-types.js`
```
/**
 * Copyright (c) Meta Platforms, Inc. and affiliates.
 *
 * This source code is licensed under the MIT license found in the
 * LICENSE file in the root directory of this source tree.
 *
 * @flow strict-local
 * @format
 * @oncall react_native
 */

/**
 * Flow allows optional properties ({foo?: number}) to be present and set to
 * undefined, but does not distinguish that case from an omitted prop.
 *
 * In particular, when a var with type {foo?: number} is spread over a
 * {foo: number}, the resulting type is {foo: number}, even though
 * {...{foo: 42}, ...{foo: undefined}} is {foo: undefined} at runtime,
 *
 * This utility turns {foo?: number} into {foo?: void | number}, which
 * can be safely spread, forcing handling of potentially present but undefined
 * props.
 */
declare type SafeOptionalProps<T extends {...}> = {
  [K in keyof T]: T[K] extends void ? void | T[K] : T[K],
};

```

### Core Architecture Module: `flow-typed/jest-worker.js`
```
/**
 * Copyright (c) Meta Platforms, Inc. and affiliates.
 *
 * This source code is licensed under the MIT license found in the
 * LICENSE file in the root directory of this source tree.
 *
 * @flow strict
 * @format
 */

declare module 'jest-worker' {
  declare export var CHILD_MESSAGE_INITIALIZE: 0;
  declare export var CHILD_MESSAGE_CALL: 1;
  declare export var CHILD_MESSAGE_END: 2;
  declare export var CHILD_MESSAGE_MEM_USAGE: 3;
  declare export var CHILD_MESSAGE_CALL_SETUP: 4;

  declare export var PARENT_MESSAGE_OK: 0;
  declare export var PARENT_MESSAGE_CLIENT_ERROR: 1;
  declare export var PARENT_MESSAGE_SETUP_ERROR: 2;
  declare export var PARENT_MESSAGE_CUSTOM: 3;
  declare export var PARENT_MESSAGE_MEM_USAGE: 4;

  declare export type PARENT_MESSAGE_ERROR =
    typeof PARENT_MESSAGE_CLIENT_ERROR | typeof PARENT_MESSAGE_SETUP_ERROR;

  declare export type WorkerPoolOptions = Readonly<{
    setupArgs: ReadonlyArray<unknown>,
    forkOptions: child_process$forkOpts,
    maxRetries: number,
    numWorkers: number,
    enableWorkerThreads: boolean,
  }>;

  declare export type ChildMessageInitialize = [
    typeof CHILD_MESSAGE_INITIALIZE, // type
    boolean, // processed
    string, // file
    Array<unknown> | void, // setupArgs
    number | void, // workerId
  ];

  declare export type ChildMessageCall = [
    typeof CHILD_MESSAGE_CALL, // type
    boolean, // processed
    string, // method
    Array<unknown>, // args
  ];

  declare export type ChildMessageEnd = [
    typeof CHILD_MESSAGE_END, // type
    boolean, // processed
  ];

  declare export type ChildMessageMemUsage = [
    typeof CHILD_MESSAGE_MEM_USAGE, // type
  ];

  declare export type ChildMessageCallSetup = [
    typeof CHILD_MESSAGE_CALL_SETUP, // type
  ];

  declare export type ChildMessage =
    | ChildMessageInitialize
    | ChildMessageCall
    | ChildMessageEnd
    | ChildMessageMemUsage
    | ChildMessageCallSetup;

  declare export type ParentMessageOk = [
    typeof PARENT_MESSAGE_OK, // type
    unknown, // result
  ];

  declare export type ParentMessageCustom = [
    typeof PARENT_MESSAGE_CUSTOM, // type
    unknown, // result
  ];

  declare export type ParentMessageMemUsage = [
    typeof PARENT_MESSAGE_MEM_USAGE, // type
    number, // usedMemory
  ];

  declare export type ParentMessageError = [
    PARENT_MESSAGE_ERROR, // type
    string, // constructor
    string, // message
    string, // stack
    unknown, // extra
  ];

  declare export type ParentMessage =
    | ParentMessageOk
    | ParentMessageError
    | ParentMessageCustom
    | ParentMessageMemUsage;

  declare export interface WorkerInterface {
    send(
      request: ChildMessage,
      onProcessStart: OnStart,
      onProcessEnd: OnEnd,
      onCustomMessage: OnCustomMessage,
    ): void;

    waitForExit(): Promise<void>;
    forceExit(): void;

    getWorkerId(): number;
    getStderr(): stream$Readable | null;
    getStdout(): stream$Readable | null;
    /**
     * Some system level identifier for the worker. IE, process id, thread id, etc.
     */
    getWorkerSystemId(): number;
    getMemoryUsage(): Promise<number | null>;
    /**
     * Checks to see if the child worker is actually running.
     */
    isWorkerRunning(): boolean;
    /**
     * When the worker child is started and ready to start handling requests.
     *
     * @remarks
     * This mostly exists to help with testing so that you don't check the status
     * of things like isWorkerRunning before it actually is.
     */
    waitForWorkerReady(): Promise<void>;
  }

  declare export type OnStart = (worker: WorkerInterface) => void;
  declare export type OnEnd = (err: Error | null, result: unknown) => void;
  declare export type OnCustomMessage = (
    message: ReadonlyArray<unknown> | unknown,
  ) => void;

  declare export interface WorkerPoolInterface {
    getStderr(): stream$Readable;
    getStdout(): stream$Readable;
    getWorkers(): Array<WorkerInterface>;
    createWorker(options: WorkerOptions): WorkerInterface;
    send(
      workerId: number,
      request: ChildMessage,
      onStart: OnStart,
      onEnd: OnEnd,
      onCustomMessage: OnCustomMessage,
    ): void;
    start(): Promise<void>;
    end(): Promise<{
      forceExited: boolean,
    }>;
  }

  declare export type WorkerOptions = Readonly<{
    forkOptions: child_process$forkOpts,
    resourceLimits: ResourceLimits,
    setupArgs: ReadonlyArray<unknown>,
    maxRetries: number,
    workerId: number,
    workerData?: unknown,
    workerPath: string,
    /**
     * After a job has executed the memory usage it should return to.
     *
     * @remarks
     * Note this is different from ResourceLimits in that it checks at idle, after
     * a job is complete. So you could have a resource limit of 500MB but an idle
     * limit of 50MB. The latter will only trigger if after a job has completed the
     * memory usage hasn't returned back down under 50MB.
     */
    idleMemoryLimit?: number,
    /**
     * This mainly exists so the path can be changed during testing.
     * https://github.com/jestjs/jest/issues/9543
     */
    childWorkerPath?: string,
    /**
     * This is useful for debugging individual tests allowing you to see
     * the raw output of the worker.
     */
    silent?: boolean,
    /**
     * Used to immediately bind event handlers.
     */
    on?: {
      'state-change':
        OnStateChangeHandler | ReadonlyArray<OnStateChangeHandler>,
    },
  }>;

  declare export type WorkerState =
    'starting' | 'ok' | 'oom' | 'restarting' | 'shutting-down' | 'shut-down';

  declare export type OnStateChangeHandler = (
    state: WorkerState,
    oldState: WorkerState,
  ) => void;

  declare export type QueueChildMessage = {
    request: ChildMessageCall,
    onStart: OnStart,
    onEnd: OnEnd,
    onCustomMessage: OnCustomMessage,
  };

  declare export type ResourceLimits = Readonly<{
    maxYoungGenerationSizeMb?: number,
    maxOldGenerationSizeMb?: number,
    codeRangeSizeMb?: number,
    stackSizeMb?: number,
    ...
  }>;

  export interface TaskQueue {
    /**
     * Enqueues the task in the queue for the specified worker or adds it to the
     * queue shared by all workers
     * @param task the task to queue
     * @param workerId the id of the worker that should process this task or undefined
     * if there's no preference.
     */
    enqueue(task: QueueChildMessage, workerId?: number): void;

    /**
     * Dequeues the next item from the queue for the specified worker
     * @param workerId the id of the worker for which the next task should be retrieved
     */
    dequeue(workerId: number): QueueChildMessage | null;
  }

  declare export type FarmOptions<TSetupArgs extends ReadonlyArray<unknown>> =
    Readonly<{
      computeWorkerKey?: (
        method: string,
        ...args: ReadonlyArray<unknown>
      ) => string | null,
      exposedMethods?: ReadonlyArray<string>,
      forkOptions?: child_process$forkOpts,
      setupArgs?: TSetupArgs,
      maxRetries?: number,
      numWorkers?: number,
      WorkerPool?: (
        workerPath: string,
        options?: WorkerPoolOptions,
      ) => WorkerPoolInterface,
      enableWorkerThreads?: boolean,
      idleMemoryLimit?: number,
      resourceLimits?: ResourceLimits,
      taskQueue?: TaskQueue,
      workerSchedulingPolicy?: 'round-robin' | 'in-order',
    }>;

  declare export type IJestWorker<TExposed extends {...} = {}> = Readonly<{
    // dynamically exposed methods from the worker
    ...TExposed,

    getStderr: () => stream$Readable,
    getStdout: () => stream$Readable,
    end: () => Promise<void>,
  }>;

  declare export class Worker<
    TExposed extends Readonly<{
      [key: string]: (...args: Array<$FlowFixMe>) => Promise<$FlowFixMe>,
    }> = {},
    TSetupArgs extends ReadonlyArray<unknown> = ReadonlyArray<unknown>,
  > {
    constructor(
      workerPath: string,
      options?: FarmOptions<TSetupArgs>,
    ): IJestWorker<TExposed>;

    getStderr(): stream$Readable;
    getStdout(): stream$Readable;
    end(): Promise<void>;
  }
}

```

### Core Architecture Module: `packages/buck-worker-tool/src/CommandFailedError.js`
```
/**
 * Copyright (c) Meta Platforms, Inc. and affiliates.
 *
 * This source code is licensed under the MIT license found in the
 * LICENSE file in the root directory of this source tree.
 *
 * @flow strict
 * @format
 * @oncall react_native
 */

/**
 * Thrown to indicate the command failed and already output relevant error
 * information on the console.
 */
export default class CommandFailedError extends Error {
  constructor() {
    super(
      'The Buck worker-tool command failed. Diagnostics should have ' +
        'been printed on the standard error output.',
    );
  }
}

```

### Core Architecture Module: `packages/buck-worker-tool/src/profiling.js`
```
/**
 * Copyright (c) Meta Platforms, Inc. and affiliates.
 *
 * This source code is licensed under the MIT license found in the
 * LICENSE file in the root directory of this source tree.
 *
 * @flow
 * @format
 * @oncall react_native
 */

import fs from 'node:fs';

let currentInspectorSession;
let isProfiling = false;

function getInspectorSession() {
  if (currentInspectorSession) {
    return currentInspectorSession;
  }
  // eslint-disable-next-line import/no-commonjs
  const inspector = require('node:inspector');
  currentInspectorSession = new inspector.Session();
  currentInspectorSession.connect();
  return currentInspectorSession;
}

export async function startProfiling() {
  if (isProfiling) {
    return;
  }

  const session = getInspectorSession();
  await new Promise(resolve => session.post('Profiler.enable', resolve));
  await new Promise(resolve => session.post('Profiler.start', resolve));
  isProfiling = true;
}

export async function stopProfilingAndWrite(workerName: ?string) {
  if (!isProfiling) {
    return;
  }
  const session = getInspectorSession();

  const {profile} = await new Promise<any>((resolve, reject) =>
    session.post('Profiler.stop', (err, data) =>
      err ? reject(err) : resolve(data),
    ),
  );
  const name = 'buck-worker-tool' + (workerName ? '-' + workerName : '');
  fs.writeFileSync(
    `${name}-${process.pid}-${Date.now()}.cpuprofile`,
    JSON.stringify(profile),
    'utf8',
  );
  isProfiling = false;
}

```

### Core Architecture Module: `packages/buck-worker-tool/src/third-party/JSONStream.js`
```
/**
 * Portions (c) Meta Platforms, Inc. and affiliates.
 *
 * This source code is licensed under the MIT license found in the
 * LICENSE file in the root directory of this source tree.
 */

/* eslint-disable import/no-commonjs */

/**
 * Copyright (c) 2011 Dominic Tarr.
 * Based on the JSONStream package: https://github.com/dominictarr/JSONStream
 */

'use strict'

var Parser = require('jsonparse')
  , through = require('through')

var bufferFrom = Buffer.from && Buffer.from !== Uint8Array.from

/*

  the value of this.stack that creationix's jsonparse has is weird.

  it makes this code ugly, but his problem is way harder that mine,
  so i'll forgive him.

*/

exports.parse = function (path, map) {
  var header, footer
  var parser = new Parser()
  var stream = through(function (chunk) {
    if('string' === typeof chunk)
      chunk = bufferFrom ? Buffer.from(chunk) : new Buffer(chunk)
    parser.write(chunk)
  },
  function (data) {
    if(data)
      stream.write(data)
    if (header)
        stream.emit('header', header)
    if (footer)
      stream.emit('footer', footer)
    stream.queue(null)
  })

  if('string' === typeof path)
    path = path.split('.').map(function (e) {
      if (e === '$*')
        return {emitKey: true}
      else if (e === '*')
        return true
      else if (e === '') // '..'.split('.') returns an empty string
        return {recurse: true}
      else
        return e
    })


  var count = 0, _key
  if(!path || !path.length)
    path = null

  parser.onValue = function (value) {
    if (!this.root)
      stream.root = value

    if(! path) return

    var i = 0 // iterates on path
    var j  = 0 // iterates on stack
    var emitKey = false;
    var emitPath = false;
    while (i < path.length) {
      var key = path[i]
      var c
      j++

      if (key && !key.recurse) {
        c = (j === this.stack.length) ? this : this.stack[j]
        if (!c) return
        if (! check(key, c.key)) {
          setHeaderFooter(c.key, value)
          return
        }
        emitKey = !!key.emitKey;
        emitPath = !!key.emitPath;
        i++
      } else {
        i++
        var nextKey = path[i]
        if (! nextKey) return
        while (true) {
          c = (j === this.stack.length) ? this : this.stack[j]
          if (!c) return
          if (check(nextKey, c.key)) {
            i++;
            if (!Object.isFrozen(this.stack[j]))
              this.stack[j].value = null
            break
          } else {
            setHeaderFooter(c.key, value)
          }
          j++
        }
      }

    }

    // emit header
    if (header) {
      stream.emit('header', header);
      header = false;
    }
    if (j !== this.stack.length) return

    count ++
    var actualPath = this.stack.slice(1).map(function(element) { return element.key }).concat([this.key])
    var data = value
    if(null != data)
      if(null != (data = map ? map(data, actualPath) : data)) {
        if (emitKey || emitPath) {
          data = { value: data };
          if (emitKey)
            data["key"] = this.key;
          if (emitPath)
            data["path"] = actualPath;
        }

        stream.queue(data)
      }
    if (this.value) delete this.value[this.key]
    for(var k in this.stack)
      if (!Object.isFrozen(this.stack[k]))
        this.stack[k].value = null
  }
  parser._onToken = parser.onToken;

  parser.onToken = function (token, value) {
    parser._onToken(token, value);
    if (this.stack.length === 0) {
      if (stream.root) {
        if(!path)
          stream.queue(stream.root)
        count = 0;
        stream.root = null;
        stream.emit('root_end');
      }
    }
  }

  parser.onError = function (err) {
    if(err.message.indexOf("at position") > -1)
      err.message = "Invalid JSON (" + err.message + ")";
    stream.emit('error', err)
  }

  return stream

  function setHeaderFooter(key, value) {
    // header has not been emitted yet
    if (header !== false) {
      header = header || {}
      header[key] = value
    }

    // footer has not been emitted yet but header has
    if (footer !== false && header === false) {
      footer = footer || {}
      footer[key] = value
    }
  }
}

function check (x, y) {
  if ('string' === typeof x)
    return y == x
  else if (x && 'function' === typeof x.exec)
    return x.exec(y)
  else if ('boolean' === typeof x || 'object' === typeof x)
    return x
  else if ('function' === typeof x)
    return x(y)
  return false
}

exports.stringify = function (op, sep, cl, indent) {
  indent = indent || 0
  if (op === false){
    op = ''
    sep = '\n'
    cl = ''
  } else if (op == null) {

    op = '[\n'
    sep = '\n,\n'
    cl = '\n]\n'

  }

  //else, what ever you like

  var stream
    , first = true
    , anyData = false
  stream = through(function (data) {
    anyData = true
    try {
      var json = JSON.stringify(data, null, indent)
    } catch (err) {
      return stream.emit('error', err)
    }
    if(first) { first = false ; stream.queue(op + json)}
    else stream.queue(sep + json)
  },
  function (data) {
    if(!anyData)
      stream.queue(op)
    stream.queue(cl)
    stream.queue(null)
  })

  return stream
}

exports.stringifyObject = function (op, sep, cl, indent) {
  indent = indent || 0
  if (op === false){
    op = ''
    sep = '\n'
    cl = ''
  } else if (op == null) {

    op = '{\n'
    sep = '\n,\n'
    cl = '\n}\n'

  }

  //else, what ever you like

  var first = true
  var anyData = false
  var stream = through(function (data) {
    anyData = true
    var json = JSON.stringify(data[0]) + ':' + JSON.stringify(data[1], null, indent)
    if(first) { first = false ; this.queue(op + json)}
    else this.queue(sep + json)
  },
  function (data) {
    if(!anyData) this.queue(op)
    this.queue(cl)

    this.queue(null)
  })

  return stream
}

```

### Core Architecture Module: `packages/buck-worker-tool/src/worker-tool.js`
```
/**
 * Copyright (c) Meta Platforms, Inc. and affiliates.
 *
 * This source code is licensed under the MIT license found in the
 * LICENSE file in the root directory of this source tree.
 *
 * @flow
 * @format
 * @oncall react_native
 */

import type {Duplex, Writable} from 'node:stream';

import {startProfiling, stopProfilingAndWrite} from './profiling';
import JSONStream from './third-party/JSONStream';
import duplexer from 'duplexer';
import invariant from 'invariant';
import {Console} from 'node:console';
import fs from 'node:fs';

export type Command = (
  argv: Array<string>,
  structuredArgs: unknown,
  console: Console,
) => Promise<void> | void;
export type Commands = {[key: string]: Command, ...};

type Message<Type extends string, Data> = Data & {
  id: number,
  type: Type,
  ...
};

type HandshakeMessage = Message<
  'handshake',
  {
    protocol_version: '0',
    capabilities: [],
    ...
  },
>;

type CommandMessage = Message<
  'command',
  {
    args_path: string,
    stdout_path: string,
    stderr_path: string,
    ...
  },
>;

type HandshakeResponse = Message<
  'handshake',
  {
    protocol_version: '0',
    capabilities: [],
    ...
  },
>;

type CommandResponse = Message<'result', {exit_code: 0, ...}>;

type ErrorResponse = Message<'error', {exit_code: number, ...}>;

type IncomingMessage = HandshakeMessage | CommandMessage;
type Response = HandshakeResponse | CommandResponse | ErrorResponse;
type RespondFn = (response: Response) => void;

type JSONReaderDataHandler = (message: IncomingMessage) => unknown;
type JSONReaderEndHandler = () => unknown;

type JSONReaderDataListener = (
  event: 'data',
  handler: JSONReaderDataHandler,
) => JSONReader;
type JSONReaderEndListener = (
  event: 'end',
  handler: JSONReaderEndHandler,
) => JSONReader;
type JSONReaderRootEndListener = (
  event: 'root_end',
  handler: JSONReaderEndHandler,
) => JSONReader;
type JSONReaderListener = JSONReaderDataListener &
  JSONReaderEndListener &
  JSONReaderRootEndListener;

type JSONReader = {
  on: JSONReaderListener,
  removeListener: JSONReaderListener,
  ...
};

type JSONWriter = {
  write(object: Response): void,
  end(object?: Response): void,
  ...
};

function buckWorker(commands: Commands): Duplex {
  const reader: JSONReader = JSONStream.parse('*');
  const writer: JSONWriter = JSONStream.stringify();

  function handleHandshake(message: IncomingMessage): void {
    const response = handshakeResponse(message);

    if (response.type === 'handshake') {
      if (JS_WORKER_TOOL_CPU_PROFILE) {
        // $FlowFixMe[unused-promise]
        startProfiling().then(() => writer.write(response));
      } else {
        writer.write(response);
      }
      reader.removeListener('data', handleHandshake).on('data', handleCommand);
    } else {
      writer.write(response);
    }
  }

  function handleCommand(message: IncomingMessage): void {
    const {id} = message;

    if (message.type !== 'command') {
      writer.write(unknownMessage(id));
      return;
    }

    if (!message.args_path || !message.stdout_path || !message.stderr_path) {
      writer.write(invalidMessage(id));
      return;
    }

    let responded: boolean = false;
    let stdout, stderr;

    try {
      stdout = fs.createWriteStream(message.stdout_path);
      stderr = fs.createWriteStream(message.stderr_path);
    } catch (e) {
      respond(invalidMessage(id));
      return;
    }

    readArgsAndExecCommand(message, commands, stdout, stderr, respond);

    function respond(response: Response) {
      // 'used for lazy `.stack` access'
      invariant(!responded, `Already responded to message id ${id}.`);
      responded = true;

      void Promise.all(
        [stdout, stderr]
          .filter(Boolean)
          .map(stream => new Promise(resolve => stream.end(resolve))),
      ).then(() => {
        writer.write(response);
      });
    }
  }

  let ended = false;
  function end() {
    if (ended) {
      return;
    }
    ended = true;
    // $FlowFixMe[unused-promise]
    stopProfilingAndWrite(JS_WORKER_TOOL_NAME).then(() => writer.end());
  }
  reader.on('data', handleHandshake);
  reader.on('end', end);
  reader.on('root_end', end);
  return duplexer(reader, writer);
}

function handshakeResponse(message: IncomingMessage) {
  if (message.type !== 'handshake') {
    return unknownMessage(message.id);
  }

  if (message.protocol_version !== '0') {
    return invalidMessage(message.id);
  }

  return {
    id: message.id,
    type: 'handshake' as const,
    protocol_version: '0' as const,
    capabilities: [] as [],
  };
}

function readArgsAndExecCommand(
  message: CommandMessage,
  commands: Commands,
  stdout: Writable,
  stderr: Writable,
  respond: RespondFn,
) {
  const {id} = message;

  fs.readFile(message.args_path, 'utf8', (readError, argsString) => {
    if (readError) {
      respond(invalidMessage(id));
      return;
    }

    let commandName;
    let args: Array<string> = [];
    let structuredArgs = null;

    // If it starts with a left brace, we assume it's JSON-encoded. This works
    // because the non-JSON encoding always starts the string with the
    // command name, thus a letter.
    if (argsString[0] === '{') {
      ({command: commandName, ...structuredArgs} = JSON.parse(argsString));
    } else {
      // FIXME: if there are files names with escaped
      // whitespace, this will not work.
      [commandName, ...args] = argsString.split(/\s+/);
    }

    if (commands.hasOwnProperty(commandName)) {
      const command = commands[commandName];
      const commandSpecificConsole = new Console(stdout, stderr);
      // $FlowFixMe[unused-promise]
      execCommand(
        command,
        commandName,
        argsString,
        args,
        structuredArgs,
        commandSpecificConsole,
        respond,
        id,
      );
    } else {
      stderr.write(
        `This worker does not have a command named \`${commandName}\`. ` +
          `Available commands are: ${Object.keys(commands).join(', ')}`,
      );
      respond(invalidMessage(id));
    }
  });
}

const {
  JS_WORKER_TOOL_DEBUG_RE,
  JS_WORKER_TOOL_CPU_PROFILE,
  JS_WORKER_TOOL_NAME,
} = process.env;
const DEBUG_RE = JS_WORKER_TOOL_DEBUG_RE
  ? new RegExp(JS_WORKER_TOOL_DEBUG_RE)
  : null;

async function execCommand(
  command: Command,
  commandName: string,
  argsString: string,
  args: Array<string>,
  structuredArgs: unknown,
  commandSpecificConsole: Console,
  respond: RespondFn,
  messageId: number,
) {
  let makeResponse: (id: number) => Response = success;
  try {
    if (shouldDebugCommand(argsString)) {
      throw new Error(
        `Stopping for debugging. Command '${commandName} ...' matched by the 'JS_WORKER_TOOL_DEBUG_RE' environment variable`,
      );
    }
    await command(args.slice(), structuredArgs, commandSpecificConsole);
  } catch (e) {
    commandSpecificConsole.error(e.stack);
    makeResponse = commandError;
  }

  respond(makeResponse(messageId));
}

function shouldDebugCommand(argsString: string) {
  return DEBUG_RE && DEBUG_RE.test(argsString);
}

const error = (id: number, exitCode: number) => ({
  type: 'error' as const,
  id,
  exit_code: exitCode,
});
const unknownMessage = (id: number) => error(id, 1);
const invalidMessage = (id: number) => error(id, 2);
const commandError = (id: number) => error(id, 3);
const success = (id: number) => ({
  type: 'result' as const,
  id,
  exit_code: 0 as const,
});

export {buckWorker};

```

### Core Architecture Module: `packages/metro-cache/src/stores/NetworkError.js`
```
/**
 * Copyright (c) Meta Platforms, Inc. and affiliates.
 *
 * This source code is licensed under the MIT license found in the
 * LICENSE file in the root directory of this source tree.
 *
 * @flow strict
 * @format
 */

export default class NetworkError extends Error {
  code: string;

  constructor(message: string, code: string) {
    super(message);

    this.code = code;
  }
}

```

### Core Architecture Module: `packages/metro-config/src/defaults/getMaxWorkers.js`
```
/**
 * Copyright (c) Meta Platforms, Inc. and affiliates.
 *
 * This source code is licensed under the MIT license found in the
 * LICENSE file in the root directory of this source tree.
 *
 * @flow strict
 * @format
 * @oncall react_native
 */

import os from 'node:os';

/**
 * Returns the number of transform workers to use.
 *
 * An integer `workers` is clamped to [1, available cores]. Otherwise, the
 * default is about `cores - 1` on small machines, approaching half the cores
 * on large ones (e.g. 2 -> 1, 8 -> 6, 64 -> 32), and at least 1.
 */
export default function getMaxWorkers(workers: ?number): number {
  const cores = os.availableParallelism();
  return typeof workers === 'number' && Number.isInteger(workers)
    ? Math.min(cores, workers > 0 ? workers : 1)
    : Math.max(1, Math.ceil(cores * (0.5 + 0.5 * Math.exp(-cores * 0.07)) - 1));
}

```

### Core Architecture Module: `packages/metro-core/src/Logger.js`
```
/**
 * Copyright (c) Meta Platforms, Inc. and affiliates.
 *
 * This source code is licensed under the MIT license found in the
 * LICENSE file in the root directory of this source tree.
 *
 * @flow
 * @format
 * @oncall react_native
 */

import EventEmitter from 'node:events';
import os from 'node:os';

// eslint-disable-next-line import/no-commonjs
const VERSION = require('../package.json').version;

export type ActionLogEntryData = {
  action_name: string,
  log_entry_label?: string,
  ...
};

export type ActionStartLogEntry = {
  action_name?: string,
  action_phase?: string,
  log_entry_label: string,
  log_session?: string,
  start_timestamp?: [number, number],
  ...
};

export type LogEntry = {
  action_name?: string,
  action_phase?: string,
  action_result?: string,
  duration_ms?: number,
  entry_point?: string,
  file_name?: string,
  log_entry_label: string,
  log_session?: string,
  start_timestamp?: [number, number],
  outdated_modules?: number,
  bundle_size?: number,
  bundle_hash?: string,
  build_id?: string,
  error_message?: string,
  error_stack?: string,
  ...
};

const log_session = `${os.hostname()}-${Date.now()}`;
const eventEmitter = new EventEmitter();

function on<T extends LogEntry = LogEntry>(
  event: string,
  handler: (logEntry: T) => void,
): void {
  eventEmitter.on(event, handler);
}

function createEntry(data: LogEntry | string): LogEntry {
  const logEntry: LogEntry =
    typeof data === 'string' ? {log_entry_label: data} : data;

  return {
    ...logEntry,
    log_session,
    metro_bundler_version: VERSION,
  };
}

function createActionStartEntry(data: ActionLogEntryData | string): LogEntry {
  const logEntry = typeof data === 'string' ? {action_name: data} : data;
  const {action_name} = logEntry;

  return createEntry({
    log_entry_label: action_name,
    ...logEntry,
    action_name,
    action_phase: 'start',
    start_timestamp: process.hrtime(),
  });
}

function createActionEndEntry(
  logEntry: ActionStartLogEntry,
  error?: ?Error,
): LogEntry {
  const {action_name, action_phase, start_timestamp} = logEntry;

  if (action_phase !== 'start' || !Array.isArray(start_timestamp)) {
    throw new Error('Action has not started or has already ended');
  }

  const timeDelta = process.hrtime(start_timestamp);
  const duration_ms = Math.round((timeDelta[0] * 1e9 + timeDelta[1]) / 1e6);

  return createEntry({
    log_entry_label: action_name as ?string,
    ...logEntry,
    action_name,
    action_phase: 'end',
    duration_ms,
    ...(error != null
      ? {error_message: error.message, error_stack: error.stack}
      : null),
  });
}

function log(logEntry: LogEntry): LogEntry {
  eventEmitter.emit('log', logEntry);
  return logEntry;
}

export {on, createEntry, createActionStartEntry, createActionEndEntry, log};

```

### Core Architecture Module: `packages/metro-core/src/Terminal.js`
```
/**
 * Copyright (c) Meta Platforms, Inc. and affiliates.
 *
 * This source code is licensed under the MIT license found in the
 * LICENSE file in the root directory of this source tree.
 *
 * @flow
 * @format
 * @oncall react_native
 */

import type {Socket} from 'node:net';
import type {Writable} from 'node:stream';

import {clearTimeout, setTimeout} from 'node:timers';
import tty from 'node:tty';
import util from 'node:util';

type UnderlyingStream = Socket | Writable;

const STATUS_UPDATE_DELAY_MS = 33;
const NON_TTY_STATUS_UPDATE_DELAY_MS = 3500;
const EXTERNAL_WRITES_QUIET_MS = 333;
const EXTERNAL_WRITES_MAX_WAIT_MS = 2000;

/**
 * Cut a string into an array of strings of the specified maximum size. A newline
 * ends a chunk immediately (it's not included in the "." RegExp operator), and
 * is not included in the result.
 * When counting we should ignore non-printable characters. In particular the
 * ANSI escape sequences (regex: /\x1B\[([0-9]{1,2}(;[0-9]{1,2})?)?m/)
 * (Not an exhaustive match, intended to match ANSI color escapes)
 * https://en.wikipedia.org/wiki/ANSI_escape_code
 */
function chunkString(str: string, size: number): Array<string> {
  const ANSI_COLOR = '\x1B\\[([0-9]{1,2}(;[0-9]{1,2})?)?m';
  const SKIP_ANSI = `(?:${ANSI_COLOR})*`;
  return str.match(new RegExp(`(?:${SKIP_ANSI}.){1,${size}}`, 'g')) || [];
}

/**
 * Get the stream as a TTY if it effectively looks like a valid TTY.
 */
function getTTYStream(stream: UnderlyingStream): ?tty.WriteStream {
  if (
    stream instanceof tty.WriteStream &&
    stream.isTTY &&
    stream.columns >= 1
  ) {
    return stream;
  }
  return null;
}

/**
 * We don't just print things to the console, sometimes we also want to show
 * and update progress. This utility just ensures the output stays neat: no
 * missing newlines, no mangled log lines.
 *
 *     const terminal = Terminal.default;
 *     terminal.status('Updating... 38%');
 *     terminal.log('warning: Something happened.');
 *     terminal.status('Updating, done.');
 *     terminal.persistStatus();
 *
 * The final output:
 *
 *     warning: Something happened.
 *     Updating, done.
 *
 * Without the status feature, we may get a mangled output:
 *
 *     Updating... 38%warning: Something happened.
 *     Updating, done.
 *
 * This is meant to be user-readable and TTY-oriented. We use stdout by default
 * because it's more about status information than diagnostics/errors (stderr).
 *
 * Do not add any higher-level functionality in this class such as "warning" and
 * "error" printers, as it is not meant for formatting/reporting. It has the
 * single responsibility of handling status messages.
 */
export default class Terminal {
  #status: string;
  #writtenStatus: string;
  #stream: UnderlyingStream;
  #ttyStream: ?tty.WriteStream;
  #updatePromise: Promise<void> | null;
  #lastWritePromise: Promise<void>;
  #isFlushRequested: boolean;
  #statusDelay: {promise: Promise<void>, endEarly: () => void} | null;
  #bytesWrittenAfterLastWrite: number;
  #externalBytesWritten: number;
  #flushBeforeExit: () => void;

  constructor(stream: UnderlyingStream, opts: {ttyPrint?: boolean} = {}) {
    this.#status = '';
    this.#writtenStatus = '';
    this.#stream = stream;
    this.#ttyStream = (opts.ttyPrint ?? true) ? getTTYStream(stream) : null;
    this.#updatePromise = null;
    this.#lastWritePromise = Promise.resolve();
    this.#isFlushRequested = false;
    this.#statusDelay = null;
    this.#bytesWrittenAfterLastWrite = this.#getBytesWritten();
    this.#externalBytesWritten = 0;
    this.#flushBeforeExit = () => {
      void this.flush();
    };
  }

  /**
   * Starts an update of the status, unless one is ongoing. An update keeps
   * writing the status until the latest one is written. Status delays don't
   * keep the process alive, so an ongoing update is flushed before the process
   * exits.
   */
  #scheduleStatusUpdate() {
    if (this.#updatePromise != null) {
      return;
    }

    process.on('beforeExit', this.#flushBeforeExit);
    this.#updatePromise = this.#writeStatus().then(async () => {
      while (this.#writtenStatus !== this.#status) {
        await this.#writeStatus();
      }
      process.off('beforeExit', this.#flushBeforeExit);
      this.#updatePromise = null;
      this.#isFlushRequested = false;
    });
  }

  /**
   * Makes status writes wait `ms`, or until `#statusDelay.endEarly()` is called.
   * Returns the delay's promise.
   */
  #delayStatus(ms: number): Promise<void> {
    if (this.#isFlushRequested) {
      return Promise.resolve();
    }
    const {promise, resolve} = Promise.withResolvers<void>();
    const endEarly = () => {
      clearTimeout(timeout);
      this.#statusDelay = null;
      resolve();
    };
    const timeout = setTimeout(endEarly, ms).unref();
    this.#statusDelay = {promise, endEarly};
    return promise;
  }

  async waitForUpdates(): Promise<void> {
    await (this.#updatePromise || Promise.resolve());
    await this.#lastWritePromise;
  }

  /**
   * Writes the pending status without waiting for the status delay, and
   * resolves once all writes are done. Useful before writing to the stream
   * directly or exiting, so the latest status shows before that output.
   */
  async flush(): Promise<void> {
    if (this.#updatePromise != null) {
      this.#isFlushRequested = true;
      this.#statusDelay?.endEarly();
    }
    await this.waitForUpdates();
  }

  /**
   * Writes to the stream, tracking the write's completion, the bytes written
   * outside of Terminal before it, and the bytes written after it. Writes to a
   * stream complete in order, so the last write's completion covers all of
   * them.
   */
  #write(chunk: string): void {
    this.#externalBytesWritten = this.#getExternalBytesWritten();
    this.#lastWritePromise = new Promise(resolve =>
      this.#stream.write(chunk, () => resolve()),
    );
    this.#bytesWrittenAfterLastWrite = this.#getBytesWritten();
  }

  /**
   * Issues the update's writes without awaiting in between, so no other output
   * can land in the middle of an update. Resolves when the writes are done.
   */
  async #writeStatus(): Promise<void> {
    if (this.#writtenStatus === this.#status) {
      return;
    }

    if (this.#statusDelay != null) {
      await this.#statusDelay.promise;
    }
    const externalWritesStop = this.#waitForExternalWritesToStop();
    if (externalWritesStop != null) {
      await externalWritesStop;
    }
    this.#eraseWrittenStatusMaybe();
    const status = this.#status;
    if (status.length > 0) {
      this.#write(status + '\n');
    }
    this.#writtenStatus = status;
    void this.#delayStatus(
      this.#ttyStream ? STATUS_UPDATE_DELAY_MS : NON_TTY_STATUS_UPDATE_DELAY_MS,
    );
    await this.#lastWritePromise;
  }

  /**
   * Waits until no output is written outside of Terminal for
   * EXTERNAL_WRITES_QUIET_MS, so the status isn't written in the middle of a
   * burst of such output, for at most EXTERNAL_WRITES_MAX_WAIT_MS, so sustained
   * output doesn't hide the status. Returns nothing without such output, so the
   * status can be written synchronously.
   */
  #waitForExternalWritesToStop(
    externalBytesWritten: number = this.#externalBytesWritten,
    deadline: number = Date.now() + EXTERNAL_WRITES_MAX_WAIT_MS,
  ): Promise<void> | void {
    const currentExternalBytesWritten = this.#getExternalBytesWritten();
    const now = Date.now();
    if (
      this.#isFlushRequested ||
      currentExternalBytesWritten === externalBytesWritten ||
      now >= deadline
    ) {
      return undefined;
    }

    return this.#delayStatus(
      Math.min(EXTERNAL_WRITES_QUIET_MS, deadline - now),
    ).then(() =>
      this.#waitForExternalWritesToStop(currentExternalBytesWritten, deadline),
    );
  }

  /**
   * Bytes written outside of Terminal since it was created.
   */
  #getExternalBytesWritten(): number {
    return (
      this.#externalBytesWritten +
      this.#getBytesWritten() -
      this.#bytesWrittenAfterLastWrite
    );
  }

  /**
   * Bytes written by the stream and, when it is stdout or stderr, by both, as
   * they usually share the terminal (e.g. `console.error()`). 0 when the stream
   * doesn't count them.
   */
  #getBytesWritten(): number {
    const stream = this.#stream;
    if (stream !== process.stdout && stream !== process.stderr) {
      // $FlowFixMe[prop-missing] `bytesWritten` is missing on generic streams
      return stream.bytesWritten ?? 0;
    }

    return (
      // $FlowFixMe[prop-missing] `bytesWritten` is missing when redirected to a file
      (process.stdout.bytesWritten ?? 0) + (process.stderr.bytesWritten ?? 0)
    );
  }

  /**
   * Erases the written status from the screen, unless it can't be reliably
   * erased, in which case it is left to drift with the scrollbar. In
   * non-interactive terminals, the written status stays. Returns whether the
   * status was erased.
   */
  #eraseWrittenStatusMaybe(): boolean {
    if (!this.#ttyStream) {
      return false;
    }

    const writtenStatus = this.#writtenStatus;
    this.#writtenStatus = '';

    if (
      writtenStatus.length === 0 ||
      // If output printed outside of Terminal (like direct console.log) is
      // detected, the status can't be erased without erasing that output too.
      // Detection compares bytes written, as the number of lines printed can't
      // be known without overriding the stdout/stderr globals
      this.#getBytesWritten() !== this.#bytesWrittenAfterLastWrite
    ) {
      return false;
    }

    const statusLinesCount = writtenStatus.split('\n').length;
    // Moves to the start of the line, up over the status lines, and clears below
    this.#write(`\r\x1B[${statusLinesCount}A\x1B[J`);
    return true;
  }

  /**
   * Shows some text that is meant to be overridden later. Return the previous
   * status that was shown and is no more. Calling `status()` with no argument
   * removes the status altogether. In a non-
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #1582** (2026-11-06): **[metro-resolver] Import resolution `package.json` lookup for ESM is not Node module resolution compliant**
  *Symptoms*: As per the algorithm: https://nodejs.org/api/esm.html#resolution-algorithm-specification  We'd expect `foo-pkg/bar` to be resolving `package.json:exports` from `foo-pkg/package.json` first to check for `exports`. However, currently, it seems that Metro prioritises `foo-pkg/bar/package.json`  A lot of logic relies on `getPackageForModule` and `getPackage` which look up the `package.json` at the given absolute path, rather than taking the package path into account (as per the spec, see: `packageSubpath` being separated out)  Reproduction in the form of a unit test: https://github.com/kitten/metro/tree/%40kitten/fix/metro-exports-package-json-priority

- **Issue #1347** (2024-09-07): **[0.80.11] breaks package exports with symlinks**
  *Symptoms*: Hello, having an issue with `0.80.11` and `pnpm` + `expo` + symlinks + package exports  In `0.80.10` package exports are resolved correctly. In `0.80.11` package exports are not resolved.  I have created a reproduction of this issue here: https://github.com/franksmule/expo-repo/tree/main   Symlinks are enabled, although I've enabled `shamefully-hoist=true` - I believe local packages are still symlinked - so it seems to be an issue with the combination of symlinks and package exports?  Metro Config: (https://github.com/franksmule/expo-repo/blob/main/expo-app/metro.config.js) ``` config.resolver.unstable_enablePackageExports = true; config.resolver.unstable_enableSymlinks = true; ```  ``` iOS Bundling failed 756ms index.js (1013 modules) Unable to resolve "@internal/another-dep/hi" from "app/(tabs)/index.tsx" ```  Reproduction: https://github.com/franksmule/expo-repo - change https://github.com/franksmule/expo-repo/blob/main/package.json#L5 - to `0.80.10` and notice bundle will load.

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

### Incident Patch 1: `a3fd08ab` (2026-12-10)
**Commit Message**: Graph: Fix crash when a collected cycle is needed again in the same build (#2355)

An incremental build removes edges, frees whatever became unreachable, then adds edges. A module freed with an unreachable cycle can't be brought back by the additions, so the build throws `Got unexpected undefined`, and so does its rollback.

For example, moving an import from one member of a cycle to the other:

```
before:  entry ──▶ x ◀──▶ y
after:   entry ──▶ y ◀──▶ x
```

Removing `entry -> x` leaves the cycle unreachable, so `x` and `y` are freed. Adding `entry -> y` then needs `y`, and there is nothing to restore it from.

With this change, modules freed with a cycle are snapshotted first, as modules freed by reference count already are, so they can be added back.

The rollback of a failed build also restores every snapshotted module, not only the modified ones. Otherwise a build that fails part way through re-adding a cycle leaves one of its members with some dependencies missing.

Changelog:
```
 - **[Fix]**: Fix `Got unexpected undefined` on an incremental build that re-adds a module from an unreachable dependency cycle
```

Test plan:
New unit tests. Each fails without the part of the cha

**File**: `packages/metro/src/DeltaBundler/Graph.js` (modified, +42/-25)
```diff
@@ -279,15 +279,18 @@ export class Graph<T = MixedOutput> {
         touched: new Set(),
         updatedModuleData: delta.baseModuleData,
       };
-      for (const modified of modifiedPathsInBaseGraph) {
-        const module = this.dependencies.get(modified);
+      // Restore every module we have a base snapshot of: modified modules,
+      // and unmodified modules that were freed, which may since have been
+      // partially readded.
+      for (const path of delta.baseModuleData.keys()) {
+        const module = this.dependencies.get(path);
         // The module may have already been released from the graph (it may yet
         // be readded via another dependency).
         if (module == null) {
           continue;
         }
         // Set the module and descendants back to base state.
-        this._recursivelyCommitModule(modified, rollbackDelta, internalOptions);
+        this._recursivelyCommitModule(path, rollbackDelta, internalOptions);
       }
       // Collect cycles again after rolling back. There's no need if we're
       // not rolling back, because we have not removed any edges.
@@ -825,6 +828,20 @@ export class Graph<T = MixedOutput> {
     };
   }
 
+  // Before freeing a module, take a snapshot of the data we might need to
+  // reintroduce it to the graph later in this commit, or to roll back.
+  _snapshotBeforeFree(module: Module<T>, delta: Delta<T>) {
+    if (
+      !delta.updatedModuleData.has(module.path) &&
+      !delta.baseModuleData.has(module.path)
+    ) {
+      // As it is not already present in updatedModuleData we can infer the
+      // module has not been modified, so the transform output and dependencies
+      // we copy here are current.
+      delta.baseModuleData.set(module.path, this._moduleSnapshot(module));
+    }
+  }
+
   // Delete an unreachable module (and its outbound edges) from the graph
   // immediately.
   // Called when the reference count of a module has reached 0.
@@ -833,16 +850,7 @@ export class Graph<T = MixedOutput> {
     delta: Delta<T>,
     options: InternalOptions<T>,
   ) {
-    if (
-      !delta.updatedModuleData.has(module.path) &&
-      !delta.baseModuleData.has(module.path)
-    ) {
-      // Before releasing a module, take a snapshot of the data we might need
-      // to reintroduce it to the graph later in this commit. As it is not
-      // already present in updatedModuleData we can infer it has not been modified,
-      // so the transform output and dependencies we copy here are current.
-      delta.baseModuleData.set(module.path, this._moduleSnapshot(module));
-    }
+    this._snapshotBeforeFree(module, delta);
 
     for (const [key, dependency] of module.dependencies) {
       if (!isResolvedDependency(dependency)) {
@@ -897,6 +905,7 @@ export class Graph<T = MixedOutput> {
           module.inverseDependencies.size === 0 &&
           !this.entryPoints.has(path)
         ) {
+          this._snapshotBeforeFree(module, delta);
           this._freeModule(module, delta);
         }
       }
@@ -907,10 +916,20 @@ export class Graph<T = MixedOutput> {
       this._scan(module, options);
     }
     // Collect recursively from roots (free unreachable cycles)
+    const unreachableModules: Array<Module<T>> = [];
     for (const path of this.#gc.possibleCycleRoots) {
       this.#gc.possibleCycleRoots.delete(path);
       const module = nullthrows(this.dependencies.get(path));
-      this._collectWhite(module, delta);
+      this._collectWhite(module, unreachableModules, options);
+    }
+    // Snapshot every unreachable module before freeing any of them, because a
+    // snapshot includes the virtual sources of the module's dependencies,
+    // which are freed with them.
+    for (const module of unreachableModules) {
+      this._snapshotBeforeFree(module, delta);
+    }
+    for (const module of unreachableModules) {
+      this._freeModule(module, delta);
     }
   }
 
@@ -955,21 +974,19 @@ export class Graph<T = MixedOutput> {
     }
   }
 
-  _collectWhite(module: Module<T>, delta: Delta<T>) {
+  // Find the unreachable modules from the given module, for the caller to free.
+  _collectWhite(
+    module: Module<T>,
+    unreachableModules: Array<Module<T>>,
+    options: InternalOptions<T>,
+  ) {
     const color = nullthrows(this.#gc.color.get(module.path));
     if (color === 'white' && !this.#gc.possibleCycleRoots.has(module.path)) {
       this.#gc.color.set(module.path, 'black');
-      for (const dependency of module.dependencies.values()) {
-        if (!isResolvedDependency(dependency)) {
-          continue;
-        }
-        const childModule = this.dependencies.get(dependency.absolutePath);
-        // The child may already have been collected.
-        if (childModule) {
-          this._collectWhite(childModule, delta);
-        }
+      for (const childModule of this._children(module, options)) {
+        this._collectWhite(childModule, unreachableModules, options);
       }
-      this._fre
```

**File**: `packages/metro/src/DeltaBundler/__tests__/Graph-test.js` (modified, +259/-1)
```diff
@@ -313,13 +313,35 @@ function computeInverseDependencies(
   return allInverseDependencies;
 }
 
+// The edges of the graph, and how many times each inverse dependency is counted.
+function getEdges(graph: ReadOnlyGraph<>) {
+  return new Map(
+    [...graph.dependencies].map(([path, module]) => [
+      path,
+      {
+        dependencies: [...module.dependencies.values()].map(
+          dependency => dependency.absolutePath,
+        ),
+        // A Map, because the order of inverse dependencies is not significant.
+        inverseDependencies: new Map(
+          [...module.inverseDependencies].map(parent => [
+            parent,
+            module.inverseDependencies.count(parent),
+          ]),
+        ),
+      },
+    ]),
+  );
+}
+
 class TestGraph extends Graph<> {
   async traverseDependencies(
     paths: ReadonlyArray<string>,
     options: Options<>,
   ): Promise<Result<MixedOutput>> {
     // Get a snapshot of the graph before the traversal.
     const dependenciesBefore = new Set(this.dependencies.keys());
+    const edgesBefore = getEdges(this);
     const modifiedPaths = new Set(files);
     // The mocks don't model file contents, but they do model virtual module
     // contents: a virtual module whose transform output key changes is
@@ -331,7 +353,14 @@ class TestGraph extends Graph<> {
     );
 
     // Mutate the graph and calculate a delta.
-    const delta = await super.traverseDependencies(paths, options);
+    let delta;
+    try {
+      delta = await super.traverseDependencies(paths, options);
+    } catch (error) {
+      // A failed traversal leaves the graph as it was.
+      expect(getEdges(this)).toEqual(edgesBefore);
+      throw error;
+    }
 
     for (const [path, keyBefore] of virtualKeysBefore) {
       const module = this.dependencies.get(path);
@@ -2647,6 +2676,114 @@ describe('edge cases', () => {
       deleted: new Set([]),
     });
   });
+
+  describe('re-adding modules collected as part of an unreachable cycle', () => {
+    beforeEach(async () => {
+      Actions.addDependency('/bar', '/foo');
+      files.clear();
+
+      /*
+                        ┌────────────┐
+                        ▼            │
+      ┌─────────┐     ┌──────┐     ┌──────┐
+      │ /bundle │ ──▶ │ /foo │ ──▶ │ /bar │
+      └─────────┘     └──────┘     └──────┘
+                        │
+                        │
+                        ▼
+                      ┌──────┐
+                      │ /baz │
+                      └──────┘
+      */
+      await graph.initialTraverseDependencies(options);
+    });
+
+    test('a new module depends on a module only the cycle kept alive', async () => {
+      Actions.createFile('/qux');
+      Actions.removeDependency('/bundle', '/foo');
+      Actions.addDependency('/bundle', '/qux');
+      Actions.addDependency('/qux', '/baz');
+
+      /*
+                        ┌────────────┐
+                        ▼            │
+      ┌─────────┐   / ┌──────┐     ┌──────┐
+      │ /bundle │ ┈/▷ │ /foo │ ──▶ │ /bar │
+      └─────────┘ /   └──────┘     └──────┘
+        ┃               │
+        ┃               │
+        ▼               ▼
+      ┏━━━━━━┓        ┌──────┐
+      ┃ /qux ┃ ━━━━━▶ │ /baz │
+      ┗━━━━━━┛        └──────┘
+      */
+      expect(
+        getPaths(await graph.traverseDependencies([...files], options)),
+      ).toEqual({
+        added: new Set(['/qux']),
+        modified: new Set(['/bundle']),
+        deleted: new Set(['/foo', '/bar']),
+      });
+    });
+
+    test('a failed commit that collected the cycle is rolled back', async () => {
+      class BadError extends Error {}
+
+      Actions.removeDependency('/bundle', '/foo');
+      Actions.addDependency('/bundle', '/bad');
+      transformOverrides.set('/bad', () => {
+        throw new BadError();
+      });
+
+      /*
+                        ┌────────────┐
+                        ▼            │
+      ┌─────────┐   / ┌──────┐     ┌──────┐
+      │ /bundle │ ┈/▷ │ /foo │ ──▶ │ /bar │
+      └─────────┘ /   └──────┘     └──────┘
+        ┃               │
+        ┃               │
+        ▼               ▼
+      ┏━━━━━━┓        ┌──────┐
+      ┃ /bad ┃        │ /baz │
+      ┗━━━━━━┛        └──────┘
+      ⚠ BadError
+      */
+      await expect(
+        graph.traverseDependencies([...files], options),
+      ).rejects.toThrow(BadError);
+    });
+
+    test('a failed commit that partially readded the cycle is rolled back', async () => {
+      class BazError extends Error {}
+
+      // Replace the edge to /foo with one under a different name, so that the
+      // cycle is unreachable until the new edge is added.
+      Actions.removeDependency('/bundle', '/foo');
+      Actions.addDependency('/bundle', '/foo', {name: 'foo-renamed'});
+      Actions.modifyFile('/baz');
+      transformOverrides.set('/baz', () => {
+        throw new BazError();
+      });
+
+      /*
+                        ┌────────────┐
+                        ▼         
```

---

### Incident Patch 2: `e0ad8ee9` (2026-12-10)
**Commit Message**: Graph: Fix crash when a module is released while its dependencies are removed (#2360)

When a build removes dependencies from a module, removing one can free the module itself, along with the rest of its dependencies. Currently `Graph` carries on and removes those a second time, which throws if one of them is an `import()` in a lazy graph: `Got unexpected undefined`, or `lazy: import bundle inverse references` when another module imports the same file.

For example, with `lazy: true`, one build that removes all three of these edges:

```
entry ──▶ a ◀──▶ b
          ┆
          ┆ import()
          ▽
          c
```

Once `entry -> a` is removed, only `b` imports `a`. Removing `a -> b` frees `b`, and with it `a` and its `import()` of `c`. Removing `a -> import(c)` again then gives back a reference that is already gone.

With this change the removals follow the module's current dependencies, so one that has already been removed isn't removed again.

Changelog:
```
 - **[Fix]**: Fix `Got unexpected undefined` on a lazy incremental build that removes a dependency cycle and an `import()` from one of its modules
```

Test plan:
New unit test, which fails without the change.

Fuzz (AI-dr

**File**: `packages/metro/src/DeltaBundler/Graph.js` (modified, +4/-1)
```diff
@@ -465,7 +465,10 @@ export class Graph<T = MixedOutput> {
 
     // Diff dependencies (1/3): remove dependencies that have changed or been removed.
     let dependenciesRemoved = false;
-    for (const [key, prevDependency] of previousDependencies) {
+    // Iterate the module's own copy, because removing a dependency may release
+    // this module, through a cycle, and with it the rest of its dependencies.
+    // Entries removed that way are skipped by the iteration.
+    for (const [key, prevDependency] of nextModule.dependencies) {
       const curDependency = currentDependencies.get(key);
       if (
         !curDependency ||
```

**File**: `packages/metro/src/DeltaBundler/__tests__/Graph-test.js` (modified, +104/-0)
```diff
@@ -2162,6 +2162,110 @@ describe('edge cases', () => {
       });
     });
 
+    test('removing the dependencies of a module that is released as they are removed', async () => {
+      Actions.addDependency('/bar', '/foo');
+      Actions.removeDependency('/foo', '/baz');
+      Actions.addDependency('/foo', '/baz', {
+        data: {
+          asyncType: 'async',
+        },
+      });
+
+      /*
+                        ┌────────────┐
+                        ▼            │
+      ┌─────────┐     ┌──────┐     ┌──────┐
+      │ /bundle │ ──▶ │ /foo │ ──▶ │ /bar │
+      └─────────┘     └──────┘     └──────┘
+                        :
+                        : async
+                        ▼
+                      ┌──────┐
+                      │ /baz │
+                      └──────┘
+      */
+      await graph.initialTraverseDependencies(localOptions);
+      files.clear();
+
+      // Removing /foo's edge to /bar releases /bar, which was all that held
+      // /foo once /bundle no longer depends on it.
+      Actions.removeDependency('/bundle', '/foo');
+      Actions.removeDependency('/foo', '/bar');
+      Actions.removeDependency('/foo', '/baz');
+
+      /*
+                        ┌────────────┐
+                        ▼            │
+      ┌─────────┐   / ┌──────┐   / ┌──────┐
+      │ /bundle │ ┈/▷ │ /foo │ ┈/▷ │ /bar │
+      └─────────┘ /   └──────┘ /   └──────┘
+                        :
+                       ─:─ async
+                        ▽
+                      ┌──────┐
+                      │ /baz │
+                      └──────┘
+      */
+      expect(
+        getPaths(await graph.traverseDependencies([...files], localOptions)),
+      ).toEqual({
+        added: new Set([]),
+        deleted: new Set(['/foo', '/bar']),
+        modified: new Set(['/bundle']),
+      });
+      expect([...graph.getModifiedModulesForDeletedPath('/baz')]).toEqual([]);
+    });
+
+    test('removing the dependencies of a released module leaves another import() of the same file', async () => {
+      Actions.addDependency('/bar', '/foo');
+      Actions.removeDependency('/foo', '/baz');
+      Actions.addDependency('/foo', '/baz', {data: {asyncType: 'async'}});
+      Actions.addDependency('/bundle', '/baz', {data: {asyncType: 'async'}});
+      /*
+                        ┌────────────┐
+                        ▼            │
+      ┌─────────┐     ┌──────┐     ┌──────┐
+      │ /bundle │ ──▶ │ /foo │ ──▶ │ /bar │
+      └─────────┘     └──────┘     └──────┘
+        :               :
+        : async         : async
+        :               ▼
+        :             ┌──────┐
+        └···········▶ │ /baz │
+                      └──────┘
+      */
+      await graph.initialTraverseDependencies(localOptions);
+      files.clear();
+
+      Actions.removeDependency('/bundle', '/foo');
+      Actions.removeDependency('/foo', '/bar');
+      Actions.removeDependency('/foo', '/baz');
+
+      /*
+                        ┌────────────┐
+                        ▼            │
+      ┌─────────┐   / ┌──────┐   / ┌──────┐
+      │ /bundle │ ┈/▷ │ /foo │ ┈/▷ │ /bar │
+      └─────────┘ /   └──────┘ /   └──────┘
+        :               :
+        : async        ─:─ async
+        :               ▽
+        :             ┌──────┐
+        └···········▶ │ /baz │
+                      └──────┘
+      */
+      expect(
+        getPaths(await graph.traverseDependencies([...files], localOptions)),
+      ).toEqual({
+        added: new Set(),
+        deleted: new Set(['/foo', '/bar']),
+        modified: new Set(['/bundle']),
+      });
+      expect([...graph.getModifiedModulesForDeletedPath('/baz')]).toEqual([
+        '/bundle',
+      ]);
+    });
+
     test('deleting the target of an async dependency retraverses its parent', async () => {
       Actions.removeDependency('/bundle', '/foo');
       Actions.addDependency('/bundle', '/foo', {
```

---

### Incident Patch 3: `8048e207` (2026-12-10)
**Commit Message**: Report a failed HMR entry point registration instead of crashing the server (#2366)

**File**: `packages/metro/src/HmrServer.js` (modified, +41/-12)
```diff
@@ -231,6 +231,14 @@ export default class HmrServer<TClient extends Client> {
     send([sendFn], {type: 'bundle-registered'});
   }
 
+  _sendRegistrationError(error: Error, sendFn: (data: string) => void): void {
+    // Report first: `formatBundlingError` can throw, and the error must be
+    // logged even then.
+    this._config.reporter.update({type: 'bundling_error', error});
+
+    send([sendFn], {type: 'error', body: formatBundlingError(error)});
+  }
+
   onClientMessage: (
     client: TClient,
     message: string | Buffer | ArrayBuffer | Array<Buffer>,
@@ -248,12 +256,31 @@ export default class HmrServer<TClient extends Client> {
     }
     if (data && data.type) {
       switch (data.type) {
-        case 'register-entrypoints':
-          return Promise.all(
-            data.entryPoints.map(entryPoint =>
-              this._registerEntryPoint(client, entryPoint, sendFn),
-            ),
+        case 'register-entrypoints': {
+          // The message is client input, and may not match its Flow type.
+          const {entryPoints} = data;
+          if (!Array.isArray(entryPoints)) {
+            this._sendRegistrationError(
+              new Error(
+                'Expected `entryPoints` to be an array of bundle URLs.',
+              ),
+              sendFn,
+            );
+            break;
+          }
+          // Handle each failure here: one entry point that fails must not
+          // stop the others from registering.
+          await Promise.all(
+            entryPoints.map(async entryPoint => {
+              try {
+                await this._registerEntryPoint(client, entryPoint, sendFn);
+              } catch (error) {
+                this._sendRegistrationError(error, sendFn);
+              }
+            }),
           );
+          break;
+        }
         case 'log':
           if (this._config.server.forwardClientLogs) {
             this._config.reporter.update({
@@ -291,13 +318,15 @@ export default class HmrServer<TClient extends Client> {
   onClientDisconnect: (client: TClient) => void = client => {
     client.revisionIds.forEach(revisionId => {
       const group = this._clientGroups.get(revisionId);
-      if (group != null) {
-        if (group.clients.size === 1) {
-          this._clientGroups.delete(revisionId);
-          group.unlisten();
-        } else {
-          group.clients.delete(client);
-        }
+      // `onClientError` disconnects a client whose socket may close later, so
+      // a client that has already left the group must not end it for others.
+      if (
+        group != null &&
+        group.clients.delete(client) &&
+        group.clients.size === 0
+      ) {
+        this._clientGroups.delete(revisionId);
+        group.unlisten();
       }
     });
   };
```

**File**: `packages/metro/src/__tests__/HmrServer-test.js` (modified, +194/-14)
```diff
@@ -28,10 +28,24 @@ const {
 
 jest.mock('../lib/transformHelpers', () => ({
   getResolveDependencyFn:
-    () => (from: string, to: TransformResultDependency) => ({
-      type: 'sourceFile',
-      filePath: `${require('node:path').resolve(from, to.name)}.js`,
-    }),
+    () => (from: string, to: TransformResultDependency) => {
+      if (to.name.includes('MissingEntryPoint')) {
+        const {
+          UnableToResolveError,
+        } = require('../node-haste/DependencyGraph/ModuleResolution');
+        // Not `from`: the error reads its origin path, and `/root` exists on
+        // Linux.
+        throw new UnableToResolveError(
+          '/origin/module.js',
+          to.name,
+          'test resolution error',
+        );
+      }
+      return {
+        type: 'sourceFile',
+        filePath: `${require('node:path').resolve(from, to.name)}.js`,
+      };
+    },
 }));
 
 jest.mock('../IncrementalBundler');
@@ -97,14 +111,15 @@ describe('HmrServer', () => {
     jest
       .spyOn(deltaBundlerMock, 'listen')
       .mockImplementation((graph, callback) => {
-        changeEventSource.on('change', (...args) => {
+        const listener = (...args: Array<$FlowFixMe>) => {
           const promise = callback(...args);
           changeHandlerPromises.add(promise);
           return promise;
-        });
+        };
+        changeEventSource.on('change', listener);
 
         return () => {
-          changeEventSource.removeListener('change', callback);
+          changeEventSource.removeListener('change', listener);
         };
       });
 
@@ -292,13 +307,23 @@ describe('HmrServer', () => {
     );
   });
 
-  test('should retrieve for relative urls without host and protocol', async () => {
-    expect(
-      connect('/hot?bundleEntry=EntryPoint.js&platform=ios', undefined, {
-        baseUrl: '',
-      }),
-    ).rejects.toThrowError(
-      'Expecting the request url to have a valid protocol, e.g. "http://", "https://", or "//"',
+  test('should send an error message for an entry point without a protocol', async () => {
+    const sendMessage = jest.fn();
+
+    await connect('/hot?bundleEntry=EntryPoint.js&platform=ios', sendMessage, {
+      baseUrl: '',
+    });
+
+    const messages = sendMessage.mock.calls.map(call => JSON.parse(call[0]));
+    expect(messages).toMatchObject([
+      {type: 'error', body: {type: 'InternalError'}},
+    ]);
+    expect(report).toHaveBeenCalledWith({
+      type: 'bundling_error',
+      error: expect.any(Error),
+    });
+    expect(messages[0].body.message).toContain(
+      report.mock.calls[0][0].error.message,
     );
   });
 
@@ -421,6 +446,161 @@ describe('HmrServer', () => {
     });
   });
 
+  test('should send an error message when an entry point cannot be resolved', async () => {
+    const sendMessage = jest.fn();
+
+    await connect(
+      '/hot?bundleEntry=MissingEntryPoint.js&platform=ios',
+      sendMessage,
+    );
+
+    const messages = sendMessage.mock.calls.map(call => JSON.parse(call[0]));
+    expect(messages).toMatchObject([
+      {
+        type: 'error',
+        body: {
+          type: 'UnableToResolveError',
+          errors: [
+            {description: expect.stringContaining('test resolution error')},
+          ],
+        },
+      },
+    ]);
+    expect(report).toHaveBeenCalledWith({
+      type: 'bundling_error',
+      error: expect.objectContaining({type: 'UnableToResolveError'}),
+    });
+  });
+
+  test('should send an error message when the initial build of the graph fails', async () => {
+    const sendMessage = jest.fn();
+    const transformError = new TransformError('test syntax error');
+    getRevisionByGraphIdMock.mockImplementationOnce(() =>
+      Promise.reject(transformError),
+    );
+
+    await connect('/hot?bundleEntry=EntryPoint.js&platform=ios', sendMessage);
+
+    const messages = sendMessage.mock.calls.map(call => JSON.parse(call[0]));
+    expect(messages).toMatchObject([
+      {
+        type: 'error',
+        body: {type: 'TransformError', message: 'test syntax error'},
+      },
+    ]);
+    expect(report).toHaveBeenCalledWith({
+      type: 'bundling_error',
+      error: transformError,
+    });
+  });
+
+  test('should report a registration error that cannot be formatted', async () => {
+    const error = new Error('test error without a stack');
+    error.stack = '';
+    getRevisionByGraphIdMock.mockImplementationOnce(() =>
+      Promise.reject(error),
+    );
+
+    await expect(
+      connect('/hot?bundleEntry=EntryPoint.js&platform=ios'),
+    ).rejects.toThrow();
+
+    expect(report).toHaveBeenCalledWith({type: 'bundling_error', error});
+  });
+
+  test('should send an error message when `entryPoints` is not an array', async () => {
+    const sendMessage = jest.fn();
+    const client = await hmrServer.onClientConnect(
+      'ws://localhost/hot',
+      sendMessage,
+    );
+
+    await hmrServer.onClientMessage(
+      client,
+      JSON.stringify({
+        t
```

**File**: `packages/metro/src/lib/__tests__/createWebsocketServer-test.js` (added, +80/-0)
```diff
@@ -0,0 +1,80 @@
+/**
+ * Copyright (c) Meta Platforms, Inc. and affiliates.
+ *
+ * This source code is licensed under the MIT license found in the
+ * LICENSE file in the root directory of this source tree.
+ *
+ * @flow strict-local
+ * @format
+ * @oncall react_native
+ */
+
+import createWebsocketServer from '../createWebsocketServer';
+import EventEmitter from 'node:events';
+
+jest.useRealTimers();
+
+class MockSocket extends EventEmitter {
+  close: JestMockFn<[number], void> = jest.fn();
+}
+
+const flushPromises = () => new Promise(resolve => setImmediate(resolve));
+
+describe('createWebsocketServer', () => {
+  let socket;
+
+  async function connect(
+    wss: ReturnType<typeof createWebsocketServer>,
+  ): Promise<void> {
+    socket = new MockSocket();
+    wss.emit('connection', socket, {url: '/hot'});
+    // The server listens to the socket once `onClientConnect` has resolved.
+    await flushPromises();
+  }
+
+  afterEach(() => {
+    // Clears the keep-alive interval.
+    socket.emit('close');
+  });
+
+  test('passes a rejection from onClientMessage to onClientError and closes the socket', async () => {
+    const client = {};
+    const error = new Error('test message error');
+    const onClientError = jest.fn();
+    await connect(
+      createWebsocketServer({
+        websocketServer: {
+          onClientConnect: async () => client,
+          onClientMessage: async () => {
+            throw error;
+          },
+          onClientError,
+        },
+      }),
+    );
+
+    socket.emit('message', 'test message');
+    await flushPromises();
+
+    expect(onClientError).toHaveBeenCalledWith(client, error);
+    expect(socket.close).toHaveBeenCalledWith(1011);
+  });
+
+  test('closes the socket when onClientMessage rejects and there is no onClientError', async () => {
+    await connect(
+      createWebsocketServer({
+        websocketServer: {
+          onClientConnect: async () => ({}),
+          onClientMessage: async () => {
+            throw new Error('test message error');
+          },
+        },
+      }),
+    );
+
+    socket.emit('message', 'test message');
+    await flushPromises();
+
+    expect(socket.close).toHaveBeenCalledWith(1011);
+  });
+});
```

**File**: `packages/metro/src/lib/createWebsocketServer.js` (modified, +10/-3)
```diff
@@ -84,9 +84,16 @@ export default function createWebsocketServer<TClient>({
       connected = false;
     });
 
-    ws.on('message', message => {
-      websocketServer.onClientMessage &&
-        websocketServer.onClientMessage(client, message, sendFn);
+    ws.on('message', async message => {
+      try {
+        await websocketServer.onClientMessage?.(client, message, sendFn);
+      } catch (error) {
+        // Don't let a failed message become an unhandled rejection, which
+        // would exit the process. Close the socket, because the service may
+        // have stopped serving this client.
+        websocketServer.onClientError?.(client, error);
+        ws.close(1011);
+      }
     });
   });
 
```

#### Recent Merged Pull Requests:
- **PR #2397** (2026-12-11): Name unnamed function type parameters in node-test.js (@SamChou19815)
- **PR #2396** (2026-12-11): Upgrade Flow parser tooling to 0.346.0 (@SamChou19815)
- **PR #2386** (closed): Generate scenarios: projects, configurations and edits (#2386) (@motiz88)
- **PR #2374** (2026-12-10): metro-file-map: Treat unreadable files (EACCES) as missing (@robhogan)
- **PR #2372** (2026-12-11): Incremental resolution: Add a resolution cache that reports invalidated modules (@robhogan)
- **PR #2371** (2026-12-11): Incremental resolution: Add an index of resolution observations (@robhogan)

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

## X. Graph: Fix crash when a collected cycle is needed again in the same build

**RULE**:
When implementing operations in `packages/metro/src/DeltaBundler/Graph.js`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in react/metro. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `a3fd08ab`: Graph: Fix crash when a collected cycle is needed again in the same build. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing JavaScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `packages/metro/src/DeltaBundler/Graph.js`.

**VERIFIED IMPLEMENTATION PATTERN**:
```javascript
// Verified production-grade fix pattern:
      // Restore every module we have a base snapshot of: modified modules,
      // and unmodified modules that were freed, which may since have been
      // partially readded.
      for (const path of delta.baseModuleData.keys()) {
        const module = this.dependencies.get(path);
        this._recursivelyCommitModule(path, rollbackDelta, internalOptions);
  // Before freeing a module, take a snapshot of the data we might need to
  // reintroduce it to the graph later in this commit, or to roll back.
  _snapshotBeforeFree(module: Module<T>, delta: Delta<T>) {
    if (
      !delta.updatedModuleData.has(module.path) &&
      !delta.baseModuleData.has(module.path)
    ) {
      // As it is not already present in updatedModuleData we can infer the
      // module has not been modified, so the transform output and dependencies
      // we copy here are current.
      delta.baseModuleData.set(module.path, this._moduleSnapshot(module));
    }
  }

    this._snapshotBeforeFree(module, delta);
          this._snapshotBeforeFree(module, delta);
    const unreachableModules: Array<Module<T>> = [];
      this._collectWhite(module, unreachableModules, options);
    }
    // Snapshot every
```

**NEGATIVE CONSTRAINT**:
```javascript
// Induced defect failure mode:
      for (const modified of modifiedPathsInBaseGraph) {
        const module = this.dependencies.get(modified);
        this._recursivelyCommitModule(modified, rollbackDelta, internalOptions);
    if (
      !delta.updatedModuleData.has(module.path) &&
      !delta.baseModuleData.has(module.path)
    ) {
      // Before releasing a module, take a snapshot of the data we might need
      // to reintroduce it to the graph later in this commit. As it is not
      // already present in updatedModuleData we can infer it has not been modified,
      // so the transform output and dependencies we copy here are current.
      delta.baseModuleData.set(module.path, this._moduleSnapshot(module));
    }
      this._collectWhite(module, delta);
  _collectWhite(module: Module<T>, delta: Delta<T>) {
      for (const dependency of module.dependencies.values()) {
        if (!isResolvedDependency(dependency)) {
          continue;
        }
        const childModule = this.dependencies.get(dependency.absolutePath);
        // The child may already have been collected.
        if (childModule) {
          this._collectWhite(childModule, delta);
        }
      this._fre
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `a3fd08ab` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
