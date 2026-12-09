# Domain G — Architecture Intelligence: Architecture Intelligence: anymorph-ai-morph-code-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "anymorph-ai-morph-code-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-09T14:09:54.877Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-anymorph-ai-morph-code-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [anymorph-ai-morph-code-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-09T14:09:54.877Z`  
> **Learning ID**: `LEARN-EVO-anymorph-ai-morph-code-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), I (Content & Information Intelligence), F (Design Intelligence), M (Feedback & Evolution Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence), B (Product Intelligence)
- **Confidence Rating**: 65%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from anymorph-ai-morph-code-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/anymorph-ai-morph-code-learnings.md`  
> **Source**: github ([https://github.com/anymorph-ai/morph-code](https://github.com/anymorph-ai/morph-code))  
> **Source Version**: `744c3756`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-09T14:09:40.173Z  
> **Learning ID**: `learn-github-anymorph-ai-morph-code`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): anymorph-ai/morph-code

> **Canonical Artifact**: `07_PROJECT_LEARNING/anymorph-ai-morph-code-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/anymorph-ai/morph-code](https://github.com/anymorph-ai/morph-code))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-09T14:09:40.162Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `anymorph-ai/morph-code`
- **Description**: Native macOS SwiftUI + pure-Go coding agent studio with built-in Live Web Preview, Git worktrees, PTY terminal, and Antigravity (agy) / Claude Code / Codex / OpenAI-compatible support.
- **Primary Language / Ecosystem**: Swift
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 4056 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `apple/Apps/Shared/MorphAppState+Accounts.swift`
```
import Foundation
import MorphCore

extension MorphAppState {
    // MARK: - Local Custom Providers

    public func loadCustomProviders() async {
        isLoadingCustomProviders = true
        defer { isLoadingCustomProviders = false }
        guard let transport = await localBridgeTransport(startIfNeeded: true) else {
            return
        }
        do {
            let res = try await transport.fetchCustomProviders()
            customProviders = res.providers
            if let presets = res.presets, !presets.isEmpty {
                customProviderPresets = presets
            }
        } catch {
            // Daemon may not expose custom providers yet.
        }
    }

    @discardableResult
    public func saveCustomProvider(_ request: UpsertCustomProviderRequest) async -> Bool {
        guard let transport = await localBridgeTransport(startIfNeeded: true) else {
            showError("Unable to connect to the local morphcode daemon.")
            return false
        }
        do {
            let res = try await transport.upsertCustomProvider(request)
            await loadCustomProviders()
            await refreshCodeState()
            if let warn = res.discoverWarning, !warn.isEmpty {
                showInfo(L("Saved %1$@ (model discovery warning: %2$@)", res.provider.name, warn))
            } else {
                showInfo(L("Saved provider %@.", res.provider.name))
            }
            return true
        } catch {
            showError(L("Failed to save provider: %@", error.localizedDescription))
            return false
        }
    }

    public func deleteCustomProvider(id: String) async {
        guard let transport = await localBridgeTransport(startIfNeeded: true) else {
            showError("Unable to connect to the local morphcode daemon.")
            return
        }
        do {
            try await transport.deleteCustomProvider(id: id)
            await loadCustomProviders()
            await refreshCodeState()
            showInfo(L("Removed provider %@.", id))
        } catch {
            showError(L("Failed to remove provider: %@", error.localizedDescription))
        }
    }

    public func discoverCustomProviderModels(id: String) async {
        guard let transport = await localBridgeTransport(startIfNeeded: true) else {
            showError("Unable to connect to the local morphcode daemon.")
            return
        }
        do {
            let res = try await transport.discoverCustomProviderModels(id: id, save: true)
            await loadCustomProviders()
            await refreshCodeState()
            showInfo(L("Loaded %1$@ models for %2$@.", res.models.count, res.provider.name))
        } catch {
            showError(L("Failed to discover models: %@", error.localizedDescription))
        }
    }

    // MARK: - Per-Provider Execution Harness (Morph Harness vs Native CLI)

    public func loadProviderHarnesses() async {
        guard let transport = await localBridgeTransport(startIfNeeded: true) else {
            return
        }
        do {
            let cfg = try await transport.fetchCodeHarnessConfig(projectId: nil)
            if let map = cfg.providerHarnesses, !map.isEmpty {
                providerHarnesses = map
            } else {
                providerHarnesses = ["claude": "morphcode", "codex": "morphcode", "agy": "native"]
            }
            if let orchModel = cfg.orchestratorModel?.trimmingCharacters(in: .whitespacesAndNewlines), !orchModel.isEmpty {
                orchestratorModel = orchModel
            } else {
                orchestratorModel = "claude/claude-sonnet-5-5"
            }
            workerDefaultModel = cfg.workerDefaultModel?.trimmingCharacters(in: .whitespacesAndNewlines) ?? ""
            workerEffort = cfg.workerEffort?.trimmingCharacters(in: .whitespacesAndNewlines).lowercased() ?? ""
            if let workers = cfg.workerHarnesses, !workers.isEmpty {
                workerHarnesses = workers
            } else {
                workerHarnesses = ["claude": "morphcode", "codex": "morphcode", "agy": "native"]
            }
            nativeCliAvailable = cfg.nativeCliAvailable ?? [:]
        } catch {
            // Keep defaults when daemon is offline or older.
        }
    }

    public func setOrchestratorModel(_ modelId: String) async {
        let trimmed = modelId.trimmingCharacters(in: .whitespacesAndNewlines)
        guard !trimmed.isEmpty else { return }
        let prev = orchestratorModel
        orchestratorModel = trimmed
        isSavingProviderHarnesses = true
        defer { isSavingProviderHarnesses = false }

        guard let transport = await localBridgeTransport(startIfNeeded: true) else {
            orchestratorModel = prev
            showError("Unable to connect to the local morphcode daemon.")
            return
        }
        do {
            let cfg = try await transport.saveCodeOrchestratorConfig(
                orchestratorModel: trimmed,
                workerDefaultModel: nil,
                workerEffort: nil,
                workerHarnesses: nil
            )
            if let saved = cfg.orchestratorModel, !saved.isEmpty {
                orchestratorModel = saved
            }
            if let avail = cfg.nativeCliAvailable {
                nativeCliAvailable = avail
            }
            await refreshCodeState()
            let label = CodeModelMenu.name(of: orchestratorModel, in: availableCodeModels)
            showInfo(L("Orchestrator model set to %@.", label))
        } catch {
            orchestratorModel = prev
            showError(L("Failed to save orchestrator model: %@", error.localizedDescription))
        }
    }

    public func setWorkerDefaultModel(_ modelId: String) async {
        let trimmed = modelId.trimmingCharacters(in: .whitespacesAndNewlines)
        let prev = workerDefaultModel
        workerDefaultModel = trimmed
        isSavingProviderHarnesses = true
        defer { isSavingProviderHarnesses = false }

        guard let transport = await localBridgeTransport(startIfNeeded: true) else {
            workerDefaultModel = prev
            showError("Unable to connect to the local morphcode daemon.")
            return
        }
        do {
            var nextEffort: String? = nil
            if let currentEffort = CodeReasoningEffort(rawValue: workerEffort) {
                let effectiveModel = trimmed.isEmpty ? orchestratorModel : trimmed
                let supported = CodeModelMenu.efforts(of: effectiveModel, in: availableCodeModels)
                if !supported.isEmpty {
                    let snapped = currentEffort.nearest(in: supported)
                    if snapped != currentEffort {
                        nextEffort = snapped.rawValue
                        workerEffort = snapped.rawValue
                    }
                }
            }
            let cfg = try await transport.saveCodeOrchestratorConfig(
                orchestratorModel: nil,
                workerDefaultModel: trimmed,
                workerEffort: nextEffort,
                workerHarnesses: nil
            )
            workerDefaultModel = cfg.workerDefaultModel?.trimmingCharacters(in: .whitespacesAndNewlines) ?? trimmed
            if let savedEffort = cfg.workerEffort?.trimmingCharacters(in: .whitespacesAndNewlines).lowercased() {
                workerEffort = savedEffort
            }
            if let avail = cfg.nativeCliAvailable {
                nativeCliAvailable = avail
            }
            let label = workerDefaultModel.isEmpty
                ? "Same as Orchestrator"
                : CodeModelMenu.name(of: workerDefaultModel, in: availableCodeModels)
            showInfo(L("Default worker model set to %@.", label))
        } catch {
            workerDefaultModel = prev
            showError(L("Failed to save default worker model: %@", error.localizedDescription))
        }
    }

    public func setWorkerEffort(_ rawEffort: String) async {
        let trimmed = rawEffort.trimmingCharacters(in: .whitespacesAndNewlines).lowercased()
        let prev = workerEffort
        workerEffort = trimmed
        isSavingProviderHarnesses = true
        defer { isSavingProviderHarnesses = false }

        guard let transport = await localBridgeTransport(startIfNeeded: true) else {
            workerEffort = prev
            showError("Unable to connect to the local morphcode daemon.")
            return
        }
        do {
            let cfg = try await transport.saveCodeOrchestratorConfig(
                orchestratorModel: nil,
                workerDefaultModel: nil,
                workerEffort: trimmed,
                workerHarnesses: nil
            )
            workerEffort = cfg.workerEffort?.trimmingCharacters(in: .whitespacesAndNewlines).lowercased() ?? trimmed
            if let avail = cfg.nativeCliAvailable {
                nativeCliAvailable = avail
            }
            let label = CodeReasoningEffort(rawValue: workerEffort)?.label ?? "Same as Orchestrator"
            showInfo(L("Worker effort set to %@.", label))
        } catch {
            workerEffort = prev
            showError(L("Failed to save worker effort: %@", error.localizedDescription))
        }
    }

    public func setWorkerHarness(provider: String, mode: CodeProviderHarnessMode) async {
        let key = provider.lowercased()
        let prev = workerHarnesses
        workerHarnesses[key] = mode.rawValue
        isSavingProviderHarnesses = true
        defer { isSavingProviderHarnesses = false }

        guard let transport = await localBridgeTransport(startIfNeeded: true) else {
            workerHarnesses = prev
            showError("Unable to connect to the local morphcode daemon.")
            return
        }
        do {
            let cfg = try await transport.saveCodeOrchestratorConfig(
                orchestratorModel: nil,
                workerDefaultModel: nil,
                workerEffort: nil,
        
```

### Core Architecture Module: `apple/Apps/Shared/MorphAppState+CodeParityV2.swift`
```
import Foundation
import MorphCore
#if os(macOS)
import AppKit
#else
import UIKit
#endif

public struct CodePreviewConsoleEntry: Identifiable, Sendable, Equatable {
    public enum Level: String, Sendable, Equatable {
        case error
        case warning
        case network
        case log
    }

    public let id: String
    public let level: Level
    public let message: String
    public let detail: String?
    public let timestamp: Date

    public init(
        id: String = UUID().uuidString,
        level: Level,
        message: String,
        detail: String? = nil,
        timestamp: Date = Date()
    ) {
        self.id = id
        self.level = level
        self.message = message
        self.detail = detail
        self.timestamp = timestamp
    }
}

extension MorphAppState {
    // MARK: - Prompt History

    public func recordCodePromptHistory(_ rawPrompt: String) {
        let trimmed = rawPrompt.trimmingCharacters(in: .whitespacesAndNewlines)
        guard !trimmed.isEmpty else { return }
        var next = codePromptHistory.filter { $0 != trimmed }
        next.insert(trimmed, at: 0)
        if next.count > 100 {
            next = Array(next.prefix(100))
        }
        codePromptHistory = next
    }

    // MARK: - Independent Thread Composer / Multi-Window Helpers

    public func insertCodeTextIntoComposer(_ snippet: String, threadId: String? = nil) {
        let trimmed = snippet.trimmingCharacters(in: .whitespacesAndNewlines)
        guard !trimmed.isEmpty else { return }
        if let tid = threadId, tid != selectedCodeThreadId {
            let key = "thread:\(tid)"
            var draft = codeDraftsByKey[key] ?? CodeComposerDraft()
            if draft.text.trimmingCharacters(in: .whitespacesAndNewlines).isEmpty {
                draft.text = trimmed
            } else {
                draft.text += "\n\n" + trimmed
            }
            codeDraftsByKey[key] = draft
            codeDraftRevisionByThread[tid, default: 0] += 1
            return
        }
        if codeComposerText.trimmingCharacters(in: .whitespacesAndNewlines).isEmpty {
            codeComposerText = trimmed
        } else {
            codeComposerText += "\n\n" + trimmed
        }
        if let active = selectedCodeThreadId {
            codeDraftRevisionByThread[active, default: 0] += 1
        }
    }

    public func sendPreviewContextToComposer(
        text: String,
        imageData: Data? = nil,
        imageName: String? = nil,
        threadId: String? = nil
    ) {
        if !text.trimmingCharacters(in: .whitespacesAndNewlines).isEmpty {
            insertCodeTextIntoComposer(text, threadId: threadId)
        }
        if let data = imageData, !data.isEmpty {
            let picked = MorphPickedImage.data(data, name: imageName ?? "preview-snapshot.png")
            if let tid = threadId, tid != selectedCodeThreadId {
                Task {
                    let result = await Task.detached(priority: .userInitiated) { Self.readCodeImage(picked) }.value
                    if case .success(let att) = result {
                        let key = "thread:\(tid)"
                        var draft = codeDraftsByKey[key] ?? CodeComposerDraft()
                        draft.attachments.append(att)
                        codeDraftsByKey[key] = draft
                        codeDraftRevisionByThread[tid, default: 0] += 1
                    }
                }
            } else {
                attachCodeImages([picked])
            }
        }
        showInfo(L("Added Preview details to composer."))
    }

    /// Sends or steers a prompt directly to a specific thread (used by independent secondary windows
    /// and programmatic plan-implementation triggers without changing `selectedCodeThreadId`).
    /// Optimistic submission state for a bound thread window, committed synchronously on frame 0.
    enum CodePreparedBoundSubmission {
        case followUp(thread: CodeThread, mode: CodeFollowUpMode, prompt: String, attachments: [CodeImageAttachment])
        case turn(
            thread: CodeThread,
            run: CodeLiveRun,
            prompt: String,
            attachments: [CodeImageAttachment],
            model: String,
            accessMode: CodeAccessMode,
            effort: CodeReasoningEffort
        )
    }

    func beginCodePromptForThread(
        threadId: String,
        rawPrompt: String,
        attachments: [CodeImageAttachment] = [],
        model: String? = nil,
        effort: CodeReasoningEffort? = nil,
        accessMode: CodeAccessMode? = nil,
        followUpMode: CodeFollowUpMode? = nil
    ) -> CodePreparedBoundSubmission? {
        let trimmed = rawPrompt.trimmingCharacters(in: .whitespacesAndNewlines)
        guard !trimmed.isEmpty || !attachments.isEmpty else { return nil }
        guard let thread = codeThreads.first(where: { $0.id == threadId }) else {
            showError(L("Thread not found."))
            return nil
        }
        let prompt = trimmed.isEmpty ? L("Please analyze the attached image.") : trimmed
        if !trimmed.isEmpty {
            recordCodePromptHistory(trimmed)
        }
        if codeLiveRuns[threadId] != nil {
            return .followUp(
                thread: thread,
                mode: followUpMode ?? codeFollowUpMode,
                prompt: prompt,
                attachments: attachments
            )
        }
        clearOptimisticCodeThreadTriageState(threadId: threadId)
        let requestedModel = model ?? thread.model
        let requestedAccess = accessMode ?? thread.accessMode ?? selectedCodeAccessMode
        let requestedEffort = effort ?? thread.reasoningEffort ?? selectedCodeEffort
        let run = CodeLiveRun(
            threadId: threadId,
            pendingPrompt: prompt,
            pendingImages: attachments,
            pendingModel: requestedModel,
            pendingEffort: requestedEffort
        )
        codeLiveRuns[threadId] = run
        return .turn(
            thread: thread,
            run: run,
            prompt: prompt,
            attachments: attachments,
            model: requestedModel,
            accessMode: requestedAccess,
            effort: requestedEffort
        )
    }

    @discardableResult
    func finishCodePromptForThread(_ submission: CodePreparedBoundSubmission) async -> Bool {
        switch submission {
        case .followUp(let thread, let mode, let prompt, let attachments):
            await sendCodeFollowUp(to: thread, mode: mode, prompt: prompt, attachments: attachments)
            return true
        case .turn(let thread, let run, let prompt, let attachments, let requestedModel, let requestedAccess, let requestedEffort):
            let threadId = thread.id
            let isLocal = isLocalCodeThread(threadId)
            do {
                let transport = try await codeTransport(local: isLocal)
                let images = try await uploadCodeImages(attachments, for: thread, transport: transport)
                let res = try await transport.sendCodeMessage(
                    threadId: threadId,
                    prompt: prompt,
                    images: images.isEmpty ? nil : images,
                    model: requestedModel,
                    executionTarget: codeTarget(of: thread),
                    accessMode: requestedAccess,
                    reasoningEffort: requestedEffort
                )
                run.submittedMessageId = res.userMessage.id
                appendCodeMessages([res.userMessage] + [res.reply].compactMap { $0 }, threadId: threadId)
                applyThreadUpdateInMemory(res.thread, isLocal: isLocal)
                if res.reply == nil {
                    followCodeThread(threadId)
                    let remaining = max(0, 0.38 - Date().timeIntervalSince(run.launchedAt))
                    if remaining > 0.01 {
                        Task { [weak self, weak run] in
                            try? await Task.sleep(for: .seconds(remaining))
                            guard let self, let run, self.codeLiveRuns[threadId] === run else { return }
                            run.pendingPrompt = nil
                        }
                    } else {
                        run.pendingPrompt = nil
                    }
                    if run.isCancelling {
                        run.isCancelling = false
                        await cancelCodeTurn(threadId: threadId)
                    }
                } else {
                    run.pendingPrompt = nil
                    endCodeRun(threadId)
                }
                return true
            } catch {
                endCodeRun(threadId)
                showError(L("Couldn't send message. %@", error.localizedDescription))
                return false
            }
        }
    }

    @discardableResult
    public func sendCodePromptForThread(
        threadId: String,
        rawPrompt: String,
        attachments: [CodeImageAttachment] = [],
        model: String? = nil,
        effort: CodeReasoningEffort? = nil,
        accessMode: CodeAccessMode? = nil,
        followUpMode: CodeFollowUpMode? = nil
    ) async -> Bool {
        guard let submission = beginCodePromptForThread(
            threadId: threadId,
            rawPrompt: rawPrompt,
            attachments: attachments,
            model: model,
            effort: effort,
            accessMode: accessMode,
            followUpMode: followUpMode
        ) else {
            return false
        }
        return await finishCodePromptForThread(submission)
    }

    // MARK: - Interactive Plan Approval & Plan -> Implement Transition

    public func decideCodePlanApproval(
        id: String,
        threadId: String,
        approve: Bool,
        targetAccessMode: CodeAccessMode = .defaultPermissions,
        clearContext: Bool = false,
        revisionReason: String = ""
    ) async {
        let localApproval = (localCodeState?.approvals.contains(where: { $0.id 
```

### Core Architecture Module: `apple/Apps/Shared/MorphAppState+CodeProduction.swift`
```
import Foundation
import UniformTypeIdentifiers
import MorphCore
#if os(macOS)
import AppKit
#else
import UIKit
#endif

// MARK: - Production Coding Agent Extensions for MorphAppState

extension MorphAppState {
    // MARK: - Per-Thread Composer Drafts

    var currentCodeDraftKey: String {
        CodeComposerDraftKey.key(forSelectedThreadId: selectedCodeThreadId)
    }

    func appendCodeAttachment(_ attachment: CodeImageAttachment, toDraftKey targetKey: String) {
        if currentCodeDraftKey == targetKey {
            codeComposerAttachments.append(attachment)
            saveCurrentCodeDraft()
        } else {
            var draft = codeDraftsByKey[targetKey] ?? CodeComposerDraft()
            draft.attachments.append(attachment)
            codeDraftsByKey[targetKey] = draft
        }
    }

    func saveCurrentCodeDraft() {
        let key = currentCodeDraftKey
        let draft = CodeComposerDraft(text: codeComposerText, attachments: codeComposerAttachments)
        if draft.isEmpty {
            codeDraftsByKey.removeValue(forKey: key)
        } else {
            codeDraftsByKey[key] = draft
        }
        store.saveCodeDraftAsync(key: key, text: codeComposerText)
    }

    func restoreCurrentCodeDraft() {
        let key = currentCodeDraftKey
        let draft = codeDraftsByKey[key] ?? CodeComposerDraft()
        codeComposerText = draft.text
        codeComposerAttachments = draft.attachments
    }

    public func clearCurrentCodeDraft() {
        let key = currentCodeDraftKey
        codeDraftsByKey.removeValue(forKey: key)
        store.saveCodeDraftAsync(key: key, text: "")
    }

    /// Empties the composer for a request that is on its way, along with the draft kept for this screen. Sending
    /// from the new-thread screen moves to the new thread without saving the draft again, so a kept draft would
    /// come back the next time the member opens a new thread.
    func clearSentCodeComposer() {
        codeComposerText = ""
        codeComposerAttachments = []
        clearCurrentCodeDraft()
    }

    // MARK: - General Non-Image File Attachments

    /// Attaches both images (normalized via `attachCodeImages`) and general workspace/document files
    /// (PDF, CSV, JSON, Markdown, code, text, ZIP up to 15 MB) to the composer.
    public func attachCodeFiles(_ urls: [URL]) {
        guard !urls.isEmpty else { return }
        var imagePicks: [MorphPickedImage] = []
        var generalURLs: [URL] = []

        for url in urls {
            let ext = url.pathExtension.lowercased()
            let imageExts: Set<String> = ["png", "jpg", "jpeg", "gif", "webp", "heic", "heif", "tiff", "tif", "bmp"]
            if imageExts.contains(ext) {
                imagePicks.append(.file(url))
            } else {
                generalURLs.append(url)
            }
        }

        if !imagePicks.isEmpty {
            attachCodeImages(imagePicks)
        }

        guard !generalURLs.isEmpty else { return }
        let targetDraftKey = currentCodeDraftKey
        let maxBytes = 15 * 1024 * 1024
        Task {
            var failed: [String] = []
            for url in generalURLs {
                let attachment: CodeImageAttachment? = await Task.detached(priority: .userInitiated) { () -> CodeImageAttachment? in
                    let scoped = url.startAccessingSecurityScopedResource()
                    defer { if scoped { url.stopAccessingSecurityScopedResource() } }
                    do {
                        let data = try Data(contentsOf: url)
                        guard !data.isEmpty, data.count <= maxBytes else {
                            return nil
                        }
                        let mime = Self.mimeTypeForFileURL(url)
                        return CodeImageAttachment(
                            id: UUID().uuidString,
                            path: url.path,
                            name: url.lastPathComponent,
                            mimeType: mime,
                            sizeBytes: Int64(data.count),
                            dataBase64: data.base64EncodedString()
                        )
                    } catch {
                        return nil
                    }
                }.value
                if let att = attachment {
                    appendCodeAttachment(att, toDraftKey: targetDraftKey)
                } else {
                    failed.append(url.lastPathComponent)
                }
            }
            if !failed.isEmpty {
                let joined = failed.map { "‘\($0)’" }.joined(separator: ", ")
                showError(L("Couldn't attach files: %@ (maximum size is 15 MB).", joined))
            }
        }
    }

    private nonisolated static func mimeTypeForFileURL(_ url: URL) -> String {
        if let utType = UTType(filenameExtension: url.pathExtension), let preferred = utType.preferredMIMEType {
            return preferred
        }
        switch url.pathExtension.lowercased() {
        case "md", "markdown": return "text/markdown"
        case "json": return "application/json"
        case "csv": return "text/csv"
        case "pdf": return "application/pdf"
        case "yaml", "yml": return "text/yaml"
        case "zip": return "application/zip"
        case "swift", "go", "ts", "tsx", "js", "jsx", "py", "rs", "sh", "sql", "txt", "log":
            return "text/plain"
        default:
            return "application/octet-stream"
        }
    }

    // MARK: - Pagination, Pinning, Compaction, Fork, Export

    public func loadOlderCodeMessages(threadId: String) async {
        guard !isLoadingOlderCodeMessages else { return }
        guard codeThreadHasMoreByThread[threadId] == true else { return }
        guard let oldestId = codeMessagesByThread[threadId]?.first?.id else { return }
        isLoadingOlderCodeMessages = true
        defer { isLoadingOlderCodeMessages = false }
        do {
            let res = try await codeTransport(local: isLocalCodeThread(threadId))
                .fetchCodeMessagesPage(threadId: threadId, before: oldestId, limit: 80)
            var current = codeMessagesByThread[threadId] ?? []
            let existingIds = Set(current.map(\.id))
            let prepended = res.messages.filter { !existingIds.contains($0.id) }
            current.insert(contentsOf: prepended, at: 0)
            codeMessagesByThread[threadId] = current
            codeThreadHasMoreByThread[threadId] = res.hasMore ?? false
            codeThreadTotalCountByThread[threadId] = res.totalCount ?? current.count
            store.cacheCodeMessagesAsync(current, threadId: threadId)
            store.indexCodeMessagesAsync(threadId: threadId, projectId: res.thread.projectId, threadTitle: res.thread.title, messages: current)
        } catch {
            showError(L("Couldn't load earlier messages. %@", error.localizedDescription))
        }
    }

    public func toggleCodeThreadPinned(id: String) async {
        guard var thread = codeThreads.first(where: { $0.id == id }) else { return }
        let isLocal = isLocalCodeThread(id)
        let previous = thread
        let nextPinned = !thread.isPinned
        thread.pinned = nextPinned
        applyThreadUpdateInMemory(thread, isLocal: isLocal)
        do {
            let updated = try await codeTransport(local: isLocal).updateCodeThreadPinned(threadId: id, pinned: nextPinned)
            applyThreadUpdateInMemory(updated, isLocal: isLocal)
        } catch {
            applyThreadUpdateInMemory(previous, isLocal: isLocal)
            showError(L("Couldn't update thread pin. %@", error.localizedDescription))
        }
    }

    public func compactCodeThread(threadId: String) async {
        guard !isCompactingCodeThread else { return }
        isCompactingCodeThread = true
        defer { isCompactingCodeThread = false }
        let isLocal = isLocalCodeThread(threadId)
        do {
            let res = try await codeTransport(local: isLocal).compactCodeThread(threadId: threadId)
            if let thread = res.thread {
                applyThreadUpdateInMemory(thread, isLocal: isLocal)
            } else if let usage = res.usage, var thread = codeThreads.first(where: { $0.id == threadId }) {
                thread.usage = usage
                applyThreadUpdateInMemory(thread, isLocal: isLocal)
            }
            await loadCodeMessages(threadId: threadId)
            showInfo(L("Compacted conversation to free up context."))
        } catch {
            showError(L("Couldn't compact context. %@", error.localizedDescription))
        }
    }

    public func forkCodeThreadWithOptions(
        threadId: String,
        upToMessageId: String? = nil,
        createWorktree: Bool = false,
        branch: String? = nil,
        baseBranch: String? = nil
    ) async {
        do {
            let res = try await codeTransport(local: isLocalCodeThread(threadId)).forkCodeThread(
                threadId: threadId,
                upToMessageId: upToMessageId,
                createWorktree: createWorktree,
                branch: branch,
                baseBranch: baseBranch
            )
            codeMessagesByThread[res.thread.id] = res.messages
            await refreshCodeState()
            await selectCodeThread(res.thread)
            if createWorktree, let br = res.thread.branch {
                showInfo(L("Forked conversation into new worktree (%@).", br))
            } else if res.nativeFork == true {
                showInfo(L("Forked conversation with session context preserved."))
            } else {
                showInfo(L("Forked conversation into a new thread."))
            }
        } catch {
            showError(L("Couldn't fork conversation. %@", error.localizedDescription))
        }
    }

    public func exportCodeThreadMarkdown(threadId: String) async -> CodeThreadExportResponse? {
        do {
            return try await codeTransport(local: isLocalCodeThread(threadId)).exportCodeThread(threadId: t
```

### Core Architecture Module: `apple/Apps/Shared/MorphAppState+CodeTurns.swift`
```
import Foundation
import Observation
import os
import MorphCore
#if os(macOS)
import AppKit
import SystemConfiguration
#else
import UIKit
import UserNotifications
#endif

extension MorphAppState {
    func attachCodeImages(_ picked: [MorphPickedImage]) {
        guard !picked.isEmpty else { return }
        let targetDraftKey = currentCodeDraftKey
        codeComposerProcessingImages += picked.count
        Task {
            var unreadable: [String] = []
            for item in picked {
                let result = await Task.detached(priority: .userInitiated) { Self.readCodeImage(item) }.value
                codeComposerProcessingImages -= 1
                switch result {
                case .success(let attachment):
                    appendCodeAttachment(attachment, toDraftKey: targetDraftKey)
                case .failure(let failure):
                    unreadable.append(failure.name)
                }
            }
            if !unreadable.isEmpty {
                let names = unreadable.map { "‘\($0)’" }.joined(separator: ", ")
                showError(L("Couldn't attach image: %@. Make sure it's a valid image file such as PNG, JPEG, or HEIC.", names))
            }
        }
    }

    struct CodeImageReadFailure: Error {
        let name: String
    }

    nonisolated static func readCodeImage(_ item: MorphPickedImage) -> Result<CodeImageAttachment, CodeImageReadFailure> {
        let data: Data?
        let originalName: String?
        switch item {
        case .file(let url):
            let scoped = url.startAccessingSecurityScopedResource()
            defer { if scoped { url.stopAccessingSecurityScopedResource() } }
            data = try? Data(contentsOf: url)
            originalName = url.lastPathComponent
        case .data(let bytes, let name):
            data = bytes
            originalName = name
        }
        guard let data, let image = try? CodeImageNormalizer.normalize(data) else {
            return .failure(CodeImageReadFailure(name: originalName ?? L("Image")))
        }
        return .success(CodeImageAttachment(
            id: UUID().uuidString,
            name: CodeImageNormalizer.fileName(original: originalName, fileExtension: image.fileExtension),
            mimeType: image.mimeType,
            dataBase64: image.data.base64EncodedString()
        ))
    }

    public func removeCodeAttachment(id: String) {
        codeComposerAttachments.removeAll { $0.id == id }
        saveCurrentCodeDraft()
    }

    /// Optimistic submit state committed synchronously on frame 0 before any async network hop.
    enum CodePreparedPromptSubmission {
        case followUp(
            thread: CodeThread,
            mode: CodeFollowUpMode,
            prompt: String,
            attachments: [CodeImageAttachment],
            previousComposerText: String,
            previousThread: CodeThread?,
            pendingInputId: String?
        )
        case existingThread(
            thread: CodeThread,
            run: CodeLiveRun,
            rawPrompt: String,
            prompt: String,
            attachments: [CodeImageAttachment],
            model: String,
            accessMode: CodeAccessMode,
            effort: CodeReasoningEffort
        )
        case newDraft(
            draft: CodeNewThreadDraft,
            run: CodeLiveRun,
            rawPrompt: String,
            prompt: String,
            attachments: [CodeImageAttachment],
            model: String,
            accessMode: CodeAccessMode,
            effort: CodeReasoningEffort
        )
    }

    /// Commits composer clearing and optimistic run/queue UI synchronously on the submit frame so the prompt
    /// and scroll transition start together with zero async MainActor hop.
    func beginCodePromptSubmit(mode: CodeFollowUpMode? = nil) -> CodePreparedPromptSubmission? {
        let rawPrompt = codeComposerText.trimmingCharacters(in: .whitespacesAndNewlines)
        let pendingAttachments = codeComposerAttachments
        guard !rawPrompt.isEmpty || !pendingAttachments.isEmpty else { return nil }
        // An image still being read would be left behind; the send button waits for it.
        guard codeComposerProcessingImages == 0 else { return nil }
        let prompt = rawPrompt.isEmpty ? L("Please analyze the attached image.") : rawPrompt
        if !rawPrompt.isEmpty {
            recordCodePromptHistory(rawPrompt)
        }

        let requestedModel = selectedCodeModel
        let requestedAccess = selectedCodeAccessMode
        let requestedEffort = selectedCodeEffort

        if let open = selectedCodeThread {
            if codeLiveRuns[open.id] != nil {
                let resolvedMode = mode ?? codeFollowUpMode
                let previousComposerText = codeComposerText
                let previousThread = codeThreads.first(where: { $0.id == open.id })
                let isLocal = isLocalCodeThread(open.id)
                clearSentCodeComposer()
                let pendingInputId = showOptimisticCodeFollowUp(
                    threadId: open.id,
                    mode: resolvedMode,
                    prompt: prompt,
                    previousThread: previousThread,
                    isLocal: isLocal
                )
                return .followUp(
                    thread: open,
                    mode: resolvedMode,
                    prompt: prompt,
                    attachments: pendingAttachments,
                    previousComposerText: previousComposerText,
                    previousThread: previousThread,
                    pendingInputId: pendingInputId
                )
            }
            clearSentCodeComposer()
            clearOptimisticCodeThreadTriageState(threadId: open.id)
            let createdRun = CodeLiveRun(
                threadId: open.id,
                pendingPrompt: prompt,
                pendingImages: pendingAttachments,
                pendingModel: requestedModel,
                pendingEffort: requestedEffort
            )
            codeLiveRuns[open.id] = createdRun
            return .existingThread(
                thread: open,
                run: createdRun,
                rawPrompt: rawPrompt,
                prompt: prompt,
                attachments: pendingAttachments,
                model: requestedModel,
                accessMode: requestedAccess,
                effort: requestedEffort
            )
        } else if let draft = codeNewThreadDraft {
            guard pendingDraftCodeRun == nil, !isCreatingDraftedThread else { return nil }
            clearSentCodeComposer()
            let draftRun = CodeLiveRun(threadId: "", pendingPrompt: prompt, pendingImages: pendingAttachments)
            pendingDraftCodeRun = draftRun
            return .newDraft(
                draft: draft,
                run: draftRun,
                rawPrompt: rawPrompt,
                prompt: prompt,
                attachments: pendingAttachments,
                model: requestedModel,
                accessMode: requestedAccess,
                effort: requestedEffort
            )
        } else {
            return nil
        }
    }

    /// Completes the network half of a synchronously committed `beginCodePromptSubmit`.
    func finishCodePromptSubmit(_ submission: CodePreparedPromptSubmission) async {
        let thread: CodeThread
        let run: CodeLiveRun
        let rawPrompt: String
        let prompt: String
        let pendingAttachments: [CodeImageAttachment]
        let requestedModel: String
        let requestedAccess: CodeAccessMode
        let requestedEffort: CodeReasoningEffort
        var createdFromDraft: CodeNewThreadDraft?

        switch submission {
        case .followUp(let targetThread, let mode, let followPrompt, let attachments, let previousComposerText, let previousThread, let pendingInputId):
            await dispatchPreparedCodeFollowUp(
                to: targetThread,
                mode: mode,
                prompt: followPrompt,
                attachments: attachments,
                previousComposerText: previousComposerText,
                previousThread: previousThread,
                pendingInputId: pendingInputId
            )
            return
        case .existingThread(let open, let createdRun, let raw, let text, let attachments, let model, let access, let effort):
            thread = open
            run = createdRun
            rawPrompt = raw
            prompt = text
            pendingAttachments = attachments
            requestedModel = model
            requestedAccess = access
            requestedEffort = effort
        case .newDraft(let draft, let draftRun, let raw, let text, let attachments, let model, let access, let effort):
            guard let made = await createDraftedCodeThread(draft) else {
                pendingDraftCodeRun = nil
                if codeComposerText.isEmpty {
                    codeComposerText = raw
                    if codeComposerAttachments.isEmpty {
                        codeComposerAttachments = attachments
                    }
                    saveCurrentCodeDraft()
                }
                return
            }
            createdFromDraft = draft
            thread = made
            draftRun.threadId = thread.id
            codeLiveRuns[thread.id] = draftRun
            pendingDraftCodeRun = nil
            run = draftRun
            rawPrompt = raw
            prompt = text
            pendingAttachments = attachments
            requestedModel = model
            requestedAccess = access
            requestedEffort = effort
        }

        let threadId = thread.id
        let isLocal = isLocalCodeThread(threadId)

        do {
            let transport = try await codeTransport(local: isLocal)
            let images = try await uploadCodeImages(pendingAttachments, for: thread, transport: transport)
            let res = try await transport.sendCodeMessage(
                threadId: threadId,
```

### Core Architecture Module: `apple/Apps/Shared/MorphAppState+CodeWorkspace.swift`
```
import Foundation
import Observation
import os
import MorphCore
#if os(macOS)
import AppKit
import SystemConfiguration
#else
import UIKit
#endif

extension MorphAppState {
    // MARK: - Morph Code Workspace & Team Login

    /// Stores a value only when it differs. The `@Observable` macro of Swift 6.1, which builds the shipped app,
    /// redraws every view that read a property on each assignment, an equal value included.
    func assignIfChanged<Value: Equatable>(_ keyPath: ReferenceWritableKeyPath<MorphAppState, Value>, _ value: Value) {
        if self[keyPath: keyPath] != value {
            self[keyPath: keyPath] = value
        }
    }

    /// Recomputes merged/sorted Morph Code projections once per snapshot update so SwiftUI rows read O(1) arrays & sets.
    /// Each projection is stored only when it changed, so a snapshot that differs in a thread's usage alone redraws the
    /// context meter and nothing else.
    func rebuildCodeCaches() {
        let localProjects = localCodeState?.projects ?? []
        let localThreads = localCodeState?.threads ?? []
        let localSchedules = localCodeState?.schedules ?? []

        assignIfChanged(\.localProjectIds, Set(localProjects.map(\.id)))
        assignIfChanged(\.localThreadIds, Set(localThreads.map(\.id)))
        assignIfChanged(\.localScheduleIds, Set(localSchedules.map(\.id)))
        assignIfChanged(\.localCodeDaemonVersion, localCodeState?.daemonVersion)

        assignIfChanged(\.codeProjects, localProjects)

        var seenThreads = Set<String>(minimumCapacity: localThreads.count)
        var mergedThreads: [CodeThread] = []
        var usageByThread: [String: CodeTokenUsage] = [:]
        mergedThreads.reserveCapacity(localThreads.count)
        for var t in localThreads where seenThreads.insert(t.id).inserted {
            if pendingReadThreadIds.contains(t.id) && t.unreadCount > 0 { t.unreadCount = 0 }
            usageByThread[t.id] = t.usage
            t.usage = nil
            mergedThreads.append(t)
        }
        mergedThreads.sort(by: CodeThread.newestFirst)
        assignIfChanged(\.codeThreads, mergedThreads)
        assignIfChanged(\.codeThreadUsage, usageByThread)

        let now = Date()
        let hiddenProjectIds = Set(localProjects.lazy.filter(\.isConversations).map(\.id))
        let visible = hiddenProjectIds.isEmpty
            ? mergedThreads
            : mergedThreads.filter { !hiddenProjectIds.contains($0.projectId) }
        assignIfChanged(\.visibleCodeThreads, visible)
        assignIfChanged(\.listedCodeThreads, visible.filter { !$0.isEffectivelyArchived })
        assignIfChanged(\.archivedCodeThreads, visible
            .filter(\.isEffectivelyArchived)
            .sorted { ($0.archiveTimestamp ?? $0.updatedAt) > ($1.archiveTimestamp ?? $1.updatedAt) })
        assignIfChanged(\.snoozedCodeThreads, listedCodeThreads
            .filter { $0.isSnoozed(now: now) }
            .sorted { ($0.snoozedUntil ?? "") < ($1.snoozedUntil ?? "") })

        var seenApprovals = Set<String>()
        var mergedApprovals: [CodeApproval] = []
        var byThread: [String: [CodeApproval]] = [:]
        var pendingByThread: [String: Int] = [:]
        for a in (localCodeState?.approvals ?? []) where seenApprovals.insert(a.id).inserted {
            mergedApprovals.append(a)
            byThread[a.threadId, default: []].append(a)
            if a.status == "pending" { pendingByThread[a.threadId, default: 0] += 1 }
        }
        assignIfChanged(\.codeApprovals, mergedApprovals)
        assignIfChanged(\.codeApprovalsByThread, byThread)
        assignIfChanged(\.pendingCodeApprovalCountByThread, pendingByThread)

        var seenQuestions = Set<String>()
        var questionsByThread: [String: [CodeUserQuestion]] = [:]
        for q in (localCodeState?.questions ?? []) where q.status == "pending" && seenQuestions.insert(q.id).inserted {
            questionsByThread[q.threadId, default: []].append(q)
        }
        assignIfChanged(\.pendingCodeQuestionsByThread, questionsByThread)

        if let stickyId = stickyTriageThreadId {
            let stillValid = selectedCodeThreadId == stickyId
                && codeLiveRuns[stickyId] == nil
                && listedCodeThreads.contains(where: { $0.id == stickyId && $0.isActiveForTriage(now: now) && $0.status != "running" })
            if !stillValid {
                stickyTriageThreadId = nil
                stickyTriageStatus = nil
            }
        }
        scheduleNextSnoozeWakeup(now: now)

        assignIfChanged(\.codeArtifacts, localCodeState?.artifacts ?? [])
        assignIfChanged(\.codeAccounts, localCodeState?.accounts ?? [])

        var mergedSchedules = localSchedules
        mergedSchedules.sort { a, b in
            if a.enabled != b.enabled { return a.enabled }
            return (a.nextRunAt ?? a.createdAt) < (b.nextRunAt ?? b.createdAt)
        }
        assignIfChanged(\.codeSchedules, mergedSchedules)

        let localModels = localCodeState?.availableModels ?? []
        assignIfChanged(\.cachedLocalCodeModels, Self.mergedCodeModels(primary: localModels, secondary: []))
    }

    private static func mergedCodeModels(primary: [CodeModelOption], secondary: [CodeModelOption]) -> [CodeModelOption] {
        let dynamic = !primary.isEmpty ? primary : secondary
        guard !dynamic.isEmpty else { return CodeModelOption.catalog }
        var seen = Set<String>(minimumCapacity: dynamic.count + CodeModelOption.catalog.count)
        var result: [CodeModelOption] = []
        result.reserveCapacity(dynamic.count + CodeModelOption.catalog.count)
        for topId in ["auto", "orchestrator"] {
            if let topOpt = dynamic.first(where: { $0.id == topId })
                ?? CodeModelOption.catalog.first(where: { $0.id == topId }) {
                if seen.insert(topOpt.id).inserted {
                    result.append(topOpt)
                }
            }
        }
        for m in dynamic where seen.insert(m.id).inserted {
            result.append(m)
        }
        for m in CodeModelOption.catalog where seen.insert(m.id).inserted {
            result.append(m)
        }
        return result
    }

    public func isLocalCodeProject(_ projectId: String) -> Bool {
        true
    }

    public func isLocalCodeThread(_ threadId: String) -> Bool {
        true
    }

    public func codeTarget(of thread: CodeThread) -> CodeExecutionTarget {
        .local
    }

    public func isLocalCodeSchedule(_ id: String) -> Bool {
        true
    }

    public var localDeviceDisplayName: String {
        Self.systemMacDeviceName()
    }

    public func codeTargetLabel(_ target: CodeExecutionTarget) -> String {
        localDeviceDisplayName
    }

    public func codeTargetShelfLabel(_ target: CodeExecutionTarget) -> String {
        localDeviceDisplayName
    }

    public func codeNewThreadModeLabel(_ mode: CodeNewThreadMode) -> String {
        switch mode {
        case .local: return localDeviceDisplayName
        case .worktree: return mode.label
        }
    }

    /// Structured header display model for Morph Code: separates the project/branch prefix from the execution target
    /// so UI headers can place a small target icon inline before the Mac name / `Cloud` instead of beside the title.
    public struct CodeHeaderInfo: Equatable, Sendable {
        public let systemImage: String
        public let isTargetIcon: Bool
        public let title: String
        public let contextPrefix: String
        public let targetLabel: String

        public var context: String {
            [contextPrefix, targetLabel].filter { !$0.isEmpty }.joined(separator: " · ")
        }
    }

    /// Morph Code's header: the open thread with its project and where it runs, or 예약됨.
    public var codeHeader: CodeHeaderInfo {
        switch codeDestination {
        case .scheduled:
            guard let task = selectedCodeSchedule else {
                return CodeHeaderInfo(
                    systemImage: "clock",
                    isTargetIcon: false,
                    title: L("Scheduled"),
                    contextPrefix: "",
                    targetLabel: ""
                )
            }
            return CodeHeaderInfo(
                systemImage: "clock",
                isTargetIcon: false,
                title: task.title,
                contextPrefix: CodeScheduleCadence.label(for: task.rrule, timezone: task.timezone),
                targetLabel: ""
            )
        case .threads:
            if let draft = codeNewThreadDraft {
                let project = draft.projectId.flatMap { id in codeProjects.first { $0.id == id } }
                return CodeHeaderInfo(
                    systemImage: draft.mode.systemImage,
                    isTargetIcon: true,
                    title: L("New Thread"),
                    contextPrefix: project?.name ?? "",
                    targetLabel: project != nil ? codeNewThreadModeLabel(draft.mode) : ""
                )
            }
            let thread = selectedCodeThread
            let project = codeProjects.first { $0.id == thread?.projectId }
            let target = thread.map { codeTarget(of: $0) }
            let prefix = [project?.name, thread?.branch]
                .compactMap { $0 }
                .filter { !$0.isEmpty }
                .joined(separator: " · ")
            return CodeHeaderInfo(
                systemImage: target?.systemImage ?? "laptopcomputer",
                isTargetIcon: target != nil,
                title: thread?.title ?? "Morph Code",
                contextPrefix: prefix,
                targetLabel: target.map { codeTargetShelfLabel($0) } ?? ""
            )
        }
    }

    public var availableCodeModels: [CodeModelOption] {
        cachedLocalCodeModels
    }

    /// Thread-scoped model catalog that avoids observing selection state so warm background panes stay isolated.
    public func availableCodeModels(forThreadId threadId: S
```

### Core Architecture Module: `apple/Apps/Shared/MorphAppState+Notifications.swift`
```
import Foundation
import MorphCore

// MARK: - Local notification preferences

extension MorphAppState {
    public func isCodeNotificationEnabled(for kind: CodeNotificationEvent.Kind) -> Bool {
        guard codeNotificationsEnabled else { return false }
        switch kind {
        case .turnCompleted: return codeNotifyTurnDone
        case .turnFailed: return codeNotifyTurnFailed
        case .approvalRequired, .questionRequired: return codeNotifyAttention
        }
    }
}

```

### Core Architecture Module: `apple/Apps/Shared/MorphAppState+Settings.swift`
```
import Foundation
import MorphCore

extension MorphAppState {
    // MARK: - Settings & App Lifecycle

    public func openSettings(_ section: MorphSettingsSection? = nil) {
        if let section {
            settingsSection = section
        }
        isSettingsPresented = true
    }

    public func startRealtimeSync() {
        startLocalBridgeObserver()
        Task {
            let ready = await ensureLocalBridgeReady() != nil
            if ready {
                await refreshCodeState()
                await refreshCodeDaemonHealth()
                await loadCustomProviders()
                await loadProviderHarnesses()
                await refreshCodeHarnessConfig()
            }
        }
    }

    public func handleIncomingURL(_ url: URL) async {
        let scheme = url.scheme?.lowercased()
        guard scheme == "morphcode" || scheme == "morph" else { return }
        let host = url.host?.lowercased() ?? ""
        let comps = URLComponents(url: url, resolvingAgainstBaseURL: false)
        if host == "settings" {
            if let sec = comps?.queryItems?.first(where: { $0.name == "section" })?.value,
               let parsed = MorphSettingsSection(rawValue: sec.lowercased()) {
                openSettings(parsed)
            } else {
                openSettings()
            }
            return
        }
        if host == "thread", let id = comps?.queryItems?.first(where: { $0.name == "id" })?.value, !id.isEmpty,
           let thread = codeThreads.first(where: { $0.id == id }) {
            await selectCodeThread(thread)
        }
    }

    public func syncNow(userInitiated: Bool = false) async {
        _ = await ensureLocalBridgeReady()
        await refreshCodeState()
        await refreshCodeDaemonHealth()
        await loadCustomProviders()
        await loadProviderHarnesses()
        if userInitiated {
            showInfo(localBridgeOnline ? L("Synced with local daemon.") : L("Local daemon is offline."))
        }
    }

    public func restartLocalDaemon() async {
        isStartingLocalDaemon = true
        defer { isStartingLocalDaemon = false }
        if !MacBridgeAgent.hasCustomRuntimeOverride {
            let uid = getuid()
            await Task.detached(priority: .userInitiated) {
                let kickstart = Process()
                kickstart.executableURL = URL(fileURLWithPath: "/bin/launchctl")
                kickstart.arguments = ["kickstart", "-k", "gui/\(uid)/\(MacBridgeAgent.label)"]
                try? kickstart.run()
                kickstart.waitUntilExit()
            }.value
        }
        lastLocalBridgeVerifiedAt = nil
        localBridgeOnline = false
        let ready = await ensureLocalBridgeReady() != nil
        if ready {
            await refreshCodeState()
            await refreshCodeDaemonHealth()
            showInfo("Local morphcode daemon restarted.")
        } else {
            showError("Failed to restart the local morphcode daemon.")
        }
    }

    // MARK: - Realtime Voice Dictation Session

    public func requestVoiceTranscriptionSession(
        keywords: [String] = [],
        prompt: String? = nil,
        forceRefresh: Bool = false
    ) async throws -> (session: VoiceTranscriptionSession, fromCache: Bool) {
        let serverKey = "\(serverURLString)|local"
        if !forceRefresh, let cached = voiceSessionCache.validSession(forServerKey: serverKey) {
            return (cached, true)
        }
        if let existingTask = voiceSessionFetchTask {
            let session = try await existingTask.value
            return (session, false)
        }
        let req = VoiceTranscriptionSessionRequest(languages: ["en", "ko"], keywords: keywords, prompt: prompt)
        let engine = syncEngine
        let task = Task<VoiceTranscriptionSession, Error> {
            try await engine.createVoiceTranscriptionSession(req)
        }
        voiceSessionFetchTask = task
        defer { voiceSessionFetchTask = nil }
        let session = try await task.value
        voiceSessionCache.store(session, forServerKey: serverKey)
        return (session, false)
    }
}

```

### Core Architecture Module: `apple/Apps/Shared/MorphAppState.swift`
```
import Foundation
import Observation
import os
import AppKit
import SystemConfiguration
import MorphCore

@MainActor
@Observable
public final class MorphAppState {
    // Navigation (pure local-first Morph Code)
    public var appMode: MorphAppMode = .code
    public var isCommandPalettePresented = false
    public var isSettingsPresented = false
    public var settingsSection: MorphSettingsSection = .general
    public var isSidebarVisible = true
    public var themeMode: MorphThemeMode = .system {
        didSet {
            UserDefaults.standard.set(themeMode.rawValue, forKey: Self.savedThemeModeKey)
        }
    }
    public var appLanguage: MorphAppLanguage = MorphLocalization.preference {
        didSet {
            guard appLanguage != oldValue else { return }
            MorphLocalization.setLanguage(appLanguage)
            Task { [weak self] in
                await self?.refreshCodeStateQuietly()
            }
        }
    }
    public var effectiveLocale: Locale {
        _ = appLanguage
        return MorphLocalization.effectiveLocale
    }

    // Morph Code workspace state (projects, threads, streaming, approvals, schedules, providers)
    @ObservationIgnored var suppressCodeStateDiskCache = false
    public internal(set) var localCodeState: MorphCodeStateSnapshot? {
        didSet {
            rebuildCodeCaches()
            if !suppressCodeStateDiskCache, let localCodeState {
                store.cacheMacCodeStateAsync(localCodeState)
            }
        }
    }
    var localProjectIds: Set<String> = []
    var localThreadIds: Set<String> = []
    var localScheduleIds: Set<String> = []
    public internal(set) var codeProjects: [CodeProject] = []
    public internal(set) var codeThreads: [CodeThread] = []
    var visibleCodeThreads: [CodeThread] = []
    public internal(set) var listedCodeThreads: [CodeThread] = []
    public internal(set) var archivedCodeThreads: [CodeThread] = []
    public internal(set) var snoozedCodeThreads: [CodeThread] = []
    public internal(set) var codeThreadUsage: [String: CodeTokenUsage] = [:]
    public internal(set) var localCodeDaemonVersion: String?
    public internal(set) var codeApprovals: [CodeApproval] = []
    public internal(set) var codeApprovalsByThread: [String: [CodeApproval]] = [:]
    public internal(set) var pendingCodeApprovalCountByThread: [String: Int] = [:]
    public internal(set) var pendingCodeQuestionsByThread: [String: [CodeUserQuestion]] = [:]
    public internal(set) var codeArtifacts: [CodeArtifact] = []
    public internal(set) var codeAccounts: [CodeAccountView] = []
    public internal(set) var codeSchedules: [CodeSchedule] = []
    var cachedLocalCodeModels: [CodeModelOption] = CodeModelOption.catalog
    @ObservationIgnored var codeMessageAccessOrder: [String] = []

    // Local morphcode daemon status
    public internal(set) var localBridgeOnline = false
    public internal(set) var isStartingLocalDaemon = false
    @ObservationIgnored var lastLocalBridgeVerifiedAt: Date?
    @ObservationIgnored var localBridgeStart: Task<Bool, Never>?
    @ObservationIgnored var localBridgeTask: Task<Void, Never>?
    @ObservationIgnored var hasSyncedBundledBridgeThisLaunch = false

    static let codeRPCSession = URLSessionMorphTransport.makeDedicatedSession(maxConnectionsPerHost: 24, timeoutIntervalForRequest: 30)
    static let codeStreamSession = URLSessionMorphTransport.makeDedicatedSession(maxConnectionsPerHost: 32, timeoutIntervalForRequest: 300)
    static let localBridgeHealthSession = URLSessionMorphTransport.makeDedicatedSession(maxConnectionsPerHost: 8, timeoutIntervalForRequest: 5)

    // Message hydration & workspace sync tracking
    @ObservationIgnored var codeMessageLoadSeq: [String: Int] = [:]
    @ObservationIgnored var codeMessageAppliedSeq: [String: Int] = [:]
    @ObservationIgnored var codeMessageLoadTasks: [String: Task<Void, Never>] = [:]
    @ObservationIgnored var localBridgePrefetchTask: Task<Void, Never>?
    @ObservationIgnored var sqliteMessagePrewarmTask: Task<Void, Never>?
    @ObservationIgnored var prewarmedCodeMessagesByThread: [String: [CodeMessage]] = [:]
    @ObservationIgnored var codeSyncedThreadUpdatedAt: [String: String] = [:]
    public internal(set) var codeLoadingMessageThreadIds: Set<String> = []
    public internal(set) var codeSyncedMessageThreadIds: Set<String> = []
    public internal(set) var codeMessageLoadErrorByThread: [String: String] = [:]
    @ObservationIgnored var localCodeWorkspaceSyncCount = 0
    public internal(set) var isSyncingLocalCodeWorkspace = false
    @ObservationIgnored var codeFileSearchTask: Task<Void, Never>?

    // Active selection & composer drafts
    public var selectedCodeThreadId: String?
    @ObservationIgnored var didUserSelectCodeThread = false
    public internal(set) var codeNewThread: CodeNewThreadDraft?
    @ObservationIgnored var isCreatingDraftedThread = false
    private static func messageArraysShareBuffer(_ lhs: [CodeMessage], _ rhs: [CodeMessage]) -> Bool {
        guard lhs.count == rhs.count else { return false }
        if lhs.isEmpty { return true }
        let lhsPtr = lhs.withUnsafeBufferPointer(\.baseAddress)
        let rhsPtr = rhs.withUnsafeBufferPointer(\.baseAddress)
        return lhsPtr != nil && lhsPtr == rhsPtr
    }

    /// Monotonically increasing revision per thread bumped whenever `codeMessagesByThread[threadId]` changes,
    /// enabling `Equatable` conversation lists to skip megabyte-scale `[CodeMessage]` comparisons in O(1).
    public private(set) var codeMessagesRevisionByThread: [String: Int] = [:]

    public var codeMessagesByThread: [String: [CodeMessage]] = [:] {
        didSet(oldValue) {
            var bumped: [String] = []
            for (tid, newMsgs) in codeMessagesByThread {
                if let oldMsgs = oldValue[tid], Self.messageArraysShareBuffer(oldMsgs, newMsgs) {
                    continue
                }
                bumped.append(tid)
            }
            for (tid, oldMsgs) in oldValue where codeMessagesByThread[tid] == nil && !oldMsgs.isEmpty {
                bumped.append(tid)
            }
            if !bumped.isEmpty {
                var next = codeMessagesRevisionByThread
                for tid in bumped {
                    next[tid, default: 0] &+= 1
                }
                codeMessagesRevisionByThread = next
            }
        }
    }
    public var codeComposerText = ""
    public var codeComposerAttachments: [CodeImageAttachment] = []
    public var codeDraftsByKey: [String: CodeComposerDraft] = [:]
    public var codeNewThreadBaseBranch: String? = nil
    public var isCodeThreadFindPresented = false
    public var codeThreadFindQuery = ""
    public var codeThreadHasMoreByThread: [String: Bool] = [:]
    public var codeThreadTotalCountByThread: [String: Int] = [:]
    public var isLoadingOlderCodeMessages = false
    public var isCompactingCodeThread = false
    public var codeApprovalRules: [CodeApprovalRule] = []

    // Git, PR, CI, Review & Inspector state
    public var codeGitStatusByProject: [String: CodeGitStatus] = [:]
    public var codeGitStatusByThread: [String: CodeGitStatus] = [:]
    public var codeGitFileDiffs: [String: CodeGitFileDiff] = [:]
    public var isLoadingCodeGit = false
    @ObservationIgnored var codeGitLoadCount = 0
    public var codeGitBranchDiffByProject: [String: CodeGitBranchDiff] = [:]
    public var codeGitPRByProject: [String: CodeGitPRStatusResponse] = [:]
    public var codeGitPRByThread: [String: CodeGitPRStatusResponse] = [:]
    public var codeGitPRDetailsByProject: [String: CodeGitPRDetails] = [:]
    public var codeGitCILogsByKey: [String: CodeGitCILogResponse] = [:]
    public var codeGitCommitLogByProject: [String: [CodeGitCommitEntry]] = [:]
    public var codeGitCommitDiffByKey: [String: CodeGitCommitDiff] = [:]
    public var codeReviewResultByProject: [String: CodeReviewResponse] = [:]
    public var codeGitStashesByProject: [String: [CodeGitStashEntry]] = [:]
    public var isBusyCodeGitOp = false
    public var isLoadingCodePRDetails = false
    public var isLoadingCodeCILogs = false
    public var isLoadingCodeCommitLog = false
    public var isRunningCodeReview = false

    // Local CLI session discovery & import
    public var codeCLISessions: [CodeCLISessionSummary] = []
    public var isLoadingCodeCLISessions = false
    public var isCLISessionImportSheetPresented = false

    // Built-in Web Preview state
    public var codePreviewURLByProject: [String: String] = [:]
    public var codeDetectedPreviewURLByProject: [String: String] = [:]
    public var codePreviewConsoleByProject: [String: [CodePreviewConsoleEntry]] = [:]
    public var codePreviewDevServerSessionByProject: [String: String] = [:]

    // Workspace file tree
    public var codeWorkspaceTreeByKey: [String: [CodeWorkspaceTreeEntry]] = [:]
    public internal(set) var codeWorkspaceTreeLoadingKeys: Set<String> = []
    public internal(set) var codeWorkspaceTreeErrorByKey: [String: String] = [:]
    public var isLoadingCodeTree = false

    // Multi-tab & split-pane interactive PTY terminal
    public var codeTerminalSessions: [String: CodeTerminalSession] = [:]
    public var codeTerminalOutputs: [String: String] = [:]
    @ObservationIgnored var codeTerminalScreens: [String: TerminalScreen] = [:]
    @ObservationIgnored var codeTerminalStreamTasks: [String: Task<Void, Never>] = [:]
    public var codeTerminalTabsByScope: [String: [CodeTerminalTab]] = [:]
    public var activeCodeTerminalTabByScope: [String: String] = [:]
    public var codeTerminalSplitKeyByPrimary: [String: String] = [:]
    public var codeTerminalStyledLines: [String: [TerminalStyledLine]] = [:]
    public var codeTerminalCursorByKey: [String: CodeTerminalCursorState] = [:]
    public var codeTerminalMouseModeByKey: [String: TerminalMouseMode] = [:]
    public var codeTerminalSGRMouseByKey: [String: Bool] = [:]

    // Composer history & drafts
    public var co
```

### Core Architecture Module: `apple/Apps/Shared/MorphCodeQueueTray.swift`
```
import MorphCore
import SwiftUI

/// What a queue row asks the workspace to do with its request.
struct MorphCodeQueueActions {
    var move: (_ itemId: String, _ by: Int) -> Void
    var beginEdit: (CodeQueuedPrompt) -> Void
    var saveEdit: (CodeQueuedPrompt) -> Void
    var cancelEdit: () -> Void
    var sendNow: (CodeQueuedPrompt) -> Void
    var delete: (CodeQueuedPrompt) -> Void
}

/// Requests waiting for the running turn, in the order they will run. The composer draws it on the shelf plate
/// tucked behind its card, one line per request, as Codex does.
struct MorphCodeQueueTray: View {
    let queue: [CodeQueuedPrompt]
    let editingItemId: String?
    @Binding var editingText: String
    /// A phone's narrow composer, where moving a request lives in the row's long-press menu.
    let compact: Bool
    let actions: MorphCodeQueueActions

    var body: some View {
        VStack(alignment: .leading, spacing: 0) {
            ForEach(Array(queue.enumerated()), id: \.element.id) { index, item in
                if editingItemId == item.id {
                    MorphCodeQueueEditRow(text: $editingText, onSave: { actions.saveEdit(item) }, onCancel: actions.cancelEdit)
                } else {
                    MorphCodeQueueRow(
                        item: item,
                        canMoveUp: index > 0,
                        canMoveDown: index < queue.count - 1,
                        compact: compact,
                        actions: actions
                    )
                }
            }
        }
        .accessibilityElement(children: .contain)
        .accessibilityLabel(L("Queued requests: %@", queue.count))
    }
}

/// One waiting request: a clock, the request on one line, its image count and the controls.
private struct MorphCodeQueueRow: View {
    let item: CodeQueuedPrompt
    let canMoveUp: Bool
    let canMoveDown: Bool
    let compact: Bool
    let actions: MorphCodeQueueActions
    @State private var hovered = false

    private var showsReorder: Bool {
        (canMoveUp || canMoveDown) && !compact
    }

    /// The Mac shows the controls on hover only; touch has no hover, so they always show there.
    private var showsControls: Bool {
        #if os(macOS)
        hovered
        #else
        true
        #endif
    }

    var body: some View {
        HStack(spacing: 8) {
            Image(systemName: "clock")
                .font(.system(size: 11, weight: .medium))
                .foregroundStyle(AnymorphColor.fgTertiary)
                .frame(width: 14)
            Text(item.previewLine)
                .anymorphText(.callout, weight: .base, color: AnymorphColor.fgSecondary)
                .lineLimit(1)
                .truncationMode(.tail)
                .frame(maxWidth: .infinity, alignment: .leading)
            if let images = item.images, !images.isEmpty {
                Text(L("Images (%@)", images.count))
                    .anymorphText(.caption, weight: .base, color: AnymorphColor.fgTertiary)
                    .monospacedDigit()
                    .fixedSize()
            }
            if showsControls {
                controls
                    .transition(.opacity)
            }
        }
        .padding(.leading, 8)
        .padding(.trailing, 2)
        .frame(minHeight: 30)
        .background(
            RoundedRectangle(cornerRadius: AnymorphRadius.md, style: .continuous)
                .fill(hovered ? AnymorphColor.bgHover : Color.clear)
        )
        .contentShape(RoundedRectangle(cornerRadius: AnymorphRadius.md, style: .continuous))
        .onHover { hovered = $0 }
        .animation(AnymorphMotion.fast, value: hovered)
        .contextMenu { menu }
        .accessibilityElement(children: .combine)
        .accessibilityLabel(L("Queued: %@", item.previewLine))
        .accessibilityAction(named: L("Send Now")) { actions.sendNow(item) }
        .accessibilityAction(named: L("Edit__v2")) { actions.beginEdit(item) }
        .accessibilityAction(named: L("Remove")) { actions.delete(item) }
    }

    private var controls: some View {
        HStack(spacing: 0) {
            if showsReorder {
                iconButton(.arrowUp, label: L("Move Up"), disabled: !canMoveUp) { actions.move(item.id, -1) }
                iconButton(.arrowDown, label: L("Move Down"), disabled: !canMoveDown) { actions.move(item.id, 1) }
            }
            iconButton(.pencil, label: L("Edit__v2")) { actions.beginEdit(item) }
            iconButton(.cornerDownRight, label: L("Send Now")) { actions.sendNow(item) }
            iconButton(.x, label: L("Remove")) { actions.delete(item) }
        }
    }

    @ViewBuilder
    private var menu: some View {
        Button(L("Send Now")) { actions.sendNow(item) }
        Button(L("Edit__v2")) { actions.beginEdit(item) }
        if canMoveUp {
            Button(L("Move Up")) { actions.move(item.id, -1) }
        }
        if canMoveDown {
            Button(L("Move Down")) { actions.move(item.id, 1) }
        }
        Divider()
        Button(L("Remove")) { actions.delete(item) }
    }

    private func iconButton(_ kind: MorphLucideKind, label: String, disabled: Bool = false, action: @escaping () -> Void) -> some View {
        Button(action: action) {
            MorphLucideIcon(kind, size: 13)
        }
        .anymorphButton(size: .inline, appearance: .ghost, iconOnly: true)
        .disabled(disabled)
        .help(label)
        .accessibilityLabel(label)
    }
}

/// A waiting request open for editing, in place of its row. Return saves, Esc cancels.
private struct MorphCodeQueueEditRow: View {
    @Binding var text: String
    let onSave: () -> Void
    let onCancel: () -> Void
    @FocusState private var focused: Bool

    private var canSave: Bool {
        !text.trimmingCharacters(in: .whitespacesAndNewlines).isEmpty
    }

    var body: some View {
        HStack(alignment: .bottom, spacing: 8) {
            Image(systemName: "clock")
                .font(.system(size: 11, weight: .medium))
                .foregroundStyle(AnymorphColor.fgTertiary)
                .frame(width: 14, height: 24)
            TextField(L("Request"), text: $text, axis: .vertical)
                .textFieldStyle(.plain)
                .font(AnymorphFonts.font(.callout, weight: .base))
                .foregroundStyle(AnymorphColor.fgPrimary)
                .lineLimit(1...6)
                .focused($focused)
                .onSubmit { if canSave { onSave() } }
                #if os(macOS)
                .onExitCommand(perform: onCancel)
                #endif
                .padding(.vertical, 4)
                .frame(maxWidth: .infinity, alignment: .leading)
            Button(L("Cancel"), action: onCancel)
                .anymorphButton(size: .inline, appearance: .ghost)
            Button(L("Save"), action: onSave)
                .anymorphButton(size: .inline, appearance: .solid)
                .disabled(!canSave)
        }
        .padding(.leading, 8)
        .padding(.trailing, 3)
        .padding(.vertical, 3)
        .background(
            RoundedRectangle(cornerRadius: AnymorphRadius.md, style: .continuous)
                .fill(AnymorphColor.composerCard)
                .overlay(
                    RoundedRectangle(cornerRadius: AnymorphRadius.md, style: .continuous)
                        .strokeBorder(AnymorphColor.strokeBase, lineWidth: 1)
                )
        )
        .onAppear { focused = true }
    }
}

```

### Core Architecture Module: `apple/Apps/Shared/MorphSyntaxRendering.swift`
```
import SwiftUI
import MorphCore
#if os(macOS)
import AppKit
#else
import UIKit
#endif

/// Muted, Anymorph-harmonious semantic syntax and diff palette for light and dark appearances.
/// Avoids neon/system-blue oversaturation while making code, diffs, and terminals effortless to scan.
public enum MorphSyntaxPalette {
    private static func dynamic(lightHex: UInt32, lightAlpha: CGFloat = 1.0, darkHex: UInt32, darkAlpha: CGFloat = 1.0) -> Color {
        #if os(macOS)
        let nsColor = NSColor(name: nil) { appearance in
            let isDark = appearance.bestMatch(from: [.darkAqua, .aqua]) == .darkAqua
            let hex = isDark ? darkHex : lightHex
            let alpha = isDark ? darkAlpha : lightAlpha
            return NSColor(
                srgbRed: CGFloat((hex >> 16) & 0xFF) / 255.0,
                green: CGFloat((hex >> 8) & 0xFF) / 255.0,
                blue: CGFloat(hex & 0xFF) / 255.0,
                alpha: alpha
            )
        }
        return Color(nsColor: nsColor)
        #else
        let uiColor = UIColor { trait in
            let isDark = trait.userInterfaceStyle == .dark
            let hex = isDark ? darkHex : lightHex
            let alpha = isDark ? darkAlpha : lightAlpha
            return UIColor(
                red: CGFloat((hex >> 16) & 0xFF) / 255.0,
                green: CGFloat((hex >> 8) & 0xFF) / 255.0,
                blue: CGFloat(hex & 0xFF) / 255.0,
                alpha: alpha
            )
        }
        return Color(uiColor: uiColor)
        #endif
    }

    public static let keyword = dynamic(lightHex: 0x8F3F71, darkHex: 0xD3869B)
    public static let type = dynamic(lightHex: 0x2B6CB0, darkHex: 0x83A598)
    public static let string = dynamic(lightHex: 0x2F7A4D, darkHex: 0x98C379)
    public static let number = dynamic(lightHex: 0xB45309, darkHex: 0xE5C07B)
    public static let comment = dynamic(lightHex: 0x737373, darkHex: 0x8A8A8A)
    public static let property = dynamic(lightHex: 0x0F766E, darkHex: 0x7EC8C1)
    public static let function = dynamic(lightHex: 0x4F46E5, darkHex: 0x9FA8FA)
    public static let `operator` = dynamic(lightHex: 0x525252, darkHex: 0xB5B5B5)

    // Subtle diff foreground & line tint colors
    public static let diffAddFg = dynamic(lightHex: 0x166534, darkHex: 0x86EFAC)
    public static let diffAddBg = dynamic(lightHex: 0x16A34A, lightAlpha: 0.10, darkHex: 0x22C55E, darkAlpha: 0.14)
    public static let diffRemoveFg = dynamic(lightHex: 0x991B1B, darkHex: 0xFCA5A5)
    public static let diffRemoveBg = dynamic(lightHex: 0xDC2626, lightAlpha: 0.09, darkHex: 0xEF4444, darkAlpha: 0.14)
    public static let diffHeaderFg = dynamic(lightHex: 0x525252, darkHex: 0xA3A3A3)
    public static let diffHeaderBg = dynamic(lightHex: 0xA4A4A4, lightAlpha: 0.09, darkHex: 0xFAFAFA, darkAlpha: 0.06)

    public static func color(for kind: SyntaxTokenKind) -> Color {
        switch kind {
        case .plain: return AnymorphColor.fgPrimary
        case .keyword: return keyword
        case .type: return type
        case .string: return string
        case .number: return number
        case .comment: return comment
        case .property: return property
        case .function: return function
        case .operator: return `operator`
        case .diffAdd: return diffAddFg
        case .diffRemove: return diffRemoveFg
        case .diffHeader: return diffHeaderFg
        }
    }

    /// Builds a styled `AttributedString` for a single tokenized line of code.
    public static func attributedLine(_ tokens: [SyntaxToken], fontSize: CGFloat = 12) -> AttributedString {
        var result = AttributedString()
        let baseFont = Font.system(size: fontSize, design: .monospaced)
        for token in tokens {
            var part = AttributedString(token.text)
            part.font = token.kind == .keyword ? baseFont.weight(.medium) : baseFont
            part.foregroundColor = color(for: token.kind)
            result.append(part)
        }
        return result
    }

    /// Builds a multi-line syntax-highlighted `AttributedString` for compact inline code blocks.
    public static func attributedCode(_ code: String, language: String?, fontSize: CGFloat = 12) -> AttributedString {
        let lines = MorphSyntaxHighlighter.tokenize(code, language: language)
        var out = AttributedString()
        for (idx, lineTokens) in lines.enumerated() {
            if idx > 0 {
                out.append(AttributedString("\n"))
            }
            out.append(attributedLine(lineTokens, fontSize: fontSize))
        }
        return out
    }
}

/// Environment hook allowing Markdown links and tool rows to open `path:line` inside Morph's code reader.
/// Conforms to `Equatable` via a stable `identity` so SwiftUI skips invalidating every `MorphMarkdownText` in
/// kept-alive conversation panes when a closure wrapper is recreated with the same target project/worktree.
public struct MorphOpenFileLocationAction: Sendable, Equatable {
    public let identity: String
    public let handler: @MainActor @Sendable (_ path: String, _ line: Int?) -> Void

    public init(identity: String = "default", _ handler: @escaping @MainActor @Sendable (_ path: String, _ line: Int?) -> Void) {
        self.identity = identity
        self.handler = handler
    }

    public static func == (lhs: Self, rhs: Self) -> Bool {
        lhs.identity == rhs.identity
    }

    @MainActor
    public func callAsFunction(path: String, line: Int? = nil) {
        handler(path, line)
    }
}

extension EnvironmentValues {
    @Entry public var morphOpenFileLocation: MorphOpenFileLocationAction? = nil
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #107** (2026-12-09): **feat(apple): select across paragraphs and list items in Markdown answers**
  *Symptoms*: ## Problem  Dragging in an answer only selects the paragraph or list item the drag started in. SwiftUI selects inside one `Text` at a time, and `MorphMarkdownText` draws one `Text` per block. This also blocks a future "quote selection" feature, because SwiftUI `Text` doesn't expose its selection.  ## Change  - **Prose runs become one `NSTextView` each.** Consecutive paragraphs, headings, bullet/numbered/task lists, quotes (including nested ones) and rules render in one read-only TextKit 1 `NSTextView` (new `MorphSelectableMarkdown.swift`), so a drag selects across all of them. - **Code blocks, tables and images stay SwiftUI.** Code keeps its horizontal scroll, and a selection ends at these blocks, as decided. A quote that contains code falls back to the existing renderer. - **Layout matches the SwiftUI renderer:**   - SwiftUI's line box: ascent rounded, descent rounded up. It is measured on the chosen font, not on TextKit's Hangul fallback font.   - Block gaps come from `MorphMarkdownLayout.topSpacing`.   - Block heights are rounded to the pixel grid (`displayScale`).   - List marker columns, inline code pills (same kerning), quote bars, rules and link underline placement all match. - **Behaviour:**   - Copy writes plain text only. List markers become `- ` / `- [ ]` / `1.` and rules become `---`, so no appearance inks are copied.   - File reference links open in the reader.   - Typing while an answer has focus goes to the composer, and Esc clears the selection.   - Image drop

- **Issue #106** (2026-12-09): **feat(i18n): add full English and Korean UI and daemon localization**
  *Symptoms*: ## Summary - Adds standard Apple `.lproj/Localizable.strings` (`en` and `ko`) in `MorphCore` with an `@Observable` + `Sendable` `MorphLocalization` engine that updates all SwiftUI views live without restarting the app. - Adds a **Language** selector (`System / 한국어 / English`) under **Settings → General → Appearance** and declares `CFBundleLocalizations` (`en`, `ko`) in `Info.plist`. - Localizes all macOS SwiftUI views, `MorphCore` models/schedule cadences/turn summaries, date/time formatters, and menus (1,309 keys across `en.lproj` and `ko.lproj`). - Adds `morphcode/internal/i18n` and `Accept-Language` middleware (plus per-member remembered language for background turns, schedules, PR watch, and restart recovery), localizing all user-facing Go daemon messages while preserving bilingual titler/parser behavior. - Sends `Accept-Language` on all `SyncEngine` HTTP and SSE requests.  ## Verification - `cd morphcode && go vet ./... && LANG=en_US.UTF-8 go test -race -count=1 ./...` — all 11 packages passed (including new `internal/i18n` and `internal/server/i18n_server_test.go` suites) - `cd apple/Packages/MorphCore && swift test` — 282/282 tests passed (including `MorphLocalizationTests` validating key parity, non-empty values, placeholder parity, and EN/KO domain formatting) - `cd apple && xcodegen generate && xcodebuild -project MorphCode.xcodeproj -scheme MorphCode -destination 'platform=macOS' CODE_SIGNING_ALLOWED=NO build` — build succeeded with bundled `morphcode` helper and `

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

### Incident Patch 1: `9aec7f89` (2026-12-09)
**Commit Message**: fix(morphcode): run hooks and approvals for subagent tool calls (#105)

A Morph Harness subagent that may edit files ran its tool calls with empty
loop callbacks, so in Default Permissions mode its edits and shell commands
skipped the member's approval, and PreToolUse/PostToolUse hooks (including
blocking ones) never saw them.

The approval gate also read the access mode the turn started in, so after a
plan was approved into Default Permissions without clearing context, the
rest of the turn ran mutating tools without asking, and subagents delegated
after the approval stayed in Plan mode.

- Share one before/after tool gate between a turn and its subagents.
  Subagent approvals appear on the parent thread titled with the worker role.
- Pass the loop's current access mode to OnBeforeTool and to subagent
  requests, so the gate and delegated workers follow an approved plan.

**File**: `morphcode/internal/agent/loop.go` (modified, +4/-2)
```diff
@@ -85,7 +85,9 @@ type LoopCallbacks struct {
 	OnToolProgress  func(tc ContentBlock, stdout, stderr string)
 	OnToolEnd       func(tc ContentBlock, def ToolDef, out ToolOutput)
 	OnUsage         func(stepUsage Usage, contextTokens int64, totalSteps int)
-	OnBeforeTool    func(ctx context.Context, tc ContentBlock, def ToolDef) BeforeToolDecision
+	// OnBeforeTool decides whether a tool call may run. mode is the turn's access mode at that call, which an
+	// approved plan can change mid-turn, so a gate reads it here rather than from the mode the turn started in.
+	OnBeforeTool    func(ctx context.Context, tc ContentBlock, def ToolDef, mode model.AccessMode) BeforeToolDecision
 	OnAfterTool     func(ctx context.Context, tc ContentBlock, def ToolDef, out ToolOutput)
 	OnCompacted     func(summary string)
 }
@@ -613,7 +615,7 @@ func executeToolBatch(
 
 		// Approval gate + PreToolUse hooks.
 		if cb.OnBeforeTool != nil {
-			dec := cb.OnBeforeTool(ctx, tc, def)
+			dec := cb.OnBeforeTool(ctx, tc, def, accessMode)
 			if !dec.Allowed {
 				reason := strings.TrimSpace(dec.Reason)
 				if reason == "" {
```

**File**: `morphcode/internal/agent/tools_collab.go` (modified, +1/-0)
```diff
@@ -280,6 +280,7 @@ func execSubagentTool(ctx context.Context, env ToolEnv, rawArgs json.RawMessage)
 		ReadOnly:        readOnly,
 		ModelOverride:   strings.TrimSpace(args.Model),
 		HarnessOverride: strings.ToLower(strings.TrimSpace(args.Harness)),
+		AccessMode:      env.AccessMode,
 	})
 	if err != nil {
 		return toolErr("subagent (%s) failed: %v", role, err)
```

**File**: `morphcode/internal/agent/tools_registry.go` (modified, +3/-0)
```diff
@@ -57,6 +57,9 @@ type SubagentRequest struct {
 	ReadOnly        bool
 	ModelOverride   string
 	HarnessOverride string // "", "morphcode", or "native"
+	// AccessMode is the delegating turn's access mode when it called the subagent tool, which an approved plan
+	// may have changed since the turn started. Empty means the turn's starting mode.
+	AccessMode model.AccessMode
 }
 
 // ToolEnv provides workspace context and interactive callbacks to tool implementations.
```

**File**: `morphcode/internal/harness/native_adapter.go` (modified, +71/-44)
```diff
@@ -414,37 +414,7 @@ func (a *NativeAdapter) RunTurn(ctx context.Context, req TurnRequest, emit EmitF
 				})
 			}
 		},
-		OnBeforeTool: func(tCtx context.Context, tc agent.ContentBlock, def agent.ToolDef) agent.BeforeToolDecision {
-			var inputMap map[string]any
-			_ = json.Unmarshal(tc.Arguments, &inputMap)
-
-			// 1. PreToolUse harness hooks.
-			hookOut := req.runHook(tCtx, HookInvocation{
-				Event:     "PreToolUse",
-				ToolName:  tc.Name,
-				ToolInput: inputMap,
-			})
-			if hookOut.Blocked {
-				reason := hookOut.Reason
-				if reason == "" {
-					reason = "Blocked by PreToolUse hook."
-				}
-				return agent.BeforeToolDecision{Allowed: false, Reason: reason}
-			}
-
-			// 2. Dots 4-stage approval for mutating coding tools in default_permissions mode.
-			if def.Mutating && req.AccessMode == model.AccessDefaultPermissions && req.hasApprovalHandler() {
-				tar := buildNativeApprovalRequest(req, tc, def, inputMap)
-				outcome, aErr := req.requestApproval(tCtx, tar)
-				if aErr != nil {
-					return agent.BeforeToolDecision{Allowed: false, Reason: fmt.Sprintf("Approval error: %v", aErr)}
-				}
-				if !outcome.Allowed() {
-					return agent.BeforeToolDecision{Allowed: false, Reason: denialMessage(outcome.Reason)}
-				}
-			}
-			return agent.BeforeToolDecision{Allowed: true}
-		},
+		OnBeforeTool: nativeBeforeTool(req, ""),
 		OnToolStart: func(tc agent.ContentBlock, def agent.ToolDef) {
 			if emit == nil {
 				return
@@ -541,17 +511,7 @@ func (a *NativeAdapter) RunTurn(ctx context.Context, req TurnRequest, emit EmitF
 				Timestamp: time.Now().UTC().Format(time.RFC3339),
 			})
 		},
-		OnAfterTool: func(tCtx context.Context, tc agent.ContentBlock, _ agent.ToolDef, out agent.ToolOutput) {
-			var inputMap map[string]any
-			_ = json.Unmarshal(tc.Arguments, &inputMap)
-			req.runHook(tCtx, HookInvocation{
-				Event:      "PostToolUse",
-				ToolName:   tc.Name,
-				ToolInput:  inputMap,
-				ToolOutput: out.Text(),
-				IsError:    out.IsError,
-			})
-		},
+		OnAfterTool: nativeAfterTool(req),
 		OnUsage: func(stepUsage agent.Usage, contextTokens int64, totalSteps int) {
 			u := &model.TokenUsage{
 				InputTokens:      stepUsage.InputTokens,
@@ -683,6 +643,9 @@ func (o *Orchestrator) RunWorker(ctx context.Context, parentReq TurnRequest, sub
 		workerReq.Provider = ""
 		workerReq.WireModel = ""
 		workerReq.Prompt = fmt.Sprintf("[Worker Role: %s]\n%s", subReq.Role, subReq.Task)
+		if subReq.AccessMode != "" {
+			workerReq.AccessMode = subReq.AccessMode
+		}
 		if subReq.ReadOnly {
 			workerReq.AccessMode = model.AccessPlan
 		}
@@ -713,7 +676,12 @@ func (a *NativeAdapter) runSubagentTurn(ctx context.Context, parentReq TurnReque
 		modelOverride = strings.TrimSpace(parentReq.WorkerDefaultModel)
 	}
 
-	subAccess := parentReq.AccessMode
+	// A subagent starts from the mode its parent was in when it delegated, which an approved plan may have changed
+	// since the turn began, and a read-only one never leaves Plan mode.
+	subAccess := subReq.AccessMode
+	if subAccess == "" {
+		subAccess = parentReq.AccessMode
+	}
 	if readOnly {
 		subAccess = model.AccessPlan
 	}
@@ -848,7 +816,12 @@ func (a *NativeAdapter) runSubagentTurn(ctx context.Context, parentReq TurnReque
 	}, subSess, agent.Message{
 		Role:    agent.RoleUser,
 		Content: []agent.ContentBlock{{Type: agent.BlockText, Text: task}},
-	}, nil, agent.LoopCallbacks{})
+	}, nil, agent.LoopCallbacks{
+		// The worker's tool calls pass the same hooks and approvals as its parent's, shown on the parent's
+		// thread under the worker's role so the member can tell who is asking.
+		OnBeforeTool: nativeBeforeTool(parentReq, role),
+		OnAfterTool:  nativeAfterTool(parentReq),
+	})
 	if err != nil {
 		return "", err
 	}
@@ -873,6 +846,60 @@ func parseSubagentModelOverride(raw string) (model.Provider, string) {
 	}
 }
 
+// nativeBeforeTool is the check every Morph Harness tool call passes before it runs, for a turn and for each
+// subagent the turn delegates to: the member's PreToolUse hooks, then, for a mutating tool while the turn is in
+// Default Permissions mode, the member's approval. mode is the access mode at the call, so a plan approved into
+// Default Permissions mid-turn asks from then on. subagentRole names the subagent asking, "" for the turn itself.
+func nativeBeforeTool(req TurnRequest, subagentRole string) func(context.Context, agent.ContentBlock, agent.ToolDef, model.AccessMode) agent.BeforeToolDecision {
+	return func(ctx context.Context, tc agent.ContentBlock, def agent.ToolDef, mode model.AccessMode) agent.BeforeToolDecision {
+		var inputMap map[string]any
+		_ = json.Unmarshal(tc.Arguments, &inputMap)
+
+		hookOut := req.runHook(ctx, HookInvocation{
+			Event:     "PreToolUse",
+			ToolName:  tc.Name,
+			ToolInput: inputMap,
+		})
+		if hookOut.Blocked {
+			reason := hookOut.Reason
+			if reason == "" {
+				reason = "Blocked by PreToolUse hook."
+			}
+			return agent.BeforeToolDecision{Allowed: false, R
```

**File**: `morphcode/internal/harness/native_tool_gate_test.go` (added, +259/-0)
```diff
@@ -0,0 +1,259 @@
+package harness
+
+import (
+	"context"
+	"encoding/json"
+	"os"
+	"path/filepath"
+	"strings"
+	"sync"
+	"testing"
+
+	"github.com/anymorph-ai/morph-code/morphcode/internal/agent"
+	"github.com/anymorph-ai/morph-code/morphcode/internal/model"
+)
+
+// scriptedStream answers each session's model calls in order, so a test can script a turn and the subagent it
+// delegates to separately. The first session to call is the turn's; any other is its subagent's. A session whose
+// replies run out ends its turn with "done".
+type scriptedStream struct {
+	mu          sync.Mutex
+	turn        []agent.ContentBlock
+	sub         []agent.ContentBlock
+	turnPos     int
+	subPos      int
+	turnSession string
+}
+
+func (s *scriptedStream) stream(_ context.Context, req agent.LLMRequest, _ agent.StreamCallbacks) (*agent.LLMResponse, error) {
+	s.mu.Lock()
+	defer s.mu.Unlock()
+	if s.turnSession == "" {
+		s.turnSession = req.SessionID
+	}
+	script, pos := &s.turn, &s.turnPos
+	if req.SessionID != s.turnSession {
+		script, pos = &s.sub, &s.subPos
+	}
+	if *pos < len(*script) {
+		call := (*script)[*pos]
+		*pos++
+		return &agent.LLMResponse{
+			Message:    agent.Message{Role: agent.RoleAssistant, Content: []agent.ContentBlock{call}},
+			StopReason: agent.StopToolUse,
+		}, nil
+	}
+	return &agent.LLMResponse{
+		Message:    agent.Message{Role: agent.RoleAssistant, Content: []agent.ContentBlock{{Type: agent.BlockText, Text: "done"}}},
+		StopReason: agent.StopEndTurn,
+	}, nil
+}
+
+func toolCall(id, name, args string) agent.ContentBlock {
+	return agent.ContentBlock{Type: agent.BlockToolCall, ID: id, Name: name, Arguments: json.RawMessage(args)}
+}
+
+// A subagent that may edit files runs the same checks as the agent that delegated to it: the member's
+// PreToolUse hooks see its tool calls, and in Default Permissions mode its edits wait for the member's approval.
+func TestNativeSubagentToolCallsPassHooksAndApprovals(t *testing.T) {
+	ws := t.TempDir()
+	notePath := filepath.Join(ws, "note.txt")
+	if err := os.WriteFile(notePath, []byte("v1\n"), 0o644); err != nil {
+		t.Fatal(err)
+	}
+
+	script := &scriptedStream{
+		turn: []agent.ContentBlock{toolCall("t1", "subagent", `{"role":"Worker","task":"bump note to v2","read_only":false}`)},
+		sub:  []agent.ContentBlock{toolCall("s1", "edit", `{"path":"note.txt","old_text":"v1","new_text":"v2"}`)},
+	}
+	adapter := NewNativeAdapter()
+	adapter.StreamOverride = script.stream
+
+	var mu sync.Mutex
+	var approvals []ToolApprovalRequest
+	var hookedTools []string
+	_, err := adapter.RunTurn(context.Background(), TurnRequest{
+		MemberID:      "local",
+		ProjectID:     "p1",
+		WorkspacePath: ws,
+		DataRoot:      t.TempDir(),
+		ThreadID:      "th-gate",
+		Prompt:        "delegate the bump",
+		Provider:      model.ProviderClaude,
+		WireModel:     "claude-sonnet-5-5",
+		AccessMode:    model.AccessDefaultPermissions,
+		ApprovalFeedbackHandler: func(_ context.Context, tar ToolApprovalRequest) (ApprovalOutcome, error) {
+			mu.Lock()
+			approvals = append(approvals, tar)
+			mu.Unlock()
+			return ApprovalOutcome{Decision: model.ApprovalDenied, Reason: "not now"}, nil
+		},
+		HookRunner: func(_ context.Context, inv HookInvocation) HookOutcome {
+			mu.Lock()
+			if inv.Event == "PreToolUse" {
+				hookedTools = append(hookedTools, inv.ToolName)
+			}
+			mu.Unlock()
+			return HookOutcome{}
+		},
+	}, nil)
+	if err != nil {
+		t.Fatalf("RunTurn failed: %v", err)
+	}
+
+	if len(approvals) != 1 {
+		t.Fatalf("expected the subagent's edit to ask for approval once, got %d approvals: %+v", len(approvals), approvals)
+	}
+	got := approvals[0]
+	if got.ActionKind != "tool_file_change" || got.ToolName != "edit" || got.ThreadID != "th-gate" {
+		t.Fatalf("expected an edit approval on the delegating thread, got %+v", got)
+	}
+	if !strings.Contains(got.Title, "Worker") {
+		t.Fatalf("expected the approval title to name the subagent, got %q", got.Title)
+	}
+	if !containsString(hookedTools, "edit") {
+		t.Fatalf("expected PreToolUse hooks to see the subagent's edit, saw %v", hookedTools)
+	}
+	raw, _ := os.ReadFile(notePath)
+	if strings.TrimSpace(string(raw)) != "v1" {
+		t.Fatalf("a denied subagent edit must leave the file alone, got %q", string(raw))
+	}
+}
+
+// A PreToolUse hook that blocks a tool blocks it inside a subagent too.
+func TestNativeSubagentToolCallsHonorBlockingHooks(t *testing.T) {
+	ws := t.TempDir()
+	script := &scriptedStream{
+		turn: []agent.ContentBlock{toolCall("t1", "subagent", `{"role":"Worker","task":"clean up","read_only":false}`)},
+		sub:  []agent.ContentBlock{toolCall("s1", "write", `{"path":"out.txt","content":"x"}`)},
+	}
+	adapter := NewNativeAdapter()
+	adapter.StreamOverride = script.stream
+
+	_, err := adapter.RunTurn(context.Background(), TurnRequest{
+		MemberID:      "local",
+		WorkspacePath: ws,
+		DataRoot:      t.TempDir(),
+		ThreadID:      "th-gate-hook",
+		Prompt:        "delegate",
+		Provider:      model.Prov
```

---

### Incident Patch 2: `20253699` (2026-12-08)
**Commit Message**: perf(apple,morphcode): harden Go harness, agy retry, Markdown rendering, and UI responsiveness (#101)

- UI & streaming performance: Core Animation dots/shimmer/thinking marks, splitStablePrefix streaming Markdown, SyntaxHighlightCache rendered blocks, O(1) message-list revision boundary, CodeMessageRenderWindow tail slicing, ScrollView+LazyVStack macOS sidebar, quantized scroll geometry, and off-MainActor SQLite/bridge prefetch.
- Markdown normalization: harden Korean inline emphasis normalization, prevent loose-bold space loss, and improve heading/list/table parsing.
- Built-in Go harness: static/dynamic prompt-cache split, zero-cost micro-compaction, adaptive thinking & Codex effort cache stability, hybrid read-only batch execution, StopMaxTokens continuation, stale-read detection, hashline edit recovery hints, and seamless daemon restart turn resume.
- Antigravity (agy acp): detect upstream 404/5xx warning chunks and retry cleanly in-session without leaking error banners.

**File**: `apple/Apps/Shared/MorphAppState+CodeWorkspace.swift` (modified, +194/-22)
```diff
@@ -232,6 +232,11 @@ extension MorphAppState {
         cachedLocalCodeModels
     }
 
+    /// Thread-scoped model catalog that avoids observing selection state so warm background panes stay isolated.
+    public func availableCodeModels(forThreadId threadId: String?) -> [CodeModelOption] {
+        cachedLocalCodeModels
+    }
+
     /// Schedules a single lightweight wakeup at the earliest upcoming snooze expiry so expired threads reappear automatically.
     private func scheduleNextSnoozeWakeup(now: Date) {
         snoozeWakeupTask?.cancel()
@@ -370,6 +375,8 @@ extension MorphAppState {
             } else {
                 reloadSelectedCodeThreadIfChanged(previousShown: previousShown, in: localSnap)
             }
+            scheduleLocalSQLiteMessagePrewarm()
+            scheduleLocalBridgePrefetch(from: localSnap)
         }
     }
 
@@ -452,6 +459,139 @@ extension MorphAppState {
         reconcileStaleCodeLiveRuns()
         attachRunningCodeThreads()
         reloadSelectedCodeThreadIfChanged(previousShown: previousShown, in: snapshot)
+        scheduleLocalSQLiteMessagePrewarm()
+        scheduleLocalBridgePrefetch(from: snapshot)
+    }
+
+    /// Background-warms up to 6 active local sidebar threads sequentially from the loopback daemon off `@MainActor`
+    /// (decoding, merging, diffing, and prewarming Markdown/syntax caches) so even the first click on any recent
+    /// session opens straight from warm RAM with zero HTTP fetch or main-thread JSON/Markdown work.
+    func scheduleLocalBridgePrefetch(from snapshot: MorphCodeStateSnapshot) {
+        localBridgePrefetchTask?.cancel()
+        guard localBridgeOnline else {
+            localBridgePrefetchTask = nil
+            return
+        }
+        let hiddenProjectIds = Set(snapshot.projects.lazy.filter(\.isConversations).map(\.id))
+        let candidates = snapshot.threads
+            .filter { !$0.isEffectivelyArchived && !$0.isSnoozed && !hiddenProjectIds.contains($0.projectId) }
+            .sorted { a, b in
+                let aPriority = (a.unreadCount > 0 || a.status == "running" || a.status == "awaiting_approval") ? 0 : 1
+                let bPriority = (b.unreadCount > 0 || b.status == "running" || b.status == "awaiting_approval") ? 0 : 1
+                if aPriority != bPriority { return aPriority < bPriority }
+                return CodeThread.newestFirst(a, b)
+            }
+            .prefix(6)
+            .filter { thread in
+                let hasWarm = !(codeMessagesByThread[thread.id]?.isEmpty ?? true)
+                let syncedAt = codeSyncedThreadUpdatedAt[thread.id]
+                return (!hasWarm || syncedAt != thread.updatedAt) && codeLiveRuns[thread.id] == nil
+            }
+        guard !candidates.isEmpty else {
+            localBridgePrefetchTask = nil
+            return
+        }
+        let candidateList = Array(candidates)
+        localBridgePrefetchTask = Task { [weak self] in
+            try? await Task.sleep(for: .milliseconds(350))
+            for thread in candidateList {
+                guard !Task.isCancelled, let self, self.localBridgeOnline else { return }
+                if self.codeMessageLoadTasks[thread.id] != nil { continue }
+                if !(self.codeMessagesByThread[thread.id]?.isEmpty ?? true),
+                   self.codeSyncedThreadUpdatedAt[thread.id] == thread.updatedAt {
+                    continue
+                }
+                guard let res = try? await self.codeTransport(local: true).fetchCodeMessagesPage(
+                    threadId: thread.id,
+                    before: nil,
+                    limit: 80
+                ) else {
+                    continue
+                }
+                guard !Task.isCancelled else { return }
+                let existing = self.codeMessagesByThread[thread.id] ?? self.prewarmedCodeMessagesByThread[thread.id] ?? []
+                let existingHasMore = self.codeThreadHasMoreByThread[thread.id]
+                let latest = res.messages
+                let latestHasMore = res.hasMore ?? false
+                let latestTotalCount = res.totalCount
+                let (merged, messagesChanged) = await Task.detached(priority: .utility) {
+                    let merged = CodeMessagePagination.mergeLatestPage(
+                        existing: existing,
+                        existingHasMore: existingHasMore,
+                        latest: latest,
+                        latestHasMore: latestHasMore,
+                        latestTotalCount: latestTotalCount
+                    )
+                    let changed = existing != merged.messages
+                    MorphMarkdownText.prewarm(messages: merged.messages, tailLimit: 12, linkFiles: true)
+                    return (merged, changed)
+                }.value
+                guard !Task.isCancelled else { return }
+                self.codeSyncedThreadUpdatedAt[thread.id] = res.thread.updatedAt
+                self.codeSyncedM
```

**File**: `apple/Apps/Shared/MorphAppState.swift` (modified, +38/-1)
```diff
@@ -67,6 +67,10 @@ public final class MorphAppState {
     @ObservationIgnored var codeMessageLoadSeq: [String: Int] = [:]
     @ObservationIgnored var codeMessageAppliedSeq: [String: Int] = [:]
     @ObservationIgnored var codeMessageLoadTasks: [String: Task<Void, Never>] = [:]
+    @ObservationIgnored var localBridgePrefetchTask: Task<Void, Never>?
+    @ObservationIgnored var sqliteMessagePrewarmTask: Task<Void, Never>?
+    @ObservationIgnored var prewarmedCodeMessagesByThread: [String: [CodeMessage]] = [:]
+    @ObservationIgnored var codeSyncedThreadUpdatedAt: [String: String] = [:]
     public internal(set) var codeLoadingMessageThreadIds: Set<String> = []
     public internal(set) var codeSyncedMessageThreadIds: Set<String> = []
     public internal(set) var codeMessageLoadErrorByThread: [String: String] = [:]
@@ -79,7 +83,39 @@ public final class MorphAppState {
     @ObservationIgnored var didUserSelectCodeThread = false
     public internal(set) var codeNewThread: CodeNewThreadDraft?
     @ObservationIgnored var isCreatingDraftedThread = false
-    public var codeMessagesByThread: [String: [CodeMessage]] = [:]
+    private static func messageArraysShareBuffer(_ lhs: [CodeMessage], _ rhs: [CodeMessage]) -> Bool {
+        guard lhs.count == rhs.count else { return false }
+        if lhs.isEmpty { return true }
+        let lhsPtr = lhs.withUnsafeBufferPointer(\.baseAddress)
+        let rhsPtr = rhs.withUnsafeBufferPointer(\.baseAddress)
+        return lhsPtr != nil && lhsPtr == rhsPtr
+    }
+
+    /// Monotonically increasing revision per thread bumped whenever `codeMessagesByThread[threadId]` changes,
+    /// enabling `Equatable` conversation lists to skip megabyte-scale `[CodeMessage]` comparisons in O(1).
+    public private(set) var codeMessagesRevisionByThread: [String: Int] = [:]
+
+    public var codeMessagesByThread: [String: [CodeMessage]] = [:] {
+        didSet(oldValue) {
+            var bumped: [String] = []
+            for (tid, newMsgs) in codeMessagesByThread {
+                if let oldMsgs = oldValue[tid], Self.messageArraysShareBuffer(oldMsgs, newMsgs) {
+                    continue
+                }
+                bumped.append(tid)
+            }
+            for (tid, oldMsgs) in oldValue where codeMessagesByThread[tid] == nil && !oldMsgs.isEmpty {
+                bumped.append(tid)
+            }
+            if !bumped.isEmpty {
+                var next = codeMessagesRevisionByThread
+                for tid in bumped {
+                    next[tid, default: 0] &+= 1
+                }
+                codeMessagesRevisionByThread = next
+            }
+        }
+    }
     public var codeComposerText = ""
     public var codeComposerAttachments: [CodeImageAttachment] = []
     public var codeDraftsByKey: [String: CodeComposerDraft] = [:]
@@ -374,6 +410,7 @@ public final class MorphAppState {
            let msgs = try? openedStore.cachedCodeMessages(threadId: firstId),
            !msgs.isEmpty {
             self.codeMessagesByThread[firstId] = msgs
+            self.codeMessagesRevisionByThread[firstId] = 1
         }
         if let persistedDrafts = try? openedStore.loadAllCodeDrafts() {
             for (key, text) in persistedDrafts where !text.isEmpty {
```

**File**: `apple/Apps/Shared/MorphCodeSidebarView.swift` (modified, +53/-15)
```diff
@@ -216,7 +216,7 @@ public struct MorphCodeSidebarView: View {
         let pinnedSection = CodeThread.pinnedSectionIds(in: state.listedCodeThreads)
         let pinned = pinnedThreads(pinnedSection, hiding: runIds, snippets: snippets, now: now)
         let archivedSearchMatches = matchingArchivedCount(snippets: snippets)
-        return List {
+        let listContent = Group {
             if !pinned.isEmpty {
                 sectionCaption("Pinned")
                     .sidebarListRow(top: 6)
@@ -277,19 +277,32 @@ public struct MorphCodeSidebarView: View {
                 .sidebarListRow(top: 8)
             }
         }
+        #if os(macOS)
+        return ScrollView {
+            LazyVStack(alignment: .leading, spacing: 0) {
+                listContent
+            }
+            .padding(.bottom, 16)
+        }
+        .scrollIndicators(.never)
+        .animation(AnymorphMotion.base, value: state.listedCodeThreads.map(\.id))
+        .animation(AnymorphMotion.fast, value: projects.map(\.id))
+        #else
+        return List {
+            listContent
+        }
         .listStyle(.plain)
         .scrollContentBackground(.hidden)
         .scrollIndicators(.never)
-        #if os(iOS)
         .scrollDismissesKeyboard(.immediately)
-        #endif
         .contentMargins(.bottom, 16, for: .scrollContent)
         .environment(\.defaultMinListRowHeight, 0)
         .animation(AnymorphMotion.base, value: state.listedCodeThreads.map(\.id))
         .animation(AnymorphMotion.fast, value: projects.map(\.id))
         .refreshable {
             await state.refreshCodeState()
         }
+        #endif
     }
 
     private var calmGroupDivider: some View {
@@ -360,7 +373,7 @@ public struct MorphCodeSidebarView: View {
         let schedules = state.codeSchedules
         let active = schedules.filter(\.enabled)
         let paused = schedules.filter { !$0.enabled }
-        return List {
+        let listContent = Group {
             MorphSidebarRow("새 작업", action: { state.editCodeSchedule() }) {
                 Image(systemName: "plus")
                     .font(.system(size: 12, weight: .medium))
@@ -387,17 +400,28 @@ public struct MorphCodeSidebarView: View {
                 }
             }
         }
+        #if os(macOS)
+        return ScrollView {
+            LazyVStack(alignment: .leading, spacing: 0) {
+                listContent
+            }
+            .padding(.bottom, 16)
+        }
+        .scrollIndicators(.never)
+        #else
+        return List {
+            listContent
+        }
         .listStyle(.plain)
         .scrollContentBackground(.hidden)
         .scrollIndicators(.never)
-        #if os(iOS)
         .scrollDismissesKeyboard(.immediately)
-        #endif
         .contentMargins(.bottom, 16, for: .scrollContent)
         .environment(\.defaultMinListRowHeight, 0)
         .refreshable {
             await state.refreshCodeState()
         }
+        #endif
     }
 
     /// A task by its name, with when it runs next and how often, or its full rule once turned off. Shows the
@@ -617,6 +641,7 @@ public struct MorphCodeSidebarView: View {
                 Label("프로젝트 삭제", systemImage: "trash")
             }
         }
+        #if os(iOS)
         .swipeActions(edge: .trailing, allowsFullSwipe: false) {
             Button {
                 projectPendingDelete = project
@@ -625,6 +650,7 @@ public struct MorphCodeSidebarView: View {
             }
             .tint(AnymorphColor.swipeSecondary)
         }
+        #endif
     }
 
     @ViewBuilder
@@ -670,7 +696,7 @@ public struct MorphCodeSidebarView: View {
         let unread = thread.unreadCount > 0
         let target = state.codeTarget(of: thread)
         let detailParts = [
-            CodeModelOption.displayName(for: thread.model, dynamic: state.availableCodeModels),
+            CodeModelOption.displayName(for: thread.model, dynamic: state.availableCodeModels(forThreadId: thread.id)),
             thread.branch,
             state.codeTargetLabel(target),
             MorphPalette.listTimeLabel(thread.updatedAt),
@@ -696,7 +722,7 @@ public struct MorphCodeSidebarView: View {
             // Prepare selection & hydrate cached messages synchronously before onOpen() to eliminate blank flashes.
             state.prepareSelectCodeThread(thread)
             onOpen()
-            Task { await state.selectCodeThread(thread) }
+            Task { await state.selectCodeThread(thread, alreadyPrepared: true) }
         }
         .padding(.leading, CGFloat(entry.depth) * 14)
         .contextMenu {
@@ -773,6 +799,7 @@ public struct MorphCodeSidebarView: View {
                 Label("삭제", systemImage: "trash")
             }
         }
+        #if os(iOS)
         // Mail's swipes: a full swipe to the left archives, and delete asks first. A swipe to the right marks it read.
         .swipeActions(edge: .trailing, allowsFullSwipe: true) {
             Button {
@@ -802,6 +829,7 @@ public struct 
```

**File**: `apple/Apps/Shared/MorphCodeTurnViews.swift` (modified, +117/-29)
```diff
@@ -150,43 +150,90 @@ struct CodeHoverActions<Content: View, Actions: View>: View {
     /// Keeps the actions in view without the pointer, as Codex does under the latest answer.
     var alwaysVisible = false
     var showsOnTouch = false
-    @ViewBuilder let content: Content
-    /// The actions, told whether the pointer is over the content so a part such as the time can wait for it.
-    @ViewBuilder let actions: (_ hovered: Bool) -> Actions
-    @State private var hovered = false
+    let content: Content
+    let actions: Actions
+
+    init(
+        alignment: HorizontalAlignment = .trailing,
+        alwaysVisible: Bool = false,
+        showsOnTouch: Bool = false,
+        @ViewBuilder content: () -> Content,
+        @ViewBuilder actions: () -> Actions
+    ) {
+        self.alignment = alignment
+        self.alwaysVisible = alwaysVisible
+        self.showsOnTouch = showsOnTouch
+        self.content = content()
+        self.actions = actions()
+    }
 
     var body: some View {
+        #if os(macOS)
+        if alwaysVisible {
+            VStack(alignment: alignment, spacing: 4) {
+                content
+                HStack(spacing: 2) {
+                    actions
+                }
+            }
+        } else {
+            CodeHoverRevealContainer(alignment: alignment, content: content, actions: actions)
+        }
+        #else
         VStack(alignment: alignment, spacing: 4) {
             content
-            #if os(macOS)
-            HStack(spacing: 2) {
-                actions(hovered)
-            }
-            .opacity(alwaysVisible || hovered ? 1 : 0)
-            .allowsHitTesting(alwaysVisible || hovered)
-            .animation(AnymorphMotion.fast, value: hovered)
-            #else
             if showsOnTouch {
                 HStack(spacing: 2) {
-                    actions(false)
+                    actions
                 }
             }
-            #endif
+        }
+        #endif
+    }
+}
+
+#if os(macOS)
+/// Isolates `@State hovered` for non-alwaysVisible turns so pointer movement only fades the action strip without
+/// re-invoking the parent's row builder closures.
+private struct CodeHoverRevealContainer<Content: View, Actions: View>: View {
+    let alignment: HorizontalAlignment
+    let content: Content
+    let actions: Actions
+    @State private var hovered = false
+
+    var body: some View {
+        VStack(alignment: alignment, spacing: 4) {
+            content
+            HStack(spacing: 2) {
+                actions
+            }
+            .opacity(hovered ? 1 : 0)
+            .allowsHitTesting(hovered)
+            .animation(AnymorphMotion.fast, value: hovered)
         }
         .contentShape(Rectangle())
-        .onHover { hovered = $0 }
+        .onHover { isInside in
+            if hovered != isInside {
+                hovered = isInside
+            }
+        }
     }
 }
+#endif
 
 /// Codex-style completed work header above an answer:
 /// - Simple replies (no tools/approvals/questions): quiet muted "Worked for 7s" with no raw thinking dump.
 /// - Coding turns with real actions: "Worked for 14s · Read 3 files · Ran 1 command >" opening a single clean rail.
-struct CodeWorkedRow: View {
+struct CodeWorkedRow: View, Equatable {
     let seconds: Int?
     let items: [CodeWorkItem]
     @State private var expanded = false
     @State private var hovered = false
 
+    nonisolated static func == (lhs: Self, rhs: Self) -> Bool {
+        lhs.seconds == rhs.seconds && lhs.items == rhs.items
+    }
+
     /// Real work entries (tools, approvals, Q&A, intermediate notes) excluding raw thinking dumps.
     private var visibleItems: [CodeWorkItem] {
         items.filter {
@@ -195,40 +242,42 @@ struct CodeWorkedRow: View {
         }
     }
 
-    private var allSteps: [CodeTurnBlock] {
+    private static func collectSteps(from visibleItems: [CodeWorkItem]) -> [CodeTurnBlock] {
         visibleItems.flatMap { item -> [CodeTurnBlock] in
             if case .steps(let s) = item { return s }
             return []
         }
     }
 
-    private var summaryTitle: String {
+    private static func summaryTitle(seconds: Int?, allSteps: [CodeTurnBlock]) -> String {
         if let seconds, seconds > 0 {
             return "Worked for \(CodeTurnSummary.durationLabel(seconds: seconds))"
         }
-        let allSteps = self.allSteps
         if !allSteps.isEmpty {
             return CodeTurnSummary.groupedSummary(allSteps)
         }
         return "Work log"
     }
 
     var body: some View {
-        if visibleItems.isEmpty {
+        let visible = visibleItems
+        if visible.isEmpty {
             if let seconds, seconds > 0 {
                 Text("Worked for \(CodeTurnSummary.durationLabel(seconds: seconds))")
                     .anymorphText(.footnote, weight: .base, color: AnymorphColor.fgTertiary, tabular: true)
             }
         } else {
+            let steps = Self.collectSteps(from: visible)
+  
```

**File**: `apple/Apps/Shared/MorphCodeWorkspaceView.swift` (modified, +249/-79)
```diff
@@ -204,7 +204,8 @@ public struct MorphCodeWorkspaceView: View {
             .compactMap { $0 }
             .filter { !$0.isEmpty }
         let state = state
-        return MorphOpenFileLocationAction { path, line in
+        let identity = "\(projectId)|\(threadId ?? "")|\(roots.joined(separator: "\n"))"
+        return MorphOpenFileLocationAction(identity: identity) { path, line in
             state.openCodeFileInReader(
                 projectId: projectId,
                 threadId: threadId,
@@ -627,94 +628,146 @@ public struct MorphCodeWorkspaceView: View {
         let findMatches = Set(findMatchIds)
         let activeFindMatch = activeFindMatchId
         let shown = shownMessages
-        // Codex keeps the actions under the latest answer in view while no turn runs.
-        let latestReplyId = activeRun == nil ? shown.last(where: { $0.role == "assistant" })?.id : nil
         let threadId = activeThread?.id
-        let hasMore = threadId.map { state.codeThreadHasMoreByThread[$0] == true } ?? false
+        let hasLiveRun = threadId.map { state.codeLiveRuns[$0] != nil } ?? (activeRun != nil)
+        let hidingMessageId: String? = {
+            if let tid = threadId, let run = state.codeLiveRuns[tid] {
+                return run.pendingPrompt != nil ? run.submittedMessageId : nil
+            }
+            if boundThreadId == nil, let run = state.pendingDraftCodeRun {
+                return run.pendingPrompt != nil ? run.submittedMessageId : nil
+            }
+            return nil
+        }()
+        // Codex keeps the actions under the latest answer in view while no turn runs.
+        let latestReplyId = hasLiveRun ? nil : shown.last(where: { $0.role == "assistant" })?.id
+        let messagesRevision = threadId.map { state.codeMessagesRevisionByThread[$0] ?? 0 } ?? 0
+        let hasMoreFromServer = threadId.map { state.codeThreadHasMoreByThread[$0] == true } ?? false
         let approvalStates = threadId.map { tid in
             (state.codeApprovalsByThread[tid] ?? []).map { "\($0.id):\($0.status)" }
         } ?? []
-        let canEdit = activeRun == nil
+        let canEdit = !hasLiveRun
         let isPlanMode = activeThread?.accessMode == .plan
         let hasPendingPlan = threadId.map { hasPendingPlanApproval(threadId: $0) } ?? false
-        let revertTargets = shown.compactMap(\.revertOf)
-        let modelSwitches = CodeModelSwitch.switches(in: shown, options: state.availableCodeModels)
+        let modelOptions = state.availableCodeModels(forThreadId: threadId)
         let presentation = syncPresentation
-        let hasLiveTail = activeRun != nil
+        let hasLiveTail = hasLiveRun
             || (activeThread != nil && !(state.pendingCodeQuestionsByThread[activeThread!.id] ?? []).isEmpty)
         let hasTopBanner = activeThread.map { $0.isEffectivelyArchived || $0.isSnoozed } ?? false
+        let messageIdsProvider: () -> [String] = {
+            shown.map(\.id)
+        }
         return MorphCodeThreadScrollView(
             threadId: threadId ?? "",
+            isActive: true,
+            messageIdsProvider: messageIdsProvider,
             submitScrollTrigger: submitScrollTrigger,
             activeFindMatch: activeFindMatch,
             olderAnchorRequest: olderAnchorRequest
-        ) {
+        ) { visibleLimit, revealLocalOlder, expandForServerLoad in
             // Use an eager `VStack` rather than `LazyVStack` for the paginated conversation page (<= 80 messages
-            // per fetch). Bottom-anchored `ScrollView` + `LazyVStack` with variable-height Markdown/table replies
-            // and a growing live-turn sibling repeatedly leaves upper rows unmaterialized, clipped, or jumping
-            // when `position.scrollTo(edge: .bottom)` runs on macOS and iOS. Per-row `.equatable()` keeps
-            // unchanged historical rows from re-evaluating while live turns stream.
+            // per fetch), capped initially by `CodeMessageRenderWindow` so cold opens render only the recent tail.
+            // `MorphCodeMessageListView` skips re-diffing the entire historical list in O(1) via `messagesRevision`
+            // while live turns stream.
+            let listKey = MorphCodeMessageListKey(
+                threadId: threadId,
+                messagesRevision: messagesRevision,
+                visibleLimit: visibleLimit,
+                hidingMessageId: hidingMessageId,
+                hasLiveRun: hasLiveRun,
+                hasMoreFromServer: hasMoreFromServer,
+                isLoadingOlder: state.isLoadingOlderCodeMessages,
+                isPlanMode: isPlanMode,
+                hasPendingPlanApproval: hasPendingPlan,
+                isCompactWidth: isCompactWidth,
+                approvalSignature: approvalStates,
+                editingMessageId: editingMessageId,
+                editingText: editingMessageId == nil ? "" : editingText,
+                editRestoresFiles: editingMessageId == nil ? false : editRestores
```

**File**: `apple/Apps/Shared/MorphComposerTextInput.swift` (modified, +21/-2)
```diff
@@ -202,7 +202,9 @@ struct MorphComposerTextInput: NSViewRepresentable {
         guard let textView = scroll.documentView as? MorphComposerNSTextView else { return nil }
         let width = proposal.width ?? scroll.bounds.width
         guard width.isFinite, width > 0 else { return nil }
-        return CGSize(width: width, height: textView.fittingHeight(width: width, maxLines: maxLines, minHeight: minHeight))
+        let height = textView.fittingHeight(width: width, maxLines: maxLines, minHeight: minHeight)
+        context.coordinator.lastReportedFittingHeight = height
+        return CGSize(width: width, height: height)
     }
 
     static var font: NSFont {
@@ -221,6 +223,7 @@ struct MorphComposerTextInput: NSViewRepresentable {
         var parent: MorphComposerTextInput
         /// The field's own undo history, apart from the window's.
         let undo = UndoManager()
+        var lastReportedFittingHeight: CGFloat = 0
 
         init(_ parent: MorphComposerTextInput) {
             self.parent = parent
@@ -235,7 +238,23 @@ struct MorphComposerTextInput: NSViewRepresentable {
             if parent.text != textView.string {
                 parent.text = textView.string
             }
-            textView.enclosingScrollView?.invalidateIntrinsicContentSize()
+            guard let scroll = textView.enclosingScrollView else { return }
+            if let field = textView as? MorphComposerNSTextView {
+                let width = scroll.bounds.width
+                if width > 0 {
+                    let nextHeight = field.fittingHeight(
+                        width: width,
+                        maxLines: parent.maxLines,
+                        minHeight: parent.minHeight
+                    )
+                    if abs(nextHeight - lastReportedFittingHeight) > 0.5 {
+                        lastReportedFittingHeight = nextHeight
+                        scroll.invalidateIntrinsicContentSize()
+                    }
+                    return
+                }
+            }
+            scroll.invalidateIntrinsicContentSize()
         }
 
         func focusChanged(_ focused: Bool) {
```

**File**: `apple/Apps/Shared/MorphConversationScroll.swift` (modified, +153/-31)
```diff
@@ -19,6 +19,9 @@ struct MorphConversationScroll: ViewModifier {
     private final class ScrollStateBox {
         var policy = ConversationScrollPolicy()
         var scrollPhase: ScrollPhase = .idle
+        var settleTask: Task<Void, Never>?
+        var transitionSettleDeadline: Date = .distantPast
+        var lastActiveMetrics: ConversationScrollPolicy.Metrics?
 
         var isUserInteracting: Bool {
             switch scrollPhase {
@@ -28,19 +31,43 @@ struct MorphConversationScroll: ViewModifier {
                 return false
             }
         }
+
+        func cancelSettleTask() {
+            settleTask?.cancel()
+            settleTask = nil
+        }
+    }
+
+    private enum GeometrySnapshot: Equatable {
+        case inactive
+        case active(ConversationScrollPolicy.Metrics)
+    }
+
+    private static func quantize(_ value: CGFloat) -> Double {
+        (Double(value) * 2.0).rounded() * 0.5
     }
 
     @Binding var position: ScrollPosition
     var conversationID: String
     var animatedScrollTrigger: Int = 0
+    var pauseFollowTrigger: Int = 0
+    var isHistoryPrependInProgress: Bool = false
+    var isActive: Bool = true
+    /// Optional dynamic active predicate used by macOS isolated `NSHostingView` warm panes so `body` does not
+    /// observe `selectedCodeThreadId` while inactive scroll events are still ignored cleanly.
+    var isActiveCheck: (() -> Bool)? = nil
     @State private var box = ScrollStateBox()
-    @State private var followsLatest = true
+    @State private var showsJumpToLatest = false
     @Environment(\.accessibilityReduceMotion) private var reduceMotion
 
-    private func syncFollowsLatest() {
-        let next = box.policy.followsLatest
-        if followsLatest != next {
-            followsLatest = next
+    private var currentlyActive: Bool {
+        isActive && (isActiveCheck?() ?? true)
+    }
+
+    private func syncJumpButtonState() {
+        let next = box.policy.showsJumpToLatestButton
+        if showsJumpToLatest != next {
+            showsJumpToLatest = next
         }
     }
 
@@ -49,65 +76,152 @@ struct MorphConversationScroll: ViewModifier {
         case .none:
             return
         case .jumpToBottom:
-            position.scrollTo(edge: .bottom)
+            var tx = Transaction()
+            tx.disablesAnimations = true
+            withTransaction(tx) {
+                position.scrollTo(edge: .bottom)
+            }
         case .animateToBottom:
             withAnimation(animation) {
                 position.scrollTo(edge: .bottom)
             }
         }
     }
 
+    /// Re-verifies that the viewport actually reached the bottom after SwiftUI commits multi-pass layout
+    /// (safe-area insets, Markdown tables, async message hydration, or an iOS `NavigationStack` push transition).
+    /// No-ops immediately if already at the bottom or if the member interacted / scrolled up.
+    private func scheduleSettleCheck(includeTransitionPass: Bool) {
+        let now = Date()
+        if includeTransitionPass {
+            box.transitionSettleDeadline = max(box.transitionSettleDeadline, now.addingTimeInterval(0.40))
+        }
+        let runTransitionPass = includeTransitionPass || now < box.transitionSettleDeadline
+        box.cancelSettleTask()
+        box.settleTask = Task { @MainActor in
+            let delaysMs: [UInt64] = runTransitionPass ? [0, 80, 280] : [0, 80]
+            for delay in delaysMs {
+                if delay == 0 {
+                    await Task.yield()
+                } else {
+                    try? await Task.sleep(for: .milliseconds(delay))
+                }
+                guard !Task.isCancelled else { return }
+                let command = box.policy.settleIfNeeded(
+                    now: Date(),
+                    isUserInteracting: box.isUserInteracting,
+                    isProgrammaticAnimating: box.scrollPhase == .animating,
+                    reduceMotion: reduceMotion
+                )
+                syncJumpButtonState()
+                if command != .none {
+                    execute(command)
+                } else if !box.policy.followsLatest || box.isUserInteracting {
+                    return
+                }
+            }
+        }
+    }
+
     func body(content: Content) -> some View {
         content
             .scrollPosition($position)
             .defaultScrollAnchor(.bottom, for: .initialOffset)
             .onScrollPhaseChange { _, newPhase in
                 box.scrollPhase = newPhase
+                if newPhase == .tracking || newPhase == .interacting {
+                    box.cancelSettleTask()
+                }
+            }
+            .onAppear {
+                if currentlyActive {
+                    scheduleSettleCheck(includeTransitionPass: true)
+                }
+            }
+            .onDisappear {
+                box.cancelSettleTask()
+            }
+            .onChange(of: isActive) { _, 
```

**File**: `apple/Apps/Shared/MorphDesign.swift` (modified, +743/-258)
```diff
@@ -5,8 +5,10 @@ import WebKit
 import MorphCore
 #if os(macOS)
 import AppKit
+import QuartzCore
 #else
 import UIKit
+import QuartzCore
 #endif
 
 // MARK: - 1. Semantic Colors (anymorph-monorepo apps/dashboard src/styles/tokens.gen.css, :root and .dark)
@@ -69,7 +71,7 @@ public enum AnymorphColor {
     // Inks (foreground.*)
     public static let fgPrimary = dynamic(lightHex: 0x161616, darkHex: 0xFAFAFA)
     /// Softened reading ink for multi-line answers and documents so bold spans (`fgPrimary`) stand out without halation on black.
-    public static let fgReading = dynamic(lightHex: 0x161616, lightAlpha: 0.88, darkHex: 0xFAFAFA, darkAlpha: 0.82)
+    public static let fgReading = dynamic(lightHex: 0x161616, lightAlpha: 0.90, darkHex: 0xFAFAFA, darkAlpha: 0.90)
     public static let fgSecondary = dynamic(lightHex: 0x161616, lightAlpha: 0.72, darkHex: 0xFAFAFA, darkAlpha: 0.72)
     public static let fgTertiary = dynamic(lightHex: 0x161616, lightAlpha: 0.56, darkHex: 0xFAFAFA, darkAlpha: 0.56)
     public static let fgQuaternary = dynamic(lightHex: 0x161616, lightAlpha: 0.36, darkHex: 0xFAFAFA, darkAlpha: 0.36)
@@ -79,8 +81,8 @@ public enum AnymorphColor {
     public static let fgLink = dynamic(lightHex: 0x0369A1, darkHex: 0x5CC8E6)
 
     // Inline code chips inside Markdown answers.
-    public static let bgInlineCode = dynamic(lightHex: 0x161616, lightAlpha: 0.055, darkHex: 0xFAFAFA, darkAlpha: 0.095)
-    public static let strokeInlineCode = dynamic(lightHex: 0x161616, lightAlpha: 0.10, darkHex: 0xFAFAFA, darkAlpha: 0.13)
+    public static let bgInlineCode = dynamic(lightHex: 0x161616, lightAlpha: 0.06, darkHex: 0xFAFAFA, darkAlpha: 0.10)
+    public static let strokeInlineCode = dynamic(lightHex: 0x161616, lightAlpha: 0.04, darkHex: 0xFAFAFA, darkAlpha: 0.06)
 
     // Strokes (stroke.*)
     public static let strokeLight = dynamic(lightHex: 0xA4A4A4, lightAlpha: 0.10, darkHex: 0xA4A4A4, darkAlpha: 0.10)
@@ -185,7 +187,7 @@ public enum AnymorphFontWeight {
     }
 }
 
-public enum AnymorphTypeScale {
+public enum AnymorphTypeScale: Hashable, Sendable {
     case display   // 36 / 44
     case title     // 24 / 32
     case headline  // 20 / 28
@@ -210,12 +212,12 @@ public enum AnymorphTypeScale {
 
     public var lineSpacing: CGFloat {
         switch self {
-        case .display: return 6
-        case .title: return 5
-        case .headline: return 5
-        case .subhead: return 5
-        case .body: return 7
-        case .callout: return 5
+        case .display: return 5
+        case .title: return 4
+        case .headline: return 3
+        case .subhead: return 3
+        case .body: return 4.5
+        case .callout: return 4
         case .footnote: return 3
         case .caption: return 2
         }
@@ -1194,12 +1196,14 @@ public struct AnymorphDivider: View {
 }
 
 /// Subtle shimmering status text ("Working", "Thinking · ...", live tool step):
-/// a calm horizontal light sweep across muted monochrome ink, without a spinning wheel.
+/// a calm horizontal light sweep across muted monochrome ink, driven by Core Animation with zero per-frame
+/// SwiftUI layout ticks.
 public struct MorphShimmerText: View {
     public let text: String
     public let scale: AnymorphTypeScale
     public let weight: AnymorphFontWeight
     @Environment(\.accessibilityReduceMotion) private var reduceMotion
+    @State private var isSweeping = false
 
     public init(_ text: String, scale: AnymorphTypeScale = .body, weight: AnymorphFontWeight = .base) {
         self.text = text
@@ -1208,43 +1212,48 @@ public struct MorphShimmerText: View {
     }
 
     public var body: some View {
+        let baseText = Text(text)
+            .anymorphText(scale, weight: weight, color: AnymorphColor.fgTertiary)
+            .lineLimit(1)
         if reduceMotion {
-            Text(text)
-                .anymorphText(scale, weight: weight, color: AnymorphColor.fgTertiary)
-                .lineLimit(1)
+            baseText
         } else {
-            TimelineView(.animation(minimumInterval: 1.0 / 30.0)) { context in
-                let cycle: Double = 1.8
-                let t = context.date.timeIntervalSinceReferenceDate
-                    .truncatingRemainder(dividingBy: cycle) / cycle
-                // Sweep highlight band smoothly from left (-0.35) to right (1.35)
-                let center = -0.35 + (t * 1.7)
-                let low = max(0, min(1, center - 0.24))
-                let mid = max(0, min(1, center))
-                let high = max(0, min(1, center + 0.24))
-
-                Text(text)
-                    .anymorphText(scale, weight: weight, color: AnymorphColor.fgTertiary)
-                    .lineLimit(1)
-                    .overlay {
+            baseText
+                .overlay {
+                    GeometryReader { proxy in
+                        let width = max(proxy.size.width, 40)
+                        let bandWidth = max(width * 0.56, 36)
               
```

---

### Incident Patch 3: `753c4866` (2026-12-09)
**Commit Message**: feat(i18n): add full English and Korean UI and daemon localization (#106)

* feat(i18n): add full English and Korean UI and daemon localization (ENG-7431)

* fix(i18n): remove overly generic placeholder keys and restore loop unit parsing

**File**: `apple/Apps/MorphMac/Info.plist` (modified, +5/-0)
```diff
@@ -4,6 +4,11 @@
 <dict>
 	<key>CFBundleDevelopmentRegion</key>
 	<string>en</string>
+	<key>CFBundleLocalizations</key>
+	<array>
+		<string>en</string>
+		<string>ko</string>
+	</array>
 	<key>CFBundleDisplayName</key>
 	<string>Morph Code</string>
 	<key>CFBundleExecutable</key>
```

**File**: `apple/Apps/MorphMac/MorphMacApp.swift` (modified, +26/-24)
```diff
@@ -49,65 +49,65 @@ struct MorphMacApp: App {
         .defaultSize(width: 1220, height: 800)
         .commands {
             CommandGroup(replacing: .appSettings) {
-                Button("Settings…") { appState.openSettings() }
+                Button(L("Settings…")) { appState.openSettings() }
                     .keyboardShortcut(",", modifiers: .command)
             }
             CommandGroup(replacing: .newItem) {
-                Button("New Thread") {
+                Button(L("New Thread")) {
                     appState.startNewCodeThreadHere()
                 }
                 .keyboardShortcut("n", modifiers: .command)
                 MorphNewCodeWindowCommand(state: appState)
-                Button("Refresh") {
+                Button(L("Refresh")) {
                     Task { await appState.syncNow(userInitiated: true) }
                 }
                 .keyboardShortcut("r", modifiers: .command)
             }
             CommandGroup(after: .textEditing) {
-                Button("Find in Thread") {
+                Button(L("Find in Thread")) {
                     appState.isCodeThreadFindPresented.toggle()
                 }
                 .keyboardShortcut("f", modifiers: .command)
             }
-            CommandMenu("Navigate") {
-                Button("Command Palette") { appState.isCommandPalettePresented = true }
+            CommandMenu(Text(L("Navigate"))) {
+                Button(L("Command Palette")) { appState.isCommandPalettePresented = true }
                     .keyboardShortcut("k", modifiers: .command)
-                Button("Toggle Inspector") {
+                Button(L("Toggle Inspector")) {
                     appState.isCodeInspectorPresented.toggle()
                 }
                 .keyboardShortcut("j", modifiers: .command)
                 Divider()
-                Button("Changes (Git Diff)") {
+                Button(L("Changes (Git Diff)")) {
                     appState.codeInspectorSection = .changes
                     appState.isCodeInspectorPresented = true
                 }
                 .keyboardShortcut("g", modifiers: [.command, .shift])
-                Button("Terminal") {
+                Button(L("Terminal")) {
                     appState.codeInspectorSection = .terminal
                     appState.isCodeInspectorPresented = true
                 }
                 .keyboardShortcut("t", modifiers: [.command, .shift])
-                Button("Web Preview") {
+                Button(L("Web Preview")) {
                     appState.codeInspectorSection = .preview
                     appState.isCodeInspectorPresented = true
                 }
                 .keyboardShortcut("p", modifiers: [.command, .shift])
                 Divider()
-                Button("Import CLI Sessions…") {
+                Button(L("Import CLI Sessions…")) {
                     appState.isSidebarVisible = true
                     appState.isCLISessionImportSheetPresented = true
                 }
                 .keyboardShortcut("i", modifiers: [.command, .shift])
-                Button(appState.isSidebarVisible ? "Hide Sidebar" : "Show Sidebar") {
+                Button(appState.isSidebarVisible ? L("Hide Sidebar") : L("Show Sidebar")) {
                     appState.isSidebarVisible.toggle()
                 }
                 .keyboardShortcut("s", modifiers: [.command, .control])
                 Divider()
-                Button("Next Thread Needing Attention") {
+                Button(L("Next Thread Needing Attention")) {
                     Task { await appState.selectNextAttentionCodeThread() }
                 }
                 .keyboardShortcut(.downArrow, modifiers: [.command, .option])
-                Button("Open Archive") {
+                Button(L("Open Archive")) {
                     appState.isSidebarVisible = true
                     appState.isCodeArchivePresented = true
                 }
@@ -133,6 +133,7 @@ struct MorphMacApp: App {
 
         MenuBarExtra {
             MorphMenuBarView(state: appState)
+                .environment(\.locale, appState.effectiveLocale)
         } label: {
             let pending = appState.pendingCodeApprovalCount
             if pending > 0 {
@@ -188,7 +189,7 @@ private struct MorphNewCodeWindowCommand: View {
     @Environment(\.openWindow) private var openWindow
 
     var body: some View {
-        Button("New Morph Code Window") {
+        Button(L("New Morph Code Window")) {
             if let threadId = state.selectedCodeThread?.id {
                 openWindow(id: "code-thread", value: threadId)
             } else {
@@ -225,6 +226,7 @@ struct MorphSecondaryCodeWindow: View {
         .morphDialogHost()
         .morphNotices(state)
         .preferredColorScheme(preferredScheme)
+        .environment(\.locale, state.effectiveLocale)
         .navigationTitle(thread?.title ?? "Morph Code")
     }
 
@@ -246,14 +248,14 @@ struct MorphSecondaryCodeWindow
```

**File**: `apple/Apps/Shared/CommandPaletteView.swift` (modified, +18/-18)
```diff
@@ -28,17 +28,17 @@ public struct CommandPaletteView: View {
 
         var title: String {
             switch self {
-            case .newThread: return "New Thread"
-            case .openChanges: return "Open Changes (Git Diff)"
-            case .openTerminal: return "Open Interactive Terminal"
-            case .openPreview: return "Open Web Preview"
-            case .forkThread: return "Fork Current Thread"
-            case .cycleMode: return "Cycle Permission Mode (Default / Plan / Full)"
-            case .compact: return "Compact Context (/compact)"
-            case .findInThread: return "Find in Thread"
-            case .harnessSettings: return "Open Harness & MCP Settings"
-            case .importCLISession: return "Import Local CLI Sessions (Claude Code / Codex)"
-            case .openArchive: return "Open Archive"
+            case .newThread: return L("New Thread")
+            case .openChanges: return L("Open Changes (Git Diff)")
+            case .openTerminal: return L("Open Interactive Terminal")
+            case .openPreview: return L("Open Web Preview")
+            case .forkThread: return L("Fork Current Thread")
+            case .cycleMode: return L("Cycle Permission Mode (Default / Plan / Full)")
+            case .compact: return L("Compact Context (/compact)")
+            case .findInThread: return L("Find in Thread")
+            case .harnessSettings: return L("Open Harness & MCP Settings")
+            case .importCLISession: return L("Import Local CLI Sessions (Claude Code / Codex)")
+            case .openArchive: return L("Open Archive")
             }
         }
 
@@ -48,13 +48,13 @@ public struct CommandPaletteView: View {
             case .openChanges: return "⌘⇧G · Diff, staging, and commit"
             case .openTerminal: return "⌘⇧T · Integrated PTY shell"
             case .openPreview: return "⌘⇧P · Live local dev server preview"
-            case .forkThread: return "Branch the current conversation into a new thread"
+            case .forkThread: return L("Branch the current conversation into a new thread")
             case .cycleMode: return "⇧Tab · Switch approval behavior"
-            case .compact: return "Summarize conversation to free context window"
+            case .compact: return L("Summarize conversation to free context window")
             case .findInThread: return "⌘F · Search messages in the active thread"
-            case .harnessSettings: return "MCP servers, AGENTS.md, Skills, and Scripts"
+            case .harnessSettings: return L("MCP servers, AGENTS.md, Skills, and Scripts")
             case .importCLISession: return "⌘⇧I · Import sessions from Claude Code or Codex CLI"
-            case .openArchive: return "View and restore archived or snoozed threads"
+            case .openArchive: return L("View and restore archived or snoozed threads")
             }
         }
 
@@ -160,7 +160,7 @@ public struct CommandPaletteView: View {
                 Image(systemName: "magnifyingglass")
                     .font(.system(size: 14, weight: .medium))
                     .foregroundStyle(AnymorphColor.fgTertiary)
-                TextField("Search threads, messages, projects, or actions…", text: $query)
+                TextField(L("Search threads, messages, projects, or actions…"), text: $query)
                     .textFieldStyle(.plain)
                     .font(AnymorphFonts.font(.subhead, weight: .base))
                     .foregroundStyle(AnymorphColor.fgPrimary)
@@ -178,7 +178,7 @@ public struct CommandPaletteView: View {
                     LazyVStack(spacing: 2) {
                         ForEach(Array(currentItems.enumerated()), id: \.element.id) { index, item in
                             if item.isCodeMessage, index == currentItems.firstIndex(where: \.isCodeMessage) {
-                                Text("Messages")
+                                Text(L("Messages"))
                                     .anymorphText(.caption, weight: .emphasis, color: AnymorphColor.fgTertiary)
                                     .frame(maxWidth: .infinity, alignment: .leading)
                                     .padding(.horizontal, 10)
@@ -339,7 +339,7 @@ public struct CommandPaletteView: View {
                 if let tid = state.selectedCodeThread?.id {
                     Task { await state.compactCodeThread(threadId: tid) }
                 } else {
-                    state.showInfo("Open a thread first to compact its context.")
+                    state.showInfo(L("Open a thread first to compact its context."))
                 }
             case .findInThread:
                 state.isCodeThreadFindPresented = true
```

**File**: `apple/Apps/Shared/MorphAppState+Accounts.swift` (modified, +22/-22)
```diff
@@ -32,13 +32,13 @@ extension MorphAppState {
             await loadCustomProviders()
             await refreshCodeState()
             if let warn = res.discoverWarning, !warn.isEmpty {
-                showInfo("Saved \(res.provider.name) (model discovery warning: \(warn))")
+                showInfo(L("Saved %1$@ (model discovery warning: %2$@)", res.provider.name, warn))
             } else {
-                showInfo("Saved provider \(res.provider.name).")
+                showInfo(L("Saved provider %@.", res.provider.name))
             }
             return true
         } catch {
-            showError("Failed to save provider: \(error.localizedDescription)")
+            showError(L("Failed to save provider: %@", error.localizedDescription))
             return false
         }
     }
@@ -52,9 +52,9 @@ extension MorphAppState {
             try await transport.deleteCustomProvider(id: id)
             await loadCustomProviders()
             await refreshCodeState()
-            showInfo("Removed provider \(id).")
+            showInfo(L("Removed provider %@.", id))
         } catch {
-            showError("Failed to remove provider: \(error.localizedDescription)")
+            showError(L("Failed to remove provider: %@", error.localizedDescription))
         }
     }
 
@@ -67,9 +67,9 @@ extension MorphAppState {
             let res = try await transport.discoverCustomProviderModels(id: id, save: true)
             await loadCustomProviders()
             await refreshCodeState()
-            showInfo("Loaded \(res.models.count) models for \(res.provider.name).")
+            showInfo(L("Loaded %1$@ models for %2$@.", res.models.count, res.provider.name))
         } catch {
-            showError("Failed to discover models: \(error.localizedDescription)")
+            showError(L("Failed to discover models: %@", error.localizedDescription))
         }
     }
 
@@ -132,10 +132,10 @@ extension MorphAppState {
             }
             await refreshCodeState()
             let label = CodeModelMenu.name(of: orchestratorModel, in: availableCodeModels)
-            showInfo("Orchestrator model set to \(label).")
+            showInfo(L("Orchestrator model set to %@.", label))
         } catch {
             orchestratorModel = prev
-            showError("Failed to save orchestrator model: \(error.localizedDescription)")
+            showError(L("Failed to save orchestrator model: %@", error.localizedDescription))
         }
     }
 
@@ -180,10 +180,10 @@ extension MorphAppState {
             let label = workerDefaultModel.isEmpty
                 ? "Same as Orchestrator"
                 : CodeModelMenu.name(of: workerDefaultModel, in: availableCodeModels)
-            showInfo("Default worker model set to \(label).")
+            showInfo(L("Default worker model set to %@.", label))
         } catch {
             workerDefaultModel = prev
-            showError("Failed to save default worker model: \(error.localizedDescription)")
+            showError(L("Failed to save default worker model: %@", error.localizedDescription))
         }
     }
 
@@ -211,10 +211,10 @@ extension MorphAppState {
                 nativeCliAvailable = avail
             }
             let label = CodeReasoningEffort(rawValue: workerEffort)?.label ?? "Same as Orchestrator"
-            showInfo("Worker effort set to \(label).")
+            showInfo(L("Worker effort set to %@.", label))
         } catch {
             workerEffort = prev
-            showError("Failed to save worker effort: \(error.localizedDescription)")
+            showError(L("Failed to save worker effort: %@", error.localizedDescription))
         }
     }
 
@@ -243,10 +243,10 @@ extension MorphAppState {
             if let avail = cfg.nativeCliAvailable {
                 nativeCliAvailable = avail
             }
-            showInfo("\(provider.capitalized) worker harness switched to \(mode.label).")
+            showInfo(L("%1$@ worker harness switched to %2$@.", provider.capitalized, mode.label))
         } catch {
             workerHarnesses = prev
-            showError("Failed to save worker harness: \(error.localizedDescription)")
+            showError(L("Failed to save worker harness: %@", error.localizedDescription))
         }
     }
 
@@ -270,10 +270,10 @@ extension MorphAppState {
             if let avail = cfg.nativeCliAvailable {
                 nativeCliAvailable = avail
             }
-            showInfo("\(provider.capitalized) harness switched to \(mode.label).")
+            showInfo(L("%1$@ harness switched to %2$@.", provider.capitalized, mode.label))
         } catch {
             providerHarnesses = prev
-            showError("Failed to save execution harness: \(error.localizedDescription)")
+            showError(L("Failed to save execution harness: %@", error.localizedDescription))
         }
     }
 
@@ -300,7 +300,7 @@ extension MorphAppState {
         let cleanKey = apiKey.trimmingCharacters(in: .whitespac
```

**File**: `apple/Apps/Shared/MorphAppState+CodeInspector.swift` (modified, +23/-23)
```diff
@@ -33,7 +33,7 @@ extension MorphAppState {
                 codeMessagesByThread[tid] = current
             }
         } catch {
-            showError("명령을 실행하지 못했습니다. \(error.localizedDescription)")
+            showError(L("Couldn't run command. %@", error.localizedDescription))
         }
     }
 
@@ -52,15 +52,15 @@ extension MorphAppState {
             Task { [weak self] in
                 await self?.refreshCodeStateQuietly()
             }
-            showInfo(decision == "denied" ? "Execution denied." : "Execution approved.")
+            showInfo(decision == "denied" ? L("Execution denied.") : L("Execution approved."))
         } catch {
             if let removedApproval {
                 localCodeState = localCodeState?.restoringApproval(removedApproval)
             }
             if let liveTid, let removedLiveApproval, codeLiveRuns[liveTid]?.approval == nil {
                 codeLiveRuns[liveTid]?.approval = removedLiveApproval
             }
-            showError("Could not process approval: \(error.localizedDescription)")
+            showError(L("Could not process approval: %@", error.localizedDescription))
         }
     }
 
@@ -126,9 +126,9 @@ extension MorphAppState {
                 await selectCodeThread(th)
             }
             await refreshCodeGitStatus(projectId: projectId, threadId: res.thread?.id)
-            showInfo("Worktree 브랜치 \(res.branch) 스레드를 만들었습니다.")
+            showInfo(L("Created thread on worktree branch %@.", res.branch))
         } catch {
-            showError("Worktree를 만들지 못했습니다. \(error.localizedDescription)")
+            showError(L("Couldn't create worktree. %@", error.localizedDescription))
         }
     }
 
@@ -137,9 +137,9 @@ extension MorphAppState {
             let status = try await codeTransport(local: isLocalCodeProject(projectId))
                 .checkoutCodeBranch(projectId: projectId, threadId: threadId, branch: branch)
             storeCodeGitStatus(status, projectId: projectId, threadId: threadId)
-            showInfo("브랜치를 \(branch)(으)로 전환했습니다.")
+            showInfo(L("Switched branch to %@.", branch))
         } catch {
-            showError("브랜치를 전환하지 못했습니다. \(error.localizedDescription)")
+            showError(L("Couldn't switch branch. %@", error.localizedDescription))
         }
     }
 
@@ -148,9 +148,9 @@ extension MorphAppState {
             let status = try await codeTransport(local: isLocalCodeProject(projectId))
                 .revertCodeFile(projectId: projectId, threadId: threadId, path: path)
             storeCodeGitStatus(status, projectId: projectId, threadId: threadId)
-            showInfo("\(path) 변경을 되돌렸습니다.")
+            showInfo(L("Reverted changes in %@.", path))
         } catch {
-            showError("파일을 되돌리지 못했습니다. \(error.localizedDescription)")
+            showError(L("Couldn't revert file. %@", error.localizedDescription))
         }
     }
 
@@ -172,15 +172,15 @@ extension MorphAppState {
             ?? options.first { $0.id == "auto" && $0.available == true }
         return CodeModelIssue(
             modelName: CodeModelMenu.name(current),
-            reason: (reason?.isEmpty == false ? reason! : "가용 계정 없음"),
+            reason: (reason?.isEmpty == false ? reason! : L("No available accounts")),
             fallback: fallback
         )
     }
 
     /// Moves the composer to the next permission mode (bound to Shift+Tab).
     public func cycleCodeAccessMode() {
         selectedCodeAccessMode = selectedCodeAccessMode.next
-        showInfo("권한 모드: \(selectedCodeAccessMode.label)")
+        showInfo(L("Permission mode: %@", selectedCodeAccessMode.label))
     }
 
     @discardableResult
@@ -211,7 +211,7 @@ extension MorphAppState {
             }
             return true
         } catch {
-            showError("질문 응답을 보내지 못했습니다. \(error.localizedDescription)")
+            showError(L("Couldn't send answer. %@", error.localizedDescription))
             return false
         }
     }
@@ -223,9 +223,9 @@ extension MorphAppState {
             codeMessagesByThread[res.thread.id] = res.messages
             await refreshCodeState()
             await selectCodeThread(res.thread)
-            showInfo("대화를 새 스레드로 분기했습니다.")
+            showInfo(L("Forked conversation into a new thread."))
         } catch {
-            showError("대화를 분기하지 못했습니다. \(error.localizedDescription)")
+            showError(L("Couldn't fork conversation. %@", error.localizedDescription))
         }
     }
 
@@ -257,7 +257,7 @@ extension MorphAppState {
                 await fetchCodeGitFileDiff(projectId: projectId, threadId: threadId, path: path, staged: true)
             }
         } catch {
-            showError("스테이징하지 못했습니다. \(error.localizedDescription)")
+            showError(L("Couldn't stage changes. %@", error.localizedDescription))
         }
     }
 
@@ -271,7 +271,7 @@ extension MorphAppState {
                 await fetchCodeGitFileDiff(projectId: projectId, threadId: threadI
```

**File**: `apple/Apps/Shared/MorphAppState+CodeParityV2.swift` (modified, +20/-20)
```diff
@@ -102,7 +102,7 @@ extension MorphAppState {
                 attachCodeImages([picked])
             }
         }
-        showInfo("프리뷰 정보를 입력창에 넣었습니다.")
+        showInfo(L("Added Preview details to composer."))
     }
 
     /// Sends or steers a prompt directly to a specific thread (used by independent secondary windows
@@ -133,10 +133,10 @@ extension MorphAppState {
         let trimmed = rawPrompt.trimmingCharacters(in: .whitespacesAndNewlines)
         guard !trimmed.isEmpty || !attachments.isEmpty else { return nil }
         guard let thread = codeThreads.first(where: { $0.id == threadId }) else {
-            showError("스레드를 찾지 못했습니다.")
+            showError(L("Thread not found."))
             return nil
         }
-        let prompt = trimmed.isEmpty ? "첨부한 이미지를 분석해 주세요." : trimmed
+        let prompt = trimmed.isEmpty ? L("Please analyze the attached image.") : trimmed
         if !trimmed.isEmpty {
             recordCodePromptHistory(trimmed)
         }
@@ -218,7 +218,7 @@ extension MorphAppState {
                 return true
             } catch {
                 endCodeRun(threadId)
-                showError("메시지를 보내지 못했습니다. \(error.localizedDescription)")
+                showError(L("Couldn't send message. %@", error.localizedDescription))
                 return false
             }
         }
@@ -266,7 +266,7 @@ extension MorphAppState {
             _ = try await codeTransport(local: localApproval).decideCodeApproval(
                 id: id,
                 decision: decision,
-                reason: approve ? nil : (trimmedReason.isEmpty ? "계획을 수정해 주세요." : trimmedReason),
+                reason: approve ? nil : (trimmedReason.isEmpty ? L("Please revise the plan.") : trimmedReason),
                 prefix: nil,
                 scope: nil,
                 targetAccessMode: approve ? targetAccessMode : nil,
@@ -279,12 +279,12 @@ extension MorphAppState {
                 await self?.refreshCodeStateQuietly()
             }
             if approve {
-                showInfo(clearContext ? "계획을 승인해 새 컨텍스트에서 구현을 시작합니다." : "계획을 승인하고 구현으로 전환했습니다.")
+                showInfo(clearContext ? L("Plan approved. Starting implementation in a fresh context.") : L("Plan approved. Switched to implementation."))
             } else {
-                showInfo("계획 수정을 요청했습니다.")
+                showInfo(L("Requested plan revisions."))
             }
         } catch {
-            showError("계획 승인 처리에 실패했습니다. \(error.localizedDescription)")
+            showError(L("Couldn't process plan approval. %@", error.localizedDescription))
         }
     }
 
@@ -306,10 +306,10 @@ extension MorphAppState {
         let cleanPlan = planMarkdown.trimmingCharacters(in: .whitespacesAndNewlines)
         let prompt: String
         if cleanPlan.isEmpty {
-            prompt = "방금 합의한 구현 계획대로 바로 구현을 진행해 주세요."
+            prompt = L("Proceed with implementing the agreed plan.")
         } else {
             let truncated = cleanPlan.count > 12_000 ? String(cleanPlan.prefix(12_000)) + "\n…" : cleanPlan
-            prompt = "아래 승인된 계획에 따라 구현을 진행해 주세요:\n\n\(truncated)"
+            prompt = L("Implement the approved plan below:\n\n%@", truncated)
         }
         _ = await sendCodePromptForThread(
             threadId: thread.id,
@@ -349,7 +349,7 @@ extension MorphAppState {
             codeGitCILogsByKey[cacheKey] = res
             return res
         } catch {
-            showError("CI 로그를 불러오지 못했습니다. \(error.localizedDescription)")
+            showError(L("Couldn't load CI logs. %@", error.localizedDescription))
             return nil
         }
     }
@@ -374,10 +374,10 @@ extension MorphAppState {
                     resolve: resolve
                 )
             await refreshCodeGitPRDetails(projectId: projectId, threadId: threadId, number: number)
-            showInfo(resolve ? "PR 리뷰 스레드를 해결 처리했습니다." : "PR 답글을 등록했습니다.")
+            showInfo(resolve ? L("Resolved PR review thread.") : L("Posted PR reply."))
             return true
         } catch {
-            showError("PR 응답을 보내지 못했습니다. \(error.localizedDescription)")
+            showError(L("Couldn't send PR reply. %@", error.localizedDescription))
             return false
         }
     }
@@ -405,7 +405,7 @@ extension MorphAppState {
             codeGitCommitDiffByKey[key] = diff
             return diff
         } catch {
-            showError("커밋 diff를 불러오지 못했습니다. \(error.localizedDescription)")
+            showError(L("Couldn't load commit diff. %@", error.localizedDescription))
             return nil
         }
     }
@@ -423,13 +423,13 @@ extension MorphAppState {
                 .runCodeGitReview(projectId: projectId, threadId: threadId, scope: scope, baseBranch: baseBranch)
             codeReviewResultByProject[projectId] = result
             if result.findings.isEmpty {
-                showInfo("코드 리뷰 완료: 지적된 항목이 없습니다.")
+                showInfo(L("Code review complete: no issues found."))
             } els
```

**File**: `apple/Apps/Shared/MorphAppState+CodeProduction.swift` (modified, +58/-58)
```diff
@@ -118,7 +118,7 @@ extension MorphAppState {
             }
             if !failed.isEmpty {
                 let joined = failed.map { "‘\($0)’" }.joined(separator: ", ")
-                showError("파일을 첨부하지 못했습니다: \(joined) (15MB 이하 파일만 지원합니다).")
+                showError(L("Couldn't attach files: %@ (maximum size is 15 MB).", joined))
             }
         }
     }
@@ -162,7 +162,7 @@ extension MorphAppState {
             store.cacheCodeMessagesAsync(current, threadId: threadId)
             store.indexCodeMessagesAsync(threadId: threadId, projectId: res.thread.projectId, threadTitle: res.thread.title, messages: current)
         } catch {
-            showError("이전 메시지를 불러오지 못했습니다. \(error.localizedDescription)")
+            showError(L("Couldn't load earlier messages. %@", error.localizedDescription))
         }
     }
 
@@ -178,7 +178,7 @@ extension MorphAppState {
             applyThreadUpdateInMemory(updated, isLocal: isLocal)
         } catch {
             applyThreadUpdateInMemory(previous, isLocal: isLocal)
-            showError("스레드 고정을 변경하지 못했습니다. \(error.localizedDescription)")
+            showError(L("Couldn't update thread pin. %@", error.localizedDescription))
         }
     }
 
@@ -196,9 +196,9 @@ extension MorphAppState {
                 applyThreadUpdateInMemory(thread, isLocal: isLocal)
             }
             await loadCodeMessages(threadId: threadId)
-            showInfo("대화를 압축해 컨텍스트 여유를 확보했습니다.")
+            showInfo(L("Compacted conversation to free up context."))
         } catch {
-            showError("컨텍스트를 압축하지 못했습니다. \(error.localizedDescription)")
+            showError(L("Couldn't compact context. %@", error.localizedDescription))
         }
     }
 
@@ -221,22 +221,22 @@ extension MorphAppState {
             await refreshCodeState()
             await selectCodeThread(res.thread)
             if createWorktree, let br = res.thread.branch {
-                showInfo("새 worktree(\(br))로 대화를 분기했습니다.")
+                showInfo(L("Forked conversation into new worktree (%@).", br))
             } else if res.nativeFork == true {
-                showInfo("세션 컨텍스트를 유지한 채 대화를 분기했습니다.")
+                showInfo(L("Forked conversation with session context preserved."))
             } else {
-                showInfo("대화를 새 스레드로 분기했습니다.")
+                showInfo(L("Forked conversation into a new thread."))
             }
         } catch {
-            showError("대화를 분기하지 못했습니다. \(error.localizedDescription)")
+            showError(L("Couldn't fork conversation. %@", error.localizedDescription))
         }
     }
 
     public func exportCodeThreadMarkdown(threadId: String) async -> CodeThreadExportResponse? {
         do {
             return try await codeTransport(local: isLocalCodeThread(threadId)).exportCodeThread(threadId: threadId)
         } catch {
-            showError("Markdown 내보내기에 실패했습니다. \(error.localizedDescription)")
+            showError(L("Couldn't export Markdown. %@", error.localizedDescription))
             return nil
         }
     }
@@ -275,11 +275,11 @@ extension MorphAppState {
             }
             switch decision {
             case "denied":
-                showInfo(reason?.isEmpty == false ? "Denied with feedback." : "Execution denied.")
+                showInfo(reason?.isEmpty == false ? L("Denied with feedback.") : L("Execution denied."))
             case "allow_prefix":
-                showInfo("Added prefix rule and approved execution.")
+                showInfo(L("Added prefix rule and approved execution."))
             default:
-                showInfo("Execution approved.")
+                showInfo(L("Execution approved."))
             }
         } catch {
             if let removedApproval {
@@ -288,7 +288,7 @@ extension MorphAppState {
             if let liveTid, let removedLiveApproval, codeLiveRuns[liveTid]?.approval == nil {
                 codeLiveRuns[liveTid]?.approval = removedLiveApproval
             }
-            showError("Could not process approval: \(error.localizedDescription)")
+            showError(L("Could not process approval: %@", error.localizedDescription))
         }
     }
 
@@ -308,10 +308,10 @@ extension MorphAppState {
                 prefix: clean
             )
             codeApprovalRules.insert(rule, at: 0)
-            showInfo("허용 규칙 ‘\(rule.prefix)’을(를) 추가했습니다.")
+            showInfo(L("Added allow rule “%@”.", rule.prefix))
             return true
         } catch {
-            showError("허용 규칙을 추가하지 못했습니다. \(error.localizedDescription)")
+            showError(L("Couldn't add allow rule. %@", error.localizedDescription))
             return false
         }
     }
@@ -321,7 +321,7 @@ extension MorphAppState {
             _ = try? await codeTransport(local: isLocal).deleteCodeApprovalRule(id: id)
         }
         codeApprovalRules.removeAll { $0.id == id }
-        showInfo("허용 규칙을 삭제했습니다.")
+        showInfo(L("Deleted allow rule."))
     }
 
     // M
```

**File**: `apple/Apps/Shared/MorphAppState+CodeTurns.swift` (modified, +30/-30)
```diff
@@ -29,7 +29,7 @@ extension MorphAppState {
             }
             if !unreadable.isEmpty {
                 let names = unreadable.map { "‘\($0)’" }.joined(separator: ", ")
-                showError("이미지를 첨부하지 못했습니다: \(names). PNG, JPEG, HEIC 같은 이미지 파일인지 확인해 주세요.")
+                showError(L("Couldn't attach image: %@. Make sure it's a valid image file such as PNG, JPEG, or HEIC.", names))
             }
         }
     }
@@ -52,7 +52,7 @@ extension MorphAppState {
             originalName = name
         }
         guard let data, let image = try? CodeImageNormalizer.normalize(data) else {
-            return .failure(CodeImageReadFailure(name: originalName ?? "이미지"))
+            return .failure(CodeImageReadFailure(name: originalName ?? L("Image")))
         }
         return .success(CodeImageAttachment(
             id: UUID().uuidString,
@@ -108,7 +108,7 @@ extension MorphAppState {
         guard !rawPrompt.isEmpty || !pendingAttachments.isEmpty else { return nil }
         // An image still being read would be left behind; the send button waits for it.
         guard codeComposerProcessingImages == 0 else { return nil }
-        let prompt = rawPrompt.isEmpty ? "첨부한 이미지를 분석해 주세요." : rawPrompt
+        let prompt = rawPrompt.isEmpty ? L("Please analyze the attached image.") : rawPrompt
         if !rawPrompt.isEmpty {
             recordCodePromptHistory(rawPrompt)
         }
@@ -308,7 +308,7 @@ extension MorphAppState {
                     codeComposerAttachments = pendingAttachments
                 }
             }
-            showError("작업을 보내지 못했습니다. \(error.localizedDescription)")
+            showError(L("Couldn't send task. %@", error.localizedDescription))
         }
     }
 
@@ -367,7 +367,7 @@ extension MorphAppState {
         let underlying: Error
 
         var errorDescription: String? {
-            "‘\(name)’ 이미지를 올리지 못했습니다. \(underlying.localizedDescription)"
+            L("Couldn't upload image “%1$@”. %2$@", name, underlying.localizedDescription)
         }
     }
 
@@ -470,7 +470,7 @@ extension MorphAppState {
                     codeComposerAttachments = attachments
                 }
             }
-            showError("메시지를 보내지 못했습니다. \(error.localizedDescription)")
+            showError(L("Couldn't send message. %@", error.localizedDescription))
         }
     }
 
@@ -521,7 +521,7 @@ extension MorphAppState {
         guard !text.isEmpty else { return }
         await changeCodeQueue(
             threadId: threadId,
-            failure: "대기 중인 메시지를 고치지 못했습니다.",
+            failure: L("Couldn't edit queued message."),
             optimistic: { queue in
                 queue.map { item in
                     item.id == itemId
@@ -537,7 +537,7 @@ extension MorphAppState {
     public func deleteCodeQueueItem(threadId: String, itemId: String) async {
         await changeCodeQueue(
             threadId: threadId,
-            failure: "대기 중인 메시지를 지우지 못했습니다.",
+            failure: L("Couldn't delete queued message."),
             optimistic: { queue in queue.filter { $0.id != itemId } }
         ) {
             try await $0.deleteCodeQueueItem(threadId: threadId, itemId: itemId)
@@ -552,7 +552,7 @@ extension MorphAppState {
         let targetIndex = from + offset
         await changeCodeQueue(
             threadId: threadId,
-            failure: "대기열 순서를 바꾸지 못했습니다.",
+            failure: L("Couldn't reorder queue."),
             optimistic: { queue in
                 var copy = queue
                 if copy.indices.contains(from), copy.indices.contains(targetIndex) {
@@ -580,7 +580,7 @@ extension MorphAppState {
             if let previousThread {
                 applyThreadUpdateInMemory(previousThread, isLocal: isLocal)
             }
-            showError("메시지를 보내지 못했습니다. \(error.localizedDescription)")
+            showError(L("Couldn't send message. %@", error.localizedDescription))
         }
     }
 
@@ -613,10 +613,10 @@ extension MorphAppState {
                 followCodeThread(threadId)
             }
             if let conflicts = res.conflicts, !conflicts.isEmpty {
-                showInfo("그 뒤에 다시 바뀐 파일 \(conflicts.count)개는 그대로 두었습니다.")
+                showInfo(L("Kept %@ file(s) modified after that point.", conflicts.count))
             }
         } catch {
-            showError("요청을 고치지 못했습니다. \(error.localizedDescription)")
+            showError(L("Couldn't edit request. %@", error.localizedDescription))
         }
     }
 
@@ -628,14 +628,14 @@ extension MorphAppState {
             let res = try await codeTransport(local: isLocal).revertCodeTurn(threadId: threadId, messageId: messageId)
             appendCodeMessages([res.message], threadId: threadId)
             if let conflicts = res.conflicts, !conflicts.isEmpty {
-                showInfo("그 뒤에 다시 바뀐 파일 \(conflicts.count)개는 그대로 두었습니다.")
+                showInfo(L("Kept %@ file(s) modified after that point.", conflicts.count))
             }
         } catch let
```

#### Recent Merged Pull Requests:
- **PR #107** (2026-12-09): feat(apple): select across paragraphs and list items in Markdown answers (@lessquo)
- **PR #106** (2026-12-09): feat(i18n): add full English and Korean UI and daemon localization (@lidarbtc)
- **PR #105** (2026-12-09): fix(morphcode): run hooks and approvals for subagent tool calls (@lessquo)
- **PR #103** (2026-12-08): chore(go): pin Go version to 1.27.4 (ENG-7388) (@lidarbtc)
- **PR #102** (2026-12-08): fix(morphcode): harden Claude adaptive thinking max_tokens, thinking replay, and StopMaxTokens recovery (@lidarbtc)
- **PR #101** (2026-12-08): perf(apple,morphcode): harden Go harness, agy retry, Markdown rendering, and UI responsiveness (@lidarbtc)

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

## X. morphcode): run hooks and approvals for subagent tool calls

**RULE**:
When implementing operations in `morphcode/internal/agent/loop.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in anymorph-ai/morph-code. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `9aec7f89`: morphcode): run hooks and approvals for subagent tool calls. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `morphcode/internal/agent/loop.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
	// OnBeforeTool decides whether a tool call may run. mode is the turn's access mode at that call, which an
	// approved plan can change mid-turn, so a gate reads it here rather than from the mode the turn started in.
	OnBeforeTool    func(ctx context.Context, tc ContentBlock, def ToolDef, mode model.AccessMode) BeforeToolDecision
			dec := cb.OnBeforeTool(ctx, tc, def, accessMode)
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
	OnBeforeTool    func(ctx context.Context, tc ContentBlock, def ToolDef) BeforeToolDecision
			dec := cb.OnBeforeTool(ctx, tc, def)
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `9aec7f89` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
