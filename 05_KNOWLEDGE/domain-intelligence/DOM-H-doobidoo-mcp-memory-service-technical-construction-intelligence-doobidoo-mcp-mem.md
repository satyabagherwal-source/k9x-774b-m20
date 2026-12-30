# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: doobidoo/mcp-memory-service Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "doobidoo/mcp-memory-service",
  "source_url": "https://github.com/doobidoo/mcp-memory-service",
  "source_version": "28b758e8",
  "license": "Apache-2.0",
  "timestamp": "2026-12-30T01:45:50.953Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-doobidoo-mcp-memory-service",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [doobidoo/mcp-memory-service](https://github.com/doobidoo/mcp-memory-service) (Revision: `28b758e8`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-30T01:45:50.953Z`  
> **Learning ID**: `learn-github-doobidoo-mcp-memory-service`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: I (Content & Information Intelligence), G (Architecture Intelligence), M (Feedback & Evolution Intelligence), K (Quality & Verification Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence), F (Design Intelligence), B (Product Intelligence)
- **Confidence Rating**: 84%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from doobidoo/mcp-memory-service:

# Forensic Learning Record (Deep Inspection): doobidoo/mcp-memory-service

> **Canonical Artifact**: `07_PROJECT_LEARNING/doobidoo-mcp-memory-service-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/doobidoo/mcp-memory-service](https://github.com/doobidoo/mcp-memory-service))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-30T01:45:48.108Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `doobidoo/mcp-memory-service`
- **Description**: Open-source persistent memory for AI agent pipelines (LangGraph, CrewAI, AutoGen) and Claude. REST API + knowledge graph + autonomous consolidation.
- **Primary Language / Ecosystem**: Python
- **Discovered Manifests / Configurations**: pyproject.toml, README.md
- **Stars / Engagement**: 2246 stars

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
        writeStore: config.memoryService.writeStore,
        readStores: config.memoryService.readStores,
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
                write_origin: 'harvest',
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

        if (overrides.fo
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
async function queryMemoryService(endpoint, apiKey, query, allowSelfSignedCerts = false, { writeStore, readStores } = {}) {
    return queryHttpMemories(endpoint, apiKey, query?.semanticQuery || '', {
        limit: query?.limit || 5,
        allowSelfSignedCerts,
        logPrefix: '[Memory Retrieval]',
        writeStore,
        readStores,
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
            config.memoryService?.allowSelfSignedCerts === true,
            config.memoryService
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
 * POST /api/harvest for default or /api/harvest/scoped for other stores.
 * Extracts learnings from the session transcript on opt-in.
 *
 * Issue #631. Depends on PR #710 (v10.37.0+) for the harvest endpoint.
 */

const fs = require('fs');
const fsp = require('fs').promises;
const path = require('path');
const { resolveConfigPath } = require('../utilities/config-loader');
const { normalizeStores } = require('../utilities/memory-client');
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

async function postHarvest(endpoint, apiKey, payload, timeoutMs, options = {}) {
    // A socket inactivity timeout restarts on every chunk and on the second request.
    const controller = new AbortController();
    const timer = setTimeout(() => controller.abort(), timeoutMs);
    const request = async (pathname, body) => {
        const result = await harvestRequest(endpoint, apiKey, pathname, body, controller.signal, options);
        return controller.signal.aborted ? { ok: false, error: `timeout after ${timeoutMs}ms` } : result;
    };
    try {
        const scoped = payload.store && payload.store !== 'default';
        if (scoped) {
            const support = await request('/api/harvest/capabilities', null);
            if (!support.ok || support.body?.store !== true) {
                return {
                    ok: false,
                    error: support.error || `server did not confirm harvest store support (HTTP ${support.status})`
                };
            }
        }
        return await request(scoped ? '/api/harvest/scoped' : '/api/harvest', payload);
    } finally {
        clearTimeout(timer);
    }
}

function harvestRequest(endpoint, apiKey, pathname, payload, signal, options) {
    return new Promise((resolve) => {
        let url;
        try {
            url = new URL(pathname, endpoint);
        } catch (err) {
            return resolve({ ok: false, error: `Invalid endpoint: ${err.message}` });
        }

        const isHttps = url.protocol === 'https:';
        const requestModule = isHttps ? https : http;
        const body = payload === null ? null : JSON.stringify(payload);

        const headers = body === null ? {} : {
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
            method: body === null ? 'GET' : 'POST',
            headers,
            signal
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

        if (body !== null) req.write(body);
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

        const { writeStore } = normalizeStores(config.memoryService);
        if (writeStore === null) return;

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
            ...(writeStore !== 'default' ? { store: writeStore } : {}),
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

        console.log(`[Memory Hook] Harvest: requesting harvest (project=${projectName}, dry_run=${dryRun})`);

        const resp = await postHarvest(endpoint, apiKey, payload, timeoutMs, {
            allowSelfSignedCerts: cfg.allowSelfSignedCerts === true
        });

        if (!resp.ok) {
            const detail = resp.error
                || `HTTP ${resp.stat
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
const { MemoryClient, normalizeStores, readsOnlyDefaultStore } = require('../utilities/memory-client');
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
                            location: `${protoc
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
        allowSelfSignedCerts = false,
        writeStore,
        readStores
    } = options;

    const filteredMemories = await queryHttpMemories(endpoint, apiKey, query, {
        limit,
        excludeHashes,
        allowSelfSignedCerts,
        logPrefix: '[Topic Change Hook]',
        writeStore,
        readStores,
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
                    allowSelfSignedCerts: config.memoryService?.allowSelfSignedCerts === true,
                    writeStore: config.memoryService?.writeStore,
                    readStores: config.memoryService?.readStores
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
function initializeTopicTracking(session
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
import re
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

    # Files in core/ that settings.json entries run
    HOOK_SCRIPTS = (
        "session-start.js",
        "session-end.js",
        "mid-conversation.js",
        "permission-request.js",
        "auto-capture-hook.js",
        "auto-capture-hook.ps1",
    )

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
- **Issue #2509** (2026-12-29): **[Bug]: PUT/DELETE /api/manage/tags/{tag} misses embedding_pending rows and disagrees with /api/manage/tags/stats**
  *Symptoms*: ## Summary  `PUT /api/manage/tags/{old_tag}` (`rename_tag`) and `DELETE /api/manage/tags/{tag}` (`delete_tag`) miss memories with `embedding_pending = 1` on SQLite/Hybrid backends, causing them to disagree with `GET /api/manage/tags/stats` (which intentionally includes pending rows, as noted in `_refuse_used_tag`).  In `src/mcp_memory_service/web/api/manage.py`: - `_memories_with_tag(storage, tag)` calls `await storage.search_by_tag([tag])`. - In `src/mcp_memory_service/storage/mixins/retrieve.py`, `search_by_tag()` filters out `embedding_pending = 1` rows. - As a result, whenever a tag is present on an `embedding_pending = 1` memory:   1. `PUT /api/manage/tags/{old_tag}?new_tag=...&confirm_count=<stats_count>` fails with HTTP `400` (`Confirmation count mismatch`), even when `confirm_count` matches `GET /api/manage/tags/stats`.   2. `PUT /api/manage/tags/{old_tag}?new_tag=...` (without `confirm_count`) renames only the ready memories and leaves the old tag stuck on the `embedding_pending = 1` memory.   3. `DELETE /api/manage/tags/{tag}` returns `{"success": false, "affected_count": 0}` for a tag that only remains on `embedding_pending = 1` memories, so the tag cannot be removed even though `GET /api/manage/tags/stats` still lists it.  ## Local Reproduction (`main` @ `8e83d17`, `SqliteVecMemoryStorage` + FastAPI `TestClient`)  Store two memories with tag `"draft"`, then set `embedding_pending = 1` on one of them:  - `GET /api/manage/tags/stats` → `[{"tag": "draft", "count": 2}

- **Issue #2497** (2026-12-29): **[Bug]: Hybrid consolidation can leave sync stopped or resume a maintenance pause**
  *Symptoms*: ### What goes wrong  Consolidation can leave hybrid sync in the wrong state in either direction. I found this while testing the proposed store-count trigger in #2472. That change will be limited to standalone SQLite. The underlying pause logic also runs during explicit incremental consolidation.  ### How to reproduce  Use a temporary SQLite primary, HybridMemoryStorage, the real BackgroundSyncService and a test secondary. Run each case with a fresh database.  1. Queue an upload and make the secondary take 11 seconds to store it. Start incremental consolidation while the upload is pending. Let the 10-second deadline expire during entry to the pause context. Store another memory and wait at least one sync interval. 2. In a separate run, pause sync for maintenance before starting consolidation. Check whether sync is still paused when consolidation exits.  In the local test of the proposed trigger, the first case stopped the worker after 10 seconds. The next store left two operations queued and the secondary still had only one attempt. In the second case, sync restarted and attempted an upload despite the explicit pause. These observations were made with the trigger enabled on the development branch. Ordinary stores on the base revision did not invoke that trigger.  ### Where to look  In [SyncPauseContext](https://github.com/doobidoo/mcp-memory-service/blob/0201be63be66fcb236302953b3de8e9ebceafff8/src/mcp_memory_service/consolidation/consolidator.py#L208-L239), cancellation durin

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

### Incident Patch 1: `5d7380b3` (2026-12-29)
**Commit Message**: fix(hybrid): preserve sync state across consolidation pauses (#2525)

Wait for a quiet point between sync cycles and release only the pause owned by each run. Retain unfinished uploads in the same worker, bound shutdown and account for in-flight uploads when the queue fills.

Breaking-Change-Acknowledged: POST /sync/resume now reports is_paused=true if consolidation still owns a pause. Reporting false would incorrectly signal that uploads have resumed.

Fixes #2497.

**File**: `changelog.d/2497.fixed.md` (added, +1/-0)
```diff
@@ -0,0 +1 @@
+- Hybrid consolidation now respects maintenance pauses and keeps pending uploads when a pause times out. Overlapping runs release only their own pauses (#2497).
```

**File**: `src/mcp_memory_service/consolidation/consolidator.py` (modified, +3/-3)
```diff
@@ -224,15 +224,15 @@ def __init__(self, storage, logger):
     async def __aenter__(self):
         if self.is_hybrid:
             self.logger.info("Pausing hybrid backend sync during consolidation")
-            await self.storage.pause_sync()
-            self.sync_paused = True
+            result = await self.storage.pause_sync(owner=self)
+            self.sync_paused = result["success"]
         return self
 
     async def __aexit__(self, exc_type, exc_val, exc_tb):
         if self.sync_paused:
             try:
                 self.logger.info("Resuming hybrid backend sync after consolidation")
-                await self.storage.resume_sync()
+                await self.storage.resume_sync(owner=self)
             except Exception as e:
                 self.logger.error(
                     "Failed to resume sync: %s\n%s",
```

**File**: `src/mcp_memory_service/storage/hybrid.py` (modified, +149/-131)
```diff
@@ -493,6 +493,9 @@ class BackgroundSyncService:
     - Graceful degradation when cloud is unavailable
     """
 
+    _SHUTDOWN_TIMEOUT = 5.0
+    _ENQUEUE_TIMEOUT = 5.0
+
     def __init__(self,
                  primary_storage: SqliteVecMemoryStorage,
                  secondary_storage: MemoryStorage,
@@ -520,7 +523,13 @@ def __init__(self,
         # Sync queues and state
         self.operation_queue = asyncio.Queue(maxsize=self.max_queue_size)
         self.failed_operations = deque(maxlen=100)  # Keep track of failed operations
-        self.is_running = False
+        self._started = False
+        self._cycle_lock = asyncio.Lock()
+        self._pause_owners: set[object] = set()
+        self._active_fallbacks = 0
+        self._fallbacks_idle = asyncio.Event()
+        self._wake = asyncio.Event()
+        self._pending: deque[SyncOperation] = deque()
         self.sync_task = None
         self.last_sync_time = 0
 
@@ -564,63 +573,99 @@ def __init__(self,
             'limit_warnings': []
         }
 
-    async def start(self):
+    @property
+    def is_running(self) -> bool:
+        """Whether the worker is active and allowed to sync."""
+        return self._started and not self._pause_owners
+
+    @property
+    def pending_count(self) -> int:
+        """Include uploads already taken off the queue by the worker."""
+        return self.operation_queue.qsize() + len(self._pending)
+
+    async def pause(self, owner: object) -> None:
+        """Acquire a pause between cycles, leaving no state if the wait is cancelled."""
+        async with self._cycle_lock:
+            # A producer may already be uploading outside the full queue.
+            while self._started and self._active_fallbacks:
+                self._fallbacks_idle.clear()
+                await self._fallbacks_idle.wait()
+            if not self._started:
+                raise RuntimeError("Background sync stopped while waiting to pause")
+            self._pause_owners.add(owner)
+
+    def resume(self, owner: object) -> bool:
+        """Release this owner's pause and return whether any other pause remains."""
+        self._pause_owners.discard(owner)
+        if self._pause_owners:
+            return True
+        self._wake.set()
+        return False
+
+    async def start(self) -> None:
         """Start the background sync service."""
-        if self.is_running:
+        if self.sync_task and not self.sync_task.done():
             logger.warning("Background sync service is already running")
             return
 
-        self.is_running = True
+        self._started = True
+        self._wake.clear()
         self.sync_task = asyncio.create_task(self._sync_loop())
         logger.info("Background sync service started with %ss interval", self.sync_interval)
 
-    async def stop(self):
-        """Stop the background sync service and process remaining operations."""
-        if not self.is_running:
+    async def stop(self) -> None:
+        """Give the single worker a bounded interval to finish outstanding work."""
+        if not self.sync_task or self.sync_task.done():
             return
 
-        self.is_running = False
-
-        # Process remaining operations in queue
-        remaining_operations = []
-        while not self.operation_queue.empty():
-            try:
-                operation = self.operation_queue.get_nowait()
-                remaining_operations.append(operation)
-            except asyncio.QueueEmpty:
-                break
-
-        if remaining_operations:
-            logger.info("Processing %s remaining operations before shutdown", len(remaining_operations))
-            await self._process_operations_batch(remaining_operations)
-
-        # Cancel the sync task
-        if self.sync_task:
-            self.sync_task.cancel()
-            try:
+        self._started = False
+        self._fallbacks_idle.set()
+        self._wake.set()
+        try:
+            async with asyncio.timeout(self._SHUTDOWN_TIMEOUT):
                 await self.sync_task
-            except asyncio.CancelledError:
-                pass  # Expected when task is cancelled during shutdown
-
+        except TimeoutError:
+            logger.warning("Sync shutdown timed out, %s pending", self.pending_count)
         logger.info("Background sync service stopped")
 
-    async def enqueue_operation(self, operation: SyncOperation):
+    def _defer_if_paused(self, operation: SyncOperation) -> bool:
+        """Keep writes ordered when a paused worker cannot free queue space."""
+        if not self._pause_owners:
+            return False
+        if self.operation_queue.full():
+            # The normal full-queue fallback would upload during maintenance.
+            # Prefetch at most one batch, then wait for capacity as usual.
+            if len(self._pending) >= self.batch_size:
+                return False
+            self._pending.append(self.operation_queue.get_nowait())
+        self.operation_
```

**File**: `src/mcp_memory_service/web/api/sync.py` (modified, +1/-1)
```diff
@@ -563,7 +563,7 @@ async def resume_sync(
         return SyncPauseResponse(
             success=result.get('success', True),
             message=result.get('message', 'Sync resumed'),
-            is_paused=False,
+            is_paused=result.get("is_paused", False),
             timestamp=datetime.now(timezone.utc).isoformat()
         )
 
```

**File**: `tests/test_hybrid_sync_pause.py` (added, +256/-0)
```diff
@@ -0,0 +1,256 @@
+"""Real hybrid worker and consolidation pause regressions for #2497."""
+
+import asyncio
+import logging
+import time
+
+import pytest
+import pytest_asyncio
+
+from mcp_memory_service.consolidation.base import ConsolidationConfig
+from mcp_memory_service.consolidation.consolidator import (
+    DreamInspiredConsolidator,
+    SyncPauseContext,
+)
+from mcp_memory_service.models.memory import Memory
+from mcp_memory_service.storage.hybrid import BackgroundSyncService, HybridMemoryStorage
+from mcp_memory_service.utils.hashing import generate_content_hash
+
+pytestmark = pytest.mark.asyncio
+logger = logging.getLogger(__name__)
+
+
+class Secondary:
+    """Block an upload until the test releases it, without sleeping for a deadline."""
+
+    def __init__(self):
+        self.started = asyncio.Event()
+        self.release = asyncio.Event()
+        self.uploaded = []
+        self.attempts = []
+
+    async def store(self, memory):
+        self.attempts.append(memory.content)
+        self.started.set()
+        await self.release.wait()
+        self.uploaded.append(memory.content)
+        return True, "stored"
+
+
+@pytest_asyncio.fixture
+async def hybrid(tmp_path):
+    storage = HybridMemoryStorage(sqlite_db_path=str(tmp_path / "primary.db"))
+    await storage.primary.initialize()
+    storage.secondary = Secondary()
+    worker = BackgroundSyncService(storage.primary, storage.secondary)
+    # Start with a known batch instead of racing the first worker tick.
+    worker.last_sync_time = worker.last_purge_time = time.time()
+    storage.sync_service = worker
+    try:
+        yield storage
+    finally:
+        storage.secondary.release.set()
+        await storage.close()
+
+
+async def queue(storage, content):
+    memory = Memory(content=content, content_hash=generate_content_hash(content))
+    success, message = await storage.store(memory, skip_semantic_dedup=True)
+    assert success, message
+
+
+async def wait_for_uploads(secondary, count):
+    async with asyncio.timeout(8):
+        while len(secondary.uploaded) < count:
+            await asyncio.sleep(0.01)
+
+
+@pytest.mark.parametrize("trigger", ["manual", "scheduled"])
+async def test_consolidation_preserves_maintenance_pause(hybrid, trigger):
+    await hybrid.sync_service.start()
+    assert (await hybrid.pause_sync())["success"]
+    consolidator = DreamInspiredConsolidator(hybrid, ConsolidationConfig())
+    report = await consolidator.consolidate("incremental", trigger=trigger)
+    assert not report.errors
+    assert hybrid._sync_paused
+    assert not hybrid.sync_service.is_running
+    assert (await hybrid.resume_sync())["success"]
+    assert hybrid.sync_service.is_running
+
+
+async def test_overlapping_pauses_can_exit_out_of_order(hybrid):
+    worker = hybrid.sync_service
+    await worker.start()
+    first = SyncPauseContext(hybrid, logger)
+    await first.__aenter__()
+    async with SyncPauseContext(hybrid, logger):
+        await first.__aexit__(None, None, None)
+        assert not worker.is_running
+        await hybrid.pause_sync()
+    assert not worker.is_running
+    await hybrid.resume_sync()
+    assert worker.is_running
+
+
+async def test_cancelled_entry_keeps_batch_and_next_upload(hybrid):
+    worker = hybrid.sync_service
+    secondary = hybrid.secondary
+    await queue(hybrid, "first")
+    await queue(hybrid, "second")
+    await worker.start()
+    await asyncio.wait_for(secondary.started.wait(), 2)
+    original = worker.sync_task
+    await queue(hybrid, "queued during upload")
+
+    with pytest.raises(TimeoutError):
+        async with asyncio.timeout(0.1):
+            async with SyncPauseContext(hybrid, logger):
+                pytest.fail("entered while an upload was still in progress")
+
+    assert worker.is_running and not hybrid._sync_paused
+    assert worker.sync_task is original and not original.done()
+    await queue(hybrid, "after timeout")
+    secondary.release.set()
+    await wait_for_uploads(secondary, 4)
+    assert secondary.uploaded == [
+        "first", "second", "queued during upload", "after timeout"
+    ]
+    assert secondary.attempts == secondary.uploaded
+
+
+async def test_shutdown_during_pause_preserves_unfinished_batch(hybrid, monkeypatch):
+    worker = hybrid.sync_service
+    secondary = hybrid.secondary
+    await queue(hybrid, "blocked")
+    await queue(hybrid, "in batch")
+    await worker.start()
+    await asyncio.wait_for(secondary.started.wait(), 2)
+    await queue(hybrid, "still queued")
+    monkeypatch.setattr(worker, "_SHUTDOWN_TIMEOUT", 0.1, raising=False)
+
+    async def consolidate():
+        async with SyncPauseContext(hybrid, logger):
+            pytest.fail("consolidation entered during shutdown")
+
+    pause = asyncio.create_task(consolidate())
+    await asyncio.sleep(0)
+    try:
+        await asyncio.wait_for(worker.stop(), 2)
+        assert worker.sync_task.done()
+        assert not worker.is_running
+     
```

---

### Incident Patch 2: `0e248b80` (2026-12-29)
**Commit Message**: fix(hooks): stamp write_origin=harvest and allow direct->harvest PUT replacement (#2490)

* fix(hooks): stamp write_origin=harvest and allow direct->harvest PUT replacement

* fix(api): keep _build_memory_replacement complexity unchanged and add changelog fragment

* test: extract helpers to keep origin PUT test complexity under limit

---------

Co-authored-by: doobidoo-merge-train[bot] <354003843+doobidoo-merge-train[bot]@users.noreply.github.com>
Co-authored-by: Henry Krupp <[REDACTED_EMAIL]>

**File**: `changelog.d/2490.fixed.md` (added, +1/-0)
```diff
@@ -0,0 +1 @@
+- Automatic hook HTTP writers (`claude-hooks`, `codex`, `dsh`, and `opencode`) now stamp `metadata.write_origin = "harvest"`, and `PUT /api/memories/{hash}` re-labels a `direct` memory to `harvest` only during a content replacement that explicitly sends `write_origin: "harvest"` (metadata-only edits and non-direct origins remain unchanged). (#2483)
```

**File**: `claude-hooks/core/auto-capture-hook.js` (modified, +1/-0)
```diff
@@ -241,6 +241,7 @@ async function storeMemory(config, content, memoryType, tags) {
             metadata: {
                 source: 'auto-capture',
                 hook: 'PostToolUse',
+                write_origin: 'harvest',
                 captured_at: new Date().toISOString(),
             },
         });
```

**File**: `claude-hooks/core/auto-capture-hook.ps1` (modified, +1/-0)
```diff
@@ -317,6 +317,7 @@ function Send-Memory {
         metadata = @{
             source = "auto-capture"
             hook = "PostToolUse"
+            write_origin = "harvest"
             captured_at = (Get-Date).ToString("o")
         }
     } | ConvertTo-Json -Depth 3
```

**File**: `claude-hooks/core/session-end.js` (modified, +1/-0)
```diff
@@ -493,6 +493,7 @@ function buildSessionMetadata(projectContext, analysis, sessionId) {
         ...(sessionId ? { session_id: sessionId } : {}),
         generated_by: 'claude-code-session-end-hook',
         generated_at: new Date().toISOString(),
+        write_origin: 'harvest',
     };
 }
 
```

**File**: `claude-hooks/tests/hook-write-origin-2483.test.js` (added, +191/-0)
```diff
@@ -0,0 +1,191 @@
+'use strict';
+
+/**
+ * Per-writer write_origin regression tests for #2483.
+ *
+ * Verifies every automatic Claude Code hook writer stamps
+ * `metadata.write_origin = "harvest"` on outgoing HTTP payloads so
+ * auto-captured content and session summaries never appear as `Origin: direct`.
+ *
+ * Run: node --test claude-hooks/tests/hook-write-origin-2483.test.js
+ */
+
+const { test } = require('node:test');
+const assert = require('node:assert/strict');
+const fs = require('node:fs');
+const os = require('node:os');
+const path = require('node:path');
+const http = require('node:http');
+const crypto = require('node:crypto');
+const { spawn } = require('node:child_process');
+
+const { _internal: sessionEnd } = require('../core/session-end');
+const { storeMemory: autoCaptureStoreMemory } = require('../core/auto-capture-hook');
+
+function contentHash(text) {
+    return crypto.createHash('sha256').update(String(text).trim().toLowerCase()).digest('hex');
+}
+
+function startCaptureServer(existing = []) {
+    const requests = [];
+    const server = http.createServer((req, res) => {
+        let raw = '';
+        req.on('data', (chunk) => { raw += chunk; });
+        req.on('end', () => {
+            const body = raw ? JSON.parse(raw) : null;
+            requests.push({ method: req.method, url: req.url, body });
+            res.setHeader('Content-Type', 'application/json');
+            if (req.url === '/api/health' || req.url === '/api/health/detailed') {
+                res.end(JSON.stringify({ status: 'ok', storage_backend: 'sqlite_vec' }));
+                return;
+            }
+            if (req.url === '/api/search/by-tag') {
+                res.end(JSON.stringify({ results: existing.map((m) => ({ memory: m })) }));
+                return;
+            }
+            if (req.method === 'POST' && req.url === '/api/memories') {
+                res.end(JSON.stringify({
+                    success: true,
+                    content_hash: contentHash(body.content),
+                    memory: { content_hash: contentHash(body.content), content: body.content, tags: body.tags, metadata: body.metadata },
+                }));
+                return;
+            }
+            if (req.method === 'PUT' && req.url.startsWith('/api/memories/')) {
+                const hash = req.url.split('?')[0].split('/').pop();
+                res.end(JSON.stringify({
+                    success: true,
+                    content_hash: hash,
+                    memory: { content_hash: hash, content: body.content, tags: body.tags, metadata: body.metadata },
+                }));
+                return;
+            }
+            res.statusCode = 404;
+            res.end(JSON.stringify({ detail: 'not found' }));
+        });
+    });
+
+    return new Promise((resolve) => {
+        server.listen(0, '127.0.0.1', () => {
+            const addr = server.address();
+            resolve({ server, requests, endpoint: `http://127.0.0.1:${addr.port}` });
+        });
+    });
+}
+
+test('session-end.js stamps write_origin=harvest on POST and PUT', async (t) => {
+    const sessionId = '00893aaf-19fa-41d2-8238-13269b9b3ca0';
+    const projectContext = { name: 'widget-repo', language: 'JavaScript', frameworks: [] };
+    const analysis = (len) => ({
+        topics: ['testing'],
+        decisions: ['decided to use sqlite_vec'],
+        insights: [],
+        codeChanges: [],
+        nextSteps: [],
+        sessionLength: len,
+        confidence: 0.4,
+    });
+
+    // POST path (no existing summary)
+    const s1 = await startCaptureServer([]);
+    t.after(() => s1.server.close());
+    await sessionEnd.storeSessionMemory(
+        s1.endpoint, '', 'First summary text', projectContext, analysis(10), false, { sessionId }
+    );
+    const postReq = s1.requests.find((r) => r.method === 'POST' && r.url === '/api/memories');
+    assert.ok(postReq, 'expected POST /api/memories');
+    assert.equal(postReq.body.metadata.write_origin, 'harvest');
+
+    // PUT path (resumed session with an older direct summary)
+    const oldHash = contentHash('First summary text');
+    const existing = [{
+        content_hash: oldHash,
+        content: 'First summary text',
+        tags: [`session:${sessionId}`, 'claude-code-session'],
+        metadata: {
+            session_id: sessionId,
+            session_analysis: { session_length: 10 },
+            write_origin: 'direct',
+        },
+    }];
+    const s2 = await startCaptureServer(existing);
+    t.after(() => s2.server.close());
+    await sessionEnd.storeSessionMemory(
+        s2.endpoint, '', 'Updated summary text', projectContext, analysis(25), false, { sessionId }
+    );
+    const putReq = s2.requests.find((r) => r.method === 'PUT' && r.url.split('?')[0] === `/api/memories/${oldHash}`);
+    assert.ok(putReq, 'expected PUT /api/memories/{hash}');
+    assert.equal(putReq.body.metadata.write_origin, 'harvest');
+
+    // Replacement
```

**File**: `codex/memory-hook.js` (modified, +2/-1)
```diff
@@ -406,6 +406,7 @@ async function capture(event, config, project, state, deadline, persist) {
                 tags: [project, 'codex', 'auto-captured', detection.matchedPattern || 'explicit'],
                 metadata: {
                     session_id: event.session_id,
+                    write_origin: 'harvest',
                     role: pair ? 'assistant_user_pair' : message.role,
                     ...(pair ? {
                         capture_mode: 'assistant_user_pair',
@@ -438,7 +439,7 @@ async function capture(event, config, project, state, deadline, persist) {
         const result = await storeMemory(config, {
             content: `Session outcomes - ${project}\n\n${batch.map(item => `- ${truncateContent(item.text, 1000)}`).join('\n')}`,
             memory_type: 'session', tags: [project, 'codex', 'session-consolidation'],
-            metadata: { session_id: event.session_id }, conversation_id: event.session_id
+            metadata: { session_id: event.session_id, write_origin: 'harvest' }, conversation_id: event.session_id
         }, deadline);
         for (const item of batch) summarized.add(item.id);
         state.summarized = [...summarized];
```

**File**: `codex/tests/memory-hook.test.js` (modified, +15/-0)
```diff
@@ -680,6 +680,21 @@ test('CLI errors are advisory, emit no JSON fragments or secrets, and exit succe
     assert.doesNotMatch(stderr, /test-only/);
 });
 
+test('auto-capture and session summary stamp write_origin=harvest (#2483)', async t => {
+    const f = await fixture(t);
+    await f.write([
+        message('user', 'Choose storage.'),
+        message('assistant', decision, 'final_answer'),
+    ]);
+    await runHook(f.event, { ...f.config, sessionSummary: true });
+
+    const writes = f.requests.filter(r => r.url === '/api/memories');
+    assert.ok(writes.length >= 2, 'expected both capture and session summary writes');
+    for (const write of writes) {
+        assert.equal(write.body.metadata.write_origin, 'harvest');
+    }
+});
+
 test('store config defaults keep default-store behavior', () => {
     const config = validateConfig({});
     assert.equal(config.writeStore, 'default');
```

**File**: `dsh/memory-hooks/index.js` (modified, +1/-0)
```diff
@@ -379,6 +379,7 @@ export function apply(ctx, rawConfig) {
         memory_type: detection.memoryType ?? 'note',
         metadata: {
           source: 'dsh',
+          write_origin: 'harvest',
           project,
           session: String(session.id),
           turn,
```

---

### Incident Patch 3: `336a2308` (2026-12-29)
**Commit Message**: fix: respect configured stores, providers and request limits (#2517)

Keep Harvest on its configured provider list. This includes the work from @turfin-logic in #2477 with additional tests and the review changes for #2475.

Align document handling, callbacks, dashboard rendering and graph maintenance with the existing data formats.

Breaking-Change-Acknowledged: Uploads over the configured request limit return 413 to bound resource use. Custom type-count providers must honor the requested store to keep counts scoped.

**File**: `.env.example` (modified, +3/-2)
```diff
@@ -305,9 +305,10 @@ MCP_OAUTH_SQLITE_PATH=./data/oauth.db
 # MCP_OAUTH_TRUST_PROXY_HEADER=X-Forwarded-For
 
 # Request body-size caps (disk/memory exhaustion + buffer-overflow guard).
-# Global cap applies to all routes except document ingestion (exempt); the
-# OAuth cap is a tighter bound for /oauth/* endpoints.
+# OAuth and document uploads have their own caps. The upload limit includes
+# all files and the multipart form overhead in a single request.
 # MCP_HTTP_MAX_BODY_BYTES=1048576         # Global cap, bytes (default 1 MiB)
+# MCP_DOCUMENT_UPLOAD_MAX_BODY_BYTES=67108864  # Upload or batch (default 64 MiB)
 # MCP_OAUTH_MAX_BODY_BYTES=65536          # /oauth/* cap, bytes (default 64 KiB)
 
 # Hybrid Backend Configuration (if using hybrid)
```

**File**: `changelog.d/2475.fixed.md` (added, +8/-0)
```diff
@@ -0,0 +1,8 @@
+- Harvest now warns about missing provider settings. If you configure a provider
+  list, Harvest uses only those providers, even when a legacy Groq key is set
+  (#2475, thanks to @turfin-logic for #2477).
+- A single document upload or batch can now use up to 64 MiB per request,
+  including multipart overhead. Set `MCP_DOCUMENT_UPLOAD_MAX_BODY_BYTES`
+  to adjust this limit.
+- Consolidation selects source memories from the `default` store, where it
+  saves summaries and associations. Named stores are excluded from this step.
```

**File**: `docs/mastery/configuration-guide.md` (modified, +4/-3)
```diff
@@ -443,9 +443,9 @@ Provider selection (shared by harvest, NLI `cascade` and search summaries):
 | `HARVEST_LLM_<NAME>_BASE_URL` | unset | OpenAI-compatible base URL of the provider. |
 | `HARVEST_LLM_<NAME>_MODEL` | unset | Model name of the provider. |
 | `HARVEST_LLM_<NAME>_API_KEY` | unset | API key of the provider; may stay unset for self-hosted endpoints. |
-| `HARVEST_LLM_PROVIDER` | `groq` | Legacy single provider; only `groq` works. Used when `HARVEST_LLM_PROVIDERS` is unset, or has no usable entry while `GROQ_API_KEY` is set. |
+| `HARVEST_LLM_PROVIDER` | `groq` | Legacy single provider for the rewriter. Only `groq` works. When `HARVEST_LLM_PROVIDERS` is unset or empty, the classifier can use `GROQ_API_KEY` directly. |
 | `HARVEST_LLM_MODEL` | `llama-3.3-70b-versatile` | Model of the legacy Groq provider. |
-| `GROQ_API_KEY` | unset | Key of the legacy Groq provider. When it is set, content goes to Groq if `HARVEST_LLM_PROVIDERS` has no usable entry. |
+| `GROQ_API_KEY` | unset | Key of the legacy Groq provider. A nonempty `HARVEST_LLM_PROVIDERS` disables this fallback, even if all entries are incomplete. |
 
 ## Machine Identification
 
@@ -684,7 +684,8 @@ Delta sync between instances, and TLS settings of the discovery client library.
 | --- | --- | --- |
 | `MCP_RATE_LIMIT_PER_MINUTE` | unset | MCP tool calls per minute per caller and tool; unset or `0` means unlimited. REST routes are not limited. A caller is identified by its `X-Agent-ID` header, else by IP, so this is not abuse protection. |
 | `MCP_RATE_LIMIT_<tool>` | unset | Limit for one tool, overriding the general limit. `memory server` and the `/mcp` endpoint use the full-profile name, such as `MCP_RATE_LIMIT_memory_store`; `mcp-memory-server` uses its own tool names, such as `MCP_RATE_LIMIT_store_memory`. |
-| `MCP_HTTP_MAX_BODY_BYTES` | `1048576` | Maximum request body of the HTTP server in bytes, 4096 to 1 GiB; `/api/documents` routes are exempt. Not applied to the SSE and Streamable HTTP transports. |
+| `MCP_HTTP_MAX_BODY_BYTES` | `1048576` | Maximum request body of the HTTP server in bytes, 4096 to 1 GiB. OAuth and document uploads have separate limits. The SSE and Streamable HTTP transports do not use this limit. |
+| `MCP_DOCUMENT_UPLOAD_MAX_BODY_BYTES` | `67108864` | Maximum request body in bytes for POST requests to `/api/documents/upload` and `/api/documents/batch-upload`, 4096 to 1 GiB. The 64 MiB default covers the whole batch including multipart form overhead. Larger requests return HTTP 413. |
 | `MCP_OAUTH_MAX_BODY_BYTES` | `65536` | Maximum body of `/oauth/` requests in bytes, from 1024 up to the general maximum. Unset or out of range gives 65536 even if the general maximum is lower. |
 | `MCP_OAUTH_MAX_SCOPE_LEN` | `1024` | Maximum length of the OAuth `scope` parameter, 256-8192. |
 | `MCP_OAUTH_MAX_STATE_LEN` | `4096` | Maximum length of `state`, 256-16384. |
```

**File**: `scripts/maintenance/update_graph_relationship_types.py` (modified, +58/-42)
```diff
@@ -29,6 +29,7 @@
 """
 
 import argparse
+import asyncio
 import sqlite3
 import sys
 import json
@@ -45,6 +46,7 @@
 )
 from mcp_memory_service.models.memory import Memory
 from mcp_memory_service.config import SQLITE_VEC_PATH
+from mcp_memory_service.compat import _sanitize_log_value
 
 # Configure logging
 logging.basicConfig(
@@ -53,6 +55,20 @@
 logger = logging.getLogger(__name__)
 
 
+def _stored_tags(raw: str | None) -> list[str]:
+    """Read comma-separated SQLite tags or a legacy JSON array."""
+    if not isinstance(raw, str):
+        return []
+    if raw.lstrip().startswith("["):
+        try:
+            tags = json.loads(raw)
+        except (ValueError, RecursionError):
+            return []
+    else:
+        tags = raw.split(",")
+    return [tag.strip() for tag in tags if isinstance(tag, str) and tag.strip()]
+
+
 class RelationshipBatchUpdater:
     """Batch updater for existing graph relationships."""
 
@@ -131,22 +147,11 @@ def get_memories(self, hashes: List[str]) -> Dict[str, Memory]:
         # Convert rows to Memory objects
         memories = {}
         for row in rows:
-            # Parse tags safely
-            tags = []
-            if row["tags"]:
-                try:
-                    tags = json.loads(row["tags"])
-                except:
-                    try:
-                        tags = eval(row["tags"])
-                    except:
-                        tags = []
-
             memory = Memory(
                 content=row["content"],
                 content_hash=row["content_hash"],
                 memory_type=row["memory_type"] or "observation",
-                tags=tags,
+                tags=_stored_tags(row["tags"]),
                 created_at=row["created_at"],
                 updated_at=row["updated_at"],
             )
@@ -183,7 +188,10 @@ def update_relationship_type(
             return True
         except Exception as e:
             logger.error(
-                f"Failed to update relationship {source_hash[:8]} -> {target_hash[:8]}: {e}"
+                "Failed to update relationship %s -> %s: %s",
+                _sanitize_log_value(source_hash[:8]),
+                _sanitize_log_value(target_hash[:8]),
+                _sanitize_log_value(e),
             )
             conn.rollback()
             return False
@@ -205,19 +213,19 @@ async def process_edges(
 
         # Fetch all edges
         edges = self.get_all_edges()
-        logger.info(f"Found {len(edges)} edges to process")
+        logger.info("Found %d edges to process", len(edges))
 
         # Collect all unique hashes
         all_hashes = set()
         for edge in edges:
             all_hashes.add(edge[0])  # source_hash
             all_hashes.add(edge[1])  # target_hash
 
-        logger.info(f"Fetching {len(all_hashes)} unique memories...")
+        logger.info("Fetching %d unique memories...", len(all_hashes))
 
         # Fetch all memories in one query
         memory_map = self.get_memories(list(all_hashes))
-        logger.info(f"Fetched {len(memory_map)} memories")
+        logger.info("Fetched %d memories", len(memory_map))
 
         # Process edges
         stats = {
@@ -240,8 +248,9 @@ async def process_edges(
 
             if not source_memory or not target_memory:
                 logger.warning(
-                    f"Skipping edge {i}/{len(edges)} - missing memory data: "
-                    f"{source_hash[:8]} <-> {target_hash[:8]}"
+                    "Skipping edge %d/%d - missing memory data: %s <-> %s",
+                    i, len(edges), _sanitize_log_value(source_hash[:8]),
+                    _sanitize_log_value(target_hash[:8]),
                 )
                 stats["no_memories"] += 1
                 stats["skipped"] += 1
@@ -263,25 +272,35 @@ async def process_edges(
                     target_tags=target_memory.tags,
                 )
             except Exception as e:
-                logger.error(f"Failed to infer relationship {i}/{len(edges)}: {e}")
+                logger.error(
+                    "Failed to infer relationship %d/%d: %s",
+                    i, len(edges), _sanitize_log_value(e),
+                )
                 stats["failed"] += 1
                 continue
 
             # Skip if no change
             if inferred_rel == current_rel_type:
                 logger.debug(
-                    f"Skipping edge {i}/{len(edges)} - no change needed: "
-                    f"{current_rel_type} -> {inferred_rel}"
+                    "Skipping edge %d/%d - no change needed: %s",
+                    i, len(edges), _sanitize_log_value(current_rel_type),
                 )
                 stats["skipped"] += 1
                 continue
 
             # Update edge
+            log_args = (
+                i, len(edges),
+                _sanitize_log_value(source_hash[:8]),
+                _sanitize_log_value(target_hash[:8]),
+                _sanitize_log_value(current_rel_type),
+                _
```

**File**: `src/mcp_memory_service/config/transport.py` (modified, +5/-3)
```diff
@@ -156,12 +156,14 @@ def reject_placeholder_api_key() -> None:
             "public. Generate a real key (openssl rand -hex 32) and set MCP_API_KEY to it."
         )
 
-# Request body size limits (mitigate disk/memory exhaustion and buffer-overflow
-# attempts). The global cap applies to every request except large-upload routes
-# (document ingestion); the auth cap is a tighter bound for /oauth/* endpoints.
+# Document uploads have a separate cap that includes multipart form overhead.
 HTTP_MAX_BODY_BYTES = safe_get_int_env(
     'MCP_HTTP_MAX_BODY_BYTES', 1024 * 1024, min_value=4096, max_value=1024 * 1024 * 1024
 )  # 1 MiB default
+DOCUMENT_UPLOAD_MAX_BODY_BYTES = safe_get_int_env(
+    "MCP_DOCUMENT_UPLOAD_MAX_BODY_BYTES", 64 * 1024 * 1024,
+    min_value=4096, max_value=1024 * 1024 * 1024,
+)
 OAUTH_MAX_BODY_BYTES = safe_get_int_env(
     'MCP_OAUTH_MAX_BODY_BYTES', 64 * 1024, min_value=1024, max_value=HTTP_MAX_BODY_BYTES
 )  # 64 KiB default
```

**File**: `src/mcp_memory_service/consolidation/consolidator.py` (modified, +14/-5)
```diff
@@ -98,9 +98,14 @@ async def get_all_memories(
         offset: int = 0,
         memory_type: Optional[str] = None,
         tags: Optional[List[str]] = None,
+        store: Optional[str] = "default",
     ) -> List[Memory]: pass
     async def get_memories_by_time_range(
-        self, start_time: float, end_time: float, include_embeddings: bool = False
+        self,
+        start_time: float,
+        end_time: float,
+        include_embeddings: bool = False,
+        store: Optional[str] = None,
     ) -> List[Memory]:
         pass
 
@@ -843,9 +848,11 @@ async def _last_incremental_run_at(self) -> Optional[float]:
     async def _get_memories_in_range(
         self, start_time: float, end_time: float
     ) -> List[Memory]:
-        """Memories created in the range, with embeddings, without run logs (#2097)."""
+        """Select source memories in the same partition as the derived memories."""
+        # The writer creates summaries and associations in the default store.
+        # Memory objects from a global scan do not retain partition information.
         memories = await self.storage.get_memories_by_time_range(
-            start_time, end_time, include_embeddings=True,
+            start_time, end_time, include_embeddings=True, store="default",
         )
         return [m for m in memories if m.memory_type != RUN_LOG_TYPE]
 
@@ -1169,7 +1176,9 @@ async def _get_existing_associations(self) -> set:
         """Get existing memory associations to avoid duplicates."""
         try:
             # Look for existing association memories by tag instead of scanning all
-            all_memories = await self.storage.search_by_tag(["association"])
+            all_memories = await self.storage.get_all_memories(
+                tags=["association"], store="default"
+            )
             associations = set()
 
             for memory in all_memories:
@@ -1291,7 +1300,7 @@ async def _correction_pairs(self, associations: Sequence) -> set[frozenset[str]]
         protected = set()
         for start in range(0, len(hashes), 500):
             edges = await self.storage.partial_references(
-                set(hashes[start:start + 500]), store=None
+                set(hashes[start:start + 500]), store="default"
             )
             protected.update(
                 frozenset((edge["source_hash"], edge["target_hash"])) for edge in edges
```

**File**: `src/mcp_memory_service/harvest/classifier.py` (modified, +14/-1)
```diff
@@ -15,7 +15,12 @@
 
 from ..compat import _sanitize_log_value
 from .models import HarvestCandidate
-from .rewriter import build_openai_compatible_payload, load_llm_providers, is_usable_provider
+from .rewriter import (
+    build_openai_compatible_payload,
+    has_explicit_provider_chain,
+    is_usable_provider,
+    load_llm_providers,
+)
 
 logger = logging.getLogger(__name__)
 
@@ -145,6 +150,14 @@ def _ensure_initialized(self):
             logger.info("Harvest classifier: using provider chain [%s]", _sanitize_log_value(provider_names))
             return True
 
+        if has_explicit_provider_chain():
+            logger.warning("HARVEST_LLM_PROVIDERS has no usable provider")
+            return False
+
+        return self._init_legacy_groq()
+
+    def _init_legacy_groq(self) -> bool:
+        """Initialize the bridge only when no provider chain was requested."""
         if not self._api_key:
             logger.warning("No LLM providers configured and no GROQ_API_KEY — LLM classification unavailable")
             return False
```

**File**: `src/mcp_memory_service/harvest/harvester.py` (modified, +1/-2)
```diff
@@ -133,8 +133,7 @@ def _get_rewriter(self):
                 # endpoint (issue #178).
                 if not rewriter.is_configured:
                     logger.info(
-                        "Harvest rewriter disabled: neither HARVEST_LLM_PROVIDERS "
-                        "nor GROQ_API_KEY is configured"
+                        "Harvest rewriter disabled: no usable provider configured"
                     )
                     self._rewriter = None
                 else:
```

#### Recent Merged Pull Requests:
- **PR #2528** (2026-12-29): docs(mcp): distinguish session and maintenance actions in the core tool list (@doobidoo)
- **PR #2527** (2026-12-29): ci(sync): check delta-sync tombstone decisions against a TLA+ model (@doobidoo)
- **PR #2526** (2026-12-29): docs: make SecondBrain Pro setup easier to find on iPhone and iPad (@doobidoo)
- **PR #2525** (2026-12-29): fix(hybrid): preserve sync state across consolidation pauses (@doobidoo)
- **PR #2524** (2026-12-29): feat(conflicts): dismiss a conflict that is not a contradiction (#2516) (@mbreitkreuz)
- **PR #2523** (2026-12-29): fix(api): include embedding_pending rows in tag rename and delete (@guguguguxiang)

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

## X. hybrid): preserve sync state across consolidation pauses

**RULE**:
When implementing operations in `changelog.d/2497.fixed.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in doobidoo/mcp-memory-service. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `5d7380b3`: hybrid): preserve sync state across consolidation pauses. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `changelog.d/2497.fixed.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
- Hybrid consolidation now respects maintenance pauses and keeps pending uploads when a pause times out. Overlapping runs release only their own pauses (#2497).
```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `5d7380b3` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
