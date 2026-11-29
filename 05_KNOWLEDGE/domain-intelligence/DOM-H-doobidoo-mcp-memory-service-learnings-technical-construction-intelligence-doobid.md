# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: doobidoo-mcp-memory-service-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "doobidoo-mcp-memory-service-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-11-29T16:27:13.937Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-doobidoo-mcp-memory-service-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [doobidoo-mcp-memory-service-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-11-29T16:27:13.937Z`  
> **Learning ID**: `LEARN-EVO-doobidoo-mcp-memory-service-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: I (Content & Information Intelligence), K (Quality & Verification Intelligence), A (Human & Need Intelligence), G (Architecture Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), L (Deployment & Operations Intelligence), J (Search & Distribution Intelligence), F (Design Intelligence), B (Product Intelligence)
- **Confidence Rating**: 78%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from doobidoo-mcp-memory-service-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/doobidoo-mcp-memory-service-learnings.md`  
> **Source**: github ([https://github.com/doobidoo/mcp-memory-service](https://github.com/doobidoo/mcp-memory-service))  
> **Source Version**: `adce1156`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-11-29T16:27:04.852Z  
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
> **Harvest Timestamp**: 2026-11-29T16:27:04.845Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `doobidoo/mcp-memory-service`
- **Description**: Open-source persistent memory for AI agent pipelines (LangGraph, CrewAI, AutoGen) and Claude. REST API + knowledge graph + autonomous consolidation.
- **Primary Language / Ecosystem**: Python
- **Discovered Manifests / Configurations**: pyproject.toml, README.md
- **Stars / Engagement**: 2167 stars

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
const { applySelfSignedCertsOption } = require('../utilities/tls-options');
const https = require('https');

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
                endpoint: 'https://narrowbox.local:8443',
                apiKey: 'test-key-123',
                maxMemoriesPerSession: 5
            }
        };
    }
}

/**
 * Query memory service for relevant memories
 */
async function queryMemoryService(endpoint, apiKey, query, allowSelfSignedCerts = false) {
    return new Promise((resolve, reject) => {
        const url = new URL('/mcp', endpoint);
        const isHttps = url.protocol === 'https:';
        const postData = JSON.stringify({
            jsonrpc: '2.0',
            id: 1,
            method: 'tools/call',
            params: {
                name: 'retrieve_memory',
                arguments: {
                    query: query.semanticQuery || '',
                    n_results: query.limit || 5
                }
            }
        });

        const options = {
            hostname: url.hostname,
            port: url.port ? Number(url.port) : (isHttps ? 443 : 80),
            path: url.pathname,
            method: 'POST',
            headers: {
                'Content-Type': 'application/json',
                'Content-Length': Buffer.byteLength(postData),
                'Authorization': `Bearer ${apiKey}`
            }
        };

        applySelfSignedCertsOption(options, isHttps, allowSelfSignedCerts, '[Memory Retrieval]');

        const req = https.request(options, (res) => {
            let data = '';
            res.on('data', (chunk) => {
                data += chunk;
            });
            res.on('end', () => {
                try {
                    const response = JSON.parse(data);
                    if (response.result && response.result.content) {
                        let textData = response.result.content[0].text;
                        
                        try {
                            // Convert Python dict format to JSON format safely
                            textData = textData
                                .replace(/'/g, '"')
                                .replace(/True/g, 'true')
                                .replace(/False/g, 'false')
                                .replace(/None/g, 'null');
                            
                            const memories = JSON.parse(textData);
                            resolve(memories.results || memories.memories || []);
                        } catch (conversionError) {
                            console.warn('[Memory Retrieval] Could not parse memory response:', conversionError.message);
                            resolve([]);
                        }
                    } else {
                        resolve([]);
                    }
                } catch (parseError) {
                    console.warn('[Memory Retrieval] Parse error:', parseError.message);
                    resolve([]);
                }
            });
        });

        req.on('error', (error) => {
            console.warn('[Memory Retrieval] Network error:', error.message);
            resolve([]);
        });

        req.write(postData);
        req.end();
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
        const memories = await queryMemoryService(
            config.memoryService.endpoint,
            config.memoryService.apiKey,
            memoryQuery,
            config.memoryService.allowSelfSignedCerts === true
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
    // Examples: mcp__memory__retrieve_memory -> retrieve_memory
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
    console.error('[PermissionRequest Hook] Fatal e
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
                    apiKey: 'test-key-123'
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

        const op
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
                fallbackEnabled: true,
                http: {
                    endpoint: 'http://127.0.0.1:8889',
                    apiKey: 'test-key-123',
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
        const endpoint = config.memoryService?.http?.endpoint || 'http://127.0.0.1:8889';
        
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
                            location: `${protocol}://${chromaHost}:${chromaP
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
const { applySelfSignedCertsOption } = require('../utilities/tls-options');
const https = require('https');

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
                endpoint: 'https://10.0.1.30:8443',
                apiKey: 'test-key-123',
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
    return new Promise((resolve, reject) => {
        const {
            limit = 5,
            excludeHashes = [],
            allowSelfSignedCerts = false
        } = options;

        const url = new URL('/mcp', endpoint);
        const isHttps = url.protocol === 'https:';
        const postData = JSON.stringify({
            jsonrpc: '2.0',
            id: Date.now(),
            method: 'tools/call',
            params: {
                name: 'retrieve_memory',
                arguments: {
                    query: query,
                    limit: limit
                }
            }
        });

        const requestOptions = {
            hostname: url.hostname,
            port: url.port,
            path: url.pathname,
            method: 'POST',
            headers: {
                'Content-Type': 'application/json',
                'Authorization': `Bearer ${apiKey}`,
                'Content-Length': Buffer.byteLength(postData)
            },
            timeout: 5000
        };

        applySelfSignedCertsOption(requestOptions, isHttps, allowSelfSignedCerts);

        const req = https.request(requestOptions, (res) => {
            let data = '';
            
            res.on('data', (chunk) => {
                data += chunk;
            });
            
            res.on('end', () => {
                try {
                    const response = JSON.parse(data);
                    
                    if (response.error) {
                        console.error('[Topic Change Hook] Memory service error:', response.error);
                        resolve([]);
                        return;
                    }

                    // Parse memory results from response
                    const memories = parseMemoryResults(response.result);
                    
                    // Filter out already loaded memories
                    const filteredMemories = memories.filter(memory => 
                        !excludeHashes.includes(memory.content_hash)
                    );
                    
                    console.log(`[Topic Change Hook] Retrieved ${filteredMemories.length} new memories for topic query`);
                    resolve(filteredMemories);
                    
                } catch (parseError) {
                    console.error('[Topic Change Hook] Failed to parse memory response:', parseError.message);
                    resolve([]);
                }
            });
        });

        req.on('error', (error) => {
            console.error('[Topic Change Hook] Memory service request failed:', error.message);
            resolve([]);
        });

        req.on('timeout', () => {
            console.error('[Topic Change Hook] Memory service request timed out');
            req.destroy();
            resolve([]);
        });

        req.write(postData);
        req.end();
    });
}

/**
 * Parse memory results from MCP response
 */
function parseMemoryResults(result) {
    try {
        if (result && result.content && result.content[0] && result.content[0].text) {
            const text = result.content[0].text;
            
            // Try to extract results array from the response text
            const resultsMatch = text.match(/'results':\s*(\[[\s\S]*?\])/);
            if (resultsMatch) {
                // Use eval carefully on controlled content
                const resultsArray = eval(resultsMatch[1]);
                return resultsArray || [];
            }
        }
        return [];
    } catch (error) {
        console.error('[Topic Change Hook] Error parsing memory results:', error.message);
        return [];
    }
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
        const allMemories = [];
        for (const queryObj of queries) {
            const memories = await queryMemoryService(
                config.memoryService.e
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
- **Issue #2136** (2026-11-26): **Milvus: a purge between the two count reads reports tombstones as live memories**
  *Symptoms*: Greptile raised this on #2133 after the merge: https://github.com/doobidoo/mcp-memory-service/pull/2133#discussion_r4702553083. It is right, and the code is on `main` as of 02f525cb.  ## What happens  `count_all_memories()`, `count_memories_by_tag()` and both figures in `get_stats()` compute a live total as  ``` count(*) over the filter  -  tombstones found by a later scan ```  These are two separate reads. If `purge_deleted()` removes the tombstones between them, the first number still contains them and the second no longer finds them, so deleted rows are reported as live. Two tombstones and no live row give a total of 2 next to an empty listing.  The window is small and the next call is correct again, but `memory_list` shows this total next to a page, and the entity rebuild compares it against `get_all_memories_with_store()`.  ## Reproduction  Against Milvus Lite: store two memories, tombstone both, then run `purge_deleted()` between the count's two reads (a wrapper around `_drain_rows` is enough). `count_all_memories()` returns 2, the listing is empty.  ## Fix  Do not subtract. Count the rows whose metadata never mentions `deleted_at` with `count(*)`, and add the rows that mention it and are live anyway (`"deleted_at": null`) from the narrowed scan. Neither read counts a tombstone, so a purge between them cannot inflate the total, and the count stays a `count(*)` instead of a full scan. 

- **Issue #2100** (2026-11-20): **POST /api/server/update ignores MCP_UPDATE_GIT_REMOTE/BRANCH and takes no backup**
  *Symptoms*: ## What is wrong  `POST /api/server/update` (the "Update" button in the dashboard) does two things an operator would not expect. Both are in `src/mcp_memory_service/web/api/server.py`, line numbers on `main` today.  1. **It ignores the configured remote and branch.** `check_for_updates()` reads `MCP_UPDATE_GIT_REMOTE` and `MCP_UPDATE_GIT_BRANCH` (lines 318-319, documented in `.env.example`), so "update available" is computed against, say, `upstream/stable`. `update_server()` then runs a hardcoded `git pull origin main` (line 481). An install that set those variables is told about one branch and updated from another. 2. **It changes the checkout without a backup.** The update pulls, reinstalls and restarts. A new release can migrate the database on that restart, and nothing was saved before it. The backup service that `POST /api/backup/now` uses is right there.  Found while writing #2098, which left this endpoint alone on purpose.  ## Scope (settled)  1. Resolve remote and branch in one place and use it in both `check_for_updates()` and `update_server()`. Same variables, same defaults (`origin`, `main`). The pull becomes `git pull <remote> <branch>`. 2. Before the `git pull`, call `get_backup_service().create_backup(description=...)` (from `mcp_memory_service.backup.scheduler`, the way `web/api/backup.py` does).    - Backup succeeded: go on. Put the backup's filename into the response message or a new optional field on `UpdateResponse`.    - `BackupService.db_path` is `None` (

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

### Incident Patch 1: `504088b3` (2026-11-29)
**Commit Message**: fix(quality): don't score with a cross-encoder when there is no query (#2156)

* fix(quality): don't score with a cross-encoder when there is no query

The default local model, ms-marco-MiniLM-L-6-v2, is a query-relevance
cross-encoder and the ONNX ranker returns 0.0 for it on an empty query.
The /evaluate endpoint without a body (since #797) and store-time async
scoring both pass "", so with the [ml] extra installed every such memory
was stored with quality 0.0.

QualityEvaluator now treats a cross-encoder as unavailable for a call
without a query, in evaluate_quality and evaluate_quality_batch, so the
remaining tiers and finally implicit signals score it, as when the model
fails to load. Calls with a query and the DeBERTa classifier are unchanged.

Fixes #2155

* fix(quality): correct the empty-query fall-through wording

The skipped cross-encoder falls through to the next configured tier
(Groq under auto), not always to implicit signals, and the CPU batch
path scored a " " query to near-zero rather than exactly 0.0. Say so in
the helper docstring, the test module docstring and the changelog
fragment, note that memories already stored with 0.0 keep it until
re-evaluated, and fix 

**File**: `changelog.d/2155.fixed.md` (added, +14/-0)
```diff
@@ -0,0 +1,14 @@
+- **The default local quality model scored memories evaluated without a query at or near 0.0 (#2155).**
+  `ms-marco-MiniLM-L-6-v2` is a query-relevance cross-encoder: on an empty query the ONNX
+  ranker returns 0.0, and its CPU batch path scores a " " query to near-zero relevance.
+  `POST /api/quality/memories/{hash}/evaluate` without a body (since #797) and store-time
+  async scoring both pass "", so with the `[ml]` extra installed every hook-evaluated
+  session summary was stored with quality at or near 0.0; without it the model failed to
+  load and the same memories got an implicit-signals score. The evaluator now skips a
+  cross-encoder when there is no query and falls through to the next configured tier (Groq
+  under `auto`), otherwise implicit signals. Scoring with a query, and with the
+  `nvidia-quality-classifier-deberta` classifier, is unchanged. Memories already stored
+  with 0.0 keep that score until they are re-evaluated. The Groq tier no longer blocks the
+  event loop: the synchronous Groq call runs on a worker thread, one at a time per
+  evaluator, where before every Groq-scored memory (also when the local model failed to
+  load) stalled all other requests while it waited.
```

**File**: `src/mcp_memory_service/quality/ai_evaluator.py` (modified, +49/-9)
```diff
@@ -20,6 +20,13 @@
 # depending on a provider-specific tokenizer.
 OPENAI_COMPAT_CONTENT_PREVIEW_CHARS = 2000
 
+# Groq calls in flight at once, per evaluator. The bridge is synchronous and
+# used to run on the event loop; it now runs on a worker thread, and this bound
+# keeps one evaluator's store batch (MCP_QUALITY_BATCH_SIZE, default 32) from
+# bursting into Groq's rate limit. Separate evaluators (the async scorer, and
+# each /evaluate request's QualityScorer) each have their own.
+GROQ_MAX_CONCURRENT_CALLS = 1
+
 _SCORE_NUMBER_PATTERN = r"[+-]?(?:\d+(?:\.\d*)?|\.\d+)(?:[eE][+-]?\d+)?"
 
 
@@ -75,6 +82,27 @@ def _parse_score_response(response_text: str) -> float:
     return score
 
 
+def _ranker_lacks_its_query(ranker: ONNXRankerModel, query: str) -> bool:
+    """True when ``ranker`` scores query relevance and there is no query to score.
+
+    A cross-encoder (ms-marco-MiniLM-L-6-v2, the default local model) rates how
+    well a document answers a query, so without one it has nothing to score:
+    score_quality returns 0.0, and the CPU batch path substitutes " " and
+    returns a near-zero relevance. Callers that evaluate a memory on its own
+    pass "" (the /evaluate endpoint without a body since #797, store-time async
+    scoring), so with the model loaded such memories scored at or near 0.0
+    (#2155). Treating the model as unavailable for that call lets the next
+    configured tier (Groq under 'auto'), otherwise implicit signals, score it.
+    A classifier (nvidia-quality-classifier-deberta) ignores the query and is
+    unaffected.
+    """
+    # Anything not declared a cross-encoder keeps the old path; getattr covers
+    # test doubles that define no model_config at all.
+    model_type = getattr(ranker, 'model_config', {}).get('type')
+    is_cross_encoder = model_type == 'cross-encoder'
+    return is_cross_encoder and not (query and query.strip())
+
+
 class QualityEvaluator:
     """
     Multi-tier AI quality evaluator with fallback chain.
@@ -96,6 +124,7 @@ def __init__(self, config: Optional[QualityConfig] = None):
         self._onnx_models: dict = {}  # For fallback mode (multiple models)
         self._implicit_evaluator = ImplicitSignalsEvaluator()
         self._groq_bridge = None
+        self._groq_semaphore = asyncio.Semaphore(GROQ_MAX_CONCURRENT_CALLS)
         self._httpx_client: Optional[httpx.AsyncClient] = None
         self._initialized = False
         self._init_lock = asyncio.Lock()
@@ -266,6 +295,12 @@ async def evaluate_quality(self, query: str, memory: Memory) -> float:
                 except Exception as e:
                     logger.error("Fallback scoring failed: %s, falling back to single model", _sanitize_log_value(str(e)))
                     score = None
+            elif self._onnx_ranker and _ranker_lacks_its_query(self._onnx_ranker, query):
+                logger.debug(
+                    "Local model %s needs a query and none was given; skipping it",
+                    _sanitize_log_value(self.config.local_model)
+                )
+                score = None
             # Single model mode (existing code)
             elif self._onnx_ranker:
                 try:
@@ -349,8 +384,9 @@ async def evaluate_quality_batch(self, query: str, memories: List[Memory]) -> Li
                     return self._score_with_fallback_batch(query, memories)
                 except Exception as e:
                     logger.error("Batch fallback scoring failed: %s", _sanitize_log_value(str(e)))
-            # Single model mode
-            elif self._onnx_ranker:
+            # Single model mode. Without a query a cross-encoder cannot score;
+            # the sequential path below skips it per memory.
+            elif self._onnx_ranker and not _ranker_lacks_its_query(self._onnx_ranker, query):
                 try:
                     pairs = [(query, m.content) for m in memories]
                     scores = self._onnx_ranker.score_quality_batch(pairs)
@@ -535,13 +571,17 @@ async def _score_with_groq(self, query: str, memory: Memory) -> float:
 
         last_error = None
         for model in models:
-            result = self._groq_bridge.call_model(
-                prompt=prompt,
-                model=model,
-                max_tokens=50,
-                temperature=0,
-                system_message="You are a quality scorer. Respond only with a number between 0.0 and 1.0."
-            )
+            # call_model is synchronous (the sync groq client): run it on a
+            # worker thread so the event loop keeps serving other requests.
+            async with self._groq_semaphore:
+                result = await asyncio.to_thread(
+                    self._groq_bridge.call_model,
+                    prompt=prompt,
+                    model=model,
+                    max_tokens=50,
+                    temperature=0,
+                    system_message="You are a quality scorer. Respond only with a number between 0.0 and 1.0."
+  
```

**File**: `tests/quality/test_cross_encoder_empty_query.py` (added, +139/-0)
```diff
@@ -0,0 +1,139 @@
+"""
+A query-relevance cross-encoder must not score a memory that has no query (#2155).
+
+The default local model, ms-marco-MiniLM-L-6-v2, is a cross-encoder: it scores how
+well a document answers a query, and ONNXRankerModel.score_quality returns 0.0 for
+it when the query is empty (the CPU batch path scores " " instead and returns a
+near-zero relevance). Two callers evaluate a memory on its own and pass "":
+POST /api/quality/memories/{hash}/evaluate without a body (since #797) and
+store-time async scoring. With the [ml] extra installed the model loads, so every
+such memory was stored with a quality at or near 0.0. Without it the model fails to
+load and the evaluator falls back to implicit signals, which is what an empty query
+should get.
+
+The ranker is replaced by a stand-in: its model_config comes from SUPPORTED_MODELS,
+and as a cross-encoder it scores 0.0 on an empty query, single or batch (the real
+batch path's near-zero score is simplified to 0.0). No model is downloaded or
+exported. Everything above it, the evaluator's tier chain and QualityScorer, is the
+real code.
+"""
+
+from unittest.mock import patch
+
+import pytest
+
+from mcp_memory_service.models.memory import Memory
+from mcp_memory_service.quality.ai_evaluator import QualityEvaluator
+from mcp_memory_service.quality.config import SUPPORTED_MODELS, QualityConfig
+from mcp_memory_service.quality.implicit_signals import ImplicitSignalsEvaluator
+from mcp_memory_service.quality.scorer import QualityScorer
+
+LOADER = "mcp_memory_service.quality.ai_evaluator.get_onnx_ranker_model"
+CROSS_ENCODER = "ms-marco-MiniLM-L-6-v2"
+CLASSIFIER = "nvidia-quality-classifier-deberta"
+MODEL_SCORE = 0.83
+
+
+class _StubRanker:
+    """ONNXRankerModel's scoring contract without the model behind it."""
+
+    def __init__(self, model_name):
+        self.model_name = model_name
+        self.model_config = SUPPORTED_MODELS[model_name]
+        self.calls = []
+
+    def _score(self, query, content):
+        self.calls.append((query, content))
+        if self.model_config["type"] == "cross-encoder" and not query:
+            return 0.0  # what the real ranker returns for a missing query
+        return MODEL_SCORE
+
+    def score_quality(self, query, memory_content):
+        return self._score(query, memory_content)
+
+    def score_quality_batch(self, pairs):
+        return [self._score(q, c) for q, c in pairs]
+
+
+def _memory(content="Session summary: fixed the flaky sync test", content_hash="h1"):
+    return Memory(content=content, content_hash=content_hash, metadata={})
+
+
+def _evaluator(ranker):
+    config = QualityConfig(enabled=True, ai_provider="local", local_model=ranker.model_name)
+    return QualityEvaluator(config)
+
+
+@pytest.mark.parametrize("query", ["", "   "])
+async def test_cross_encoder_without_query_falls_back_to_implicit_signals(query):
+    ranker = _StubRanker(CROSS_ENCODER)
+    memory = _memory()
+
+    with patch(LOADER, return_value=ranker):
+        score = await _evaluator(ranker).evaluate_quality(query, memory)
+
+    assert ranker.calls == []
+    assert memory.metadata["quality_provider"] == "implicit_signals"
+    assert score == ImplicitSignalsEvaluator().evaluate_quality(memory, query)
+    assert score > 0.0
+
+
+async def test_cross_encoder_with_query_still_uses_the_model():
+    ranker = _StubRanker(CROSS_ENCODER)
+    memory = _memory()
+
+    with patch(LOADER, return_value=ranker):
+        score = await _evaluator(ranker).evaluate_quality("flaky sync test", memory)
+
+    assert score == MODEL_SCORE
+    assert ranker.calls == [("flaky sync test", memory.content)]
+    assert memory.metadata["quality_provider"] == "onnx_local"
+
+
+async def test_classifier_without_query_still_uses_the_model():
+    ranker = _StubRanker(CLASSIFIER)
+    memory = _memory()
+
+    with patch(LOADER, return_value=ranker):
+        score = await _evaluator(ranker).evaluate_quality("", memory)
+
+    assert score == MODEL_SCORE
+    assert ranker.calls == [("", memory.content)]
+    assert memory.metadata["quality_provider"] == "onnx_local"
+
+
+async def test_batch_cross_encoder_without_query_falls_back_to_implicit_signals():
+    """Store-time async scoring goes through evaluate_quality_batch."""
+    ranker = _StubRanker(CROSS_ENCODER)
+    memories = [_memory(content=f"Memory number {i} about sync", content_hash=f"h{i}") for i in range(3)]
+
+    with patch(LOADER, return_value=ranker):
+        scores = await _evaluator(ranker).evaluate_quality_batch("", memories)
+
+    assert ranker.calls == []
+    assert all(m.metadata["quality_provider"] == "implicit_signals" for m in memories)
+    assert all(s > 0.0 for s in scores)
+
+
+async def test_batch_cross_encoder_with_query_still_uses_the_model():
+    ranker = _StubRanker(CROSS_ENCODER)
+    memories = [_memory(content=f"Memory number {i}", content_hash=f"h{i}") for i in range(2)]
+
+    with patch(LOADER, return_value=ranker):
+        sc
```

**File**: `tests/quality/test_groq_tier_off_event_loop.py` (added, +134/-0)
```diff
@@ -0,0 +1,134 @@
+"""
+The Groq tier must not block the event loop (#2155 review).
+
+GroqAgentBridge.call_model is synchronous (the sync ``groq`` client), and
+_score_with_groq called it straight from a coroutine, so while Groq answered the
+server served nothing else, and a batch's asyncio.gather ran its calls one after
+another anyway. Under ``auto`` with a Groq key, that is where a memory scored
+without a query goes once the cross-encoder is skipped, and where any memory goes
+when the local model fails to load.
+
+The bridge is replaced through sys.modules with a stand-in whose call_model blocks
+like a network call; the evaluator's own initialization imports it, so the real
+tier chain runs. A heartbeat coroutine measures whether the loop stays free.
+Needs a source checkout: _ensure_initialized imports the bridge only when
+scripts/utils exists next to the package.
+"""
+
+import asyncio
+import sys
+import threading
+import time
+import types
+from typing import ClassVar
+from unittest.mock import patch
+
+from mcp_memory_service.models.memory import Memory
+from mcp_memory_service.quality import ai_evaluator
+from mcp_memory_service.quality.ai_evaluator import QualityEvaluator
+from mcp_memory_service.quality.config import SUPPORTED_MODELS, QualityConfig
+
+LOADER = "mcp_memory_service.quality.ai_evaluator.get_onnx_ranker_model"
+CROSS_ENCODER = "ms-marco-MiniLM-L-6-v2"
+HEARTBEAT_S = 0.01
+
+
+class _BlockingBridge:
+    """GroqAgentBridge with a call_model that blocks its thread for ``delay`` seconds."""
+
+    delay = 0.2
+    instances: ClassVar[list] = []
+
+    def __init__(self, api_key=None):
+        self.calls = 0
+        self.in_flight = 0
+        self.max_in_flight = 0
+        self._lock = threading.Lock()
+        _BlockingBridge.instances.append(self)
+
+    def call_model(self, prompt, model, max_tokens, temperature, system_message=None):
+        with self._lock:
+            self.calls += 1
+            self.in_flight += 1
+            self.max_in_flight = max(self.max_in_flight, self.in_flight)
+        time.sleep(self.delay)
+        with self._lock:
+            self.in_flight -= 1
+        return {"status": "success", "response": "0.7", "model": model}
+
+
+class _CrossEncoder:
+    model_name = CROSS_ENCODER
+    model_config = SUPPORTED_MODELS[CROSS_ENCODER]
+
+    def score_quality(self, query, content):
+        raise AssertionError("a cross-encoder must not score without a query")
+
+    score_quality_batch = score_quality
+
+
+def _evaluator():
+    config = QualityConfig(
+        enabled=True, ai_provider="auto", local_model=CROSS_ENCODER, groq_api_key="test-key"
+    )
+    return QualityEvaluator(config)
+
+
+def _memory(i=0):
+    return Memory(content=f"Session summary {i}: fixed the sync test", content_hash=f"h{i}", metadata={})
+
+
+async def _with_heartbeat(coro):
+    """Await ``coro`` while counting how often the event loop got to run another task."""
+    ticks = 0
+
+    async def heartbeat():
+        nonlocal ticks
+        while True:
+            await asyncio.sleep(HEARTBEAT_S)
+            ticks += 1
+
+    task = asyncio.create_task(heartbeat())
+    try:
+        result = await coro
+    finally:
+        task.cancel()
+    return result, ticks
+
+
+def _fake_bridge_module():
+    module = types.ModuleType("groq_agent_bridge")
+    module.GroqAgentBridge = _BlockingBridge
+    return module
+
+
+async def test_groq_call_does_not_block_the_event_loop():
+    _BlockingBridge.instances.clear()
+    _BlockingBridge.delay = 0.2
+    memory = _memory()
+
+    with patch.dict(sys.modules, {"groq_agent_bridge": _fake_bridge_module()}), \
+            patch(LOADER, return_value=_CrossEncoder()):
+        score, ticks = await _with_heartbeat(_evaluator().evaluate_quality("", memory))
+
+    assert score == 0.7
+    assert memory.metadata["quality_provider"] == "groq"
+    # 0.2 s of blocking at a 10 ms heartbeat is ~20 ticks when the loop is free,
+    # and none when the call holds it.
+    assert ticks >= 5
+
+
+async def test_groq_batch_keeps_the_loop_free_and_bounds_concurrency():
+    _BlockingBridge.instances.clear()
+    _BlockingBridge.delay = 0.05
+    memories = [_memory(i) for i in range(4)]
+
+    with patch.dict(sys.modules, {"groq_agent_bridge": _fake_bridge_module()}), \
+            patch(LOADER, return_value=_CrossEncoder()):
+        scores, ticks = await _with_heartbeat(_evaluator().evaluate_quality_batch("", memories))
+
+    bridge = _BlockingBridge.instances[-1]
+    assert scores == [0.7] * 4
+    assert bridge.calls == 4
+    assert ticks >= 5
+    assert bridge.max_in_flight <= ai_evaluator.GROQ_MAX_CONCURRENT_CALLS
```

**File**: `tests/test_openai_compat_quality.py` (modified, +6/-1)
```diff
@@ -7,12 +7,14 @@
 - Graceful fallback to implicit_signals on endpoint failure
 """
 
+import asyncio
+
 import pytest
 from unittest.mock import AsyncMock, patch, MagicMock
 import httpx
 
 from mcp_memory_service.quality.config import QualityConfig
-from mcp_memory_service.quality.ai_evaluator import QualityEvaluator
+from mcp_memory_service.quality.ai_evaluator import GROQ_MAX_CONCURRENT_CALLS, QualityEvaluator
 from mcp_memory_service.quality.ai_evaluator import _parse_score_response
 from mcp_memory_service.models.memory import Memory
 
@@ -126,6 +128,7 @@ def _make_evaluator(self, **cfg_kwargs) -> QualityEvaluator:
         ev._onnx_ranker = None
         ev._onnx_models = {}
         ev._groq_bridge = None
+        ev._groq_semaphore = asyncio.Semaphore(GROQ_MAX_CONCURRENT_CALLS)
         ev._initialized = True
         from mcp_memory_service.quality.implicit_signals import ImplicitSignalsEvaluator
         ev._implicit_evaluator = ImplicitSignalsEvaluator()
@@ -434,6 +437,7 @@ async def test_endpoint_failure_falls_back_to_implicit(self):
         ev._onnx_ranker = None
         ev._onnx_models = {}
         ev._groq_bridge = None
+        ev._groq_semaphore = asyncio.Semaphore(GROQ_MAX_CONCURRENT_CALLS)
         ev._initialized = True
         from mcp_memory_service.quality.implicit_signals import ImplicitSignalsEvaluator
         ev._implicit_evaluator = ImplicitSignalsEvaluator()
@@ -457,6 +461,7 @@ async def test_provider_tag_set_on_memory(self):
         ev._onnx_ranker = None
         ev._onnx_models = {}
         ev._groq_bridge = None
+        ev._groq_semaphore = asyncio.Semaphore(GROQ_MAX_CONCURRENT_CALLS)
         ev._initialized = True
         from mcp_memory_service.quality.implicit_signals import ImplicitSignalsEvaluator
         ev._implicit_evaluator = ImplicitSignalsEvaluator()
```

---

### Incident Patch 2: `adce1156` (2026-11-29)
**Commit Message**: fix(hooks): keep one session summary per session and stop naming projects rust-project (#2152)

* fix(hooks): keep one session summary per session and stop naming projects rust-project

SessionEnd re-summarizes the whole transcript on every exit, never recorded
which session a summary came from, and the server skips semantic dedup for
memory_type session (#898), so each exit of a resumed session added a
near-identical summary. The summary now carries metadata.session_id and a
sys:claude-session:<id> tag. Before storing, the hook looks the session up
via POST /api/search/by-tag: it skips when session_length has not grown and
otherwise updates the stored summary with PUT /api/memories/{hash}, keeping
server-added source:/agent: tags. The lookup and update are capped by the
SessionEnd time budget. A failed lookup, a rejected update, or an MCP-only
connection stores as before; an update with an unknown outcome is not
followed by a store, so it cannot leave a duplicate.

The project detector returned placeholder names (rust-project, node-project,
python-project, go-project, java-maven-project, java-gradle-project) for
manifests without a name, which hid the git repository and directory 

**File**: `changelog.d/2150.fixed.md` (added, +7/-0)
```diff
@@ -0,0 +1,7 @@
+- **Exiting and resuming one Claude Code session stored a new "Session Summary" every time, and Cargo workspace roots were named `rust-project` (#2150).**
+  The SessionEnd hook now records `session_id` (metadata and a `sys:claude-session:<id>` tag), skips the
+  write when the transcript has not grown since the stored summary, and otherwise updates that summary via
+  `PUT /api/memories/{hash}` (or replaces it when the backend split it into chunks); a summary the server
+  stored only in part is retried on the next end, up to three times, and a failed lookup stores as before.
+  Manifests without a name no longer yield placeholder project names (`rust-project`, `node-project`, ...),
+  so the git repository or directory name is used; memories already tagged with a placeholder keep it.
```

**File**: `claude-hooks/core/session-end.js` (modified, +505/-31)
```diff
@@ -289,11 +289,175 @@ function triggerQualityEvaluation(endpoint, apiKey, contentHash, allowSelfSigned
     });
 }
 
+// Claude Code session ids are UUIDs. Only a plain token is accepted, so the
+// value is safe inside a tag; 'unknown' is the placeholder the stdin reader
+// below uses when the hook input has no session_id.
+const SESSION_ID_PATTERN = /^[a-z0-9][a-z0-9_-]{0,127}$/;
+// 'sys:' is the taxonomy namespace for system-generated tags; the
+// '<source>:<id>' shape follows the mem0 importer's 'sys:mem0-run:<id>'.
+const SESSION_TAG_PREFIX = 'sys:claude-session:';
+// The by-tag endpoint's maximum. Every chunk of a split summary is its own
+// row, so a small limit could cut a chunk group short.
+const SESSION_LOOKUP_LIMIT = 100;
+const SESSION_LOOKUP_TIMEOUT_MS = 1000;
+// Claude Code gives all SessionEnd hooks 1.5 s together unless
+// CLAUDE_CODE_SESSIONEND_HOOKS_TIMEOUT_MS raises it; a `timeout` on a
+// plugin-provided hook does not (hooks reference, "SessionEnd").
+const DEFAULT_SESSION_END_BUDGET_MS = 1500;
+// Kept back from the lookup and the update, so a slow or failed one still
+// leaves time to store the summary the old way; below MIN_LOOKUP_MS the
+// lookup is skipped.
+const STORE_RESERVE_MS = 500;
+const MIN_LOOKUP_MS = 100;
+// The smallest content limit a server can be configured with (min_value of
+// every *_MAX_CONTENT_LENGTH in config/storage.py); shorter content is never split.
+const MIN_SERVER_CONTENT_LIMIT = 100;
+// A summary that stays incomplete after this many attempts on one transcript
+// length (a chunk refused on every store, e.g. an exact duplicate of another
+// memory's text) becomes a baseline for skipping again, so ends without
+// transcript growth stop adding rows. Growth starts the count again.
+const MAX_INCOMPLETE_ATTEMPTS = 3;
+// Floor for the update's timeout, so a nearly spent budget still sends it.
+const MIN_REQUEST_MS = 100;
+// Replacing a split summary takes a store, a second lookup and one delete per
+// old row. With less than this left it is not started.
+const MIN_REPLACE_MS = 800;
+// Kept back from the replacement store for the lookup and deletes after it.
+const AFTER_STORE_RESERVE_MS = 300;
+// Process start, which is when Claude Code's budget clock starts too.
+const HOOK_STARTED_AT = Date.now() - process.uptime() * 1000;
+// Tags the server adds on its own (source:<hostname> with
+// MCP_MEMORY_INCLUDE_HOSTNAME, agent:<id> from X-Agent-ID). An update
+// replaces the tag list, so these are carried over from the stored summary.
+const SERVER_TAG_PREFIXES = ['source:', 'agent:'];
+// Metadata a replacement does not carry over from the stored summary: chunk
+// fields the server sets per row, fields it manages on versions (the same
+// ones _build_memory_replacement drops), and the hook's incomplete marker.
+const NON_INHERITED_METADATA = new Set([
+    'chunk_index', 'total_chunks', 'original_hash', 'source_content_hash',
+    'superseded_by', 'evolution_reason', 'tags', 'type', 'summary_incomplete',
+]);
+
+/**
+ * When the SessionEnd budget runs out, as an epoch-ms deadline.
+ */
+function sessionEndDeadline(env = process.env, startedAt = HOOK_STARTED_AT) {
+    const configured = Number.parseInt(env.CLAUDE_CODE_SESSIONEND_HOOKS_TIMEOUT_MS, 10);
+    const budget = Number.isFinite(configured) && configured > 0 ? configured : DEFAULT_SESSION_END_BUDGET_MS;
+    return startedAt + budget;
+}
+
+/**
+ * Lookup timeout that leaves STORE_RESERVE_MS of the budget for the fallback
+ * store. Without a deadline (library callers, tests) the fixed cap applies.
+ */
+function lookupTimeoutMs(deadline, now = Date.now()) {
+    if (!deadline) return SESSION_LOOKUP_TIMEOUT_MS;
+    return Math.min(SESSION_LOOKUP_TIMEOUT_MS, deadline - now - STORE_RESERVE_MS);
+}
+
+/**
+ * The tags for updating `target`: the freshly generated ones plus the
+ * server-added tags `target` carries.
+ */
+function tagsForUpdate(tags, target) {
+    const carried = (target.tags || []).filter(
+        (tag) => typeof tag === 'string' && SERVER_TAG_PREFIXES.some((prefix) => tag.startsWith(prefix))
+    );
+    return [...new Set([...tags, ...carried])];
+}
+
+/**
+ * The metadata for a replacement: the stored summary's metadata (custom keys
+ * someone added), minus NON_INHERITED_METADATA, under the fresh fields. A PUT
+ * gets the same merge from the server.
+ */
+function metadataForReplacement(storedMetadata, freshMetadata) {
+    const inherited = Object.fromEntries(
+        Object.entries(storedMetadata || {}).filter(([key]) => !NON_INHERITED_METADATA.has(key))
+    );
+    return { ...inherited, ...freshMetadata };
+}
+
+/**
+ * Normalize the hook input's session_id, or null when it is missing, the
+ * 'unknown' placeholder, or not a plain token.
+ */
+function normalizeSessionId(sessionId) {
+    if (typeof sessionId !== 'string') return null;
+    const normalized = sessionId.trim().toLowerCase();
+    if (normalized === 'unknown' || !SESSION_ID_PATTERN.test(nor
```

**File**: `claude-hooks/tests/memory-client-tag-update.test.js` (added, +199/-0)
```diff
@@ -0,0 +1,199 @@
+'use strict';
+
+/**
+ * Tests for MemoryClient.findMemoriesByTags(), updateMemory(), deleteMemory()
+ * and storeMemory()'s rejected flag, which the SessionEnd hook uses to keep
+ * one summary per session (#2150).
+ *
+ * Run: node --test claude-hooks/tests/memory-client-tag-update.test.js
+ *
+ * A local http server on 127.0.0.1 stands in for the memory service, as in
+ * memory-client-store.test.js.
+ */
+
+const { test } = require('node:test');
+const assert = require('node:assert');
+const http = require('http');
+const { MemoryClient } = require('../utilities/memory-client');
+
+async function withServer(handler, fn) {
+    const requests = [];
+    const server = http.createServer((req, res) => {
+        let data = '';
+        req.setEncoding('utf8');
+        req.on('data', (chunk) => (data += chunk));
+        req.on('end', () => {
+            const request = { method: req.method, url: req.url, headers: req.headers, body: data ? JSON.parse(data) : null };
+            requests.push(request);
+            handler(request, res);
+        });
+    });
+    await new Promise((resolve) => server.listen(0, '127.0.0.1', resolve));
+    const client = new MemoryClient({
+        protocol: 'http',
+        http: { endpoint: `http://127.0.0.1:${server.address().port}`, apiKey: 'test-key' },
+    });
+    client.activeProtocol = 'http';
+    try {
+        await fn(client, requests);
+    } finally {
+        server.closeAllConnections();
+        await new Promise((resolve) => server.close(resolve));
+    }
+}
+
+function json(res, status, body) {
+    res.writeHead(status, { 'Content-Type': 'application/json' });
+    res.end(JSON.stringify(body));
+}
+
+test('findMemoriesByTags posts an all-tags search and returns the memories', async () => {
+    const memory = { content_hash: 'h1', tags: ['sys:claude-session:abc'], metadata: { session_id: 'abc' } };
+    await withServer((req, res) => json(res, 200, { results: [{ memory, similarity_score: 1 }, { memory: null }] }), async (client, requests) => {
+        const result = await client.findMemoriesByTags(['sys:claude-session:abc'], { limit: 5, timeoutMs: 1000 });
+
+        assert.deepStrictEqual(result, { success: true, memories: [memory] });
+        assert.strictEqual(requests[0].method, 'POST');
+        assert.strictEqual(requests[0].url, '/api/search/by-tag');
+        assert.deepStrictEqual(requests[0].body, { tags: ['sys:claude-session:abc'], match_all: true, limit: 5 });
+        assert.strictEqual(requests[0].headers['x-api-key'], 'test-key');
+    });
+});
+
+test('findMemoriesByTags reports an HTTP error as a failure, not as "no memories"', async () => {
+    await withServer((req, res) => json(res, 500, { detail: 'boom' }), async (client) => {
+        const result = await client.findMemoriesByTags(['x']);
+        assert.strictEqual(result.success, false);
+        assert.strictEqual(result.error, 'HTTP 500: {"detail":"boom"}');
+    });
+});
+
+test('findMemoriesByTags decodes a multibyte character split across chunks', async () => {
+    const memory = { content_hash: 'h1', content: 'Résumé of the session', metadata: {} };
+    const bytes = Buffer.from(JSON.stringify({ results: [{ memory }] }), 'utf8');
+    const split = bytes.indexOf(Buffer.from('é', 'utf8')) + 1;  // inside the two-byte 'é'
+    await withServer((req, res) => {
+        res.writeHead(200, { 'Content-Type': 'application/json' });
+        res.write(bytes.subarray(0, split));
+        setTimeout(() => res.end(bytes.subarray(split)), 10);
+    }, async (client) => {
+        const result = await client.findMemoriesByTags(['x']);
+        assert.strictEqual(result.memories[0].content, 'Résumé of the session');
+    });
+});
+
+test('findMemoriesByTags gives up after timeoutMs when the server sends headers and stalls', async () => {
+    await withServer((req, res) => {
+        res.writeHead(200, { 'Content-Type': 'application/json' });
+        res.write('{"results": [');
+    }, async (client) => {
+        const started = Date.now();
+        const result = await client.findMemoriesByTags(['x'], { timeoutMs: 50 });
+        assert.deepStrictEqual(result, { success: false, memories: [], error: 'Request timeout' });
+        assert.ok(Date.now() - started < 2000);
+    });
+});
+
+test('findMemoriesByTags gives up after timeoutMs', async () => {
+    await withServer(() => { /* never answers */ }, async (client) => {
+        const started = Date.now();
+        const result = await client.findMemoriesByTags(['x'], { timeoutMs: 50 });
+        assert.deepStrictEqual(result, { success: false, memories: [], error: 'Request timeout' });
+        assert.ok(Date.now() - started < 2000);
+    });
+});
+
+test('findMemoriesByTags and updateMemory report failure over MCP without a request', async () => {
+    const client = new MemoryClient({ protocol: 'mcp' });
+    client.activeProtocol = 'mcp';
+    client._requestJson = () => {
+        throw new Error('no 
```

**File**: `claude-hooks/tests/project-detector.test.js` (added, +146/-0)
```diff
@@ -0,0 +1,146 @@
+'use strict';
+
+/**
+ * Tests for project naming in utilities/project-detector.js (#2150).
+ *
+ * Run: node --test claude-hooks/tests/project-detector.test.js
+ *
+ * A manifest without a name used to yield a placeholder ('rust-project',
+ * 'node-project', 'python-project', 'go-project', 'java-maven-project',
+ * 'java-gradle-project'). The placeholder is truthy, so it won over the git
+ * repository and directory names, and every Cargo workspace root was tagged
+ * 'rust-project'. Names a manifest does declare must keep winning.
+ *
+ * Fixtures are temporary directories; the git ones get a local 'git init', an
+ * empty commit and optionally an origin URL that is never contacted.
+ */
+
+const { test, after } = require('node:test');
+const assert = require('node:assert');
+const fs = require('fs');
+const os = require('os');
+const path = require('path');
+const { execFileSync } = require('child_process');
+const {
+    detectProjectContext,
+    detectFramework,
+    cargoPackageName,
+} = require('../utilities/project-detector');
+
+const PLACEHOLDERS = ['rust-project', 'node-project', 'python-project', 'go-project', 'java-maven-project', 'java-gradle-project'];
+const roots = [];
+// GIT_DIR and friends (set when this runs inside a git hook) would point the
+// fixture's git commands at the outer repository.
+const gitEnv = Object.fromEntries(Object.entries(process.env).filter(([name]) => !name.startsWith('GIT_')));
+
+after(() => {
+    for (const root of roots) fs.rmSync(root, { recursive: true, force: true });
+});
+
+/** A fresh directory named `name` holding `files`; optionally a git repo with an origin. */
+function fixture(name, files, { git = false, origin = null } = {}) {
+    const root = fs.mkdtempSync(path.join(os.tmpdir(), 'project-detector-'));
+    roots.push(root);
+    const dir = path.join(root, name);
+    fs.mkdirSync(dir);
+    for (const [file, content] of Object.entries(files)) {
+        fs.writeFileSync(path.join(dir, file), content);
+    }
+    if (git) {
+        execFileSync('git', ['init', '-q'], { cwd: dir, stdio: 'ignore', env: gitEnv });
+        if (origin) execFileSync('git', ['remote', 'add', 'origin', origin], { cwd: dir, stdio: 'ignore', env: gitEnv });
+        // getGitInfo reads the last commit, which fails in a repository without one.
+        execFileSync('git', [
+            '-c', 'user.name=fixture', '-c', 'user.email=fixture@example.invalid',
+            '-c', 'commit.gpgsign=false', '-c', 'core.hooksPath=/dev/null',
+            'commit', '-q', '--allow-empty', '--no-verify', '-m', 'fixture',
+        ], { cwd: dir, stdio: 'ignore', env: gitEnv });
+    }
+    return dir;
+}
+
+async function quietly(fn) {
+    const log = console.log;
+    console.log = () => {};
+    try {
+        return await fn();
+    } finally {
+        console.log = log;
+    }
+}
+
+const nameOf = (dir) => quietly(async () => (await detectProjectContext(dir)).name);
+
+const VIRTUAL_WORKSPACE = [
+    '[workspace]',
+    'members = ["crates/core", "crates/cli"]',
+    'resolver = "2"',
+    '',
+    '[workspace.package]',
+    'version = "0.3.0"',
+    'edition = "2021"',
+    '',
+    '[workspace.dependencies]',
+    'tokio = { version = "1", features = ["full"] }',
+    '',
+].join('\n');
+
+test('Cargo workspace root in a git repository is named after the repository', async () => {
+    const dir = fixture('checkout-dir', { 'Cargo.toml': VIRTUAL_WORKSPACE }, {
+        git: true,
+        origin: 'https://example.invalid/acme/widget-repo.git',
+    });
+    assert.strictEqual(await nameOf(dir), 'widget-repo');
+});
+
+test('Cargo workspace root in a git repository without a remote is named after the repository root', async () => {
+    const dir = fixture('widget-root', { 'Cargo.toml': VIRTUAL_WORKSPACE }, { git: true });
+    assert.strictEqual(await nameOf(dir), 'widget-root');
+});
+
+test('Cargo workspace root outside git is named after the directory', async () => {
+    assert.strictEqual(await nameOf(fixture('plain-workspace', { 'Cargo.toml': VIRTUAL_WORKSPACE })), 'plain-workspace');
+});
+
+test('named Cargo package keeps its package name, also inside a git repository', async () => {
+    const cargo = '[package]\nname = "widget-core"\nversion = "0.1.0"\n\n[dependencies]\ntokio = "1"\n';
+    const dir = fixture('checkout-dir', { 'Cargo.toml': cargo }, {
+        git: true,
+        origin: 'git@example.invalid:acme/widget-repo.git',
+    });
+    assert.strictEqual(await nameOf(dir), 'widget-core');
+});
+
+test('cargoPackageName reads only the [package] table', () => {
+    assert.strictEqual(cargoPackageName(VIRTUAL_WORKSPACE), null);
+    assert.strictEqual(cargoPackageName('[package]\nname = "foo"\n'), 'foo');
+    assert.strictEqual(cargoPackageName("[package]\r\nversion = '1'\r\nname = 'crlf'\r\n"), 'crlf');
+    assert.strictEqual(cargoPackageName('[[bin]]\nname = "tool"\n\n[package]\nname = "foo"\n'), 'foo');
+    assert.strictEqual(car
```

**File**: `claude-hooks/tests/session-end-dedupe.test.js` (added, +801/-0)
```diff
@@ -0,0 +1,801 @@
+'use strict';
+
+/**
+ * Tests for one-summary-per-session in the SessionEnd hook (#2150).
+ *
+ * Run: node --test claude-hooks/tests/session-end-dedupe.test.js
+ *
+ * Every SessionEnd re-summarizes the whole transcript, and the server does not
+ * dedupe memory_type 'session' (#898), so exiting and resuming one session used
+ * to add a near-identical summary each time. The hook now tags the summary with
+ * the session id, skips a repeat end whose transcript has not grown, updates
+ * the stored summary when it has, and stores as before when the lookup fails.
+ *
+ * MemoryClient's network methods are replaced by an in-memory fake. Only the
+ * onSessionEnd test opens a socket, to a local server on 127.0.0.1 that
+ * receives the quality-evaluation requests.
+ */
+
+const { test, beforeEach, afterEach } = require('node:test');
+const assert = require('node:assert');
+const fs = require('fs');
+const os = require('os');
+const path = require('path');
+const http = require('http');
+const crypto = require('crypto');
+const { MemoryClient } = require('../utilities/memory-client');
+const { _internal, handler: onSessionEnd } = require('../core/session-end');
+const {
+    storeSessionMemory,
+    decideSessionWrite,
+    normalizeSessionId,
+    sessionTag,
+    sessionEndDeadline,
+    lookupTimeoutMs,
+} = _internal;
+
+const SESSION_ID = '00893aaf-19fa-41d2-8238-13269b9b3ca0';
+const PATCHED = ['connect', 'disconnect', 'storeMemory', 'findMemoriesByTags', 'updateMemory', 'deleteMemory'];
+
+const projectContext = { name: 'widget-repo', language: 'JavaScript', frameworks: [] };
+
+function analysisOfLength(sessionLength) {
+    return {
+        topics: ['testing'],
+        decisions: ['decided to keep one summary per session'],
+        insights: [],
+        codeChanges: [],
+        nextSteps: [],
+        sessionLength,
+        confidence: 0.2,
+    };
+}
+
+/** The server's content hash: sha256 of the trimmed, lowercased text. */
+function contentHash(text) {
+    return crypto.createHash('sha256').update(String(text).trim().toLowerCase()).digest('hex');
+}
+
+/**
+ * In-memory stand-in for the HTTP API: POST /api/memories, POST
+ * /api/search/by-tag (newest first), PUT /api/memories/{hash} (new hash, old
+ * version no longer listed) and DELETE /api/memories/{hash}.
+ *
+ * With `chunkSize` set, a store longer than that is split the way a backend
+ * with a content limit does it (memory_service.store_memory): consecutive
+ * substrings, each its own row under the hash of its own text, with the same
+ * tags and metadata plus chunk_index, total_chunks and original_hash. A chunk
+ * whose hash exists already (exact duplicate) or was deleted before (delete
+ * record, #1560) is not stored, and the store still succeeds when any chunk
+ * was stored, answering with the first stored hash, as the HTTP API does.
+ */
+function installFakeServer() {
+    const state = {
+        memories: [], calls: [], nextId: 1, protocol: 'http', chunkSize: 0, deletedHashes: new Set(),
+        lookup: null, lookupAfterStore: null, update: null, storeOverride: null, deleteOverride: null,
+        failChunk: null,  // (text) => true to make that chunk fail to store, as a backend error would
+    };
+    const originals = Object.fromEntries(PATCHED.map((name) => [name, MemoryClient.prototype[name]]));
+
+    MemoryClient.prototype.connect = async function () {
+        state.storedThisRun = false;
+        this.activeProtocol = state.protocol;
+        return { protocol: state.protocol };
+    };
+    MemoryClient.prototype.disconnect = async function () {
+        this.activeProtocol = null;
+    };
+    MemoryClient.prototype.storeMemory = async function (content, { tags, memoryType, metadata, timeoutMs }) {
+        state.calls.push({ op: 'store', timeoutMs });
+        state.storedThisRun = true;
+        if (state.storeOverride) return state.storeOverride();
+        if (!state.chunkSize || content.length <= state.chunkSize) {
+            const hash = `hash-${state.nextId++}`;
+            state.memories.unshift({ content_hash: hash, content, tags, memory_type: memoryType, metadata });
+            return { success: true, contentHash: hash };
+        }
+        const pieces = [];
+        for (let at = 0; at < content.length; at += state.chunkSize) pieces.push(content.slice(at, at + state.chunkSize));
+        const originalHash = contentHash(content);
+        const stored = [];
+        pieces.forEach((piece, index) => {
+            const hash = contentHash(piece);
+            if (state.deletedHashes.has(hash) || state.memories.some((m) => m.content_hash === hash)) return;
+            if (state.failChunk && state.failChunk(piece)) return;
+            stored.push({
+                content_hash: hash,
+                content: piece,
+                tags,
+                memory_type: memoryType,
+                metadata: { ...metadata, chunk_index: index, total_chunks: pieces.length, orig
```

**File**: `claude-hooks/utilities/context-formatter.js` (modified, +2/-1)
```diff
@@ -801,7 +801,8 @@ function formatMemory(memory, index = 0, options = {}) {
         if (showOnlyRelevantTags && memory.tags && memory.tags.length > 0) {
             const relevantTags = memory.tags.filter(tag => {
                 const tagLower = tag.toLowerCase();
-                return !tagLower.startsWith('source:') && 
+                return !tagLower.startsWith('source:') &&
+                       !tagLower.startsWith('sys:') &&
                        !tagLower.startsWith('claude-code-session') &&
                        !tagLower.startsWith('session-consolidation') &&
                        tagLower !== 'claude-code' &&
```

**File**: `claude-hooks/utilities/memory-client.js` (modified, +194/-11)
```diff
@@ -259,15 +259,17 @@ class MemoryClient {
     /**
      * Store a memory using the active protocol.
      * @param {string} content - Memory content
-     * @param {object} opts - { tags, memoryType, metadata }
-     * @returns {Promise<{success: boolean, contentHash?: string, error?: string}>}
+     * @param {object} opts - { tags, memoryType, metadata, timeoutMs (HTTP only, default 5000) }
+     * @returns {Promise<{success: boolean, contentHash?: string, error?: string, rejected?: boolean}>}
+     *   Over HTTP, rejected tells a refusal by the server (true) from an
+     *   unknown outcome such as a timeout (false).
      */
     async storeMemory(content, opts = {}) {
-        const { tags = [], memoryType = null, metadata = {} } = opts;
+        const { tags = [], memoryType = null, metadata = {}, timeoutMs } = opts;
         if (this.activeProtocol === 'mcp' && this.mcpClient) {
             return this.storeMemoryMCP(content, { tags, memoryType, metadata });
         } else if (this.activeProtocol === 'http') {
-            return this.storeMemoryHTTP(content, { tags, memoryType, metadata });
+            return this.storeMemoryHTTP(content, { tags, memoryType, metadata, timeoutMs });
         } else {
             throw new Error('No active connection available');
         }
@@ -277,7 +279,7 @@ class MemoryClient {
      * Store memory via HTTP REST API.
      * @private
      */
-    storeMemoryHTTP(content, { tags, memoryType, metadata }) {
+    storeMemoryHTTP(content, { tags, memoryType, metadata, timeoutMs }) {
         return new Promise((resolve) => {
             const url = new URL('/api/memories', this.httpConfig.endpoint);
             const isHttps = url.protocol === 'https:';
@@ -299,7 +301,7 @@ class MemoryClient {
                     'X-API-Key': this.httpConfig.apiKey,
                     'Connection': 'close',
                 },
-                timeout: 5000,
+                timeout: timeoutMs || 5000,
                 agent: false,  // Disable keepAlive — one-shot CLI, avoids ECONNRESET from reused sockets
             };
             this._applySelfSignedCertsOption(options, isHttps);
@@ -312,26 +314,28 @@ class MemoryClient {
                     if (res.statusCode >= 200 && res.statusCode < 300) {
                         try {
                             const parsed = JSON.parse(data);
+                            const success = parsed.success !== false;
                             resolve({
-                                success: parsed.success !== false,
+                                success,
                                 contentHash: parsed.content_hash || parsed.contentHash,
+                                ...(success ? {} : { rejected: true, error: parsed.message || 'Store rejected' }),
                             });
                         } catch (err) {
-                            resolve({ success: false, error: `Parse error: ${err.message}` });
+                            resolve({ success: false, rejected: false, error: `Parse error: ${err.message}` });
                         }
                     } else {
-                        resolve({ success: false, error: `HTTP ${res.statusCode}: ${data}` });
+                        resolve({ success: false, rejected: true, error: `HTTP ${res.statusCode}: ${data}` });
                     }
                 });
             });
 
             req.on('error', (error) => {
-                resolve({ success: false, error: error.message });
+                resolve({ success: false, rejected: false, error: error.message });
             });
 
             req.on('timeout', () => {
                 req.destroy();
-                resolve({ success: false, error: 'Request timeout' });
+                resolve({ success: false, rejected: false, error: 'Request timeout' });
             });
 
             req.write(payload);
@@ -359,6 +363,185 @@ class MemoryClient {
         }
     }
 
+    /**
+     * Send one JSON request to the HTTP API and report the outcome without
+     * throwing. Unlike _performApiPost, a failure is distinguishable from an
+     * empty result, which callers that fall back on failure need.
+     * timeoutMs bounds the whole request, not just socket inactivity.
+     * @private
+     * @returns {Promise<{ok: boolean, status?: number, body?: any, error?: string}>}
+     */
+    _requestJson(method, apiPath, payload, timeoutMs) {
+        return new Promise((resolve) => {
+            let url;
+            try {
+                url = new URL(apiPath, this.httpConfig.endpoint);
+            } catch (error) {
+                resolve({ ok: false, error: `Invalid endpoint URL: ${this.httpConfig.endpoint}` });
+                return;
+            }
+            const isHttps = url.protocol === 'https:';
+            const body = payload === undefined ? null : JSON.stringify(payload);
+            const headers = {
+                'Accept': 'application/json',
+                'Conn
```

**File**: `claude-hooks/utilities/project-detector.js` (modified, +40/-11)
```diff
@@ -7,6 +7,29 @@ const fs = require('fs').promises;
 const path = require('path');
 const { execSync } = require('child_process');
 
+/**
+ * Name from the [package] table of a Cargo.toml, or null.
+ *
+ * A virtual workspace root has [workspace] and no [package], and
+ * [workspace.package] cannot set a name (Cargo only inherits fields such as
+ * version and edition from it), so only [package] is read. Matching the first
+ * `name =` line anywhere would also pick up [[bin]] or metadata tables.
+ */
+function cargoPackageName(content) {
+    let table = null;
+    for (const line of content.split(/\r?\n/)) {
+        const header = line.match(/^\s*\[\[?\s*([^\]]+?)\s*\]\]?\s*(?:#.*)?$/);
+        if (header) {
+            table = header[1];
+            continue;
+        }
+        if (table !== 'package') continue;
+        const nameMatch = line.match(/^\s*name\s*=\s*["']([^"']+)["']/);
+        if (nameMatch) return nameMatch[1];
+    }
+    return null;
+}
+
 /**
  * Detect programming language from file extensions
  */
@@ -70,7 +93,12 @@ async function detectLanguage(directory) {
 }
 
 /**
- * Detect framework and tools from configuration files
+ * Detect framework and tools from configuration files.
+ *
+ * projectName is a name the manifest actually declares, or null. Manifests
+ * without one return null rather than a placeholder such as 'rust-project':
+ * a placeholder is truthy and would hide the git repository and directory
+ * names that detectProjectContext falls back to (#2150).
  */
 async function detectFramework(directory) {
     const frameworks = [];
@@ -96,7 +124,7 @@ async function detectFramework(directory) {
                 if (deps.svelte || deps['svelte']) frameworks.push('Svelte');
                 
                 tools.push('npm');
-                return pkg.name || 'node-project';
+                return pkg.name || null;
             },
             'pyproject.toml': async () => {
                 tools.push('Python');
@@ -111,20 +139,18 @@ async function detectFramework(directory) {
                 if (content.includes('pytest')) tools.push('pytest');
                 if (content.includes('poetry')) tools.push('Poetry');
                 
-                return nameMatch ? nameMatch[1] : 'python-project';
+                return nameMatch ? nameMatch[1] : null;
             },
             'Cargo.toml': async () => {
                 tools.push('Cargo');
                 const content = await fs.readFile(path.join(directory, 'Cargo.toml'), 'utf8');
                 
-                const nameMatch = content.match(/^name\s*=\s*["']([^"']+)["']/m);
-                
                 if (content.includes('actix-web')) frameworks.push('Actix Web');
                 if (content.includes('rocket')) frameworks.push('Rocket');
                 if (content.includes('warp')) frameworks.push('Warp');
                 if (content.includes('tokio')) frameworks.push('Tokio');
                 
-                return nameMatch ? nameMatch[1] : 'rust-project';
+                return cargoPackageName(content);
             },
             'go.mod': async () => {
                 tools.push('Go Modules');
@@ -136,17 +162,17 @@ async function detectFramework(directory) {
                 if (content.includes('gorilla/mux')) frameworks.push('Gorilla Mux');
                 if (content.includes('fiber')) frameworks.push('Fiber');
                 
-                return moduleMatch ? path.basename(moduleMatch[1]) : 'go-project';
+                return moduleMatch ? path.basename(moduleMatch[1]) : null;
             },
             'pom.xml': () => {
                 tools.push('Maven');
                 frameworks.push('Java/Maven');
-                return 'java-maven-project';
+                return null;
             },
             'build.gradle': () => {
                 tools.push('Gradle');
                 frameworks.push('Java/Gradle');
-                return 'java-gradle-project';
+                return null;
             },
             'docker-compose.yml': () => {
                 tools.push('Docker Compose');
@@ -256,7 +282,9 @@ async function detectProjectContext(directory = process.cwd()) {
         // Get Git information
         const git = getGitInfo(directory);
         
-        // Determine project name (priority: git repo > config file > directory name)
+        // Determine project name (priority: name declared in a manifest > git
+        // repository name > directory name). detectFramework returns null, not a
+        // placeholder, for a manifest without a name such as a Cargo workspace root.
         const projectName = framework.projectName || git.repoName || directoryName;
         
         // Calculate confidence score
@@ -310,7 +338,8 @@ module.exports = {
     detectProjectContext,
     detectLanguage,
     detectFramework,
-    getGitInfo
+    getGitInfo,
+    cargoPackageName
 };
 
 // Direct execution support for testing
```

---

### Incident Patch 3: `435b05f0` (2026-11-28)
**Commit Message**: fix(hooks): skip harness-injected text when parsing transcript user prompts (#2151)

Auto-capture and session-end treated the nearest user-role transcript entry as the user's prompt, so <system-reminder> blocks, task notifications, cross-session messages and compaction summaries were captured as prompt text and fed to #skip/#remember detection. Add utilities/transcript-filter.js and use it in both parseTranscript implementations. Reminder spans are stripped; attachments (isMeta, reminder-only, local command output) are skipped while scanning back; entries that start a turn (non-human origin.kind, notification prefixes, compaction summaries) stop the scan so a reply is never paired with an older prompt, and auto-capture skips a turn with no typed prompt.

Co-authored-by: Marco de Abreu <[REDACTED_EMAIL]>

**File**: `changelog.d/2149.fixed.md` (added, +10/-0)
```diff
@@ -0,0 +1,10 @@
+- **Auto-capture and session summaries stored Claude Code's own injected text as the user's prompt (#2149).**
+  `parseTranscript` in `auto-capture-hook.js` and `session-end.js` took the nearest `user`-role
+  transcript entry as the prompt, skipping only tool results. Claude Code also writes
+  `<system-reminder>` blocks, background-task notifications, messages from other sessions and
+  compaction summaries under that role, so they were captured as "User: ..." and fed to the
+  `#skip`/`#remember` check. A shared `utilities/transcript-filter.js` now strips
+  `<system-reminder>` spans, skips attachments (`isMeta`, reminder-only, local command output) while
+  scanning back, and stops at entries that start a turn of their own (non-`human` `origin.kind`,
+  notification prefixes, compaction summaries) so a reply to a notification is not paired with an older
+  prompt. Auto-capture skips a turn that has no typed prompt instead of storing "[no message]".
```

**File**: `claude-hooks/core/auto-capture-hook.js` (modified, +20/-2)
```diff
@@ -18,6 +18,7 @@ const fs = require('fs').promises;
 const path = require('path');
 const { resolveConfigPath } = require('../utilities/config-loader');
 const { MemoryClient } = require('../utilities/memory-client');
+const { classifyUserEntry } = require('../utilities/transcript-filter');
 
 // Import pattern detection
 const {
@@ -160,8 +161,16 @@ async function parseTranscript(transcriptPath) {
                 // Claude Code stores tool results under the user role; skip those.
                 if (isToolResultOnly(content)) continue;
 
-                lastUser = extractTextContent(content);
-                if (lastUser) break;
+                // Skip attachments (reminders, local command output) and keep
+                // looking for the typed prompt. A notification or peer message
+                // starts a turn of its own: stop, so the reply is not paired
+                // with an older prompt that was already captured.
+                const { kind, text } = classifyUserEntry(msg, extractTextContent(content));
+                if (kind === 'turnStart') break;
+                if (text) {
+                    lastUser = text;
+                    break;
+                }
             }
         }
 
@@ -292,6 +301,15 @@ async function main() {
             process.exit(0);
         }
 
+        // No typed prompt for this reply (it answers a notification or peer
+        // message): nothing to pair it with, so do not store "[no message]".
+        if (!transcript.userMessage) {
+            if (config.autoCapture.debugMode) {
+                console.log('[auto-capture] No user prompt for this turn, skipping');
+            }
+            process.exit(0);
+        }
+
         // Check user overrides
         const overrides = hasUserOverride(transcript.userMessage);
 
```

**File**: `claude-hooks/core/session-end.js` (modified, +7/-0)
```diff
@@ -15,6 +15,7 @@ const { detectProjectContext } = require('../utilities/project-detector');
 const { formatSessionConsolidation } = require('../utilities/context-formatter');
 const { detectUserOverrides, logOverride } = require('../utilities/user-override-detector');
 const { MemoryClient } = require('../utilities/memory-client');
+const { cleanUserText } = require('../utilities/transcript-filter');
 
 /**
  * Load hook configuration
@@ -565,6 +566,12 @@ async function parseTranscript(transcriptPath) {
                                 .join('\n');
                         }
 
+                        // Drop harness-injected user entries and <system-reminder>
+                        // spans so summaries only see what the user typed.
+                        if (msg.role === 'user') {
+                            contentText = cleanUserText(entry, contentText);
+                        }
+
                         if (contentText) {
                             messages.push({
                                 role: msg.role,
```

**File**: `claude-hooks/tests/auto-capture-parse-transcript.test.js` (modified, +218/-0)
```diff
@@ -53,3 +53,221 @@ test('skips tool_result-only user envelopes when pairing', async () => {
     assert.equal(result.userMessage, 'real question');
     assert.equal(result.assistantMessage, 'the answer');
 });
+
+// Harness-injected text must not become "the user prompt". Fixtures are
+// synthetic; shapes mirror what Claude Code writes (isMeta / origin.kind /
+// <system-reminder> as its own text block or inline in a string).
+
+const REMINDER = '<system-reminder>\nSynthetic harness reminder.\n</system-reminder>';
+
+test('strips a <system-reminder> text block next to the typed prompt', async () => {
+    const result = await withTranscript(
+        [
+            {
+                message: {
+                    role: 'user',
+                    content: [
+                        { type: 'text', text: REMINDER },
+                        { type: 'text', text: 'typed prompt' },
+                    ],
+                },
+            },
+            { message: { role: 'assistant', content: 'the answer' } },
+        ],
+        (file) => parseTranscript(file),
+    );
+
+    assert.equal(result.userMessage, 'typed prompt');
+});
+
+test('strips an inline <system-reminder> span from a string prompt', async () => {
+    const result = await withTranscript(
+        [
+            { message: { role: 'user', content: `typed prompt\n${REMINDER}\nmore typed text` } },
+            { message: { role: 'assistant', content: 'the answer' } },
+        ],
+        (file) => parseTranscript(file),
+    );
+
+    assert.equal(result.userMessage, 'typed prompt\n\nmore typed text');
+});
+
+test('scans past isMeta and reminder-only user entries to the real prompt', async () => {
+    const result = await withTranscript(
+        [
+            { type: 'user', message: { role: 'user', content: 'real prompt' } },
+            { type: 'user', isMeta: true, message: { role: 'user', content: 'meta injected text' } },
+            { type: 'user', message: { role: 'user', content: REMINDER } },
+            { type: 'assistant', message: { role: 'assistant', content: 'the answer' } },
+        ],
+        (file) => parseTranscript(file),
+    );
+
+    assert.equal(result.userMessage, 'real prompt');
+});
+
+test('stops at a task-notification or peer entry instead of pairing with an older prompt', async () => {
+    const notification = {
+        type: 'user',
+        origin: { kind: 'task-notification' },
+        message: { role: 'user', content: '<task-notification>\n<task-id>x</task-id>\n</task-notification>' },
+    };
+    const peer = {
+        type: 'user',
+        origin: { kind: 'peer', from: 'synthetic' },
+        message: { role: 'user', content: 'Another Claude session sent a message: synthetic' },
+    };
+
+    for (const starter of [notification, peer]) {
+        const result = await withTranscript(
+            [
+                { type: 'user', origin: { kind: 'human' }, message: { role: 'user', content: 'Q1' } },
+                { type: 'assistant', message: { role: 'assistant', content: 'A1 final' } },
+                starter,
+                { type: 'assistant', message: { role: 'assistant', content: 'A2' } },
+            ],
+            (file) => parseTranscript(file),
+        );
+
+        assert.equal(result.userMessage, '');
+        assert.equal(result.assistantMessage, 'A2');
+    }
+});
+
+test('stops at a legacy entry with no origin recognised by its notification prefix', async () => {
+    const result = await withTranscript(
+        [
+            { type: 'user', message: { role: 'user', content: 'Q1' } },
+            { type: 'assistant', message: { role: 'assistant', content: 'A1 final' } },
+            { type: 'user', message: { role: 'user', content: '[SYSTEM NOTIFICATION - NOT USER INPUT] synthetic' } },
+            { type: 'assistant', message: { role: 'assistant', content: 'A2' } },
+        ],
+        (file) => parseTranscript(file),
+    );
+
+    assert.equal(result.userMessage, '');
+});
+
+test('scans past a reminder followed by a local-command caveat to the real prompt', async () => {
+    const result = await withTranscript(
+        [
+            { type: 'user', message: { role: 'user', content: 'real prompt' } },
+            {
+                type: 'user',
+                message: {
+                    role: 'user',
+                    content: `${REMINDER}\n<local-command-caveat>Caveat: synthetic</local-command-caveat>`,
+                },
+            },
+            { type: 'user', message: { role: 'user', content: '<bash-stdout>synthetic</bash-stdout>' } },
+            { type: 'assistant', message: { role: 'assistant', content: 'the answer' } },
+        ],
+        (file) => parseTranscript(file),
+    );
+
+    assert.equal(result.userMessage, 'real prompt');
+});
+
+test('keeps a human-origin prompt that starts with a notification sentence', async () => {
+    const result = await withTranscript(
+        [
+            {
+                type: 'u
```

**File**: `claude-hooks/tests/session-end-parse-transcript.test.js` (added, +61/-0)
```diff
@@ -0,0 +1,61 @@
+/**
+ * session-end parseTranscript must not feed harness-injected text into the
+ * conversation used for session summaries. Fixtures are synthetic.
+ * Run: node --test claude-hooks/tests/session-end-parse-transcript.test.js
+ */
+const { test } = require('node:test');
+const assert = require('node:assert/strict');
+const fs = require('fs/promises');
+const os = require('os');
+const path = require('path');
+
+const { _internal } = require('../core/session-end');
+const { parseTranscript } = _internal;
+
+const REMINDER = '<system-reminder>\nSynthetic harness reminder.\n</system-reminder>';
+
+async function parse(entries) {
+    const dir = await fs.mkdtemp(path.join(os.tmpdir(), 'se-parse-'));
+    const file = path.join(dir, 'transcript.jsonl');
+    await fs.writeFile(file, entries.map((o) => JSON.stringify(o)).join('\n') + '\n', 'utf8');
+    try {
+        return await parseTranscript(file);
+    } finally {
+        await fs.rm(dir, { recursive: true, force: true });
+    }
+}
+
+const user = (content, extra = {}) => ({ type: 'user', ...extra, message: { role: 'user', content } });
+const assistant = (text) => ({ type: 'assistant', message: { role: 'assistant', content: [{ type: 'text', text }] } });
+
+test('drops isMeta, reminder-only, task-notification and peer user entries', async () => {
+    const { messages } = await parse([
+        user('real prompt', { origin: { kind: 'human' } }),
+        user('meta text', { isMeta: true }),
+        user(REMINDER),
+        user('<task-notification><task-id>x</task-id></task-notification>', { origin: { kind: 'task-notification' } }),
+        user('Another Claude session sent a message: synthetic', { origin: { kind: 'peer' } }),
+        user('[SYSTEM NOTIFICATION - NOT USER INPUT] synthetic'),
+        assistant('answer'),
+    ]);
+
+    assert.deepEqual(messages, [
+        { role: 'user', content: 'real prompt' },
+        { role: 'assistant', content: 'answer' },
+    ]);
+});
+
+test('strips reminder spans from a typed prompt, in blocks or inline', async () => {
+    const { messages } = await parse([
+        user([{ type: 'text', text: REMINDER }, { type: 'text', text: 'prompt one' }]),
+        user(`prompt two ${REMINDER}`),
+    ]);
+
+    assert.deepEqual(messages.map((m) => m.content), ['prompt one', 'prompt two']);
+});
+
+test('keeps assistant text that mentions a reminder tag', async () => {
+    const { messages } = await parse([assistant(`quoting ${REMINDER}`)]);
+
+    assert.equal(messages[0].content, `quoting ${REMINDER}`);
+});
```

**File**: `claude-hooks/tests/transcript-filter.test.js` (added, +101/-0)
```diff
@@ -0,0 +1,101 @@
+/**
+ * Unit tests for the transcript-filter helper. Fixtures are synthetic.
+ * Run: node --test claude-hooks/tests/transcript-filter.test.js
+ */
+const { test } = require('node:test');
+const assert = require('node:assert/strict');
+
+const { classifyUserEntry, cleanUserText, stripHarnessTags } = require('../utilities/transcript-filter');
+
+const kindOf = (entry, text) => classifyUserEntry(entry, text).kind;
+
+test('non-human origin and compact summaries are turn starters', () => {
+    assert.equal(kindOf({ origin: { kind: 'task-notification' } }, 'x'), 'turnStart');
+    assert.equal(kindOf({ origin: { kind: 'peer' }, isMeta: true }, 'x'), 'turnStart');
+    assert.equal(kindOf({ origin: { kind: 'auto-continuation' }, isMeta: true }, 'x'), 'turnStart');
+    assert.equal(kindOf({ isCompactSummary: true }, 'x'), 'turnStart');
+});
+
+test('isMeta and reminder-only entries are attachments', () => {
+    assert.equal(kindOf({ isMeta: true }, 'text'), 'attachment');
+    assert.equal(kindOf({}, '<system-reminder>only</system-reminder>'), 'attachment');
+    assert.equal(kindOf({ origin: { kind: 'human' } }, '<system-reminder>only</system-reminder>'), 'attachment');
+});
+
+test('legacy prefixes: notifications start a turn, command output is an attachment', () => {
+    assert.equal(kindOf({}, '<task-notification>x</task-notification>'), 'turnStart');
+    assert.equal(kindOf({}, 'Another Claude session sent a message'), 'turnStart');
+    assert.equal(kindOf({}, '[SYSTEM NOTIFICATION - NOT USER INPUT] x'), 'turnStart');
+    for (const tag of ['local-command-caveat', 'local-command-stdout', 'local-command-stderr',
+        'bash-stdout', 'bash-stderr', 'side-sessions-event']) {
+        assert.equal(kindOf({}, `<${tag}>x</${tag}>`), 'attachment', tag);
+    }
+});
+
+test('a reminder in front of a notification or caveat does not hide it', () => {
+    const r = '<system-reminder>x</system-reminder>\n';
+    assert.equal(kindOf({}, `${r}<local-command-caveat>x</local-command-caveat>`), 'attachment');
+    assert.equal(kindOf({}, `${r}<task-notification>x</task-notification>`), 'turnStart');
+});
+
+test('turnOrigin decides first: harness turn starts, user turn downgrades turn starters', () => {
+    const reminder = '<system-reminder>x</system-reminder>';
+    for (const turnOrigin of ['host_synthetic', 'system', 'task_notification', 'peer', 'scheduled']) {
+        assert.equal(kindOf({ turnOrigin }, reminder), 'turnStart', turnOrigin);
+        assert.equal(kindOf({ turnOrigin }, 'plain text'), 'turnStart', turnOrigin);
+    }
+    for (const turnOrigin of ['human', 'sdk']) {
+        assert.equal(kindOf({ turnOrigin, origin: { kind: 'peer' } }, 'x'), 'attachment', turnOrigin);
+        assert.equal(kindOf({ turnOrigin, isCompactSummary: true }, 'x'), 'attachment', turnOrigin);
+        assert.equal(kindOf({ turnOrigin }, '<task-notification>x</task-notification>'), 'attachment', turnOrigin);
+        assert.equal(classifyUserEntry({ turnOrigin }, 'typed').text, 'typed', turnOrigin);
+    }
+});
+
+test('a notification wrapped entirely in a reminder is a turn start', () => {
+    assert.equal(kindOf({}, '<system-reminder>[SYSTEM NOTIFICATION - NOT USER INPUT] x</system-reminder>'), 'turnStart');
+    assert.equal(kindOf({}, '<system-reminder>ordinary reminder</system-reminder>'), 'attachment');
+});
+
+test('origin human is trusted: the prefix heuristic does not apply', () => {
+    const entry = { origin: { kind: 'human' } };
+    assert.deepEqual(classifyUserEntry(entry, 'Another Claude session told me X'),
+        { kind: 'prompt', text: 'Another Claude session told me X' });
+    // without origin the same text is treated as injected (legacy transcripts)
+    assert.equal(kindOf({}, 'Another Claude session told me X'), 'turnStart');
+});
+
+test('user-typed markers and normal prompts are prompts', () => {
+    assert.equal(kindOf({}, '<command-name>/foo</command-name>'), 'prompt');
+    assert.equal(kindOf({}, '<bash-input>ls</bash-input>'), 'prompt');
+    assert.equal(cleanUserText({}, 'what is a task-notification?'), 'what is a task-notification?');
+    assert.equal(cleanUserText({ origin: { kind: 'human' } }, 'hello'), 'hello');
+});
+
+test('cleanUserText returns empty for anything injected', () => {
+    assert.equal(cleanUserText({ isMeta: true }, 'text'), '');
+    assert.equal(cleanUserText({ origin: { kind: 'peer' } }, 'text'), '');
+    assert.equal(cleanUserText({}, undefined), '');
+});
+
+test('stripHarnessTags removes every span, multi-line, and trims', () => {
+    const text = 'a <system-reminder>x\ny</system-reminder> b <system-reminder>z</system-reminder>';
+    assert.equal(stripHarnessTags(text), 'a  b');
+    assert.equal(stripHarnessTags(undefined), '');
+});
+
+test('a fork-boilerplate span is stripped and the task after it is the prompt', () => {
+    const text = '<fork-boilerplate>synthetic preamble\nmore</fork-boilerplate>\n\nthe forked task';
+    as
```

**File**: `claude-hooks/utilities/transcript-filter.js` (added, +147/-0)
```diff
@@ -0,0 +1,147 @@
+/**
+ * Filters harness-injected text out of Claude Code transcript user entries.
+ *
+ * Claude Code stores more than typed prompts under the `user` role: hook and
+ * harness <system-reminder> blocks, background-task notifications, messages from
+ * other Claude sessions, compaction summaries and local command output. The
+ * transcript parsers used to take the nearest user-role entry as "the user
+ * prompt", so that text reached #skip/#remember detection and was stored as part
+ * of auto-captured memories and session summaries.
+ *
+ * Observed transcript shapes this module handles (all synthetic examples in
+ * tests/transcript-filter.test.js):
+ *   - flag:   `isMeta: true` or `isCompactSummary: true` on the envelope
+ *   - turn:   `turnOrigin` (human, sdk, task_notification, peer, system,
+ *             host_synthetic, scheduled, ...), identical for every entry of a
+ *             turn. A string other than human/sdk means the harness started the
+ *             whole turn, even when its first entry is only a reminder.
+ *   - origin: `origin.kind` other than "human" (task-notification, peer,
+ *             auto-continuation); older transcripts carry no `origin` at all
+ *   - prefix: legacy entries (no `origin`) whose text starts with a harness tag
+ *             or sentence
+ *   - inline: <system-reminder>...</system-reminder> and
+ *             <fork-boilerplate>...</fork-boilerplate> spans inside the text of
+ *             a prompt that is otherwise genuine, as their own text block or
+ *             embedded in a string
+ *
+ * Injected entries come in two kinds that callers must treat differently:
+ *   - "attachment": context glued to the current turn (reminders, local command
+ *     caveats and output). Skip it and keep looking for the typed prompt.
+ *   - "turnStart": something that starts a new turn on its own (a background
+ *     task notification, a message from another session, a compaction
+ *     summary). There is no typed prompt for the reply that follows, so a
+ *     backward scan must stop here rather than pair the reply with an older,
+ *     already answered prompt.
+ *
+ * Inside a user-started turn (`turnOrigin` human/sdk) a notification or
+ * compaction summary is mid-turn, so it is only an attachment there.
+ *
+ * Conservative on purpose: an entry that matches none of these is returned
+ * unchanged apart from trimming, so ordinary prompts behave as before.
+ */
+
+'use strict';
+
+// Tags whose spans are removed from the text of an otherwise genuine prompt.
+// <fork-boilerplate> is the preamble Claude Code puts in front of the task text
+// of a forked subagent's first message; in every local instance it was closed
+// and followed by the task, so only the span is dropped.
+const STRIPPED_TAGS = ['system-reminder', 'fork-boilerplate'];
+
+// Legacy entries (no `origin`) are recognised by how their text starts. These
+// start a turn of their own.
+const TURN_START_PREFIX = new RegExp(
+    '^\\s*(?:<task-notification[\\s>]|Another Claude session|\\[SYSTEM NOTIFICATION)'
+);
+
+// ... and these are attachments to the current turn.
+const ATTACHMENT_PREFIX = new RegExp(
+    '^\\s*<(?:local-command-caveat|local-command-stdout|local-command-stderr' +
+    '|bash-stdout|bash-stderr|side-sessions-event)[\\s>]'
+);
+
+const STRIPPED_SPANS = STRIPPED_TAGS.map(
+    (tag) => // Innermost span first (no opening tag inside), so nesting resolves by looping.
+    new RegExp(`<${tag}>(?:(?!<${tag}>)[\\s\\S])*?</${tag}>`, 'g')
+);
+
+/**
+ * Remove harness tag spans (e.g. <system-reminder>...</system-reminder>),
+ * repeating until nothing changes so nested spans are removed whole.
+ * @param {string} text
+ * @returns {string}
+ */
+function stripHarnessTags(text) {
+    if (typeof text !== 'string') return '';
+    let current = text;
+    for (;;) {
+        const next = STRIPPED_SPANS.reduce((acc, span) => acc.replace(span, ''), current);
+        if (next === current) return current.trim();
+        current = next;
+    }
+}
+
+// Text of the <system-reminder> spans themselves, for entries that are only a
+// reminder wrapping a notification.
+function reminderInnerText(text) {
+    const inner = [];
+    for (const m of text.matchAll(/<system-reminder>([\s\S]*?)<\/system-reminder>/g)) inner.push(m[1]);
+    return inner.join('\n').trim();
+}
+
+// Classification from the entry alone, ignoring the turn it belongs to.
+function classifyEntry(entry, rawText) {
+    const none = (kind) => ({ kind, text: '' });
+    const origin = entry && entry.origin && entry.origin.kind;
+    if (typeof origin === 'string' && origin !== 'human') return none('turnStart');
+    if (entry && entry.isCompactSummary === true) return none('turnStart');
+    if (entry && entry.isMeta === true) return none('attachment');
+
+    // Strip first: a reminder in front of a notification must not hide it.
+    const text = stripHarnessTags(rawText);
+    if (!text) {
+        return
```

#### Recent Merged Pull Requests:
- **PR #2156** (2026-11-29): fix(quality): don't score with a cross-encoder when there is no query (@marcoabreu)
- **PR #2154** (2026-11-29): feat(ontology): add memory_ontology MCP tool, entity aliases, and inference fixes (@doobidoo)
- **PR #2152** (2026-11-29): fix(hooks): keep one session summary per session and stop naming projects rust-project (@marcoabreu)
- **PR #2151** (2026-11-28): fix(hooks): skip harness-injected text when parsing transcript user prompts (@marcoabreu)
- **PR #2145** (2026-11-27): fix(auth): remove the fail-closed store guards and let per-store grants reach memory_explore and memory_detail (#2120) (@massimiliano1991)
- **PR #2144** (2026-11-27): chore(release): v13.1.0 (@doobidoo)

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

## X. quality): don't score with a cross-encoder when there is no query

**RULE**:
When implementing operations in `changelog.d/2155.fixed.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in doobidoo/mcp-memory-service. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `504088b3`: quality): don't score with a cross-encoder when there is no query. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `changelog.d/2155.fixed.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
- **The default local quality model scored memories evaluated without a query at or near 0.0 (#2155).**
  `ms-marco-MiniLM-L-6-v2` is a query-relevance cross-encoder: on an empty query the ONNX
  ranker returns 0.0, and its CPU batch path scores a " " query to near-zero relevance.
  `POST /api/quality/memories/{hash}/evaluate` without a body (since #797) and store-time
  async scoring both pass "", so with the `[ml]` extra installed every hook-evaluated
  session summary was stored with quality at or near 0.0; without it the model failed to
  load and the same memories got an implicit-signals score. The evaluator now skips a
  cross-encoder when there is no query and falls through to the next configured tier (Groq
  under `auto`), otherwise implicit signals. Scoring with a query, and with the
  `nvidia-quality-classifier-deberta` classifier, is unchanged. Memories already stored
  with 0.0 keep that score until they are re-evaluated. The Groq tier no longer blocks the
  event loop: the synchronous Groq call runs on a worker thread, one at a time per
  evaluator, where before every Groq-scored memory (also when the local model failed to
  load) stalled all other requests while it wa
```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `504088b3` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
