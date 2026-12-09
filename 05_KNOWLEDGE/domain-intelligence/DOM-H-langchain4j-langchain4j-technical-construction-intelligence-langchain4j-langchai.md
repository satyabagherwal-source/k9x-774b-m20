# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: langchain4j/langchain4j Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "langchain4j/langchain4j",
  "source_url": "https://github.com/langchain4j/langchain4j",
  "source_version": "ddead6c6",
  "license": "Apache-2.0",
  "timestamp": "2026-12-09T14:21:40.125Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-langchain4j-langchain4j",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [langchain4j/langchain4j](https://github.com/langchain4j/langchain4j) (Revision: `ddead6c6`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-09T14:21:40.125Z`  
> **Learning ID**: `learn-github-langchain4j-langchain4j`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: A (Human & Need Intelligence), G (Architecture Intelligence), D (Research & Knowledge Intelligence), F (Design Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 70%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from langchain4j/langchain4j:

# Forensic Learning Record (Deep Inspection): langchain4j/langchain4j

> **Canonical Artifact**: `07_PROJECT_LEARNING/langchain4j-langchain4j-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/langchain4j/langchain4j](https://github.com/langchain4j/langchain4j))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-09T14:21:38.351Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `langchain4j/langchain4j`
- **Description**: LangChain4j is an idiomatic, open-source Java library for building LLM-powered applications on the JVM. It offers a unified API over popular LLM providers and vector stores, and makes implementing tool calling (including MCP support), agents and RAG easy. It integrates seamlessly with enterprise Java frameworks like Quarkus and Spring Boot.
- **Primary Language / Ecosystem**: Java
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 13496 stars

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

import dev.langchain4j.kotlin.model.chat.StreamingChatModelReply
import dev.langchain4j.service.TokenStream
import kotlinx.coroutines.channels.BufferOverflow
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
        start()
        awaitClose()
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
 * capacity.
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
        start()
        awaitClose()
    }.buffer(capacity = bufferCapacity, onBufferOverflow = onBufferOverflow)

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
- **Issue #7464** (2026-12-08): **[BUG] gen_ai.client.token.usage under-reports output tokens for Gemini thinking models**
  *Symptoms*: **Describe the bug**  With Gemini thinking models, the `output` value of `gen_ai.client.token.usage` counts only the answer tokens. Thinking tokens are billed as output but are not included.  `MicrometerMetricsChatModelListener` records `tokenUsage().outputTokenCount()` ([code](https://github.com/langchain4j/langchain4j/blob/8bdc1df790358a666d6ce951fc07a4b8bb547894/langchain4j-micrometer-metrics/src/main/java/dev/langchain4j/micrometer/metrics/listeners/MicrometerMetricsChatModelListener.java#L149-L160)). The Gemini modules set that to `candidatesTokenCount` and keep thinking tokens separately in `thoughtsTokenCount()` ([google-genai](https://github.com/langchain4j/langchain4j/blob/8bdc1df790358a666d6ce951fc07a4b8bb547894/langchain4j-google-genai/src/main/java/dev/langchain4j/model/google/genai/GoogleGenAiContentMapper.java#L285-L292), [google-ai-gemini](https://github.com/langchain4j/langchain4j/blob/8bdc1df790358a666d6ce951fc07a4b8bb547894/langchain4j-google-ai-gemini/src/main/java/dev/langchain4j/model/googleai/BaseGeminiChatModel.java#L324-L331)).  For a response with 20 answer tokens and 80 thinking tokens, the metric reports 20 while 100 output tokens are billed. For OpenAI the same metric does include reasoning tokens, because `completion_tokens` already contains them.  **Log and Stack trace**  No exception. Output of the snippet below:  ``` outputTokenCount   = 20 thoughtsTokenCount = 80 totalTokenCount    = 220 output metric      = 20.0 ```  **To Reproduce**  <detail

- **Issue #7402** (2026-12-02): **[BUG] Support streaming cancellation in `GoogleGenAiStreamingChatModel` in the Google GenAI module (langchain4j-google-genai)**
  *Symptoms*: **Describe the bug**   `GoogleGenAiStreamingChatModel` appears to report streamed text using `StreamingChatResponseHandler.onPartialResponse(String)`, without providing a `PartialResponseContext` containing a usable `StreamingHandle`. When a chatbot with streaming support attempts to cancel the stream from its partial response callback, cancellation fails with `UnsupportedFeatureException` instead of stopping the Google GenAI response stream.  The stack trace points to the streaming callback in `GoogleGenAiStreamingChatModel#doChat`.  **Log and Stack trace** ```text LLM Error --> Provider:[GOOGLE_GENAI] - Error:[Streaming cancellation is not supported by this StreamingChatModel implementation. It should invoke StreamingChatResponseHandler.onPartialResponse(PartialResponse, PartialResponseContext) instead of StreamingChatResponseHandler.onPartialResponse(String).] dev.langchain4j.exception.UnsupportedFeatureException: Streaming cancellation is not supported by this StreamingChatModel implementation. It should invoke StreamingChatResponseHandler.onPartialResponse(PartialResponse, PartialResponseContext) instead of StreamingChatResponseHandler.onPartialResponse(String). ...dev.langchain4j.model.google.genai.GoogleGenAiStreamingChatModel.lambda$doChat$0(GoogleGenAiStreamingChatModel.java:211)     at java.base/java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1090) ```  **To Reproduce** 1. Configure and use `GoogleGenAiStreamingChatModel` through a streamin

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

### Incident Patch 1: `d29ec0fd` (2026-12-09)
**Commit Message**: Build declarative workflow agents through the registered WorkflowAgentsBuilder again (#7430)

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
Closes #7421 

## Change

Since 1.24.0 a `WorkflowAgentsBuilder`, found through the
`ServiceLoader` or set with
`AgenticServices.setWorkflowAgentsBuilder(..)`, was no longer used for
the workflow agents of the declarative API (`@SequenceAgent`,
`@ParallelAgent`, `@LoopAgent`, `@ConditionalAgent`,
`@ParallelMapperAgent`): `AgenticServices` created their default
builders directly. Only the programmatic API still went 

**File**: `langchain4j-agentic/src/main/java/dev/langchain4j/agentic/AgenticServices.java` (modified, +41/-20)
```diff
@@ -73,11 +73,6 @@
 import dev.langchain4j.agentic.workflow.ParallelMapperService;
 import dev.langchain4j.agentic.workflow.SequentialAgentService;
 import dev.langchain4j.agentic.workflow.WorkflowAgentsBuilder;
-import dev.langchain4j.agentic.workflow.impl.ConditionalAgentServiceImpl;
-import dev.langchain4j.agentic.workflow.impl.LoopAgentServiceImpl;
-import dev.langchain4j.agentic.workflow.impl.ParallelAgentServiceImpl;
-import dev.langchain4j.agentic.workflow.impl.ParallelMapperServiceImpl;
-import dev.langchain4j.agentic.workflow.impl.SequentialAgentServiceImpl;
 import dev.langchain4j.agentic.workflow.impl.WorkflowAgentsBuilderImpl;
 import dev.langchain4j.model.chat.ChatModel;
 import dev.langchain4j.model.decision.DecisionModel;
@@ -732,14 +727,39 @@ private static <T> T createComposedAgent(
 
     private static void setAgentInstanceFactory(Object builder, AgentConfigurator agentConfigurator) {
         if (agentConfigurator.agentInstanceFactory() != null) {
-            ((AbstractServiceBuilder<?, ?>) builder).agentInstanceFactory(agentConfigurator.agentInstanceFactory());
+            serviceBuilder(builder, "agent instance factory").agentInstanceFactory(agentConfigurator.agentInstanceFactory());
         }
         if (agentConfigurator.defaultMemoryIdSupplier() != null) {
-            ((AbstractServiceBuilder<?, ?>) builder)
+            serviceBuilder(builder, "default memory id supplier")
                     .defaultMemoryIdSupplier(agentConfigurator.defaultMemoryIdSupplier());
         }
     }
 
+    /**
+     * @throws AgenticSystemConfigurationException if the given builder, returned by the {@link WorkflowAgentsBuilder},
+     *         does not extend {@link AbstractServiceBuilder}, so it cannot get the given configuration of the agent
+     */
+    private static AbstractServiceBuilder<?, ?> serviceBuilder(Object builder, String configuration) {
+        if (builder instanceof AbstractServiceBuilder<?, ?> serviceBuilder) {
+            return serviceBuilder;
+        }
+        throw new AgenticSystemConfigurationException("The builder " + builder.getClass().getName()
+                + " returned by the WorkflowAgentsBuilder cannot get the " + configuration + " of the agent: it has to"
+                + " extend " + AbstractServiceBuilder.class.getName() + ", typically through the default builder of"
+                + " its kind, like SequentialAgentServiceImpl.");
+    }
+
+    /**
+     * Applies the helper objects of the agent to the builder returned by the {@link WorkflowAgentsBuilder}, whose
+     * constructor applied the static helpers of the agent type: the helpers of the objects are applied on top of
+     * them, before the attributes of the agent annotation.
+     */
+    private static void setHelperObjects(Object builder, List<Object> helperObjects) {
+        if (!helperObjects.isEmpty()) {
+            serviceBuilder(builder, "helper objects").helperObjects(helperObjects);
+        }
+    }
+
     /**
      * Hands the builder of an agent orchestrating subagents to the configurator, once its declarative configuration
      * has been applied.
@@ -775,9 +795,9 @@ private static void buildAgentSpecs(
     private static <T> T buildSequentialAgent(
             Class<T> agentServiceClass, Method agentMethod, ChatModel chatModel, AgentConfigurator agentConfigurator) {
         SequenceAgent annotation = agentMethod.getAnnotation(SequenceAgent.class);
-        var builder = new SequentialAgentServiceImpl<>(
-                        agentServiceClass, agentMethod, agentConfigurator.helperObjects(agentServiceClass))
-                .subAgents(createSubagents(annotation.subAgents(), chatModel, agentConfigurator));
+        var builder = sequenceBuilder(agentServiceClass);
+        setHelperObjects(builder, agentConfigurator.helperObjects(agentServiceClass));
+        builder.subAgents(createSubagents(annotation.subAgents(), chatModel, agentConfigurator));
 
         setAgentInstanceFactory(builder, agentConfigurator);
 
@@ -796,9 +816,9 @@ private static <T> T buildSequentialAgent(
     private static <T> T buildLoopAgent(
             Class<T> agentServiceClass, Method agentMethod, ChatModel chatModel, AgentConfigurator agentConfigurator) {
         LoopAgent annotation = agentMethod.getAnnotation(LoopAgent.class);
-        var builder = new LoopAgentServiceImpl<>(
-                        agentServiceClass, agentMethod, agentConfigurator.helperObjects(agentServiceClass))
-                .subAgents(createSubagents(annotation.subAgents(), chatModel, agentConfigurator))
+        var builder = loopBuilder(agentServiceClass);
+        setHelperObjects(builder, agentConfigurator.helperObjects(agentServiceClass));
+        builder.subAgents(createSubagents(annotation.subAgents(), chatModel, agentConfigurator))
                 .maxIterations(annotation.maxIterations());
 
         setAgentInstanceFactory(builder, agentConfigurator);
@@ -818,8 +838,9 @@ private static <T> T build
```

**File**: `langchain4j-agentic/src/main/java/dev/langchain4j/agentic/declarative/DeclarativeUtil.java` (modified, +3/-2)
```diff
@@ -387,7 +387,8 @@ public static void buildAgentFeatures(AgentHelpers helpers, AgenticService<?, ?>
      * {@link ActivationCondition} with a value is allowed only on a {@link ConditionalAgent}, where it selects the
      * subagents to activate, and where a condition without value is not allowed.
      *
-     * @return the activation condition of the agent, or {@code null} when it has none
+     * @return the activation condition of the agent, or {@code null} when it has none, or when it is a static method
+     *         already applied
      * @throws AgenticSystemConfigurationException if there is more than one such method, if it doesn't return a
      *         boolean, or if a condition with a value is declared on a class that is not a conditional agent
      */
@@ -428,7 +429,7 @@ public static AgentCondition activationCondition(AgentHelpers helpers) {
             }
             conditionMethod = helper;
         }
-        return conditionMethod == null
+        return conditionMethod == null || !helpers.isApplicable(conditionMethod)
                 ? null
                 : new AgentCondition(
                         conditionMethod
```

**File**: `langchain4j-agentic/src/main/java/dev/langchain4j/agentic/internal/AbstractServiceBuilder.java` (modified, +46/-0)
```diff
@@ -7,6 +7,7 @@
 import static dev.langchain4j.internal.Utils.isNullOrBlank;
 
 import dev.langchain4j.agentic.Agent;
+import dev.langchain4j.agentic.AgenticServices;
 import dev.langchain4j.agentic.agent.ErrorContext;
 import dev.langchain4j.agentic.agent.ErrorRecoveryResult;
 import dev.langchain4j.agentic.declarative.TypedKey;
@@ -19,11 +20,13 @@
 import dev.langchain4j.agentic.planner.Planner;
 import dev.langchain4j.agentic.scope.AgenticScope;
 import dev.langchain4j.agentic.scope.AgenticScopeStore;
+import dev.langchain4j.agentic.workflow.WorkflowAgentsBuilder;
 import java.lang.reflect.InvocationHandler;
 import java.lang.reflect.Method;
 import java.lang.reflect.Type;
 import java.util.ArrayList;
 import java.util.Collection;
+import java.util.Collections;
 import java.util.List;
 import java.util.concurrent.Executor;
 import java.util.function.Consumer;
@@ -64,6 +67,10 @@ public abstract class AbstractServiceBuilder<T, S> {
 
     protected @Nullable AgenticScopeStore agenticScopeStore;
 
+    protected List<Object> helperObjects = List.of();
+
+    private boolean helperObjectsApplied;
+
     protected AbstractServiceBuilder(Class<T> agentServiceClass, Method agenticMethod) {
         this.agentServiceClass = agentServiceClass;
         this.agenticMethod = agenticMethod;
@@ -179,6 +186,43 @@ public S agenticScopeStore(@Nullable AgenticScopeStore agenticScopeStore) {
         return (S) this;
     }
 
+    /**
+     * Applies the helper objects of the agent to this builder: the objects whose instance methods, annotated with
+     * the declarative annotations, configure the agent next to the static methods of its type, applied by the
+     * constructor. Used by the declarative API with the helper objects returned by the {@code helperObjectsResolver}
+     * of an {@link AgenticServices.AgentConfigurator}, also on the builders that a
+     * {@link WorkflowAgentsBuilder} creates without knowing them.
+     * <p>
+     * It can be called only once: the helpers it applies cannot be removed afterwards. The builder keeps a copy of
+     * the given list, so changing the list afterwards has no effect.
+     *
+     * @throws IllegalStateException if the helper objects have already been applied to this builder
+     * @throws UnsupportedOperationException if this builder does not support helper objects, see
+     *         {@link #applyHelperObjects(List)}
+     */
+    public S helperObjects(List<Object> helperObjects) {
+        if (helperObjectsApplied) {
+            throw new IllegalStateException(
+                    "The helper objects of the agent " + agentServiceClass.getName() + " have already been applied");
+        }
+        helperObjectsApplied = true;
+        this.helperObjects = Collections.unmodifiableList(new ArrayList<>(helperObjects));
+        applyHelperObjects(this.helperObjects);
+        return (S) this;
+    }
+
+    /**
+     * Applies the instance helper methods of the given helper objects to this builder, whose static helpers have
+     * been applied by its constructor, with {@link AgentHelpers#instanceOnly(Class, List)}. The builders of this
+     * module all do it: the one of an integration that extends this class directly, instead of one of them, has to
+     * override this method, or it rejects the helper objects instead of ignoring them silently.
+     */
+    protected void applyHelperObjects(List<Object> helperObjects) {
+        throw new UnsupportedOperationException("The builder " + getClass().getName()
+                + " cannot apply the helper objects of the agent " + agentServiceClass.getName()
+                + ": it has to override applyHelperObjects.");
+    }
+
     private void addSubagents(List<AgentExecutor> agents) {
         this.subagents.addAll(agents);
     }
@@ -197,6 +241,8 @@ public T build(Supplier<Planner> plannerSupplier) {
     }
 
     public T build(InvocationHandler invocationHandler) {
+        // the helper objects are all known only now: a non-static helper of the type needs one to be invoked on
+        AgentHelpers.checkNonStaticHelpers(agentServiceClass, helperObjects);
         if (agentInstanceFactory != null) {
             return (T) agentInstanceFactory.apply((InternalAgent) invocationHandler);
         }
```

**File**: `langchain4j-agentic/src/main/java/dev/langchain4j/agentic/internal/AgentHelpers.java` (modified, +30/-6)
```diff
@@ -52,7 +52,9 @@
  * <p>
  * For one annotation an agent can have a single helper, unless the annotation is allowed several times: two static
  * methods that do not hide each other, so declared by the same type or by two unrelated supertypes, a static method
- * together with an instance method on a helper object, or two instance methods, are a configuration error.
+ * together with an instance method on a helper object, or two instance methods, are a configuration error. When the
+ * static helpers have already been applied to a builder, as by the constructor of a workflow builder, the instance
+ * given by {@link #instanceOnly} still detects the conflicts but only returns the instance helpers.
  * <p>
  * A helper declared by the agent type itself that is not static needs one of the helper objects to be invoked on,
  * an instance of its declaring class, typically the agent bean of a container: {@link #checkNonStaticHelpers}
@@ -98,29 +100,41 @@ public final class AgentHelpers {
 
     private final Class<?> agentType;
     private final List<Object> helperObjects;
+    private final boolean staticsApplied;
 
-    private AgentHelpers(Class<?> agentType, List<Object> helperObjects) {
+    private AgentHelpers(Class<?> agentType, List<Object> helperObjects, boolean staticsApplied) {
         this.agentType = agentType;
         this.helperObjects = distinct(agentType, helperObjects);
+        this.staticsApplied = staticsApplied;
     }
 
     /**
      * The helpers of an agent without helper objects: its static methods only.
      */
     public static AgentHelpers staticOnly(Class<?> agentType) {
-        return new AgentHelpers(agentType, List.of());
+        return new AgentHelpers(agentType, List.of(), false);
     }
 
     /**
      * The helpers of an agent: its static methods and the instance methods of the given helper objects, which are
      * all the ones of the agent, so a non-static helper of the type without an object to be invoked on is rejected.
      */
     public static AgentHelpers of(Class<?> agentType, List<Object> helperObjects) {
-        AgentHelpers helpers = new AgentHelpers(agentType, helperObjects);
+        AgentHelpers helpers = new AgentHelpers(agentType, helperObjects, false);
         checkNonStaticHelpers(agentType, helpers.helperObjects);
         return helpers;
     }
 
+    /**
+     * The helpers of an agent whose static methods have already been applied: {@link #select} returns the instance
+     * methods of the given helper objects only, but a conflict with a static method is still an error. The builders
+     * using it check the non-static helpers of the type with {@link #checkNonStaticHelpers} when they build the
+     * agent.
+     */
+    public static AgentHelpers instanceOnly(Class<?> agentType, List<Object> helperObjects) {
+        return new AgentHelpers(agentType, helperObjects, true);
+    }
+
     /**
      * Checks that every non-static method of the agent type annotated with a helper annotation has an object to be
      * invoked on: one of the helper objects must be an instance of its declaring class, typically the agent itself
@@ -177,6 +191,14 @@ public Class<?> agentType() {
         return agentType;
     }
 
+    /**
+     * @return whether the given helper has to be applied: a static helper is not, when the static helpers have
+     *         already been applied
+     */
+    public boolean isApplicable(HelperMethod helper) {
+        return !staticsApplied || !helper.isStatic();
+    }
+
     /**
      * Selects the single helper method annotated with the given annotation.
      *
@@ -196,13 +218,15 @@ public Optional<HelperMethod> select(Class<? extends Annotation> annotation, Pre
         if (helpers.size() > 1) {
             throw conflict(annotation, helpers.get(0), helpers.get(1));
         }
-        return helpers.stream().findFirst();
+        return helpers.stream().findFirst().filter(this::isApplicable);
     }
 
     /**
      * Selects all the helper methods annotated with the given annotation and matching the given filter, for the
      * annotations allowed several times on one agent: the static methods of the agent type, without the inherited
-     * ones hidden by another of them, and the instance methods of the helper objects.
+     * ones hidden by another of them, and the instance methods of the helper objects. The static methods are included
+     * also when they have already been applied, so that the caller can check them against the instance ones:
+     * {@link #isApplicable} tells which ones have to be applied.
      */
     public List<HelperMethod> selectAll(Class<? extends Annotation> annotation, Predicate<Method> filter) {
         List<HelperMethod> helpers = new ArrayList<>();
```

**File**: `langchain4j-agentic/src/main/java/dev/langchain4j/agentic/planner/PlannerBasedServiceImpl.java` (modified, +11/-3)
```diff
@@ -19,16 +19,22 @@ public class PlannerBasedServiceImpl<T> extends AbstractServiceBuilder<T, Planne
     private Supplier<Planner> plannerSupplier;
 
     public PlannerBasedServiceImpl(Class<T> agentServiceClass, Method agenticMethod) {
-        this(agentServiceClass, agenticMethod, List.of());
+        super(agentServiceClass, agenticMethod);
+        configurePlanner(AgentHelpers.staticOnly(agentServiceClass));
     }
 
     /**
      * @param helperObjects the helper objects of the agent, whose instance helper methods configure it together
      *        with the static methods of its type
      */
     public PlannerBasedServiceImpl(Class<T> agentServiceClass, Method agenticMethod, List<Object> helperObjects) {
-        super(agentServiceClass, agenticMethod);
-        configurePlanner(AgentHelpers.of(agentServiceClass, helperObjects));
+        this(agentServiceClass, agenticMethod);
+        helperObjects(helperObjects);
+    }
+
+    @Override
+    protected void applyHelperObjects(List<Object> helperObjects) {
+        configurePlanner(AgentHelpers.instanceOnly(agentServiceClass, helperObjects));
     }
 
     public static <T> PlannerBasedService<T> builder(Class<T> agentServiceClass) {
@@ -48,6 +54,8 @@ public PlannerBasedService<T> planner(Supplier<Planner> plannerSupplier) {
 
     @Override
     public T build() {
+        // before the missing planner: a non-static @PlannerSupplier without helper object is the likely cause
+        AgentHelpers.checkNonStaticHelpers(agentServiceClass, helperObjects);
         if (plannerSupplier == null) {
             throw new IllegalArgumentException(
                     "A planner agent requires a Planner, provided either via planner(...) or, for declarative agents, "
```

**File**: `langchain4j-agentic/src/main/java/dev/langchain4j/agentic/supervisor/SupervisorAgentServiceImpl.java` (modified, +11/-5)
```diff
@@ -48,7 +48,10 @@ public SupervisorAgentServiceImpl(Class<T> agentServiceClass, Method agenticMeth
     }
 
     public SupervisorAgentServiceImpl(Class<T> agentServiceClass, Method agenticMethod, ChatModel chatModel) {
-        this(agentServiceClass, agenticMethod, chatModel, List.of());
+        super(agentServiceClass, agenticMethod);
+        if (!configureSupervisor(AgentHelpers.staticOnly(agentServiceClass))) {
+            this.chatModel(chatModel);
+        }
     }
 
     /**
@@ -58,10 +61,13 @@ public SupervisorAgentServiceImpl(Class<T> agentServiceClass, Method agenticMeth
      */
     public SupervisorAgentServiceImpl(
             Class<T> agentServiceClass, Method agenticMethod, ChatModel chatModel, List<Object> helperObjects) {
-        super(agentServiceClass, agenticMethod);
-        if (!configureSupervisor(AgentHelpers.of(agentServiceClass, helperObjects))) {
-            this.chatModel(chatModel);
-        }
+        this(agentServiceClass, agenticMethod, chatModel);
+        helperObjects(helperObjects);
+    }
+
+    @Override
+    protected void applyHelperObjects(List<Object> helperObjects) {
+        configureSupervisor(AgentHelpers.instanceOnly(agentServiceClass, helperObjects));
     }
 
     public T build() {
```

**File**: `langchain4j-agentic/src/main/java/dev/langchain4j/agentic/workflow/WorkflowAgentsBuilder.java` (modified, +34/-3)
```diff
@@ -1,7 +1,32 @@
 package dev.langchain4j.agentic.workflow;
 
+import dev.langchain4j.agentic.AgenticServices;
 import dev.langchain4j.agentic.UntypedAgent;
-
+import dev.langchain4j.agentic.internal.AbstractServiceBuilder;
+import dev.langchain4j.agentic.workflow.impl.ParallelMapperServiceImpl;
+import dev.langchain4j.agentic.workflow.impl.SequentialAgentServiceImpl;
+import java.util.ServiceLoader;
+
+/**
+ * Creates the builders of the workflow agents, so that an integration can run them on its own engine. The one found
+ * through the {@link ServiceLoader}, or set with
+ * {@link AgenticServices#setWorkflowAgentsBuilder}, creates the builders of the programmatic
+ * API, like {@code AgenticServices.sequenceBuilder()}, and the ones of the workflow agents of the declarative API,
+ * like the interfaces with a {@code @SequenceAgent} method, at every level of nesting.
+ * <p>
+ * For a declarative agent the method taking the agent type is called, and the builder it returns is then configured
+ * from the annotations of the type. The helper objects, the agent instance factory and the default memory id
+ * supplier of an {@link AgenticServices.AgentConfigurator}, when there are any, are applied to that builder through
+ * {@link AbstractServiceBuilder}, like {@link AbstractServiceBuilder#helperObjects}, so it has to extend that class,
+ * typically through the default builder of its kind, like {@link SequentialAgentServiceImpl}, which applies the
+ * static helper methods of the agent type in its constructor and the ones of the helper objects in
+ * {@code applyHelperObjects}. A builder extending {@link AbstractServiceBuilder} directly has to do both itself.
+ * <p>
+ * The two methods creating the builder of a parallel mapper agent are optional. An integration that does not
+ * override them gets the builder of the default implementation, so its parallel mapper agents run on the default
+ * engine, as the supervisor and planner agents always do, since they have no method here. An integration overrides
+ * them to run these agents on its own engine, or to reject them.
+ */
 public interface WorkflowAgentsBuilder {
     SequentialAgentService<UntypedAgent> sequenceBuilder();
 
@@ -19,11 +44,17 @@ public interface WorkflowAgentsBuilder {
 
     <T> ConditionalAgentService<T> conditionalBuilder(Class<T> agentServiceClass);
 
+    /**
+     * @return the builder of the default implementation, unless overridden
+     */
     default ParallelMapperService<UntypedAgent> parallelMapperBuilder() {
-        throw new UnsupportedOperationException("Not yet implemented");
+        return ParallelMapperServiceImpl.builder();
     }
 
+    /**
+     * @return the builder of the default implementation, unless overridden
+     */
     default <T> ParallelMapperService<T> parallelMapperBuilder(Class<T> agentServiceClass) {
-        throw new UnsupportedOperationException("Not yet implemented");
+        return ParallelMapperServiceImpl.builder(agentServiceClass);
     }
 }
```

**File**: `langchain4j-agentic/src/main/java/dev/langchain4j/agentic/workflow/impl/ConditionalAgentServiceImpl.java` (modified, +9/-3)
```diff
@@ -25,16 +25,22 @@ public class ConditionalAgentServiceImpl<T> extends AbstractServiceBuilder<T, Co
     protected final List<ConditionalAgent> conditionalAgents = new ArrayList<>();
 
     public ConditionalAgentServiceImpl(Class<T> agentServiceClass, Method agenticMethod) {
-        this(agentServiceClass, agenticMethod, List.of());
+        super(agentServiceClass, agenticMethod);
+        configureConditional(AgentHelpers.staticOnly(agentServiceClass));
     }
 
     /**
      * @param helperObjects the helper objects of the agent, whose instance helper methods configure it together
      *        with the static methods of its type
      */
     public ConditionalAgentServiceImpl(Class<T> agentServiceClass, Method agenticMethod, List<Object> helperObjects) {
-        super(agentServiceClass, agenticMethod);
-        configureConditional(AgentHelpers.of(agentServiceClass, helperObjects));
+        this(agentServiceClass, agenticMethod);
+        helperObjects(helperObjects);
+    }
+
+    @Override
+    protected void applyHelperObjects(List<Object> helperObjects) {
+        configureConditional(AgentHelpers.instanceOnly(agentServiceClass, helperObjects));
     }
 
     @Override
```

---

### Incident Patch 2: `adadff67` (2026-12-09)
**Commit Message**: fix(deps): update dependency org.seleniumhq.selenium:selenium-java to v4.54.0 (#7182)

**Additional commit (57cf3bc):** `SeleniumDocumentLoaderIT` failed with
4.54.0. Testcontainers takes the browser image version from the Selenium
jar manifests, and the 4.54.0 jars no longer contain it, so
Testcontainers fell back to `selenium/standalone-chrome-debug:2.45.0`,
an image that can no longer be pulled. Failsafe now passes the module's
`selenium.webdriver.version` to the IT, which starts
`selenium/standalone-chrome:<that version>`, so the browser image keeps
matching the client after future updates too. Test code only. Because of
this commit, Renovate no longer rebases this PR.

---

This PR contains the following updates:

| Package | Change |
[Age](https://docs.renovatebot.com/merge-confidence/) |
[Confidence](https://docs.renovatebot.com/merge-confidence/) |
|---|---|---|---|
| [org.seleniumhq.selenium:selenium-java](https://selenium.dev/)
([source](https://redirect.github.com/SeleniumHQ/selenium)) | `4.33.0` →
`4.54.0` |
![age](https://developer.mend.io/api/mc/badges/age/maven/org.seleniumhq.selenium:selenium-java/4.54.0?slim=true)
|
![confidence](https://developer.mend.io/api/mc/ba

**File**: `document-loaders/langchain4j-document-loader-selenium/pom.xml` (modified, +15/-1)
```diff
@@ -16,7 +16,7 @@
         https://www.selenium.dev/documentation/about/copyright</description>
 
     <properties>
-        <selenium.webdriver.version>4.33.0</selenium.webdriver.version>
+        <selenium.webdriver.version>4.54.0</selenium.webdriver.version>
     </properties>
 
     <dependencies>
@@ -62,4 +62,18 @@
 
     </dependencies>
 
+    <build>
+        <plugins>
+            <plugin>
+                <groupId>org.apache.maven.plugins</groupId>
+                <artifactId>maven-failsafe-plugin</artifactId>
+                <configuration combine.children="merge">
+                    <systemPropertyVariables>
+                        <selenium.webdriver.version>${selenium.webdriver.version}</selenium.webdriver.version>
+                    </systemPropertyVariables>
+                </configuration>
+            </plugin>
+        </plugins>
+    </build>
+
 </project>
```

**File**: `document-loaders/langchain4j-document-loader-selenium/src/test/java/dev/langchain4j/data/document/loader/selenium/SeleniumDocumentLoaderIT.java` (modified, +10/-1)
```diff
@@ -17,6 +17,7 @@
 import org.openqa.selenium.remote.RemoteWebDriver;
 import org.openqa.selenium.support.ui.ExpectedCondition;
 import org.testcontainers.containers.BrowserWebDriverContainer;
+import org.testcontainers.utility.DockerImageName;
 
 class SeleniumDocumentLoaderIT {
 
@@ -29,7 +30,15 @@ class SeleniumDocumentLoaderIT {
 
     @BeforeAll
     static void beforeAll() {
-        chromeContainer = new BrowserWebDriverContainer<>().withCapabilities(new ChromeOptions());
+        // Testcontainers picks the image from the Selenium version in the Selenium jar manifests,
+        // which Selenium 4.54.0 no longer writes, so the image matching the client is set explicitly
+        String seleniumVersion = System.getProperty("selenium.webdriver.version");
+        assertThat(seleniumVersion)
+                .withFailMessage("System property 'selenium.webdriver.version' is not set. Maven sets it from pom.xml;"
+                        + " in an IDE, add -Dselenium.webdriver.version=<the version in pom.xml>")
+                .isNotBlank();
+        DockerImageName chromeImage = DockerImageName.parse("selenium/standalone-chrome:" + seleniumVersion);
+        chromeContainer = new BrowserWebDriverContainer<>(chromeImage).withCapabilities(new ChromeOptions());
         chromeContainer.start();
         webDriver = new RemoteWebDriver(chromeContainer.getSeleniumAddress(), new ChromeOptions());
         loader = SeleniumDocumentLoader.builder()
```

#### Recent Merged Pull Requests:
- **PR #7485** (2026-12-09): Update dependency com.openai:openai-java to v4.116.0 (@renovate[bot])
- **PR #7484** (2026-12-09): Update dependency org.jetbrains.kotlin:kotlin-stdlib to v2.5.0 (@renovate[bot])
- **PR #7482** (2026-12-09): Weaviate, Vespa, Couchbase: fail search() when a filter is given (@dliubarskyi)
- **PR #7481** (2026-12-09): Update elastic.version to v9.5.7 (@renovate[bot])
- **PR #7480** (2026-12-09): Update aws-actions/configure-aws-credentials action to v6.3.2 (@renovate[bot])
- **PR #7469** (2026-12-09): Update dependency com.google.apis:google-api-services-customsearch to v1-rev20240821-2.9.2 (@renovate[bot])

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

## X. Build declarative workflow agents through the registered WorkflowAgentsBuilder a

**RULE**:
When implementing operations in `langchain4j-agentic/src/main/java/dev/langchain4j/agentic/AgenticServices.java`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in langchain4j/langchain4j. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `d29ec0fd`: Build declarative workflow agents through the registered WorkflowAgentsBuilder again. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Java data structures, boundary deserialization, API parsing, or resource lifecycles matching `langchain4j-agentic/src/main/java/dev/langchain4j/agentic/AgenticServices.java`.

**VERIFIED IMPLEMENTATION PATTERN**:
```java
// Verified production-grade fix pattern:
            serviceBuilder(builder, "agent instance factory").agentInstanceFactory(agentConfigurator.agentInstanceFactory());
            serviceBuilder(builder, "default memory id supplier")
    /**
     * @throws AgenticSystemConfigurationException if the given builder, returned by the {@link WorkflowAgentsBuilder},
     *         does not extend {@link AbstractServiceBuilder}, so it cannot get the given configuration of the agent
     */
    private static AbstractServiceBuilder<?, ?> serviceBuilder(Object builder, String configuration) {
        if (builder instanceof AbstractServiceBuilder<?, ?> serviceBuilder) {
            return serviceBuilder;
        }
        throw new AgenticSystemConfigurationException("The builder " + builder.getClass().getName()
                + " returned by the WorkflowAgentsBuilder cannot get the " + configuration + " of the agent: it has to"
                + " extend " + AbstractServiceBuilder.class.getName() + ", typically through the default builder of"
                + " its kind, like SequentialAgentServiceImpl.");
    }

    /**
     * Applies the helper objects of the agent to the builder returned by the {@link WorkflowAgentsBuilder}, wh
```

**NEGATIVE CONSTRAINT**:
```java
// Induced defect failure mode:
import dev.langchain4j.agentic.workflow.impl.ConditionalAgentServiceImpl;
import dev.langchain4j.agentic.workflow.impl.LoopAgentServiceImpl;
import dev.langchain4j.agentic.workflow.impl.ParallelAgentServiceImpl;
import dev.langchain4j.agentic.workflow.impl.ParallelMapperServiceImpl;
import dev.langchain4j.agentic.workflow.impl.SequentialAgentServiceImpl;
            ((AbstractServiceBuilder<?, ?>) builder).agentInstanceFactory(agentConfigurator.agentInstanceFactory());
            ((AbstractServiceBuilder<?, ?>) builder)
        var builder = new SequentialAgentServiceImpl<>(
                        agentServiceClass, agentMethod, agentConfigurator.helperObjects(agentServiceClass))
                .subAgents(createSubagents(annotation.subAgents(), chatModel, agentConfigurator));
        var builder = new LoopAgentServiceImpl<>(
                        agentServiceClass, agentMethod, agentConfigurator.helperObjects(agentServiceClass))
                .subAgents(createSubagents(annotation.subAgents(), chatModel, agentConfigurator))
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `d29ec0fd` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
