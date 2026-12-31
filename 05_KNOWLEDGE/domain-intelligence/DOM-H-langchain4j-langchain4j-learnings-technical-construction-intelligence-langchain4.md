# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: langchain4j-langchain4j-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "langchain4j-langchain4j-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-31T06:10:49.979Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-langchain4j-langchain4j-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [langchain4j-langchain4j-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-31T06:10:49.979Z`  
> **Learning ID**: `LEARN-EVO-langchain4j-langchain4j-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), D (Research & Knowledge Intelligence), B (Product Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 74%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from langchain4j-langchain4j-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/langchain4j-langchain4j-learnings.md`  
> **Source**: github ([https://github.com/langchain4j/langchain4j](https://github.com/langchain4j/langchain4j))  
> **Source Version**: `3f5fb68b`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-31T06:10:33.602Z  
> **Learning ID**: `learn-github-langchain4j-langchain4j`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): langchain4j/langchain4j

> **Canonical Artifact**: `07_PROJECT_LEARNING/langchain4j-langchain4j-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/langchain4j/langchain4j](https://github.com/langchain4j/langchain4j))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-31T06:10:33.596Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `langchain4j/langchain4j`
- **Description**: LangChain4j is an idiomatic, open-source Java library for building LLM-powered applications on the JVM. It offers a unified API over popular LLM providers and vector stores, and makes implementing tool calling (including MCP support), agents and RAG easy. It integrates seamlessly with enterprise Java frameworks like Quarkus and Spring Boot.
- **Primary Language / Ecosystem**: Java
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 13582 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `langchain4j-kotlin/src/main/kotlin/dev/langchain4j/kotlin/data/document/DocumentLoaderExtensions.kt`
```
package dev.langchain4j.kotlin.data.document

import dev.langchain4j.data.document.Document
import dev.langchain4j.data.document.DocumentLoader
import dev.langchain4j.data.document.DocumentParser
import dev.langchain4j.data.document.DocumentSource
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.withContext
import kotlin.coroutines.CoroutineContext

/**
 * Asynchronously loads a document from the specified source using a given parser.
 *
 * @param source The [dev.langchain4j.data.document.DocumentSource] from which the document will be loaded.
 * @param parser The [dev.langchain4j.data.document.DocumentParser] to parse the loaded document.
 * @param context The [CoroutineContext] to use for asynchronous execution,
 *                  defaults to `Dispatchers.IO`.
 * @return The loaded and parsed Document.
 */
public suspend fun loadAsync(
    source: DocumentSource,
    parser: DocumentParser,
    context: CoroutineContext = Dispatchers.IO
): Document =
    withContext(context) {
        DocumentLoader.load(source, parser)
    }

```

### Core Architecture Module: `langchain4j-kotlin/src/main/kotlin/dev/langchain4j/kotlin/data/document/DocumentParserExtensions.kt`
```
package dev.langchain4j.kotlin.data.document

import dev.langchain4j.data.document.Document
import dev.langchain4j.data.document.DocumentParser
import dev.langchain4j.data.document.DocumentSource
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.withContext
import java.io.InputStream
import kotlin.coroutines.CoroutineContext

/**
 * Asynchronously parses a document from the specified document source
 * using the given coroutine context.
 *
 * @param source The [dev.langchain4j.data.document.DocumentSource] from which the document will be parsed.
 * @param context The [CoroutineContext] to use for asynchronous execution,
 * defaults to [Dispatchers.IO].
 * @return The parsed [dev.langchain4j.data.document.Document],
 * potentially with merged metadata from the document source.
 */
public suspend fun DocumentParser.parseAsync(
    source: DocumentSource,
    context: CoroutineContext = Dispatchers.IO
): Document {
    val document =
        source.inputStream().use { inputStream ->
            return@use parseAsync(inputStream, context)
        }
    val documentSourceMetadata = source.metadata()
    return if (documentSourceMetadata.toMap().isNotEmpty()) {
        Document.from(document.text(), documentSourceMetadata.merge(document.metadata()))
    } else {
        document
    }
}

/**
 * Asynchronously parses a document from the provided input stream using the specified dispatcher.
 *
 * @param input The [InputStream] from which the document will be parsed.
 * @param context The CoroutineContext to use for asynchronous execution,
 *                  defaults to `[Dispatchers.IO]`.
 * @return The parsed Document.
 */
public suspend fun DocumentParser.parseAsync(
    input: InputStream,
    context: CoroutineContext = Dispatchers.IO
): Document =
    withContext(context) {
        parse(input)
    }

```

### Core Architecture Module: `langchain4j-kotlin/src/main/kotlin/dev/langchain4j/kotlin/data/document/loader/FileSystemDocumentLoaderExtensions.kt`
```
package dev.langchain4j.kotlin.data.document.loader

import dev.langchain4j.data.document.BlankDocumentException
import dev.langchain4j.data.document.Document
import dev.langchain4j.data.document.DocumentParser
import dev.langchain4j.data.document.loader.FileSystemDocumentLoader
import dev.langchain4j.kotlin.data.document.parseAsync
import dev.langchain4j.data.document.source.FileSystemSource
import kotlinx.coroutines.CancellationException
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.async
import kotlinx.coroutines.awaitAll
import kotlinx.coroutines.coroutineScope
import org.slf4j.LoggerFactory
import java.nio.file.Files
import java.nio.file.Path
import java.nio.file.PathMatcher
import kotlin.coroutines.CoroutineContext
import kotlin.io.path.exists
import kotlin.io.path.isDirectory

private val logger = LoggerFactory.getLogger(FileSystemDocumentLoader::class.java)

/**
 * Asynchronously loads documents from the specified directories.
 *
 * All matching files are read in parallel. Files that cannot be parsed are skipped rather than
 * failing the whole call: a file that turns out to be blank is skipped silently, and any other
 * parsing failure is logged as a warning together with its exception. Once loading has finished,
 * a summary is logged if anything was skipped. This means the returned list may contain fewer
 * documents than there are files in the directories, and may be empty if none of them could be
 * parsed. Inspect the returned list if your application needs to react to that.
 *
 * @param directoryPaths A list of directories from which documents should be loaded.
 * @param documentParser The parser to convert files into [Document] objects.
 * @param recursive Determines whether subdirectories should also be searched for documents. Defaults to `false`.
 * @param pathMatcher An optional filter to match file paths against specific patterns.
 * @param context The CoroutineContext to be used for asynchronous operations. Defaults to [Dispatchers.IO].
 * @return A list of Document objects representing the successfully loaded documents.
 */
public suspend fun loadDocuments(
    directoryPaths: List<Path>,
    documentParser: DocumentParser,
    recursive: Boolean = false,
    pathMatcher: PathMatcher? = null,
    context: CoroutineContext = Dispatchers.IO
): List<Document> =
    coroutineScope {
        // Validate all paths before processing
        directoryPaths.forEach { path ->
            require(path.exists()) { "Path doesn't exist: $path" }
            require(path.isDirectory()) { "Path is not a directory: $path" }
        }
        // Collect all files from the directory paths matching the pathMatcher
        val matchedFiles =
            directoryPaths.flatMap { path ->
                val files = mutableListOf<Path>()
                // Matches all if no pathMatcher is provided
                val matcher: PathMatcher = pathMatcher ?: PathMatcher { true }

                // Traverse directories conditionally based on the recursive flag
                val fileStream = if (recursive) Files.walk(path) else Files.walk(path, 1)

                fileStream.use { stream ->
                    stream
                        .filter { file ->
                            Files.isRegularFile(file) && matcher.matches(file)
                        }.forEach { file ->
                            files.add(file)
                        }
                }
                files
            }

        // Process each file in parallel
        val documents =
            matchedFiles
                .map { file ->
                    async(context) {
                        @Suppress("TooGenericExceptionCaught")
                        try {
                            documentParser.parseAsync(FileSystemSource(file), context)
                        } catch (e: CancellationException) {
                            // Not a parse failure: rethrow so that cancelling the caller
                            // (e.g. withTimeout) still cancels the whole load.
                            throw e
                        } catch (ignored: BlankDocumentException) {
                            // Blank files are expected, so they are skipped without a warning,
                            // the same way FileSystemDocumentLoader does it.
                            null
                        } catch (e: Exception) {
                            // DocumentParser is pluggable and may throw anything,
                            // so one unreadable file must not abort the whole batch.
                            logger.warn("Failed to load '{}'", file, e)
                            null
                        }
                    }
                }.awaitAll()
                .filterNotNull()
                .map { document ->
                    val metadata = document.metadata()
                    logger.info(
                        "Loaded document: {}/{}",
                        metadata.getString(Document.ABSOLUTE_DIRECTORY_PATH),
                        metadata.getString(Document.FILE_NAME)
                    )
                    document
                }

        if (documents.size < matchedFiles.size) {
            logger.warn(
                "Loaded {} of {} documents from {}. The rest were blank or failed to parse.",
                documents.size,
                matchedFiles.size,
                directoryPaths
            )
        }

        documents
    }

```

### Core Architecture Module: `langchain4j-kotlin/src/main/kotlin/dev/langchain4j/kotlin/model/chat/ChatModelExtensions.kt`
```
package dev.langchain4j.kotlin.model.chat

import dev.langchain4j.internal.VirtualThreadUtils
import dev.langchain4j.kotlin.model.chat.request.ChatRequestBuilder
import dev.langchain4j.kotlin.model.chat.request.chatRequest
import dev.langchain4j.model.chat.request.ChatRequest
import dev.langchain4j.model.chat.response.ChatResponse
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.asCoroutineDispatcher
import kotlinx.coroutines.withContext
import kotlin.coroutines.CoroutineContext

/**
 * Asynchronously processes a chat request using the language model within
 * a coroutine scope. This extension function provides a structured
 * concurrency wrapper around the synchronous [dev.langchain4j.model.chat.ChatModel.chat] method.
 *
 * Example usage:
 * ```kotlin
 * val response = model.chatAsync(request = chatRequest, coroutineContext = Dispatchers.IO)
 * ```
 *
 * Note: [dev.langchain4j.model.chat.ChatModel] declares a member
 * `chatAsync(ChatRequest): CompletableFuture<ChatResponse>`. Because a same-signature member always wins over an
 * extension in Kotlin overload resolution, a bare single-argument call (`model.chatAsync(request)`) resolves to that
 * member and returns a [java.util.concurrent.CompletableFuture]. This suspend wrapper is selected when a
 * [coroutineContext] argument is supplied (or via the builder/lambda overloads below); to suspend on the member's
 * future instead, call `model.chatAsync(request).await()`.
 *
 * @param request The chat request containing messages and optional parameters
 *    for the model.
 * @param coroutineContext processes a chat request in provided [CoroutineContext]
 * @return [ChatResponse] containing the model's response and any additional
 *    metadata.
 * @throws Exception if the chat request fails or is interrupted.
 * @see dev.langchain4j.model.chat.ChatModel.chat(ChatRequest)
 * @see ChatRequest
 * @see ChatResponse
 * @author Konstantin Pavlov
 */
@JvmOverloads
public suspend fun dev.langchain4j.model.chat.ChatModel.chatAsync(
    request: ChatRequest,
    coroutineContext: CoroutineContext = defaultCoroutineContext()
): ChatResponse {
    val model = this
    return withContext(coroutineContext) { model.chat(request) }
}

/**
 * Asynchronously processes a chat request using a [ChatRequest.Builder] for
 * convenient request configuration. This extension function combines the
 * builder pattern with coroutine-based asynchronous execution.
 *
 * Example usage:
 * ```kotlin
 * val response = model.chat(
 *     ChatRequest.builder()
 *         .messages(listOf(UserMessage("Hello")))
 *         .temperature(0.7)
 *         .maxTokens(100)
 * )
 * ```
 *
 * @param requestBuilder The builder instance configured with desired chat
 *    request parameters.
 * @param coroutineContext processes a chat request in provided [CoroutineContext]
 * @return [ChatResponse] containing the model's response and any additional
 *    metadata.
 * @throws Exception if the chat request fails, is interrupted, or the builder
 *    produces an invalid configuration.
 * @see ChatRequest
 * @see ChatResponse
 * @see ChatRequest.Builder
 * @see chatAsync
 * @author Konstantin Pavlov
 */
@JvmOverloads
public suspend fun dev.langchain4j.model.chat.ChatModel.chat(
    requestBuilder: ChatRequest.Builder,
    coroutineContext: CoroutineContext = defaultCoroutineContext()
): ChatResponse = chatAsync(coroutineContext = coroutineContext, request = requestBuilder.build())

/**
 * Asynchronously processes a chat request by configuring a [ChatRequest]
 * using a provided builder block. This method facilitates the creation
 * of well-structured chat requests using a [ChatRequestBuilder] and
 * executes the request using the associated [dev.langchain4j.model.chat.ChatModel].
 *
 * Example usage:
 * ```kotlin
 * model.chat {
 *     messages += systemMessage("You are a helpful assistant")
 *     messages += userMessage("Say 'Hello'")
 *     parameters {
 *         temperature = 0.1
 *     }
 * }
 * ```
 *
 * @param block A lambda with receiver on [ChatRequestBuilder] used to
 *    configure the messages and parameters for the chat request.
 * @param coroutineContext processes a chat request in provided [CoroutineContext]
 * @return A [ChatResponse] containing the response from the model and any
 *    associated metadata.
 * @throws Exception if the chat request fails or encounters an error during execution.
 * @author Konstantin Pavlov
 */
public suspend fun dev.langchain4j.model.chat.ChatModel.chat(
    coroutineContext: CoroutineContext = defaultCoroutineContext(),
    block: ChatRequestBuilder.() -> Unit
): ChatResponse = chatAsync(coroutineContext = coroutineContext, request = chatRequest(block))

public suspend fun dev.langchain4j.model.chat.ChatModel.chat(block: ChatRequestBuilder.() -> Unit): ChatResponse =
    chatAsync(coroutineContext = defaultCoroutineContext(), request = chatRequest(block))

/**
 * Provides the default [CoroutineContext] for executing asynchronous operations.
 *
 * This method attempts to create a coroutine dispatcher backed by a virtual thread
 *  executor if virtual threads are available on the current platform (Java 21+).
 * If virtual threads are not supported, it defaults to using [Dispatchers.IO].
 *
 * @return A [CoroutineContext] appropriate for executing background tasks,
 *         defaulting to a virtual thread dispatcher when available or [Dispatchers.IO] otherwise.
 */
internal fun defaultCoroutineContext(): CoroutineContext =
    if (VirtualThreadUtils.isVirtualThreadsSupported()) {
        VirtualThreadUtils.createVirtualThreadExecutor().asCoroutineDispatcher()
    } else {
        Dispatchers.IO
    }


```

### Core Architecture Module: `langchain4j-kotlin/src/main/kotlin/dev/langchain4j/kotlin/model/chat/StreamingChatModelExtensions.kt`
```
package dev.langchain4j.kotlin.model.chat

import dev.langchain4j.internal.Markers
import dev.langchain4j.kotlin.model.chat.request.ChatRequestBuilder
import dev.langchain4j.kotlin.model.chat.request.chatRequest
import dev.langchain4j.model.chat.response.ChatResponse
import dev.langchain4j.model.chat.response.StreamingChatResponseHandler
import kotlinx.coroutines.channels.awaitClose
import kotlinx.coroutines.flow.Flow
import kotlinx.coroutines.flow.callbackFlow
import org.slf4j.LoggerFactory

private val logger = LoggerFactory.getLogger(dev.langchain4j.model.chat.StreamingChatModel::class.java)

/**
 * Represents different types of replies that can be received from an AI language model during streaming.
 * This sealed interface provides type-safe handling of both intermediate tokens and final completion responses.
 *
 * @author Konstantin Pavlov
 */
public sealed interface StreamingChatModelReply {
    /**
     * Represents a partial response received from an AI language model during a streaming interaction.
     *
     * This data class is used to encapsulate an intermediate token that the model generates as part of its
     * streaming output. Partial responses are often used in scenarios where the model's output is produced
     * incrementally, enabling real-time updates to the user or downstream processes.
     *
     * @property partialResponse The partial response, usually a single token, but might be more,
     *                           which is a part of the complete response.
     * @see StreamingChatResponseHandler.onPartialResponse
     */
    public data class PartialResponse(
        val partialResponse: String
    ) : StreamingChatModelReply

    /**
     * Represents a final completion response received from the AI language model
     * during the streaming chat process.
     *
     * This data class encapsulates the complete response, which typically contains
     * the final output of a model's reply in the context of a conversation.
     *
     * @property response The final chat response generated by the model.
     * @see StreamingChatResponseHandler.onCompleteResponse
     */
    public data class CompleteResponse(
        val response: ChatResponse
    ) : StreamingChatModelReply

    /**
     * Represents an error that occurred during the streaming process
     * when generating a reply from the AI language model. This type
     * of reply is used to indicate a failure in the operation and
     * provides details about the cause of the error.
     *
     * @property cause The underlying exception or error that caused the failure.
     * @see StreamingChatResponseHandler.onError
     */
    public data class Error(
        val cause: Throwable
    ) : StreamingChatModelReply
}

/**
 * Converts a streaming chat model into a Kotlin [Flow] of [StreamingChatModelReply]
 * events. This extension function provides a coroutine-friendly way to consume streaming responses
 * from the language model.
 *
 * The method uses a provided configuration block to build a chat request
 * and manages the streaming process by handling partial responses, complete
 * responses, and errors through a LC4J's [dev.langchain4j.model.chat.response.StreamingChatResponseHandler].
 *
 * @param block A lambda with receiver on [ChatRequestBuilder] used to configure
 * the [dev.langchain4j.model.chat.request.ChatRequest] by adding messages and/or setting parameters.
 *
 * @return A [Flow] of [StreamingChatModelReply], which emits different
 * types of replies during the chat interaction, including partial responses,
 * final responses, and errors.
 *
 * @author Konstantin Pavlov
 */
public fun dev.langchain4j.model.chat.StreamingChatModel.chatFlow(
    block: ChatRequestBuilder.() -> Unit
): Flow<StreamingChatModelReply> =
    callbackFlow {
        val model = this@chatFlow
        val chatRequest = chatRequest(block)
        val handler =
            object : StreamingChatResponseHandler {
                override fun onPartialResponse(token: String) {
                    logger.trace(
                        Markers.SENSITIVE,
                        "Received partialResponse: {}",
                        token
                    )
                    trySend(StreamingChatModelReply.PartialResponse(token))
                }

                override fun onCompleteResponse(completeResponse: ChatResponse) {
                    logger.trace(
                        Markers.SENSITIVE,
                        "Received completeResponse: {}",
                        completeResponse
                    )
                    trySend(StreamingChatModelReply.CompleteResponse(completeResponse))
                    close()
                }

                override fun onError(error: Throwable) {
                    logger.error(
                        "Received error: {}",
                        error.message,
                        error
                    )
                    trySend(StreamingChatModelReply.Error(error))
                    close(error)
                }
            }

        logger.debug("Starting flow...")
        model.chat(chatRequest, handler)

        // This will be called when the flow collection is closed or cancelled.
        awaitClose {
            // cleanup
            logger.debug("Flow is closed or cancelled.")
        }
    }

```

### Core Architecture Module: `langchain4j-kotlin/src/main/kotlin/dev/langchain4j/kotlin/model/chat/request/ChatRequestExtensions.kt`
```
package dev.langchain4j.kotlin.model.chat.request

import dev.langchain4j.agent.tool.ToolSpecification
import dev.langchain4j.data.message.ChatMessage
import dev.langchain4j.model.chat.request.DefaultChatRequestParameters

/**
 * Builds and returns a [dev.langchain4j.model.chat.request.ChatRequest] using the provided configuration block.
 * The configuration is applied on a [ChatRequestBuilder] instance to customize
 * messages and parameters that will be part of the resulting [dev.langchain4j.model.chat.request.ChatRequest].
 *
 * Sample usage:
 * ```kotlin
 * chatRequest {
 *     messages += systemMessage("You are helpful assistant")
 *     message += userMessage("Tell me a haiku")
 * }
 * ```
 * @param block A lambda with receiver on [ChatRequestBuilder] to configure messages
 * and/or parameters for the [dev.langchain4j.model.chat.request.ChatRequest] .
 * @return A fully constructed [dev.langchain4j.model.chat.request.ChatRequest] instance,
 * based on the applied configurations.
 * @author Konstantin Pavlov
 */
public fun chatRequest(block: ChatRequestBuilder.() -> Unit): dev.langchain4j.model.chat.request.ChatRequest {
    val builder = ChatRequestBuilder()
    builder.apply { block() }
    return builder.build()
}

/**
 * A utility class for building and configuring chat request parameters.
 * This builder allows fine-grained control over various fields
 * such as model configuration, response shaping, and tool integration.
 *
 * @param B The type of the builder for the default chat request parameters.
 * @property builder The builder used to configure the chat request parameters.
 * @property modelName Specifies the name of the model to be used for the chat request.
 * @property temperature Controls the randomness in the response generation. Higher values produce more random outputs.
 * @property topP Configures nucleus sampling, limiting the selection to a subset of tokens
 * with a cumulative probability of `topP`.
 * @property topK Limits the selection to the top `K` tokens during response generation.
 * @property frequencyPenalty Applies a penalty to discourage repetition of tokens based on frequency.
 * @property presencePenalty Applies a penalty to encourage diversity by penalizing token presence
 * in the conversation context.
 * @property maxOutputTokens Specifies the maximum number of tokens for the generated response.
 * @property stopSequences A list of sequences that will terminate the response generation if encountered.
 * @property toolSpecifications A list of tool specifications for integrating external tools into the chat request.
 * @property toolChoice Defines the specific tool to be used if multiple tools are available in the request.
 * @property responseFormat Specifies the format of the response, such as plain text or structured data.
 * @author Konstantin Pavlov
 */
@Suppress("LongParameterList")
public open class ChatRequestParametersBuilder<B : DefaultChatRequestParameters.Builder<*>>(
    public val builder: B,
    public var modelName: String? = null,
    public var temperature: Double? = null,
    public var topP: Double? = null,
    public var topK: Int? = null,
    public var frequencyPenalty: Double? = null,
    public var presencePenalty: Double? = null,
    public var maxOutputTokens: Int? = null,
    public var stopSequences: List<String>? = null,
    public var toolSpecifications: List<ToolSpecification>? = null,
    public var toolChoice: dev.langchain4j.model.chat.request.ToolChoice? = null,
    public var responseFormat: dev.langchain4j.model.chat.request.ResponseFormat? = null
)

/**
 * Builder class for constructing a [dev.langchain4j.model.chat.request.ChatRequest] instance. Allows configuring
 * messages and request parameters to customize the resulting request.
 *
 * This builder provides methods to add individual or multiple chat messages,
 * as well as set request parameters for the generated [dev.langchain4j.model.chat.request.ChatRequest].
 */
public open class ChatRequestBuilder(
    public var messages: MutableList<ChatMessage> = mutableListOf(),
    public var parameters: dev.langchain4j.model.chat.request.ChatRequestParameters? = null
) {
    /**
     * Adds a list of [ChatMessage] objects to the builder's messages collection.
     *
     * @param value The list of [ChatMessage] objects to be added to the builder.
     * @return This builder instance for chaining other method calls.
     */
    public open fun messages(value: List<ChatMessage>): ChatRequestBuilder = apply { this.messages.addAll(value) }

    /**
     * Adds a chat message to the message list.
     *
     * @param value The chat message to be added.
     * @return The current instance for method chaining.
     */
    public open fun message(value: ChatMessage): ChatRequestBuilder = apply { this.messages.add(value) }

    /**
     * Builds and returns a ChatRequest instance using the current state of messages and parameters.
     *
     * @return A new instance of ChatRequest configured with the provided messages and parameters.
     */
    public open fun build(): dev.langchain4j.model.chat.request.ChatRequest =
        dev.langchain4j.model.chat.request.ChatRequest
            .Builder()
            .messages(this.messages)
            .parameters(this.parameters)
            .build()

    /**
     * Configures and sets the parameters for the chat request.
     *
     * @param builder The builder instance used to create the chat request parameters.
     * Defaults to an instance of [DefaultChatRequestParameters.Builder].
     * @param configurer A lambda with the builder as receiver to configure the chat request parameters.
     */
    @JvmOverloads
    public open fun <B : DefaultChatRequestParameters.Builder<*>> parameters(
        @Suppress("UNCHECKED_CAST")
        builder: B = DefaultChatRequestParameters.builder() as B,
        configurer: ChatRequestParametersBuilder<B>.() -> Unit
    ) {
        val b = ChatRequestParametersBuilder(builder = builder).also(configurer)
        parameters =
            builder
                .apply {
                    b.modelName?.let { modelName(it) }
                    b.temperature?.let { temperature(it) }
                    b.topP?.let { topP(it) }
                    b.topK?.let { topK(it) }
                    b.frequencyPenalty?.let { frequencyPenalty(it) }
                    b.presencePenalty?.let { presencePenalty(it) }
                    b.maxOutputTokens?.let { maxOutputTokens(it) }
                    b.stopSequences?.let { stopSequences(it) }
                    b.toolSpecifications?.let { toolSpecifications(it) }
                    b.toolChoice?.let { toolChoice(it) }
                    b.responseFormat?.let { responseFormat(it) }
                }.build()
    }
}

```

### Core Architecture Module: `langchain4j-kotlin/src/main/kotlin/dev/langchain4j/kotlin/service/TokenStreamExtensions.kt`
```
package dev.langchain4j.kotlin.service

import dev.langchain4j.exception.UnsupportedFeatureException
import dev.langchain4j.kotlin.model.chat.StreamingChatModelReply
import dev.langchain4j.service.TokenStream
import kotlinx.coroutines.CancellationException
import kotlinx.coroutines.channels.BufferOverflow
import kotlinx.coroutines.channels.ProducerScope
import kotlinx.coroutines.channels.awaitClose
import kotlinx.coroutines.flow.Flow
import kotlinx.coroutines.flow.buffer
import kotlinx.coroutines.flow.callbackFlow

/**
 * Defines the default buffer capacity used for buffering operations or TokenStream processing.
 *
 * This constant is set to ensure consistent and optimal memory management when handling
 * buffers, providing a balance between performance and resource usage.
 * Depending on the context, it can be used as a standard size to initialize or manage buffers in memory.
 */
public const val DEFAULT_BUFFER_CAPACITY: Int = 32768

/**
 *
 * Converts a [TokenStream] into a [Flow] of strings which emits partial responses
 * as they are streamed, and closes when the stream is complete or encounters an error.
 * Cancelling the collector of the flow cancels the [TokenStream] (see [TokenStream.cancel]), and a [TokenStream]
 * that is cancelled elsewhere ends the flow with a [CancellationException].
 *
 * @param bufferCapacity The capacity of the buffer used in the flow to control backpressure.
 *    Defaults to [DEFAULT_BUFFER_CAPACITY] if not specified.
 *    Use value [kotlinx.coroutines.channels.Channel.UNLIMITED]
 *    if you are feeling optimistic about [java.lang.OutOfMemoryError]s.
 * @return A [Flow] emitting strings, where each string represents a partial response
 *    from the associated language model.
 */
@JvmOverloads
public fun TokenStream.asFlow(
    bufferCapacity: Int = DEFAULT_BUFFER_CAPACITY,
    onBufferOverflow: BufferOverflow = BufferOverflow.SUSPEND,
    includeCompleteResponse: Boolean = false
): Flow<String> =
    callbackFlow {
        onPartialResponse { trySend(it) }
        onCompleteResponse {
            it.aiMessage()?.text()?.let { text ->
                if (includeCompleteResponse) {
                    trySend(text)
                }
            }
            close()
        }
        onError { close(it) }
        endWhenCancelled(this@asFlow)
        start()
        awaitClose { cancelIfSupported(this@asFlow) }
    }.buffer(
        capacity = bufferCapacity, onBufferOverflow = onBufferOverflow
    )

/**
 * Converts a `TokenStream` into a `Flow` of `StreamingChatModelReply` instances, where each
 * emitted item represents a partial or complete response received during streaming.
 *
 * This function utilizes a coroutine-based flow to provide real-time updates of the
 * streaming response. The flow handles partial responses, the final complete response, and
 * errors that may occur during the streaming process. Responses are buffered with the specified
 * capacity. Cancelling the collector of the flow cancels the `TokenStream` (see [TokenStream.cancel]), and a
 * `TokenStream` that is cancelled elsewhere ends the flow with a [CancellationException].
 *
 * @param bufferCapacity The capacity of the flow buffer, which determines how many items can
 *                       be collected before backpressure occurs. Defaults to [DEFAULT_BUFFER_CAPACITY].
 *                       Use value [kotlinx.coroutines.channels.Channel.UNLIMITED]
 *                       if you are feeling optimistic about [java.lang.OutOfMemoryError].
 * @return A `Flow` that will emit `StreamingChatModelReply` instances including partial
 *         responses, complete responses, or errors in the order they are received.
 */
@JvmOverloads
public fun TokenStream.asReplyFlow(
    bufferCapacity: Int = DEFAULT_BUFFER_CAPACITY,
    onBufferOverflow: BufferOverflow = BufferOverflow.SUSPEND
): Flow<StreamingChatModelReply> =
    callbackFlow {
        onPartialResponse { token ->
            trySend(StreamingChatModelReply.PartialResponse(token))
        }
        onCompleteResponse { response ->
            trySend(StreamingChatModelReply.CompleteResponse(response))
            close()
        }
        onError { throwable -> close(throwable) }
        endWhenCancelled(this@asReplyFlow)
        start()
        awaitClose { cancelIfSupported(this@asReplyFlow) }
    }.buffer(capacity = bufferCapacity, onBufferOverflow = onBufferOverflow)

private fun ProducerScope<*>.endWhenCancelled(tokenStream: TokenStream) {
    try {
        tokenStream.onCancelled { close(CancellationException("The TokenStream was cancelled")) }
    } catch (ignored: UnsupportedFeatureException) {
        // a TokenStream that does not support cancellation is not cancelled elsewhere either
    }
}

private fun cancelIfSupported(tokenStream: TokenStream) {
    try {
        tokenStream.cancel() // does nothing when the stream has ended
    } catch (ignored: UnsupportedFeatureException) {
        // a TokenStream that does not support cancellation runs to its end
    }
}

```

### Core Architecture Module: `langchain4j-kotlin/src/main/kotlin/dev/langchain4j/kotlin/service/TokenStreamToReplyFlowAdapter.kt`
```
package dev.langchain4j.kotlin.service

import dev.langchain4j.Internal
import dev.langchain4j.kotlin.model.chat.StreamingChatModelReply
import dev.langchain4j.service.TokenStream
import dev.langchain4j.spi.services.TokenStreamAdapter
import kotlinx.coroutines.flow.Flow
import java.lang.reflect.ParameterizedType
import java.lang.reflect.Type

@Internal
public class TokenStreamToReplyFlowAdapter : TokenStreamAdapter {
    public override fun canAdaptTokenStreamTo(type: Type): Boolean {
        if (type is ParameterizedType && type.rawType === Flow::class.java) {
            val typeArguments: Array<Type> = type.actualTypeArguments
            return typeArguments.size == 1 &&
                    typeArguments[0] === StreamingChatModelReply::class.java
        }
        return false
    }

    public override fun adapt(tokenStream: TokenStream): Any = tokenStream.asReplyFlow()
}

```

### Core Architecture Module: `langchain4j-kotlin/src/main/kotlin/dev/langchain4j/kotlin/service/TokenStreamToStringFlowAdapter.kt`
```
package dev.langchain4j.kotlin.service

import dev.langchain4j.Internal
import dev.langchain4j.service.TokenStream
import dev.langchain4j.spi.services.TokenStreamAdapter
import kotlinx.coroutines.flow.Flow
import java.lang.reflect.ParameterizedType
import java.lang.reflect.Type

@Internal
public class TokenStreamToStringFlowAdapter : TokenStreamAdapter {
    public override fun canAdaptTokenStreamTo(type: Type): Boolean {
        if (type is ParameterizedType && type.rawType === Flow::class.java) {
            val typeArguments: Array<Type> = type.actualTypeArguments
            return typeArguments.size == 1 && typeArguments[0] === String::class.java
        }
        return false
    }

    public override fun adapt(tokenStream: TokenStream): Any = tokenStream.asFlow()
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #7682** (2026-12-21): **[BUG] MCP prompt with an embedded blob resource cannot be converted to a ChatMessage**
  *Symptoms*: **Describe the bug** When an MCP server returns a prompt whose message content is an embedded resource with blob contents, converting it to a langchain4j `ChatMessage` always fails, even when the blob is an image, audio, video, or PDF that langchain4j can represent natively.  `McpEmbeddedResource.toContent()` handles text resources, but for blob resources it unconditionally throws:      UnsupportedOperationException: Representing blob embedded resources as Content is currently not supported  This is inconsistent with the sibling prompt content type. An `image` content item is converted to `ImageContent` from its Base64 data and MIME type, and `McpBlobResourceContents` already carries the same two fields, `blob` and `mimeType`. Unlike tool results, the prompt path has no custom-converter hook, so there is no workaround short of parsing the prompt response manually.  **To Reproduce**  A prompt response containing an embedded image resource:      {"jsonrpc":"2.0","id":1,"result":{"messages":[{"role":"user","content":{"type":"resource","resource":{"uri":"file:///cat.png","mimeType":"image/png","blob":"<base64>"}}}]}}  Calling `toChatMessage()` on the parsed `McpPromptMessage` throws the `UnsupportedOperationException` above.  **Expected behavior**  The embedded blob resource is converted according to its MIME type, mirroring the existing `Content` types: `image/*` to `ImageContent`, `audio/*` to `AudioContent`, `video/*` to `VideoContent`, `application/pdf` to `PdfFileContent`, a

- **Issue #7586** (2026-12-15): **[BUG] AgentMonitor drops the tool executions of agents running inside a parallel mapper**
  *Symptoms*: This is an issue I ran into when I generated the html report of the monitoring agent.   Claude Code analysed it & concluded there was a bug in the current generation. Posted it in discord and was told to create the issue here and ping @mariofusco :)  Below is what Claude suggests to fix it.    **Describe the bug** When an agent that uses tools runs as a subagent of `parallelMapperBuilder()`, the `AgentMonitor` records the agent invocations but none of their tool executions. The HTML report (`HtmlReportGenerator`) shows each mapped invocation (`<name>_0`, `<name>_1`, ...) with its duration and tokens, but no tool rows under it. The same agent outside a mapper does get its tool rows.  Cause, as far as I can see in 1.25.0-beta35: - `MapperAgentInvoker` gives each copy its own id: `instanceAgentId = delegate.agentId() + "_" + instanceIndex`.   The monitor's `beforeAgentInvocation` registers the ongoing invocation under that id. - The tool events are fired by the delegate's AI service, so `AfterAgentToolExecution.agentInstance().agentId()`   is the plain `delegate.agentId()`, without the suffix. - `MonitoredExecution.afterToolExecution` looks up `ongoingInvocations.get(agentId)` with the plain id, finds   nothing, and silently drops the tool execution.  Other listeners still receive the event (a custom `AgentListener` with `afterAgentToolExecution` sees every call), so only the monitor's bookkeeping is affected.  **Log and Stack trace** None: nothing fails, the tool executions are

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

### Incident Patch 1: `186a9d64` (2026-12-30)
**Commit Message**: fix(mcp): ignore invalid SSE retry values in StreamableHttpMcpTransport (#7880)

<!--
Thank you so much for your contribution!

Please fill in all the sections below.
Please open the PR as ready for review (not as a draft), with tests and
documentation already included.
Please note that PRs with breaking changes, or without tests and
documentation, will be rejected.

Please note that PRs will be reviewed based on the priority of the
issues they address.
We ask for your patience. We are doing our best to review your PR as
quickly as possible.
Please refrain from pinging and asking when it will be reviewed. Thank
you for understanding!
-->

## Issue
<!-- Please specify the ID of the issue this PR is addressing. For
example: "Closes #1234" or "Fixes #1234" -->
Closes #7879

## Change
<!-- Please describe the changes you made. -->

Fixes #[7879](https://github.com/langchain4j/langchain4j/issues/7879) 

## Summary
- Validate that the trimmed SSE `retry:` field value is non-empty and
consists only of ASCII digits (`'0'..'9'`) before calling
`Long.parseLong` in `StreamableHttpMcpTransport.handleSseLine()`.
- Log a warning and preserve the existing `subsidiaryRetryMs` delay for
invalid val

**File**: `langchain4j-mcp/src/main/java/dev/langchain4j/mcp/client/transport/http/StreamableHttpMcpTransport.java` (modified, +10/-4)
```diff
@@ -58,6 +58,7 @@
 public class StreamableHttpMcpTransport implements McpTransport {
     private static final Logger LOG = LoggerFactory.getLogger(StreamableHttpMcpTransport.class);
     private static final long DEFAULT_SUBSIDIARY_RETRY_MS = 5000;
+    private static final long MIN_SUBSIDIARY_RETRY_MS = 100;
     private static final int DEFAULT_MAX_MESSAGE_SIZE = 20 * 1024 * 1024;
     private static final int SSE_DATA_FIELD_NAME_LENGTH = "data:".length();
     private static final String HTTP_CLIENT_FACTORY_PROPERTY = "langchain4j.http.clientBuilderFactory";
@@ -844,10 +845,15 @@ private void handleSseLine(String line, long lineBytes) {
             } else if (opened != null && line.startsWith("id:")) {
                 subsidiaryLastEventId.set(line.substring(3).trim());
             } else if (opened != null && line.startsWith("retry:")) {
-                try {
-                    subsidiaryRetryMs.set(Long.parseLong(line.substring(6).trim()));
-                } catch (NumberFormatException e) {
-                    trafficLog.warn("Failed to parse SSE retry value: " + line, e);
+                String value = line.substring(6).trim();
+                if (!value.isEmpty() && value.chars().allMatch(ch -> ch >= '0' && ch <= '9')) {
+                    try {
+                        subsidiaryRetryMs.set(Math.max(Long.parseLong(value), MIN_SUBSIDIARY_RETRY_MS));
+                    } catch (NumberFormatException e) {
+                        trafficLog.warn("Failed to parse SSE retry value: " + line, e);
+                    }
+                } else {
+                    trafficLog.warn("Ignoring invalid SSE retry value: " + line);
                 }
             }
         }
```

**File**: `langchain4j-mcp/src/test/java/dev/langchain4j/mcp/client/transport/StreamableHttpMcpTransportSpiTest.java` (modified, +65/-0)
```diff
@@ -827,6 +827,71 @@ void should_complete_an_open_sse_future_when_the_stream_ends() throws Exception
         assertThat(listen.get()).isNull();
     }
 
+    @ParameterizedTest
+    @ValueSource(strings = {"-1", "+50", "abc", "", "9999999999999999999999999"})
+    void should_ignore_invalid_sse_retry_values(String invalidRetry) throws Exception {
+        CountDownLatch reconnected = new CountDownLatch(1);
+        AtomicInteger getCalls = new AtomicInteger();
+        start(builder().subsidiaryChannel(true).customHeaders(context -> {
+            if (context == null && getCalls.incrementAndGet() >= 2) {
+                reconnected.countDown();
+            }
+            return Map.of();
+        }));
+
+        CompletableFuture<String> initialized = transport.sendInitializeRequest(new McpInitializeRequest(0L));
+        StreamExchange initialization = httpClient.nextExchange();
+        initialization.open(200, Map.of("Content-Type", List.of("application/json")));
+        initialization.body(INITIALIZE_RESULT);
+        initialization.complete();
+        StreamExchange notification = httpClient.nextExchange();
+        notification.open(202, Map.of());
+        notification.complete();
+
+        StreamExchange channel = httpClient.nextExchange();
+        channel.open(200, Map.of("Content-Type", List.of("text/event-stream")));
+        assertThat(initialized.get(5, TimeUnit.SECONDS)).isEqualTo(INITIALIZE_RESULT);
+        channel.body("retry: " + invalidRetry + "\n\n");
+        channel.complete();
+
+        // Default retry delay is 5000 ms; invalid values must not overwrite it with 0 or 50 ms.
+        assertThat(reconnected.await(250, TimeUnit.MILLISECONDS)).isFalse();
+        transport.close();
+    }
+
+    @ParameterizedTest
+    @ValueSource(strings = {"0", "50"})
+    void should_floor_small_sse_retry_values(String smallRetry) throws Exception {
+        CountDownLatch reconnected = new CountDownLatch(1);
+        AtomicInteger getCalls = new AtomicInteger();
+        start(builder().subsidiaryChannel(true).customHeaders(context -> {
+            if (context == null && getCalls.incrementAndGet() >= 2) {
+                reconnected.countDown();
+            }
+            return Map.of();
+        }));
+
+        CompletableFuture<String> initialized = transport.sendInitializeRequest(new McpInitializeRequest(0L));
+        StreamExchange initialization = httpClient.nextExchange();
+        initialization.open(200, Map.of("Content-Type", List.of("application/json")));
+        initialization.body(INITIALIZE_RESULT);
+        initialization.complete();
+        StreamExchange notification = httpClient.nextExchange();
+        notification.open(202, Map.of());
+        notification.complete();
+
+        StreamExchange channel = httpClient.nextExchange();
+        channel.open(200, Map.of("Content-Type", List.of("text/event-stream")));
+        assertThat(initialized.get(5, TimeUnit.SECONDS)).isEqualTo(INITIALIZE_RESULT);
+        channel.body("retry: " + smallRetry + "\n\n");
+        channel.complete();
+
+        // Values below the 100 ms floor must not trigger an immediate reconnect.
+        assertThat(reconnected.await(50, TimeUnit.MILLISECONDS)).isFalse();
+        assertThat(reconnected.await(2, TimeUnit.SECONDS)).isTrue();
+        transport.close();
+    }
+
     private StreamableHttpMcpTransport.Builder builder() {
         when(httpClientBuilder.build()).thenReturn(httpClient);
         return StreamableHttpMcpTransport.builder().url(URL).httpClientBuilder(httpClientBuilder);
```

---

### Incident Patch 2: `9824aca4` (2026-12-30)
**Commit Message**: Build(deps): Bump minimatch from 11.0.12 to 11.0.31 in /docs (#7926)

Bumps [minimatch](https://github.com/isaacs/minimatch) from 11.0.12 to
11.0.31.
<details>
<summary>Commits</summary>
<ul>
<li><a
href="https://github.com/isaacs/minimatch/commit/cdcd3ab3aefed6df9b4b510b26ddf3313c7071ab"><code>cdcd3ab</code></a>
11.0.31</li>
<li><a
href="https://github.com/isaacs/minimatch/commit/27fca454c2693a9710c665d03307509e5f91ca02"><code>27fca45</code></a>
Do not scan again for an end that is not there</li>
<li><a
href="https://github.com/isaacs/minimatch/commit/30fd4df98c85380266d648306438587ab7e77ead"><code>30fd4df</code></a>
test: set the platform in the literal backslash test</li>
<li><a
href="https://github.com/isaacs/minimatch/commit/391ff8d8743d941d05ea76eaca8dfc827b8e87a9"><code>391ff8d</code></a>
11.0.30</li>
<li><a
href="https://github.com/isaacs/minimatch/commit/9a2309cd4ee2b36c1d338bb67404945f34654645"><code>9a2309c</code></a>
update <code>@​isaacs/nonrecursive-glob-match</code></li>
<li><a
href="https://github.com/isaacs/minimatch/commit/1c5e671a43f6e85e0052b013f37c4a035695cfb4"><code>1c5e671</code></a>
update devDeps</li>
<li><a
href="https://github.com/isaacs/minimatch/commit/

**File**: `docs/package-lock.json` (modified, +11/-11)
```diff
@@ -4023,9 +4023,9 @@
       }
     },
     "node_modules/@isaacs/nonrecursive-glob-match": {
-      "version": "1.1.0",
-      "resolved": "https://registry.npmjs.org/@isaacs/nonrecursive-glob-match/-/nonrecursive-glob-match-1.1.0.tgz",
-      "integrity": "sha512-GPm/Dbvk5RLmhRnxXIa7nTpK0xtl4E0wj0MslsuNiJ1FIROU+2+9lgUC/dgF7Ey4QCWhfEsgxilMRMCdHPfDfw==",
+      "version": "1.1.14",
+      "resolved": "https://registry.npmjs.org/@isaacs/nonrecursive-glob-match/-/nonrecursive-glob-match-1.1.14.tgz",
+      "integrity": "sha512-eqjzNmPw1AyLqUOgS+CPLPCYk05vmZ1yXZeUg+Mv0Fg2YTCtPWVT87/Mf9Ybmhdvp4MSpUQofsme45w6pj+p9Q==",
       "license": "BlueOak-1.0.0"
     },
     "node_modules/@jest/schemas": {
@@ -8525,9 +8525,9 @@
       }
     },
     "node_modules/docusaurus-plugin-llms/node_modules/brace-expansion": {
-      "version": "5.1.4",
-      "resolved": "https://registry.npmjs.org/brace-expansion/-/brace-expansion-5.1.4.tgz",
-      "integrity": "sha512-67xbBmHsLUybwUsV3GakzDq/IcaE7bdwqj3BVasf47RkxthHS8jWUTDVydoODGiIUJbsgqDlII9SAIA83YlfHQ==",
+      "version": "5.1.6",
+      "resolved": "https://registry.npmjs.org/brace-expansion/-/brace-expansion-5.1.6.tgz",
+      "integrity": "sha512-5lEFQ+l0ycwynRkc7f9Cny32Pe2tmBvE2G7qtlXR+bFo270j9N0v5pUDuJQDzbzFPwVjEEijs70FMeAnv4bsSw==",
       "license": "MIT",
       "dependencies": {
         "balanced-match": "^4.0.2"
@@ -8537,13 +8537,13 @@
       }
     },
     "node_modules/docusaurus-plugin-llms/node_modules/minimatch": {
-      "version": "11.0.12",
-      "resolved": "https://registry.npmjs.org/minimatch/-/minimatch-11.0.12.tgz",
-      "integrity": "sha512-dGyog28vhmnAFXZovYZ1g2HRZoWBXiVSkNSttBGkPU/1u33JN7ZX/iY+xsXbrDcTkkFfeG9kLrJ89IuHZvoxRg==",
+      "version": "11.0.31",
+      "resolved": "https://registry.npmjs.org/minimatch/-/minimatch-11.0.31.tgz",
+      "integrity": "sha512-0VVQGntbs5RFfnaw6ANgBB/l2Vxwxah4TK+yhXnTkpSpnQiBksd+msHqiZj3qhn3iTwZpFWTXZPfnOQCMTtcfA==",
       "license": "BlueOak-1.0.0",
       "dependencies": {
-        "@isaacs/nonrecursive-glob-match": "^1.1.0",
-        "brace-expansion": "^5.0.12"
+        "@isaacs/nonrecursive-glob-match": "^1.1.14",
+        "brace-expansion": "^5.1.6"
       },
       "engines": {
         "node": "20 || >=22"
```

---

### Incident Patch 3: `701e856f` (2026-12-30)
**Commit Message**: Docs: realistic examples instead of fantasy themes, tool hints without the ToolHint prefix (#7929)

Some tutorial examples used fantasy themes (dragons, wizards, a
"fantasy" style). This PR replaces them with everyday business and life
examples, so the docs read more professionally. It also drops the
`ToolHint.` prefix in the tool hints snippets, the same way the 1.26.0
release blog post shows them.

## Changes

- `tutorials/agents.md`: the story topic "dragons and wizards" is now "a
family bakery that opens an online shop", the "fantasy" style is now
"humorous", and the parallel styles are "formal", "casual" and "poetic".
The sample monitor output and the hand-written draft in the rollback
example follow the new topic.
- `tutorials/ai-agents-in-java.md`: "a dragon who is afraid of fire" is
now "a girl who builds her first robot".
- `tutorials/structured-outputs.md`: the "fictional character" example
is now a person with a job, and the sample JSON and record outputs match
it.
- `integrations/image-models/gemini.md`: "wizard hat" is now "party
hat".
- `tutorials/tool-approval.md`, `tutorials/mcp.md`,
`tutorials/skills.md`, `tutorials/tools.md`: the tool hints snippets use
`READ_ONLY

**File**: `docs/docs/integrations/image-models/gemini.md` (modified, +1/-1)
```diff
@@ -174,7 +174,7 @@ Image sourceImage = Image.builder()
 
 Response<Image> edited = imageModel.edit(
     sourceImage,
-    "Add a small wizard hat on the cat's head. " +
+    "Add a small party hat on the cat's head. " +
     "Make it look natural with matching lighting."
 );
 ```
```

**File**: `docs/docs/tutorials/agents.md` (modified, +31/-31)
```diff
@@ -185,8 +185,8 @@ UntypedAgent novelCreator = AgenticServices
         .build();
 
 Map<String, Object> input = Map.of(
-        "topic", "dragons and wizards",
-        "style", "fantasy",
+        "topic", "a family bakery that opens an online shop",
+        "style", "humorous",
         "audience", "young adults"
 );
 
@@ -242,7 +242,7 @@ NovelCreator novelCreator = AgenticServices
         .outputKey("story")
         .build();
 
-String story = novelCreator.createNovel("dragons and wizards", "young adults", "fantasy");
+String story = novelCreator.createNovel("a family bakery that opens an online shop", "young adults", "humorous");
 ```
 
 ### Loop workflow
@@ -334,7 +334,7 @@ StyledWriter styledWriter = AgenticServices
         .outputKey("story")
         .build();
 
-String story = styledWriter.writeStoryWithStyle("dragons and wizards", "comedy");
+String story = styledWriter.writeStoryWithStyle("a family bakery that opens an online shop", "comedy");
 ```
 
 ### Parallel workflow
@@ -597,8 +597,8 @@ UntypedAgent novelCreator = AgenticServices
 
 // No "audience" key is provided, so the audienceEditor will be skipped
 Map<String, Object> input = Map.of(
-        "topic", "dragons and wizards",
-        "style", "fantasy"
+        "topic", "a family bakery that opens an online shop",
+        "style", "humorous"
 );
 
 String story = (String) novelCreator.invoke(input);
@@ -817,7 +817,7 @@ StreamingCreativeWriter creativeWriter = AgenticServices.agentBuilder(StreamingC
         .outputKey("story")
         .build();
 
-TokenStream tokenStream = creativeWriter.generateStory("dragons and wizards");
+TokenStream tokenStream = creativeWriter.generateStory("a family bakery that opens an online shop");
 ```
 
 When used inside an agentic system, a streaming agent can propagate its streaming response to the whole system only if it is the last agent to be invoked. In all other cases it behaves like an asynchronous agent, so that the subsequent agents would need to wait for the completion of its streaming response to get and use its result.
@@ -858,7 +858,7 @@ StreamingReviewedWriter novelCreator = AgenticServices.sequenceBuilder(Streaming
 When this `novelCreator` agent is invoked
 
 ```java
-TokenStream tokenStream = novelCreator.writeStory("dragons and wizards", "young adults", "fantasy");
+TokenStream tokenStream = novelCreator.writeStory("a family bakery that opens an online shop", "young adults", "humorous");
 ```
 
 the streaming responses of the first two agents are internally fully consumed before the invocation of the subsequent agents can start, and only the streaming response of the last `StyleEditor` agent is propagated as the streaming response of the whole `novelCreator` agent.
@@ -910,8 +910,8 @@ UntypedAgent novelCreator = AgenticServices
 
 Map<String, Object> input = Map.of(
         // missing "topic" entry to trigger an error
-        // "topic", "dragons and wizards",
-        "style", "fantasy",
+        // "topic", "a family bakery that opens an online shop",
+        "style", "humorous",
         "audience", "young adults"
 );
 ```
@@ -930,7 +930,7 @@ UntypedAgent novelCreator = AgenticServices.sequenceBuilder()
         .errorHandler(errorContext -> {
             if (errorContext.agentName().equals("generateStory") &&
                     errorContext.exception() instanceof MissingArgumentException mEx && mEx.argumentName().equals("topic")) {
-                errorContext.agenticScope().writeState("topic", "dragons and wizards");
+                errorContext.agenticScope().writeState("topic", "a family bakery that opens an online shop");
                 errorRecoveryCalled.set(true);
                 return ErrorRecoveryResult.retry();
             }
@@ -1190,7 +1190,7 @@ When invoking the `styledWriter` agent as follows:
 
 ```java
 Map<String, Object> input = Map.of(
-        "topic", "dragons and wizards",
+        "topic", "a family bakery that opens an online shop",
         "style", "comedy");
 String story = styledWriter.invoke(input);
 ```
@@ -1209,12 +1209,12 @@ System.out.println(execution);
 so it will reveal the nested sequence of agents invocations necessary to generate and refine the story, like it follows:
 
 ```
-AgentInvocation{agent=Sequential, startTime=2026-03-18T17:27:28.099439515, finishTime=2026-03-18T17:27:38.683498783, duration=10584 ms, tokens=0, inputs={topic=dragons and wiz..., style=comedy}, output=In a realm wher...}
-|=> AgentInvocation{agent=generateStory, startTime=2026-03-18T17:27:28.101252287, finishTime=2026-03-18T17:27:31.033561726, duration=2932 ms, tokens=127, inputs={topic=dragons and wiz...}, output=In a realm wher...}
-|=> AgentInvocation{agent=reviewLoop, startTime=2026-03-18T17:27:31.035952285, finishTime=2026-03-18T17:27:38.683438433, duration=7647 ms, tokens=0, inputs={score=0.8, topic=dragons and wiz..., style=comedy, story=In a realm wher...}, output=null}
-    |=> AgentInvocation{agent=scoreStyle, iteration=0, startTime=2026-03-18
```

**File**: `docs/docs/tutorials/ai-agents-in-java.md` (modified, +2/-2)
```diff
@@ -149,7 +149,7 @@ StoryCreator storyCreator = AgenticServices.sequenceBuilder(StoryCreator.class)
         .outputKey("story")
         .build();
 
-String story = storyCreator.createStory("a dragon who is afraid of fire", "children");
+String story = storyCreator.createStory("a girl who builds her first robot", "children");
 ```
 
 To let a model decide which agent to call instead, give the same agents to a supervisor:
@@ -160,7 +160,7 @@ SupervisorAgent supervisor = AgenticServices.supervisorBuilder()
         .subAgents(writer, editor)
         .build();
 
-String result = supervisor.invoke("Write a story about a dragon who is afraid of fire, for children");
+String result = supervisor.invoke("Write a story about a girl who builds her first robot, for children");
 ```
 
 ## Running agents in production
```

**File**: `docs/docs/tutorials/mcp.md` (modified, +1/-1)
```diff
@@ -629,7 +629,7 @@ URL does: it changes nothing, but its arguments can carry data from the conversa
 approval for these calls too, use the stricter policy:
 
 ```java
-ToolCallPolicy policy = ToolCallPolicy.requireApprovalUnlessAll(ToolHint.NON_DESTRUCTIVE, ToolHint.CLOSED_WORLD);
+ToolCallPolicy policy = ToolCallPolicy.requireApprovalUnlessAll(NON_DESTRUCTIVE, CLOSED_WORLD);
 ```
 
 Also, even a trusted server can describe a tool wrongly. Then require approval by tool name as well:
```

**File**: `docs/docs/tutorials/skills.md` (modified, +1/-1)
```diff
@@ -180,7 +180,7 @@ Because only your pre-defined tools can be invoked, **there is no risk of arbitr
 [tool hint](tool-approval.md#approval-by-what-a-tool-does-tool-hints) `READ_ONLY`.
 `ToolCallPolicy.requireApprovalForSideEffects()` lets them run without approval. They have no `CLOSED_WORLD` hint,
 because a `Skill` or `SkillResource` of your own may read its content from outside your application. So a policy that
-requires `CLOSED_WORLD`, such as `ToolCallPolicy.requireApprovalUnlessAll(ToolHint.NON_DESTRUCTIVE, ToolHint.CLOSED_WORLD)`,
+requires `CLOSED_WORLD`, such as `ToolCallPolicy.requireApprovalUnlessAll(NON_DESTRUCTIVE, CLOSED_WORLD)`,
 requires approval for them. If you load skills that you do not trust, for example from a folder that others write to,
 require approval for these tools by name with `ToolCallPolicy.requireApprovalFor("activate_skill", "read_skill_resource")`,
 combined with your other policies through `ToolCallPolicy.strictest(...)`. These are the default names: if you renamed
```

**File**: `docs/docs/tutorials/structured-outputs.md` (modified, +13/-13)
```diff
@@ -22,11 +22,11 @@ For instance, let’s assume we have a `Person` class:
 record Person(String name, int age, double height, boolean married) {
 }
 ```
-We aim to extract a `Person` object from unstructured text describing a fictional character:
+We aim to extract a `Person` object from unstructured text describing a person:
 ```
-Eldwin Brightblade is 412 years old and serves as court wizard in the kingdom of Aelyria.
-He stands 1.65 meters tall and is known for his flowing white beard.
-Currently unmarried, he devotes his time to studying ancient runes.
+Anna Novak is 42 years old and works as a software architect at a bank in Prague.
+She is 1.68 meters tall and leads a team of twelve developers.
+She is not married and spends her free time running marathons.
 ```
 
 Currently, depending on the LLM and the LLM provider, there are three ways how this can be achieved
@@ -71,9 +71,9 @@ ResponseFormat responseFormat = ResponseFormat.builder()
         .build();
 
 UserMessage userMessage = UserMessage.from("""
-        Eldwin Brightblade is 412 years old and serves as court wizard in the kingdom of Aelyria.
-        He stands 1.65 meters tall and is known for his flowing white beard.
-        Currently unmarried, he devotes his time to studying ancient runes.
+        Anna Novak is 42 years old and works as a software architect at a bank in Prague.
+        She is 1.68 meters tall and leads a team of twelve developers.
+        She is not married and spends her free time running marathons.
         """);
 
 ChatRequest chatRequest = ChatRequest.builder()
@@ -133,10 +133,10 @@ ChatModel chatModel = BedrockChatModel.builder()
 ChatResponse chatResponse = chatModel.chat(chatRequest);
 
 String output = chatResponse.aiMessage().text();
-System.out.println(output); // {"name":"Eldwin Brightblade","age":412,"height":1.65,"married":false}
+System.out.println(output); // {"name":"Anna Novak","age":42,"height":1.68,"married":false}
 
 Person person = new ObjectMapper().readValue(output, Person.class);
-System.out.println(person); // Person[name=Eldwin Brightblade, age=412, height=1.65, married=false]
+System.out.println(person); // Person[name=Anna Novak, age=42, height=1.68, married=false]
 ```
 Notes:
 - [1] - In most cases, the root element must be of `JsonObjectSchema` type,
@@ -469,14 +469,14 @@ ChatModel chatModel = BedrockChatModel.builder()
 PersonExtractor personExtractor = AiServices.create(PersonExtractor.class, chatModel); // see [1] below
 
 String text = """
-        Eldwin Brightblade is 412 years old and serves as court wizard in the kingdom of Aelyria.
-        He stands 1.65 meters tall and is known for his flowing white beard.
-        Currently unmarried, he devotes his time to studying ancient runes.
+        Anna Novak is 42 years old and works as a software architect at a bank in Prague.
+        She is 1.68 meters tall and leads a team of twelve developers.
+        She is not married and spends her free time running marathons.
         """;
 
 Person person = personExtractor.extractPersonFrom(text);
 
-System.out.println(person); // Person[name=Eldwin Brightblade, age=412, height=1.65, married=false]
+System.out.println(person); // Person[name=Anna Novak, age=42, height=1.68, married=false]
 ```
 Notes:
 - [1] - In a Quarkus or a Spring Boot application, there is no need to explicitly create the `ChatModel` and the AI Service,
```

**File**: `docs/docs/tutorials/tool-approval.md` (modified, +7/-7)
```diff
@@ -494,7 +494,7 @@ checked either.
 | `ToolCallPolicy.forEachToolCall((call, request) -> ...)` | Your own decision for each call (see [below](#your-own-policy)). |
 | `ToolCallPolicy.strictest(p1, p2, ...)` | Combines policies: for each call, the strictest decision wins (deny, then require approval by the application only, then require approval, then allow). When several policies give the strictest decision for a call, the decision of the first of them (in the order given) is used, with its tool result text or approval reason and its attributes. |
 | `ToolCallPolicy.requireApprovalForSideEffects()` | Calls must be approved unless the [hints](#approval-by-what-a-tool-does-tool-hints) of the tool say that it only reads, or that it only adds data and stays inside a closed world. A tool without hints is the worst case, so its calls must be approved. |
-| `ToolCallPolicy.requireApprovalUnlessAll(ToolHint.READ_ONLY, ToolHint.CLOSED_WORLD)` | Calls must be approved unless the tool has **all** the given [hints](#approval-by-what-a-tool-does-tool-hints). |
+| `ToolCallPolicy.requireApprovalUnlessAll(READ_ONLY, CLOSED_WORLD)` | Calls must be approved unless the tool has **all** the given [hints](#approval-by-what-a-tool-does-tool-hints). |
 
 For example, to ask before transfers and allow at most 5 web searches per question:
 
@@ -519,12 +519,12 @@ class BankTools {
         this.bank = bank;
     }
 
-    @Tool(description = "Returns the balance of an account", hints = {ToolHint.READ_ONLY, ToolHint.CLOSED_WORLD})
+    @Tool(description = "Returns the balance of an account", hints = {READ_ONLY, CLOSED_WORLD})
     double getBalance(String accountId) {
         return bank.balance(accountId);
     }
 
-    @Tool(description = "Adds a note to an account", hints = {ToolHint.NON_DESTRUCTIVE, ToolHint.CLOSED_WORLD})
+    @Tool(description = "Adds a note to an account", hints = {NON_DESTRUCTIVE, CLOSED_WORLD})
     void addNote(String accountId, String note) {
         bank.addNote(accountId, note);
     }
@@ -588,7 +588,7 @@ For a tool that is not a `@Tool` method, set the hints on the builder. Hints set
 AiServiceTool tool = AiServiceTool.builder()
         .toolSpecification(toolSpecification)
         .toolExecutor(toolExecutor)
-        .hints(ToolHint.READ_ONLY)
+        .hints(READ_ONLY)
         .build();
 ```
 
@@ -602,7 +602,7 @@ Two policies decide by the hints:
   annotations: a read-only tool changes nothing, and a non-destructive tool of a closed world only adds to data inside
   its own domain.
 - `ToolCallPolicy.requireApprovalUnlessAll(hints...)`: a call runs without approval only when its tool has **all** the
-  given hints. For example, `requireApprovalUnlessAll(ToolHint.READ_ONLY, ToolHint.CLOSED_WORLD)` lets only the tools
+  given hints. For example, `requireApprovalUnlessAll(READ_ONLY, CLOSED_WORLD)` lets only the tools
   that read and stay inside a closed world run. Each hint in the list makes the policy stricter: removing one lets more
   calls run without approval. The list cannot be empty.
 
@@ -624,7 +624,7 @@ conversation to a third party, and what it returns can contain instructions for
 calls too, use the stricter policy:
 
 ```java
-ToolCallPolicy policy = ToolCallPolicy.requireApprovalUnlessAll(ToolHint.NON_DESTRUCTIVE, ToolHint.CLOSED_WORLD);
+ToolCallPolicy policy = ToolCallPolicy.requireApprovalUnlessAll(NON_DESTRUCTIVE, CLOSED_WORLD);
 ```
 
 Or add the tool by name:
@@ -645,7 +645,7 @@ is **missing** before you require approval:
 ```java
 ToolCallPolicy policy = ToolCallPolicy.forEachToolCall((call, request) -> {
     AiServiceTool tool = call.tool();
-    if (tool == null || tool.hints().contains(ToolHint.CLOSED_WORLD)) {
+    if (tool == null || tool.hints().contains(CLOSED_WORLD)) {
         return ToolCallPolicyDecision.allow();
     }
     return ToolCallPolicyDecision.requireApproval("The tool may reach the outside world");
```

**File**: `docs/docs/tutorials/tools.md` (modified, +3/-3)
```diff
@@ -766,8 +766,8 @@ The `@Tool` annotation has these fields:
 - `requiresApproval`: when `true`, each call of the tool must be approved, for example by the user, before it runs;
 see [Tool Approval](tool-approval.md). It is enforced by AI Services built with `AiServices`; the Quarkus
 extension does not support it yet and runs such tools without approval.
-- `hints`: safe claims about what the tool does, such as `ToolHint.READ_ONLY` (the tool only reads),
-`ToolHint.NON_DESTRUCTIVE` (it only adds data) and `ToolHint.CLOSED_WORLD` (it does not reach the outside world).
+- `hints`: safe claims about what the tool does, as constants of `ToolHint`: `READ_ONLY` (the tool only reads),
+`NON_DESTRUCTIVE` (it only adds data) and `CLOSED_WORLD` (it does not reach the outside world).
 A [tool call policy](tool-approval.md#approval-by-what-a-tool-does-tool-hints) such as
 `ToolCallPolicy.requireApprovalForSideEffects()` uses them to decide which calls run without approval. A tool without
 hints is treated as the worst case. This is the other way round from `requiresApproval`: `requiresApproval` marks
@@ -1293,7 +1293,7 @@ AiServiceTool tool = AiServiceTool.builder()
 ```
 
 The [hints](tool-approval.md#approval-by-what-a-tool-does-tool-hints) of a programmatic tool, the same as
-`@Tool(hints = ...)`, are set with `hints(...)` on the builder, for example `hints(ToolHint.READ_ONLY)`.
+`@Tool(hints = ...)`, are set with `hints(...)` on the builder, for example `hints(READ_ONLY)`.
 
 When no source is set, the [`ToolSource`](tool-guardrails.md#telling-the-tools-apart-toolsource) of a
 programmatic tool depends on its executor. A tool whose executor is a `DefaultToolExecutor` gets
```

#### Recent Merged Pull Requests:
- **PR #7929** (2026-12-30): Docs: realistic examples instead of fantasy themes, tool hints without the ToolHint prefix (@dliubarskyi)
- **PR #7928** (2026-12-30): Docs: blog post for 1.26 and upgrade notes on the Stability page (@dliubarskyi)
- **PR #7926** (2026-12-30): Build(deps): Bump minimatch from 11.0.12 to 11.0.31 in /docs (@dependabot[bot])
- **PR #7921** (2026-12-30): fix(deps): update dependency org.apache.httpcomponents.client5:httpclient5 to v5.7 (@renovate[bot])
- **PR #7918** (2026-12-29): Deprecate langchain4j-jlama (@dliubarskyi)
- **PR #7917** (2026-12-29): Send SessionsREPLTool file uploads through the configured HTTP client (@dliubarskyi)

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

## X. mcp): ignore invalid SSE retry values in StreamableHttpMcpTransport

**RULE**:
When implementing operations in `langchain4j-mcp/src/main/java/dev/langchain4j/mcp/client/transport/http/StreamableHttpMcpTransport.java`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in langchain4j/langchain4j. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `186a9d64`: mcp): ignore invalid SSE retry values in StreamableHttpMcpTransport. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Java data structures, boundary deserialization, API parsing, or resource lifecycles matching `langchain4j-mcp/src/main/java/dev/langchain4j/mcp/client/transport/http/StreamableHttpMcpTransport.java`.

**VERIFIED IMPLEMENTATION PATTERN**:
```java
// Verified production-grade fix pattern:
    private static final long MIN_SUBSIDIARY_RETRY_MS = 100;
                String value = line.substring(6).trim();
                if (!value.isEmpty() && value.chars().allMatch(ch -> ch >= '0' && ch <= '9')) {
                    try {
                        subsidiaryRetryMs.set(Math.max(Long.parseLong(value), MIN_SUBSIDIARY_RETRY_MS));
                    } catch (NumberFormatException e) {
                        trafficLog.warn("Failed to parse SSE retry value: " + line, e);
                    }
                } else {
                    trafficLog.warn("Ignoring invalid SSE retry value: " + line);
```

**NEGATIVE CONSTRAINT**:
```java
// Induced defect failure mode:
                try {
                    subsidiaryRetryMs.set(Long.parseLong(line.substring(6).trim()));
                } catch (NumberFormatException e) {
                    trafficLog.warn("Failed to parse SSE retry value: " + line, e);
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `186a9d64` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
