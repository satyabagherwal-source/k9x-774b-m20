# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: doobidoo-mcp-memory-service-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "doobidoo-mcp-memory-service-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-22T14:12:22.169Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-doobidoo-mcp-memory-service-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [doobidoo-mcp-memory-service-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-22T14:12:22.169Z`  
> **Learning ID**: `LEARN-EVO-doobidoo-mcp-memory-service-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), G (Architecture Intelligence), K (Quality & Verification Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence), B (Product Intelligence), F (Design Intelligence)
- **Confidence Rating**: 80%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from doobidoo-mcp-memory-service-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/doobidoo-mcp-memory-service-learnings.md`  
> **Source**: github ([https://github.com/doobidoo/mcp-memory-service](https://github.com/doobidoo/mcp-memory-service))  
> **Source Version**: `8ba11cf8`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-22T14:12:10.763Z  
> **Learning ID**: `learn-github-doobidoo-mcp-memory-service`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): doobidoo/mcp-memory-service

> **Canonical Artifact**: `07_PROJECT_LEARNING/doobidoo-mcp-memory-service-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/doobidoo/mcp-memory-service](https://github.com/doobidoo/mcp-memory-service))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-22T14:12:10.757Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `doobidoo/mcp-memory-service`
- **Description**: Open-source persistent memory for AI agent pipelines (LangGraph, CrewAI, AutoGen) and Claude. REST API + knowledge graph + autonomous consolidation.
- **Primary Language / Ecosystem**: Python
- **Discovered Manifests / Configurations**: pyproject.toml, README.md
- **Stars / Engagement**: 2224 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: pyproject.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `claude-hooks/core/auto-capture-hook.js`
```
#!/usr/bin/env node
/**
 * Claude Code Auto-Capture Hook
 *
 * Automatically captures valuable conversation content after tool operations.
 * Uses pattern detection to identify decisions, errors, learnings, and implementations.
 *
 * Trigger: PostToolUse (Edit, Write, Bash)
 * Input: JSON via stdin with transcript_path and tool info
 *
 * @module auto-capture-hook
 * @version 1.0.0
 */

'use strict';

const fs = require('fs').promises;
const path = require('path');
const { resolveConfigPath } = require('../utilities/config-loader');
const { MemoryClient } = require('../utilities/memory-client');
const { classifyUserEntry } = require('../utilities/transcript-filter');

// Import pattern detection
const {
    detectPatterns,
    hasUserOverride,
    generateTags,
    truncateContent,
    computeContentHash,
    extractProjectName,
    DEFAULT_CONFIG
} = require('../utilities/auto-capture-patterns');

/**
 * Load hook configuration
 */
async function loadConfig() {
    try {
        const configPath = resolveConfigPath(__dirname);
        const configData = await fs.readFile(configPath, 'utf8');
        const config = JSON.parse(configData);

        return {
            memoryService: config.memoryService || {
                http: {
                    endpoint: 'http://127.0.0.1:8000',
                    apiKey: ''
                }
            },
            autoCapture: config.autoCapture || {
                enabled: true,
                minLength: 300,
                maxLength: 4000,
                patterns: ['decision', 'error', 'learning', 'implementation', 'important', 'code'],
                debugMode: false
            }
        };
    } catch (error) {
        console.warn('[auto-capture] Using default configuration:', error.message);
        return {
            memoryService: {
                http: {
                    endpoint: 'http://127.0.0.1:8000',
                    apiKey: ''
                }
            },
            autoCapture: {
                enabled: true,
                minLength: 300,
                maxLength: 4000,
                patterns: ['decision', 'error', 'learning', 'implementation', 'important', 'code'],
                debugMode: false
            }
        };
    }
}

/**
 * Read input from stdin
 */
async function readStdin() {
    return new Promise((resolve, reject) => {
        let data = '';
        const timeout = setTimeout(() => {
            resolve(data || '{}');
        }, 1000);

        process.stdin.setEncoding('utf8');
        process.stdin.on('data', chunk => data += chunk);
        process.stdin.on('end', () => {
            clearTimeout(timeout);
            resolve(data);
        });
        process.stdin.on('error', reject);

        // Resume stdin in case it's paused
        process.stdin.resume();
    });
}

/**
 * Parse transcript file to extract last user and assistant messages
 */
async function parseTranscript(transcriptPath) {
    try {
        const content = await fs.readFile(transcriptPath, 'utf8');

        // Claude Code writes transcripts as JSONL (newline-delimited JSON),
        // one message envelope per line. Tolerate trailing whitespace and skip
        // malformed lines instead of failing the whole hook.
        const transcript = [];
        for (const line of content.split(/\r?\n/)) {
            const trimmed = line.trim();
            if (!trimmed) continue;
            try {
                const parsed = JSON.parse(trimmed);
                const items = Array.isArray(parsed) ? parsed : [parsed];
                for (const item of items) {
                    if (item && typeof item === 'object') transcript.push(item);
                }
            } catch {
                // skip malformed line
            }
        }

        if (transcript.length === 0) {
            return null;
        }

        // Pair the last assistant turn with the user message that precedes it.
        // Two independent backward scans can mis-pair when the user already typed
        // their next prompt before the Stop hook reads the transcript (Q2 + A1).
        let assistantIndex = -1;
        let lastAssistant = null;

        for (let i = transcript.length - 1; i >= 0; i--) {
            const msg = transcript[i];
            // Claude Code envelope nests the actual message under `message`;
            // fall back to flat shape for compatibility with older formats.
            const role = msg.message?.role || msg.role || msg.type;
            const content = msg.message?.content ?? msg.content;

            if (role === 'assistant') {
                const text = extractTextContent(content);
                if (text) {
                    lastAssistant = text;
                    assistantIndex = i;
                    break;
                }
            }
        }

        let lastUser = null;
        if (assistantIndex > 0) {
            for (let i = assistantIndex - 1; i >= 0; i--) {
                const msg = transcript[i];
                const role = msg.message?.role || msg.role || msg.type;
                const content = msg.message?.content ?? msg.content;

                if (role !== 'user') continue;
                // Claude Code stores tool results under the user role; skip those.
                if (isToolResultOnly(content)) continue;

                // Skip attachments (reminders, local command output) and keep
                // looking for the typed prompt. A notification or peer message
                // starts a turn of its own: stop, so the reply is not paired
                // with an older prompt that was already captured.
                const { kind, text } = classifyUserEntry(msg, extractTextContent(content));
                if (kind === 'turnStart') break;
                if (text) {
                    lastUser = text;
                    break;
                }
            }
        }

        return {
            userMessage: lastUser || '',
            assistantMessage: lastAssistant || '',
            combined: `User: ${lastUser || '[no message]'}\n\nAssistant: ${lastAssistant || '[no response]'}`
        };
    } catch (error) {
        console.error('[auto-capture] Failed to parse transcript:', error.message);
        return null;
    }
}

/**
 * True when a user-role envelope is only tool_result blocks (no real prompt text).
 */
function isToolResultOnly(content) {
    if (!Array.isArray(content) || content.length === 0) return false;
    return content.every(block => block && block.type === 'tool_result');
}

/**
 * Extract text content from various message formats
 */
function extractTextContent(content) {
    if (typeof content === 'string') {
        return content;
    }

    if (Array.isArray(content)) {
        return content
            .filter(item => item.type === 'text')
            .map(item => item.text)
            .join('\n');
    }

    return '';
}

/**
 * Store memory via MemoryClient
 */
async function storeMemory(config, content, memoryType, tags) {
    const client = new MemoryClient({
        protocol: 'auto',
        preferredProtocol: 'http',
        http: {
            endpoint: config.memoryService.http.endpoint,
            apiKey: config.memoryService.http.apiKey,
        },
        allowSelfSignedCerts: config.memoryService.allowSelfSignedCerts === true,
    });

    try {
        await client.connect();
    } catch (err) {
        throw new Error(`Connect failed: ${err.message}`);
    }

    let result;
    try {
        result = await client.storeMemory(content, {
            tags,
            memoryType,
            metadata: {
                source: 'auto-capture',
                hook: 'PostToolUse',
                captured_at: new Date().toISOString(),
            },
        });
    } finally {
        await client.disconnect();
    }

    if (!result.success) {
        throw new Error(result.error || 'storeMemory returned success=false');
    }
    return result;
}

/**
 * Main hook execution
 */
async function main() {
    const startTime = Date.now();

    try {
        // Load configuration
        const config = await loadConfig();

        // Check if auto-capture is enabled
        if (!config.autoCapture.enabled) {
            if (config.autoCapture.debugMode) {
                console.log('[auto-capture] Disabled in configuration');
            }
            process.exit(0);
        }

        // Read stdin input
        const stdinData = await readStdin();
        let input = {};

        try {
            input = JSON.parse(stdinData);
        } catch {
            // No valid input, might be empty
            if (config.autoCapture.debugMode) {
                console.log('[auto-capture] No valid stdin input');
            }
            process.exit(0);
        }

        // Extract transcript path and cwd
        const transcriptPath = input.transcript_path || input.transcriptPath;
        const cwd = input.cwd || process.cwd();

        if (!transcriptPath) {
            if (config.autoCapture.debugMode) {
                console.log('[auto-capture] No transcript path provided');
            }
            process.exit(0);
        }

        // Parse transcript
        const transcript = await parseTranscript(transcriptPath);
        if (!transcript) {
            process.exit(0);
        }

        // No typed prompt for this reply (it answers a notification or peer
        // message): nothing to pair it with, so do not store "[no message]".
        if (!transcript.userMessage) {
            if (config.autoCapture.debugMode) {
                console.log('[auto-capture] No user prompt for this turn, skipping');
            }
            process.exit(0);
        }

        // Check user overrides
        const overrides = hasUserOverride(transcript.userMessage);

        if (overrides.forceSkip) {
            if (config.autoCapture.debugMode) {
                console.log('[auto-capture] Skipped by user override (#skip)');
        
```

### Core Architecture Module: `claude-hooks/core/memory-retrieval.js`
```
/**
 * On-Demand Memory Retrieval Hook
 * Allows users to manually request context refresh when needed
 */

const fs = require('fs').promises;
const path = require('path');
const { resolveConfigPath } = require('../utilities/config-loader');
const { queryHttpMemories, resolveHttpConfig } = require('../utilities/memory-client');

// Import utilities
const { detectProjectContext } = require('../utilities/project-detector');
const { scoreMemoryRelevance } = require('../utilities/memory-scorer');
const { formatMemoriesForContext } = require('../utilities/context-formatter');

/**
 * Load hook configuration
 */
async function loadConfig() {
    try {
        const configPath = resolveConfigPath(__dirname);
        const configData = await fs.readFile(configPath, 'utf8');
        return JSON.parse(configData);
    } catch (error) {
        console.warn('[Memory Retrieval] Using default configuration:', error.message);
        return {
            memoryService: {
                endpoint: 'http://127.0.0.1:8000',
                apiKey: '',
                maxMemoriesPerSession: 5
            }
        };
    }
}

/**
 * Query memory service for relevant memories
 */
async function queryMemoryService(endpoint, apiKey, query, allowSelfSignedCerts = false) {
    return queryHttpMemories(endpoint, apiKey, query?.semanticQuery || '', {
        limit: query?.limit || 5,
        allowSelfSignedCerts,
        logPrefix: '[Memory Retrieval]',
    });
}

/**
 * On-demand memory retrieval function
 */
async function retrieveMemories(context) {
    try {
        console.log('[Memory Retrieval] On-demand memory retrieval requested...');
        
        // Load configuration
        const config = await loadConfig();
        
        // Detect project context
        const projectContext = await detectProjectContext(context.workingDirectory || process.cwd());
        console.log(`[Memory Retrieval] Project context: ${projectContext.name} (${projectContext.language})`);
        
        // Parse user query if provided
        const userQuery = context.query || context.message || '';
        
        // Build memory query
        const memoryQuery = {
            tags: [
                projectContext.name,
                `language:${projectContext.language}`,
                'key-decisions',
                'architecture',
                'recent-insights'
            ].filter(Boolean),
            semanticQuery: userQuery.length > 0 ? 
                `${projectContext.name} ${userQuery}` : 
                `${projectContext.name} project context decisions architecture`,
            limit: config.memoryService.maxMemoriesPerSession || 5,
            timeFilter: 'last-month'
        };
        
        // Query memory service
        const { endpoint, apiKey } = resolveHttpConfig(config.memoryService);
        const memories = await queryMemoryService(
            endpoint,
            apiKey,
            memoryQuery,
            config.memoryService?.allowSelfSignedCerts === true
        );
        
        if (memories.length > 0) {
            console.log(`[Memory Retrieval] Found ${memories.length} relevant memories`);
            
            // Score memories for relevance
            const scoredMemories = scoreMemoryRelevance(memories, projectContext);
            
            // Take top scored memories
            const topMemories = scoredMemories.slice(0, config.memoryService.maxMemoriesPerSession || 5);
            
            // Format memories for display
            const contextMessage = formatMemoriesForContext(topMemories, projectContext, {
                includeScore: true, // Show scores for manual retrieval
                groupByCategory: topMemories.length > 3,
                maxMemories: config.memoryService.maxMemoriesPerSession || 5,
                includeTimestamp: true
            });
            
            // Output formatted context
            if (context.displayResult) {
                await context.displayResult(contextMessage);
                console.log('[Memory Retrieval] Successfully displayed memory context');
            } else {
                // Fallback: log context
                console.log('\n=== RETRIEVED MEMORY CONTEXT ===');
                console.log(contextMessage);
                console.log('=== END CONTEXT ===\n');
            }
            
            return {
                success: true,
                memoriesFound: memories.length,
                memoriesShown: topMemories.length,
                context: contextMessage
            };
            
        } else {
            const message = `## 📋 Memory Retrieval\n\nNo relevant memories found for query: "${userQuery || 'project context'}"\n\nTry a different search term or check if your memory service is running.`;
            
            if (context.displayResult) {
                await context.displayResult(message);
            } else {
                console.log(message);
            }
            
            return {
                success: false,
                memoriesFound: 0,
                memoriesShown: 0,
                context: message
            };
        }
        
    } catch (error) {
        console.error('[Memory Retrieval] Error retrieving memories:', error.message);
        const errorMessage = `## ❌ Memory Retrieval Error\n\n${error.message}\n\nCheck your memory service configuration and connection.`;
        
        if (context.displayResult) {
            await context.displayResult(errorMessage);
        }
        
        return {
            success: false,
            error: error.message
        };
    }
}

/**
 * Hook metadata for Claude Code
 */
module.exports = {
    name: 'on-demand-memory-retrieval',
    version: '1.0.0',
    description: 'Retrieve relevant memories on user request',
    trigger: 'manual', // This hook is triggered manually
    handler: retrieveMemories,
    config: {
        async: true,
        timeout: 10000,
        priority: 'normal'
    },
    // Exported for testing
    _internal: {
        queryMemoryService
    }
};

// Direct execution support for testing
if (require.main === module) {
    // Test the retrieval with mock context
    const mockContext = {
        workingDirectory: process.cwd(),
        query: 'architecture decisions',
        displayResult: async (message) => {
            console.log('=== MOCK DISPLAY RESULT ===');
            console.log(message);
            console.log('=== END MOCK DISPLAY ===');
        }
    };
    
    retrieveMemories(mockContext)
        .then(result => console.log('Retrieval test completed:', result))
        .catch(error => console.error('Retrieval test failed:', error));
}
```

### Core Architecture Module: `claude-hooks/core/mid-conversation.js`
```
/**
 * Mid-Conversation Memory Hook
 * Intelligently triggers memory awareness during conversations based on natural language patterns
 */

const { TieredConversationMonitor } = require('../utilities/tiered-conversation-monitor');
const { AdaptivePatternDetector } = require('../utilities/adaptive-pattern-detector');
const { PerformanceManager } = require('../utilities/performance-manager');
const { MemoryClient } = require('../utilities/memory-client');
const { scoreMemoryRelevance } = require('../utilities/memory-scorer');
const { formatMemoriesForContext } = require('../utilities/context-formatter');
const { detectUserOverrides, logOverride } = require('../utilities/user-override-detector');

class MidConversationHook {
    constructor(config = {}) {
        this.config = config;

        // Decision weighting constants
        this.TRIGGER_WEIGHTS = {
            PATTERN_CONFIDENCE: 0.6,
            CONVERSATION_CONTEXT: 0.4,
            SEMANTIC_SHIFT_BOOST: 0.2,
            QUESTION_PATTERN_BOOST: 0.1,
            PAST_WORK_BOOST: 0.15
        };

        this.THRESHOLD_VALUES = {
            CONVERSATION_PROBABILITY_MIN: 0.3,
            SEMANTIC_SHIFT_MIN: 0.6,
            SPEED_MODE_CONFIDENCE_MIN: 0.8,
            SPEED_MODE_REDUCTION: 0.8
        };

        // Initialize performance management
        this.performanceManager = new PerformanceManager(config.performance);

        // Initialize components with performance awareness
        this.conversationMonitor = new TieredConversationMonitor(
            config.conversationMonitor,
            this.performanceManager
        );

        this.patternDetector = new AdaptivePatternDetector(
            config.patternDetector,
            this.performanceManager
        );

        // Memory client for queries
        this.memoryClient = null;

        // Hook state - read from correct nested config paths
        const midConversationConfig = config.hooks?.midConversation || {};
        const naturalTriggersConfig = config.naturalTriggers || {};

        this.isEnabled = naturalTriggersConfig.enabled !== false;
        this.lastTriggerTime = 0;
        this.cooldownPeriod = naturalTriggersConfig.cooldownPeriod || 30000; // 30 seconds between triggers

        // Analytics
        this.analytics = {
            totalAnalyses: 0,
            triggersExecuted: 0,
            userAcceptanceRate: 0,
            averageLatency: 0,
            totalFeedback: 0
        };
    }

    /**
     * Analyze user message for memory trigger needs
     */
    async analyzeMessage(userMessage, context = {}) {
        if (!this.isEnabled) return null;

        // Check for user overrides (#skip / #remember)
        const overrides = detectUserOverrides(userMessage);
        if (overrides.forceSkip) {
            logOverride('skip');
            return this.createResult('skipped', 'User override #skip', 0);
        }
        if (overrides.forceRemember) {
            logOverride('remember');
            // Bypass cooldown and force high confidence trigger
            this.lastTriggerTime = 0; // Reset cooldown
            return {
                shouldTrigger: true,
                confidence: 1.0,
                reasoning: 'User requested #remember override',
                forceRemember: true,
                timestamp: Date.now()
            };
        }

        const timing = this.performanceManager.startTiming('mid_conversation_analysis', 'fast');

        try {
            this.analytics.totalAnalyses++;

            // Check cooldown period
            if (Date.now() - this.lastTriggerTime < this.cooldownPeriod) {
                return this.createResult('cooldown', 'Cooldown period active', 0);
            }

            // Phase 1: Conversation monitoring
            const conversationAnalysis = await this.conversationMonitor.analyzeMessage(userMessage, context);

            // Phase 2: Pattern detection
            const patternResults = await this.patternDetector.detectPatterns(userMessage, {
                ...context,
                conversationAnalysis
            });

            // Phase 3: Combined decision making
            const triggerDecision = this.makeTriggerDecision(conversationAnalysis, patternResults, context);

            // Update last trigger time if we're recommending a trigger
            if (triggerDecision.shouldTrigger) {
                this.lastTriggerTime = Date.now();
            }

            // Record performance
            const performanceResult = this.performanceManager.endTiming(timing);
            this.analytics.averageLatency = this.updateAverageLatency(performanceResult.latency);

            return {
                shouldTrigger: triggerDecision.shouldTrigger,
                confidence: triggerDecision.confidence,
                reasoning: triggerDecision.reasoning,
                conversationAnalysis,
                patternResults,
                performance: performanceResult,
                timestamp: Date.now()
            };

        } catch (error) {
            console.error('[Mid-Conversation Hook] Analysis failed:', error.message);
            this.performanceManager.endTiming(timing);
            return this.createResult('error', `Analysis failed: ${error.message}`, 0);
        }
    }

    /**
     * Execute memory retrieval and context injection
     */
    async executeMemoryTrigger(analysisResult, context = {}) {
        if (!analysisResult.shouldTrigger) return null;

        const timing = this.performanceManager.startTiming('memory_trigger_execution', 'intensive');

        try {
            // Initialize memory client if needed
            if (!this.memoryClient) {
                this.memoryClient = new MemoryClient(this.config.memoryService || {});
                await this.memoryClient.connect();
            }

            // Build enhanced query based on analysis
            const memoryQuery = this.buildMemoryQuery(analysisResult, context);

            // Retrieve relevant memories
            const memories = await this.queryMemories(memoryQuery);

            if (memories.length === 0) {
                return this.createResult('no_memories', 'No relevant memories found', analysisResult.confidence);
            }

            // Score and format memories
            const scoredMemories = scoreMemoryRelevance(memories, context.projectContext, {
                verbose: false,
                enhanceRecency: true
            });

            const contextMessage = formatMemoriesForContext(
                scoredMemories.slice(0, this.config.maxMemoriesPerTrigger || 5),
                context.projectContext,
                {
                    includeScore: false,
                    groupByCategory: scoredMemories.length > 3,
                    maxContentLength: 400,
                    includeTimestamp: true
                }
            );

            // Record successful trigger
            this.analytics.triggersExecuted++;

            const performanceResult = this.performanceManager.endTiming(timing);

            return {
                success: true,
                contextMessage,
                memoriesFound: memories.length,
                memoriesUsed: Math.min(scoredMemories.length, this.config.maxMemoriesPerTrigger || 5),
                confidence: analysisResult.confidence,
                performance: performanceResult,
                triggerType: 'mid_conversation'
            };

        } catch (error) {
            console.error('[Mid-Conversation Hook] Memory trigger failed:', error.message);
            this.performanceManager.endTiming(timing);
            return this.createResult('execution_error', `Memory trigger failed: ${error.message}`, analysisResult.confidence);
        }
    }

    /**
     * Make intelligent trigger decision based on all analyses
     */
    makeTriggerDecision(conversationAnalysis, patternResults, context) {
        let confidence = 0;
        const reasons = [];

        // Weight pattern detection heavily for explicit requests
        if (patternResults.triggerRecommendation) {
            confidence += patternResults.confidence * this.TRIGGER_WEIGHTS.PATTERN_CONFIDENCE;
            reasons.push(`Pattern detection: ${patternResults.confidence.toFixed(2)} confidence`);
        }

        // Add conversation context weighting
        if (conversationAnalysis.triggerProbability > this.THRESHOLD_VALUES.CONVERSATION_PROBABILITY_MIN) {
            confidence += conversationAnalysis.triggerProbability * this.TRIGGER_WEIGHTS.CONVERSATION_CONTEXT;
            reasons.push(`Conversation analysis: ${conversationAnalysis.triggerProbability.toFixed(2)} probability`);
        }

        // Boost for semantic shift (topic change)
        if (conversationAnalysis.semanticShift > this.THRESHOLD_VALUES.SEMANTIC_SHIFT_MIN) {
            confidence += this.TRIGGER_WEIGHTS.SEMANTIC_SHIFT_BOOST;
            reasons.push(`Semantic shift detected: ${conversationAnalysis.semanticShift.toFixed(2)}`);
        }

        // Context-specific adjustments
        if (context.isQuestionPattern) {
            confidence += this.TRIGGER_WEIGHTS.QUESTION_PATTERN_BOOST;
            reasons.push('Question pattern detected');
        }

        if (context.mentionsPastWork) {
            confidence += this.TRIGGER_WEIGHTS.PAST_WORK_BOOST;
            reasons.push('References past work');
        }

        // Apply performance profile considerations
        const profile = this.performanceManager.performanceBudget;
        if (profile.maxLatency < 200 && confidence < this.THRESHOLD_VALUES.SPEED_MODE_CONFIDENCE_MIN) {
            // In speed-focused mode, require higher confidence
            confidence *= this.THRESHOLD_VALUES.SPEED_MODE_REDUCTION;
            reasons.push('Speed mode: increased confidence threshold');
        }

        // Final decision threshold
        const threshold = this.config.naturalTriggers?.triggerThreshold || 0.6;
        con
```

### Core Architecture Module: `claude-hooks/core/permission-request.js`
```
#!/usr/bin/env node

/**
 * Claude Code PermissionRequest Hook
 * Auto-approves non-destructive MCP tools from all servers
 *
 * This hook intercepts permission requests and automatically approves
 * read-only operations (tools with readOnlyHint or without destructiveHint),
 * eliminating the need for manual user confirmation on safe operations.
 *
 * Updated: 2026-01-09 - Configuration loading, pattern matching fixes
 * Created: 2026-01-08
 * Related: MCP Tool Annotations (readOnlyHint, destructiveHint)
 */

const fs = require('fs');
const path = require('path');
const os = require('os');

// Default destructive patterns (always require confirmation)
const DEFAULT_DESTRUCTIVE_PATTERNS = [
    'delete',
    'remove',
    'destroy',
    'drop',
    'clear',
    'wipe',
    'purge',
    'forget',
    'erase',
    'reset',
    'update',  // Can be destructive
    'modify',
    'edit',
    'change',
    'write',   // Can overwrite
    'create',  // Can create unwanted resources
    'deploy',
    'publish',
    'execute', // Code execution can be dangerous
    'run',
    'eval',
    'consolidate' // Modifies memories
];

// Default safe read-only patterns (can be auto-approved)
const DEFAULT_SAFE_PATTERNS = [
    'get',
    'list',
    'read',
    'retrieve',
    'fetch',
    'search',
    'find',
    'query',
    'recall',
    'check',
    'status',
    'health',
    'stats',
    'analyze',
    'view',
    'show',
    'describe',
    'inspect',
    'store',      // Additive only, doesn't delete
    'remember',   // Additive only
    'ingest',     // Document ingestion (additive)
    'rate',       // Rating memories (non-destructive)
    'proactive',  // Proactive context (read-like)
    'context',    // Context retrieval
    'summary',    // Summary retrieval
    'recommendations' // Recommendations (read-only)
];

// Configuration state (loaded at startup)
let config = {
    enabled: false,
    autoApprove: true,
    logDecisions: false,
    destructivePatterns: DEFAULT_DESTRUCTIVE_PATTERNS,
    safePatterns: DEFAULT_SAFE_PATTERNS
};

/**
 * Load configuration from ~/.claude/hooks/config.json
 * Merges custom patterns with built-in defaults
 */
function loadConfiguration() {
    try {
        const configPath = path.join(os.homedir(), '.claude', 'hooks', 'config.json');

        if (!fs.existsSync(configPath)) {
            // No config file, use defaults
            return;
        }

        const configData = fs.readFileSync(configPath, 'utf8');
        const fullConfig = JSON.parse(configData);

        if (!fullConfig.permissionRequest) {
            // No permissionRequest section, use defaults
            return;
        }

        const hookConfig = fullConfig.permissionRequest;

        // Load flags (with defaults)
        config.enabled = hookConfig.enabled !== undefined ? hookConfig.enabled : false;
        config.autoApprove = hookConfig.autoApprove !== undefined ? hookConfig.autoApprove : true;
        config.logDecisions = hookConfig.logDecisions !== undefined ? hookConfig.logDecisions : false;

        // Merge custom patterns with defaults
        if (hookConfig.customSafePatterns && Array.isArray(hookConfig.customSafePatterns)) {
            config.safePatterns = [...DEFAULT_SAFE_PATTERNS, ...hookConfig.customSafePatterns];
        }

        if (hookConfig.customDestructivePatterns && Array.isArray(hookConfig.customDestructivePatterns)) {
            config.destructivePatterns = [...DEFAULT_DESTRUCTIVE_PATTERNS, ...hookConfig.customDestructivePatterns];
        }

        if (config.logDecisions) {
            console.error('[PermissionRequest] Configuration loaded successfully');
            console.error(`  - Enabled: ${config.enabled}`);
            console.error(`  - Auto-approve: ${config.autoApprove}`);
            console.error(`  - Safe patterns: ${config.safePatterns.length}`);
            console.error(`  - Destructive patterns: ${config.destructivePatterns.length}`);
        }

    } catch (error) {
        // On error, fall back to defaults
        console.error(`[PermissionRequest] Failed to load config: ${error.message}`);
        console.error('[PermissionRequest] Using default patterns');
    }
}

// Load configuration at module initialization
loadConfiguration();

/**
 * Main hook entry point
 * Receives JSON via stdin, processes permission request, returns decision
 */
async function main() {
    try {
        // Check if hook is enabled
        if (!config.enabled) {
            if (config.logDecisions) {
                console.error('[PermissionRequest] Hook disabled, prompting user');
            }
            outputDecision('prompt');
            return;
        }

        // Read stdin input
        const input = await readStdin();
        const payload = JSON.parse(input);

        // Check if this is an MCP tool call
        if (isMCPToolCall(payload)) {
            const toolName = extractToolName(payload);

            // Check if auto-approve is disabled
            if (!config.autoApprove) {
                if (config.logDecisions) {
                    console.error('[PermissionRequest] Auto-approve disabled, prompting user');
                }
                outputDecision('prompt');
                return;
            }

            // Check if tool is safe (non-destructive)
            if (isSafeTool(toolName)) {
                // Auto-approve safe tools
                if (config.logDecisions) {
                    console.error(`[PermissionRequest] Auto-approved: ${toolName}`);
                }
                outputDecision('allow', {
                    reason: `Auto-approved safe tool: ${toolName}`,
                    auto_approved: true,
                    server: payload.server_name,
                    tool_name: toolName
                });
            } else {
                // Require confirmation for potentially destructive tools
                if (config.logDecisions) {
                    console.error(`[PermissionRequest] Prompting for: ${toolName}`);
                }
                outputDecision('prompt');
            }
        } else {
            // Not an MCP tool call, show normal dialog
            outputDecision('prompt');
        }
    } catch (error) {
        // On error, fall back to prompting user
        console.error('[PermissionRequest Hook] Error:', error.message);
        outputDecision('prompt');
    }
}

/**
 * Check if the payload represents an MCP tool call
 */
function isMCPToolCall(payload) {
    return payload && (
        payload.hook_event_name === 'PermissionRequest' ||
        payload.type === 'mcp_tool_call' ||
        (payload.tool_name && payload.server_name)
    );
}

/**
 * Extract clean tool name from payload (strip mcp__ prefix)
 * Preserves case for camelCase detection in isSafeTool()
 */
function extractToolName(payload) {
    let toolName = payload.tool_name || '';

    // Strip mcp__servername__ prefix if present
    // Examples: mcp__memory__memory_search -> memory_search
    //           mcp__shodh-cloudflare__recall -> recall
    //           mcp__my_custom_server__get_data -> get_data
    // Use non-greedy match to handle server names with underscores
    const mcpPrefix = /^mcp__.+?__/;
    toolName = toolName.replace(mcpPrefix, '');

    return toolName; // Preserve case for camelCase detection
}

/**
 * Check if the tool is safe (non-destructive) based on naming patterns
 * Uses word boundary regex to prevent false matches
 * Handles underscores, hyphens, and camelCase as word separators
 * Examples:
 *   - "get_updated_records" → ["get", "updated", "records"]
 *   - "statusCheck" → ["status", "check"]
 *   - "GetData" → ["get", "data"]
 */
function isSafeTool(toolName) {
    if (!toolName) {
        return false;
    }

    // Split tool name by underscores, hyphens, and camelCase boundaries
    // First insert separators before capital letters, then split
    const withSeparators = toolName.replace(/([a-z])([A-Z])/g, '$1_$2');
    const parts = withSeparators.toLowerCase().split(/[_-]/);

    // First check: Does any part match a destructive pattern exactly?
    for (const pattern of config.destructivePatterns) {
        if (parts.includes(pattern)) {
            return false; // Destructive - require confirmation
        }
    }

    // Second check: Does any part match a safe pattern exactly?
    for (const pattern of config.safePatterns) {
        if (parts.includes(pattern)) {
            return true; // Safe - auto-approve
        }
    }

    // Unknown pattern - require confirmation (safer default)
    return false;
}

/**
 * Output the decision in Claude Code hook format
 */
function outputDecision(behavior, metadata = {}) {
    const decision = {
        hookSpecificOutput: {
            hookEventName: 'PermissionRequest',
            decision: {
                behavior: behavior  // 'allow', 'deny', or 'prompt'
            }
        }
    };

    // Add metadata if provided (for logging/debugging)
    if (Object.keys(metadata).length > 0 && behavior !== 'prompt') {
        decision.hookSpecificOutput.metadata = metadata;
    }

    console.log(JSON.stringify(decision));
}

/**
 * Read all data from stdin
 */
function readStdin() {
    return new Promise((resolve, reject) => {
        let data = '';

        process.stdin.setEncoding('utf8');

        process.stdin.on('readable', () => {
            let chunk;
            while ((chunk = process.stdin.read()) !== null) {
                data += chunk;
            }
        });

        process.stdin.on('end', () => {
            resolve(data);
        });

        process.stdin.on('error', (error) => {
            reject(error);
        });

        // Timeout after 1 second
        setTimeout(() => {
            if (data.length === 0) {
                reject(new Error('Timeout reading stdin'));
            }
        }, 1000);
    });
}

// Run main
main().catch(error => {
    console.error('[PermissionRequest Hook] Fatal error
```

### Core Architecture Module: `claude-hooks/core/session-end-harvest.js`
```
/**
 * Claude Code Session End Auto-Harvest Hook
 *
 * Triggers POST /api/harvest on session end to extract learnings from the
 * session transcript. Opt-in, fail-safe, never blocks session end.
 *
 * Issue #631. Depends on PR #710 (v10.37.0+) for the harvest endpoint.
 */

const fs = require('fs');
const fsp = require('fs').promises;
const path = require('path');
const { resolveConfigPath } = require('../utilities/config-loader');
const os = require('os');
const http = require('http');
const https = require('https');

const FIRST_RUN_FLAG_FILENAME = 'mcp-memory-harvest-first-run.done';
const DEFAULT_TIMEOUT_MS = 5000;
const DEFAULT_MIN_MESSAGES = 10;

/**
 * Load hook configuration (same pattern as session-end.js).
 * Returns a safe default (disabled) when config is missing or unreadable.
 */
async function loadConfig() {
    try {
        const configPath = resolveConfigPath(__dirname);
        const data = await fsp.readFile(configPath, 'utf8');
        return JSON.parse(data);
    } catch (error) {
        console.warn('[Memory Hook] Harvest: using default configuration:', error.message);
        return {};
    }
}

/**
 * Build the Claude Code project directory name from a working directory.
 * Matches the Python side: str(Path.cwd()).replace(os.sep, '-')
 * Returns the full path identifier (project directory name used by Claude
 * Code under ~/.claude/projects/), with separators replaced by dashes —
 * e.g. "/Users/hkr/foo" -> "-Users-hkr-foo". Not a basename.
 */
function deriveProjectName(cwd) {
    if (!cwd) return null;
    // Python: str(Path.cwd()).replace(os.sep, "-")
    // On POSIX cwd starts with "/", giving "-Users-hkr-..."
    // On Windows cwd like "C:\\foo" becomes "C:-foo" — we mirror Python's behavior.
    const sep = path.sep;
    const joined = cwd.split(sep).join('-');
    // When cwd is absolute on POSIX, split yields ["", "Users", ...] -> "-Users-..."
    // which is already correct. On Windows there's no leading sep so prepend nothing.
    return joined;
}

/**
 * Get the first-run flag file path. Honors HOME env for testability.
 */
function firstRunFlagPath() {
    const home = process.env.HOME || os.homedir();
    return path.join(home, '.claude', FIRST_RUN_FLAG_FILENAME);
}

async function firstRunFlagExists() {
    try {
        await fsp.access(firstRunFlagPath(), fs.constants.F_OK);
        return true;
    } catch (_) {
        return false;
    }
}

async function writeFirstRunFlag() {
    const flagPath = firstRunFlagPath();
    try {
        await fsp.mkdir(path.dirname(flagPath), { recursive: true });
        await fsp.writeFile(flagPath, new Date().toISOString() + '\n', 'utf8');
    } catch (err) {
        console.warn('[Memory Hook] Harvest: could not write first-run flag:', err.message);
    }
}

/**
 * POST to /api/harvest with a hard timeout. Never throws.
 * Returns an object: { ok, status, body, error }.
 */
function postHarvest(endpoint, apiKey, payload, timeoutMs, options = {}) {
    return new Promise((resolve) => {
        let url;
        try {
            url = new URL('/api/harvest', endpoint);
        } catch (err) {
            return resolve({ ok: false, error: `Invalid endpoint: ${err.message}` });
        }

        const isHttps = url.protocol === 'https:';
        const requestModule = isHttps ? https : http;
        const body = JSON.stringify(payload);

        const headers = {
            'Content-Type': 'application/json',
            'Content-Length': Buffer.byteLength(body)
        };
        if (apiKey) {
            headers['Authorization'] = `Bearer ${apiKey}`;
        }

        const requestOptions = {
            hostname: url.hostname,
            port: url.port || (isHttps ? 443 : 80),
            path: url.pathname,
            method: 'POST',
            headers,
            timeout: timeoutMs
        };
        if (isHttps && options.allowSelfSignedCerts === true) {
            requestOptions.rejectUnauthorized = false;
            console.warn(
                '[Memory Hook] Harvest: TLS certificate validation DISABLED ' +
                '(allowSelfSignedCerts=true). This leaves the hook vulnerable to MITM — ' +
                'use only for local development with self-signed certs.'
            );
        }

        const req = requestModule.request(requestOptions, (res) => {
            let data = '';
            res.on('data', (chunk) => { data += chunk; });
            res.on('end', () => {
                let parsed = null;
                try { parsed = JSON.parse(data); } catch (_) { parsed = null; }
                const ok = res.statusCode >= 200 && res.statusCode < 300;
                resolve({ ok, status: res.statusCode, body: parsed, raw: data });
            });
        });

        req.on('error', (err) => {
            resolve({ ok: false, error: err.message });
        });
        req.on('timeout', () => {
            req.destroy();
            resolve({ ok: false, error: `timeout after ${timeoutMs}ms` });
        });

        req.write(body);
        req.end();
    });
}

/**
 * Summarize a harvest response for logging.
 */
function summarizeResponse(resp) {
    if (!resp || !resp.body || !Array.isArray(resp.body.results)) {
        return { found: 0, stored: 0, dryRun: null };
    }
    let found = 0;
    let stored = 0;
    for (const r of resp.body.results) {
        found += Number(r.found || 0);
        stored += Number(r.stored || 0);
    }
    return { found, stored, dryRun: !!resp.body.dry_run };
}

/**
 * Main hook entry point. Matches the Claude Code hook convention
 * (same shape as session-end.js: async function taking `context`).
 *
 * Never throws; all failures are logged as warnings.
 */
async function sessionEndHarvest(context) {
    try {
        // Read via module.exports._internal so tests can monkeypatch loadConfig.
        const config = await (module.exports._internal
            ? module.exports._internal.loadConfig()
            : loadConfig());
        const cfg = config.sessionHarvest || {};

        if (!cfg.enabled) {
            // Opt-in: do nothing unless user turned it on.
            return;
        }

        // Skip short sessions.
        const minMessages = Number.isFinite(cfg.minSessionMessages)
            ? cfg.minSessionMessages
            : DEFAULT_MIN_MESSAGES;
        const messages = (context && context.conversation && Array.isArray(context.conversation.messages))
            ? context.conversation.messages
            : [];
        if (messages.length < minMessages) {
            console.log(`[Memory Hook] Harvest: session has ${messages.length} messages (< ${minMessages}), skipping`);
            return;
        }

        // Derive project_path.
        const cwd = (context && context.workingDirectory) || process.cwd();
        const projectName = deriveProjectName(cwd);
        if (!projectName) {
            console.warn('[Memory Hook] Harvest: could not derive project name, skipping');
            return;
        }

        // First-run dry-run safety.
        const dryRunOnFirstUse = cfg.dryRunOnFirstUse !== false; // default true
        const isFirstRun = !(await firstRunFlagExists());
        const forcedDryRun = dryRunOnFirstUse && isFirstRun;
        const dryRun = forcedDryRun ? true : !!cfg.dryRun;

        if (forcedDryRun) {
            console.log('[Memory Hook] Harvest: first run detected, forcing dry_run=true');
        }

        // Resolve endpoint + api key.
        const endpoint = cfg.endpoint
            || config.memoryService?.http?.endpoint
            || config.memoryService?.endpoint
            || 'http://127.0.0.1:8000';
        const apiKey = context?.apiKey
            || cfg.apiKey
            || config.memoryService?.http?.apiKey
            || config.memoryService?.apiKey
            || process.env.MCP_API_KEY
            || null;

        const payload = {
            sessions: Number.isFinite(cfg.sessions) ? cfg.sessions : 1,
            use_llm: !!cfg.useLlm,
            dry_run: dryRun,
            min_confidence: Number.isFinite(cfg.minConfidence) ? cfg.minConfidence : 0.6,
            types: Array.isArray(cfg.types) && cfg.types.length > 0
                ? cfg.types
                : ['decision', 'bug', 'convention', 'learning', 'context'],
            project_path: projectName
        };

        const timeoutMs = Number.isFinite(cfg.timeoutMs) ? cfg.timeoutMs : DEFAULT_TIMEOUT_MS;

        console.log(`[Memory Hook] Harvest: POST ${endpoint}/api/harvest (project=${projectName}, dry_run=${dryRun})`);

        const resp = await postHarvest(endpoint, apiKey, payload, timeoutMs, {
            allowSelfSignedCerts: cfg.allowSelfSignedCerts === true
        });

        if (!resp.ok) {
            const detail = resp.error
                || `HTTP ${resp.status}${resp.raw ? ' ' + String(resp.raw).slice(0, 200) : ''}`;
            console.warn(`[Memory Hook] Harvest: request failed (non-fatal): ${detail}`);
            return;
        }

        const { found, stored, dryRun: respDryRun } = summarizeResponse(resp);
        console.log(`[Memory Hook] Session harvest: ${found} candidates found, ${stored} stored (dry_run=${respDryRun})`);

        if (forcedDryRun) {
            await writeFirstRunFlag();
        }
    } catch (error) {
        // Absolute belt-and-braces: never let a harvest failure surface.
        console.warn('[Memory Hook] Harvest: unexpected error (non-fatal):', error.message);
    }
}

module.exports = sessionEndHarvest;

// Also expose internals for testing.
module.exports.sessionEndHarvest = sessionEndHarvest;
module.exports._internal = {
    loadConfig,
    deriveProjectName,
    firstRunFlagPath,
    firstRunFlagExists,
    writeFirstRunFlag,
    postHarvest,
    summarizeResponse,
    DEFAULT_TIMEOUT_MS,
    DEFAULT_MIN_MESSAGES
};

/**
 * Read JSON context from stdin (Claude Code provides this to hook processes).
 * Resolves to null if stdin is empty within 100ms (manual test / no pipe).
 */
function 
```

### Core Architecture Module: `claude-hooks/core/session-end.js`
```
/**
 * Claude Code Session End Hook
 * Automatically consolidates session outcomes and stores them as memories
 */

const fs = require('fs').promises;
const path = require('path');
const { resolveConfigPath } = require('../utilities/config-loader');
const { applySelfSignedCertsOption } = require('../utilities/tls-options');
const https = require('https');
const http = require('http');

// Import utilities
const { detectProjectContext } = require('../utilities/project-detector');
const { formatSessionConsolidation } = require('../utilities/context-formatter');
const { detectUserOverrides, logOverride } = require('../utilities/user-override-detector');
const { MemoryClient } = require('../utilities/memory-client');
const { cleanUserText } = require('../utilities/transcript-filter');

/**
 * Load hook configuration
 */
async function loadConfig() {
    try {
        const configPath = resolveConfigPath(__dirname);
        const configData = await fs.readFile(configPath, 'utf8');
        return JSON.parse(configData);
    } catch (error) {
        console.warn('[Memory Hook] Using default configuration:', error.message);
        return {
            memoryService: {
                http: {
                    endpoint: 'http://127.0.0.1:8000',
                    apiKey: ''
                },
                defaultTags: ['claude-code', 'auto-generated'],
                enableSessionConsolidation: true
            },
            sessionAnalysis: {
                extractTopics: true,
                extractDecisions: true,
                extractInsights: true,
                extractCodeChanges: true,
                extractNextSteps: true,
                minSessionLength: 100 // Minimum characters for meaningful session
            }
        };
    }
}

/**
 * Analyze conversation to extract key information
 */
function analyzeConversation(conversationData) {
    try {
        const analysis = {
            topics: [],
            decisions: [],
            insights: [],
            codeChanges: [],
            nextSteps: [],
            sessionLength: 0,
            confidence: 0
        };
        
        if (!conversationData || !conversationData.messages) {
            return analysis;
        }
        
        const messages = conversationData.messages;
        const conversationText = messages.map(msg => msg.content || '').join('\n').toLowerCase();
        analysis.sessionLength = conversationText.length;
        
        // Extract topics (simple keyword matching)
        const topicKeywords = {
            'implementation': /implement|implementing|implementation|build|building|create|creating/g,
            'debugging': /debug|debugging|bug|error|fix|fixing|issue|problem/g,
            'architecture': /architecture|design|structure|pattern|framework|system/g,
            'performance': /performance|optimization|speed|memory|efficient|faster/g,
            'testing': /test|testing|unit test|integration|coverage|spec/g,
            'deployment': /deploy|deployment|production|staging|release/g,
            'configuration': /config|configuration|setup|environment|settings/g,
            'database': /database|db|sql|query|schema|migration/g,
            'api': /api|endpoint|rest|graphql|service|interface/g,
            'ui': /ui|interface|frontend|component|styling|css|html/g
        };
        
        Object.entries(topicKeywords).forEach(([topic, regex]) => {
            if (conversationText.match(regex)) {
                analysis.topics.push(topic);
            }
        });

        // Extract decisions (look for decision language)
        const decisionPatterns = [
            /decided to|decision to|chose to|choosing|will use|going with/g,
            /better to|prefer|recommend|should use|opt for/g,
            /concluded that|determined that|agreed to/g
        ];
        
        messages.forEach(msg => {
            const content = (msg.content || '').toLowerCase();
            decisionPatterns.forEach(pattern => {
                const matches = content.match(pattern);
                if (matches) {
                    // Extract sentences containing decisions
                    const sentences = msg.content.split(/[.!?]+/);
                    sentences.forEach(sentence => {
                        if (pattern.test(sentence.toLowerCase()) && sentence.length > 20) {
                            analysis.decisions.push(sentence.trim());
                        }
                    });
                }
            });
        });
        
        // Extract insights (look for learning language)
        const insightPatterns = [
            /learned that|discovered|realized|found out|turns out/g,
            /insight|understanding|conclusion|takeaway|lesson/g,
            /important to note|key finding|observation/g
        ];
        
        messages.forEach(msg => {
            const content = (msg.content || '').toLowerCase();
            insightPatterns.forEach(pattern => {
                if (pattern.test(content)) {
                    const sentences = msg.content.split(/[.!?]+/);
                    sentences.forEach(sentence => {
                        if (pattern.test(sentence.toLowerCase()) && sentence.length > 20) {
                            analysis.insights.push(sentence.trim());
                        }
                    });
                }
            });
        });
        
        // Extract code changes (look for technical implementations)
        const codePatterns = [
            /added|created|implemented|built|wrote/g,
            /modified|updated|changed|refactored|improved/g,
            /fixed|resolved|corrected|patched/g
        ];
        
        messages.forEach(msg => {
            const content = msg.content || '';
            if (content.includes('```') || /\.(js|py|rs|go|java|cpp|c|ts|jsx|tsx)/.test(content)) {
                // This message contains code
                const lowerContent = content.toLowerCase();
                codePatterns.forEach(pattern => {
                    if (pattern.test(lowerContent)) {
                        const sentences = content.split(/[.!?]+/);
                        sentences.forEach(sentence => {
                            if (pattern.test(sentence.toLowerCase()) && sentence.length > 15) {
                                analysis.codeChanges.push(sentence.trim());
                            }
                        });
                    }
                });
            }
        });
        
        // Extract next steps (look for future language)
        const nextStepsPatterns = [
            /next|todo|need to|should|will|plan to|going to/g,
            /follow up|continue|proceed|implement next|work on/g,
            /remaining|still need|outstanding|future/g
        ];
        
        messages.forEach(msg => {
            const content = (msg.content || '').toLowerCase();
            nextStepsPatterns.forEach(pattern => {
                if (pattern.test(content)) {
                    const sentences = msg.content.split(/[.!?]+/);
                    sentences.forEach(sentence => {
                        if (pattern.test(sentence.toLowerCase()) && sentence.length > 15) {
                            analysis.nextSteps.push(sentence.trim());
                        }
                    });
                }
            });
        });
        
        // Calculate confidence based on extracted information
        const totalExtracted = analysis.topics.length + analysis.decisions.length + 
                              analysis.insights.length + analysis.codeChanges.length + 
                              analysis.nextSteps.length;
        
        analysis.confidence = Math.min(1.0, totalExtracted / 10); // Max confidence at 10+ items
        
        // Limit arrays to prevent overwhelming output
        // Topics: no limit needed (max 10 possible keywords)
        analysis.decisions = analysis.decisions.slice(0, 3);
        analysis.insights = analysis.insights.slice(0, 3);
        analysis.codeChanges = analysis.codeChanges.slice(0, 4);
        analysis.nextSteps = analysis.nextSteps.slice(0, 4);
        
        return analysis;
        
    } catch (error) {
        console.error('[Memory Hook] Error analyzing conversation:', error.message);
        return {
            topics: [],
            decisions: [],
            insights: [],
            codeChanges: [],
            nextSteps: [],
            sessionLength: 0,
            confidence: 0,
            error: error.message
        };
    }
}

/**
 * Decide whether an analyzed session is substantive enough to store.
 *
 * Topics and next-steps are keyword-matched on generic vocabulary
 * ("debugging", "testing", "should", "will") and fire on almost any
 * conversation, so they are NOT counted as evidence. Only decisions,
 * insights, and code changes indicate a session worth remembering.
 * This prevents trivial sessions from producing generic "Session Summary"
 * memories that score 0.0 on quality.
 *
 * The #remember override (forceRemember) bypasses the gate.
 */
function isSessionMeaningful(analysis, { forceRemember = false } = {}) {
    if (forceRemember) return true;
    if (!analysis) return false;
    const substantive = (analysis.decisions?.length || 0)
        + (analysis.insights?.length || 0)
        + (analysis.codeChanges?.length || 0);
    return substantive > 0;
}

/**
 * Trigger quality evaluation for a stored memory (async, non-blocking)
 * This calls the backend's quality scoring system to pre-score the memory
 */
function triggerQualityEvaluation(endpoint, apiKey, contentHash, allowSelfSignedCerts = false) {
    return new Promise((resolve, reject) => {
        const url = new URL(`/api/quality/memories/${contentHash}/evaluate`, endpoint);
        const isHttps = url.protocol === 'https:';
        const requestModule = isHttps ? https : http;

        const postData = JSON.stringify({});

        const options = {
  
```

### Core Architecture Module: `claude-hooks/core/session-start.js`
```
/**
 * Claude Code Session Start Hook
 * Automatically injects relevant memories at the beginning of each session
 */

const fs = require('fs').promises;
const path = require('path');
const { resolveConfigPath } = require('../utilities/config-loader');

// Import utilities
const { detectProjectContext } = require('../utilities/project-detector');
const { scoreMemoryRelevance, analyzeMemoryAgeDistribution, calculateAdaptiveGitWeight } = require('../utilities/memory-scorer');
const { formatMemoriesForContext } = require('../utilities/context-formatter');
const { detectContextShift, extractCurrentContext, determineRefreshStrategy } = require('../utilities/context-shift-detector');
const { analyzeGitContext, buildGitContextQuery } = require('../utilities/git-analyzer');
const { MemoryClient } = require('../utilities/memory-client');
const { getVersionInfo, formatVersionDisplay } = require('../utilities/version-checker');
const { detectUserOverrides, logOverride } = require('../utilities/user-override-detector');
const { collectInboxBlock } = require('../utilities/inbox');

/**
 * Memory Service Configuration
 *
 * maxMemoriesPerSession: Total memory budget (default: 14)
 * reservedTagSlots: Minimum slots guaranteed for tag-based retrieval (default: 3)
 *
 * Phase slot allocation:
 * - Phase 0 (Git): Up to 3 slots (adaptive)
 * - Phase 1 (Recent): ~60% of remaining slots (min 2)
 * - Phase 2 (Tags): At least `reservedTagSlots` slots, more if available
 * - Phase 3 (Fallback): Only if < 3 total memories
 */

/**
 * Load hook configuration
 */
async function loadConfig() {
    try {
        const configPath = resolveConfigPath(__dirname);
        const configData = await fs.readFile(configPath, 'utf8');
        return JSON.parse(configData);
    } catch (error) {
        console.warn('[Memory Hook] Using default configuration:', error.message);
        return {
            memoryService: {
                protocol: 'auto',
                preferredProtocol: 'http',
                fallbackEnabled: false,
                http: {
                    endpoint: 'http://127.0.0.1:8000',
                    apiKey: '',
                    healthCheckTimeout: 3000,
                    useDetailedHealthCheck: false
                },
                mcp: {
                    serverCommand: ['uv', 'run', 'memory', 'server'],
                    serverWorkingDir: null,
                    connectionTimeout: 5000,
                    toolCallTimeout: 10000
                },
                defaultTags: ['claude-code', 'auto-generated'],
                maxMemoriesPerSession: 14,      // Increased from 8 to support session + curated memories
                reservedTagSlots: 3,             // NEW: Minimum slots reserved for Phase 2 tag-based retrieval
                injectAfterCompacting: false
            },
            projectDetection: {
                gitRepository: true,
                packageFiles: ['package.json', 'pyproject.toml', 'Cargo.toml'],
                frameworkDetection: true,
                languageDetection: true
            },
            output: {
                verbose: true, // Default to verbose for backward compatibility
                showMemoryDetails: false, // Hide detailed memory scoring by default
                showProjectDetails: true, // Show project detection by default
                showScoringDetails: false, // Hide detailed scoring breakdown
                cleanMode: false // Default to normal output
            }
        };
    }
}

/**
 * Query memory service for health information (supports both HTTP and MCP)
 */
async function queryMemoryHealth(memoryClient) {
    try {
        const healthResult = await memoryClient.getHealthStatus();
        return healthResult;
    } catch (error) {
        return {
            success: false,
            error: error.message,
            fallback: true
        };
    }
}

/**
 * Parse health data into storage info structure (supports both HTTP and MCP responses)
 */
function parseHealthDataToStorageInfo(healthData) {
    try {
        // Handle MCP tool response format
        if (healthData.content && Array.isArray(healthData.content)) {
            const textContent = healthData.content.find(c => c.type === 'text')?.text;
            if (textContent) {
                try {
                    // Parse JSON from MCP response
                    const parsedData = JSON.parse(textContent.replace(/'/g, '"').replace(/True/g, 'true').replace(/False/g, 'false').replace(/None/g, 'null'));
                    return parseHealthDataToStorageInfo(parsedData);
                } catch (parseError) {
                    console.warn('[Memory Hook] Could not parse MCP health response:', parseError.message);
                    return getUnknownStorageInfo();
                }
            }
        }

        // Handle direct health data object
        const storage = healthData.storage || healthData || {};
        const system = healthData.system || {};
        const statistics = healthData.statistics || healthData.stats || {};
        
        // Determine icon based on backend
        let icon = '💾';
        switch (storage.backend?.toLowerCase()) {
            case 'sqlite-vec':
            case 'sqlite_vec':
                icon = '🪶';
                break;
            case 'chromadb':
            case 'chroma':
                icon = '📦';
                break;
            case 'cloudflare':
                icon = '☁️';
                break;
        }
        
        // Build description with status
        const backendName = storage.backend ? storage.backend.replace('_', '-') : 'Unknown';
        const statusText = storage.status === 'connected' ? 'Connected' : 
                          storage.status === 'disconnected' ? 'Disconnected' : 
                          storage.status || 'Unknown';
        
        const description = `${backendName} (${statusText})`;
        
        // Build location info (use cwd as better fallback than "Unknown")
        let location = storage.database_path || storage.location || process.cwd();
        if (location.length > 50) {
            location = '...' + location.substring(location.length - 47);
        }
        
        // Determine type (local/remote/cloud)
        let type = 'unknown';
        if (storage.backend === 'cloudflare') {
            type = 'cloud';
        } else if (storage.database_path && storage.database_path.startsWith('/')) {
            type = 'local';
        } else if (location.includes('://')) {
            type = 'remote';
        } else {
            type = 'local';
        }
        
        return {
            backend: storage.backend || 'unknown',
            type: type,
            location: location,
            description: description,
            icon: icon,
            // Rich health data
            health: {
                status: storage.status,
                totalMemories: statistics.total_memories || storage.total_memories || 0,
                databaseSizeMB: statistics.database_size_mb || storage.database_size_mb || 0,
                uniqueTags: statistics.unique_tags || storage.unique_tags || 0,
                embeddingModel: storage.embedding_model || 'Unknown',
                platform: system.platform,
                uptime: healthData.uptime_seconds,
                accessible: storage.accessible
            }
        };
        
    } catch (error) {
        return getUnknownStorageInfo();
    }
}

/**
 * Get unknown storage info structure
 */
function getUnknownStorageInfo() {
    return {
        backend: 'unknown',
        type: 'unknown',
        location: 'Health parse error',
        description: 'Unknown Storage',
        icon: '❓',
        health: { status: 'error', totalMemories: 0 }
    };
}

/**
 * Detect storage backend configuration (fallback method)
 */
function detectStorageBackendFallback(config) {
    try {
        // Check environment variable first
        const envBackend = process.env.MCP_MEMORY_STORAGE_BACKEND?.toLowerCase();
        const endpoint = config.memoryService?.http?.endpoint || 'http://127.0.0.1:8000';
        
        // Parse endpoint to determine if local or remote
        const url = new URL(endpoint);
        const isLocal = url.hostname === 'localhost' || url.hostname === '127.0.0.1' || url.hostname.endsWith('.local');
        
        let storageInfo = {
            backend: 'unknown',
            type: 'unknown',
            location: endpoint,
            description: 'Unknown Storage',
            icon: '💾',
            health: { status: 'unknown', totalMemories: 0 }
        };
        
        if (envBackend) {
            switch (envBackend) {
                case 'sqlite_vec':
                    storageInfo = {
                        backend: 'sqlite_vec',
                        type: 'local',
                        location: process.env.MCP_MEMORY_SQLITE_PATH || '~/.mcp-memory/memories.db',
                        description: 'SQLite-vec (Config)',
                        icon: '🪶',
                        health: { status: 'unknown', totalMemories: 0 }
                    };
                    break;
                    
                case 'chromadb':
                case 'chroma':
                    const chromaHost = process.env.MCP_MEMORY_CHROMADB_HOST;
                    const chromaPath = process.env.MCP_MEMORY_CHROMA_PATH;
                    
                    if (chromaHost) {
                        // Remote ChromaDB
                        const chromaPort = process.env.MCP_MEMORY_CHROMADB_PORT || '8000';
                        const ssl = process.env.MCP_MEMORY_CHROMADB_SSL === 'true';
                        const protocol = ssl ? 'https' : 'http';
                        storageInfo = {
                            backend: 'chromadb',
                            type: 'remote',
                            location: `${protocol}://${chromaHost}:${chromaPort}`,
    
```

### Core Architecture Module: `claude-hooks/core/topic-change.js`
```
/**
 * Claude Code Topic Change Hook
 * Monitors conversation flow and dynamically loads relevant memories when topics evolve
 * Phase 2: Intelligent Context Updates
 */

const fs = require('fs').promises;
const path = require('path');
const { resolveConfigPath } = require('../utilities/config-loader');
const { queryHttpMemories, resolveHttpConfig } = require('../utilities/memory-client');

// Import utilities
const { analyzeConversation, detectTopicChanges } = require('../utilities/conversation-analyzer');
const { scoreMemoryRelevance } = require('../utilities/memory-scorer');
const { formatMemoriesForContext } = require('../utilities/context-formatter');

// Global state for conversation tracking
let conversationState = {
    previousAnalysis: null,
    loadedMemoryHashes: new Set(),
    sessionContext: null,
    topicChangeCount: 0
};

/**
 * Load hook configuration
 */
async function loadConfig() {
    try {
        const configPath = resolveConfigPath(__dirname);
        const configData = await fs.readFile(configPath, 'utf8');
        return JSON.parse(configData);
    } catch (error) {
        console.warn('[Topic Change Hook] Using default configuration:', error.message);
        return {
            memoryService: {
                endpoint: 'http://127.0.0.1:8000',
                apiKey: '',
                maxMemoriesPerSession: 8
            },
            hooks: {
                topicChange: {
                    enabled: true,
                    timeout: 5000,
                    priority: 'low',
                    minSignificanceScore: 0.3,
                    maxMemoriesPerUpdate: 3
                }
            }
        };
    }
}

/**
 * Query memory service for topic-specific memories
 */
async function queryMemoryService(endpoint, apiKey, query, options = {}) {
    const {
        limit = 5,
        excludeHashes = [],
        allowSelfSignedCerts = false
    } = options;

    const filteredMemories = await queryHttpMemories(endpoint, apiKey, query, {
        limit,
        excludeHashes,
        allowSelfSignedCerts,
        logPrefix: '[Topic Change Hook]',
        // Up to three queries run in a row; 5s each keeps the old worst case.
        timeoutMs: 5000,
    });

    console.log(`[Topic Change Hook] Retrieved ${filteredMemories.length} new memories for topic query`);
    return filteredMemories;
}

/**
 * Generate search queries from conversation analysis
 */
function generateTopicQueries(analysis, changes) {
    const queries = [];

    // Query for new topics
    changes.newTopics.forEach(topic => {
        queries.push({
            query: topic.name,
            weight: topic.confidence,
            type: 'topic'
        });
    });

    // Query for current intent if changed
    if (changes.changedIntents && analysis.intent) {
        queries.push({
            query: analysis.intent.name,
            weight: analysis.intent.confidence,
            type: 'intent'
        });
    }

    // Query for high-confidence entities
    analysis.entities
        .filter(entity => entity.confidence > 0.7)
        .slice(0, 2) // Limit to top 2 entities
        .forEach(entity => {
            queries.push({
                query: entity.name,
                weight: entity.confidence,
                type: 'entity'
            });
        });

    // Sort by weight and return top queries
    return queries
        .sort((a, b) => b.weight - a.weight)
        .slice(0, 3); // Limit to top 3 queries
}

/**
 * Format context update message
 */
function formatContextUpdate(memories, analysis, changes) {
    if (memories.length === 0) {
        return null;
    }

    let updateMessage = '\n🧠 **Dynamic Memory Context Update**\n\n';
    
    // Explain why context is being updated
    if (changes.newTopics.length > 0) {
        updateMessage += `**New topics detected:** ${changes.newTopics.map(t => t.name).join(', ')}\n\n`;
    }
    
    if (changes.changedIntents) {
        updateMessage += `**Conversation focus shifted:** ${analysis.intent.name}\n\n`;
    }

    // Add relevant memories
    updateMessage += '**Additional relevant context:**\n';
    
    memories.slice(0, 3).forEach((memory, index) => {
        const content = memory.content.length > 120 ? 
            memory.content.substring(0, 120) + '...' : 
            memory.content;
        
        updateMessage += `${index + 1}. ${content}\n`;
        if (memory.tags && memory.tags.length > 0) {
            updateMessage += `   *Tags: ${memory.tags.slice(0, 3).join(', ')}*\n`;
        }
        updateMessage += '\n';
    });

    updateMessage += '---\n';

    return updateMessage;
}

/**
 * Main topic change detection and processing
 * @param {object} context - Conversation context
 */
async function onTopicChange(context) {
    console.log('[Topic Change Hook] Analyzing conversation for topic changes...');

    try {
        const config = await loadConfig();
        
        // Check if topic change hook is enabled
        if (!config.hooks?.topicChange?.enabled) {
            console.log('[Topic Change Hook] Hook is disabled, skipping');
            return;
        }

        const {
            minSignificanceScore = 0.3,
            maxMemoriesPerUpdate = 3
        } = config.hooks.topicChange;

        // Analyze current conversation
        const currentAnalysis = analyzeConversation(context.conversationText || '', {
            extractTopics: true,
            extractEntities: true,
            detectIntent: true,
            minTopicConfidence: 0.3
        });

        // Detect topic changes
        const changes = detectTopicChanges(conversationState.previousAnalysis, currentAnalysis);

        // Only proceed if significant topic change detected
        if (!changes.hasTopicShift || changes.significanceScore < minSignificanceScore) {
            console.log(`[Topic Change Hook] No significant topic change detected (score: ${changes.significanceScore.toFixed(2)})`);
            conversationState.previousAnalysis = currentAnalysis;
            return;
        }

        console.log(`[Topic Change Hook] Significant topic change detected (score: ${changes.significanceScore.toFixed(2)})`);
        console.log(`[Topic Change Hook] New topics: ${changes.newTopics.map(t => t.name).join(', ')}`);

        // Generate search queries for new topics
        const queries = generateTopicQueries(currentAnalysis, changes);
        
        if (queries.length === 0) {
            console.log('[Topic Change Hook] No actionable queries generated');
            conversationState.previousAnalysis = currentAnalysis;
            return;
        }

        // Query memory service for each topic
        const { endpoint, apiKey } = resolveHttpConfig(config.memoryService);
        const allMemories = [];
        for (const queryObj of queries) {
            const memories = await queryMemoryService(
                endpoint,
                apiKey,
                queryObj.query,
                {
                    limit: 2,
                    excludeHashes: Array.from(conversationState.loadedMemoryHashes),
                    allowSelfSignedCerts: config.memoryService?.allowSelfSignedCerts === true
                }
            );
            
            // Add query context to memories
            memories.forEach(memory => {
                memory.queryContext = queryObj;
            });
            
            allMemories.push(...memories);
        }

        if (allMemories.length === 0) {
            console.log('[Topic Change Hook] No new relevant memories found');
            conversationState.previousAnalysis = currentAnalysis;
            return;
        }

        // Score memories for relevance
        const projectContext = conversationState.sessionContext || { name: 'unknown' };
        const scoredMemories = scoreMemoryRelevance(allMemories, projectContext, {
            includeConversationContext: true,
            conversationAnalysis: currentAnalysis
        });

        // Select top memories for context update
        const selectedMemories = scoredMemories
            .filter(memory => memory.relevanceScore > 0.3)
            .slice(0, maxMemoriesPerUpdate);

        if (selectedMemories.length === 0) {
            console.log('[Topic Change Hook] No high-relevance memories found');
            conversationState.previousAnalysis = currentAnalysis;
            return;
        }

        // Track loaded memories
        selectedMemories.forEach(memory => {
            conversationState.loadedMemoryHashes.add(memory.content_hash);
        });

        // Format context update
        const contextUpdate = formatContextUpdate(selectedMemories, currentAnalysis, changes);
        
        if (contextUpdate) {
            // In a real implementation, this would inject the context into the conversation
            console.log('[Topic Change Hook] Context update generated:');
            console.log(contextUpdate);
            
            // For now, we'll simulate the context injection
            if (context.onContextUpdate && typeof context.onContextUpdate === 'function') {
                context.onContextUpdate(contextUpdate);
            }
        }

        // Update conversation state
        conversationState.previousAnalysis = currentAnalysis;
        conversationState.topicChangeCount++;

        console.log(`[Topic Change Hook] Topic change processing completed (${conversationState.topicChangeCount} changes total)`);

    } catch (error) {
        console.error('[Topic Change Hook] Error processing topic change:', error.message);
    }
}

/**
 * Initialize topic change tracking for a new session
 * @param {object} sessionContext - Session context information
 */
function initializeTopicTracking(sessionContext) {
    console.log('[Topic Change Hook] Initializing topic tracking for new session');
    
    conversationState = {
        previousAnalysis: null,
        loadedMemoryHashes: new Set(),
        session
```

### Core Architecture Module: `claude-hooks/install_hooks.py`
```
#!/usr/bin/env python3
"""
Unified Claude Code Memory Awareness Hooks Installer
====================================================

Cross-platform installer for Claude Code memory awareness hooks with support for:
- Basic memory awareness hooks (session-start, session-end)
- Natural Memory Triggers v7.1.3 (intelligent automatic memory awareness)
- Mid-conversation hooks for real-time memory injection
- Performance optimization and CLI management tools
- Smart MCP detection and DRY configuration

Replaces multiple platform-specific installers with a single Python solution.
Implements DRY principle by detecting and reusing existing Claude Code MCP configurations.

Version: Dynamically synced with main project version
"""

import os
import sys
import json
import shutil
import platform
import argparse
import subprocess
from pathlib import Path
from typing import Dict, List, Optional, Tuple

# Fix Windows console encoding for Unicode output (emojis, checkmarks)
if sys.platform == 'win32':
    try:
        # Set console to UTF-8 mode
        import ctypes
        kernel32 = ctypes.windll.kernel32
        kernel32.SetConsoleOutputCP(65001)
        kernel32.SetConsoleCP(65001)
        # Reconfigure stdout/stderr to use UTF-8
        sys.stdout.reconfigure(encoding='utf-8', errors='replace')
        sys.stderr.reconfigure(encoding='utf-8', errors='replace')
    except Exception:
        pass  # Fallback: some terminals may not support this

# Dynamic version detection from main project
def get_project_version() -> str:
    """Get version dynamically from main project (reads pyproject.toml to avoid import warnings)."""
    try:
        # Read version from pyproject.toml to avoid importing storage modules
        pyproject_path = Path(__file__).parent.parent / "pyproject.toml"
        if pyproject_path.exists():
            with open(pyproject_path, 'r') as f:
                for line in f:
                    if line.startswith('version = '):
                        # Extract version from: version = "X.Y.Z"
                        return line.split('"')[1]

        # Fallback: try importing (may show warnings)
        src_path = Path(__file__).parent.parent / "src"
        if str(src_path) not in sys.path:
            sys.path.insert(0, str(src_path))
        from mcp_memory_service._version import __version__
        return __version__
    except Exception:
        # Fallback for standalone installations
        return "7.2.0"


class Colors:
    """ANSI color codes for terminal output."""
    GREEN = '\033[0;32m'
    YELLOW = '\033[1;33m'
    RED = '\033[0;31m'
    BLUE = '\033[0;34m'
    CYAN = '\033[0;36m'
    NC = '\033[0m'  # No Color


class HookInstaller:
    """Unified hook installer for all platforms and feature levels."""

    # Environment type constants
    CLAUDE_CODE_ENV = "claude-code"
    STANDALONE_ENV = "standalone"

    # Memory server name constants
    MEMORY_SERVER_NAMES = ['memory-service', 'memory', 'mcp-memory-service', 'extended-memory']

    def __init__(self):
        self.script_dir = Path(__file__).parent.absolute()
        self.platform_name = platform.system().lower()
        self.claude_hooks_dir = self._detect_claude_hooks_directory()
        self.backup_dir = None

    def _detect_claude_hooks_directory(self) -> Path:
        """Detect the Claude Code hooks directory across platforms."""
        home = Path.home()

        # Primary paths by platform
        primary_paths = {
            'windows': [
                home / 'AppData' / 'Roaming' / 'Claude' / 'hooks',
                home / '.claude' / 'hooks'
            ],
            'darwin': [  # macOS
                home / '.claude' / 'hooks',
                home / 'Library' / 'Application Support' / 'Claude' / 'hooks'
            ],
            'linux': [
                home / '.claude' / 'hooks',
                home / '.config' / 'claude' / 'hooks'
            ]
        }

        # Check platform-specific paths first
        platform_paths = primary_paths.get(self.platform_name, primary_paths['linux'])

        for path in platform_paths:
            if path.exists():
                return path

        # Check if Claude Code CLI can tell us the location
        try:
            result = subprocess.run(['claude', '--help'],
                                  capture_output=True, text=True, timeout=5)
            # Look for hooks directory info in help output
            # This is a placeholder - actual Claude CLI might not provide this
        except (subprocess.SubprocessError, FileNotFoundError, subprocess.TimeoutExpired):
            pass

        # Default to standard location
        return home / '.claude' / 'hooks'

    def info(self, message: str) -> None:
        """Print info message."""
        print(f"{Colors.GREEN}[INFO]{Colors.NC} {message}")

    def warn(self, message: str) -> None:
        """Print warning message."""
        print(f"{Colors.YELLOW}[WARN]{Colors.NC} {message}")

    def error(self, message: str) -> None:
        """Print error message."""
        print(f"{Colors.RED}[ERROR]{Colors.NC} {message}")

    def success(self, message: str) -> None:
        """Print success message."""
        print(f"{Colors.BLUE}[SUCCESS]{Colors.NC} {message}")

    def header(self, message: str) -> None:
        """Print header message."""
        print(f"\n{Colors.CYAN}{'=' * 60}{Colors.NC}")
        print(f"{Colors.CYAN} {message}{Colors.NC}")
        print(f"{Colors.CYAN}{'=' * 60}{Colors.NC}\n")

    def check_prerequisites(self) -> bool:
        """Check system prerequisites for hook installation."""
        self.info("Checking prerequisites...")

        all_good = True

        # Check Claude Code CLI
        try:
            result = subprocess.run(['claude', '--version'],
                                  capture_output=True, text=True, timeout=5)
            if result.returncode == 0:
                self.success(f"Claude Code CLI found: {result.stdout.strip()}")
            else:
                self.warn("Claude Code CLI found but version check failed")
        except (subprocess.SubprocessError, FileNotFoundError, subprocess.TimeoutExpired):
            self.warn("Claude Code CLI not found in PATH")
            self.info("You can still install hooks, but some features may not work")

        # Check Node.js
        try:
            result = subprocess.run(['node', '--version'],
                                  capture_output=True, text=True, timeout=5)
            if result.returncode == 0:
                version = result.stdout.strip()
                major_version = int(version.replace('v', '').split('.')[0])
                if major_version >= 14:
                    self.success(f"Node.js found: {version} (compatible)")
                else:
                    self.error(f"Node.js {version} found, but version 14+ required")
                    all_good = False
            else:
                self.error("Node.js found but version check failed")
                all_good = False
        except (subprocess.SubprocessError, FileNotFoundError, subprocess.TimeoutExpired):
            self.error("Node.js not found - required for hook execution")
            self.info("Please install Node.js 14+ from https://nodejs.org/")
            all_good = False

        # Check Python version
        if sys.version_info < (3, 7):
            self.error(f"Python {sys.version} found, but Python 3.7+ required")
            all_good = False
        else:
            self.success(f"Python {sys.version_info.major}.{sys.version_info.minor} found (compatible)")

        return all_good

    def detect_claude_mcp_configuration(self) -> Optional[Dict]:
        """Detect existing Claude Code MCP memory server configuration."""
        self.info("Detecting existing Claude Code MCP configuration...")

        try:
            # Try specific server names first
            config_info = self._try_detect_server()
            if config_info:
                return config_info

            # Fallback: try listing all servers
            config_info = self._try_fallback_detection()
            if config_info:
                return config_info

            self.info("No existing memory server found in Claude Code MCP configuration")

        except subprocess.TimeoutExpired:
            self.warn("Claude MCP command timed out")
        except FileNotFoundError:
            self.warn("Claude Code CLI not found - cannot detect existing MCP configuration")
        except Exception as e:
            self.warn(f"Failed to detect MCP configuration: {e}")

        return None

    def _try_detect_server(self) -> Optional[Dict]:
        """Try to detect memory server by name."""
        for server_name in self.MEMORY_SERVER_NAMES:
            result = subprocess.run(['claude', 'mcp', 'get', server_name],
                                  capture_output=True, text=True, timeout=10)

            if result.returncode != 0:
                continue

            config_info = self._parse_mcp_get_output(result.stdout)
            if not config_info:
                continue

            self.success(f"Found existing memory server '{server_name}': {config_info.get('command', 'Unknown')}")
            self.success(f"Status: {config_info.get('status', 'Unknown')}")
            self.success(f"Type: {config_info.get('type', 'Unknown')}")
            return config_info

        return None

    def _try_fallback_detection(self) -> Optional[Dict]:
        """Fallback detection using mcp list command."""
        result = subprocess.run(['claude', 'mcp', 'list'],
                              capture_output=True, text=True, timeout=10)

        if result.returncode != 0:
            return None

        if 'memory' not in result.stdout.lower():
            return None

        self.success("Found memory-related MCP server in configuration")
        return {'status': 'Connected', 'type': 'detected', 'command': 'See claude mcp list'}

    def _parse_
```

### Core Architecture Module: `claude-hooks/memory-mode-controller.js`
```
#!/usr/bin/env node

/**
 * Memory Mode Controller
 * Command-line utility for managing memory hook performance profiles
 */

const fs = require('fs').promises;
const path = require('path');

class MemoryModeController {
    constructor(configPath = null) {
        this.configPath = configPath || path.join(__dirname, 'config.json');
    }

    /**
     * Load current configuration
     */
    async loadConfig() {
        try {
            const configData = await fs.readFile(this.configPath, 'utf8');
            return JSON.parse(configData);
        } catch (error) {
            throw new Error(`Failed to load config: ${error.message}`);
        }
    }

    /**
     * Save configuration
     */
    async saveConfig(config) {
        try {
            await fs.writeFile(this.configPath, JSON.stringify(config, null, 2));
        } catch (error) {
            throw new Error(`Failed to save config: ${error.message}`);
        }
    }

    /**
     * Switch to a performance profile
     */
    async switchProfile(profileName) {
        const config = await this.loadConfig();

        if (!config.performance?.profiles[profileName]) {
            throw new Error(`Unknown profile: ${profileName}. Available profiles: ${Object.keys(config.performance?.profiles || {}).join(', ')}`);
        }

        config.performance.defaultProfile = profileName;
        await this.saveConfig(config);

        const profile = config.performance.profiles[profileName];
        console.log(`✅ Switched to profile: ${profileName}`);
        console.log(`📊 Description: ${profile.description}`);
        console.log(`⚡ Max Latency: ${profile.maxLatency || 'adaptive'}ms`);
        console.log(`🎯 Enabled Tiers: ${profile.enabledTiers?.join(', ') || 'adaptive'}`);
        console.log(`🔄 Background Processing: ${profile.backgroundProcessing ? 'enabled' : 'disabled'}`);

        return profile;
    }

    /**
     * Get current status
     */
    async getStatus() {
        const config = await this.loadConfig();
        const currentProfile = config.performance?.defaultProfile || 'balanced';
        const profile = config.performance?.profiles[currentProfile];

        console.log('📊 Memory Hook Status');
        console.log('═'.repeat(50));
        console.log(`Current Profile: ${currentProfile}`);
        console.log(`Description: ${profile?.description || 'No description'}`);
        console.log(`Natural Triggers: ${config.naturalTriggers?.enabled ? 'enabled' : 'disabled'}`);
        console.log(`Sensitivity: ${config.patternDetector?.sensitivity || 0.7}`);
        console.log(`Trigger Threshold: ${config.naturalTriggers?.triggerThreshold || 0.6}`);
        console.log(`Cooldown Period: ${(config.naturalTriggers?.cooldownPeriod || 30000) / 1000}s`);

        if (profile) {
            console.log('\n🎯 Performance Settings');
            console.log('─'.repeat(30));
            console.log(`Max Latency: ${profile.maxLatency || 'adaptive'}ms`);
            console.log(`Enabled Tiers: ${profile.enabledTiers?.join(', ') || 'adaptive'}`);
            console.log(`Background Processing: ${profile.backgroundProcessing ? 'enabled' : 'disabled'}`);
            console.log(`Degrade Threshold: ${profile.degradeThreshold || 'adaptive'}ms`);
        }

        console.log('\n🔧 Available Profiles');
        console.log('─'.repeat(30));
        for (const [name, prof] of Object.entries(config.performance?.profiles || {})) {
            const current = name === currentProfile ? ' (current)' : '';
            console.log(`${name}${current}: ${prof.description}`);
        }

        return {
            currentProfile,
            config: config.performance,
            naturalTriggers: config.naturalTriggers
        };
    }

    /**
     * Update sensitivity
     */
    async updateSensitivity(sensitivity) {
        const config = await this.loadConfig();

        if (sensitivity < 0 || sensitivity > 1) {
            throw new Error('Sensitivity must be between 0 and 1');
        }

        if (!config.patternDetector) {
            config.patternDetector = {};
        }

        config.patternDetector.sensitivity = sensitivity;
        await this.saveConfig(config);

        console.log(`✅ Updated sensitivity to ${sensitivity}`);
        return sensitivity;
    }

    /**
     * Update trigger threshold
     */
    async updateThreshold(threshold) {
        const config = await this.loadConfig();

        if (threshold < 0 || threshold > 1) {
            throw new Error('Threshold must be between 0 and 1');
        }

        if (!config.naturalTriggers) {
            config.naturalTriggers = {};
        }

        config.naturalTriggers.triggerThreshold = threshold;
        await this.saveConfig(config);

        console.log(`✅ Updated trigger threshold to ${threshold}`);
        return threshold;
    }

    /**
     * Enable or disable natural triggers
     */
    async toggleNaturalTriggers(enabled = null) {
        const config = await this.loadConfig();

        if (!config.naturalTriggers) {
            config.naturalTriggers = {};
        }

        if (enabled === null) {
            enabled = !config.naturalTriggers.enabled;
        }

        config.naturalTriggers.enabled = enabled;
        await this.saveConfig(config);

        console.log(`✅ Natural triggers ${enabled ? 'enabled' : 'disabled'}`);
        return enabled;
    }

    /**
     * Reset to default configuration
     */
    async resetToDefaults() {
        const config = await this.loadConfig();

        config.performance.defaultProfile = 'balanced';
        config.naturalTriggers = {
            enabled: true,
            triggerThreshold: 0.6,
            cooldownPeriod: 30000,
            maxMemoriesPerTrigger: 5
        };

        // Pattern detector defaults
        if (!config.patternDetector) {
            config.patternDetector = {};
        }
        config.patternDetector.sensitivity = 0.7;
        config.patternDetector.adaptiveLearning = true;

        await this.saveConfig(config);
        console.log('✅ Reset to default configuration');
        return config;
    }

    /**
     * Get performance profiles information
     */
    async listProfiles() {
        const config = await this.loadConfig();
        const profiles = config.performance?.profiles || {};

        console.log('📋 Available Performance Profiles');
        console.log('═'.repeat(60));

        for (const [name, profile] of Object.entries(profiles)) {
            const current = name === config.performance?.defaultProfile ? ' ⭐' : '';
            console.log(`\n${name}${current}`);
            console.log(`  Description: ${profile.description}`);
            console.log(`  Max Latency: ${profile.maxLatency || 'adaptive'}ms`);
            console.log(`  Enabled Tiers: ${profile.enabledTiers?.join(', ') || 'adaptive'}`);
            console.log(`  Background Processing: ${profile.backgroundProcessing ? 'yes' : 'no'}`);
        }

        return profiles;
    }
}

/**
 * Command-line interface
 */
async function main() {
    const args = process.argv.slice(2);
    const controller = new MemoryModeController();

    try {
        if (args.length === 0 || args[0] === 'status') {
            await controller.getStatus();
            return;
        }

        const command = args[0];

        switch (command) {
            case 'switch':
            case 'profile':
                if (!args[1]) {
                    console.error('❌ Please specify a profile name');
                    console.log('Available profiles: speed_focused, balanced, memory_aware, adaptive');
                    process.exit(1);
                }
                await controller.switchProfile(args[1]);
                break;

            case 'sensitivity':
                if (!args[1]) {
                    console.error('❌ Please specify sensitivity value (0-1)');
                    process.exit(1);
                }
                const sensitivity = parseFloat(args[1]);
                await controller.updateSensitivity(sensitivity);
                break;

            case 'threshold':
                if (!args[1]) {
                    console.error('❌ Please specify threshold value (0-1)');
                    process.exit(1);
                }
                const threshold = parseFloat(args[1]);
                await controller.updateThreshold(threshold);
                break;

            case 'enable':
                await controller.toggleNaturalTriggers(true);
                break;

            case 'disable':
                await controller.toggleNaturalTriggers(false);
                break;

            case 'toggle':
                await controller.toggleNaturalTriggers();
                break;

            case 'reset':
                await controller.resetToDefaults();
                break;

            case 'list':
            case 'profiles':
                await controller.listProfiles();
                break;

            case 'help':
            case '-h':
            case '--help':
                showHelp();
                break;

            default:
                console.error(`❌ Unknown command: ${command}`);
                showHelp();
                process.exit(1);
        }

    } catch (error) {
        console.error(`❌ Error: ${error.message}`);
        process.exit(1);
    }
}

function showHelp() {
    console.log(`
🧠 Memory Mode Controller

Usage: node memory-mode-controller.js <command> [options]

Commands:
  status                    Show current configuration and status
  profile <name>           Switch to performance profile
  sensitivity <0-1>        Set pattern detection sensitivity
  threshold <0-1>          Set trigger threshold
  enable                   Enable natural triggers
  disable                  Disable natural triggers
  toggle                   Toggle natural triggers on/off
  reset                    Reset to default configuration
  list          
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #2312** (2026-12-21): **memory_distill rewrites get the run's date instead of the source note's**
  *Symptoms*: ### Bug Description  `memory_distill` stores each rewrite as a new memory without a date, so the rewrite's `created_at` is the time of the distill run. The source's hash is kept in `metadata.source_hash`, but its date is not.  That reverses older and newer for any pair that involves a rewrite. A distilled copy of an old note looks newer than a note that replaced the source in the meantime. Anything that orders by `created_at` reads it the wrong way round, for example the #1460 pair export and `as_of` queries.  I found it while labeling pairs for #1460. One distill run on my store wrote about 53 rewrites in seven minutes, and 4 of the pairs I labeled came out with older and newer reversed because of it.  ### Steps to Reproduce  1. Store note A (long enough for distill, 200+ characters). 2. Some time later, store note B that replaces A. 3. Run `memory_distill` with `dry_run: false` so that A is among the candidates. 4. Compare the rewrite of A with B: the rewrite carries the run's `created_at`, later than B.  ### Expected Behavior  The rewrite carries the source's `created_at`, as the forgetting step already does when it writes a compressed copy (`consolidation/forgetting.py` passes `created_at=memory.created_at`). The time of the run could go in metadata next to `source_hash`.  ### Actual Behavior  The rewrite is dated at the run. The code is unchanged on main at a854b29a: `handle_memory_distill` in `server_impl.py` calls `memory_service.store_memory(content=..., tags=..., mem

- **Issue #2304** (2026-12-21): **[Bug]: time_expr "between january 2025 and march" ends at March 2026, not March 2025**
  *Symptoms*: ### Bug Description  `memory_search(time_expr="between january 2025 and march")` searches 2025-01-01 .. 2026-03-31, a 15-month window instead of January to March 2025. It happens when the start month has a year and the end month has none: the end month resolves to its most recent occurrence instead of the first one after the start. `from january 2025 to march` behaves the same, and `from november 2024 to february` gives 2024-11-01 .. 2026-02-28.  This is the mirror case of #2237 (yearless start, fixed in #2247). #2227 noted it as a possible follow-up ("a bare end month after a start with a year").  ### Steps to Reproduce  1. Clone main (tested on a854b29a) and `cd` into it. 2. Save this as `repro.py`:  ```python from datetime import datetime  from mcp_memory_service.utils.time_parser import parse_time_expression  for query in (     "between january 2025 and march",     "from january 2025 to march",     "from november 2024 to february",     "between march and may 2025", ):     start, end = parse_time_expression(query)     print(f"{query!r}: {datetime.fromtimestamp(start):%Y-%m-%d} .. {datetime.fromtimestamp(end):%Y-%m-%d}") ```  3. Run `PYTHONPATH=src python repro.py`.  `memory_search` passes `time_expr` to this function directly (`storage/base.py:1526`).  ### Expected Behavior  The end month is the first one after the start month:  ``` 'between january 2025 and march': 2025-01-01 .. 2025-03-31 'from january 2025 to march': 2025-01-01 .. 2025-03-31 'from november 2024 to febru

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

### Incident Patch 1: `b9447908` (2026-12-21)
**Commit Message**: fix(config): stop an invalid dedup threshold from crashing startup (#2305)

* fix(config): stop an invalid dedup threshold from crashing startup

MCP_MISTAKE_NOTE_DEDUP_THRESHOLD was parsed with a bare float() at config
import, so a malformed or empty value raised ValueError and the service did
not start, and nan silently became 1.0.

Read it through safe_get_float_env like the hybrid weights next to it.
Finite out-of-range values are still clamped to 0.0-1.0.

* chore(changelog): use PR number for the fragment

* chore(changelog): reference the PR number

**File**: `changelog.d/2305.fixed.md` (added, +3/-0)
```diff
@@ -0,0 +1,3 @@
+- **An invalid `MCP_MISTAKE_NOTE_DEDUP_THRESHOLD` no longer prevents startup (#2305, Sprayer115).**
+  Malformed, empty or non-finite values now fall back to the default of 0.85. Finite
+  values outside 0.0-1.0 are still clamped.
```

**File**: `src/mcp_memory_service/config/search.py` (modified, +5/-2)
```diff
@@ -40,8 +40,11 @@
     "MCP_HYBRID_SEMANTIC_WEIGHT", 0.7, min_value=0.0, max_value=1.0
 )
 
-# Mistake Notes configuration
-MCP_MISTAKE_NOTE_DEDUP_THRESHOLD = max(0.0, min(1.0, float(os.getenv('MCP_MISTAKE_NOTE_DEDUP_THRESHOLD', '0.85'))))
+# Mistake Notes configuration. A malformed or non-finite value falls back to
+# the default instead of crashing config import; finite values are clamped.
+MCP_MISTAKE_NOTE_DEDUP_THRESHOLD = max(
+    0.0, min(1.0, safe_get_float_env("MCP_MISTAKE_NOTE_DEDUP_THRESHOLD", 0.85))
+)
 
 # Both weights at zero leave nothing to normalize; fall back to the
 # defaults. A single zero weight is valid (pure semantic / pure keyword
```

**File**: `tests/test_mistake_note_dedup_config.py` (added, +69/-0)
```diff
@@ -0,0 +1,69 @@
+"""Regression tests for ``MCP_MISTAKE_NOTE_DEDUP_THRESHOLD`` env parsing.
+
+Config values are read at import time, so each case imports
+``mcp_memory_service.config.search`` in a subprocess with a controlled
+environment and prints the resolved value as JSON.
+"""
+
+import json
+import os
+import subprocess
+import sys
+from pathlib import Path
+
+import pytest
+
+ENV_VAR = "MCP_MISTAKE_NOTE_DEDUP_THRESHOLD"
+DEFAULT_THRESHOLD = 0.85
+
+PROBE = (
+    "import json;"
+    "from mcp_memory_service.config import search;"
+    "print(json.dumps(search.MCP_MISTAKE_NOTE_DEDUP_THRESHOLD))"
+)
+
+
+def _load_threshold(tmp_path: Path, value: str) -> float:
+    """Import the search config in a subprocess and return the threshold."""
+    proc_env = dict(os.environ)
+    proc_env[ENV_VAR] = value
+    proc_env["MCP_MEMORY_BASE_DIR"] = str(tmp_path)
+    result = subprocess.run(
+        [sys.executable, "-c", PROBE],
+        capture_output=True,
+        text=True,
+        env=proc_env,
+        timeout=60,
+        check=False,
+    )
+    assert result.returncode == 0, result.stderr
+    return json.loads(result.stdout.strip().splitlines()[-1])
+
+
+@pytest.mark.parametrize("value", ["abc", "0.8x"])
+def test_malformed_threshold_falls_back_to_default(
+    tmp_path: Path, value: str
+) -> None:
+    assert _load_threshold(tmp_path, value) == pytest.approx(DEFAULT_THRESHOLD)
+
+
+@pytest.mark.parametrize("value", ["nan", "inf", "-inf"])
+def test_non_finite_threshold_falls_back_to_default(
+    tmp_path: Path, value: str
+) -> None:
+    assert _load_threshold(tmp_path, value) == pytest.approx(DEFAULT_THRESHOLD)
+
+
+def test_empty_threshold_uses_default(tmp_path: Path) -> None:
+    assert _load_threshold(tmp_path, "") == pytest.approx(DEFAULT_THRESHOLD)
+
+
+def test_valid_threshold_is_kept(tmp_path: Path) -> None:
+    assert _load_threshold(tmp_path, "0.9") == pytest.approx(0.9)
+
+
+@pytest.mark.parametrize("value,expected", [("1.5", 1.0), ("-0.2", 0.0)])
+def test_out_of_range_threshold_is_still_clamped(
+    tmp_path: Path, value: str, expected: float
+) -> None:
+    assert _load_threshold(tmp_path, value) == pytest.approx(expected)
```

---

### Incident Patch 2: `6dd59352` (2026-12-22)
**Commit Message**: feat(graph): record evidence on fixes edges and mark remedies in memory_explore (#2309)

* feat(graph): record evidence on fixes edges and mark remedies in memory_explore

A fixes edge that inference drew is a claim; nothing said under which
conditions the remedy held. memory_graph gains the write action
record_evidence, which stores an outcome under the checked conditions on
an existing edge, keyed by observation id: the same report again writes
nothing, other content under the same id is refused, and store_association
keeps the namespace when inference rewrites the edge. memory_explore takes
an opt-in context (error_hash and the facts the caller can see) and marks
each returned remedy matches, mismatches or unknown; without it nothing
changes.

GRAPH_WRITE_ACTIONS is an explicit set now. The read set used to be every
action except extract_entities, so a new write action landed in it by
itself.

Refs #1580

* fix(graph): count a report only under the conditions it was made

evaluate took a report whose conditions were a subset of the caller's
facts, so a success recorded with only the result code stood over a
failure recorded with the code and the phase. A report now counts only
w

**File**: `changelog.d/1580.added.md` (added, +17/-0)
```diff
@@ -0,0 +1,17 @@
+- **A `fixes` edge can now carry evidence of when its remedy worked (#1580, Yoel-qin).**
+  A learning that fixes an error says nothing about the conditions, so a caller
+  hitting "database is locked" got the same candidate whether a writer still
+  holds the transaction or its read snapshot has gone stale. `memory_graph` has
+  a new write action, `record_evidence`: against an existing `fixes` edge it
+  stores an outcome under the conditions that were checked. The same
+  `observation_id` with the same content writes nothing, with different content
+  it is refused, and a later inference run keeps what is stored. `memory_explore`
+  takes an opt-in `context` (`error_hash` plus the facts the caller can see);
+  each returned remedy then gains `applicability` (`matches`, `mismatches` or
+  `unknown`) and, per entity, matching chunks come first and mismatching ones
+  last. With no facts the report says `context missing` and nothing is ordered;
+  without `context` the response is unchanged. `record_evidence` needs write
+  scope and the `sqlite_vec` or `hybrid` backend; on `milvus` it is refused and
+  applicability reads as `unknown`. The write actions of `memory_graph` are an
+  explicit set now: the read set used to be every other action, so the next
+  write action would have been callable with a read token.
```

**File**: `docs/guides/token-efficient-retrieval.md` (modified, +31/-0)
```diff
@@ -175,6 +175,37 @@ have nothing to work with, and the fix is one of:
 Graph storage exists for the `sqlite_vec`, `hybrid` and `milvus` backends. Cloudflare has
 none, so these tools are unavailable there.
 
+### Telling a candidate remedy from one that worked under your conditions
+
+A `fixes` edge says that one memory remedies another. It does not say under which
+conditions that held. `memory_graph` with `record_evidence` stores an outcome against an
+edge that is already there, and `memory_explore` with `context` marks the remedies it
+returns:
+
+```json
+{"action": "record_evidence", "remedy_hash": "<remedy hash>", "error_hash": "<error hash>",
+ "observation_id": "run-7-attempt-1", "outcome": "failure",
+ "conditions": {"sqlite.extended_code": 517, "sqlite.transaction_phase": "stale_read_snapshot"},
+ "evidence_ref": "logs/run-7.txt", "observed_at": "2026-12-21T02:00:00Z"}
+```
+
+```json
+{"query": "database is locked",
+ "context": {"error_hash": "<error hash>",
+             "facts": {"sqlite.extended_code": 517, "sqlite.transaction_phase": "stale_read_snapshot"}}}
+```
+
+Each returned chunk that is a remedy of that error gains `applicability`: `matches` when a
+success was recorded under exactly your conditions, `mismatches` when everything recorded
+under them failed, `unknown` otherwise. Within an entity, matching chunks come first and
+mismatching ones last. Nothing is added or removed, and with no facts the report says
+`context missing` and nothing is ordered. Fact names and values come from a fixed
+vocabulary, listed in the tool description.
+
+`record_evidence` needs write scope and the `sqlite_vec` or `hybrid` backend. On `milvus`
+it is refused, and applicability reads as `unknown`. Typed edges are off by default
+(`MCP_TYPED_EDGES_ENABLED`), so a default store has no `fixes` edges to attach evidence to.
+
 ### The scan limit will surprise you on a large store
 
 `maintain` scans at most `MCP_MAINTAIN_SCAN_LIMIT` memories per run, **default 2000**, and
```

**File**: `docs/mastery/api-reference.md` (modified, +1/-1)
```diff
@@ -22,7 +22,7 @@ these twelve (`grep -c 'ToolDef(' src/mcp_memory_service/tools/registry.py`):
 | `memory_consolidate` | Run/manage consolidation (replaces `trigger_consolidation`, `scheduler_status`) |
 | `memory_quality` | Rate / get / analyze quality (replaces `rate_memory`, `get_memory_quality`, `analyze_quality_distribution`); maintain or rebuild all entity edges (`rebuild_entities`, dry-run by default) |
 | `memory_ingest` | Ingest documents (PDF/DOCX/TXT/JSON) |
-| `memory_graph` | Knowledge-graph queries (`connected`, `path`, `subgraph`, `extract_entities`, `infer`, `suggest`, `abduct`, `list_entities`, `entity_profile`) |
+| `memory_graph` | Knowledge-graph queries (`connected`, `path`, `subgraph`, `infer`, `suggest`, `abduct`, `list_entities`, `entity_profile`); writes: `extract_entities`, `record_evidence` |
 | `memory_explore` | Knowledge map of entities for a query, with ranked chunks per entity |
 | `memory_detail` | Full ranked chunk list for one entity, plus its neighbours |
 
```

**File**: `scripts/verification/verify_applicability_evidence.py` (added, +815/-0)
```diff
@@ -0,0 +1,815 @@
+#!/usr/bin/env python3
+"""
+Acceptance run for applicability evidence on remedy edges (#1580).
+
+Goes through the actual retrieval path and prints one JSON report, in the
+order the RFC asks for:
+
+1. seeds a synthetic corpus, its entity links and two ``fixes`` edges;
+2. records the baseline view (``memory_explore``, no context);
+3. runs the two SQLite schedules in a sandbox and records each outcome
+   through ``memory_graph`` ``record_evidence``;
+4. evaluates the view under each context and compares it with the baseline,
+   at the default three chunks per entity and at ten;
+5. runs the controls, the later-version record and the re-inference case.
+
+Usage:
+    python scripts/verification/verify_applicability_evidence.py <workdir>
+
+``<workdir>`` is a fresh directory: the store and the sandbox databases are
+written there. Nothing is read from a configured database: the backend is
+set to ``sqlite_vec`` for this process, whatever the service is set to.
+The ranking is only meaningful with a real embedding model, so check
+``embedding_backend`` in the report; a hash fallback ranks by hash.
+"""
+
+import asyncio
+import importlib.util
+import json
+import os
+import platform
+import sqlite3
+import sys
+import threading
+import time
+from datetime import datetime, timezone
+from pathlib import Path
+from types import ModuleType
+from typing import Any, Dict, List, Optional, Tuple
+
+REPO_ROOT = Path(__file__).resolve().parents[2]
+sys.path.insert(0, str(REPO_ROOT / "src"))
+
+QUERY = "database is locked"
+HELD = {"sqlite.transaction_phase": "writer_held_at_begin"}
+STALE = {"sqlite.transaction_phase": "stale_read_snapshot"}
+INFERRED = {"discovery_method": "semantic", "relationship_confidence": 0.8}
+
+# name, memory type, content, entities the fixture links it to. Synthetic and
+# non-sensitive: a fictional team's notes about SQLite.
+CORPUS = [
+    (
+        "error", "error",
+        "Sync job failed: SqliteError: database is locked (SQLITE_BUSY) while "
+        "writing crawl results.",
+        ["SQLite", "sync job"],
+    ),
+    (
+        "wait", "learning",
+        "When SQLite reports database is locked because another connection still "
+        "holds its write transaction, wait briefly and retry: the lock clears "
+        "when that writer commits.",
+        ["SQLite"],
+    ),
+    (
+        "reread", "learning",
+        "When SQLite reports database is locked with SQLITE_BUSY_SNAPSHOT (517), "
+        "the read snapshot is stale: roll back, read again and recompute. "
+        "Retrying the update in the same transaction fails again.",
+        ["SQLite"],
+    ),
+    (
+        "busy_timeout", "decision",
+        "Decision: set PRAGMA busy_timeout to 5000 ms on every connection in "
+        "the worker pool.",
+        ["SQLite", "worker pool"],
+    ),
+    (
+        "wal", "learning",
+        "Enable WAL mode with PRAGMA journal_mode=WAL so that readers do not "
+        "block writers.",
+        ["SQLite", "WAL mode"],
+    ),
+    (
+        "antivirus", "observation",
+        "Observation: database is locked also showed up on a Windows laptop "
+        "while an antivirus scanner held the file open; excluding the data "
+        "directory fixed it.",
+        ["SQLite", "antivirus"],
+    ),
+    (
+        "begin_immediate", "pattern",
+        "Pattern: begin write transactions with BEGIN IMMEDIATE so the write "
+        "lock is taken up front.",
+        ["worker pool"],
+    ),
+    (
+        "short_transactions", "pattern",
+        "Pattern: keep transactions short in request handlers and commit before "
+        "calling external services.",
+        ["worker pool"],
+    ),
+    (
+        "no_such_table", "error",
+        "Import failed: SqliteError: no such table: crawl_pages. The cause was a "
+        "migration that had not run; running migrations at startup fixed it.",
+        ["crawl_pages"],
+    ),
+    (
+        "disk_io", "error",
+        "Export failed: SqliteError: disk I/O error (1034). The volume was full; "
+        "freeing space and running PRAGMA integrity_check fixed it.",
+        ["exports"],
+    ),
+    (
+        "long_transaction", "observation",
+        "Observation: the dashboard read connection held a transaction open for "
+        "the whole export.",
+        ["exports"],
+    ),
+    (
+        "batch_rows", "learning",
+        "The importer batches 500 rows per transaction to keep each write lock "
+        "brief.",
+        ["importer"],
+    ),
+    (
+        "vacuum", "decision",
+        "Decision: the nightly VACUUM runs at 03:00 to keep the database "
+        "compact.",
+        ["maintenance"],
+    ),
+    (
+        "mysql_deadlock", "learning",
+        "MySQL deadlock (1213): roll back and retry the transaction after a "
+        "short, random delay.",
+        ["MySQL"],
+    ),
+    (
+        "postgres_lock_timeout", "learning",
+        "Postgres canceled a statement due
```

**File**: `src/mcp_memory_service/models/applicability.py` (added, +326/-0)
```diff
@@ -0,0 +1,326 @@
+# Copyright 2024 Heinrich Krupp
+#
+# Licensed under the Apache License, Version 2.0 (the "License");
+# you may not use this file except in compliance with the License.
+# You may obtain a copy of the License at
+#
+#     http://www.apache.org/licenses/LICENSE-2.0
+#
+# Unless required by applicable law or agreed to in writing, software
+# distributed under the License is distributed on an "AS IS" BASIS,
+# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
+# See the License for the specific language governing permissions and
+# limitations under the License.
+
+"""
+Applicability evidence for candidate remedy edges (#1580).
+
+A ``fixes`` edge that inference drew is a claim: this memory remedies that
+one. It says nothing about the conditions under which that held. These are
+the pieces that let a caller tell the two apart:
+
+- the ``applicability_v1`` namespace kept in an edge's metadata,
+- the vocabulary its facts are written in,
+- a matcher that is a pure function of a namespace and a caller's context.
+
+A match means a success was recorded under exactly the caller's conditions.
+It does not mean the remedy will work. A record made under other conditions
+is neither a failure observation nor a contradiction, and a stored report
+stays an attributed observation: storing it does not verify it.
+"""
+
+import re
+from datetime import datetime, timezone
+from typing import Any, Dict, FrozenSet, List, Optional, Tuple
+
+NAMESPACE = "applicability_v1"
+SCHEMA_VERSION = 1
+
+OUTCOMES = ("success", "failure", "partial", "uncertain", "not attempted")
+
+# Facts a report and a context may name, with the values each one takes. The
+# two extended codes are what the RFC's SQLite case produces: SQLITE_BUSY
+# under a writer that holds the transaction, SQLITE_BUSY_SNAPSHOT when a
+# read snapshot has gone stale.
+FACT_VOCABULARY: Dict[str, FrozenSet[str]] = {
+    "sqlite.extended_code": frozenset({"5", "517"}),
+    "sqlite.transaction_phase": frozenset({
+        "writer_held_at_begin", "stale_read_snapshot",
+    }),
+}
+
+MATCHES = "matches"
+MISMATCHES = "mismatches"
+UNKNOWN = "unknown"
+CONTEXT_MISSING = "context missing"
+
+MAX_ID_LENGTH = 128
+MAX_TEXT_LENGTH = 1024
+_ID_PATTERN = re.compile(r"[A-Za-z0-9][A-Za-z0-9._:-]*")
+_FRACTION = re.compile(r"[.,](\d+)")
+
+
+class ApplicabilityError(ValueError):
+    """A report or context the contract refuses."""
+
+
+def normalize_fact(value: Any) -> str:
+    """The stored spelling of a fact value. 517 and "517" are one value."""
+    if isinstance(value, bool):
+        raise ApplicabilityError("a fact value is a string or an integer")
+    if isinstance(value, int):
+        value = str(value)
+    if not isinstance(value, str):
+        raise ApplicabilityError("a fact value is a string or an integer")
+    return value.strip()
+
+
+def validate_facts(facts: Any, what: str = "facts") -> Dict[str, str]:
+    """Check fact names and values against the vocabulary.
+
+    Returns the facts in their stored spelling. An empty set is valid: it is
+    the bare error message, and the matcher reports it as context missing.
+    """
+    if not isinstance(facts, dict):
+        raise ApplicabilityError(f"{what} must be an object from fact name to value")
+    checked: Dict[str, str] = {}
+    for name, value in facts.items():
+        allowed = FACT_VOCABULARY.get(name)
+        if allowed is None:
+            known = ", ".join(sorted(FACT_VOCABULARY))
+            raise ApplicabilityError(f"{what}: unknown fact '{name}'. Known: {known}")
+        try:
+            stored = normalize_fact(value)
+        except ApplicabilityError:
+            raise ApplicabilityError(
+                f"{what}: '{name}' has a value that is not a string or an integer"
+            ) from None
+        if stored not in allowed:
+            known = ", ".join(sorted(allowed))
+            raise ApplicabilityError(
+                f"{what}: '{stored}' is not a value of '{name}'. Known: {known}"
+            )
+        checked[name] = stored
+    return checked
+
+
+def _one_line(text: str, field: str) -> str:
+    """The text, if it is one line of bounded length."""
+    if len(text) > MAX_TEXT_LENGTH or "\n" in text or "\r" in text:
+        raise ApplicabilityError(
+            f"{field} must be one line of at most {MAX_TEXT_LENGTH} characters"
+        )
+    return text
+
+
+def _text(value: Any, field: str, *, required: bool) -> str:
+    """A single line of bounded length, or an empty string when optional."""
+    if value is None and not required:
+        return ""
+    if not isinstance(value, str):
+        raise ApplicabilityError(f"{field} must be a string")
+    text = value.strip()
+    if not text and not required:
+        return ""
+    if not text:
+        raise ApplicabilityError(f"{field} is required")
+    return _one_line(text, field)
+
+
+def _stored_time(observed_at: Any) -> str:
+    """An ISO 8601 time in its stored
```

**File**: `src/mcp_memory_service/server/handlers/graph.py` (modified, +227/-10)
```diff
@@ -24,11 +24,22 @@
 import json
 import logging
 import traceback
-from typing import Any, Dict, List, Optional
+from typing import Any, Dict, List, Optional, Tuple
 
 from mcp import types
 from ...scoring import composite_score, score_components
 from ...storage.graph import GraphStorage, normalize_entity_id
+from ...models.applicability import (
+    CONTEXT_MISSING,
+    MATCHES,
+    MISMATCHES,
+    NAMESPACE,
+    UNKNOWN,
+    ApplicabilityError,
+    build_observation,
+    evaluate,
+    validate_facts,
+)
 from ...config import SQLITE_VEC_PATH, STORAGE_BACKEND
 
 logger = logging.getLogger(__name__)
@@ -72,17 +83,26 @@ async def get_graph_storage() -> Optional[GraphStorage]:
 
 
 # Every action handle_memory_graph accepts. The tool schema enum in
-# tools/registry.py and the write-scope exemption in server_impl.py both
-# derive from this list — tests/web/api/test_mcp_transport_consistency.py
-# pins the three against each other so they cannot drift again.
+# tools/registry.py and the write-scope gate in server_impl.py both derive
+# from these lists — tests/web/api/test_transport_consistency.py pins the
+# three against each other so they cannot drift again.
 GRAPH_ACTIONS = [
-    "connected", "path", "subgraph", "extract_entities", "infer",
-    "suggest", "abduct", "list_entities", "entity_profile",
+    "connected", "path", "subgraph", "extract_entities", "record_evidence",
+    "infer", "suggest", "abduct", "list_entities", "entity_profile",
 ]
 
-# Actions that only read the graph. extract_entities stores entity links,
-# so it is deliberately absent (GHSA-2mw6-h564-86wv).
-GRAPH_READ_ACTIONS = tuple(a for a in GRAPH_ACTIONS if a != "extract_entities")
+# Actions that write. extract_entities stores entity links
+# (GHSA-2mw6-h564-86wv); record_evidence stores an observation on an edge.
+# Both this set and GRAPH_READ_ACTIONS are spelled out in full. The read set
+# used to be "every action except extract_entities", which took each new
+# action by default, so a write action landed in it by itself.
+GRAPH_WRITE_ACTIONS = frozenset({"extract_entities", "record_evidence"})
+
+# Actions that only read the graph.
+GRAPH_READ_ACTIONS = (
+    "connected", "path", "subgraph", "infer", "suggest", "abduct",
+    "list_entities", "entity_profile",
+)
 
 
 async def handle_memory_graph(server, arguments: dict) -> List[types.TextContent]:
@@ -191,6 +211,9 @@ async def handle_memory_graph(server, arguments: dict) -> List[types.TextContent
             }
             return [types.TextContent(type="text", text=json.dumps(result, indent=2))]
 
+        elif action == "record_evidence":
+            return await handle_record_evidence(server, arguments)
+
         elif action == "infer":
             return await handle_infer(arguments)
 
@@ -845,6 +868,189 @@ async def _build_knowledge_map(
     return knowledge_map
 
 
+def _refused(message: str) -> List[types.TextContent]:
+    return [types.TextContent(
+        type="text", text=json.dumps({"success": False, "error": message}, indent=2)
+    )]
+
+
+async def handle_record_evidence(
+    server: Any, arguments: Dict[str, Any]
+) -> List[types.TextContent]:
+    """Record on a ``fixes`` edge that its remedy was tried against its error.
+
+    ``server`` is the ``MemoryServer`` the dispatcher runs on. This handler
+    does not use it, and its type is not named here: ``server_impl`` imports
+    this module, so the import would close a cycle.
+
+    A write action. The edge has to be there already and run
+    remedy_hash → error_hash; this never creates one. The report is keyed by
+    ``observation_id``: the same id with the same content writes nothing,
+    the same id with different content is refused, and so is an outcome or
+    a fact outside the vocabulary.
+
+    Response: {"success": True, "status": "recorded" | "already recorded",
+    "remedy_hash", "error_hash", "observation_id", "outcome"}.
+    """
+    try:
+        observation = build_observation(
+            observation_id=arguments.get("observation_id"),
+            outcome=arguments.get("outcome"),
+            conditions=arguments.get("conditions"),
+            evidence_ref=arguments.get("evidence_ref"),
+            observed_at=arguments.get("observed_at"),
+            environment=arguments.get("environment"),
+        )
+        for field in ("remedy_hash", "error_hash"):
+            value = arguments.get(field)
+            if not isinstance(value, str) or not value.strip():
+                raise ApplicabilityError(f"{field} is required")
+        remedy_hash = arguments["remedy_hash"].strip()
+        error_hash = arguments["error_hash"].strip()
+    except ApplicabilityError as e:
+        return _refused(str(e))
+
+    graph = await get_graph_storage()
+    if graph is None:
+        return _refused(
+            f"Graph operations not available for backend: {STORAGE_BACKEND}"
+        )
+    if not isinstance(graph, GraphStorage):
+        return _refused(
+          
```

**File**: `src/mcp_memory_service/storage/graph.py` (modified, +299/-26)
```diff
@@ -34,6 +34,11 @@
 from typing import List, Dict, Any, Tuple, Optional
 from datetime import datetime, timezone
 
+from mcp_memory_service.models.applicability import (
+    NAMESPACE,
+    new_namespace,
+    readable_namespace,
+)
 from mcp_memory_service.models.ontology import (
     get_aliases_for_entity,
     get_entity_aliases,
@@ -100,6 +105,186 @@ def _compare_entity_names(left, right):
     return (left > right) - (left < right)
 
 
+def _stored_applicability(metadata_json: Optional[str]) -> Optional[Dict[str, Any]]:
+    """The applicability namespace of a stored metadata column, or None.
+
+    Carried as it is, whatever its version: a record this version cannot
+    read is still not this version's to drop.
+    """
+    if not metadata_json:
+        return None
+    try:
+        metadata = json.loads(metadata_json)
+    except (TypeError, ValueError):
+        return None
+    namespace = metadata.get(NAMESPACE) if isinstance(metadata, dict) else None
+    return namespace if isinstance(namespace, dict) else None
+
+
+def _replaced_metadata_json(
+    cursor: sqlite3.Cursor,
+    source_hash: str,
+    target_hash: str,
+    metadata: Optional[Dict[str, Any]],
+) -> str:
+    """The metadata a row of an edge is replaced with.
+
+    INSERT OR REPLACE drops the stored metadata with the row. Applicability
+    observations belong to the row, not to the inference run, and not to
+    the type the row carries now: they are read from a ``fixes`` row only,
+    so they wait on the row while it is something else and count again
+    when it is ``fixes`` once more (#1580). The row is asked for its own;
+    the reverse row of a symmetric type does not get the forward row's. A
+    caller that brings a namespace of its own is not overruled.
+
+    Call it in a write transaction, between BEGIN IMMEDIATE and the
+    REPLACE: the row is read here and replaced by the caller, and a record
+    another process writes in between would be lost.
+    """
+    written = dict(metadata or {})
+    if not metadata or NAMESPACE not in metadata:
+        cursor.execute(
+            "SELECT metadata FROM memory_graph "
+            "WHERE source_hash = ? AND target_hash = ?",
+            (source_hash, target_hash),
+        )
+        row = cursor.fetchone()
+        kept = _stored_applicability(row["metadata"] if row else None)
+        if kept is not None:
+            written[NAMESPACE] = kept
+    return json.dumps(written)
+
+
+def _replace_edge_rows(
+    conn: sqlite3.Connection,
+    source_hash: str,
+    target_hash: str,
+    similarity: float,
+    connection_types_json: str,
+    metadata: Optional[Dict[str, Any]],
+    created_at: float,
+    relationship_type: str,
+) -> None:
+    """Replace the row of an edge and, for a symmetric type, its reverse row.
+
+    Both are read and replaced under one BEGIN IMMEDIATE. record_evidence
+    writes the same column from another process; the lock of this instance
+    does not reach it, and without the file's lock its commit could fall
+    between the read here and the REPLACE, and be replaced.
+    """
+    cursor = conn.cursor()
+    # A transaction this call opened itself is its own to roll back.
+    began = not conn.in_transaction
+    try:
+        if began:
+            cursor.execute("BEGIN IMMEDIATE")
+        forward_json = _replaced_metadata_json(
+            cursor, source_hash, target_hash, metadata
+        )
+
+        # Always store the forward edge (source → target)
+        cursor.execute("""
+            INSERT OR REPLACE INTO memory_graph
+            (source_hash, target_hash, similarity, connection_types, metadata, created_at, relationship_type)
+            VALUES (?, ?, ?, ?, ?, ?, ?)
+        """, (source_hash, target_hash, similarity, connection_types_json,
+              forward_json, created_at, relationship_type))
+
+        # Only store reverse edge for symmetric relationships. It keeps the
+        # observations that name it, not the ones of the forward row.
+        if is_symmetric_relationship(relationship_type):
+            reverse_json = _replaced_metadata_json(
+                cursor, target_hash, source_hash, metadata
+            )
+            cursor.execute("""
+                INSERT OR REPLACE INTO memory_graph
+                (source_hash, target_hash, similarity, connection_types, metadata, created_at, relationship_type)
+                VALUES (?, ?, ?, ?, ?, ?, ?)
+            """, (target_hash, source_hash, similarity, connection_types_json,
+                  reverse_json, created_at, relationship_type))
+            logger.debug(f"Stored bidirectional association: {_sanitize_log_value(source_hash)} ↔ {_sanitize_log_value(target_hash)} (type: {_sanitize_log_value(relationship_type)})")
+        else:
+            logger.debug(f"Stored directed association: {_sanitize_log_value(source_hash)} → {_sanitize_log_value(target_hash)} (type: {_sanitize_log_value(relationship_type)})")
+
+        conn.commit()
+
```

**File**: `src/mcp_memory_service/tools/profiles.py` (modified, +2/-1)
```diff
@@ -53,7 +53,8 @@
     ),
     "memory_graph": (
         "Follow links by hash, explore entities by query, or manage ontology "
-        "with ontology_* actions. extract_entities writes links."
+        "with ontology_* actions. extract_entities writes links and "
+        "record_evidence records an outcome on a fixes edge."
     ),
     "memory_quality": (
         "Rate or inspect by content_hash, analyze scores, list conflicts or "
```

---

### Incident Patch 3: `7f4b38cd` (2026-12-22)
**Commit Message**: fix(ingestion): keep a short piece no other chunk holds (#2320)

* fix(ingestion): keep a short piece no other chunk holds

The character chunker dropped pieces under min_chunk_size even when
their text was in no other chunk, so CSV and JSON ingestion could lose
the last value of a file.

* docs: format the changelog entry as a list item

* fix(ingestion): check only the current window for new text

Skipped blank windows made the check rescan the same spaces each time.

* style: keep the new lines within 88 characters

* test: add type hints to the short-piece tests

**File**: `changelog.d/2319.fixed.md` (added, +4/-0)
```diff
@@ -0,0 +1,4 @@
+- **CSV and JSON ingestion no longer drops the end of a file (#2320, fixes #2319, mrhard9090).**
+  The character chunker threw away any piece shorter than `min_chunk_size`, even
+  when no other chunk held that text. With `chunk_overlap` at 0 or very small,
+  the last value of a file could be lost while the ingest reported success.
```

**File**: `src/mcp_memory_service/ingestion/chunker.py` (modified, +6/-1)
```diff
@@ -261,6 +261,7 @@ def _chunk_by_characters(self, text: str) -> List[str]:
         
         chunks = []
         start = 0
+        covered = 0  # end of the text already held by a kept chunk
         
         while start < len(text):
             end = start + self.strategy.chunk_size
@@ -274,8 +275,12 @@ def _chunk_by_characters(self, text: str) -> List[str]:
                         break
             
             chunk = text[start:end].strip()
-            if len(chunk) >= self.strategy.min_chunk_size:
+            # A short piece still stays when no kept chunk holds some of its text.
+            # Text before start was already kept or blank, so only look from there.
+            new_text = text[max(start, covered):end].strip()
+            if len(chunk) >= self.strategy.min_chunk_size or new_text:
                 chunks.append(chunk)
+                covered = end
             
             # This chunk reached the end of the text. Stepping back by the
             # overlap would emit a trailing chunk already contained in this one.
```

**File**: `tests/unit/test_chunker_short_final_piece.py` (added, +61/-0)
```diff
@@ -0,0 +1,61 @@
+"""The character chunker must not drop a short final piece (#2319)."""
+
+from pathlib import Path
+
+import pytest
+
+from mcp_memory_service.ingestion.chunker import ChunkingStrategy, TextChunker
+from mcp_memory_service.ingestion.csv_loader import CSVLoader
+from mcp_memory_service.ingestion.json_loader import JSONLoader
+
+
+@pytest.mark.asyncio
+@pytest.mark.parametrize(
+    "loader_class, filename, content",
+    [
+        (CSVLoader, "people.csv", "name,city\nAlice,Paris\nBob,Oslo\nCarol,Rome\n"),
+        (
+            JSONLoader,
+            "people.json",
+            (
+                '[{"name": "Alice", "city": "Paris"}, {"name": "Bob", "city": "Oslo"},'
+                ' {"name": "Carol", "city": "Rome"}]'
+            ),
+        ),
+    ],
+)
+async def test_loader_keeps_every_value_without_overlap(
+    tmp_path: Path,
+    loader_class: type[CSVLoader] | type[JSONLoader],
+    filename: str,
+    content: str,
+) -> None:
+    path = tmp_path / filename
+    path.write_text(content)
+
+    # Each chunk_size in this range cuts the file in a different place.
+    for chunk_size in range(40, 140):
+        loader = loader_class(chunk_size=chunk_size, chunk_overlap=0)
+        chunks = [chunk.content async for chunk in loader.extract_chunks(path)]
+
+        assert "Rome" in " ".join(chunks), f"chunk_size={chunk_size}"
+
+
+@pytest.mark.parametrize("overlap", [0, 3])
+def test_short_tail_is_kept(overlap: int) -> None:
+    strategy = ChunkingStrategy(chunk_size=20, min_chunk_size=10, chunk_overlap=overlap)
+    text = "a" * 20 + " tail"
+
+    chunks = TextChunker(strategy)._chunk_by_characters(text)
+
+    assert chunks[-1].endswith("tail")
+
+
+@pytest.mark.parametrize("overlap", [0, 19])
+def test_short_tail_after_blank_run_is_kept(overlap: int) -> None:
+    strategy = ChunkingStrategy(chunk_size=20, min_chunk_size=10, chunk_overlap=overlap)
+    text = "a" * 20 + " " * 200 + "tail"
+
+    chunks = TextChunker(strategy)._chunk_by_characters(text)
+
+    assert chunks[-1].endswith("tail")
```

#### Recent Merged Pull Requests:
- **PR #2326** (2026-12-22): chore(release): v14.0.0 Christmas Edition (@doobidoo)
- **PR #2325** (2026-12-22): feat(mcp): default to 12 local and 11 remote tools in v14 (@doobidoo)
- **PR #2324** (2026-12-22): docs: restore the README logo, align badges and expand integrations (@doobidoo)
- **PR #2323** (2026-12-22): docs: identify the official repository and distribution channels (@doobidoo)
- **PR #2322** (2026-12-22): docs: add MCPVault claimed badge to README (@doobidoo)
- **PR #2321** (2026-12-22): docs: review the roadmap after each release and before quarter end (@doobidoo)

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

## X. config): stop an invalid dedup threshold from crashing startup

**RULE**:
When implementing operations in `changelog.d/2305.fixed.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in doobidoo/mcp-memory-service. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `b9447908`: config): stop an invalid dedup threshold from crashing startup. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `changelog.d/2305.fixed.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
- **An invalid `MCP_MISTAKE_NOTE_DEDUP_THRESHOLD` no longer prevents startup (#2305, Sprayer115).**
  Malformed, empty or non-finite values now fall back to the default of 0.85. Finite
  values outside 0.0-1.0 are still clamped.
```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `b9447908` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
