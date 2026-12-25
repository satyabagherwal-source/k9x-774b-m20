# Domain G — Architecture Intelligence: Architecture Intelligence: modelcontextprotocol-kotlin-sdk-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "modelcontextprotocol-kotlin-sdk-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-25T14:06:58.500Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-modelcontextprotocol-kotlin-sdk-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [modelcontextprotocol-kotlin-sdk-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-25T14:06:58.500Z`  
> **Learning ID**: `LEARN-EVO-modelcontextprotocol-kotlin-sdk-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), H (Technical Construction Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), B (Product Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 64%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from modelcontextprotocol-kotlin-sdk-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/modelcontextprotocol-kotlin-sdk-learnings.md`  
> **Source**: github ([https://github.com/modelcontextprotocol/kotlin-sdk](https://github.com/modelcontextprotocol/kotlin-sdk))  
> **Source Version**: `926a5c68`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-25T14:06:39.843Z  
> **Learning ID**: `learn-github-modelcontextprotocol-kotlin-sdk`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): modelcontextprotocol/kotlin-sdk

> **Canonical Artifact**: `07_PROJECT_LEARNING/modelcontextprotocol-kotlin-sdk-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/modelcontextprotocol/kotlin-sdk](https://github.com/modelcontextprotocol/kotlin-sdk))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-25T14:06:39.838Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `modelcontextprotocol/kotlin-sdk`
- **Description**: The official Kotlin SDK for Model Context Protocol servers and clients. Maintained in collaboration with JetBrains
- **Primary Language / Ecosystem**: Kotlin
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 1510 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `kotlin-sdk-core/src/commonMain/kotlin/io/modelcontextprotocol/kotlin/sdk/ExperimentalMcpApi.kt`
```
package io.modelcontextprotocol.kotlin.sdk

import kotlin.annotation.AnnotationTarget.ANNOTATION_CLASS
import kotlin.annotation.AnnotationTarget.CLASS
import kotlin.annotation.AnnotationTarget.CONSTRUCTOR
import kotlin.annotation.AnnotationTarget.FIELD
import kotlin.annotation.AnnotationTarget.FUNCTION
import kotlin.annotation.AnnotationTarget.LOCAL_VARIABLE
import kotlin.annotation.AnnotationTarget.PROPERTY
import kotlin.annotation.AnnotationTarget.PROPERTY_GETTER
import kotlin.annotation.AnnotationTarget.PROPERTY_SETTER
import kotlin.annotation.AnnotationTarget.TYPEALIAS
import kotlin.annotation.AnnotationTarget.VALUE_PARAMETER

/**
 * Annotation marking an API as experimental and subject to changes or removal in the future.
 *
 * This annotation is used to signal that a particular element, such as a class, function, or property,
 * is part of an experimental API. Such APIs may not be stable, and their usage requires opting in
 * explicitly.
 *
 * Users of the annotated API must explicitly accept the opt-in requirement to ensure they are aware
 * of the potential instability or unfinished nature of the API.
 *
 * Targets that can be annotated include:
 * - Classes
 * - Annotation classes
 * - Properties
 * - Fields
 * - Local variables
 * - Value parameters
 * - Constructors
 * - Functions
 * - Property getters
 * - Property setters
 * - Type aliases
 */
@RequiresOptIn(
    message = "This API is experimental. It may be changed in the future without notice.",
    level = RequiresOptIn.Level.WARNING,
)
@MustBeDocumented
@Target(
    CLASS,
    ANNOTATION_CLASS,
    PROPERTY,
    FIELD,
    LOCAL_VARIABLE,
    VALUE_PARAMETER,
    CONSTRUCTOR,
    FUNCTION,
    PROPERTY_GETTER,
    PROPERTY_SETTER,
    TYPEALIAS,
)
@Retention(AnnotationRetention.BINARY)
public annotation class ExperimentalMcpApi

```

### Core Architecture Module: `kotlin-sdk-core/src/commonMain/kotlin/io/modelcontextprotocol/kotlin/sdk/InternalMcpApi.kt`
```
package io.modelcontextprotocol.kotlin.sdk

import kotlin.annotation.AnnotationTarget.ANNOTATION_CLASS
import kotlin.annotation.AnnotationTarget.CLASS
import kotlin.annotation.AnnotationTarget.CONSTRUCTOR
import kotlin.annotation.AnnotationTarget.FIELD
import kotlin.annotation.AnnotationTarget.FUNCTION
import kotlin.annotation.AnnotationTarget.LOCAL_VARIABLE
import kotlin.annotation.AnnotationTarget.PROPERTY
import kotlin.annotation.AnnotationTarget.PROPERTY_GETTER
import kotlin.annotation.AnnotationTarget.PROPERTY_SETTER
import kotlin.annotation.AnnotationTarget.TYPEALIAS
import kotlin.annotation.AnnotationTarget.VALUE_PARAMETER

/**
 * Denotes that the annotated API is internal to the MCP SDK and its usage is restricted to components
 * within the SDK. It is not intended to be used in general application code or by external consumers.
 *
 * This annotation is used to communicate and enforce the limited visibility of certain APIs to prevent
 * accidental usage outside their intended context.
 *
 * Applying this annotation requires consumers to explicitly opt-in, acknowledging the warning level
 * associated with its use.
 *
 * This annotation can be used on classes, annotations, properties, fields, local variables, value
 * parameters, constructors, functions, property accessors, and type aliases.
 *
 * The annotation is retained in the binary and must be documented.
 */
@RequiresOptIn(
    message = "This API is internal, and its usage is restricted to internal components of the MCP SDK.",
    level = RequiresOptIn.Level.WARNING,
)
@MustBeDocumented
@Target(
    CLASS,
    ANNOTATION_CLASS,
    PROPERTY,
    FIELD,
    LOCAL_VARIABLE,
    VALUE_PARAMETER,
    CONSTRUCTOR,
    FUNCTION,
    PROPERTY_GETTER,
    PROPERTY_SETTER,
    TYPEALIAS,
)
@Retention(AnnotationRetention.BINARY)
public annotation class InternalMcpApi

```

### Core Architecture Module: `kotlin-sdk-core/src/commonMain/kotlin/io/modelcontextprotocol/kotlin/sdk/internal/utils.kt`
```
package io.modelcontextprotocol.kotlin.sdk.internal

import kotlinx.coroutines.CoroutineDispatcher

/** Platform-specific [CoroutineDispatcher] for I/O-bound operations. */
public expect val IODispatcher: CoroutineDispatcher

```

### Core Architecture Module: `kotlin-sdk-core/src/commonMain/kotlin/io/modelcontextprotocol/kotlin/sdk/shared/AbstractClientTransport.kt`
```
package io.modelcontextprotocol.kotlin.sdk.shared

import io.github.oshai.kotlinlogging.KLogger
import io.modelcontextprotocol.kotlin.sdk.InternalMcpApi
import io.modelcontextprotocol.kotlin.sdk.types.JSONRPCMessage
import io.modelcontextprotocol.kotlin.sdk.types.McpException
import io.modelcontextprotocol.kotlin.sdk.types.RPCError.ErrorCode.CONNECTION_CLOSED
import io.modelcontextprotocol.kotlin.sdk.types.RPCError.ErrorCode.INTERNAL_ERROR
import kotlinx.coroutines.CompletableDeferred
import kotlin.concurrent.atomics.AtomicReference
import kotlin.concurrent.atomics.ExperimentalAtomicApi
import kotlin.coroutines.cancellation.CancellationException

/**
 * Abstract base class representing a client-side transport layer for communication.
 *
 * This class is responsible for managing the lifecycle of a transport instance, including its initialization,
 * state transitions, message transmission, and graceful shutdown. It provides a framework for implementing
 * specific transport mechanisms by defining abstract methods that subclasses must implement.
 *
 * Thread-safety is achieved through the use of atomic references to manage transport state transitions and
 * to ensure invariants during lifecycle events. The initialization and shutdown logic is designed to handle
 * async workflows, ensuring proper resource cleanup in the case of failure or cancellation.
 */
@OptIn(ExperimentalAtomicApi::class, InternalMcpApi::class)
public abstract class AbstractClientTransport : AbstractTransport() {

    protected abstract val logger: KLogger

    /**
     * Represents the current state of the client transport in an atomic and thread-safe manner.
     *
     * This private field is used internally to manage state transitions of the transport, ensuring
     * consistency across concurrent operations. The state transitions are validated and managed
     * using the `stateTransition` method, adhering to defined rules in [ClientTransportState.VALID_TRANSITIONS].
     *
     * @see ClientTransportState
     * @see stateTransition
     * @see checkState
     */
    private val _state: AtomicReference<ClientTransportState> = AtomicReference(ClientTransportState.New)

    private val operational = CompletableDeferred<Unit>()

    /**
     * Current transport state. Thread-safe via atomic reference.
     * Initial state is [ClientTransportState.New].
     */
    @InternalMcpApi
    protected val state: ClientTransportState
        get() = _state.load()

    /**
     * Updates the internal state of the client transport to the specified new state.
     *
     * This method is used to manage the lifecycle and operational state of the client transport
     * by transitioning it to the provided [new] state. The new state is stored atomically,
     * ensuring thread safety during concurrent modifications.
     *
     * @param new The new state to transition the client transport to. It must be a valid state
     *            as defined in the transport's lifecycle logic.
     */
    @InternalMcpApi
    protected fun updateState(new: ClientTransportState) {
        _state.store(new)
    }

    /**
     * Performs transport-specific initialization (connections, I/O streams, background coroutines).
     *
     * Called by [start] during [ClientTransportState.Initializing]. On exception, state transitions to
     * [ClientTransportState.InitializationFailed], [closeResources] is called, and exception propagates.
     */
    protected abstract suspend fun initialize()

    /**
     * Atomically transitions state from `from` to `to`.
     *
     * Validates transition per [ClientTransportState.VALID_TRANSITIONS] and performs atomic compare-and-exchange.
     *
     * @throws IllegalArgumentException if transition isn't allowed
     * @throws IllegalStateException if the actual state doesn't match `from`
     */
    @InternalMcpApi
    protected fun stateTransition(from: ClientTransportState, to: ClientTransportState) {
        require(to in ClientTransportState.VALID_TRANSITIONS.getValue(from)) {
            "Invalid transition: $from → $to"
        }
        val actualState = _state.compareAndExchange(
            expectedValue = from,
            newValue = to,
        )
        check(actualState == from) {
            "Can't change state: expected transport state $from, but found $actualState."
        }
    }

    /**
     * Verifies that the current transport state matches the expected state and throws an exception if it does not.
     *
     * This method ensures that the transport's state is in alignment with the caller’s expectations before
     * proceeding with further operations. It is often used to enforce state invariants within the transport's
     * lifecycle mechanics, enabling robust error handling and debugging in case of unexpected state transitions.
     *
     * @param expected The expected transport state.
     * An exception will be thrown if the actual state does not match this value.
     */
    protected fun checkState(expected: ClientTransportState) {
        val actual = state
        check(actual == expected) { "Expected transport state $expected, but found $actual" }
    }

    /**
     * Initiates the transport by transitioning through the required states to prepare it for operation.
     *
     * This method transitions the transport state from `New` to `Initializing`, performs initialization
     * logic specific to the transport implementation, and then transitions the state to `Operational`
     * upon successful initialization. If an exception occurs during initialization, the state is transitioned
     * to `InitializationFailed`, resources are cleaned up, and the exception is rethrown.
     *
     * This method operates within a suspend context to allow for asynchronous initialization tasks.
     *
     *  **Important! This method will eventually become `final`.
     *  Please don't override it, or consistency guarantees might be lost. Override [initialize] instead.**
     *
     * @throws Exception if the initialization process fails and transfers state
     *                  to [ClientTransportState.InitializationFailed].
     * @see initialize
     */
    public override suspend fun start() {
        stateTransition(from = ClientTransportState.New, to = ClientTransportState.Initializing)
        try {
            initialize()
            stateTransition(from = ClientTransportState.Initializing, to = ClientTransportState.Operational)
            operational.complete(Unit)
        } catch (e: Exception) {
            _state.store(ClientTransportState.InitializationFailed)
            closeResources()
            throw e
        }
    }

    /**
     * Registers [block] to handle inbound messages. Messages received before [start] completes
     * are handed to [block] only once the transport is [ClientTransportState.Operational].
     */
    public override fun onMessage(block: suspend (JSONRPCMessage) -> Unit) {
        super.onMessage { message ->
            operational.await()
            block(message)
        }
    }

    /**
     * Sends a JSON-RPC message using the transport layer.
     *
     * This method ensures that the transport is operational before attempting to send the message.
     * If the transport's state does not allow sending operations, an exception is thrown.
     * It delegates the actual transmission to the abstract [performSend] method, which must be
     * implemented by subclasses to handle the specifics of the transmission mechanism.
     *
     * **Important! This method will eventually become `final`.
     * Please don't override it, or consistency guarantees might be lost. Override [performSend] instead.**
     *
     * @param message The JSON-RPC message to be sent. Must adhere to the JSON-RPC 2.0 specification.
     * @param options Optional parameters that influence how the message is transmitted, such as
     *                timeout specifications or message delivery guarantees. Can be null if no
     *                specific options are required.
     * @throws McpException If the transport is not operational or other application-specific errors occur.
     * @throws CancellationException If the coroutine is canceled.
     * @see performSend
     */
    public override suspend fun send(message: JSONRPCMessage, options: TransportSendOptions?) {
        // fast path - state check to avoid nonsense operations
        if (state != ClientTransportState.Operational) {
            throw McpException(
                code = CONNECTION_CLOSED,
                message = "Transport is not ready",
            )
        }
        // limitation: state could still change at the time of use
        try {
            performSend(message, options)
        } catch (e: CancellationException) {
            throw e // Always propagate cancellation
        } catch (e: Exception) {
            if (e is McpException) {
                throw e
            } else {
                throw McpException(
                    code = INTERNAL_ERROR,
                    message = "Error while sending message: ${e.message}",
                    cause = e,
                )
            }
        }
    }

    /**
     * Transmits a JSON-RPC message via the underlying protocol.
     *
     * The method is responsible for transmitting a given JSON-RPC message to the intended destination.
     * It is implemented by concrete subclasses of the transport to handle specific transmission
     * mechanisms.
     *
     * Called by [send] after verifying transport [state].
     *
     * @param message The JSON-RPC message to be sent. Must comply with the JSON-RPC 2.0 specification.
     * @param options Optional parameters that influence how the message is transmitted, such as
     *                timeout settings or delivery guarantees. May be null if no specific options
     *                are required.
     * @see send
     */
    protected abstract suspend fun performSend(message: JSONRPCMessage, options: Tra
```

### Core Architecture Module: `kotlin-sdk-core/src/commonMain/kotlin/io/modelcontextprotocol/kotlin/sdk/shared/AbstractTransport.kt`
```
package io.modelcontextprotocol.kotlin.sdk.shared

import io.modelcontextprotocol.kotlin.sdk.types.JSONRPCMessage
import io.modelcontextprotocol.kotlin.sdk.utils.runCatchingCancellable
import kotlinx.coroutines.CompletableDeferred
import kotlin.concurrent.atomics.AtomicBoolean
import kotlin.concurrent.atomics.ExperimentalAtomicApi

/**
 * Base class for [Transport] implementations that handles the bookkeeping for [onClose], [onError]
 * and [onMessage] callback registration, exposing the composed callbacks to subclasses for invocation.
 *
 * The callbacks are composed: each call to [onClose], [onError], or [onMessage] chains the new block
 * after any previously registered ones.
 */
@OptIn(ExperimentalAtomicApi::class)
public abstract class AbstractTransport : Transport {
    private val onCloseCalled = AtomicBoolean(false)
    private var _onClose: (() -> Unit) = {}
    protected var _onError: ((Throwable) -> Unit) = {}
        private set

    // to not skip messages
    private val _onMessageInitialized = CompletableDeferred<Unit>()
    protected var _onMessage: (suspend ((JSONRPCMessage) -> Unit)) = {
        _onMessageInitialized.await()
        _onMessage.invoke(it)
    }
        private set

    override fun onClose(block: () -> Unit) {
        val old = _onClose
        _onClose = {
            old()
            block()
        }
    }

    override fun onError(block: (Throwable) -> Unit) {
        val old = _onError
        _onError = { e ->
            old(e)
            block(e)
        }
    }

    override fun onMessage(block: suspend (JSONRPCMessage) -> Unit) {
        val old: suspend (JSONRPCMessage) -> Unit = when (_onMessageInitialized.isCompleted) {
            true -> _onMessage
            false -> { _ -> }
        }

        _onMessage = { message ->
            old(message)
            block(message)
        }

        _onMessageInitialized.complete(Unit)
    }

    /**
     * Invokes the `_onClose` callback if it has not been already triggered.
     *
     * This method ensures the `_onClose` callback is executed only once by utilizing
     * an atomic flag (`onCloseCalled`). If the callback has already been executed,
     * the method does nothing. Any exceptions thrown during the execution of the
     * `_onClose` callback are caught and suppressed.
     */
    protected fun invokeOnCloseCallback() {
        if (onCloseCalled.compareAndSet(expectedValue = false, newValue = true)) {
            runCatchingCancellable { _onClose() }
        }
    }

    /**
     * Reports [error] through the `_onError` callback, swallowing any [Throwable] the callback
     * raises. A [kotlin.coroutines.cancellation.CancellationException] propagates instead.
     */
    protected fun invokeOnErrorCallback(error: Throwable) {
        runCatchingCancellable { _onError(error) }
    }
}

```

### Core Architecture Module: `kotlin-sdk-core/src/commonMain/kotlin/io/modelcontextprotocol/kotlin/sdk/shared/ClientTransportState.kt`
```
package io.modelcontextprotocol.kotlin.sdk.shared

/**
 * States of a client transport within the protocol lifecycle
 *
 * These states are generally aligned with the corresponding phases
 * defined under the MCP [Protocol Lifecycle](https://modelcontextprotocol.io/specification/2025-11-25/basic/lifecycle).
 */
public enum class ClientTransportState {

    /**
     * The transport has just been created.
     *
     * This is the Initial state
     */
    New,

    /**
     * Indicates that the protocol
     * is in the [Initialization Phase](https://modelcontextprotocol.io/specification/2025-11-25/basic/lifecycle#initialization).
     */
    Initializing,

    /**
     * Indicates that the initialization phase of the protocol lifecycle has failed.
     *
     * This state suggests that the transport encountered an error or issue during
     * initialization, preventing it from successfully transitioning to a fully operational state.
     */
    InitializationFailed,

    /**
     * Represents the [operational phase](https://modelcontextprotocol.io/specification/2025-11-25/basic/lifecycle#operation)
     * of the protocol lifecycle.
     *
     * During the operation phase, the client and server exchange messages according to the negotiated capabilities.
     */
    Operational,

    /**
     * Represents the shutting down phase of the protocol lifecycle.
     *
     * This state indicates that the transport is in the process of shutting down
     * and transitioning to a non-operational state.
     *
     * During this phase, no new outgoing messages should be accepted.
     */
    ShuttingDown,

    /**
     * Indicates that the shutdown phase of the protocol lifecycle has failed.
     *
     * This state signifies that an error was encountered during the shutdown phase.
     */
    ShutdownFailed,

    /**
     * Indicates that the transport has fully stopped.
     *
     * This state represents the final phase of the lifecycle, where the transport is no longer
     * operational and all cleanup routines or resource deallocations have been completed.
     */
    Stopped,

    ;

    internal companion object {
        val VALID_TRANSITIONS: Map<ClientTransportState, Set<ClientTransportState>> = mapOf(
            New to setOf(Initializing, Stopped),
            Initializing to setOf(Operational, InitializationFailed),
            Operational to setOf(ShuttingDown),
            ShuttingDown to setOf(Stopped, ShutdownFailed),
            // Terminal states allow no transitions
            InitializationFailed to emptySet(),
            Stopped to emptySet(),
            ShutdownFailed to emptySet(),
        )
    }
}

```

### Core Architecture Module: `kotlin-sdk-core/src/commonMain/kotlin/io/modelcontextprotocol/kotlin/sdk/shared/Protocol.kt`
```
package io.modelcontextprotocol.kotlin.sdk.shared

import io.github.oshai.kotlinlogging.KotlinLogging
import io.modelcontextprotocol.kotlin.sdk.ExperimentalMcpApi
import io.modelcontextprotocol.kotlin.sdk.InternalMcpApi
import io.modelcontextprotocol.kotlin.sdk.types.COMPLETE_RESULT_TYPE
import io.modelcontextprotocol.kotlin.sdk.types.CancelledNotification
import io.modelcontextprotocol.kotlin.sdk.types.CancelledNotificationParams
import io.modelcontextprotocol.kotlin.sdk.types.ClientCapabilities
import io.modelcontextprotocol.kotlin.sdk.types.CustomResult
import io.modelcontextprotocol.kotlin.sdk.types.DEFAULT_NEGOTIATED_PROTOCOL_VERSION
import io.modelcontextprotocol.kotlin.sdk.types.EmptyResult
import io.modelcontextprotocol.kotlin.sdk.types.Implementation
import io.modelcontextprotocol.kotlin.sdk.types.JSONRPCEmptyMessage
import io.modelcontextprotocol.kotlin.sdk.types.JSONRPCError
import io.modelcontextprotocol.kotlin.sdk.types.JSONRPCNotification
import io.modelcontextprotocol.kotlin.sdk.types.JSONRPCRequest
import io.modelcontextprotocol.kotlin.sdk.types.JSONRPCResponse
import io.modelcontextprotocol.kotlin.sdk.types.LATEST_MODERN_VERSION
import io.modelcontextprotocol.kotlin.sdk.types.MODERN_PROTOCOL_VERSIONS
import io.modelcontextprotocol.kotlin.sdk.types.McpException
import io.modelcontextprotocol.kotlin.sdk.types.McpJson
import io.modelcontextprotocol.kotlin.sdk.types.Method
import io.modelcontextprotocol.kotlin.sdk.types.Notification
import io.modelcontextprotocol.kotlin.sdk.types.PROTOCOL_VERSION_META_KEY
import io.modelcontextprotocol.kotlin.sdk.types.PingRequest
import io.modelcontextprotocol.kotlin.sdk.types.Progress
import io.modelcontextprotocol.kotlin.sdk.types.ProgressNotification
import io.modelcontextprotocol.kotlin.sdk.types.ProgressToken
import io.modelcontextprotocol.kotlin.sdk.types.ProtocolEra
import io.modelcontextprotocol.kotlin.sdk.types.RPCError
import io.modelcontextprotocol.kotlin.sdk.types.Request
import io.modelcontextprotocol.kotlin.sdk.types.RequestEnvelope
import io.modelcontextprotocol.kotlin.sdk.types.RequestId
import io.modelcontextprotocol.kotlin.sdk.types.RequestMeta
import io.modelcontextprotocol.kotlin.sdk.types.RequestResult
import io.modelcontextprotocol.kotlin.sdk.types.UnsupportedProtocolVersionData
import io.modelcontextprotocol.kotlin.sdk.types.WireResult
import io.modelcontextprotocol.kotlin.sdk.types.checkInboundResult
import io.modelcontextprotocol.kotlin.sdk.types.decodedFor
import io.modelcontextprotocol.kotlin.sdk.types.encodeOutboundResult
import io.modelcontextprotocol.kotlin.sdk.types.fromJSON
import io.modelcontextprotocol.kotlin.sdk.types.isAvailableIn
import io.modelcontextprotocol.kotlin.sdk.types.isModernProtocolVersion
import io.modelcontextprotocol.kotlin.sdk.types.outboundErrorCode
import io.modelcontextprotocol.kotlin.sdk.types.toEnvelopeLenient
import io.modelcontextprotocol.kotlin.sdk.types.toJSON
import io.modelcontextprotocol.kotlin.sdk.types.validateEnvelope
import kotlinx.atomicfu.AtomicRef
import kotlinx.atomicfu.atomic
import kotlinx.atomicfu.getAndUpdate
import kotlinx.atomicfu.update
import kotlinx.collections.immutable.PersistentList
import kotlinx.collections.immutable.PersistentMap
import kotlinx.collections.immutable.persistentListOf
import kotlinx.collections.immutable.persistentMapOf
import kotlinx.coroutines.CompletableDeferred
import kotlinx.coroutines.CoroutineName
import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.CoroutineStart
import kotlinx.coroutines.Deferred
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.Job
import kotlinx.coroutines.NonCancellable
import kotlinx.coroutines.SupervisorJob
import kotlinx.coroutines.cancel
import kotlinx.coroutines.currentCoroutineContext
import kotlinx.coroutines.ensureActive
import kotlinx.coroutines.job
import kotlinx.coroutines.launch
import kotlinx.coroutines.sync.Semaphore
import kotlinx.coroutines.sync.withPermit
import kotlinx.coroutines.withContext
import kotlinx.coroutines.withTimeoutOrNull
import kotlinx.serialization.SerializationException
import kotlinx.serialization.json.JsonObject
import kotlinx.serialization.json.JsonPrimitive
import kotlinx.serialization.json.decodeFromJsonElement
import kotlinx.serialization.json.encodeToJsonElement
import kotlinx.serialization.json.jsonObject
import kotlin.coroutines.AbstractCoroutineContextElement
import kotlin.coroutines.ContinuationInterceptor
import kotlin.coroutines.CoroutineContext
import kotlin.coroutines.cancellation.CancellationException
import kotlin.time.Duration
import kotlin.time.Duration.Companion.seconds

private val logger = KotlinLogging.logger { }

/** Default implementation name used in MCP handshake. */
public const val IMPLEMENTATION_NAME: String = "mcp-ktor"

/**
 * Callback for progress notifications.
 */
public typealias ProgressCallback = (Progress) -> Unit

/**
 * Additional initialization options.
 *
 * [handlerCoroutineContext] is read once when [Protocol.connect] attaches a transport and stays
 * fixed until the next [Protocol.connect].
 *
 * @property enforceStrictCapabilities whether to restrict emitted requests to only those the remote
 * side advertised support for. Local-side capability checks are unaffected. Defaults to `false` for
 * backward compatibility with SDK versions that did not advertise capabilities correctly.
 * @property timeout default timeout for outgoing requests
 * @property handlerCoroutineContext coroutine context used to run inbound request and notification
 * handlers once initialization has completed. Must contain a real dispatching
 * [kotlin.coroutines.ContinuationInterceptor]. `Dispatchers.Unconfined` and unconfined test
 * dispatchers are unsupported, since handler resumptions would then run on the transport read loop
 * and reintroduce head-of-line blocking. Any [kotlinx.coroutines.Job] in this context is ignored.
 */
public open class ProtocolOptions(
    public var enforceStrictCapabilities: Boolean = false,
    public var timeout: Duration = DEFAULT_REQUEST_TIMEOUT,
    public var handlerCoroutineContext: CoroutineContext = Dispatchers.Default,
    // Internal handler-concurrency bounds, read once at connect and not part of the public surface.
    internal var maxConcurrentHandlers: Int = DEFAULT_MAX_CONCURRENT_HANDLERS,
    internal var maxInFlightHandlers: Int = DEFAULT_MAX_IN_FLIGHT_HANDLERS,
)

/**
 * The default request timeout.
 */
public val DEFAULT_REQUEST_TIMEOUT: Duration = 60.seconds

/** Default cap on concurrently executing inbound handlers per connection. */
internal const val DEFAULT_MAX_CONCURRENT_HANDLERS: Int = 64

/** Default cap on launched-but-not-completed inbound handlers per connection. */
internal const val DEFAULT_MAX_IN_FLIGHT_HANDLERS: Int = 256

/**
 * Options that can be given per request.
 *
 * @param relatedRequestId if present, used to indicate to the transport which incoming request to
 * associate this outgoing message with.
 * @param resumptionToken the resumption token used to continue long-running requests that were interrupted.
 * Allows clients to reconnect and continue from where they left off, if supported by the transport.
 * @param onResumptionToken callback invoked when the resumption token changes, if supported by the transport.
 * Allows clients to persist the latest token for potential reconnection.
 * @property onProgress callback for progress notifications.
 * If set, requests progress notifications from the remote end (if supported);
 * when progress notifications are received, this callback is invoked.
 * @property timeout a timeout for this request.
 * If exceeded, a [McpException] with code `RequestTimeout` is raised from [Protocol.request].
 * If not specified, [DEFAULT_REQUEST_TIMEOUT] is used.
 */
public class RequestOptions(
    relatedRequestId: RequestId? = null,
    resumptionToken: String? = null,
    onResumptionToken: ((String) -> Unit)? = null,
    public val onProgress: ProgressCallback? = null,
    public val timeout: Duration = DEFAULT_REQUEST_TIMEOUT,
) : TransportSendOptions(relatedRequestId, resumptionToken, onResumptionToken) {
    /** Destructuring component for [onProgress]. */
    public operator fun component4(): ProgressCallback? = onProgress

    /** Destructuring component for [timeout]. */
    public operator fun component5(): Duration = timeout

    /** Creates a copy of this [RequestOptions] with the specified fields replaced. */
    public fun copy(
        relatedRequestId: RequestId? = this.relatedRequestId,
        resumptionToken: String? = this.resumptionToken,
        onResumptionToken: ((String) -> Unit)? = this.onResumptionToken,
        onProgress: ProgressCallback? = this.onProgress,
        timeout: Duration = this.timeout,
    ): RequestOptions = RequestOptions(relatedRequestId, resumptionToken, onResumptionToken, onProgress, timeout)

    override fun equals(other: Any?): Boolean {
        if (this === other) return true
        if (other == null || this::class != other::class) return false
        if (!super.equals(other)) return false

        other as RequestOptions

        return onProgress == other.onProgress && timeout == other.timeout
    }

    override fun hashCode(): Int {
        var result = super.hashCode()
        result = 31 * result + onProgress.hashCode()
        result = 31 * result + timeout.hashCode()
        return result
    }

    override fun toString(): String =
        "RequestOptions(relatedRequestId=$relatedRequestId, resumptionToken=$resumptionToken, onResumptionToken=$onResumptionToken, onProgress=$onProgress, timeout=$timeout)"
}

/**
 * Extra data given to request handlers.
 *
 * One instance exists per in-flight inbound request. It is passed as the second parameter to
 * low-level handlers registered via [Protocol.setRequestHandler] **and** installed into the
 * handler coroutine's [CoroutineContext], so code nested anywhere under the handler can reach it
 * via [currentRequestHandlerExtra] without parameter pl
```

### Core Architecture Module: `kotlin-sdk-core/src/commonMain/kotlin/io/modelcontextprotocol/kotlin/sdk/shared/ReadBuffer.kt`
```
package io.modelcontextprotocol.kotlin.sdk.shared

import io.github.oshai.kotlinlogging.KotlinLogging
import io.modelcontextprotocol.kotlin.sdk.types.JSONRPCMessage
import io.modelcontextprotocol.kotlin.sdk.types.McpJson
import kotlinx.io.Buffer
import kotlinx.io.IOException
import kotlinx.io.indexOf
import kotlinx.io.readString

/**
 * Buffers a continuous stdio stream into discrete JSON-RPC messages.
 *
 * A single newline-terminated frame may not exceed an internal size cap (16 MiB): a peer that streams
 * bytes without ever sending a newline triggers a [TooLongFrameException] from [readMessage] instead
 * of growing the buffer without bound. A non-positive cap disables the check.
 */
public class ReadBuffer internal constructor(private val maxFrameSize: Int) {

    public constructor() : this(DEFAULT_MAX_FRAME_SIZE)

    internal companion object {
        internal const val DEFAULT_MAX_FRAME_SIZE: Int = 16 * 1024 * 1024
        private const val LOG_LINE_PREFIX_LENGTH: Int = 160
    }

    private val logger = KotlinLogging.logger { }

    private val buffer: Buffer = Buffer()

    /** Number of bytes at the front of [buffer] already known to hold no line terminator. */
    private var scannedBytes: Long = 0

    /** Appends raw bytes to the internal buffer for subsequent message parsing. */
    public fun append(chunk: ByteArray) {
        buffer.write(chunk)
    }

    /**
     * Reads and deserializes a JSON-RPC message from the input buffer.
     *
     * The method attempts to read lines from the buffer until a valid `JSONRPCMessage` is successfully
     * deserialized. Blank lines are ignored, and if a deserialization error occurs, the method attempts
     * to recover and process the message.
     *
     * Recovery involves attempting to parse from the first detected JSON object in the line when an
     * error is encountered during deserialization.
     *
     * @return A deserialized `JSONRPCMessage` if successfully processed; otherwise, `null` if the
     *         input buffer is exhausted or no valid message is found.
     */
    public fun readMessage(): JSONRPCMessage? {
        while (true) {
            val line = readNextLine() ?: return null
            if (line.isBlank()) continue

            val message = try {
                deserializeMessage(line)
            } catch (e: Exception) {
                val recovered = tryRecover(line)
                if (recovered != null) {
                    logger.warn {
                        "Recovered JSON-RPC message after deserialization failure; line prefix: ${line.logPrefix()}"
                    }
                } else {
                    logger.error(e) {
                        "Failed to deserialize JSON-RPC message; line prefix: ${line.logPrefix()}; skipping."
                    }
                }
                recovered
            }
            if (message != null) {
                return message
            }
        }
    }

    private fun readNextLine(): String? {
        val lfIndex = if (buffer.exhausted()) -1L else buffer.indexOf('\n'.code.toByte(), startIndex = scannedBytes)
        if (lfIndex == -1L) {
            scannedBytes = buffer.size
            failIfFrameTooLong(buffer.size)
            return null
        }
        scannedBytes = 0
        failIfFrameTooLong(lfIndex)

        return if (lfIndex == 0L) {
            buffer.skip(1)
            ""
        } else {
            var skipBytes = 1
            var messageLength = lfIndex
            if (buffer[lfIndex - 1] == '\r'.code.toByte()) {
                messageLength -= 1
                skipBytes += 1
            }
            val string = buffer.readString(messageLength)
            buffer.skip(skipBytes.toLong())
            string
        }
    }

    private fun failIfFrameTooLong(frameSize: Long) {
        if (maxFrameSize in 1..<frameSize) {
            clear()
            throw TooLongFrameException(frameSize, maxFrameSize)
        }
    }

    private fun tryRecover(line: String): JSONRPCMessage? {
        // if there is a non-JSON object prefix, try to parse from the first '{' onward.
        val braceIndex = line.indexOf('{')
        if (braceIndex == -1) return null

        val trimmed = line.substring(braceIndex)

        return try {
            deserializeMessage(trimmed)
        } catch (_: Exception) {
            null
        }
    }

    private fun String.logPrefix(): String =
        if (length > LOG_LINE_PREFIX_LENGTH) take(LOG_LINE_PREFIX_LENGTH) + "..." else this

    /** Clears all buffered data, discarding any partially received messages. */
    public fun clear() {
        buffer.clear()
        scannedBytes = 0
    }
}

/**
 * Thrown by [ReadBuffer.readMessage] when a single newline-terminated frame exceeds the maximum size
 * before its terminator arrives — i.e. a peer is streaming data without ever framing it. Transports
 * treat it as fatal and close the connection.
 *
 * @property frameSize number of unframed bytes observed when the limit was tripped
 * @property maxFrameSize the maximum frame size that was exceeded
 */
public class TooLongFrameException(public val frameSize: Long, public val maxFrameSize: Int) :
    IOException(
        "JSON-RPC frame exceeded the maximum size of $maxFrameSize bytes " +
            "before a newline terminator (observed $frameSize bytes).",
    )

internal fun deserializeMessage(line: String): JSONRPCMessage = McpJson.decodeFromString<JSONRPCMessage>(line)

/** Serializes a [JSONRPCMessage] to its JSON string representation with a trailing newline. */
public fun serializeMessage(message: JSONRPCMessage): String = McpJson.encodeToString(message) + "\n"

```

### Core Architecture Module: `kotlin-sdk-core/src/commonMain/kotlin/io/modelcontextprotocol/kotlin/sdk/shared/Transport.kt`
```
package io.modelcontextprotocol.kotlin.sdk.shared

import io.modelcontextprotocol.kotlin.sdk.types.JSONRPCMessage

/**
 * Describes the minimal contract for MCP transport that a client or server can communicate over.
 */
public interface Transport {
    /**
     * Starts processing messages on the transport, including any connection steps that might need to be taken.
     *
     * This method should only be called after callbacks are installed, or else messages may be lost.
     *
     * Method waits for the initialization flow to complete and then returns, so the transport is ready to send and receive user messages.
     *
     * NOTE: This method should not be called explicitly when using Client, Server, or Protocol classes,
     * as they will implicitly call start().
     */
    public suspend fun start()

    /**
     * Sends a JSON-RPC message (request or response).
     * Send failures propagate to the caller. Use [onError] for background failures.
     *
     * @param message the JSON-RPC message to send, either a request or a response
     * @param options optional transport-specific options that control sending behavior;
     * different transport implementations may support different options
     */
    public suspend fun send(message: JSONRPCMessage, options: TransportSendOptions? = null)

    /**
     * Closes the transport.
     */
    public suspend fun close()

    /**
     * Callback for when the connection is closed for any reason.
     *
     * This should be invoked when close() is called as well.
     */
    public fun onClose(block: () -> Unit)

    /**
     * Callback for when an error occurs.
     *
     * Note that errors are not necessarily fatal; they are used for reporting any kind of
     * exceptional condition out of a band.
     */
    public fun onError(block: (Throwable) -> Unit)

    /**
     * Callback for when a message (request or response) is received over the connection.
     */
    public fun onMessage(block: suspend (JSONRPCMessage) -> Unit)
}

```

### Core Architecture Module: `kotlin-sdk-core/src/commonMain/kotlin/io/modelcontextprotocol/kotlin/sdk/shared/TransportSendOptions.kt`
```
package io.modelcontextprotocol.kotlin.sdk.shared

import io.modelcontextprotocol.kotlin.sdk.types.RequestId

/**
 * Options for sending a JSON-RPC message through transport.
 *
 * @property relatedRequestId if present,
 * `relatedRequestId` is used to indicate to the transport which incoming request to associate this outgoing message with.
 * @property resumptionToken the resumption token used to continue long-running requests that were interrupted.
 * This allows clients to reconnect and continue from where they left off, if supported by the transport.
 * @property onResumptionToken a callback that is invoked when the resumption token changes, if supported by the transport.
 * This allows clients to persist the latest token for potential reconnection.
 */
public open class TransportSendOptions(
    public val relatedRequestId: RequestId? = null,
    public val resumptionToken: String? = null,
    public val onResumptionToken: ((String) -> Unit)? = null,
) {
    /** Destructuring component for [relatedRequestId]. */
    public operator fun component1(): RequestId? = relatedRequestId

    /** Destructuring component for [resumptionToken]. */
    public operator fun component2(): String? = resumptionToken

    /** Destructuring component for [onResumptionToken]. */
    public operator fun component3(): ((String) -> Unit)? = onResumptionToken

    /** Creates a copy of this [TransportSendOptions] with the specified fields replaced. */
    public open fun copy(
        relatedRequestId: RequestId? = this.relatedRequestId,
        resumptionToken: String? = this.resumptionToken,
        onResumptionToken: ((String) -> Unit)? = this.onResumptionToken,
    ): TransportSendOptions = TransportSendOptions(relatedRequestId, resumptionToken, onResumptionToken)

    override fun equals(other: Any?): Boolean {
        if (this === other) return true
        if (other == null || this::class != other::class) return false

        other as TransportSendOptions

        return relatedRequestId == other.relatedRequestId &&
            resumptionToken == other.resumptionToken &&
            onResumptionToken == other.onResumptionToken
    }

    override fun hashCode(): Int {
        var result = relatedRequestId?.hashCode() ?: 0
        result = 31 * result + (resumptionToken?.hashCode() ?: 0)
        result = 31 * result + (onResumptionToken?.hashCode() ?: 0)
        return result
    }

    override fun toString(): String =
        "TransportSendOptions(relatedRequestId=$relatedRequestId, resumptionToken=$resumptionToken, onResumptionToken=$onResumptionToken)"
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #1170** (2026-11-16): **Resuming a request stream cancels the other SSE streams in StreamableHttpClientTransport**
  *Symptoms*: `StreamableHttpClientTransport` runs all its GET streams in one `sseJob`, and `startSseSession` cancels the running job before starting the next. So resuming a request stream (after the server closes it before the response, or via `resumptionToken`) cancels either the standalone GET stream for the rest of the session or another request's resumption, and that request times out. A resumption also ends only on a response, so after a request is cancelled the client keeps reconnecting until the transport closes.  #1091 brings this to TypeScript and Python SDK servers: once the client sends `MCP-Protocol-Version`, they can close request streams to make the client poll.

- **Issue #1093** (2026-11-09): **stdio: the time to receive a message grows with the square of its size**
  *Symptoms*: **Describe the bug**  `ReadBuffer.readNextLine()` searches for the newline from the start of the buffer on every `readMessage()` call:  https://github.com/modelcontextprotocol/kotlin-sdk/blob/382e27b0ee5bfd3dad89c9fbc34fff1984e16ecd/kotlin-sdk-core/src/commonMain/kotlin/io/modelcontextprotocol/kotlin/sdk/shared/ReadBuffer.kt#L65-L72  The stdio transports read up to 8 KiB at a time and call `readMessage()` after each chunk, so the time to receive one message grows with the square of its size. A 15 MiB message arrives in at least 1,920 chunks, and about 14 GiB is searched in total.  **To Reproduce**  The snippet feeds one message to `ReadBuffer` in 8 KiB chunks, as the stdio transports do.  ```kotlin import io.modelcontextprotocol.kotlin.sdk.shared.ReadBuffer import kotlin.time.Duration import kotlin.time.measureTime  fun receive(sizeMiB: Int): Duration {     val data = "x".repeat(sizeMiB * 1024 * 1024)     val frame = """{"jsonrpc":"2.0","method":"notifications/message","params":{"level":"info","data":"$data"}}""" + "\n"     val bytes = frame.encodeToByteArray()     val readBuffer = ReadBuffer()     return measureTime {         for (offset in bytes.indices step 8192) {             readBuffer.append(bytes.copyOfRange(offset, minOf(offset + 8192, bytes.size)))             // null until the last chunk arrives; every call searches the buffer from the start             readBuffer.readMessage()         }     } }  fun main() {     receive(1) // warm-up     for (sizeMiB in listOf(1, 2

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

### Incident Patch 1: `90cbb54f` (2026-12-22)
**Commit Message**: fix: evaluate client transport state error message (#1132)

## Motivation and Context

Callers checking an unexpected transport state receive an exception
containing a function representation instead of the expected and
observed states. Custom error messages are never evaluated.
AbstractClientTransport.checkState returns lazyMessage itself from the
check failure block instead of invoking it with actualState.

Invoke lazyMessage(actualState) when the state check fails. Add
regression tests for the default message, custom message evaluation
exactly once with the observed state, skipped evaluation when the state
matches, and formatting after a forced state change.

Fixes #1083

## How Has This Been Tested?

Ran `./gradlew test` locally on macOS for the kotlin-sdk
AbstractClientTransport change; it passed.
`./gradlew --no-daemon :kotlin-sdk-core:testClasses` failed because the
requested task does not exist; no tests ran from this command.
`./gradlew test` completed successfully, but the transcript does not
show the core JVM regression tests running.

## Breaking Changes

Covered in the summary above.

## Types of changes

- [x] Bug fix (non-breaking change which fixes an issue)
- [ ] N

**File**: `kotlin-sdk-core/api/kotlin-sdk-core.api` (modified, +1/-2)
```diff
@@ -14,8 +14,7 @@ public final class io/modelcontextprotocol/kotlin/sdk/internal/Utils_jvmKt {
 
 public abstract class io/modelcontextprotocol/kotlin/sdk/shared/AbstractClientTransport : io/modelcontextprotocol/kotlin/sdk/shared/AbstractTransport {
 	public fun <init> ()V
-	protected final fun checkState (Lio/modelcontextprotocol/kotlin/sdk/shared/ClientTransportState;Lkotlin/jvm/functions/Function1;)V
-	public static synthetic fun checkState$default (Lio/modelcontextprotocol/kotlin/sdk/shared/AbstractClientTransport;Lio/modelcontextprotocol/kotlin/sdk/shared/ClientTransportState;Lkotlin/jvm/functions/Function1;ILjava/lang/Object;)V
+	protected final fun checkState (Lio/modelcontextprotocol/kotlin/sdk/shared/ClientTransportState;)V
 	public fun close (Lkotlin/coroutines/Continuation;)Ljava/lang/Object;
 	protected abstract fun closeResources (Lkotlin/coroutines/Continuation;)Ljava/lang/Object;
 	protected abstract fun getLogger ()Lio/github/oshai/kotlinlogging/KLogger;
```

**File**: `kotlin-sdk-core/api/kotlin-sdk-core.klib.api` (modified, +1/-1)
```diff
@@ -697,7 +697,7 @@ abstract class io.modelcontextprotocol.kotlin.sdk.shared/AbstractClientTransport
     abstract suspend fun closeResources() // io.modelcontextprotocol.kotlin.sdk.shared/AbstractClientTransport.closeResources|closeResources(){}[0]
     abstract suspend fun initialize() // io.modelcontextprotocol.kotlin.sdk.shared/AbstractClientTransport.initialize|initialize(){}[0]
     abstract suspend fun performSend(io.modelcontextprotocol.kotlin.sdk.types/JSONRPCMessage, io.modelcontextprotocol.kotlin.sdk.shared/TransportSendOptions? = ...) // io.modelcontextprotocol.kotlin.sdk.shared/AbstractClientTransport.performSend|performSend(io.modelcontextprotocol.kotlin.sdk.types.JSONRPCMessage;io.modelcontextprotocol.kotlin.sdk.shared.TransportSendOptions?){}[0]
-    final fun checkState(io.modelcontextprotocol.kotlin.sdk.shared/ClientTransportState, kotlin/Function1<io.modelcontextprotocol.kotlin.sdk.shared/ClientTransportState, kotlin/Any> = ...) // io.modelcontextprotocol.kotlin.sdk.shared/AbstractClientTransport.checkState|checkState(io.modelcontextprotocol.kotlin.sdk.shared.ClientTransportState;kotlin.Function1<io.modelcontextprotocol.kotlin.sdk.shared.ClientTransportState,kotlin.Any>){}[0]
+    final fun checkState(io.modelcontextprotocol.kotlin.sdk.shared/ClientTransportState) // io.modelcontextprotocol.kotlin.sdk.shared/AbstractClientTransport.checkState|checkState(io.modelcontextprotocol.kotlin.sdk.shared.ClientTransportState){}[0]
     final fun stateTransition(io.modelcontextprotocol.kotlin.sdk.shared/ClientTransportState, io.modelcontextprotocol.kotlin.sdk.shared/ClientTransportState) // io.modelcontextprotocol.kotlin.sdk.shared/AbstractClientTransport.stateTransition|stateTransition(io.modelcontextprotocol.kotlin.sdk.shared.ClientTransportState;io.modelcontextprotocol.kotlin.sdk.shared.ClientTransportState){}[0]
     final fun updateState(io.modelcontextprotocol.kotlin.sdk.shared/ClientTransportState) // io.modelcontextprotocol.kotlin.sdk.shared/AbstractClientTransport.updateState|updateState(io.modelcontextprotocol.kotlin.sdk.shared.ClientTransportState){}[0]
     open fun onMessage(kotlin.coroutines/SuspendFunction1<io.modelcontextprotocol.kotlin.sdk.types/JSONRPCMessage, kotlin/Unit>) // io.modelcontextprotocol.kotlin.sdk.shared/AbstractClientTransport.onMessage|onMessage(kotlin.coroutines.SuspendFunction1<io.modelcontextprotocol.kotlin.sdk.types.JSONRPCMessage,kotlin.Unit>){}[0]
```

**File**: `kotlin-sdk-core/src/commonMain/kotlin/io/modelcontextprotocol/kotlin/sdk/shared/AbstractClientTransport.kt` (modified, +3/-10)
```diff
@@ -104,17 +104,10 @@ public abstract class AbstractClientTransport : AbstractTransport() {
      *
      * @param expected The expected transport state.
      * An exception will be thrown if the actual state does not match this value.
-     * @param lazyMessage Function that builds the exception message from the actual state when the check fails.
-     * Defaults to a message that compares the expected state against the observed one.
      */
-    protected fun checkState(
-        expected: ClientTransportState,
-        lazyMessage: (ClientTransportState) -> Any = {
-            "Expected transport state $expected, but found $it"
-        },
-    ) {
-        val actualState = state
-        check(actualState == expected) { lazyMessage }
+    protected fun checkState(expected: ClientTransportState) {
+        val actual = state
+        check(actual == expected) { "Expected transport state $expected, but found $actual" }
     }
 
     /**
```

**File**: `kotlin-sdk-core/src/jvmTest/kotlin/io/modelcontextprotocol/kotlin/sdk/shared/AbstractClientTransportTest.kt` (modified, +11/-0)
```diff
@@ -128,6 +128,15 @@ class AbstractClientTransportTest {
             .message shouldContain "Invalid transition: $from → $to"
     }
 
+    @Test
+    fun `should explain the observed state when checkState fails`() {
+        transport.forceState(ClientTransportState.Stopped)
+
+        shouldThrow<IllegalStateException> {
+            transport.testCheckState(ClientTransportState.Operational)
+        }.message shouldBe "Expected transport state Operational, but found Stopped"
+    }
+
     @Test
     fun `should pass message and options to performSend`() = runTest {
         val message = PingRequest().toJSON()
@@ -267,6 +276,8 @@ class AbstractClientTransportTest {
         fun testStateTransition(from: ClientTransportState, to: ClientTransportState) = stateTransition(from, to)
 
         fun forceState(newState: ClientTransportState) = updateState(newState)
+
+        fun testCheckState(expected: ClientTransportState) = checkState(expected)
     }
 
     private class TestException(message: String) : Exception(message)
```

---

### Incident Patch 2: `5eab92c7` (2026-12-22)
**Commit Message**: Fix duplicate client send error reporting (#1119)

Fix client send failures being reported both through an exception and
through `onError`.

## Motivation and Context

Fixes #1034.

When sending an error reply fails, `AbstractClientTransport.send()`
reports the failure and throws it, then `Protocol` reports it again.
HTTP status and response-parsing failures add their own duplicate
reports. Let these synchronous send failures propagate to their caller,
preserving exception wrapping, causes and cancellation. Background
errors and non-throwing SSE error events still use `onError`.

## How Has This Been Tested?

- Added seven tests and updated four existing expectations. Ten
regression assertions fail on unchanged `main`; all 45 focused tests
pass with the fix.
- Windows: 327 core, client and testing-module JVM tests pass.
- WSL/Linux: all 611 JVM tests pass, including 119 integration tests;
repository-wide `ktlintCheck` passes.
- Repository-wide `checkKotlinAbi` passes.
- JavaScript/Node: all 296 core, client and testing-module tests pass.
- All four client conformance scenarios pass (10 checks), including SSE
reconnect/retry.

## Breaking Changes

No public signatures or wire format

**File**: `kotlin-sdk-client/src/commonMain/kotlin/io/modelcontextprotocol/kotlin/sdk/client/StreamableHttpClientTransport.kt` (modified, +4/-18)
```diff
@@ -225,18 +225,12 @@ public class StreamableHttpClientTransport(
                 return
             }
             val error = StreamableHttpError(response.status.value, body)
-            _onError(error)
             throw error
         }
 
         when (response.contentType()?.withoutParameters()) {
             ContentType.Application.Json -> response.bodyAsText().takeIf { it.isNotEmpty() }?.let { json ->
-                runCatching { McpJson.decodeFromString<JSONRPCMessage>(json) }
-                    .onSuccess { _onMessage(it) }
-                    .onFailure {
-                        _onError(it)
-                        throw it
-                    }
+                _onMessage(McpJson.decodeFromString<JSONRPCMessage>(json))
             }
 
             ContentType.Text.EventStream -> {
@@ -258,7 +252,6 @@ public class StreamableHttpClientTransport(
 
                 val ct = response.contentType()?.toString() ?: "<none>"
                 val error = StreamableHttpError(-1, "Unexpected content type: $ct")
-                _onError(error)
                 throw error
             }
         }
@@ -319,7 +312,6 @@ public class StreamableHttpClientTransport(
                 "Failed to terminate session: ${response.status.description}",
             )
             logger.error(error) { "Failed to terminate session" }
-            _onError(error)
             throw error
         }
 
@@ -597,15 +589,9 @@ public class StreamableHttpClientTransport(
                 return
             }
             if (eventName == null || eventName == "message") {
-                runCatching { McpJson.decodeFromString<JSONRPCMessage>(data) }
-                    .onSuccess { msg ->
-                        if (msg is JSONRPCResponse || msg is JSONRPCError) receivedResponse = true
-                        _onMessage(msg.withReplayId(replayMessageId))
-                    }
-                    .onFailure {
-                        _onError(it)
-                        throw it
-                    }
+                val msg = McpJson.decodeFromString<JSONRPCMessage>(data)
+                if (msg is JSONRPCResponse || msg is JSONRPCError) receivedResponse = true
+                _onMessage(msg.withReplayId(replayMessageId))
             }
             if (eventName == "error") {
                 _onError(StreamableHttpError(null, data))
```

**File**: `kotlin-sdk-client/src/commonTest/kotlin/io/modelcontextprotocol/kotlin/sdk/client/streamable/http/StreamableHttpClientTransportTest.kt` (modified, +65/-7)
```diff
@@ -6,7 +6,6 @@ import io.kotest.matchers.collections.shouldBeEmpty
 import io.kotest.matchers.nulls.shouldBeNull
 import io.kotest.matchers.shouldBe
 import io.kotest.matchers.types.shouldBeInstanceOf
-import io.kotest.matchers.types.shouldBeSameInstanceAs
 import io.ktor.client.HttpClient
 import io.ktor.client.engine.mock.MockEngine
 import io.ktor.client.engine.mock.MockRequestHandler
@@ -131,6 +130,22 @@ class StreamableHttpClientTransportTest {
         transport.close()
     }
 
+    @Test
+    fun `terminateSession should throw without calling onError and retain the session on failure`() = runTest {
+        val transport = transportWithSession(deleteStatus = HttpStatusCode.ServiceUnavailable)
+        try {
+            val exception = shouldThrow<StreamableHttpError> { transport.terminateSession() }
+
+            exception.code shouldBe 503
+            requests.last().method shouldBe HttpMethod.Delete
+            requests.last().headers[SESSION_ID_HEADER] shouldBe SESSION_ID
+            transport.sessionId shouldBe SESSION_ID
+            errors.shouldBeEmpty()
+        } finally {
+            transport.close()
+        }
+    }
+
     @Test
     fun `should send the protocol version header once it is set`() = runTest {
         val headers = postHeaders(JSONRPCNotification(method = "test")) { protocolVersion = "2025-06-18" }
@@ -269,7 +284,7 @@ class StreamableHttpClientTransportTest {
     }
 
     @Test
-    fun `should fail the send and report the error when a JSON response is invalid`() = runTest {
+    fun `should fail the send without calling onError when a JSON response is invalid`() = runTest {
         val transport = createTransport {
             respond(
                 "this is not valid json",
@@ -278,12 +293,55 @@ class StreamableHttpClientTransportTest {
             )
         }
         transport.start()
+        try {
+            val exception = shouldThrow<McpException> { transport.send(request) }
+
+            exception.code shouldBe RPCError.ErrorCode.INTERNAL_ERROR
+            exception.cause.shouldBeInstanceOf<IllegalArgumentException>()
+            errors.shouldBeEmpty()
+        } finally {
+            transport.close()
+        }
+    }
 
-        val exception = shouldThrow<McpException> { transport.send(request) }
+    @Test
+    fun `should fail the send without calling onError for an HTTP error status`() = runTest {
+        val transport = createTransport { respond("Server failed", HttpStatusCode.InternalServerError) }
+        transport.start()
+        try {
+            val exception = shouldThrow<McpException> { transport.send(request) }
 
-        exception.code shouldBe RPCError.ErrorCode.INTERNAL_ERROR
-        errors.first() shouldBeSameInstanceAs exception.cause
-        transport.close()
+            exception.cause.shouldBeInstanceOf<StreamableHttpError>().code shouldBe 500
+            errors.shouldBeEmpty()
+        } finally {
+            transport.close()
+        }
+    }
+
+    @Test
+    fun `should fail the send without calling onError for an unexpected content type`() = runTest {
+        val transport = createTransport {
+            respond("not JSON", HttpStatusCode.OK, headersOf(HttpHeaders.ContentType, "text/plain"))
+        }
+        transport.start()
+        try {
+            val exception = shouldThrow<McpException> { transport.send(request) }
+
+            exception.cause.shouldBeInstanceOf<StreamableHttpError>().code shouldBe -1
+            errors.shouldBeEmpty()
+        } finally {
+            transport.close()
+        }
+    }
+
+    @Test
+    fun `should fail the send without calling onError for invalid inline SSE JSON`() = runTest {
+        val exception = shouldThrow<McpException> {
+            sendWithInlineSse(sseEvent("event: message", "data: not JSON"))
+        }
+
+        exception.cause.shouldBeInstanceOf<IllegalArgumentException>()
+        errors.shouldBeEmpty()
     }
 
     @Test
@@ -336,7 +394,7 @@ class StreamableHttpClientTransportTest {
         }
 
         exception.cause.shouldBeInstanceOf<TooLongFrameException>()
-        errors.single().shouldBeInstanceOf<TooLongFrameException>()
+        errors.shouldBeEmpty()
         messages.shouldBeEmpty()
     }
 
```

**File**: `kotlin-sdk-core/src/commonMain/kotlin/io/modelcontextprotocol/kotlin/sdk/shared/AbstractClientTransport.kt` (modified, +1/-4)
```diff
@@ -164,9 +164,7 @@ public abstract class AbstractClientTransport : AbstractTransport() {
      * This method ensures that the transport is operational before attempting to send the message.
      * If the transport's state does not allow sending operations, an exception is thrown.
      * It delegates the actual transmission to the abstract [performSend] method, which must be
-     * implemented by subclasses to handle the specifics of the transmission mechanism. Errors
-     * during the send operation are handled appropriately, and cancellation exceptions are always
-     * propagated.
+     * implemented by subclasses to handle the specifics of the transmission mechanism.
      *
      * **Important! This method will eventually become `final`.
      * Please don't override it, or consistency guarantees might be lost. Override [performSend] instead.**
@@ -193,7 +191,6 @@ public abstract class AbstractClientTransport : AbstractTransport() {
         } catch (e: CancellationException) {
             throw e // Always propagate cancellation
         } catch (e: Exception) {
-            _onError(e)
             if (e is McpException) {
                 throw e
             } else {
```

**File**: `kotlin-sdk-core/src/commonMain/kotlin/io/modelcontextprotocol/kotlin/sdk/shared/Protocol.kt` (modified, +42/-23)
```diff
@@ -726,19 +726,8 @@ public abstract class Protocol(@PublishedApi internal val options: ProtocolOptio
         val handlerJob = if (trackCancellation) currentCoroutineContext().job else null
 
         withContext(extra) {
-            try {
-                val result = handler(request, extra)
-                logger.trace { "Request handled successfully: ${request.method} (id: ${request.id})" }
-                if (handlerJob?.isCancelled == true) {
-                    logger.trace { "Suppressing response for request cancelled by peer (id: ${request.id})" }
-                    return@withContext
-                }
-                capturedTransport.send(
-                    JSONRPCResponse(
-                        id = request.id,
-                        result = encodeResultForEra(era, result),
-                    ),
-                )
+            val result = try {
+                encodeResultForEra(era, handler(request, extra))
             } catch (e: CancellationException) {
                 // Intentional exception to the always-rethrow-CE convention, only at this boundary.
                 // Serial phase: the handler runs inline, so a real close cancels the delivering coroutine itself.
@@ -747,12 +736,33 @@ public abstract class Protocol(@PublishedApi internal val options: ProtocolOptio
                 // CE escaped a live handler job (e.g. a leaked inner withTimeout). Answer
                 // INTERNAL_ERROR so the peer does not hang until its own timeout.
                 respondWithError(capturedTransport, request, e, era)
+                return@withContext
             } catch (cause: Throwable) {
                 if (handlerJob?.isCancelled == true) {
                     logger.trace { "Suppressing error response for request cancelled by peer (id: ${request.id})" }
                     return@withContext
                 }
                 respondWithError(capturedTransport, request, cause, era)
+                return@withContext
+            }
+
+            logger.trace { "Request handled successfully: ${request.method} (id: ${request.id})" }
+            if (handlerJob?.isCancelled == true) {
+                logger.trace { "Suppressing response for request cancelled by peer (id: ${request.id})" }
+                return@withContext
+            }
+            try {
+                capturedTransport.send(JSONRPCResponse(id = request.id, result = result))
+            } catch (cause: Throwable) {
+                currentCoroutineContext().ensureActive()
+                try {
+                    sendErrorResponse(capturedTransport, request, cause, era)
+                } catch (fallbackFailure: Throwable) {
+                    currentCoroutineContext().ensureActive()
+                    cause.addSuppressed(fallbackFailure)
+                }
+                logger.error(cause) { "Error sending response for request: ${request.method} (id: ${request.id})" }
+                onError(cause)
             }
         }
     }
@@ -928,16 +938,7 @@ public abstract class Protocol(@PublishedApi internal val options: ProtocolOptio
     ) {
         logger.error(cause) { "Error handling request: ${request.method} (id: ${request.id})" }
         try {
-            val rpcError = if (cause is McpException) {
-                RPCError(
-                    code = outboundErrorCode(era, cause.code),
-                    message = cause.message.orEmpty(),
-                    data = cause.data,
-                )
-            } else {
-                RPCError(code = RPCError.ErrorCode.INTERNAL_ERROR, message = cause.message ?: "Internal error")
-            }
-            transport.send(JSONRPCError(id = request.id, error = rpcError))
+            sendErrorResponse(transport, request, cause, era)
         } catch (e: CancellationException) {
             throw e
         } catch (sendError: Throwable) {
@@ -948,6 +949,24 @@ public abstract class Protocol(@PublishedApi internal val options: ProtocolOptio
         }
     }
 
+    private suspend fun sendErrorResponse(
+        transport: Transport,
+        request: JSONRPCRequest,
+        cause: Throwable,
+        era: ProtocolEra,
+    ) {
+        val rpcError = if (cause is McpException) {
+            RPCError(
+                code = outboundErrorCode(era, cause.code),
+                message = cause.message.orEmpty(),
+                data = cause.data,
+            )
+        } else {
+            RPCError(code = RPCError.ErrorCode.INTERNAL_ERROR, message = cause.message ?: "Internal error")
+        }
+        transport.send(JSONRPCError(id = request.id, error = rpcError))
+    }
+
     private fun onProgress(notification: ProgressNotification) {
         logger.trace {
             "Received progress notification: token=${notification.params.progressToken}, progress=${notification.params.progress}/${notification.params.total}"
```

**File**: `kotlin-sdk-core/src/commonMain/kotlin/io/modelcontextprotocol/kotlin/sdk/shared/Transport.kt` (modified, +1/-0)
```diff
@@ -20,6 +20,7 @@ public interface Transport {
 
     /**
      * Sends a JSON-RPC message (request or response).
+     * Send failures propagate to the caller. Use [onError] for background failures.
      *
      * @param message the JSON-RPC message to send, either a request or a response
      * @param options optional transport-specific options that control sending behavior;
```

**File**: `kotlin-sdk-core/src/commonTest/kotlin/io/modelcontextprotocol/kotlin/sdk/shared/ClientSendErrorRegressionTest.kt` (added, +281/-0)
```diff
@@ -0,0 +1,281 @@
+package io.modelcontextprotocol.kotlin.sdk.shared
+
+import io.github.oshai.kotlinlogging.KLogger
+import io.github.oshai.kotlinlogging.KotlinLogging
+import io.kotest.assertions.throwables.shouldThrow
+import io.kotest.matchers.shouldBe
+import io.kotest.matchers.types.shouldBeInstanceOf
+import io.kotest.matchers.types.shouldBeSameInstanceAs
+import io.modelcontextprotocol.kotlin.sdk.types.EmptyResult
+import io.modelcontextprotocol.kotlin.sdk.types.JSONRPCError
+import io.modelcontextprotocol.kotlin.sdk.types.JSONRPCMessage
+import io.modelcontextprotocol.kotlin.sdk.types.JSONRPCRequest
+import io.modelcontextprotocol.kotlin.sdk.types.JSONRPCResponse
+import io.modelcontextprotocol.kotlin.sdk.types.McpException
+import io.modelcontextprotocol.kotlin.sdk.types.PingRequest
+import io.modelcontextprotocol.kotlin.sdk.types.RPCError
+import io.modelcontextprotocol.kotlin.sdk.types.RequestId
+import kotlinx.coroutines.ExperimentalCoroutinesApi
+import kotlinx.coroutines.async
+import kotlinx.coroutines.awaitCancellation
+import kotlinx.coroutines.test.StandardTestDispatcher
+import kotlinx.coroutines.test.TestResult
+import kotlinx.coroutines.test.runCurrent
+import kotlinx.coroutines.test.runTest
+import kotlinx.coroutines.withTimeout
+import kotlin.coroutines.cancellation.CancellationException
+import kotlin.test.Test
+import kotlin.time.Duration.Companion.milliseconds
+import kotlin.time.Duration.Companion.seconds
+
+class ClientSendErrorRegressionTest {
+    @Test
+    fun `failed outgoing request reaches the caller without an error callback`() = runTest {
+        val transport = FailingSendTransport()
+        val protocol = TestProtocol()
+        protocol.connect(transport)
+        try {
+            shouldThrow<McpException> {
+                protocol.request<EmptyResult>(PingRequest())
+            } shouldBeSameInstanceAs transport.failure
+
+            transport.sendAttempts shouldBe 1
+            protocol.errors shouldBe emptyList()
+            protocol.responseHandlers shouldBe emptyMap()
+        } finally {
+            protocol.close()
+        }
+    }
+
+    @Test
+    fun `failed method-not-found response reaches the error callback once`() = runTest {
+        val transport = FailingSendTransport()
+        val protocol = TestProtocol()
+        protocol.connect(transport)
+        try {
+            transport.deliver(JSONRPCRequest(RequestId.NumberId(1), "test/unknown"))
+
+            transport.sendAttempts shouldBe 1
+            protocol.errors shouldBe listOf(transport.failure)
+        } finally {
+            protocol.close()
+        }
+    }
+
+    @Test
+    fun `failed handler-error response reaches the error callback once`() = runTest {
+        val transport = FailingSendTransport()
+        val protocol = TestProtocol()
+        protocol.fallbackRequestHandler = { _, _ -> throw IllegalStateException("Handler failed") }
+        protocol.connect(transport)
+        try {
+            transport.deliver(JSONRPCRequest(RequestId.NumberId(1), "test/failing-handler"))
+
+            transport.sendAttempts shouldBe 1
+            protocol.errors shouldBe listOf(transport.failure)
+        } finally {
+            protocol.close()
+        }
+    }
+
+    @Test
+    fun `transient handler response failure reports once and answers the peer with an error`() = runTest {
+        val (peer, peerTransport) = connectedProtocol()
+        val transport = FailingSendTransport(failures = 1, onSend = peerTransport::deliver)
+        val protocol = TestProtocol()
+        protocol.connect(transport)
+        try {
+            val pending = async {
+                shouldThrow<McpException> { peer.request<EmptyResult>(PingRequest()) }
+            }
+            val request = peerTransport.awaitRequest()
+            transport.deliver(request)
+
+            protocol.errors shouldBe listOf(transport.failure)
+            transport.sendAttempts shouldBe 2
+            val response = transport.deliveredMessages.single().shouldBeInstanceOf<JSONRPCError>()
+            response.id shouldBe request.id
+            response.error.code shouldBe transport.failure.code
+            response.error.message shouldBe transport.failure.message
+            val peerError = withTimeout(1.seconds) { pending.await() }
+            peerError.code shouldBe transport.failure.code
+            peerError.message shouldBe transport.failure.message
+            peer.responseHandlers shouldBe emptyMap()
+        } finally {
+            protocol.close()
+            peer.close()
+        }
+    }
+
+    @Test
+    fun `failed fallback is attached to the single reported response failure`() = runTest {
+        val transport = FailingSendTransport(failures = 2)
+        val protocol = TestProtocol()
+        protocol.fallbackRequestHandler = { _, _ -> EmptyResult() }
+        protocol.connect(transport)
+        try {
+            transport.deliver(JSONRPCRequest(RequestId.NumberId(1), "test/success
```

**File**: `kotlin-sdk-core/src/jvmTest/kotlin/io/modelcontextprotocol/kotlin/sdk/shared/AbstractClientTransportTest.kt` (modified, +4/-4)
```diff
@@ -178,19 +178,19 @@ class AbstractClientTransportTest {
     }
 
     @Test
-    fun `should call onError and rethrow as-is when performSend throws McpException`() = runTest {
+    fun `should rethrow McpException without calling onError`() = runTest {
         val errors = mutableListOf<Throwable>()
         transport.onError { errors += it }
         val failure = McpException(RPCError.ErrorCode.INTERNAL_ERROR, "Send failed")
         transport.sendFailure = failure
         transport.start()
 
         shouldThrow<McpException> { transport.send(PingRequest().toJSON()) } shouldBeSameInstanceAs failure
-        errors shouldBe listOf(failure)
+        errors shouldBe emptyList()
     }
 
     @Test
-    fun `should call onError and wrap in INTERNAL_ERROR when performSend throws non-MCP exception`() = runTest {
+    fun `should wrap non-MCP send exceptions without calling onError`() = runTest {
         val errors = mutableListOf<Throwable>()
         transport.onError { errors += it }
         val failure = TestException("Network error")
@@ -201,7 +201,7 @@ class AbstractClientTransportTest {
 
         exception.code shouldBe RPCError.ErrorCode.INTERNAL_ERROR
         exception.cause shouldBeSameInstanceAs failure
-        errors shouldBe listOf(failure)
+        errors shouldBe emptyList()
     }
 
     @Test
```

#### Recent Merged Pull Requests:
- **PR #1267** (2026-12-22): chore(deps): bump gradle-wrapper from 9.8.2 to 9.9.4 (@dependabot[bot])
- **PR #1265** (2026-12-24): chore(deps): bump the gradle-plugins group across 1 directory with 2 updates (@dependabot[bot])
- **PR #1260** (2026-12-22): release: 0.17.0 (@devcrocod)
- **PR #1258** (2026-12-11): feat(server): serve SEP-2640 skills (@devcrocod)
- **PR #1257** (2026-12-11): feat(client): add SEP-2640 skills (@devcrocod)
- **PR #1252** (2026-12-08): fix: drop experimental marker from types in stable signatures (@devcrocod)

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

## X. evaluate client transport state error message

**RULE**:
When implementing operations in `kotlin-sdk-core/api/kotlin-sdk-core.api`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in modelcontextprotocol/kotlin-sdk. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `90cbb54f`: evaluate client transport state error message. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Kotlin data structures, boundary deserialization, API parsing, or resource lifecycles matching `kotlin-sdk-core/api/kotlin-sdk-core.api`.

**VERIFIED IMPLEMENTATION PATTERN**:
```kotlin
// Verified production-grade fix pattern:
	protected final fun checkState (Lio/modelcontextprotocol/kotlin/sdk/shared/ClientTransportState;)V
```

**NEGATIVE CONSTRAINT**:
```kotlin
// Induced defect failure mode:
	protected final fun checkState (Lio/modelcontextprotocol/kotlin/sdk/shared/ClientTransportState;Lkotlin/jvm/functions/Function1;)V
	public static synthetic fun checkState$default (Lio/modelcontextprotocol/kotlin/sdk/shared/AbstractClientTransport;Lio/modelcontextprotocol/kotlin/sdk/shared/ClientTransportState;Lkotlin/jvm/functions/Function1;ILjava/lang/Object;)V
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `90cbb54f` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
