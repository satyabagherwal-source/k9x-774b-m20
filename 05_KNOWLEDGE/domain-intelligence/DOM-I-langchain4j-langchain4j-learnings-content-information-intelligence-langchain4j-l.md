# Domain I — Content & Information Intelligence: Content & Information Intelligence: langchain4j-langchain4j-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "langchain4j-langchain4j-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-22T05:27:55.171Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-langchain4j-langchain4j-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [langchain4j-langchain4j-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-22T05:27:55.171Z`  
> **Learning ID**: `LEARN-EVO-langchain4j-langchain4j-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain I (Content & Information Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), K (Quality & Verification Intelligence), G (Architecture Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence), L (Deployment & Operations Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 58%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from langchain4j-langchain4j-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/langchain4j-langchain4j-learnings.md`  
> **Source**: github ([https://github.com/langchain4j/langchain4j](https://github.com/langchain4j/langchain4j))  
> **Source Version**: `c732e6e7`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-22T05:27:47.075Z  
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
> **Harvest Timestamp**: 2026-12-22T05:27:47.069Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `langchain4j/langchain4j`
- **Description**: LangChain4j is an idiomatic, open-source Java library for building LLM-powered applications on the JVM. It offers a unified API over popular LLM providers and vector stores, and makes implementing tool calling (including MCP support), agents and RAG easy. It integrates seamlessly with enterprise Java frameworks like Quarkus and Spring Boot.
- **Primary Language / Ecosystem**: Java
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 13541 stars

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

### Incident Patch 1: `4e7e8e95` (2026-12-21)
**Commit Message**: fix(mcp): cancel pending operations and clear connection on WebSocket error (#7564)

## Issue
Closes #7562

## Change

`java.net.http.WebSocket.Listener.onError` is a terminal callback: once
invoked, `onClose` is never called on that socket.
`WebSocketMcpListener.onError` previously only ran
`onFailureCallback.run()`, which left in-flight requests hanging until
timeout, left the broken `WebSocket` in
`WebSocketMcpTransport.webSocketRef`, and threw `NullPointerException`
when no failure callback was registered.

- `WebSocketMcpListener` now guards termination with an idempotent
termination gate (via package-private `withTerminationGate`, leaving
both public constructors unchanged), clears the active connection
reference before calling
`operationHandler.cancelAllPendingOperations(...)`, falls back cleanly
on null/blank error messages, and guards null callbacks before running
`onFailureCallback`. Running termination cleanup before
`cancelAllPendingOperations(...)` avoids a retry race where a woken
caller observes the stale `WebSocket`, and failing pending operations
before `onFailureCallback` avoids blocking them behind
`DefaultMcpClient`'s reconnect backoff.
- `WebSocketMcpTransport.

**File**: `langchain4j-mcp/src/main/java/dev/langchain4j/mcp/client/transport/websocket/WebSocketMcpListener.java` (modified, +91/-25)
```diff
@@ -3,13 +3,14 @@
 import static dev.langchain4j.internal.ValidationUtils.ensureGreaterThanZero;
 
 import dev.langchain4j.mcp.client.transport.McpOperationHandler;
-import org.slf4j.Logger;
-import org.slf4j.LoggerFactory;
 import java.net.http.WebSocket;
 import java.nio.ByteBuffer;
 import java.util.concurrent.CompletionStage;
 import java.util.concurrent.TimeUnit;
-
+import java.util.concurrent.atomic.AtomicBoolean;
+import java.util.function.BooleanSupplier;
+import org.slf4j.Logger;
+import org.slf4j.LoggerFactory;
 
 public class WebSocketMcpListener implements WebSocket.Listener {
 
@@ -18,18 +19,24 @@ public class WebSocketMcpListener implements WebSocket.Listener {
     private final McpOperationHandler operationHandler;
     private final Logger trafficLogger;
     private final boolean logResponses;
-    private final Runnable onCloseCallback;
+    private final BooleanSupplier onTerminate;
+    private final AtomicBoolean terminated = new AtomicBoolean(false);
     private final Logger logger = LoggerFactory.getLogger(WebSocketMcpListener.class);
     private final Runnable onFailureCallback;
     private final int maxMessageSize;
 
-
-    public WebSocketMcpListener(McpOperationHandler operationHandler,
-                                Logger trafficLogger,
-                                boolean logResponses,
-                                Runnable onCloseCallback,
-                                Runnable onFailureCallback) {
-        this(operationHandler, trafficLogger, logResponses, onCloseCallback, onFailureCallback,
+    public WebSocketMcpListener(
+            McpOperationHandler operationHandler,
+            Logger trafficLogger,
+            boolean logResponses,
+            Runnable onCloseCallback,
+            Runnable onFailureCallback) {
+        this(
+                operationHandler,
+                trafficLogger,
+                logResponses,
+                onCloseCallback,
+                onFailureCallback,
                 WebSocketMcpTransport.DEFAULT_MAX_MESSAGE_SIZE);
     }
 
@@ -39,16 +46,49 @@ public WebSocketMcpListener(McpOperationHandler operationHandler,
      *
      * @since 1.24.0
      */
-    public WebSocketMcpListener(McpOperationHandler operationHandler,
-                                Logger trafficLogger,
-                                boolean logResponses,
-                                Runnable onCloseCallback,
-                                Runnable onFailureCallback,
-                                int maxMessageSize) {
+    public WebSocketMcpListener(
+            McpOperationHandler operationHandler,
+            Logger trafficLogger,
+            boolean logResponses,
+            Runnable onCloseCallback,
+            Runnable onFailureCallback,
+            int maxMessageSize) {
+        this(
+                operationHandler,
+                trafficLogger,
+                logResponses,
+                onCloseCallback != null
+                        ? () -> {
+                            onCloseCallback.run();
+                            return true;
+                        }
+                        : () -> true,
+                onFailureCallback,
+                maxMessageSize);
+    }
+
+    static WebSocketMcpListener withTerminationGate(
+            McpOperationHandler operationHandler,
+            Logger trafficLogger,
+            boolean logResponses,
+            BooleanSupplier onTerminate,
+            Runnable onFailureCallback,
+            int maxMessageSize) {
+        return new WebSocketMcpListener(
+                operationHandler, trafficLogger, logResponses, onTerminate, onFailureCallback, maxMessageSize);
+    }
+
+    private WebSocketMcpListener(
+            McpOperationHandler operationHandler,
+            Logger trafficLogger,
+            boolean logResponses,
+            BooleanSupplier onTerminate,
+            Runnable onFailureCallback,
+            int maxMessageSize) {
         this.operationHandler = operationHandler;
         this.trafficLogger = trafficLogger;
         this.logResponses = logResponses;
-        this.onCloseCallback = onCloseCallback;
+        this.onTerminate = onTerminate;
         this.onFailureCallback = onFailureCallback;
         this.maxMessageSize = ensureGreaterThanZero(maxMessageSize, "maxMessageSize");
     }
@@ -70,7 +110,7 @@ public CompletionStage<?> onText(WebSocket webSocket, CharSequence data, boolean
             return null;
         }
         receivedMessage.append(data);
-        if(last) {
+        if (last) {
             String completeMessage = receivedMessage.toString();
             receivedMessage = new StringBuilder();
             receivedMessageBytes = 0;
@@ -93,8 +133,9 @@ private void closeBecauseMessageIsTooBig(WebSocket webSocket) {
         String reason = "Message from the MCP server exceeds the maximum size of " + maxMessageSize
                 + " bytes; use WebSocketMcpTransport.Builder.maxMessageSize to raise the limi
```

**File**: `langchain4j-mcp/src/main/java/dev/langchain4j/mcp/client/transport/websocket/WebSocketMcpTransport.java` (modified, +22/-10)
```diff
@@ -28,6 +28,7 @@
 import java.util.concurrent.CompletableFuture;
 import java.util.concurrent.ExecutionException;
 import java.util.concurrent.Executor;
+import java.util.concurrent.atomic.AtomicBoolean;
 import java.util.concurrent.atomic.AtomicReference;
 import java.util.function.Supplier;
 import javax.net.ssl.SSLContext;
@@ -80,7 +81,9 @@ private static Builder customized(Builder configured) {
         }
         Builder builder = configured.copy();
         for (McpTransportCustomizer customizer : customizers) {
-            LOG.debug("Calling {} for a new WebSocket MCP transport", customizer.getClass().getName());
+            LOG.debug(
+                    "Calling {} for a new WebSocket MCP transport",
+                    customizer.getClass().getName());
             customizer.customize(builder);
         }
         return builder;
@@ -139,21 +142,27 @@ private synchronized CompletableFuture<WebSocket> startWebSocket() {
         WebSocket.Builder builder = this.httpClient.newWebSocketBuilder();
         headersSupplier.apply(null).forEach((key, value) -> builder.header(key, value));
         builder.connectTimeout(connectTimeout);
+        AtomicReference<CompletableFuture<WebSocket>> thisConnection = new AtomicReference<>();
+        AtomicBoolean terminated = new AtomicBoolean(false);
         CompletableFuture<WebSocket> newWebSocketFuture = builder.buildAsync(
                 URI.create(url),
-                new WebSocketMcpListener(
+                WebSocketMcpListener.withTerminationGate(
                         operationHandler,
                         trafficLog,
                         logResponses,
                         () -> {
-                            // On close callback: clear the webSocketRef so that a new connection can be created when
-                            // needed.
-                            // Don't eagerly re-create it because the WebSocket transport does not have proper recovery
-                            // capabilities,
-                            // so all running operations were lost anyway.
-                            webSocketRef.set(null);
+                            // Clear webSocketRef only if it still refers to this connection,
+                            // so a late callback from an older connection cannot drop a newer one.
+                            terminated.set(true);
+                            CompletableFuture<WebSocket> ref = thisConnection.get();
+                            return ref == null || webSocketRef.compareAndSet(ref, null);
+                        },
+                        () -> {
+                            Runnable callback = this.actionOnFailure;
+                            if (!closed && callback != null) {
+                                callback.run();
+                            }
                         },
-                        actionOnFailure,
                         maxMessageSize));
         // if the initialize method was already called and we know the necessary data for initialization, schedule
         // a new initialization right away
@@ -169,6 +178,10 @@ private synchronized CompletableFuture<WebSocket> startWebSocket() {
                             .thenCompose(nullNode -> CompletableFuture.completedFuture(webSocket))));
         }
         this.webSocketRef.set(newWebSocketFuture);
+        thisConnection.set(newWebSocketFuture);
+        if (terminated.get()) {
+            webSocketRef.compareAndSet(newWebSocketFuture, null);
+        }
         return newWebSocketFuture;
     }
 
@@ -462,5 +475,4 @@ private Builder copy() {
             return copy;
         }
     }
-
 }
```

**File**: `langchain4j-mcp/src/test/java/dev/langchain4j/mcp/client/transport/WebSocketMcpTransportTest.java` (modified, +270/-2)
```diff
@@ -10,17 +10,28 @@
 
 import dev.langchain4j.mcp.client.transport.websocket.WebSocketMcpTransport;
 import dev.langchain4j.mcp.protocol.McpPingRequest;
+import java.io.ByteArrayOutputStream;
+import java.io.DataInputStream;
 import java.io.IOException;
 import java.lang.reflect.Field;
 import java.net.ServerSocket;
 import java.net.Socket;
+import java.net.SocketTimeoutException;
 import java.net.http.WebSocket;
 import java.nio.charset.StandardCharsets;
 import java.security.MessageDigest;
 import java.util.Base64;
+import java.util.Collections;
+import java.util.Map;
 import java.util.concurrent.CompletableFuture;
+import java.util.concurrent.ConcurrentHashMap;
+import java.util.concurrent.CountDownLatch;
 import java.util.concurrent.ExecutionException;
+import java.util.concurrent.Executor;
+import java.util.concurrent.ExecutorService;
+import java.util.concurrent.Executors;
 import java.util.concurrent.TimeUnit;
+import java.util.concurrent.atomic.AtomicInteger;
 import java.util.concurrent.atomic.AtomicReference;
 import java.util.regex.Matcher;
 import java.util.regex.Pattern;
@@ -135,7 +146,8 @@ void lateCloseOfTheOldConnectionShouldNotAffectTheNewOne() throws Exception {
             try (Socket oldConnection = connect(transport, server)) {
                 transport.stop();
                 try (Socket newConnection = connect(transport, server)) {
-                    CompletableFuture<WebSocket> current = webSocketRef(transport).get();
+                    CompletableFuture<WebSocket> current =
+                            webSocketRef(transport).get();
 
                     sendCloseFrame(oldConnection);
                     Thread.sleep(500); // the client handles the frame asynchronously
@@ -147,15 +159,204 @@ void lateCloseOfTheOldConnectionShouldNotAffectTheNewOne() throws Exception {
         }
     }
 
+    @Test
+    void staleConnectionErrorShouldNotAffectReplacementConnection() throws Exception {
+        ExecutorService executor = Executors.newSingleThreadExecutor();
+        try (ServerSocket server = new ServerSocket(0)) {
+            WebSocketMcpTransport transport = transportConnectingTo(server, executor);
+            Map<Long, CompletableFuture<String>> pending = new ConcurrentHashMap<>();
+            McpOperationHandler handler = operationHandler(pending, transport);
+            AtomicInteger failureCount = new AtomicInteger();
+
+            try (Socket oldConnection = connect(transport, server, handler);
+                    Socket newConnection = connect(transport, server, handler)) {
+                transport.onFailure(failureCount::incrementAndGet);
+                CompletableFuture<WebSocket> current = webSocketRef(transport).get();
+                CompletableFuture<String> inFlight = transport.sendRequest(new McpPingRequest(1L));
+                assertThat(pending).containsKey(1L);
+
+                sendInvalidFrame(oldConnection);
+                awaitSocketEof(oldConnection);
+                executor.submit(() -> {}).get(5, TimeUnit.SECONDS);
+
+                assertThat(webSocketRef(transport).get()).isSameAs(current);
+                assertThat(inFlight.isDone()).isFalse();
+                assertThat(pending).containsKey(1L);
+                assertThat(failureCount.get()).isZero();
+            } finally {
+                transport.close();
+            }
+        } finally {
+            executor.shutdownNow();
+        }
+    }
+
+    @Test
+    void protocolErrorShouldFailInFlightRequestClearConnectionAndNotifyFailure() throws Exception {
+        ExecutorService executor = Executors.newSingleThreadExecutor();
+        try (ServerSocket server = new ServerSocket(0)) {
+            WebSocketMcpTransport transport = transportConnectingTo(server, executor);
+            Map<Long, CompletableFuture<String>> pending = new ConcurrentHashMap<>();
+            McpOperationHandler handler = operationHandler(pending, transport);
+            CountDownLatch failureLatch = new CountDownLatch(1);
+            AtomicInteger failureCount = new AtomicInteger();
+
+            try (Socket connection = connect(transport, server, handler)) {
+                transport.onFailure(() -> {
+                    failureCount.incrementAndGet();
+                    failureLatch.countDown();
+                });
+
+                CompletableFuture<String> inFlight = transport.sendRequest(new McpPingRequest(1L));
+                assertThat(pending).containsKey(1L);
+                assertThat(readClientTextMessage(connection)).contains("\"method\":\"ping\"");
+                executor.submit(() -> {}).get(5, TimeUnit.SECONDS);
+
+                sendInvalidFrame(connection);
+
+                assertThatThrownBy(() -> inFlight.get(5, TimeUnit.SECONDS))
+                        .isInstanceOf(ExecutionException.class)
+                        .hasCauseInstanceOf(IllegalStateException.class)
+                        .hasMessageContaining("Operation cancelled due to transport fa
```

**File**: `langchain4j-mcp/src/test/java/dev/langchain4j/mcp/client/transport/websocket/WebSocketMcpListenerTest.java` (modified, +120/-0)
```diff
@@ -1,22 +1,26 @@
 package dev.langchain4j.mcp.client.transport.websocket;
 
 import static org.assertj.core.api.Assertions.assertThat;
+import static org.assertj.core.api.Assertions.assertThatCode;
 import static org.assertj.core.api.Assertions.assertThatThrownBy;
 import static org.mockito.ArgumentMatchers.anyInt;
 import static org.mockito.ArgumentMatchers.anyLong;
 import static org.mockito.ArgumentMatchers.anyString;
 import static org.mockito.ArgumentMatchers.contains;
+import static org.mockito.Mockito.inOrder;
 import static org.mockito.Mockito.mock;
 import static org.mockito.Mockito.never;
 import static org.mockito.Mockito.times;
 import static org.mockito.Mockito.verify;
+import static org.mockito.Mockito.verifyNoInteractions;
 import static org.mockito.Mockito.when;
 
 import dev.langchain4j.mcp.client.transport.McpOperationHandler;
 import java.net.http.WebSocket;
 import java.util.concurrent.CompletableFuture;
 import java.util.concurrent.atomic.AtomicInteger;
 import org.junit.jupiter.api.Test;
+import org.mockito.InOrder;
 import org.slf4j.LoggerFactory;
 
 /**
@@ -100,4 +104,120 @@ void should_reject_a_non_positive_limit() {
                 .isInstanceOf(IllegalArgumentException.class)
                 .hasMessageContaining("maxMessageSize");
     }
+
+    @Test
+    void should_cancel_pending_operations_and_run_callbacks_in_order_on_error() {
+        Runnable onClose = mock(Runnable.class);
+        Runnable onFailure = mock(Runnable.class);
+        WebSocketMcpListener listener = new WebSocketMcpListener(
+                operationHandler, LoggerFactory.getLogger(WebSocketMcpListenerTest.class), false, onClose, onFailure);
+
+        listener.onError(webSocket, new RuntimeException("connection reset"));
+
+        InOrder inOrder = inOrder(onClose, operationHandler, onFailure);
+        inOrder.verify(onClose).run();
+        inOrder.verify(operationHandler).cancelAllPendingOperations("connection reset");
+        inOrder.verify(onFailure).run();
+    }
+
+    @Test
+    void should_handle_null_callbacks_and_missing_error_message_on_error() {
+        newListenerWithNullCallbacks().onError(webSocket, new IllegalStateException());
+        verify(operationHandler).cancelAllPendingOperations("IllegalStateException");
+
+        newListenerWithNullCallbacks().onError(webSocket, new IllegalStateException("   "));
+        verify(operationHandler, times(2)).cancelAllPendingOperations("IllegalStateException");
+
+        newListenerWithNullCallbacks().onError(webSocket, null);
+        verify(operationHandler).cancelAllPendingOperations("WebSocket error");
+
+        assertThatCode(() -> newListenerWithNullCallbacks().onClose(webSocket, 1000, "bye"))
+                .doesNotThrowAnyException();
+        verify(operationHandler).cancelAllPendingOperations("Status 1000, Reason: bye");
+
+        when(webSocket.sendClose(anyInt(), anyString())).thenReturn(CompletableFuture.completedFuture(webSocket));
+        WebSocketMcpListener sizeLimited = new WebSocketMcpListener(
+                operationHandler, LoggerFactory.getLogger(WebSocketMcpListenerTest.class), false, null, null, 4);
+        assertThatCode(() -> sizeLimited.onText(webSocket, "123456", false)).doesNotThrowAnyException();
+        verify(operationHandler).cancelAllPendingOperations(contains("exceeds the maximum size of 4 bytes"));
+        verify(webSocket).sendClose(1009, "Message too big");
+    }
+
+    @Test
+    void should_ignore_subsequent_error_after_message_too_big() {
+        when(webSocket.sendClose(anyInt(), anyString())).thenReturn(CompletableFuture.completedFuture(webSocket));
+        Runnable onClose = mock(Runnable.class);
+        Runnable onFailure = mock(Runnable.class);
+        WebSocketMcpListener listener = new WebSocketMcpListener(
+                operationHandler,
+                LoggerFactory.getLogger(WebSocketMcpListenerTest.class),
+                false,
+                onClose,
+                onFailure,
+                4);
+
+        listener.onText(webSocket, "123456", false);
+        listener.onError(webSocket, new RuntimeException("socket aborted"));
+
+        verify(onClose, times(1)).run();
+        verify(operationHandler, times(1)).cancelAllPendingOperations(anyString());
+        verifyNoInteractions(onFailure);
+    }
+
+    @Test
+    void should_skip_cancellation_and_failure_when_termination_gate_returns_false() {
+        when(webSocket.sendClose(anyInt(), anyString())).thenReturn(CompletableFuture.completedFuture(webSocket));
+        Runnable onFailure = mock(Runnable.class);
+
+        WebSocketMcpListener onErrorListener = WebSocketMcpListener.withTerminationGate(
+                operationHandler,
+                LoggerFactory.getLogger(WebSocketMcpListenerTest.class),
+                false,
+                () -> false,
+                onFailure,
+                4);
+        onErrorListener.onError(webSocket, new RuntimeException("stale"));
+
+        WebSocketMcpLi
```

---

### Incident Patch 2: `7cbd4ff2` (2026-12-21)
**Commit Message**: Fix swallowed in-band error chunks that carry choices in Chat Completions streaming (#6743)

Fixes #6707

## Change

Some OpenAI-compatible providers report an error with HTTP 200 inside
the stream. #6722 already handles the shape without `choices` (`data:
{"error": {...}}`, sent by vLLM and LiteLLM). OpenRouter sends the error
in a regular `chat.completion.chunk` that also carries `choices` with
`finish_reason: "error"`, and ends the stream after it. Such a chunk was
ignored, because only chunks without `choices` were checked for an
error, so a failed call looked like a short successful answer.

Now every streamed chunk is checked for a top-level `error`. Both the
`StreamingChatResponseHandler` API and the `Flow.Publisher` API end with
`onError` and an `InternalServerException`:

| Provider sends (HTTP 200) | Before | After |
|---|---|---|
| content, then `{"error":{"message":"Provider disconnected
unexpectedly",...},"choices":[{"delta":{"content":""},"finish_reason":"error"}]}`
| `onCompleteResponse` with the partial text, `finishReason = null` |
partial responses, then `onError`: `Chat completion failed: Provider
disconnected unexpectedly` |
| the same error chunk as the only ev

**File**: `langchain4j-open-ai/src/main/java/dev/langchain4j/model/openai/OpenAiStreamingResponseBuilder.java` (modified, +4/-6)
```diff
@@ -96,12 +96,10 @@ public void append(ParsedAndRawResponse<ChatCompletionResponse> parsedAndRawResp
             ServerSentEvent rawServerSentEvent = parsedAndRawResponse.rawServerSentEvent();
             if (rawServerSentEvent != null) {
                 rawServerSentEvents.add(rawServerSentEvent);
-                ChatCompletionResponse parsedResponse = parsedAndRawResponse.parsedResponse();
-                if (parsedResponse == null || isNullOrEmpty(parsedResponse.choices())) {
-                    String errorMessage = providerErrorMessageFrom(rawServerSentEvent.data());
-                    if (errorMessage != null) {
-                        providerErrorMessage.compareAndSet(null, errorMessage);
-                    }
+                // every chunk: OpenRouter sends the error in a chunk that also has choices (finish_reason "error")
+                String errorMessage = providerErrorMessageFrom(rawServerSentEvent.data());
+                if (errorMessage != null) {
+                    providerErrorMessage.compareAndSet(null, errorMessage);
                 }
             }
 
```

**File**: `langchain4j-open-ai/src/main/java/dev/langchain4j/model/openai/internal/OpenAiUtils.java` (modified, +11/-8)
```diff
@@ -88,6 +88,7 @@
 import java.util.List;
 import java.util.Map;
 import java.util.Set;
+import org.jspecify.annotations.Nullable;
 
 @Internal
 public class OpenAiUtils {
@@ -460,10 +461,11 @@ public static String noChoicesErrorMessage(SuccessfulHttpResponse rawHttpRespons
     }
 
     /**
-     * Returns the provider's error message if the given JSON has a top-level {@code error}, otherwise {@code null}.
+     * Returns the provider's error message if the given JSON has a non-empty top-level {@code error},
+     * otherwise {@code null}. An empty error ({@code {}} or a blank string) is not treated as an error.
      * Some OpenAI-compatible providers return such errors with HTTP 200, either as a plain body or as an SSE event.
      */
-    public static String providerErrorMessageFrom(String json) {
+    public static @Nullable String providerErrorMessageFrom(String json) {
         if (isNullOrBlank(json) || !json.contains("\"error\"")) {
             return null;
         }
@@ -473,13 +475,14 @@ public static String providerErrorMessageFrom(String json) {
         } catch (Exception e) {
             return null;
         }
-        if (error instanceof Map<?, ?> errorMap
-                && errorMap.get("message") instanceof String message
-                && isNotNullOrBlank(message)) {
-            return message;
+        if (error instanceof Map<?, ?> errorMap) {
+            if (errorMap.get("message") instanceof String message && isNotNullOrBlank(message)) {
+                return message;
+            }
+            return errorMap.isEmpty() ? null : json.strip();
         }
-        if (error instanceof String message && isNotNullOrBlank(message)) {
-            return message;
+        if (error instanceof String message) {
+            return isNotNullOrBlank(message) ? message : null;
         }
         return error != null ? json.strip() : null;
     }
```

**File**: `langchain4j-open-ai/src/test/java/dev/langchain4j/model/openai/OpenAiStreamingChatModelInBandErrorTest.java` (modified, +45/-0)
```diff
@@ -16,6 +16,7 @@
 import dev.langchain4j.model.chat.response.ChatResponse;
 import dev.langchain4j.model.chat.response.CompleteResponse;
 import dev.langchain4j.model.chat.response.StreamingChatResponseHandler;
+import dev.langchain4j.model.output.FinishReason;
 import java.util.concurrent.CompletableFuture;
 import java.util.concurrent.ExecutionException;
 import java.util.concurrent.Flow;
@@ -34,6 +35,10 @@ class OpenAiStreamingChatModelInBandErrorTest {
             "data: {\"choices\":[{\"index\":0,\"delta\":{\"content\":\"Hello\"}}]}\n\n";
     private static final String ERROR_CHUNK = "data: {\"error\":{\"message\":\"Service is too busy\"}}\n\n";
     private static final String DONE = "data: [DONE]\n\n";
+    private static final String ERROR_CHUNK_WITH_CHOICES = "data: {\"id\":\"cmpl-abc123\","
+            + "\"object\":\"chat.completion.chunk\",\"created\":1234567890,\"model\":\"openai/gpt-4o\","
+            + "\"provider\":\"openai\",\"error\":{\"code\":502,\"message\":\"Provider disconnected unexpectedly\"},"
+            + "\"choices\":[{\"index\":0,\"delta\":{\"content\":\"\"},\"finish_reason\":\"error\"}]}\n\n";
 
     enum Api {
         HANDLER,
@@ -81,6 +86,46 @@ void should_fail_with_provider_error_sent_after_content(Api api) {
         assertFailsWith(chat(api), "Chat completion failed: Service is too busy");
     }
 
+    @ParameterizedTest
+    @EnumSource(Api.class)
+    void should_fail_with_provider_error_sent_in_chunk_with_choices(Api api) {
+
+        // given
+        respondWith(ERROR_CHUNK_WITH_CHOICES);
+
+        // when-then
+        assertFailsWith(chat(api), "Chat completion failed: Provider disconnected unexpectedly");
+    }
+
+    @ParameterizedTest
+    @EnumSource(Api.class)
+    void should_fail_with_provider_error_sent_in_chunk_with_choices_after_content(Api api) {
+
+        // given
+        respondWith(CONTENT_CHUNK + ERROR_CHUNK_WITH_CHOICES);
+
+        // when-then
+        assertFailsWith(chat(api), "Chat completion failed: Provider disconnected unexpectedly");
+    }
+
+    @ParameterizedTest
+    @EnumSource(Api.class)
+    void should_complete_when_chunks_have_empty_error(Api api) throws Exception {
+
+        // given
+        respondWith("data: {\"error\":{},\"choices\":[{\"index\":0,\"delta\":{\"content\":\"Hel\"}}]}\n\n"
+                + "data: {\"error\":\"\",\"choices\":[{\"index\":0,\"delta\":{\"content\":\"lo\"}}]}\n\n"
+                + "data: {\"error\":null,\"choices\":[{\"index\":0,\"delta\":{},\"finish_reason\":\"stop\"}]}\n\n"
+                + DONE);
+
+        // when
+        ChatResponse chatResponse = chat(api).get(10, SECONDS);
+
+        // then
+        assertThat(chatResponse.aiMessage().text()).isEqualTo("Hello");
+        assertThat(chatResponse.finishReason()).isEqualTo(FinishReason.STOP);
+    }
+
     @ParameterizedTest
     @EnumSource(Api.class)
     void should_fail_when_provider_error_is_sent_as_plain_json(Api api) {
```

**File**: `langchain4j-open-ai/src/test/java/dev/langchain4j/model/openai/OpenAiStreamingResponseBuilderTest.java` (modified, +53/-0)
```diff
@@ -3,7 +3,10 @@
 import static org.assertj.core.api.Assertions.assertThat;
 
 import dev.langchain4j.agent.tool.ToolExecutionRequest;
+import dev.langchain4j.http.client.sse.ServerSentEvent;
+import dev.langchain4j.internal.Json;
 import dev.langchain4j.model.chat.response.ChatResponse;
+import dev.langchain4j.model.openai.internal.ParsedAndRawResponse;
 import dev.langchain4j.model.openai.internal.chat.*;
 import java.util.List;
 import org.junit.jupiter.api.Test;
@@ -335,4 +338,54 @@ private static ChatCompletionResponse chatCompletionResponse(ToolCall toolCall)
                         .build()))
                 .build();
     }
+
+    @Test
+    void should_detect_in_band_error_sent_as_bare_error_event() {
+        // Given: vLLM/LiteLLM-style error chunk without choices
+        OpenAiStreamingResponseBuilder builder = new OpenAiStreamingResponseBuilder();
+        builder.append(sseEvent(
+                "{\"choices\":[{\"index\":0,\"delta\":{\"content\":\"Half an ans\"}}]}"));
+        builder.append(sseEvent(
+                "{\"error\":{\"message\":\"Internal server error\",\"type\":\"InternalServerError\",\"param\":null,\"code\":500}}"));
+
+        // Then: the provider error is surfaced
+        assertThat(builder.errorMessage()).isEqualTo("Chat completion failed: Internal server error");
+    }
+
+    @Test
+    void should_detect_in_band_error_chunk_carrying_choices_with_error_finish_reason() {
+        // Given: OpenRouter-style chunk with a top-level "error" object AND choices
+        // (finish_reason "error")
+        OpenAiStreamingResponseBuilder builder = new OpenAiStreamingResponseBuilder();
+        builder.append(sseEvent(
+                "{\"choices\":[{\"index\":0,\"delta\":{\"content\":\"Half an ans\"}}]}"));
+        builder.append(sseEvent(
+                "{\"id\":\"cmpl-abc123\",\"object\":\"chat.completion.chunk\",\"created\":1,\"model\":\"x\","
+                        + "\"error\":{\"code\":\"server_error\",\"message\":\"Provider disconnected unexpectedly\"},"
+                        + "\"choices\":[{\"index\":0,\"delta\":{\"content\":\"\"},\"finish_reason\":\"error\"}]}"));
+
+        // Then: the provider error is surfaced instead of completing the stream
+        assertThat(builder.errorMessage())
+                .isEqualTo("Chat completion failed: Provider disconnected unexpectedly");
+    }
+
+    @Test
+    void should_not_treat_error_keyword_in_content_as_provider_error() {
+        // Given: a normal chunk whose content merely mentions "error"
+        OpenAiStreamingResponseBuilder builder = new OpenAiStreamingResponseBuilder();
+        builder.append(sseEvent(
+                "{\"choices\":[{\"index\":0,\"delta\":{\"content\":\"She said \\\"error\\\" loudly\"}}]}"));
+
+        // Then: no provider error is reported
+        assertThat(builder.errorMessage()).isNull();
+    }
+
+    private static ParsedAndRawResponse<ChatCompletionResponse> sseEvent(String data) {
+        // Same deserialization as DefaultOpenAiClient.ChatCompletionEventSink.onEvent
+        ChatCompletionResponse parsed = Json.fromJson(data, ChatCompletionResponse.class);
+        return ParsedAndRawResponse.<ChatCompletionResponse>builder()
+                .parsedResponse(parsed)
+                .rawServerSentEvent(new ServerSentEvent(null, data))
+                .build();
+    }
 }
```

---

### Incident Patch 3: `456577a5` (2026-12-21)
**Commit Message**: fix(mcp): convert embedded blob resources to Content by MIME type (#7699)

## Issue
Closes #7682

## Change
`McpEmbeddedResource.toContent()` handled text resources but
unconditionally threw `UnsupportedOperationException` for blob
resources, so an MCP prompt embedding an image/audio/video/PDF file
could not be converted to a `ChatMessage` at all, with no workaround on
the prompt path.

This converts blob embedded resources by MIME type, mirroring the
existing `Content` types and the sibling `McpImageContent` conversion:

- `image/*` → `ImageContent.from(blob, mimeType)`
- `audio/*` → `AudioContent.from(blob, mimeType)`
- `video/*` → `VideoContent.from(blob, mimeType)`
- `application/pdf` → `PdfFileContent.from(blob, mimeType)`
- `text/*` → `TextContent` decoded from Base64 as UTF-8

MIME matching is case-insensitive and ignores parameters (e.g.
`text/plain; charset=UTF-8`). A missing MIME type or one with no
`Content` counterpart still fails explicitly with
`UnsupportedOperationException`, now naming the MIME type and resource
URI so the offending resource can be identified. Text resources are
unchanged.

## Test report
- Added `McpEmbeddedResourceTest` (9 tests): image/audio/vide

**File**: `langchain4j-mcp/src/main/java/dev/langchain4j/mcp/client/McpEmbeddedResource.java` (modified, +44/-8)
```diff
@@ -2,9 +2,15 @@
 
 import com.fasterxml.jackson.annotation.JsonCreator;
 import com.fasterxml.jackson.annotation.JsonProperty;
+import dev.langchain4j.data.message.AudioContent;
 import dev.langchain4j.data.message.Content;
+import dev.langchain4j.data.message.ImageContent;
+import dev.langchain4j.data.message.PdfFileContent;
 import dev.langchain4j.data.message.TextContent;
-
+import dev.langchain4j.data.message.VideoContent;
+import java.nio.charset.StandardCharsets;
+import java.util.Base64;
+import java.util.Locale;
 import java.util.Objects;
 
 /**
@@ -28,10 +34,37 @@ public Type type() {
     public Content toContent() {
         if (resource.type().equals(McpResourceContents.Type.TEXT)) {
             return TextContent.from(((McpTextResourceContents) resource).text());
-        } else {
-            throw new UnsupportedOperationException(
-                    "Representing blob embedded resources as Content is currently not supported");
         }
+        McpBlobResourceContents blobResource = (McpBlobResourceContents) resource;
+        String mimeType = normalizeMimeType(blobResource.mimeType());
+        if (mimeType != null) {
+            if (mimeType.startsWith("image/")) {
+                return ImageContent.from(blobResource.blob(), mimeType);
+            }
+            if (mimeType.startsWith("audio/")) {
+                return AudioContent.from(blobResource.blob(), mimeType);
+            }
+            if (mimeType.startsWith("video/")) {
+                return VideoContent.from(blobResource.blob(), mimeType);
+            }
+            if (mimeType.equals("application/pdf")) {
+                return PdfFileContent.from(blobResource.blob(), mimeType);
+            }
+            if (mimeType.startsWith("text/")) {
+                String text = new String(Base64.getDecoder().decode(blobResource.blob()), StandardCharsets.UTF_8);
+                return TextContent.from(text);
+            }
+        }
+        throw new UnsupportedOperationException("Representing blob embedded resource '" + blobResource.uri()
+                + "' with MIME type '" + blobResource.mimeType() + "' as Content is currently not supported");
+    }
+
+    private static String normalizeMimeType(String mimeType) {
+        if (mimeType == null) {
+            return null;
+        }
+        String normalized = mimeType.split(";", 2)[0].trim().toLowerCase(Locale.ROOT);
+        return normalized.isEmpty() ? null : normalized;
     }
 
     public McpResourceContents resource() {
@@ -40,8 +73,12 @@ public McpResourceContents resource() {
 
     @Override
     public boolean equals(Object obj) {
-        if (obj == this) return true;
-        if (obj == null || obj.getClass() != this.getClass()) return false;
+        if (obj == this) {
+            return true;
+        }
+        if (obj == null || obj.getClass() != this.getClass()) {
+            return false;
+        }
         var that = (McpEmbeddedResource) obj;
         return Objects.equals(this.resource, that.resource);
     }
@@ -53,7 +90,6 @@ public int hashCode() {
 
     @Override
     public String toString() {
-        return "McpEmbeddedResource[" +
-                "resource=" + resource + ']';
+        return "McpEmbeddedResource[resource=" + resource + ']';
     }
 }
```

**File**: `langchain4j-mcp/src/test/java/dev/langchain4j/mcp/client/McpEmbeddedResourceTest.java` (added, +110/-0)
```diff
@@ -0,0 +1,110 @@
+package dev.langchain4j.mcp.client;
+
+import static org.assertj.core.api.Assertions.assertThat;
+import static org.assertj.core.api.Assertions.assertThatThrownBy;
+
+import dev.langchain4j.data.message.AudioContent;
+import dev.langchain4j.data.message.ImageContent;
+import dev.langchain4j.data.message.PdfFileContent;
+import dev.langchain4j.data.message.TextContent;
+import dev.langchain4j.data.message.VideoContent;
+import java.nio.charset.StandardCharsets;
+import java.util.Base64;
+import org.junit.jupiter.api.Test;
+
+class McpEmbeddedResourceTest {
+
+    private static final String BLOB = Base64.getEncoder().encodeToString(new byte[] {1, 2, 3});
+
+    private static McpEmbeddedResource blobResource(String uri, String blob, String mimeType) {
+        return new McpEmbeddedResource(new McpBlobResourceContents(uri, blob, mimeType));
+    }
+
+    @Test
+    void imageBlobBecomesImageContent() {
+        var content = blobResource("file:///cat.png", BLOB, "image/png").toContent();
+
+        assertThat(content).isInstanceOf(ImageContent.class);
+        ImageContent image = (ImageContent) content;
+        assertThat(image.image().base64Data()).isEqualTo(BLOB);
+        assertThat(image.image().mimeType()).isEqualTo("image/png");
+    }
+
+    @Test
+    void audioBlobBecomesAudioContent() {
+        var content = blobResource("file:///sound.mp3", BLOB, "audio/mpeg").toContent();
+
+        assertThat(content).isInstanceOf(AudioContent.class);
+        AudioContent audio = (AudioContent) content;
+        assertThat(audio.audio().base64Data()).isEqualTo(BLOB);
+        assertThat(audio.audio().mimeType()).isEqualTo("audio/mpeg");
+    }
+
+    @Test
+    void videoBlobBecomesVideoContent() {
+        var content = blobResource("file:///clip.mp4", BLOB, "video/mp4").toContent();
+
+        assertThat(content).isInstanceOf(VideoContent.class);
+        VideoContent video = (VideoContent) content;
+        assertThat(video.video().base64Data()).isEqualTo(BLOB);
+        assertThat(video.video().mimeType()).isEqualTo("video/mp4");
+    }
+
+    @Test
+    void pdfBlobBecomesPdfFileContent() {
+        var content = blobResource("file:///doc.pdf", BLOB, "application/pdf").toContent();
+
+        assertThat(content).isInstanceOf(PdfFileContent.class);
+        PdfFileContent pdf = (PdfFileContent) content;
+        assertThat(pdf.pdfFile().base64Data()).isEqualTo(BLOB);
+        assertThat(pdf.pdfFile().mimeType()).isEqualTo("application/pdf");
+    }
+
+    @Test
+    void textBlobIsDecodedAsUtf8TextContent() {
+        String blob = Base64.getEncoder().encodeToString("héllo".getBytes(StandardCharsets.UTF_8));
+
+        var content = blobResource("file:///notes.txt", blob, "text/plain; charset=UTF-8")
+                .toContent();
+
+        assertThat(content).isInstanceOf(TextContent.class);
+        assertThat(((TextContent) content).text()).isEqualTo("héllo");
+    }
+
+    @Test
+    void mimeTypeMatchingIsCaseInsensitive() {
+        var content = blobResource("file:///cat.png", BLOB, "Image/PNG").toContent();
+
+        assertThat(content).isInstanceOf(ImageContent.class);
+        assertThat(((ImageContent) content).image().mimeType()).isEqualTo("image/png");
+    }
+
+    @Test
+    void unsupportedMimeTypeFailsWithMimeTypeAndUri() {
+        var resource = blobResource("file:///archive.zip", BLOB, "application/zip");
+
+        assertThatThrownBy(resource::toContent)
+                .isInstanceOf(UnsupportedOperationException.class)
+                .hasMessageContaining("application/zip")
+                .hasMessageContaining("file:///archive.zip");
+    }
+
+    @Test
+    void missingMimeTypeFailsWithUri() {
+        var resource = blobResource("file:///unknown", BLOB, null);
+
+        assertThatThrownBy(resource::toContent)
+                .isInstanceOf(UnsupportedOperationException.class)
+                .hasMessageContaining("file:///unknown");
+    }
+
+    @Test
+    void textResourceStillBecomesTextContent() {
+        var resource = new McpEmbeddedResource(new McpTextResourceContents("file:///notes.txt", "hello", "text/plain"));
+
+        var content = resource.toContent();
+
+        assertThat(content).isInstanceOf(TextContent.class);
+        assertThat(((TextContent) content).text()).isEqualTo("hello");
+    }
+}
```

#### Recent Merged Pull Requests:
- **PR #7709** (2026-12-21): Ollama nightly: longer waits for vision answers, one loaded model per container (@dliubarskyi)
- **PR #7708** (2026-12-21): Anthropic: test that stored chat messages keep working (@dliubarskyi)
- **PR #7699** (2026-12-21): fix(mcp): convert embedded blob resources to Content by MIME type (@wangentong50-cmyk)
- **PR #7692** (2026-12-21): Update dependency org.apache.httpcomponents.client5:httpclient5 to v5.7 (@renovate[bot])
- **PR #7671** (2026-12-21): Update dependency io.qdrant:client to v1.20.1 (@renovate[bot])
- **PR #7658** (2026-12-21): Resume an agentic system from the answer of a human-in-the-loop step, wherever that step is (@mariofusco)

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

## X. mcp): cancel pending operations and clear connection on WebSocket error

**RULE**:
When implementing operations in `langchain4j-mcp/src/main/java/dev/langchain4j/mcp/client/transport/websocket/WebSocketMcpListener.java`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in langchain4j/langchain4j. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `4e7e8e95`: mcp): cancel pending operations and clear connection on WebSocket error. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Java data structures, boundary deserialization, API parsing, or resource lifecycles matching `langchain4j-mcp/src/main/java/dev/langchain4j/mcp/client/transport/websocket/WebSocketMcpListener.java`.

**VERIFIED IMPLEMENTATION PATTERN**:
```java
// Verified production-grade fix pattern:
import java.util.concurrent.atomic.AtomicBoolean;
import java.util.function.BooleanSupplier;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
    private final BooleanSupplier onTerminate;
    private final AtomicBoolean terminated = new AtomicBoolean(false);
    public WebSocketMcpListener(
            McpOperationHandler operationHandler,
            Logger trafficLogger,
            boolean logResponses,
            Runnable onCloseCallback,
            Runnable onFailureCallback) {
        this(
                operationHandler,
                trafficLogger,
                logResponses,
                onCloseCallback,
                onFailureCallback,
    public WebSocketMcpListener(
            McpOperationHandler operationHandler,
            Logger trafficLogger,
            boolean logResponses,
            Runnable onCloseCallback,
            Runnable onFailureCallback,
            int maxMessageSize) {
        this(
                operationHandler,
                trafficLogger,
                logResponses,
                onCloseCallback != null
                        ? () -> {
                            onCloseCallback.run();
                           
```

**NEGATIVE CONSTRAINT**:
```java
// Induced defect failure mode:
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

    private final Runnable onCloseCallback;

    public WebSocketMcpListener(McpOperationHandler operationHandler,
                                Logger trafficLogger,
                                boolean logResponses,
                                Runnable onCloseCallback,
                                Runnable onFailureCallback) {
        this(operationHandler, trafficLogger, logResponses, onCloseCallback, onFailureCallback,
    public WebSocketMcpListener(McpOperationHandler operationHandler,
                                Logger trafficLogger,
                                boolean logResponses,
                                Runnable onCloseCallback,
                                Runnable onFailureCallback,
                                int maxMessageSize) {
        this.onCloseCallback = onCloseCallback;
        if(last) {
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `4e7e8e95` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
