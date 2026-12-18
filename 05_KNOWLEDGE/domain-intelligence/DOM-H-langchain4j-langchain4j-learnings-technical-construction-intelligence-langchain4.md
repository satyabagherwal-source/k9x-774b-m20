# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: langchain4j-langchain4j-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "langchain4j-langchain4j-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-18T07:48:40.344Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-langchain4j-langchain4j-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [langchain4j-langchain4j-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-18T07:48:40.344Z`  
> **Learning ID**: `LEARN-EVO-langchain4j-langchain4j-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: I (Content & Information Intelligence), G (Architecture Intelligence), D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), F (Design Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 78%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from langchain4j-langchain4j-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/langchain4j-langchain4j-learnings.md`  
> **Source**: github ([https://github.com/langchain4j/langchain4j](https://github.com/langchain4j/langchain4j))  
> **Source Version**: `ebf7a0a8`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-18T07:48:31.212Z  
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
> **Harvest Timestamp**: 2026-12-18T07:48:31.205Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `langchain4j/langchain4j`
- **Description**: LangChain4j is an idiomatic, open-source Java library for building LLM-powered applications on the JVM. It offers a unified API over popular LLM providers and vector stores, and makes implementing tool calling (including MCP support), agents and RAG easy. It integrates seamlessly with enterprise Java frameworks like Quarkus and Spring Boot.
- **Primary Language / Ecosystem**: Java
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 13525 stars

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
- **Issue #7586** (2026-12-15): **[BUG] AgentMonitor drops the tool executions of agents running inside a parallel mapper**
  *Symptoms*: This is an issue I ran into when I generated the html report of the monitoring agent.   Claude Code analysed it & concluded there was a bug in the current generation. Posted it in discord and was told to create the issue here and ping @mariofusco :)  Below is what Claude suggests to fix it.    **Describe the bug** When an agent that uses tools runs as a subagent of `parallelMapperBuilder()`, the `AgentMonitor` records the agent invocations but none of their tool executions. The HTML report (`HtmlReportGenerator`) shows each mapped invocation (`<name>_0`, `<name>_1`, ...) with its duration and tokens, but no tool rows under it. The same agent outside a mapper does get its tool rows.  Cause, as far as I can see in 1.25.0-beta35: - `MapperAgentInvoker` gives each copy its own id: `instanceAgentId = delegate.agentId() + "_" + instanceIndex`.   The monitor's `beforeAgentInvocation` registers the ongoing invocation under that id. - The tool events are fired by the delegate's AI service, so `AfterAgentToolExecution.agentInstance().agentId()`   is the plain `delegate.agentId()`, without the suffix. - `MonitoredExecution.afterToolExecution` looks up `ongoingInvocations.get(agentId)` with the plain id, finds   nothing, and silently drops the tool execution.  Other listeners still receive the event (a custom `AgentListener` with `afterAgentToolExecution` sees every call), so only the monitor's bookkeeping is affected.  **Log and Stack trace** None: nothing fails, the tool executions are

- **Issue #7464** (2026-12-08): **[BUG] gen_ai.client.token.usage under-reports output tokens for Gemini thinking models**
  *Symptoms*: **Describe the bug**  With Gemini thinking models, the `output` value of `gen_ai.client.token.usage` counts only the answer tokens. Thinking tokens are billed as output but are not included.  `MicrometerMetricsChatModelListener` records `tokenUsage().outputTokenCount()` ([code](https://github.com/langchain4j/langchain4j/blob/8bdc1df790358a666d6ce951fc07a4b8bb547894/langchain4j-micrometer-metrics/src/main/java/dev/langchain4j/micrometer/metrics/listeners/MicrometerMetricsChatModelListener.java#L149-L160)). The Gemini modules set that to `candidatesTokenCount` and keep thinking tokens separately in `thoughtsTokenCount()` ([google-genai](https://github.com/langchain4j/langchain4j/blob/8bdc1df790358a666d6ce951fc07a4b8bb547894/langchain4j-google-genai/src/main/java/dev/langchain4j/model/google/genai/GoogleGenAiContentMapper.java#L285-L292), [google-ai-gemini](https://github.com/langchain4j/langchain4j/blob/8bdc1df790358a666d6ce951fc07a4b8bb547894/langchain4j-google-ai-gemini/src/main/java/dev/langchain4j/model/googleai/BaseGeminiChatModel.java#L324-L331)).  For a response with 20 answer tokens and 80 thinking tokens, the metric reports 20 while 100 output tokens are billed. For OpenAI the same metric does include reasoning tokens, because `completion_tokens` already contains them.  **Log and Stack trace**  No exception. Output of the snippet below:  ``` outputTokenCount   = 20 thoughtsTokenCount = 80 totalTokenCount    = 220 output metric      = 20.0 ```  **To Reproduce**  <detail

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

### Incident Patch 1: `284a7491` (2026-12-17)
**Commit Message**: fix(mcp): propagate IOException from JsonRpcIoHandler.submit (#7565)

## Issue
Closes #7563

## Change

`JsonRpcIoHandler.submit(String)` declares `throws IOException`, and
`StdioMcpTransport.execute` catches `IOException` to fail the returned
future when writing to the subprocess fails. Because `JsonRpcIoHandler`
wrapped the underlying `OutputStream` in a `PrintStream` and called
`println`, write/flush failures such as `Broken pipe` after a subprocess
exit were swallowed internally and callers blocked until timeout instead
of failing fast.

- Replaced `PrintStream` with synchronized UTF-8 writes (`(message +
System.lineSeparator()).getBytes(UTF_8)`) and `flush()` on the
underlying `OutputStream` (with a `closed` guard), so `IOException`
propagates as declared.
- Updated `close()` to use Java 17 try-with-resources (`try (input;
out)`), closing `out` before `input` without holding `writeLock`
(preventing deadlock against a blocked `submit()` while preserving the
close order needed on Windows), ensuring `input.close()` still runs if
`out.close()` throws, and preserving suppressed exceptions.
- Left `McpOperationHandler` pending-entry cleanup on send failure
unchanged, matching `WebSo

**File**: `langchain4j-mcp/src/main/java/dev/langchain4j/mcp/transport/stdio/JsonRpcIoHandler.java` (modified, +18/-6)
```diff
@@ -10,7 +10,6 @@
 import java.io.InputStream;
 import java.io.InputStreamReader;
 import java.io.OutputStream;
-import java.io.PrintStream;
 import java.nio.charset.StandardCharsets;
 import java.util.function.Consumer;
 import org.slf4j.Logger;
@@ -22,7 +21,8 @@ public class JsonRpcIoHandler implements Runnable, Closeable {
     private static final Logger log = LoggerFactory.getLogger(JsonRpcIoHandler.class);
 
     private final InputStream input;
-    private final PrintStream out;
+    private final OutputStream out;
+    private final Object writeLock = new Object();
     private final boolean logEvents;
     private final Logger trafficLog;
     private final Consumer<String> messageHandler;
@@ -38,7 +38,7 @@ public JsonRpcIoHandler(
         this.input = input;
         this.logEvents = logEvents;
         this.messageHandler = messageHandler;
-        this.out = new PrintStream(output, true, StandardCharsets.UTF_8);
+        this.out = output;
         this.trafficLog = getOrDefault(logger, McpLoggers.traffic());
     }
 
@@ -68,16 +68,28 @@ public void run() {
     }
 
     public void submit(String message) throws IOException {
+        if (closed) {
+            throw new IOException("JsonRpcIoHandler is closed");
+        }
         if (logEvents) {
             trafficLog.debug("> {}", message);
         }
-        out.println(message);
+        byte[] bytes = (message + System.lineSeparator()).getBytes(StandardCharsets.UTF_8);
+        synchronized (writeLock) {
+            if (closed) {
+                throw new IOException("JsonRpcIoHandler is closed");
+            }
+            out.write(bytes);
+            out.flush();
+        }
     }
 
     @Override
     public void close() throws IOException {
         closed = true;
-        out.close();
-        input.close();
+        try (input;
+                out) {
+            // Close out before input so the reader thread unblocks cleanly on Windows.
+        }
     }
 }
```

**File**: `langchain4j-mcp/src/test/java/dev/langchain4j/mcp/client/transport/stdio/StdioMcpTransportTest.java` (modified, +62/-7)
```diff
@@ -9,12 +9,18 @@
 import static org.mockito.Mockito.verify;
 
 import dev.langchain4j.mcp.client.transport.McpOperationHandler;
+import dev.langchain4j.mcp.protocol.McpPingRequest;
 import java.io.IOException;
 import java.net.URISyntaxException;
 import java.nio.file.Files;
 import java.nio.file.Path;
+import java.util.Collections;
 import java.util.List;
 import java.util.Map;
+import java.util.concurrent.CompletableFuture;
+import java.util.concurrent.ConcurrentHashMap;
+import java.util.concurrent.CountDownLatch;
+import java.util.concurrent.ExecutionException;
 import java.util.concurrent.ExecutorService;
 import java.util.concurrent.Executors;
 import java.util.concurrent.TimeUnit;
@@ -93,16 +99,17 @@ void should_fail_to_start_with_invalid_working_directory(String kind, @TempDir P
 
     private static StdioMcpTransport.Builder workingDirectoryProcessBuilder(ExecutorService executorService)
             throws URISyntaxException {
+        return javaProcessBuilder(executorService, WorkingDirectoryProcess.class);
+    }
+
+    private static StdioMcpTransport.Builder javaProcessBuilder(ExecutorService executorService, Class<?> mainClass)
+            throws URISyntaxException {
         String javaExecutable = System.getProperty("os.name").startsWith("Windows") ? "java.exe" : "java";
         Path java = Path.of(System.getProperty("java.home"), "bin", javaExecutable);
-        Path testClasses = Path.of(WorkingDirectoryProcess.class
-                .getProtectionDomain()
-                .getCodeSource()
-                .getLocation()
-                .toURI());
+        Path testClasses = Path.of(
+                mainClass.getProtectionDomain().getCodeSource().getLocation().toURI());
         return new StdioMcpTransport.Builder()
-                .command(List.of(
-                        java.toString(), "-cp", testClasses.toString(), WorkingDirectoryProcess.class.getName()))
+                .command(List.of(java.toString(), "-cp", testClasses.toString(), mainClass.getName()))
                 .executorService(executorService);
     }
 
@@ -114,6 +121,54 @@ public static void main(String[] args) throws IOException {
         }
     }
 
+    public static class ExitingProcess {
+        public static void main(String[] args) {}
+    }
+
+    @Test
+    void send_request_should_fail_fast_when_subprocess_has_already_exited() throws Exception {
+        ExecutorService executorService = Executors.newCachedThreadPool();
+        Map<Long, CompletableFuture<String>> pending = new ConcurrentHashMap<>();
+        try (StdioMcpTransport transport =
+                javaProcessBuilder(executorService, ExitingProcess.class).build()) {
+            CountDownLatch exitHandled = new CountDownLatch(1);
+            McpOperationHandler messageHandler =
+                    new McpOperationHandler(
+                            pending,
+                            Collections::emptyList,
+                            transport,
+                            msg -> {},
+                            () -> {},
+                            () -> {},
+                            () -> {},
+                            uri -> {},
+                            null,
+                            () -> {},
+                            () -> {},
+                            (id, reason) -> {},
+                            (id, message) -> {}) {
+                        @Override
+                        public synchronized void cancelAllPendingOperations(String reason) {
+                            super.cancelAllPendingOperations(reason);
+                            exitHandled.countDown();
+                        }
+                    };
+
+            transport.start(messageHandler);
+            Process process = transport.getProcess();
+            assertThat(process.waitFor(5, TimeUnit.SECONDS)).isTrue();
+            assertThat(exitHandled.await(5, TimeUnit.SECONDS)).isTrue();
+
+            CompletableFuture<String> future = transport.sendRequest(new McpPingRequest(1L));
+
+            assertThatThrownBy(() -> future.get(5, TimeUnit.SECONDS))
+                    .isInstanceOf(ExecutionException.class)
+                    .hasCauseInstanceOf(IOException.class);
+        } finally {
+            executorService.shutdownNow();
+        }
+    }
+
     /**
      * When {@link StdioMcpTransport#start} is called again (as happens during reconnection triggered
      * by the health check), the previous subprocess must be destroyed instead of leaked.
```

**File**: `langchain4j-mcp/src/test/java/dev/langchain4j/mcp/transport/stdio/JsonRpcIoHandlerTest.java` (modified, +117/-0)
```diff
@@ -2,11 +2,13 @@
 
 import static java.nio.charset.StandardCharsets.UTF_8;
 import static org.assertj.core.api.Assertions.assertThat;
+import static org.assertj.core.api.Assertions.assertThatThrownBy;
 
 import java.io.ByteArrayInputStream;
 import java.io.ByteArrayOutputStream;
 import java.io.IOException;
 import java.io.InputStream;
+import java.io.OutputStream;
 import java.util.ArrayList;
 import java.util.List;
 import java.util.concurrent.CountDownLatch;
@@ -125,6 +127,121 @@ void should_stop_reading_after_close() throws Exception {
         assertThat(thread.isAlive()).isFalse();
     }
 
+    @Test
+    void should_propagate_io_exception_when_output_stream_fails_on_submit() {
+        ByteArrayInputStream in = new ByteArrayInputStream(new byte[0]);
+        OutputStream failingOut = new OutputStream() {
+            @Override
+            public void write(int b) throws IOException {
+                throw new IOException("Broken pipe");
+            }
+
+            @Override
+            public void write(byte[] b, int off, int len) throws IOException {
+                throw new IOException("Broken pipe");
+            }
+        };
+        JsonRpcIoHandler handler = new JsonRpcIoHandler(in, failingOut, ignored -> {}, false);
+
+        assertThatThrownBy(() -> handler.submit("{\"x\":1}"))
+                .isInstanceOf(IOException.class)
+                .hasMessage("Broken pipe");
+    }
+
+    @Test
+    void should_propagate_io_exception_when_output_stream_flush_fails_on_submit() {
+        ByteArrayInputStream in = new ByteArrayInputStream(new byte[0]);
+        OutputStream failingFlushOut = new OutputStream() {
+            @Override
+            public void write(int b) {}
+
+            @Override
+            public void flush() throws IOException {
+                throw new IOException("Broken pipe");
+            }
+        };
+        JsonRpcIoHandler handler = new JsonRpcIoHandler(in, failingFlushOut, ignored -> {}, false);
+
+        assertThatThrownBy(() -> handler.submit("{\"x\":1}"))
+                .isInstanceOf(IOException.class)
+                .hasMessage("Broken pipe");
+    }
+
+    @Test
+    void should_throw_io_exception_when_submitting_after_close() throws Exception {
+        ByteArrayInputStream in = new ByteArrayInputStream(new byte[0]);
+        ByteArrayOutputStream out = new ByteArrayOutputStream();
+        JsonRpcIoHandler handler = new JsonRpcIoHandler(in, out, ignored -> {}, false);
+        handler.close();
+
+        assertThatThrownBy(() -> handler.submit("{\"x\":1}"))
+                .isInstanceOf(IOException.class)
+                .hasMessage("JsonRpcIoHandler is closed");
+        assertThat(out.toByteArray()).isEmpty();
+    }
+
+    @Test
+    void should_still_close_input_when_closing_output_throws() throws Exception {
+        BlockingInputStream in = new BlockingInputStream();
+        OutputStream failingCloseOut = new OutputStream() {
+            @Override
+            public void write(int b) {}
+
+            @Override
+            public void close() throws IOException {
+                throw new IOException("Broken pipe");
+            }
+        };
+        JsonRpcIoHandler handler = new JsonRpcIoHandler(in, failingCloseOut, ignored -> {}, false);
+
+        Thread thread = new Thread(handler);
+        thread.setDaemon(true);
+        thread.start();
+        assertThat(in.readStarted.await(1, TimeUnit.SECONDS)).isTrue();
+
+        assertThatThrownBy(handler::close).isInstanceOf(IOException.class).hasMessage("Broken pipe");
+        thread.join(1000);
+
+        assertThat(thread.isAlive()).isFalse();
+    }
+
+    @Test
+    void should_close_output_before_input_and_suppress_secondary_close_exception() {
+        List<String> closeOrder = new ArrayList<>();
+        InputStream failingIn = new InputStream() {
+            @Override
+            public int read() {
+                return -1;
+            }
+
+            @Override
+            public void close() throws IOException {
+                closeOrder.add("in");
+                throw new IOException("in failed");
+            }
+        };
+        OutputStream failingOut = new OutputStream() {
+            @Override
+            public void write(int b) {}
+
+            @Override
+            public void close() throws IOException {
+                closeOrder.add("out");
+                throw new IOException("out failed");
+            }
+        };
+        JsonRpcIoHandler handler = new JsonRpcIoHandler(failingIn, failingOut, ignored -> {}, false);
+
+        assertThatThrownBy(handler::close)
+                .isInstanceOf(IOException.class)
+                .hasMessage("out failed")
+                .satisfies(error -> assertThat(error.getSuppressed())
+                        .singleElement()
+                        .isInstanceOf(IOException.class)
+                        .satisfies(suppressed -> assertThat(suppressed).hasMessage("in failed")));
+        ass
```

---

### Incident Patch 2: `ebf7a0a8` (2026-12-17)
**Commit Message**: fix: Do not execute tool calls of a response cut off by the output token limit (#7340)

## Issue
Closes #7169

## Change
When a model response ends with `FinishReason.LENGTH` and contains tool
calls, the arguments can be missing or incomplete (for example, cut
right after the tool name), and tool calls the model meant to make can
be missing. AI Services executed those calls anyway, running application
code on input the model never completed, and then stored the truncated
message in the chat memory.

Now the synchronous, asynchronous, `TokenStream` and reactive tool loops
refuse **all** tool calls of such a response and fail with the new
`ResponseTruncatedException` ("The model's response was cut off by the
output token limit ... Give the chat model a higher output token
limit."). The exception carries the cut-off `ChatResponse`
(`chatResponse()`). The check runs **before** the model's message is
added to the chat memory, so the memory is never left with a tool call
that has no result (providers reject such a history).

- `ResponseTruncatedException` (new, `langchain4j-core`, extends
`LangChain4jException`).
- `ToolService.truncatedToolCallsError(ChatResponse, boolean)`: one
shared 

**File**: `docs/docs/tutorials/non-blocking.md` (modified, +3/-2)
```diff
@@ -272,8 +272,9 @@ back before the caller receives the error.
 
 ### Event ordering
 
-On the reactive path a tool starts as soon as its `CompleteToolCallEvent` is emitted, so it overlaps the rest of
-the round. A round's `BeforeToolExecutionEvent` / `AfterToolExecutionEvent` may therefore arrive **before** that
+On the reactive path a tool starts while the round is still streaming: once the `CompleteToolCallEvent` of the next
+tool call is emitted, or, for the last tool call, once the round's response is complete (the output token limit can
+still cut off the last call until then). So it overlaps the rest of the round. A round's `BeforeToolExecutionEvent` / `AfterToolExecutionEvent` may therefore arrive **before** that
 round's `IntermediateResponseEvent`. Treat `IntermediateResponseEvent` as a per-round marker, not as a barrier
 that all of the round's tool events precede. The callback-based `TokenStream` always reports the intermediate
 response first.
```

**File**: `docs/docs/tutorials/observability.md` (modified, +1/-1)
```diff
@@ -37,7 +37,7 @@ The following types of events are currently available:
 | [`AiServiceCancelledEvent`](https://github.com/langchain4j/langchain4j/blob/main/langchain4j-core/src/main/java/dev/langchain4j/observability/api/event/AiServiceCancelledEvent.java) | Invoked when an invocation is cancelled before it completes: the returned `CompletableFuture` or `Flow.Publisher` subscription is cancelled, `TokenStream.cancel()` is called, or `StreamingHandle.cancel()` is called from a `TokenStream` callback that receives a context, such as `onPartialResponseWithContext` (see [Streaming Cancellation](/tutorials/ai-services#streaming-cancellation)). It means that cancellation was requested: the model provider or a tool may still finish work that was already running. A cancelled invocation receives neither an `AiServiceCompletedEvent` nor an `AiServiceErrorEvent`. No token usage is reported for a request that was cancelled, although the provider may still bill for it. Experimental. |
 | [`AiServiceInvocationSummaryEvent`](https://github.com/langchain4j/langchain4j/blob/main/langchain4j-core/src/main/java/dev/langchain4j/observability/api/event/AiServiceInvocationSummaryEvent.java) | Invoked once per AiService invocation, after its [`AiServiceCompletedEvent`](https://github.com/langchain4j/langchain4j/blob/main/langchain4j-core/src/main/java/dev/langchain4j/observability/api/event/AiServiceCompletedEvent.java), [`AiServiceErrorEvent`](https://github.com/langchain4j/langchain4j/blob/main/langchain4j-core/src/main/java/dev/langchain4j/observability/api/event/AiServiceErrorEvent.java) or [`AiServiceCancelledEvent`](https://github.com/langchain4j/langchain4j/blob/main/langchain4j-core/src/main/java/dev/langchain4j/observability/api/event/AiServiceCancelledEvent.java).<br/><br/>Contains every event fired during that invocation, in the order they were fired, so the whole invocation can be inspected in one place. This includes the `AiServiceInvocationSummaryEvent`s of AI Services called from that invocation (for example from a tool). See [Listening for the whole invocation](#listening-for-the-whole-invocation) for details.                                                                                   |
 | [`ToolExecutedEvent`](https://github.com/langchain4j/langchain4j/blob/main/langchain4j-core/src/main/java/dev/langchain4j/observability/api/event/ToolExecutedEvent.java)                           | Invoked when a tool invocation has completed. It is important to note that this can be invoked multiple times within a single LLM invocation.<br/><br/>Contains information about the tool request and result, and whether the tool execution failed (`isError()`, which throws an `UnsupportedOperationException` if the integration that created the event does not report it; AI Services created with `AiServices` always report it, but code that reads events reflectively, such as a JSON serializer, fails on events from an integration that does not).<br/><br/>Also fired, with `isError()` returning `true`, when a tool error fails the AI Service invocation (for example with `ToolExecutionErrorHandler.failInvocation()`). The result is then the error text, which is not sent to the LLM, and an [`AiServiceErrorEvent`](https://github.com/langchain4j/langchain4j/blob/main/langchain4j-core/src/main/java/dev/langchain4j/observability/api/event/AiServiceErrorEvent.java) follows.                                                                                                                                                                                                                                                                                                                                                                                                                |
-| [`ToolCompensatedEvent`](https://github.com/langchain4j/langchain4j/blob/main/langchain4j-core/src/main/java/dev/langchain4j/observability/api/event/ToolCompensatedEvent.java)                           | Invoked when a tool that had already completed is compensated (rolled back), because another tool call failed, a [tool guardrail](/tutorials/tool-guardrails#compensation) rejected a call or a result, or the invocation was cancelled (see [Compensating Tool Actions](/tutorials/tools#compensating-tool-actions)). Experimental.<br/><br/>Contains the tool request and its result from before the rollback (after the [tool guardrails](/tutorials/tool-guardrails#observability), like `ToolExecutedEvent`), the reason for compensation (`CompensationReason`: `TOOL_EXECUTION_FAILED`, `TOOL_INPUT_GUARDRAIL_FAILED`, `TOOL_OUTPUT_GUARDRAIL_FAILED` or `INVOCATION_CANCELLED`) and, when the compensating action failed, its error (`compensationError()`).<br/><br/>The `ToolCompensatedEvent`s of a rollback after a cancellation can be fired after the `AiServiceCancelledEvent`. They are then not part of the `AiServiceInvocationSummaryEvent` of the invocation, so register a `ToolCompensatedEventListener` to 
```

**File**: `docs/docs/tutorials/tool-guardrails.md` (modified, +2/-2)
```diff
@@ -1011,8 +1011,8 @@ the responses of the LLM.
 :::
 
 The tool execution events carry the request as the tool was executed with it, so after an input rewrite they carry
-the **rewritten** request. One exception: an AI Service that returns a `Flow.Publisher` starts a tool as soon as the
-streaming model announces its call. If the final response of the model gives that call another id or other arguments,
+the **rewritten** request. One exception: an AI Service that returns a `Flow.Publisher` starts a tool while the
+streaming model is still streaming its response. If the final response of the model gives that call another id or other arguments,
 the events carry the call of the final response, which the chat memory also keeps, while the
 [compensating action](#compensation) gets the request the tool ran with. The events also carry the **guarded** result,
 the one the LLM sees:
```

**File**: `docs/docs/tutorials/tools.md` (modified, +27/-2)
```diff
@@ -1068,8 +1068,11 @@ the `Executor` is **_not_** used to avoid wasting resources.
 #### When using `StreamingChatModel`:
 - When the LLM calls multiple tools, they are executed concurrently in separate threads
 using the `Executor`.
-Each tool is executed as soon as `StreamingChatResponseHandler.onCompleteToolCall(CompleteToolCall)`
-is called, without waiting for other tools or for the response streaming to complete.
+Each tool is executed without waiting for other tools or for the response streaming to complete:
+once `StreamingChatResponseHandler.onCompleteToolCall(CompleteToolCall)` is called for the next tool call,
+or, for the last tool call, once the response is complete.
+The last tool call waits for the complete response because the output token limit can still cut it off
+(see [Responses Cut Off by the Output Token Limit](#responses-cut-off-by-the-output-token-limit)).
 - When the LLM calls a single tool, it is executed in a separate thread using the `Executor`.
 We cannot execute it in the same thread because, at that point,
 we do not yet know how many tools the LLM will call.
@@ -2165,6 +2168,26 @@ If saving these results fails, the error from the `ChatMemory` is added as a sup
 and some or all of these tool calls are left without a result, so the LLM provider can reject the next call in that
 conversation.
 
+#### Responses Cut Off by the Output Token Limit
+
+If the response of the LLM is cut off by the output token limit (finish reason `LENGTH`) while it requests tool calls,
+the arguments of those calls can be missing or incomplete, and calls the LLM meant to make can be missing.
+The AI Service does not execute the tool calls of such a response.
+It fails with a `ResponseTruncatedException` instead, and the tool calls are not added to the chat memory.
+The exception carries the cut-off response, which you get with `chatResponse()`.
+To avoid it, give the chat model a higher output token limit (for example, `maxOutputTokens`).
+
+In the reactive mode, and in the `TokenStream` mode with `executeToolsConcurrently()`, tools start
+while the response is still streaming, before the finish reason is known.
+The AI Service holds back the latest tool call until the LLM completes the next one or the response is complete,
+so a tool call that was cut off is never executed.
+But tool calls that the LLM completed before the response was cut off can already have run.
+In this case, the message of the exception says so, and the AI Service waits for these tools to end before it fails.
+If [compensation on tool errors](#compensating-tool-actions) is enabled, the AI Service also rolls back
+the ones that succeeded and declare a compensating action, with the reason `RESPONSE_TRUNCATED`.
+The tools of the earlier tool-calling rounds are kept.
+If one of these tools failed, the rollback works as for any other tool error.
+
 ### Compensating Tool Actions
 
 When an AI Service uses multiple tools to accomplish a task, a failure in one tool
@@ -2176,6 +2199,8 @@ account due to insufficient funds, leaving the recipient with extra money.
 To handle this, you can enable **compensation on tool errors**. When enabled,
 if a tool call fails or the call to the AI Service is cancelled, all the tool calls of that AI Service call
 that succeeded and declare a compensating action are automatically undone in reverse order.
+Tools that ran for a response that was cut off by the output token limit are undone too
+(see [Responses Cut Off by the Output Token Limit](#responses-cut-off-by-the-output-token-limit)).
 
 #### Declaring Compensating Actions with `@CompensateFor`
 
```

**File**: `langchain4j-core/src/main/java/dev/langchain4j/exception/ResponseTruncatedException.java` (added, +43/-0)
```diff
@@ -0,0 +1,43 @@
+package dev.langchain4j.exception;
+
+import static dev.langchain4j.internal.ValidationUtils.ensureNotNull;
+
+import dev.langchain4j.model.chat.response.ChatResponse;
+import dev.langchain4j.model.output.FinishReason;
+
+/**
+ * Thrown when a response of the model was cut off by the output token limit ({@link FinishReason#LENGTH}) and
+ * therefore cannot be used safely.
+ * <p>
+ * For example, AI Services throw it when such a response requests tool calls: the arguments of a cut-off tool call can
+ * be missing or incomplete, and tool calls the model meant to make can be missing, so none of them is executed.
+ * <p>
+ * To avoid it, give the chat model a higher output token limit (for example {@code maxOutputTokens}) and try again.
+ * The cut-off response is available from {@link #chatResponse()}.
+ *
+ * @since 1.26.0
+ */
+public class ResponseTruncatedException extends LangChain4jException {
+
+    private final ChatResponse chatResponse;
+
+    /**
+     * Creates the exception.
+     *
+     * @param message      the detail message
+     * @param chatResponse the response that was cut off
+     */
+    public ResponseTruncatedException(String message, ChatResponse chatResponse) {
+        super(message);
+        this.chatResponse = ensureNotNull(chatResponse, "chatResponse");
+    }
+
+    /**
+     * Returns the response that was cut off by the output token limit.
+     *
+     * @return the cut-off response, never {@code null}
+     */
+    public ChatResponse chatResponse() {
+        return chatResponse;
+    }
+}
```

**File**: `langchain4j-core/src/main/java/dev/langchain4j/observability/api/event/CompensationReason.java` (modified, +14/-1)
```diff
@@ -46,5 +46,18 @@ public enum CompensationReason {
      *
      * @since 1.25.0
      */
-    TOOL_OUTPUT_GUARDRAIL_FAILED
+    TOOL_OUTPUT_GUARDRAIL_FAILED,
+
+    /**
+     * The response of the model was cut off by the output token limit while it requested tool calls, so the AI Service
+     * refused its tool calls and failed the invocation with a {@code ResponseTruncatedException}. In the modes that
+     * start a tool while the response is still streaming (a {@code TokenStream} with concurrent tool execution, or an
+     * AI Service that returns a {@code Flow.Publisher}), the complete tool calls of the response can already have run:
+     * this tool was one of them and had executed successfully, so it was rolled back (or its rollback was attempted,
+     * when the compensating action failed). The tools of the earlier tool-calling rounds are kept. When a tool of the
+     * cut-off response failed, the reason is the one of that failure instead.
+     *
+     * @since 1.26.0
+     */
+    RESPONSE_TRUNCATED
 }
```

**File**: `langchain4j/src/main/java/dev/langchain4j/service/AiServiceStreamingEventPublisher.java` (modified, +143/-30)
```diff
@@ -23,6 +23,7 @@
 import dev.langchain4j.agent.tool.ToolSpecification;
 import dev.langchain4j.data.message.AiMessage;
 import dev.langchain4j.data.message.ChatMessage;
+import dev.langchain4j.exception.ResponseTruncatedException;
 import dev.langchain4j.guardrail.ChatExecutor;
 import dev.langchain4j.guardrail.GuardrailRequestParams;
 import dev.langchain4j.guardrail.OutputGuardrailRequest;
@@ -90,7 +91,9 @@
  * publisher round by round, mapping each low-level {@link ChatModelStreamingEvent} to the corresponding high-level
  * {@link AiServiceStreamingEvent} as it arrives ({@link PartialThinkingEvent}, {@link PartialResponseEvent},
  * {@link PartialToolCallEvent}, {@link CompleteToolCallEvent}). When a round requests tools, each tool is started
- * <b>eagerly</b> as soon as its {@link CompleteToolCallEvent} is emitted - executed without blocking via
+ * <b>eagerly</b>, while the round is still streaming: once the {@link CompleteToolCallEvent} of the next tool call is
+ * emitted, or, for the last tool call, once the round's response is complete and was not cut off by the output token
+ * limit - executed without blocking via
  * {@link dev.langchain4j.service.tool.ToolExecutor#executeAsync(ToolExecutionRequest, InvocationContext)}
  * (emitting {@link BeforeToolExecutionEvent} and {@link AfterToolExecutionEvent} as they happen) - and the round's
  * {@link ChatResponse} is emitted as an {@link IntermediateResponseEvent} once the round's stream completes, after
@@ -104,7 +107,7 @@
  * {@link FinalResponseEvent} carries it. Consumers must therefore rely on {@link FinalResponseEvent} for the
  * answer whenever output guardrails may be present, rather than concatenating {@link PartialResponseEvent}s.
  * <p>
- * <b>Event ordering.</b> Because tools start eagerly on their {@link CompleteToolCallEvent} (a latency
+ * <b>Event ordering.</b> Because tools start eagerly, before the round's stream completes (a latency
  * optimization: a tool overlaps the streaming of the round's remaining tokens and of any later tool calls), a
  * round's {@link BeforeToolExecutionEvent} / {@link AfterToolExecutionEvent} may be emitted <i>before</i> that
  * round's {@link IntermediateResponseEvent}. Treat {@link IntermediateResponseEvent} as a per-round marker
@@ -400,7 +403,8 @@ private void startRound(
             StartedRound startedRound = new StartedRound(
                     context.toolService.startRound(
                             currentToolContext, invocationContext, context.eventListenerRegistrar, cancellation),
-                    startedTools);
+                    startedTools,
+                    new AtomicReference<>());
             underAccumulatorLock(() -> {
                 startedRoundTools.set(startedRound);
                 return null;
@@ -445,29 +449,11 @@ private void handleNext(ChatModelStreamingEvent event) {
                         if (decidesToolCalls) {
                             return;
                         }
-                        ToolExecutionRequest toolRequest = completeToolCall.toolExecutionRequest();
-                        int index = completeToolCall.index();
-                        // registered before it starts, so that a cancellation waits for it, also when the
-                        // executor runs it inline; a position announced twice is started once
-                        CompletableFuture<Void> start = new CompletableFuture<>();
-                        CompletableFuture<ToolExecutionResult> startedTool =
-                                start.thenCompose(ignored -> startedRound
-                                        .round()
-                                        .startTool(
-                                                index,
-                                                toolRequest,
-                                                Loop.this::emitBeforeToolExecution,
-                                                Loop.this::emitAfterToolExecution,
-                                                toolExecutor));
-                        boolean registered = underAccumulatorLock(() -> {
-                            boolean isCurrentRound =
-                                    !tube.cancelled() && (startedRoundTools.get() == startedRound);
-                            return isCurrentRound
-                                    && startedTools.putIfAbsent(index, new StartedCall(index, toolRequest, startedTool))
-                                            == null;
-                        });
-                        if (registered) {
-                            start.complete(null);
+                        // the latest announced call may have been cut off by the output token limit: it starts once
+                        // the next call is announced, or once the response shows that it was not cut off
+                        CompleteToolCall previous = startedRound.heldBackCall().getAndSet(completeToolCall);
+                        if (previous
```

**File**: `langchain4j/src/main/java/dev/langchain4j/service/AiServiceStreamingResponseHandler.java` (modified, +63/-1)
```diff
@@ -18,6 +18,7 @@
 import dev.langchain4j.agent.tool.ToolExecutionRequest;
 import dev.langchain4j.data.message.AiMessage;
 import dev.langchain4j.data.message.ChatMessage;
+import dev.langchain4j.exception.ResponseTruncatedException;
 import dev.langchain4j.data.message.ToolExecutionResultMessage;
 import dev.langchain4j.guardrail.ChatExecutor;
 import dev.langchain4j.guardrail.GuardrailRequestParams;
@@ -57,6 +58,7 @@
 import java.util.Set;
 import java.util.concurrent.CancellationException;
 import java.util.concurrent.CompletableFuture;
+import java.util.concurrent.CompletionException;
 import java.util.concurrent.ConcurrentHashMap;
 import java.util.concurrent.ConcurrentLinkedQueue;
 import java.util.concurrent.ExecutionException;
@@ -130,6 +132,7 @@ class AiServiceStreamingResponseHandler implements StreamingChatResponseHandler
     private static final StreamingHandle CANCELLATION_UNSUPPORTED = new CancellationUnsupportedStreamingHandle();
 
     private final Queue<StartedTool> startedTools = new ConcurrentLinkedQueue<>();
+    private volatile @Nullable CompleteToolCall heldBackCall;
     private final Set<Integer> announcedPositions = ConcurrentHashMap.newKeySet();
     private final ToolExecutionRound toolRound;
     private final @Nullable List<CompensableToolExecution> compensableExecutions;
@@ -317,7 +320,21 @@ public void onPartialToolCall(PartialToolCall partialToolCall, PartialToolCallCo
     @Override
     public void onCompleteToolCall(CompleteToolCall completeToolCall) {
         if ((toolExecutor != null) && !decidesToolCalls) {
-            startConcurrently(completeToolCall.index(), completeToolCall.toolExecutionRequest());
+            // the latest announced call may have been cut off by the output token limit: it starts once the next call
+            // is announced, or once the response shows that it was not cut off
+            CompleteToolCall previous = heldBackCall;
+            heldBackCall = completeToolCall;
+            if (previous != null) {
+                startConcurrently(previous.index(), previous.toolExecutionRequest());
+            }
+        }
+    }
+
+    private void startHeldBackCall() {
+        CompleteToolCall held = heldBackCall;
+        if (held != null) {
+            heldBackCall = null;
+            startConcurrently(held.index(), held.toolExecutionRequest());
         }
     }
 
@@ -586,6 +603,23 @@ private void processCompleteResponse(ChatResponse chatResponse) {
                     context.toolService.maxToolCallingRoundTrips());
         }
 
+        if (!resumed) {
+            ResponseTruncatedException truncatedToolCalls =
+                    ToolService.truncatedToolCallsError(chatResponse, !startedTools.isEmpty());
+            if (truncatedToolCalls != null) {
+                if (startedTools.isEmpty()) {
+                    throw truncatedToolCalls;
+                }
+                CompletableFuture<?> ended = CompletableFuture.allOf(startedTools.stream()
+                                .map(StartedTool::execution)
+                                .toArray(CompletableFuture<?>[]::new))
+                        .handle((ignored, ignoredError) -> null);
+                continueProcessing(ended, () -> failTruncatedRound(truncatedToolCalls));
+                return;
+            }
+            startHeldBackCall();
+        }
+
         boolean decided = resumed;
         if (!resumed) {
             Optional<ToolCallPolicy> policy = (decidesToolCalls && aiMessage.hasToolExecutionRequests())
@@ -633,6 +667,34 @@ private void processCompleteResponse(ChatResponse chatResponse) {
         processToolCallsOrComplete(chatResponse, aiMessage, decided);
     }
 
+    /**
+     * Fails the invocation with {@code error} once the tools that started while the response streamed have ended,
+     * after they are settled: see {@link ToolService#settleTruncatedRoundAsync}. When the invocation was cancelled in
+     * the meantime, they are rolled back as after any other cancellation, and nothing is delivered.
+     */
+    private void failTruncatedRound(ResponseTruncatedException error) {
+        ToolExecutionRound.Outcome round = toolRound.completeAsync().join();
+        if (roundCancelled()) {
+            compensateOnCancellation(round, round.requests());
+            return;
+        }
+        try {
+            context.toolService
+                    .settleTruncatedRoundAsync(
+                            toolRound, round, error, compensableExecutions, getMemory(), null, null)
+                    .join();
+        } catch (CompletionException settleFailure) {
+            Throwable cause = unwrapCompletionException(settleFailure);
+            if (cause != error) {
+                error.addSuppressed(cause);
+            }
+        }
+        if (rolledBackOnCancellation()) {
+            return;
+        }
+        throw error;
+    }
+
     /**
      * After the policy decided about the calls of the response: suspends, fails the ro
```

---

### Incident Patch 3: `f8ab2937` (2026-12-17)
**Commit Message**: Anthropic: send thinking turns back exactly as returned, fix text joining (#7620)

## Issues

Fixes #7342
Fixes #7172

## Change

**Assistant messages with thinking are sent back exactly as the API
returned them.**
Newer Claude models can return several thinking blocks in one response,
for example one before and one after a web search, or one before each
tool call. Each thinking signature also covers everything before it: the
system message, the tools, earlier messages and the earlier blocks of
the same message. The API therefore requires such a message to be sent
back unchanged: the same blocks, in the same order. Until now
`AiMessage` kept only the joined thinking text and the joined
signatures, so a response with more than one thinking block, server tool
blocks or citations could not be sent back correctly. Depending on the
model, the API then returned HTTP 400 or used stale reasoning.

When `returnThinking` is enabled and the response contains thinking, all
blocks of the response are now stored in full in
`AiMessage.attributes()` under the `"content_blocks"` key, as a list of
plain maps: thinking and redacted thinking with their signatures, text
with citations, tool calls, and 

**File**: `docs/docs/integrations/language-models/anthropic.md` (modified, +49/-4)
```diff
@@ -269,6 +269,8 @@ for (AnthropicServerToolResult result : results) {
 ```
 
 This is disabled by default to avoid storing potentially large data in ChatMemory.
+Please note that with `returnThinking` enabled, a response with thinking also stores its server tool results
+in the `"content_blocks"` attribute, because they are needed to send the thinking back (see [Thinking](#thinking)).
 
 ## Skills
 
@@ -638,7 +640,8 @@ tools and [individual messages](#caching-individual-messages) instead.
 `UserMessage`, `AiMessage`, and `ToolExecutionResultMessage` can each be marked for caching by setting
 the `cache_control` attribute to `ephemeral`. The cache control marker is automatically applied to the
 last content block of the message (for `ToolExecutionResultMessage`, this is the `tool_result` block
-itself).
+itself). For an `AiMessage`, it is applied to the last text or tool call block,
+so it is not applied when the message has neither.
 
 `UserMessage` exposes a mutable attributes map:
 
@@ -648,13 +651,16 @@ userMessage.attributes().put("cache_control", "ephemeral");
 ```
 
 `AiMessage` and `ToolExecutionResultMessage` carry an immutable attributes map, so set it via
-`toBuilder()`. To cache a conversation that grows on every turn, such as an agentic tool-execution loop,
+`toBuilder()`. Copy the existing attributes of an `AiMessage`, because they can hold the
+[thinking blocks](#thinking) that must be sent back. To cache a conversation that grows on every turn, such as an agentic tool-execution loop,
 [automatic caching](#automatic-caching) is simpler, because no message needs to be marked.
 Marking individual messages is useful when you need control over where the cache breakpoints are.
 
 ```java
+Map<String, Object> attributes = new HashMap<>(someAiMessage.attributes());
+attributes.put("cache_control", "ephemeral");
 AiMessage aiMessage = someAiMessage.toBuilder()
-        .attributes(Map.of("cache_control", "ephemeral"))
+        .attributes(attributes)
         .build();
 
 ToolExecutionResultMessage toolExecutionResultMessage = someToolExecutionResultMessage.toBuilder()
@@ -745,11 +751,46 @@ It is controlled by the following parameters:
 - `returnThinking`: controls whether to return thinking (if available) inside `AiMessage.thinking()`
   and whether to invoke `StreamingChatResponseHandler.onPartialThinking()` and `TokenStream.onPartialThinking()`
   callbacks when using `AnthropicStreamingChatModel`.
-  Disabled by default. If enabled, thinking signatures will also be stored and returned inside the `AiMessage.attributes()`.
+  Disabled by default. If enabled, the content blocks needed to send the thinking back are also stored inside `AiMessage.attributes()` (see below).
   Please note that `AiMessage.thinking()` stays empty when the API returns no thinking text, see `thinkingDisplay` above.
 - `sendThinking`: controls whether to send thinking and signatures stored in `AiMessage` to the LLM in follow-up requests.
 Enabled by default.
 
+A response can contain several thinking blocks, for example one before and one after a web search.
+The Anthropic API requires each assistant message with thinking to be sent back exactly as it was returned:
+the same blocks, in the same order, with the same content.
+When `returnThinking` is enabled and the response contains thinking, all blocks of the response are stored in
+`AiMessage.attributes()` under the `"content_blocks"` key, as a list of plain maps, so that they survive
+chat memory serialization. This includes thinking blocks with their signatures, redacted thinking blocks
+with their encrypted data, text blocks with their citations, tool calls, and server tool calls with their results
+(for example, a web search).
+Because of this, such messages take more space in chat memory, especially when they contain web search results.
+Server tool results are stored there even when `returnServerToolResults` is disabled,
+because they are needed to send the thinking back.
+
+With `sendThinking` enabled, a message with the `"content_blocks"` attribute is sent back exactly as stored,
+as long as its text, thinking and tool calls were not changed.
+If one of them was changed after the response was received (for example, the text was rewritten before it was stored),
+the message is sent with its current text and tool calls, but without its thinking and without server tool blocks.
+The same happens when a stored thinking block has no signature.
+For a message without the `"content_blocks"` attribute (for example, one that comes from another provider),
+`AiMessage.thinking()` is sent only together with the signature from the `"thinking_signature"` attribute,
+because the Anthropic API rejects thinking without a signature.
+
+Each thinking signature also covers everything that came before it in the conversation:
+the system message, the tools and all earlier messages.
+If an earlier message is changed or removed, the thinking of the later messages is no longer valid.
+Depen
```

**File**: `langchain4j-anthropic/src/main/java/dev/langchain4j/model/anthropic/AnthropicBatchChatModel.java` (modified, +7/-0)
```diff
@@ -595,6 +595,9 @@ public Builder thinkingDisplay(String thinkingDisplay) {
          * <p>
          * Please note that {@link AiMessage#thinking()} stays empty when the API returns no thinking text,
          * which is the default for recent Claude models. See {@link #thinkingDisplay(String)}.
+         * <p>
+         * If enabled, the content blocks needed to send the thinking back in a follow-up request
+         * are also stored in {@link AiMessage#attributes()} under the {@code "content_blocks"} key.
          *
          * @param returnThinking whether to return thinking
          * @return {@code this}
@@ -610,6 +613,10 @@ public Builder returnThinking(Boolean returnThinking) {
          * inside {@link AiMessage#attributes()} under the key "server_tool_results".
          * <p>
          * Disabled by default to avoid returning potentially large data.
+         * <p>
+         * Please note that when {@link #returnThinking(Boolean)} is enabled, a response with thinking
+         * also stores its server tool results in the {@code "content_blocks"} attribute,
+         * because they are needed to send the thinking back. This option does not change that.
          *
          * @param returnServerToolResults whether to return server tool results
          * @return {@code this}
```

**File**: `langchain4j-anthropic/src/main/java/dev/langchain4j/model/anthropic/AnthropicChatModel.java` (modified, +18/-3)
```diff
@@ -453,6 +453,10 @@ public AnthropicChatModelBuilder serverTools(List<AnthropicServerTool> serverToo
          * Disabled by default to avoid polluting ChatMemory with potentially large data.
          * If enabled, server tool results will be stored as a {@code List<AnthropicServerToolResult>}
          * within the AiMessage attributes.
+         * <p>
+         * Please note that when {@link #returnThinking(Boolean)} is enabled, a response with thinking
+         * also stores its server tool results in the {@code "content_blocks"} attribute,
+         * because they are needed to send the thinking back. This option does not change that.
          *
          * @see #serverTools(List)
          */
@@ -673,7 +677,8 @@ public AnthropicChatModelBuilder thinkingDisplay(String thinkingDisplay) {
          * <p>
          * Disabled by default.
          * If enabled, the thinking text will be stored within the {@link AiMessage} and may be persisted.
-         * If enabled, thinking signatures will also be stored and returned inside the {@link AiMessage#attributes()}.
+         * If enabled, the content blocks needed to send the thinking back (see {@link #sendThinking(Boolean)})
+         * will also be stored and returned inside the {@link AiMessage#attributes()}.
          * <p>
          * Please note that {@link AiMessage#thinking()} stays empty when the API returns no thinking text,
          * which is the default for recent Claude models. See {@link #thinkingDisplay(String)}.
@@ -692,8 +697,18 @@ public AnthropicChatModelBuilder returnThinking(Boolean returnThinking) {
          * Controls whether to send thinking/reasoning text to the LLM in follow-up requests.
          * <p>
          * Enabled by default.
-         * If enabled, the contents of {@link AiMessage#thinking()} will be sent in the API request.
-         * If enabled, thinking signatures (inside the {@link AiMessage#attributes()}) will also be sent.
+         * If enabled, an {@link AiMessage} with thinking is sent back exactly as the API returned it:
+         * all its content blocks (thinking, text, tool calls, server tool calls and their results),
+         * in their original order.
+         * They are taken from the {@code "content_blocks"} attribute (see {@link AiMessage#attributes()})
+         * that is set when {@link #returnThinking(Boolean)} is enabled.
+         * If the text, thinking or tool calls of the message were changed after it was received,
+         * or a stored thinking block has no signature,
+         * the message is sent with its current text and tool calls, but without its thinking,
+         * because the API rejects changed thinking.
+         * For messages without the {@code "content_blocks"} attribute, {@link AiMessage#thinking()} is sent
+         * together with the signature from the {@code "thinking_signature"} attribute.
+         * A thinking block without a signature is not sent, because the API rejects it.
          *
          * @see #thinkingType(String)
          * @see #thinkingBudgetTokens(Integer)
```

**File**: `langchain4j-anthropic/src/main/java/dev/langchain4j/model/anthropic/AnthropicStreamingChatModel.java` (modified, +18/-3)
```diff
@@ -552,7 +552,8 @@ public AnthropicStreamingChatModelBuilder thinkingDisplay(String thinkingDisplay
          * <p>
          * Disabled by default.
          * If enabled, the thinking text will be stored within the {@link AiMessage} and may be persisted.
-         * If enabled, thinking signatures will also be stored and returned inside the {@link AiMessage#attributes()}.
+         * If enabled, the content blocks needed to send the thinking back (see {@link #sendThinking(Boolean)})
+         * will also be stored and returned inside the {@link AiMessage#attributes()}.
          * <p>
          * Please note that {@link AiMessage#thinking()} stays empty and
          * {@link StreamingChatResponseHandler#onPartialThinking(PartialThinking)} is not invoked
@@ -573,8 +574,18 @@ public AnthropicStreamingChatModelBuilder returnThinking(Boolean returnThinking)
          * Controls whether to send thinking/reasoning text to the LLM in follow-up requests.
          * <p>
          * Enabled by default.
-         * If enabled, the contents of {@link AiMessage#thinking()} will be sent in the API request.
-         * If enabled, thinking signatures (inside the {@link AiMessage#attributes()}) will also be sent.
+         * If enabled, an {@link AiMessage} with thinking is sent back exactly as the API returned it:
+         * all its content blocks (thinking, text, tool calls, server tool calls and their results),
+         * in their original order.
+         * They are taken from the {@code "content_blocks"} attribute (see {@link AiMessage#attributes()})
+         * that is set when {@link #returnThinking(Boolean)} is enabled.
+         * If the text, thinking or tool calls of the message were changed after it was received,
+         * or a stored thinking block has no signature,
+         * the message is sent with its current text and tool calls, but without its thinking,
+         * because the API rejects changed thinking.
+         * For messages without the {@code "content_blocks"} attribute, {@link AiMessage#thinking()} is sent
+         * together with the signature from the {@code "thinking_signature"} attribute.
+         * A thinking block without a signature is not sent, because the API rejects it.
          *
          * @see #thinkingType(String)
          * @see #thinkingBudgetTokens(Integer)
@@ -795,6 +806,10 @@ public AnthropicStreamingChatModelBuilder skills(AnthropicSkill... skills) {
          * Disabled by default to avoid polluting ChatMemory with potentially large data.
          * If enabled, server tool results will be stored as a {@code List<AnthropicServerToolResult>}
          * within the AiMessage attributes.
+         * <p>
+         * Please note that when {@link #returnThinking(Boolean)} is enabled, a response with thinking
+         * also stores its server tool results in the {@code "content_blocks"} attribute,
+         * because they are needed to send the thinking back. This option does not change that.
          *
          * @see #serverTools(List)
          */
```

**File**: `langchain4j-anthropic/src/main/java/dev/langchain4j/model/anthropic/AnthropicTokenCountEstimator.java` (modified, +9/-1)
```diff
@@ -6,6 +6,7 @@
 import static dev.langchain4j.model.anthropic.internal.mapper.AnthropicMapper.toAnthropicSystemPrompt;
 
 import dev.langchain4j.Experimental;
+import dev.langchain4j.data.message.AiMessage;
 import dev.langchain4j.data.message.ChatMessage;
 import dev.langchain4j.data.message.ChatMessageType;
 import dev.langchain4j.http.client.HttpClientBuilder;
@@ -21,6 +22,13 @@
 import java.util.List;
 
 /**
+ * Estimates the token count of messages with Anthropic's "count tokens" API.
+ * <p>
+ * An {@link AiMessage} with thinking is counted the way
+ * {@link AnthropicChatModel} and {@link AnthropicStreamingChatModel} send it with the default
+ * {@code sendThinking(true)}: with its stored thinking blocks and, for example, web search results.
+ * For a chat model with {@code sendThinking(false)}, the estimate is therefore higher than what is sent.
+ *
  * @since 1.4.0
  */
 @Experimental
@@ -83,7 +91,7 @@ public int estimateTokenCountInMessages(Iterable<ChatMessage> messages) {
         }
 
         if (!otherMessages.isEmpty()) {
-            requestBuilder.messages(toAnthropicMessages(otherMessages));
+            requestBuilder.messages(toAnthropicMessages(otherMessages, true));
         } else if (addDummyUserMessageIfNoUserMessages) {
             requestBuilder.messages(List.of(
                     new AnthropicMessage(AnthropicRole.USER, List.of(new AnthropicTextContent(dummyUserMessageText)))));
```

**File**: `langchain4j-anthropic/src/main/java/dev/langchain4j/model/anthropic/internal/api/AnthropicContent.java` (modified, +24/-3)
```diff
@@ -2,8 +2,11 @@
 
 import static com.fasterxml.jackson.annotation.JsonInclude.Include.NON_NULL;
 
+import com.fasterxml.jackson.annotation.JsonAnyGetter;
+import com.fasterxml.jackson.annotation.JsonAnySetter;
 import com.fasterxml.jackson.annotation.JsonIgnoreProperties;
 import com.fasterxml.jackson.annotation.JsonInclude;
+import java.util.LinkedHashMap;
 import java.util.Map;
 import java.util.Objects;
 
@@ -73,6 +76,11 @@ public class AnthropicContent {
      */
     public Object content;
 
+    /**
+     * The other fields of the block, as returned by the API (for example, "citations" of a text block).
+     */
+    private final Map<String, Object> additionalProperties = new LinkedHashMap<>();
+
     public AnthropicContent() {}
 
     private AnthropicContent(Builder builder) {
@@ -88,6 +96,16 @@ private AnthropicContent(Builder builder) {
         this.content = builder.content;
     }
 
+    @JsonAnySetter
+    public void additionalProperty(String name, Object value) {
+        additionalProperties.put(name, value);
+    }
+
+    @JsonAnyGetter
+    public Map<String, Object> additionalProperties() {
+        return additionalProperties;
+    }
+
     /**
      * Creates a new builder for constructing {@link AnthropicContent} instances.
      *
@@ -99,7 +117,8 @@ public static Builder builder() {
 
     @Override
     public int hashCode() {
-        return Objects.hash(type, text, id, name, input, thinking, signature, data, toolUseId, content);
+        return Objects.hash(
+                type, text, id, name, input, thinking, signature, data, toolUseId, content, additionalProperties);
     }
 
     @Override
@@ -115,7 +134,8 @@ public boolean equals(Object obj) {
                 && Objects.equals(signature, that.signature)
                 && Objects.equals(data, that.data)
                 && Objects.equals(toolUseId, that.toolUseId)
-                && Objects.equals(content, that.content);
+                && Objects.equals(content, that.content)
+                && Objects.equals(additionalProperties, that.additionalProperties);
     }
 
     @Override
@@ -130,7 +150,8 @@ public String toString() {
                 + signature + '\'' + ", data='"
                 + data + '\'' + ", toolUseId='"
                 + toolUseId + '\'' + ", content="
-                + content + '}';
+                + content + ", additionalProperties="
+                + additionalProperties + '}';
     }
 
     /**
```

**File**: `langchain4j-anthropic/src/main/java/dev/langchain4j/model/anthropic/internal/api/AnthropicDelta.java` (modified, +4/-0)
```diff
@@ -5,6 +5,8 @@
 
 import static com.fasterxml.jackson.annotation.JsonInclude.Include.NON_NULL;
 
+import java.util.Map;
+
 @JsonInclude(NON_NULL)
 @JsonIgnoreProperties(ignoreUnknown = true)
 public class AnthropicDelta {
@@ -16,6 +18,8 @@ public class AnthropicDelta {
     public String thinking;
     public String signature;
     public String data;
+    public Map<String, Object> citation;
+    public Object content;
 
     // when AnthropicStreamingData.type = "message_delta"
     public String stopReason;
```

**File**: `langchain4j-anthropic/src/main/java/dev/langchain4j/model/anthropic/internal/api/AnthropicRawContent.java` (added, +50/-0)
```diff
@@ -0,0 +1,50 @@
+package dev.langchain4j.model.anthropic.internal.api;
+
+import static com.fasterxml.jackson.annotation.JsonInclude.Include.NON_NULL;
+
+import com.fasterxml.jackson.annotation.JsonAnyGetter;
+import com.fasterxml.jackson.annotation.JsonInclude;
+import java.util.LinkedHashMap;
+import java.util.Map;
+import java.util.Objects;
+
+/**
+ * A content block that is sent exactly as the API returned it earlier,
+ * for example, a block of an assistant turn that is sent back.
+ */
+@JsonInclude(NON_NULL)
+public class AnthropicRawContent extends AnthropicMessageContent {
+
+    private final Map<String, Object> fields;
+
+    public AnthropicRawContent(Map<String, ?> block) {
+        super((String) block.get("type"));
+        this.fields = new LinkedHashMap<>(block);
+        this.fields.remove("type");
+        this.fields.remove("cache_control"); // set only from the "cache_control" attribute of the message
+    }
+
+    @JsonAnyGetter
+    public Map<String, Object> fields() {
+        return fields;
+    }
+
+    @Override
+    public boolean equals(Object object) {
+        if (this == object) return true;
+        if (object == null || getClass() != object.getClass()) return false;
+        if (!super.equals(object)) return false;
+        AnthropicRawContent that = (AnthropicRawContent) object;
+        return Objects.equals(fields, that.fields);
+    }
+
+    @Override
+    public int hashCode() {
+        return Objects.hash(super.hashCode(), fields);
+    }
+
+    @Override
+    public String toString() {
+        return "AnthropicRawContent{" + "type='" + type + '\'' + ", fields=" + fields + '}';
+    }
+}
```

#### Recent Merged Pull Requests:
- **PR #7634** (2026-12-17): Update dependency docusaurus-plugin-llms to v0.7.0 (@renovate[bot])
- **PR #7632** (2026-12-17): Update dependency com.couchbase.client:java-client to v3.13.2 (@renovate[bot])
- **PR #7627** (2026-12-17): Update ai.djl.version to v0.41.0 (@renovate[bot])
- **PR #7626** (2026-12-17): Update netty monorepo to v4.2.22.Final (@renovate[bot])
- **PR #7620** (2026-12-17): Anthropic: send thinking turns back exactly as returned, fix text joining (@dliubarskyi)
- **PR #7617** (2026-12-17): MCP: build McpOperationHandler with a builder and mark it `@Internal` (@jmartisk)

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

## X. mcp): propagate IOException from JsonRpcIoHandler.submit

**RULE**:
When implementing operations in `langchain4j-mcp/src/main/java/dev/langchain4j/mcp/transport/stdio/JsonRpcIoHandler.java`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in langchain4j/langchain4j. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `284a7491`: mcp): propagate IOException from JsonRpcIoHandler.submit. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Java data structures, boundary deserialization, API parsing, or resource lifecycles matching `langchain4j-mcp/src/main/java/dev/langchain4j/mcp/transport/stdio/JsonRpcIoHandler.java`.

**VERIFIED IMPLEMENTATION PATTERN**:
```java
// Verified production-grade fix pattern:
    private final OutputStream out;
    private final Object writeLock = new Object();
        this.out = output;
        if (closed) {
            throw new IOException("JsonRpcIoHandler is closed");
        }
        byte[] bytes = (message + System.lineSeparator()).getBytes(StandardCharsets.UTF_8);
        synchronized (writeLock) {
            if (closed) {
                throw new IOException("JsonRpcIoHandler is closed");
            }
            out.write(bytes);
            out.flush();
        }
        try (input;
                out) {
            // Close out before input so the reader thread unblocks cleanly on Windows.
        }
```

**NEGATIVE CONSTRAINT**:
```java
// Induced defect failure mode:
import java.io.PrintStream;
    private final PrintStream out;
        this.out = new PrintStream(output, true, StandardCharsets.UTF_8);
        out.println(message);
        out.close();
        input.close();
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `284a7491` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
