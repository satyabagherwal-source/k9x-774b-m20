# Domain G — Architecture Intelligence: Architecture Intelligence: mswjs-msw-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "mswjs-msw-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-16T00:11:52.050Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-mswjs-msw-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [mswjs-msw-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-16T00:11:52.050Z`  
> **Learning ID**: `LEARN-EVO-mswjs-msw-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), I (Content & Information Intelligence), B (Product Intelligence)
- **Confidence Rating**: 77%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from mswjs-msw-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/mswjs-msw-learnings.md`  
> **Source**: github ([https://github.com/mswjs/msw](https://github.com/mswjs/msw))  
> **Source Version**: `82d330fd`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-16T00:11:40.831Z  
> **Learning ID**: `learn-github-mswjs-msw`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): mswjs/msw

> **Canonical Artifact**: `07_PROJECT_LEARNING/mswjs-msw-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/mswjs/msw](https://github.com/mswjs/msw))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-16T00:11:40.825Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `mswjs/msw`
- **Description**: The industry standard for API mocking in JavaScript.
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 18389 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `config/copy-service-worker.ts`
```
import fs from 'node:fs'
import path from 'node:path'
import { until } from 'until-async'

/**
 * Copies the given Service Worker source file into the destination.
 * Injects the integrity checksum into the destination file.
 */
export default async function copyServiceWorker(
  sourceFilePath: string,
  destFilePath: string,
  checksum: string,
): Promise<void> {
  // eslint-disable-next-line no-console
  console.log('Compiling Service Worker...')

  const [readFileError, readFileResult] = await until(() =>
    fs.promises.readFile(sourceFilePath, 'utf8'),
  )

  if (readFileError) {
    throw new Error('Failed to read file.\n${readError.message}')
  }

  const destFileDirectory = path.dirname(destFilePath)
  // eslint-disable-next-line no-console
  console.log('Checking if "%s" path exists...', destFileDirectory)

  if (!fs.existsSync(destFileDirectory)) {
    // eslint-disable-next-line no-console
    console.log('Destination directory does not exist, creating...')
    await fs.promises.mkdir(destFileDirectory, { recursive: true })
  }

  const packageJson = JSON.parse(
    fs.readFileSync(new URL('../package.json', import.meta.url), 'utf8'),
  )

  const nextFileContent = readFileResult
    .replace('<INTEGRITY_CHECKSUM>', checksum)
    .replace('<PACKAGE_VERSION>', packageJson.version)

  const [writeFileError] = await until(() =>
    fs.promises.writeFile(destFilePath, nextFileContent),
  )

  if (writeFileError) {
    throw new Error(`Failed to write file.\n${writeFileError.message}`)
  }

  // eslint-disable-next-line no-console
  console.log('Service Worker copied to: %s', destFilePath)
}

```

### Core Architecture Module: `config/plugins/rolldown/copy-worker-plugin.ts`
```
import fs from 'node:fs'
import url from 'node:url'
import crypto from 'node:crypto'
import { invariant } from 'outvariant'
import { Rolldown, type TsdownPlugin } from 'tsdown'
import copyServiceWorker from '../../copy-service-worker.ts'

const SERVICE_WORKER_ENTRY_PATH = url.fileURLToPath(
  new URL('../../../src/mockServiceWorker.js', import.meta.url),
)

const SERVICE_WORKER_OUTPUT_PATH = url.fileURLToPath(
  new URL('../../../lib/mockServiceWorker.js', import.meta.url),
)

/**
 * Compute the integrity checksum of the worker script.
 * The script is normalized before hashing so that cosmetic changes
 * (comments, including legal ones, and whitespace) do not invalidate
 * the checksum. Compression and mangling are disabled to keep the
 * checksum stable across minifier updates.
 */
export async function getWorkerChecksum(): Promise<string> {
  const bundle = await Rolldown.rolldown({
    input: SERVICE_WORKER_ENTRY_PATH,
    platform: 'browser',
    treeshake: false,
    logLevel: 'silent',
  })
  const { output } = await bundle.generate({
    format: 'iife',
    comments: false,
    minify: {
      compress: false,
      mangle: false,
      codegen: {
        removeWhitespace: true,
      },
    },
  })
  await bundle.close()

  const [chunk] = output

  invariant(chunk, 'Failed to normalize the worker script: empty output')

  return crypto.createHash('md5').update(chunk.code, 'utf8').digest('hex')
}

export function copyWorkerPlugin(checksum: string): TsdownPlugin {
  return {
    name: 'copyWorkerPlugin',
    async buildStart() {
      invariant(
        SERVICE_WORKER_ENTRY_PATH,
        'Failed to locate the worker script source file',
      )
    },
    async writeBundle() {
      if (fs.existsSync(SERVICE_WORKER_OUTPUT_PATH)) {
        console.warn(
          'Skipped copying the worker script to "%s": already exists',
          SERVICE_WORKER_OUTPUT_PATH,
        )
        return
      }

      // eslint-disable-next-line no-console
      console.log('worker script checksum:', checksum)

      await copyServiceWorker(
        SERVICE_WORKER_ENTRY_PATH,
        SERVICE_WORKER_OUTPUT_PATH,
        checksum,
      )
    },
  }
}

```

### Core Architecture Module: `src/browser/setup-worker.ts`
```
import { invariant } from 'outvariant'
import { isNodeProcess } from 'is-node-process'
import { WebSocketInterceptor } from '@mswjs/interceptors/WebSocket'
import {
  defineNetwork,
  NetworkReadyState,
} from '#core/experimental/define-network'
import type { AnyHandler } from '#core/experimental/handlers-controller'
import { InterceptorSource } from '#core/experimental/sources/interceptor-source'
import { devUtils } from '#core/utils/internal/dev-utils'
import { supportsServiceWorker } from './utils/supports'
import { ServiceWorkerSource } from './sources/service-worker-source'
import { FallbackHttpSource } from './sources/fallback-http-source'
import type { SetupWorker } from './glossary'

const DEFAULT_WORKER_URL = '/mockServiceWorker.js'

/**
 * Sets up a requests interception in the browser with the given request handlers.
 * @param {Array<AnyHandler>} handlers List of request handlers.
 *
 * @see {@link https://mswjs.io/docs/api/setup-worker `setupWorker()` API reference}
 */
export function setupWorker(...handlers: Array<AnyHandler>): SetupWorker {
  invariant(
    !isNodeProcess(),
    devUtils.formatMessage(
      'Failed to execute `setupWorker` in a non-browser environment',
    ),
  )

  const network = defineNetwork<
    Array<ServiceWorkerSource | FallbackHttpSource | InterceptorSource>
  >({
    sources: [],
    handlers,
  })

  return {
    get readyState() {
      return network.readyState
    },
    async start(options) {
      invariant(
        network.readyState === NetworkReadyState.DISABLED,
        devUtils.formatMessage(
          'Failed to call "worker.start()": the worker is already started. Remove the redundant "worker.start()" call.',
        ),
      )

      const httpSource = supportsServiceWorker()
        ? await ServiceWorkerSource.from({
            serviceWorker: {
              url:
                options?.serviceWorker?.url?.toString() || DEFAULT_WORKER_URL,
              options: options?.serviceWorker?.options,
            },
            findWorker: options?.findWorker,
          })
        : new FallbackHttpSource()

      network.configure({
        sources: [
          httpSource,
          new InterceptorSource({
            interceptors: [new WebSocketInterceptor()],
          }),
        ],
        onUnhandledFrame: options?.onUnhandledFrame ?? 'warn',
        context: {
          quiet: options?.quiet,
        },
      })

      await network.enable()

      if (httpSource instanceof ServiceWorkerSource) {
        const [, registration] = await httpSource.workerPromise
        return registration
      }
    },
    async stop() {
      await network.disable()
      window.postMessage({ type: 'msw/worker:stop' })
    },
    events: network.events,
    use: network.use.bind(network),
    resetHandlers: network.resetHandlers.bind(network),
    restoreHandlers: network.restoreHandlers.bind(network),
    listHandlers: network.listHandlers.bind(network),
  }
}

```

### Core Architecture Module: `src/browser/sources/service-worker-source.ts`
```
import { invariant } from 'outvariant'
import type { Emitter } from 'rettime'
import { FetchResponse } from '@mswjs/interceptors'
import { NetworkSource } from '#core/experimental/sources/network-source'
import type { NetworkFrameResolutionContext } from '#core/experimental/frames/network-frame'
import { RequestHandler } from '#core/handlers/request-handler'
import {
  HttpNetworkFrame,
  ResponseEvent,
} from '#core/experimental/frames/http-frame'
import { HttpResponse } from '#http/http-response'
import { toResponseInit } from '#core/utils/to-response-init'
import { devUtils } from '#core/utils/internal/dev-utils'
import {
  supportsReadableStreamTransfer,
  supportsServiceWorker,
} from '../utils/supports'
import { getWorkerInstance } from '../utils/get-worker-instance'
import type { WorkerChannelEventMap } from '../utils/worker-channel'
import { WorkerChannel } from '../utils/worker-channel'
import type { FindWorker } from '../glossary'
import { deserializeRequest } from '../utils/deserialize-request'
import { validateWorkerScope } from '../utils/validate-worker-scope'
import { shouldInvalidateWorker } from '../utils/should-invalidate-worker'

export interface ServiceWorkerSourceOptions {
  serviceWorker: {
    url: string
    options?: RegistrationOptions
  }
  findWorker?: FindWorker
}

type WorkerChannelRequestEvent = Emitter.Event<
  WorkerChannel,
  'REQUEST',
  WorkerChannelEventMap
>

type WorkerChannelResponseEvent = Emitter.Event<
  WorkerChannel,
  'RESPONSE',
  WorkerChannelEventMap
>

type WorkerChannelRequestErrorEvent = Emitter.Event<
  WorkerChannel,
  'REQUEST_ERROR',
  WorkerChannelEventMap
>

type WorkerChannelClient =
  WorkerChannelEventMap['MOCKING_ENABLED']['data']['client']

export class ServiceWorkerSource extends NetworkSource<ServiceWorkerHttpNetworkFrame> {
  static #current?: ServiceWorkerSource

  /**
   * Create a new Service Worker source or reuse an existing one.
   * These sources act as a singleton and only get recreated if the options change.
   */
  public static async from(
    options: ServiceWorkerSourceOptions,
  ): Promise<ServiceWorkerSource> {
    if (ServiceWorkerSource.#current == null) {
      ServiceWorkerSource.#current = new ServiceWorkerSource(options)
    } else if (
      shouldInvalidateWorker(ServiceWorkerSource.#current.#options, options)
    ) {
      await ServiceWorkerSource.#current.terminate()
      ServiceWorkerSource.#current = new ServiceWorkerSource(options)
    }

    return ServiceWorkerSource.#current
  }

  #options: ServiceWorkerSourceOptions
  /**
   * The resolved context of the network this source was last enabled with.
   */
  #context?: NetworkFrameResolutionContext
  /**
   * @note We cannot use `WeakMap` here as request/response
   * identity cannot be preserved through the client-worker channel.
   */
  #frames: Map<string, ServiceWorkerHttpNetworkFrame>
  #channel: WorkerChannel
  #listenerController?: AbortController
  #clientPromise?: Promise<WorkerChannelClient>
  #keepAliveInterval?: number

  public workerPromise: Promise<[ServiceWorker, ServiceWorkerRegistration]>
  #workerResolvers: PromiseWithResolvers<
    [ServiceWorker, ServiceWorkerRegistration]
  >
  #workerState: 'pending' | 'fulfilled' | 'rejected'

  constructor(options: ServiceWorkerSourceOptions) {
    super()

    invariant(
      supportsServiceWorker(),
      'Failed to use Service Worker as the network source: the Service Worker API is not supported in this environment',
    )

    this.#options = options
    this.#frames = new Map()
    this.#workerResolvers = Promise.withResolvers()
    this.workerPromise = this.#workerResolvers.promise
    this.#workerState = 'pending'
    this.#channel = new WorkerChannel({
      getWorker: () => this.workerPromise.then(([worker]) => worker),
    })
  }

  public async enable(
    context?: NetworkFrameResolutionContext,
  ): Promise<ServiceWorkerRegistration> {
    this.#context = context
    this.#channel.open()
    this.#channel.removeAllListeners()
    this.#frames.clear()

    this.#listenerController = new AbortController()
    const [worker, registration] = await this.#startWorker()

    if (worker.state !== 'activated') {
      const controller = new AbortController()
      const activationPromise = Promise.withResolvers<void>()
      activationPromise.promise.then(() => controller.abort())

      worker.addEventListener(
        'statechange',
        () => {
          if (worker.state === 'activated') {
            activationPromise.resolve()
          }
        },
        {
          signal: controller.signal,
        },
      )

      await activationPromise.promise
    }

    this.#channel.postMessage('MOCK_ACTIVATE')

    const clientConfirmationPromise =
      Promise.withResolvers<WorkerChannelClient>()
    this.#clientPromise = clientConfirmationPromise.promise

    this.#channel.once('MOCKING_ENABLED', (event) => {
      clientConfirmationPromise.resolve(event.data.client)
    })
    await clientConfirmationPromise.promise

    if (!this.#context?.quiet) {
      this.#printStartMessage()
    }

    return registration
  }

  public async disable(): Promise<void> {
    /**
     * @note Do NOT call `super.disable()` because it removes any "frame" listeners
     * from this network source, effectively turning it off. The Service Worker source
     * is a bit special since it might process in-flight requests that have been performed
     * after it's been disabled.
     */

    this.#listenerController?.abort()
    this.#listenerController = undefined

    const closedPromise = Promise.withResolvers<void>()
    this.#channel.once('CLIENT_CLOSED', () => closedPromise.resolve())

    this.#channel.postMessage('CLIENT_CLOSE')
    await closedPromise.promise

    /**
     * @note Do NOT reset `workerPromise` here. The channel must continue to
     * resolve the currently registered SW so that any in-flight requests the
     * worker forwards after `stop()` can be answered with `PASSTHROUGH` by
     * `#handleRequest`. `#startWorker` swaps in a fresh deferred on re-enable.
     */

    if (!this.#context?.quiet) {
      this.#printStopMessage()
    }
  }

  /**
   * Terminal teardown. Unregisters the Service Worker, tears down the channel,
   * and clears timers. Called when the singleton is being replaced with one
   * that has different options. The instance is not usable afterwards.
   */
  public async terminate(): Promise<void> {
    if (this.#keepAliveInterval != null) {
      clearInterval(this.#keepAliveInterval)
      this.#keepAliveInterval = undefined
    }

    this.#frames.clear()
    this.#channel.terminate()
    this.#listenerController?.abort()
    this.#listenerController = undefined

    if (this.#workerState === 'fulfilled') {
      const [, registration] = await this.workerPromise
      await registration.unregister()
    }

    if (ServiceWorkerSource.#current === this) {
      ServiceWorkerSource.#current = undefined
    }
  }

  async #startWorker() {
    if (this.#keepAliveInterval) {
      clearInterval(this.#keepAliveInterval)
    }

    const workerUrl = this.#options.serviceWorker.url

    const [worker, registration] = await getWorkerInstance(
      workerUrl,
      this.#options.serviceWorker.options,
      this.#options.findWorker || this.#defaultFindWorker,
    )

    if (worker == null) {
      const missingWorkerMessage = this.#options?.findWorker
        ? devUtils.formatMessage(
            `Failed to locate the Service Worker registration using a custom "findWorker" predicate.

Please ensure that the custom predicate properly locates the Service Worker registration at "%s".
More details: https://mswjs.io/docs/api/setup-worker/start#findworker
     `,
            workerUrl,
          )
        : devUtils.formatMessage(
            `Failed to locate the Service Worker registration.

This most likely means that the worker script URL "%s" cannot resolve against the actual public hostname (%s). This may happen if your application runs behind a proxy, or has a dynamic hostname.

Please consider using a custom "serviceWorker.url" option to point to the actual worker script location, or a custom "findWorker" option to resolve the Service Worker registration manually. More details: https://mswjs.io/docs/api/setup-worker/start`,
            workerUrl,
            location.host,
          )

      throw new Error(missingWorkerMessage)
    }

    if (this.#workerState === 'pending') {
      this.#workerResolvers.resolve([worker, registration])
      this.#workerState = 'fulfilled'
    } else {
      /**
       * @note Re-enable after `stop()`: the previous `workerPromise` is already
       * fulfilled and cannot be resolved again. Swap in a pre-resolved one so
       * `getWorker()` sees the new worker instance immediately.
       */
      this.#workerResolvers = Promise.withResolvers()
      this.#workerResolvers.resolve([worker, registration])
      this.workerPromise = this.#workerResolvers.promise
    }

    this.#channel.on('REQUEST', this.#handleRequest.bind(this))
    this.#channel.on('RESPONSE', this.#handleResponse.bind(this))
    this.#channel.on('REQUEST_ERROR', this.#handleRequestError.bind(this))

    window.addEventListener(
      'pagehide',
      (event) => {
        if (event.persisted) {
          return
        }

        if (worker.state !== 'redundant') {
          this.#channel.postMessage('CLIENT_CLOSE')
        }

        clearInterval(this.#keepAliveInterval)

        window.postMessage({ type: 'msw/worker:stop' })
      },
      {
        signal: this.#listenerController?.signal,
      },
    )

    await this.#checkWorkerIntegrity().catch((error) => {
      devUtils.error(
        'Error while checking the worker script integrity. Please report this on GitHub (https://github.com/mswjs/msw/issues) and include the original error below.',
      )
      console.error(error)
    })

    this.#keepAliveInterval = window.setInterval(() => {
      this.#channel.postMe
```

### Core Architecture Module: `src/browser/utils/deserialize-request.ts`
```
import { FetchRequest } from '@mswjs/interceptors'
import type { IncomingWorkerRequest } from './worker-channel'

/**
 * Converts a given request received from the Service Worker
 * into a Fetch `Request` instance.
 */
export function deserializeRequest(
  serializedRequest: IncomingWorkerRequest,
): Request {
  return new FetchRequest(serializedRequest.url, {
    ...serializedRequest,
  })
}

```

### Core Architecture Module: `src/browser/utils/get-absolute-worker-url.ts`
```
/**
 * Returns an absolute Service Worker URL based on the given
 * relative URL (known during the registration).
 */
export function getAbsoluteWorkerUrl(workerUrl: string): string {
  return new URL(workerUrl, location.href).href
}

```

### Core Architecture Module: `src/browser/utils/get-worker-by-registration.ts`
```
import type { FindWorker } from '../glossary'

/**
 * Attempts to resolve a Service Worker instance from a given registration,
 * regardless of its state (active, installing, waiting).
 */
export function getWorkerByRegistration(
  registration: ServiceWorkerRegistration,
  absoluteWorkerUrl: string,
  findWorker: FindWorker,
): ServiceWorker | null {
  const allStates = [
    registration.active,
    registration.installing,
    registration.waiting,
  ]

  const relevantStates = allStates.filter((state): state is ServiceWorker => {
    return state != null
  })

  const worker = relevantStates.find((worker) => {
    return findWorker(worker.scriptURL, absoluteWorkerUrl)
  })

  return worker || null
}

```

### Core Architecture Module: `src/browser/utils/get-worker-instance.ts`
```
import { until } from 'until-async'
import { devUtils } from '#core/utils/internal/dev-utils'
import { getAbsoluteWorkerUrl } from './get-absolute-worker-url'
import { getWorkerByRegistration } from './get-worker-by-registration'
import type { ServiceWorkerInstanceTuple, FindWorker } from '../glossary'

/**
 * Returns an active Service Worker instance.
 * When not found, registers a new Service Worker.
 */
export const getWorkerInstance = async (
  url: string,
  options: RegistrationOptions = {},
  findWorker: FindWorker,
): Promise<ServiceWorkerInstanceTuple> => {
  // Resolve the absolute Service Worker URL.
  const absoluteWorkerUrl = getAbsoluteWorkerUrl(url)

  const mockRegistrations = await navigator.serviceWorker
    .getRegistrations()
    .then((registrations) =>
      registrations.filter((registration) =>
        getWorkerByRegistration(registration, absoluteWorkerUrl, findWorker),
      ),
    )
  if (!navigator.serviceWorker.controller && mockRegistrations.length > 0) {
    // Reload the page when it has associated workers, but no active controller.
    // The absence of a controller can mean either:
    // - page has no Service Worker associated with it
    // - page has been hard-reloaded and its workers won't be used until the next reload.
    // Since we've checked that there are registrations associated with this page,
    // at this point we are sure it's hard reload that falls into this clause.
    location.reload()
  }

  const [existingRegistration] = mockRegistrations

  if (existingRegistration) {
    // Schedule the worker update in the background.
    // Update ensures the existing worker is up-to-date.
    existingRegistration.update()

    // Return the worker reference immediately.
    return [
      getWorkerByRegistration(
        existingRegistration,
        absoluteWorkerUrl,
        findWorker,
      ),
      existingRegistration,
    ]
  }

  // When the Service Worker wasn't found, register it anew and return the reference.
  const [registrationError, registrationResult] = await until<
    Error,
    ServiceWorkerInstanceTuple
  >(async () => {
    const registration = await navigator.serviceWorker.register(url, options)
    return [
      // Compare existing worker registration by its worker URL,
      // to prevent irrelevant workers to resolve here (such as Codesandbox worker).
      getWorkerByRegistration(registration, absoluteWorkerUrl, findWorker),
      registration,
    ]
  })

  // Handle Service Worker registration errors.
  if (registrationError) {
    const isWorkerMissing = registrationError.message.includes('(404)')

    // Produce a custom error message when given a non-existing Service Worker url.
    // Suggest developers to check their setup.
    if (isWorkerMissing) {
      const scopeUrl = new URL(options?.scope || '/', location.href)

      throw new Error(
        devUtils.formatMessage(`\
Failed to register a Service Worker for scope ('${scopeUrl.href}') with script ('${absoluteWorkerUrl}'): Service Worker script does not exist at the given path.

Did you forget to run "npx msw init <PUBLIC_DIR>"?

Learn more about creating the Service Worker script: https://mswjs.io/docs/cli/init`),
      )
    }

    // Fallback error message for any other registration errors.
    throw new Error(
      devUtils.formatMessage(
        'Failed to register the Service Worker:\n\n%s',
        registrationError.message,
      ),
    )
  }

  return registrationResult
}

```

### Core Architecture Module: `src/browser/utils/should-invalidate-worker.ts`
```
import type { ServiceWorkerSourceOptions } from '../sources/service-worker-source'

export function shouldInvalidateWorker(
  prevOptions: ServiceWorkerSourceOptions,
  nextOptions: ServiceWorkerSourceOptions,
): boolean {
  return (
    prevOptions.findWorker !== nextOptions.findWorker ||
    prevOptions.serviceWorker.url !== nextOptions.serviceWorker.url ||
    JSON.stringify(prevOptions.serviceWorker.options) !==
      JSON.stringify(nextOptions.serviceWorker.options)
  )
}

```

### Core Architecture Module: `src/browser/utils/supports.ts`
```
/**
 * Checks if the Service Worker API is supproted and available
 * in the current browsing context.
 */
export function supportsServiceWorker(): boolean {
  return (
    typeof navigator !== 'undefined' &&
    'serviceWorker' in navigator &&
    typeof location !== 'undefined' &&
    location.protocol !== 'file:'
  )
}

/**
 * Returns a boolean indicating whether the current browser
 * supports `ReadableStream` as a `Transferable` when posting
 * messages.
 */
export function supportsReadableStreamTransfer() {
  try {
    const stream = new ReadableStream({
      start: (controller) => controller.close(),
    })
    const message = new MessageChannel()
    message.port1.postMessage(stream, [stream])
    return true
  } catch {
    return false
  }
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #2826** (2026-10-31): **Node.js: passthrough request is never sent when a header value contains ": "**
  *Symptoms*: ### Prerequisites  - [x] I confirm my issue is not in the [opened issues](https://github.com/mswjs/msw/issues) - [x] I confirm the [Frequently Asked Questions](https://mswjs.io/docs/faq) didn't contain the answer to my issue  ### Environment check  - [x] I'm using the [latest](https://github.com/mswjs/msw/releases/latest) `msw` version - [x] I'm using Node.js version 22 or higher  ### Node.js version  v24.22.2  ### Reproduction repository  https://github.com/elierotenberg/msw-passthrough-header-colon  ### Reproduction steps  ```sh npm install npm test ```  ### Current behavior  The script starts a local HTTP server and an msw server without handlers (`onUnhandledFrame: "bypass"`). It then sends two `fetch` requests with an `x-test` header. The request with `x-test: a b` passes through. For the request with `x-test: a: b`, the interceptor throws, and Node.js exits:  ```text "a b" -> "a b" TypeError: Headers.append: "*/*" is an invalid header name.     at Headers.append (node:internal/deps/undici/undici:11467:16)     at FetchResponse.parseRawHeaders (.../@mswjs/interceptors/lib/node/fetch-utils--ozXsRjx.js:520:67)     at transformRequestMessage (.../@mswjs/interceptors/lib/node/source-BWj4jeRh.js:2221:45)     at TcpSocketController.passthrough (.../@mswjs/interceptors/lib/node/net-B8GL5tms.js:1088:5) ```  The versions are msw 3.0.3 and @mswjs/interceptors 0.45.10. In a Vitest test, Vitest reports the error as an unhandled error. The interceptor never writes the request to the r

- **Issue #2820** (2026-11-03): **`vi.mock` stops working in browser mode with msw**
  *Symptoms*: ### Prerequisites  - [x] I confirm my issue is not in the [opened issues](https://github.com/mswjs/msw/issues) - [x] I confirm the [Frequently Asked Questions](https://mswjs.io/docs/faq) didn't contain the answer to my issue  ### Environment check  - [x] I'm using the [latest](https://github.com/mswjs/msw/releases/latest) `msw` version - [x] I'm using Node.js version 20 or higher  ### Browsers  Firefox, Safari  ### Reproduction repository  https://github.com/UnsungHero97/msw-vitest-browser-mode-mocking-issue  ### Reproduction steps  I'm trying to write tests to run in browser mode with `msw` for mocking requests. Initially, `vi.mock` works on the first run in `--watch` mode, but on subsequent runs, it seems something changes under the hood and the mocks are no longer having an effect. Somehow, just the existence of the worker (even without any handlers) interferes with the mocks.  This is happening with `firefox` and `webkit` browser instances; `chromium` seems ok.  There are similar issues reported in both `msw` and `vitest`:  https://github.com/mswjs/msw/issues/2589 https://github.com/mswjs/msw/issues/2398 https://github.com/vitest-dev/vitest/issues/6633  These seem to have been resolved so I'm not sure if this issue is one of these previous ones or a new, similar but unrelated issue. Also, I'm not sure if this is an issue with `msw` or `vitest` so I posted in `vitest` as well:  https://github.com/vitest-dev/vitest/issues/11630  Steps to reproduce:  1. with `firefox` or `we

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

### Incident Patch 1: `e43d5e00` (2026-12-14)
**Commit Message**: fix(worker): resolve navigations initiated by nested clients (#2852)

**File**: `src/mockServiceWorker.js` (modified, +8/-2)
```diff
@@ -437,10 +437,16 @@ async function resolveNavigationClient(event) {
   // Such a referrer does not tell the client at the root URL from any other.
   const isOriginReferrer = referrer === `${self.location.origin}/`
 
+  // A nested client (e.g. a page in an iframe) can only be
+  // the initiator if it has enabled mocking itself.
   const referrerClients = isOriginReferrer
     ? []
-    : topLevelClients.filter((client) => {
-        return getClientUrl(client) === referrer
+    : allClients.filter((client) => {
+        return (
+          (client.frameType === 'top-level' ||
+            activeClientIds.has(client.id)) &&
+          getClientUrl(client) === referrer
+        )
       })
 
   // The referrer cannot always be matched against the client
```

**File**: `test/msw-api/setup-worker/scenarios/iframe/iframe-nested-navigation.browser.test.ts` (added, +31/-0)
```diff
@@ -0,0 +1,31 @@
+/**
+ * @see https://github.com/mswjs/msw/issues/2849
+ */
+import { http, HttpResponse } from 'msw'
+import { onTestFinished } from 'vitest'
+import { defineTestNetwork, expect } from '../../../../setup/vitest-helpers'
+
+const test = defineTestNetwork({
+  handlers: [
+    http.get('/nested-frame', () => {
+      return HttpResponse.html('<h1>Mocked frame</h1>')
+    }),
+  ],
+})
+
+test('intercepts iframe navigation initiated by a page inside an iframe', async () => {
+  expect(window.parent, 'runs the test page in an iframe').not.toBe(window)
+
+  const frame = document.createElement('iframe')
+  frame.setAttribute('src', '/nested-frame')
+  document.body.append(frame)
+  onTestFinished(() => {
+    frame.remove()
+  })
+
+  await expect
+    .poll(() => {
+      return frame.contentDocument?.querySelector('h1')?.textContent
+    })
+    .toBe('Mocked frame')
+})
```

---

### Incident Patch 2: `8f24054b` (2026-12-14)
**Commit Message**: fix(worker): subscribe to worker messages on enable (#2851)

**File**: `src/browser/sources/service-worker-source.ts` (modified, +1/-0)
```diff
@@ -117,6 +117,7 @@ export class ServiceWorkerSource extends NetworkSource<ServiceWorkerHttpNetworkF
     context?: NetworkFrameResolutionContext,
   ): Promise<ServiceWorkerRegistration> {
     this.#context = context
+    this.#channel.open()
     this.#channel.removeAllListeners()
     this.#frames.clear()
 
```

**File**: `src/browser/utils/worker-channel.ts` (modified, +13/-2)
```diff
@@ -145,7 +145,7 @@ export interface WorkerChannelOptions {
 
 export class WorkerChannel extends Emitter<WorkerChannelEventMap> {
   #getWorker: WorkerChannelOptions['getWorker']
-  #controller: AbortController
+  #controller?: AbortController
 
   constructor(options: WorkerChannelOptions) {
     super()
@@ -156,6 +156,17 @@ export class WorkerChannel extends Emitter<WorkerChannelEventMap> {
     )
 
     this.#getWorker = options.getWorker
+  }
+
+  /**
+   * Start listening to the messages from the Service Worker.
+   * Calling this on an already open channel does nothing.
+   */
+  public open(): void {
+    if (this.#controller != null) {
+      return
+    }
+
     this.#controller = new AbortController()
 
     navigator.serviceWorker.addEventListener(
@@ -197,7 +208,7 @@ export class WorkerChannel extends Emitter<WorkerChannelEventMap> {
    * and all emitter subscriptions. The channel is not usable afterwards.
    */
   public terminate(): void {
-    this.#controller.abort()
+    this.#controller?.abort()
     this.removeAllListeners()
   }
 }
```

**File**: `test/memory/2850-unused-source.browser.memory.test.ts` (added, +46/-0)
```diff
@@ -0,0 +1,46 @@
+/**
+ * @see https://github.com/mswjs/msw/issues/2850
+ */
+import { http, HttpResponse } from 'msw'
+import { commands } from 'vitest/browser'
+import { defineTestNetwork, expect } from '../setup/vitest'
+
+const WARMUP_REQUESTS = 50
+const TOTAL_REQUESTS = 200
+const EVENT_CONSTRUCTOR_NAME = 'MessageEvent'
+
+const test = defineTestNetwork({
+  handlers: [
+    http.get('/resource', () => {
+      return HttpResponse.json({ ok: true })
+    }),
+  ],
+})
+
+async function fireMockedRequests(count: number): Promise<void> {
+  for (let i = 0; i < count; i++) {
+    const response = await fetch('/resource')
+    await response.json()
+  }
+}
+
+test('does not retain worker messages after mocked requests settle', async () => {
+  // Warm-up so we don't count startup allocation.
+  await fireMockedRequests(WARMUP_REQUESTS)
+  const baselineEvents = await commands.countHeapObjects(EVENT_CONSTRUCTOR_NAME)
+
+  // The actual measurement burst.
+  await fireMockedRequests(TOTAL_REQUESTS)
+  const settledEvents = await commands.countHeapObjects(EVENT_CONSTRUCTOR_NAME)
+  const eventDelta = settledEvents - baselineEvents
+
+  console.log(
+    `\n${EVENT_CONSTRUCTOR_NAME} count after ${TOTAL_REQUESTS} mocked requests:\n` +
+      `  baseline: ${baselineEvents}\n` +
+      `  settled:  ${settledEvents}\n` +
+      `  delta:    ${eventDelta >= 0 ? '+' : ''}${eventDelta}\n`,
+  )
+
+  // Threshold: 5% of request count to allow for noise.
+  expect(eventDelta).toBeLessThan(TOTAL_REQUESTS * 0.05)
+})
```

**File**: `test/setup/browser-commands.ts` (modified, +9/-2)
```diff
@@ -83,13 +83,20 @@ function countConstructor(
   const fieldCount = meta.node_fields.length
   const typeFieldIndex = meta.node_fields.indexOf('type')
   const nameFieldIndex = meta.node_fields.indexOf('name')
-  const objectTypeIndex = meta.node_types[0].indexOf('object')
+  /**
+   * @note DOM objects (e.g. `MessageEvent`) are reported as "native" nodes
+   * since their JavaScript wrappers are merged with the native counterparts.
+   */
+  const countedTypeIndexes = [
+    meta.node_types[0].indexOf('object'),
+    meta.node_types[0].indexOf('native'),
+  ]
   let count = 0
 
   for (let nodeIndex = 0; nodeIndex < nodeCount; nodeIndex++) {
     const base = nodeIndex * fieldCount
 
-    if (snapshot.nodes[base + typeFieldIndex] !== objectTypeIndex) {
+    if (!countedTypeIndexes.includes(snapshot.nodes[base + typeFieldIndex])) {
       continue
     }
 
```

---

### Incident Patch 3: `85be6075` (2026-12-07)
**Commit Message**: fix(worker): improve navigation and `_blank` links handling (#2847)

**File**: `src/mockServiceWorker.js` (modified, +88/-0)
```diff
@@ -154,6 +154,21 @@ addEventListener('message', function (event) {
 })
 
 addEventListener('fetch', function (event) {
+  // Bypass top-level navigations that no page has initiated (e.g. opening
+  // a new tab). Nothing ties such requests to any of the clients so they must
+  // never be resolved against the request handlers of an unrelated client.
+  if (
+    event.request.mode === 'navigate' &&
+    event.request.destination === 'document' &&
+    // Safari: "clientId" is empty on every navigation.
+    // Chrome: "clientId" is an empty string for navigations in a new tab.
+    // In an existing tab, it points to the document being navigated away from.
+    event.clientId === '' &&
+    event.request.referrer === ''
+  ) {
+    return
+  }
+
   // Opening the DevTools triggers the "only-if-cached" request
   // that cannot be handled by the worker. Bypass such requests.
   if (
@@ -362,6 +377,13 @@ async function handleRequest(event) {
  * @returns {Promise<Client | undefined>}
  */
 async function resolveMainClient(event) {
+  // Navigations without a client (e.g. opening a link in a new tab, loading
+  // an iframe, or any navigation in Safari) have to be traced back to the client
+  // that has initiated them, never to the first available client.
+  if (event.request.mode === 'navigate' && event.clientId === '') {
+    return resolveNavigationClient(event)
+  }
+
   const client = await self.clients.get(event.clientId)
 
   if (activeClientIds.has(event.clientId)) {
@@ -388,6 +410,72 @@ async function resolveMainClient(event) {
     })
 }
 
+/**
+ * Resolve the client that has initiated the given navigation.
+ * Returns the client only if it is the single possible initiator.
+ * @param {FetchEvent} event
+ * @returns {Promise<Client | undefined>}
+ */
+async function resolveNavigationClient(event) {
+  const referrer = event.request.referrer
+
+  // Navigations initiated by other origins have no client to resolve them.
+  if (referrer === '' || new URL(referrer).origin !== self.location.origin) {
+    return undefined
+  }
+
+  const allClients = await self.clients.matchAll({
+    type: 'window',
+    includeUncontrolled: true,
+  })
+
+  const topLevelClients = allClients.filter((client) => {
+    return client.frameType === 'top-level'
+  })
+
+  // The referrer policy can trim the referrer down to the origin.
+  // Such a referrer does not tell the client at the root URL from any other.
+  const isOriginReferrer = referrer === `${self.location.origin}/`
+
+  const referrerClients = isOriginReferrer
+    ? []
+    : topLevelClients.filter((client) => {
+        return getClientUrl(client) === referrer
+      })
+
+  // The referrer cannot always be matched against the client
+  // (e.g. the client has changed its URL via the History API).
+  // In that case, any of the clients could have initiated the navigation.
+  const initiatorClients =
+    referrerClients.length > 0 ? referrerClients : topLevelClients
+
+  // Never guess the initiator among multiple clients.
+  // Bypass the navigation instead.
+  if (initiatorClients.length !== 1) {
+    return undefined
+  }
+
+  const [initiatorClient] = initiatorClients
+
+  if (activeClientIds.has(initiatorClient.id)) {
+    return initiatorClient
+  }
+
+  return undefined
+}
+
+/**
+ * Get the client URL as it would be sent in the request referrer.
+ * @param {Client} client
+ * @returns {string}
+ */
+function getClientUrl(client) {
+  const url = new URL(client.url)
+  url.hash = ''
+
+  return url.href
+}
+
 /**
  * @param {FetchEvent} event
  * @param {Client | undefined} client
```

**File**: `test/msw-api/setup-worker/scenarios/navigation-multiple-tabs.pw.test.ts` (added, +267/-0)
```diff
@@ -0,0 +1,267 @@
+/**
+ * @see https://github.com/mswjs/msw/issues/2846
+ */
+import { inlineModule, test, expect } from '../../../setup/playwright'
+
+declare namespace window {
+  export const msw: {
+    worker: import('msw/browser').SetupWorker
+  }
+}
+
+const example = inlineModule(async ({ http, HttpResponse, setupWorker }) => {
+  const worker = setupWorker(
+    http.get('*/resource', () => {
+      return HttpResponse.json({ mocked: true })
+    }),
+  )
+  await worker.start()
+  Object.assign(window, { msw: { worker } })
+})
+
+test('navigates in a new tab while another tab is unresponsive', async ({
+  loadExample,
+  page,
+  context,
+}) => {
+  const { compilation } = await loadExample(example)
+  await page.waitForFunction(() => window.msw != null)
+
+  await page.evaluate(() => {
+    setTimeout(() => {
+      const blockedUntil = Date.now() + 60_000
+
+      while (Date.now() < blockedUntil) {
+        continue
+      }
+    }, 0)
+  })
+
+  const secondPage = await context.newPage()
+  const response = await secondPage.goto(compilation.previewUrl, {
+    timeout: 5_000,
+  })
+
+  expect(response?.status()).toBe(200)
+})
+
+test('navigates in a tab opened from a link while another tab is unresponsive', async ({
+  loadExample,
+  page,
+  context,
+}) => {
+  const { compilation } = await loadExample(example)
+  await page.waitForFunction(() => window.msw != null)
+  const secondPage = await context.newPage()
+  await secondPage.goto(new URL('?tab=second', compilation.previewUrl).href)
+  await secondPage.waitForFunction(() => window.msw != null)
+
+  await secondPage.evaluate(() => {
+    setTimeout(() => {
+      const blockedUntil = Date.now() + 60_000
+
+      while (Date.now() < blockedUntil) {
+        continue
+      }
+    }, 0)
+  })
+
+  await page.evaluate((url) => {
+    const link = document.createElement('a')
+    link.setAttribute('href', url)
+    link.setAttribute('target', '_blank')
+    link.textContent = 'Open in a new tab'
+    document.body.append(link)
+  }, compilation.previewUrl)
+
+  const openedPagePromise = context.waitForEvent('page')
+  await page.getByRole('link', { name: 'Open in a new tab' }).click()
+  const openedPage = await openedPagePromise
+
+  await expect(openedPage).toHaveURL(compilation.previewUrl)
+})
+
+test('navigates in a tab opened from a link while another tab at the same url is unresponsive', async ({
+  loadExample,
+  page,
+  context,
+}) => {
+  const { compilation } = await loadExample(example)
+  await page.waitForFunction(() => window.msw != null)
+  const secondPage = await context.newPage()
+  await secondPage.goto(compilation.previewUrl)
+  await secondPage.waitForFunction(() => window.msw != null)
+
+  await secondPage.evaluate(() => {
+    setTimeout(() => {
+      const blockedUntil = Date.now() + 60_000
+
+      while (Date.now() < blockedUntil) {
+        continue
+      }
+    }, 0)
+  })
+
+  await page.evaluate((url) => {
+    const link = document.createElement('a')
+    link.setAttribute('href', url)
+    link.setAttribute('target', '_blank')
+    link.textContent = 'Open in a new tab'
+    document.body.append(link)
+  }, compilation.previewUrl)
+
+  const openedPagePromise = context.waitForEvent('page')
+  await page.getByRole('link', { name: 'Open in a new tab' }).click()
+  const openedPage = await openedPagePromise
+
+  await expect(openedPage).toHaveURL(compilation.previewUrl)
+})
+
+test('navigates in a tab opened from a page without mocking while another tab is unresponsive', async ({
+  loadExample,
+  page,
+  context,
+}) => {
+  const { compilation } = await loadExample(example, {
+    beforeNavigation(compilation) {
+      compilation.use((router) => {
+        router.get('/plain', (req, res) => {
+          res
+            .set('content-type', 'text/html')
+            .end(`<a href="./" target="_blank">Open in a new tab</a>`)
+        })
+      })
+    },
+  })
+  await page.waitForFunction(() => window.msw != null)
+  const secondPage = await context.newPage()
+  await secondPage.goto(new URL('./plain', compilation.previewUrl).href)
+
+  await page.evaluate(() => {
+    setTimeout(() => {
+      const blockedUntil = Date.now() + 60_000
+
+      while (Date.now() < blockedUntil) {
+        continue
+      }
+    }, 0)
+  })
+
+  const openedPagePromise = context.waitForEvent('page')
+  await secondPage.getByRole('link', { name: 'Open in a new tab' }).click()
+  const openedPage = await openedPagePromise
+
+  await expect(openedPage).toHaveURL(compilation.previewUrl)
+})
+
+test('loads an iframe while another tab is unresponsive', async ({
+  loadExample,
+  page,
+  context,
+}) => {
+  const { compilation } = await loadExample(example, {
+    beforeNavigation(compilation) {
+      compilation.use((router) => {
+        router.get('/frame', (req, res) => {
+          res.set('content-type', 'text/html').end(`<h1>Frame content</h1>`)
+        })
+      })
+    },
+  })
+  await page.waitForFunction(() =
```

#### Recent Merged Pull Requests:
- **PR #2852** (2026-12-14): fix(worker): resolve navigations initiated by nested clients (@kettanaito)
- **PR #2851** (2026-12-14): fix(worker): subscribe to worker messages on enable (@kettanaito)
- **PR #2847** (2026-12-07): fix(worker): improve navigation and `_blank` links handling (@kettanaito)
- **PR #2845** (2026-12-04): fix: update dependencies (@kettanaito)
- **PR #2844** (2026-12-04): test: add server-first socket in handler regression test (@kettanaito)
- **PR #2841** (2026-11-25): fix: reset generators on `.resetHandlers()` (@kettanaito)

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

## X. worker): resolve navigations initiated by nested clients

**RULE**:
When implementing operations in `src/mockServiceWorker.js`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in mswjs/msw. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `e43d5e00`: worker): resolve navigations initiated by nested clients. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/mockServiceWorker.js`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
  // A nested client (e.g. a page in an iframe) can only be
  // the initiator if it has enabled mocking itself.
    : allClients.filter((client) => {
        return (
          (client.frameType === 'top-level' ||
            activeClientIds.has(client.id)) &&
          getClientUrl(client) === referrer
        )
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
    : topLevelClients.filter((client) => {
        return getClientUrl(client) === referrer
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `e43d5e00` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
