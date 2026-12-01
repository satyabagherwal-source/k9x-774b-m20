# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: CaviraOSS/LongMemory Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "CaviraOSS/LongMemory",
  "source_url": "https://github.com/CaviraOSS/LongMemory",
  "source_version": "6fc4dc99",
  "license": "Apache-2.0",
  "timestamp": "2026-12-01T15:58:29.620Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-caviraoss-longmemory",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [CaviraOSS/LongMemory](https://github.com/CaviraOSS/LongMemory) (Revision: `6fc4dc99`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-01T15:58:29.620Z`  
> **Learning ID**: `learn-github-caviraoss-longmemory`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), F (Design Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence), E (Creative Intelligence)
- **Confidence Rating**: 53%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from CaviraOSS/LongMemory:

# Forensic Learning Record (Deep Inspection): CaviraOSS/LongMemory

> **Canonical Artifact**: `07_PROJECT_LEARNING/caviraoss-longmemory-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/CaviraOSS/LongMemory](https://github.com/CaviraOSS/LongMemory))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-01T15:58:27.498Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `CaviraOSS/LongMemory`
- **Description**: Local persistent memory store for LLM applications including claude desktop, github copilot, codex, antigravity, etc.
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json, README.md, Dockerfile
- **Stars / Engagement**: 4604 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, README.md, Dockerfile.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `benchmarks/src/scorecard.ts`
```
/*
*      __                      __  ___
*     / /   ____  ____  ____ _/  |/  /__  ____ ___  ____  _______  __
*    / /   / __ \/ __ \/ __ `/ /|_/ / _ \/ __ `__ \/ __ \/ ___/ / / /
*   / /___/ /_/ / / / / /_/ / /  / /  __/ / / / / / /_/ / /  / /_/ /
*  /_____/\____/_/ /_/\__, /_/  /_/\___/_/ /_/ /_/\____/_/   \__, /
                     /____/                                 /____/
 *
 *  cavira oss (c) 2026  -  nullure (c) 2026
 *  ----------------------------------------------------------
 *  file  : benchmarks/src/scorecard.ts
 *  usage : supports LongMemory benchmark scorecard
 */


import type { case_checkpoint, longmemory_scorecard, provider_report, run_manifest, scorecard_metric } from "./types";

const unavailable = (unit: scorecard_metric["unit"], reason: string): scorecard_metric => ({
    value: null, unit, numerator: null, denominator: null, reason,
});

const ratio = (numerator: number, denominator: number, reason = ""): scorecard_metric => denominator > 0
    ? { value: numerator / denominator, unit: "ratio", numerator, denominator, ...(reason ? { reason } : {}) }
    : unavailable("ratio", reason || "no eligible questions");

const scalar = (value: number, unit: scorecard_metric["unit"], denominator: number): scorecard_metric => ({
    value, unit, numerator: null, denominator,
});

const terminal_cases = (provider: provider_report, manifest: run_manifest): case_checkpoint[] => provider.cases.filter((item) =>
    item.phases[manifest.ai.enabled ? "judge" : "evaluate"].status === "completed",
);

const judged = (cases: case_checkpoint[], cutoff: number): scorecard_metric => {
    const values = cases.flatMap((item) => item.cutoff_results?.[`top_${cutoff}`]?.score ?? []);
    return values.length ? ratio(values.reduce((sum, value) => sum + value, 0), values.length) : unavailable("ratio", "AI answer evaluation was not completed");
};

const category_accuracy = (cases: case_checkpoint[], cutoff: number, categories: Set<string>, label: string): scorecard_metric => {
    const selected = cases.filter((item) => categories.has(item.category));
    return selected.length ? judged(selected, cutoff) : unavailable("ratio", `no ${label} cases in the selected datasets`);
};

const dataset_accuracy = (provider: provider_report, dataset: "longmemeval" | "locomo" | "beam-1m" | "beam-10m", cutoff: number): scorecard_metric => {
    const result = provider.datasets.find((item) => item.dataset === dataset);
    if (!result) return unavailable("ratio", `${dataset} was not selected`);
    if (result.failed_questions > 0) return unavailable("ratio", `${dataset} run incomplete: ${result.failed_questions} question(s) failed`);
    const value = result.answer_accuracy[`top_${cutoff}`];
    return value === undefined ? unavailable("ratio", `${dataset} requires answerer and judge evaluation`) : ratio(value * result.questions, result.questions);
};

const rank_weighted_precision = (item: case_checkpoint, cutoff: number): number | null => {
    const evidence = new Set(item.evidence_ids ?? []);
    if (!evidence.size || !item.hits?.length) return null;
    let relevant_seen = 0;
    let weighted = 0;
    for (const [index, hit] of item.hits.slice(0, cutoff).entries()) {
        if (!hit.evidence_id || !evidence.has(hit.evidence_id)) continue;
        relevant_seen++;
        weighted += relevant_seen / (index + 1);
    }
    return weighted / evidence.size;
};

export function build_longmemory_scorecard(manifest: run_manifest, provider?: provider_report): longmemory_scorecard {
    const cutoff = manifest.cutoffs.includes(5) ? 5 : Math.max(...manifest.cutoffs);
    if (!provider) {
        const missing = (unit: scorecard_metric["unit"]) => unavailable(unit, "LongMemory provider did not produce a report");
        return {
            cutoff,
            memory_quality: { longmemeval: missing("ratio"), locomo: missing("ratio"), beam_1m: missing("ratio"), beam_10m: missing("ratio") },
            retrieval: { context_recall: missing("ratio"), context_precision: missing("ratio"), evidence_completeness: missing("ratio") },
            temporal_memory: { current_fact_accuracy: missing("ratio"), historical_fact_accuracy: missing("ratio"), update_accuracy: missing("ratio"), event_order_accuracy: missing("ratio") },
            reliability: { abstention_accuracy: missing("ratio"), contradiction_resolution: missing("ratio") },
            efficiency: { p50_retrieval: missing("milliseconds"), p95_retrieval: missing("milliseconds"), mean_tokens_retrieved: missing("tokens"), write_cost_per_1k_input_tokens: missing("usd"), read_cost_per_query: missing("usd") },
        };
    }

    const cases = terminal_cases(provider, manifest);
    const retrieval_cases = cases.flatMap((item) => {
        const metric = item.metrics?.find((value) => value.k === cutoff);
        return metric?.queries ? [{ item, metric }] : [];
    });
    const recall_sum = retrieval_cases.reduce((sum, value) => sum + value.metric.recall, 0);
    const precision_values = retrieval_cases.map((value) => rank_weighted_precision(value.item, cutoff)).filter((value): value is number => value !== null);
    const precision_sum = precision_values.reduce((sum, value) => sum + value, 0);
    const complete = retrieval_cases.filter((value) => value.metric.recall === 1).length;
    const update_cases = cases.filter((item) => item.category === "knowledge-update");
    const update_contradictions = update_cases.flatMap((item) => {
        const score = item.cutoff_results?.[`top_${cutoff}`]?.score;
        return score === undefined ? [] : [score === 1 && !item.stale_leakage ? 1 : 0];
    });
    const judged_contradictions = judged(cases.filter((item) => item.category === "contradiction-resolution"), cutoff);
    const contradiction_numerator = update_contradictions.reduce((sum, value) => sum + value, 0) + (judged_contradictions.numerator ?? 0);
    const contradiction_denominator = update_contradictions.length + (judged_contradictions.denominator ?? 0);
    const read_tokens = cases.flatMap((item) => item.read_input_tokens ?? []);
    const semantic_active = manifest.providers.find((item) => item.name === "longmemory")?.profile === "semantic";
    const price = semantic_active ? manifest.longmemory_embedding?.input_cost_per_million_usd ?? null : null;
    const cost_reason = semantic_active ? "set BENCH_EMBEDDING_INPUT_COST_PER_MILLION_USD to calculate embedding cost" : "semantic embedding profile was not active";
    const mean_read_tokens = read_tokens.length ? read_tokens.reduce((sum, value) => sum + value, 0) / read_tokens.length : 0;

    return {
        cutoff,
        memory_quality: {
            longmemeval: dataset_accuracy(provider, "longmemeval", cutoff),
            locomo: dataset_accuracy(provider, "locomo", cutoff),
            beam_1m: dataset_accuracy(provider, "beam-1m", cutoff),
            beam_10m: dataset_accuracy(provider, "beam-10m", cutoff),
        },
        retrieval: {
            context_recall: ratio(recall_sum, retrieval_cases.length, `macro-average evidence recall at K=${cutoff}`),
            context_precision: ratio(precision_sum, precision_values.length, `rank-weighted evidence precision at K=${cutoff}`),
            evidence_completeness: ratio(complete, retrieval_cases.length, `questions retrieving all required evidence at K=${cutoff}`),
        },
        temporal_memory: {
            current_fact_accuracy: category_accuracy(cases, cutoff, new Set(["information-extraction", "single-hop"]), "direct current-fact"),
            historical_fact_accuracy: unavailable("ratio", "no dedicated historical-fact dataset is implemented"),
            update_accuracy: category_accuracy(cases, cutoff, new Set(["knowledge-update"]), "knowledge-update"),
            event_order_accuracy: category_accuracy(cases, cutoff, new Set(["temporal-reasoning", "event-ordering"]), "temporal/event-order"),
        },
        reliability: {
            abstention_accuracy: category_accuracy(cases, cutoff, new Set(["abstention", "adversarial"]), "abstention"),
            contradiction_resolution: contradiction_denominator
                ? ratio(contradiction_numerator, contradiction_denominator, "judged contradiction handling plus correct updates with no forbidden stale evidence")
                : unavailable("ratio", "no judged contradiction or knowledge-update cases with stale-evidence annotations"),
        },
        efficiency: {
            p50_retrieval: provider.latency.search.count ? scalar(provider.latency.search.p50, "milliseconds", provider.latency.search.count) : unavailable("milliseconds", "no completed retrievals"),
            p95_retrieval: provider.latency.search.count ? scalar(provider.latency.search.p95, "milliseconds", provider.latency.search.count) : unavailable("milliseconds", "no completed retrievals"),
            mean_tokens_retrieved: cases.length ? scalar(provider.average_context_tokens, "tokens", cases.length) : unavailable("tokens", "no completed retrievals"),
            write_cost_per_1k_input_tokens: price === null
                ? unavailable("usd", cost_reason)
                : scalar(price / 1_000, "usd", 1_000),
            read_cost_per_query: price === null
                ? unavailable("usd", cost_reason)
                : scalar(mean_read_tokens * price / 1_000_000, "usd", read_tokens.length),
        },
    };
}
```

### Core Architecture Module: `dashboard/lib/memory-ai-engine.ts`
```
/*
*      __                      __  ___
*     / /   ____  ____  ____ _/  |/  /__  ____ ___  ____  _______  __
*    / /   / __ \/ __ \/ __ `/ /|_/ / _ \/ __ `__ \/ __ \/ ___/ / / /
*   / /___/ /_/ / / / / /_/ / /  / /  __/ / / / / / /_/ / /  / /_/ /
*  /_____/\____/_/ /_/\__, /_/  /_/\___/_/ /_/ /_/\____/_/   \__, /
                     /____/                                 /____/
 *
 *  cavira oss (c) 2026  -  nullure (c) 2026
 *  ----------------------------------------------------------
 *  file  : dashboard/lib/memory-ai-engine.ts
 *  usage : supports the LongMemory dashboard memory ai engine
 */


interface MemoryReference {
    id: string
    sector: "semantic" | "episodic" | "procedural" | "emotional" | "reflective"
    content: string
    salience: number
    title: string
    last_seen_at?: number
    score?: number
}

interface QueryContext {
    query: string
    queryType: string
    intent: string
    keywords: string[]
    entities: string[]
    complexity: 'simple' | 'moderate' | 'complex'
    temporalContext?: {
        hasTimeReference: boolean
        timeExpressions: string[]
        temporalScope: 'past' | 'present' | 'future' | 'general'
    }
    sentiment?: {
        polarity: 'positive' | 'negative' | 'neutral'
        intensity: number
    }
}

interface MemoryCluster {
    id: string
    centroid: string
    members: MemoryReference[]
    coherence: number
    sector: string
    keywords: string[]
    semanticDensity: number
    importance: number
}

interface AnswerSegment {
    type: 'direct' | 'context' | 'elaboration' | 'reflection' | 'synthesis' | 'transition'
    content: string
    sources: string[]
    confidence: number
    relevance: number
    coherenceScore: number
}

interface GeneratedAnswer {
    segments: AnswerSegment[]
    finalText: string
    confidence: number
    memoryCount: number
    sectorBreakdown: Record<string, number>
    citations: Array<{ id: string; snippet: string; sector: string }>
    reasoning?: string
    alternatives?: string[]
    qualityMetrics: {
        coherence: number
        completeness: number
        relevance: number
        diversity: number
    }
}

interface TextSpan {
    text: string
    start: number
    end: number
    type: 'sentence' | 'phrase' | 'clause'
}

interface SemanticGraph {
    nodes: Map<string, SemanticNode>
    edges: SemanticEdge[]
}

interface SemanticNode {
    id: string
    text: string
    importance: number
    keywords: string[]
    linkedMemories: string[]
}

interface SemanticEdge {
    source: string
    target: string
    weight: number
    type: 'causal' | 'temporal' | 'associative' | 'contrasting'
}

interface ContextWindow {
    memories: MemoryReference[]
    totalTokens: number
    priorityScores: Map<string, number>
    temporalRelevance: Map<string, number>
}

type StopWord = string

const STOP_WORDS: StopWord[] = [
    'a', 'an', 'and', 'are', 'as', 'at', 'be', 'by', 'for', 'from',
    'has', 'he', 'in', 'is', 'it', 'its', 'of', 'on', 'that', 'the',
    'to', 'was', 'will', 'with', 'i', 'you', 'me', 'my', 'we', 'our',
    'this', 'these', 'those', 'can', 'do', 'have', 'had', 'been', 'being',
    'but', 'or', 'if', 'than', 'because', 'while', 'where', 'after', 'so',
    'though', 'since', 'until', 'whether', 'before', 'although', 'nor',
    'like', 'once', 'unless', 'now', 'except', 'also', 'into', 'over',
    'such', 'then', 'them', 'same', 'only', 'may', 'must', 'shall'
]

const TEMPORAL_EXPRESSIONS = [
    'yesterday', 'today', 'tomorrow', 'last week', 'next week', 'last month',
    'next month', 'last year', 'next year', 'ago', 'later', 'soon', 'recently',
    'earlier', 'before', 'after', 'during', 'while', 'when', 'now', 'currently',
    'previously', 'formerly', 'future', 'past', 'present', 'meanwhile'
]

const SENTIMENT_POSITIVE = [
    'good', 'great', 'excellent', 'amazing', 'wonderful', 'fantastic', 'love',
    'happy', 'joy', 'pleased', 'satisfied', 'excited', 'delighted', 'brilliant',
    'perfect', 'best', 'awesome', 'terrific', 'superb', 'outstanding'
]

const SENTIMENT_NEGATIVE = [
    'bad', 'terrible', 'awful', 'horrible', 'poor', 'worst', 'hate', 'sad',
    'angry', 'frustrated', 'disappointed', 'upset', 'annoyed', 'irritated',
    'concerned', 'worried', 'anxious', 'stressed', 'unhappy', 'displeased'
]

const DISCOURSE_MARKERS = {
    causal: ['because', 'therefore', 'thus', 'hence', 'consequently', 'as a result', 'due to'],
    temporal: ['then', 'next', 'after', 'before', 'while', 'during', 'meanwhile', 'subsequently'],
    additive: ['also', 'furthermore', 'moreover', 'additionally', 'besides', 'in addition'],
    contrastive: ['but', 'however', 'although', 'despite', 'yet', 'nevertheless', 'on the other hand'],
    exemplification: ['for example', 'for instance', 'such as', 'like', 'specifically', 'particularly']
}

const COMPLEXITY_INDICATORS = {
    simple: ['what', 'who', 'when', 'where', 'yes', 'no'],
    moderate: ['how', 'why', 'explain', 'describe', 'compare'],
    complex: ['analyze', 'evaluate', 'synthesize', 'critique', 'justify', 'hypothesize']
}

const QUESTION_STARTERS = [
    'what', 'how', 'why', 'when', 'where', 'who', 'which', 'whose',
    'can', 'could', 'should', 'would', 'is', 'are', 'do', 'does', 'did'
]

const INTENT_PATTERNS: Record<string, RegExp> = {
    procedural: /how\s+(do|to|can)|steps|process|procedure|guide|tutorial|instructions|method|way to/i,
    episodic: /remember|recall|when did|last time|previous|earlier|before|history|experience|happened/i,
    emotional: /feel|feeling|emotion|mood|sentiment|happy|sad|anxious|stressed|excited|worried/i,
    reflective: /why|reason|insight|analysis|summary|reflect|think|believe|opinion|lesson|learning/i,
    factual: /what is|define|explain|describe|tell me about|information on|details|fact/i,
    comparative: /compare|difference|better|worse|versus|vs|which one|best|prefer/i,
    actionable: /recommend|suggest|advise|should i|what to|help me|looking for/i
}

const SECTOR_AFFINITIES: Record<string, string[]> = {
    semantic: ['factual', 'comparative', 'actionable'],
    episodic: ['episodic', 'emotional'],
    procedural: ['procedural', 'actionable'],
    emotional: ['emotional', 'reflective'],
    reflective: ['reflective', 'comparative']
}

/**
 * Advanced text processing utilities with NLP capabilities
 */
class TextProcessor {
    /**
     * Tokenize text with stop word filtering
     */
    static tokenize(text: string): string[] {
        return text
            .toLowerCase()
            .replace(/[^\w\s]/g, ' ')
            .split(/\s+/)
            .filter(t => t.length > 2 && !STOP_WORDS.includes(t))
    }

    /**
     * Tokenize text while preserving position information
     */
    static tokenizeWithPosition(text: string): Array<{ token: string; position: number }> {
        const normalized = text.toLowerCase()
        const tokens: Array<{ token: string; position: number }> = []
        let currentPos = 0

        for (const word of normalized.split(/\s+/)) {
            const cleaned = word.replace(/[^\w]/g, '')
            if (cleaned.length > 2 && !STOP_WORDS.includes(cleaned)) {
                tokens.push({ token: cleaned, position: currentPos })
            }
            currentPos++
        }
        return tokens
    }

    /**
     * Extract n-grams from text
     */
    static extractNgrams(text: string, n: number = 2): string[] {
        const tokens = this.tokenize(text)
        if (tokens.length < n) return []

        const ngrams: string[] = []
        for (let i = 0; i <= tokens.length - n; i++) {
            ngrams.push(tokens.slice(i, i + n).join(' '))
        }
        return ngrams
    }

    /**
     * Extract keywords with frequency-based scoring including n-grams
     */
    static extractKeywords(text: string, topN: number = 10): string[] {
        const tokens = this.tokenize(text)
        const bigrams = this.extractNgrams(text, 2)
        const trigrams = this.extractNgrams(text, 3)

        const freq: Record<string, number> = {}

        for (const t of tokens) {
            freq[t] = (freq[t] || 0) + 1.0
        }

        for (const bg of bigrams) {
            freq[bg] = (freq[bg] || 0) + 1.5
        }

        for (const tg of trigrams) {
            freq[tg] = (freq[tg] || 0) + 2.0
        }

        return Object.entries(freq)
            .sort((a, b) => b[1] - a[1])
            .slice(0, topN)
            .map(([word]) => word)
    }

    /**
     * Extract meaningful key phrases from text
     */
    static extractKeyPhrases(text: string, topN: number = 5): string[] {
        const sentences = this.sentenceSplit(text)
        const phrases: Map<string, number> = new Map()

        for (const sentence of sentences) {
            const bigrams = this.extractNgrams(sentence, 2)
            const trigrams = this.extractNgrams(sentence, 3)

            for (const phrase of [...bigrams, ...trigrams]) {
                const tokens = phrase.split(' ')
                const hasCapital = /[A-Z]/.test(text.substring(
                    Math.max(0, text.toLowerCase().indexOf(phrase) - 1),
                    text.toLowerCase().indexOf(phrase) + phrase.length + 1
                ))

                const score = tokens.length * (hasCapital ? 1.5 : 1.0)
                phrases.set(phrase, (phrases.get(phrase) || 0) + score)
            }
        }

        return Array.from(phrases.entries())
            .sort((a, b) => b[1] - a[1])
            .slice(0, topN)
            .map(([phrase]) => phrase)
    }

    /**
     * Extract named entities and important terms
     */
    static extractEntities(text: string): string[] {
        const capitalized = text.match(/\b[A-Z][a-z]+(?:\s+[A-Z][a-z]+)*\b/g) || []
        const quoted = text.match(/"([^"]+)"/g)?.map(q => q.replace(/"/g, '')) || []
        const patterns = [
            /\b[A-Z]{2,}\b/g,
            /\b\d{1,2}\/\d{1,2}\/\d{2,4}\b/g,
            /\b[A-Z][a-z]+(?:\s+[A-Z][a-z]+){1,3}\b/g,
        ]

 
```

### Core Architecture Module: `dashboard/lib/utils.ts`
```
/*
*      __                      __  ___
*     / /   ____  ____  ____ _/  |/  /__  ____ ___  ____  _______  __
*    / /   / __ \/ __ \/ __ `/ /|_/ / _ \/ __ `__ \/ __ \/ ___/ / / /
*   / /___/ /_/ / / / / /_/ / /  / /  __/ / / / / / /_/ / /  / /_/ /
*  /_____/\____/_/ /_/\__, /_/  /_/\___/_/ /_/ /_/\____/_/   \__, /
                     /____/                                 /____/
 *
 *  cavira oss (c) 2026  -  nullure (c) 2026
 *  ----------------------------------------------------------
 *  file  : dashboard/lib/utils.ts
 *  usage : supports the LongMemory dashboard utils
 */


import { clsx, type ClassValue } from "clsx"
import { twMerge } from "tailwind-merge"

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}

```

### Core Architecture Module: `src/cli/output/empty_state.ts`
```
/*
*      __                      __  ___
*     / /   ____  ____  ____ _/  |/  /__  ____ ___  ____  _______  __
*    / /   / __ \/ __ \/ __ `/ /|_/ / _ \/ __ `__ \/ __ \/ ___/ / / /
*   / /___/ /_/ / / / / /_/ / /  / /  __/ / / / / / /_/ / /  / /_/ /
*  /_____/\____/_/ /_/\__, /_/  /_/\___/_/ /_/ /_/\____/_/   \__, /
                     /____/                                 /____/
 *
 *  cavira oss (c) 2026  -  nullure (c) 2026
 *  ----------------------------------------------------------
 *  file  : src/cli/output/empty_state.ts
 *  usage : implements the LongMemory empty state component
 */


import type { cli_colors } from '../theme/colors.js';
import { panel } from './panel.js';

const states = {
    project: ['No project initialized', 'Run longmemory project init'],
    memories: ['No memories found', 'Run longmemory ingest "something worth remembering"'],
    connectors: ['No connectors configured', 'Run longmemory connectors list'],
    conflicts: ['No unresolved conflicts', 'Project memory is consistent.'],
    tasks: ['No open tasks', 'Record work with longmemory agent after-run'],
    decisions: ['No decisions recorded', 'Use project memory to preserve architectural choices.'],
    users: ['No control-plane users', 'Run longmemory auth:init --user <id>'],
    teams: ['No control-plane teams', 'Run longmemory teams:create --id <id>'],
    tokens: ['No tokens', 'Run longmemory tokens:create --user <id> --label <label>'],
    spaces: ['No accessible spaces', 'Check the user and team memberships.'],
} as const;
export type empty_state_kind = keyof typeof states;

export const empty_state = (kind: empty_state_kind, colors: cli_colors, width: number) => panel(states[kind][1], colors, { title: states[kind][0], kind: 'muted', width });
```

### Core Architecture Module: `src/cli/output/utility_window.ts`
```
/*
*      __                      __  ___
*     / /   ____  ____  ____ _/  |/  /__  ____ ___  ____  _______  __
*    / /   / __ \/ __ \/ __ `/ /|_/ / _ \/ __ `__ \/ __ \/ ___/ / / /
*   / /___/ /_/ / / / / /_/ / /  / /  __/ / / / / / /_/ / /  / /_/ /
*  /_____/\____/_/ /_/\__, /_/  /_/\___/_/ /_/ /_/\____/_/   \__, /
                     /____/                                 /____/
 *
 *  cavira oss (c) 2026  -  nullure (c) 2026
 *  ----------------------------------------------------------
 *  file  : src/cli/output/utility_window.ts
 *  usage : implements the LongMemory utility window component
 */


import type { cli_colors } from '../theme/colors.js';
import { pad, repeat, truncate, visible_length, wrap_text } from '../theme/layout.js';
import { traffic_dots } from './panel.js';

export type utility_window_options = {
    title?: string;
    phase?: number;
    phases?: string[];
    width?: number;
    rows?: Array<[string, unknown]>;
    list?: string;
    footer?: string;
};

export function utility_window(content: string | string[], colors: cli_colors, options: utility_window_options = {}): string {
    const width = Math.max(36, options.width ?? 80);
    const inner = width - 4;
    const title = truncate(options.title ?? 'LongMemory Transfer', inner - 10);
    const titlebar = `${traffic_dots(colors)}  ${colors.title(title)}`;
    const phases = options.phases ?? ['Library', 'Review', 'Transfer'];
    const active = Math.max(0, Math.min(options.phase ?? 0, phases.length - 1));
    const phasebar = phases.map((label, index) => {
        const marker = index < active ? colors.success('✓') : index === active ? colors.info('●') : colors.dim('○');
        const text = index === active ? colors.title(label) : colors.muted(label);
        return `${marker} ${text}`;
    }).join(colors.dim('  ›  '));
    const mark = [
        `${colors.brand('╭┬╮')}  ${colors.title('LongMemory')}`,
        `${colors.brand('├┼┤')}  ${colors.subtitle('Conversation Transfer')}`,
        `${colors.brand('╰┴╯')}  ${colors.muted('Local-first memory for agents')}`,
    ];
    const lines = Array.isArray(content) ? content : wrap_text(content, inner);
    const rows = options.rows ?? [];
    const key_width = rows.length ? Math.min(14, Math.max(...rows.map(([key]) => key.length))) : 0;
    const body = [
        ...mark,
        '',
        phasebar,
        '',
        ...lines,
        ...rows.map(([key, value]) => `${colors.muted(pad(key, key_width))}  ${truncate(String(value ?? '—'), inner - key_width - 2)}`),
    ];
    if (options.list) body.push('', colors.border(repeat('─', inner)), ...options.list.split('\n'));
    if (options.footer) body.push('', colors.dim(truncate(options.footer, inner)));
    const top = `${colors.border('╭')}${colors.border(repeat('─', width - 2))}${colors.border('╮')}`;
    const rule = `${colors.border('├')}${colors.border(repeat('─', width - 2))}${colors.border('┤')}`;
    const line = (value: string) => `${colors.border('│')} ${pad(truncate(value, inner), inner)} ${colors.border('│')}`;
    return [top, line(titlebar), rule, ...body.map(line), `${colors.border('╰')}${colors.border(repeat('─', width - 2))}${colors.border('╯')}`].join('\n');
}
```

### Core Architecture Module: `src/core/connectors/connector.ts`
```
/*
*      __                      __  ___
*     / /   ____  ____  ____ _/  |/  /__  ____ ___  ____  _______  __
*    / /   / __ \/ __ \/ __ `/ /|_/ / _ \/ __ `__ \/ __ \/ ___/ / / /
*   / /___/ /_/ / / / / /_/ / /  / /  __/ / / / / / /_/ / /  / /_/ /
*  /_____/\____/_/ /_/\__, /_/  /_/\___/_/ /_/ /_/\____/_/   \__, /
                     /____/                                 /____/
 *
 *  cavira oss (c) 2026  -  nullure (c) 2026
 *  ----------------------------------------------------------
 *  file  : src/core/connectors/connector.ts
 *  usage : implements the LongMemory connector component
 */


import type { connector_map_context, ConnectorSyncItem, HydrographImportPlan, connector_fetch_result } from './source_event.js';
import type { SourceRef } from './source_document.js';
import type { SyncCursor } from './sync_cursor.js';

export type connector_config = Record<string, unknown>;
export type connector_list_params = { limit?: number; cursor?: string | null; since?: number; kinds?: SourceRef['kind'][]; signal?: AbortSignal };
export type connector_sync_params = Omit<connector_list_params, 'cursor'> & { mode: 'full' | 'incremental'; cursor: SyncCursor | null };

export interface Connector {
    readonly id: string;
    readonly name: string;
    readonly source_type: string;
    connect(config: connector_config): Promise<void>;
    testConnection(): Promise<boolean>;
    listSources(params?: connector_list_params): Promise<SourceRef[]>;
    fetchSource(ref: SourceRef): Promise<connector_fetch_result>;
    sync(params: connector_sync_params): AsyncIterable<ConnectorSyncItem>;
    getCursor(): Promise<SyncCursor | null>;
    setCursor(cursor: SyncCursor): Promise<void>;
    mapToHydrograph(item: ConnectorSyncItem, context: connector_map_context): Promise<HydrographImportPlan>;
}

export type connector_factory = (config?: connector_config) => Connector;
```

### Core Architecture Module: `src/core/connectors/connector_ingest.ts`
```
/*
*      __                      __  ___
*     / /   ____  ____  ____ _/  |/  /__  ____ ___  ____  _______  __
*    / /   / __ \/ __ \/ __ `/ /|_/ / _ \/ __ `__ \/ __ \/ ___/ / / /
*   / /___/ /_/ / / / / /_/ / /  / /  __/ / / / / / /_/ / /  / /_/ /
*  /_____/\____/_/ /_/\__, /_/  /_/\___/_/ /_/ /_/\____/_/   \__, /
                     /____/                                 /____/
 *
 *  cavira oss (c) 2026  -  nullure (c) 2026
 *  ----------------------------------------------------------
 *  file  : src/core/connectors/connector_ingest.ts
 *  usage : implements the LongMemory connector ingest component
 */


import type { long_memory } from '../create_memory.js';
import type { Connector } from './connector.js';
import { public_permission, type connector_permission } from './permission.js';
import { empty_cursor, type SyncCursor } from './sync_cursor.js';
import type { ConnectorSyncItem, HydrographImportPlan } from './source_event.js';

export type connector_sync_options = {
    mode?: 'full' | 'incremental';
    dry_run?: boolean;
    retry_failed?: number;
    default_permission?: connector_permission;
    signal?: AbortSignal;
    now?: () => number;
    transform_plan?: (plan: HydrographImportPlan, item: ConnectorSyncItem) => HydrographImportPlan | Promise<HydrographImportPlan>;
};

export type connector_sync_report = {
    connector_id: string;
    mode: 'full' | 'incremental';
    dry_run: boolean;
    discovered: number;
    created: number;
    updated: number;
    deleted: number;
    unchanged: number;
    permission_changed: number;
    moved: number;
    renamed: number;
    applied_plans: number;
    node_ids: string[];
    edge_ids: string[];
    world_ids: string[];
    plans: HydrographImportPlan[];
    failures: Array<{ item_id: string; attempts: number; message: string }>;
    cursor: SyncCursor;
    started_at: number;
    completed_at: number;
};

// memory needs only applyImportPlan, so a caller can observe each import the sync applies.
export async function sync_connector(connector: Connector, memory: Pick<long_memory, 'applyImportPlan'>, options: connector_sync_options = {}): Promise<connector_sync_report> {
    const now = options.now ?? Date.now;
    const started_at = now();
    const mode = options.mode ?? 'incremental';
    const cursor = mode === 'full' ? empty_cursor(connector.id, started_at) : await connector.getCursor() ?? empty_cursor(connector.id, started_at);
    const report: connector_sync_report = {
        connector_id: connector.id, mode, dry_run: options.dry_run ?? false, discovered: 0,
        created: 0, updated: 0, deleted: 0, unchanged: 0, permission_changed: 0, moved: 0, renamed: 0,
        applied_plans: 0, node_ids: [], edge_ids: [], world_ids: [], plans: [], failures: [], cursor,
        started_at, completed_at: started_at,
    };
    const retries = Math.max(0, options.retry_failed ?? 2);
    for await (const item of connector.sync({ mode, cursor, signal: options.signal })) {
        options.signal?.throwIfAborted();
        report.discovered++;
        report[item.event]++;
        if (item.event === 'unchanged') continue;
        const previous = cursor.items[item.external_id] ?? null;
        let last: unknown;
        let plan: HydrographImportPlan | null = null;
        for (let attempt = 1; attempt <= retries + 1; attempt++) {
            try {
                if (!plan) {
                    const mapped = await connector.mapToHydrograph(item, {
                        connector_id: connector.id,
                        source_type: connector.source_type,
                        now: now(),
                        previous: previous ? { checksum: previous.checksum, node_ids: previous.node_ids, version: previous.version } : null,
                        default_permission: options.default_permission ?? public_permission(),
                    });
                    plan = options.transform_plan ? await options.transform_plan(mapped, item) : mapped;
                    report.plans.push(plan);
                }
                if (!report.dry_run) {
                    const applied = await memory.applyImportPlan(plan);
                    report.applied_plans++;
                    report.node_ids.push(...applied.node_ids);
                    report.edge_ids.push(...applied.edge_ids);
                    report.world_ids.push(...applied.world_ids);
                    cursor.items[item.external_id] = {
                        checksum: plan.checksum,
                        version: item.document?.version ?? item.ref.version ?? plan.checksum,
                        node_ids: applied.node_ids,
                        synced_at: now(),
                        deleted: item.event === 'deleted',
                    };
                    cursor.position = item.id;
                    cursor.updated_at = now();
                    await connector.setCursor(cursor);
                }
                last = null;
                break;
            } catch (error) {
                last = error;
            }
        }
        if (last) report.failures.push({ item_id: item.id, attempts: retries + 1, message: last instanceof Error ? last.message : String(last) });
    }
    report.completed_at = now();
    return report;
}
```

### Core Architecture Module: `src/core/connectors/connector_registry.ts`
```
/*
*      __                      __  ___
*     / /   ____  ____  ____ _/  |/  /__  ____ ___  ____  _______  __
*    / /   / __ \/ __ \/ __ `/ /|_/ / _ \/ __ `__ \/ __ \/ ___/ / / /
*   / /___/ /_/ / / / / /_/ / /  / /  __/ / / / / / /_/ / /  / /_/ /
*  /_____/\____/_/ /_/\__, /_/  /_/\___/_/ /_/ /_/\____/_/   \__, /
                     /____/                                 /____/
 *
 *  cavira oss (c) 2026  -  nullure (c) 2026
 *  ----------------------------------------------------------
 *  file  : src/core/connectors/connector_registry.ts
 *  usage : implements the LongMemory connector registry component
 */


import type { Connector, connector_config, connector_factory } from './connector.js';

export class ConnectorRegistry {
    private readonly factories = new Map<string, connector_factory>();

    register(id: string, factory: connector_factory): this {
        if (this.factories.has(id)) throw new Error(`connector already registered: ${id}`);
        this.factories.set(id, factory);
        return this;
    }

    has(id: string): boolean {
        return this.factories.has(id);
    }

    list(): string[] {
        return [...this.factories.keys()].sort();
    }

    load(id: string, config: connector_config = {}): Connector {
        const factory = this.factories.get(id);
        if (!factory) throw new Error(`unknown connector: ${id}`);
        return factory(config);
    }
}
```

### Core Architecture Module: `src/core/connectors/index.ts`
```
/*
*      __                      __  ___
*     / /   ____  ____  ____ _/  |/  /__  ____ ___  ____  _______  __
*    / /   / __ \/ __ \/ __ `/ /|_/ / _ \/ __ `__ \/ __ \/ ___/ / / /
*   / /___/ /_/ / / / / /_/ / /  / /  __/ / / / / / /_/ / /  / /_/ /
*  /_____/\____/_/ /_/\__, /_/  /_/\___/_/ /_/ /_/\____/_/   \__, /
                     /____/                                 /____/
 *
 *  cavira oss (c) 2026  -  nullure (c) 2026
 *  ----------------------------------------------------------
 *  file  : src/core/connectors/index.ts
 *  usage : implements the LongMemory index component
 */


export * from './connector.js';
export * from './connector_registry.js';
export * from './sync_cursor.js';
export * from './source_document.js';
export * from './source_event.js';
export * from './permission.js';
export * from './rate_limit.js';
export * from './connector_ingest.js';
export * from './provenance_mapper.js';
```

### Core Architecture Module: `src/core/connectors/permission.ts`
```
/*
*      __                      __  ___
*     / /   ____  ____  ____ _/  |/  /__  ____ ___  ____  _______  __
*    / /   / __ \/ __ \/ __ `/ /|_/ / _ \/ __ `__ \/ __ \/ ___/ / / /
*   / /___/ /_/ / / / / /_/ / /  / /  __/ / / / / / /_/ / /  / /_/ /
*  /_____/\____/_/ /_/\__, /_/  /_/\___/_/ /_/ /_/\____/_/   \__, /
                     /____/                                 /____/
 *
 *  cavira oss (c) 2026  -  nullure (c) 2026
 *  ----------------------------------------------------------
 *  file  : src/core/connectors/permission.ts
 *  usage : implements the LongMemory permission component
 */


import type { Contract, SourcePermission } from '../types/contract.js';

export type connector_permission = SourcePermission & {
    inherited: boolean;
    raw: Record<string, unknown>;
};

export const public_permission = (): connector_permission => ({
    scope: 'public', user_ids: [], team_ids: [], project_ids: [], source_id: null, inherited: false, raw: {},
});

export function permission_contract(permission: connector_permission): Partial<Contract> {
    return {
        privacy_level: permission.scope === 'public' ? 'public' : 'private',
        source_permission: {
            scope: permission.scope,
            user_ids: [...permission.user_ids],
            team_ids: [...permission.team_ids],
            project_ids: [...permission.project_ids],
            source_id: permission.source_id,
        },
    };
}
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #215** (2026-10-18): **[BUG] Saved memories cannot be found after the MCP server restarts**
  *Symptoms*: ### What happened?  ## Description  The MCP memory server can save a memory for a specific tenant and user, but it does not retain that scope when it is restarted.  The memory remains in the database, but the restarted server searches under a default tenant and user. This makes the memory appear to be missing even though it was saved successfully.  ## Impact  Existing memories appear to be lost after a server restart. Callers may create duplicate memories or make decisions without relevant context.  ### Steps to Reproduce  1. From the LongMemory project directory, start the MCP server with the database location but without specifying a tenant or user:      ```bash     LONGMEMORY_MCP_HTTP=true \     LONGMEMORY_DB_PATH=./longmemory.db \     pnpm start     ```  2. Connect to the MCP server and save a memory for a named tenant and user.  3. Confirm that the memory can be retrieved successfully.  4. Stop the MCP server.  5. Start it again with the same command from step 1.  6. Search for the memory again.  ## Observed Result  The server reports that the memory cannot be found.  The memory is still present in the database, but the server is searching under its default tenant and user instead of the account where the memory was saved.  ## Expected Result  The server should use the intended tenant and user when it starts, so memories remain available after a restart.  ## Proposed Fix  Have the MCP server read the configured tenant and user values during startup and use them as its me

- **Issue #192** (2026-10-18): **[BUG] `add_hsg_memory` silently discards unrelated memories on a simhash collision**
  *Symptoms*: ### What happened?  The write-path dedup in `add_hsg_memory` treats a simhash table hit as proof of a duplicate. It returns the existing memory's id with `deduplicated: true` and never stores the new content. The simhash carries far less entropy than its nominal 64 bits, so unrelated memories share a hash routinely and are silently dropped. I expected two unrelated sentences to produce two memories but what actually happens is that the second one is discarded, and the caller receives an id and no error.  I found that there are three compounding causes.  **1. The 64-bit simhash is at most 32 bits.** In `compute_simhash`, each token hash `h` is a 32-bit integer, but the bit loop runs `i` from 0 to 63 testing `h & (1 << i)`. JavaScript takes the shift count mod 32, so `(1 << 35) === (1 << 3)` is true. As a result, `vec[32..63]` exactly mirrors `vec[0..31]`, and every hash the function emits has identical 16-character halves.  **2. The surviving 32 bits are mostly dead.** Token hashes are `h * 31 + c` over short stemmed tokens, so the high bits are rarely reached, and the sign-threshold nibble packing (`vec[i] > 0`) zeroes most of what remains. Real hashes look like `c0600000c0600000`. Feeding 4,000 distinct generated sentences through `compute_simhash` yields about 2,300 distinct hashes, roughly 11 bits of observed width. I can share the measurement script if useful.  **3. The dedup check treats a hash match as identity, and its collision test is dead code.** The lookup is exact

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

### Incident Patch 1: `9ec666cd` (2026-11-30)
**Commit Message**: fix(project): serialize writes to a project's state

A project manager reads its state when a write starts (the prior event
on the topic, the node to supersede, the event time) and updates the
state and summary when the write finishes. Two writes to one manager
at once both read the same prior state, and their updates land in
completion order, while a replay of the store applies events in the
order of their times. A slow write that started first, for example one
waiting on its embedding, so left a kept summary, decision list or
open-task list that a restarted server did not reproduce. Legacy-mode
MCP keeps one manager for the life of the server, so this showed there.

Every write to a manager's state now runs in one queue per manager:
createProject, openProject, ingestProjectEvent, linkSourceToProject,
importSession, createSkill, bindSkill, archiveSkill, registerAsset,
governAsset, and the recording step of syncProjectSource. A write takes
its event time, reads the prior event and picks what it supersedes only
in its turn, after the earlier writes settle. A write that another
write of the same manager calls, such as the asset a new skill
registers, runs inline instead of waiting fo

**File**: `CHANGELOG.md` (modified, +22/-0)
```diff
@@ -56,6 +56,28 @@ the end of this file for historical context.
 
 ### Fixes
 
+- Two writes to one project at the same time, such as two MCP calls, could
+  each read the project's state before the other finished, so the kept
+  summary, decisions and tasks could differ from what a restarted server
+  reports. Writes to one project's state now run one at a time. An event
+  ingest takes its place in call order and computes its embedding while it
+  waits, so simultaneous saves still embed in parallel; the new
+  `embedImportContent` and the optional `vector` of a planned node let a
+  caller embed before it builds an import plan. A connector sync fetches and
+  imports its source outside that queue and waits only to record what it
+  wrote, so saves during a sync do not wait for it; syncs through one
+  connector run one at a time, in call order. An implementation of the
+  `long_memory` interface outside this package must add
+  `embedImportContent`, which a project manager calls for every event ingest.
+- A connector sync that failed part way, after the store applied some of its
+  items and the connector's cursor advanced past them, left those items out of
+  the project state a server keeps, so `longmemory_code_graph` and
+  `longmemory_report_conflicts` missed them until a restart and the next sync
+  skipped them as unchanged. The sync now records what the store applied
+  before it reports the error.
+- Two overlapping first `longmemory_sync_connector` calls for one connector
+  could link it twice, listing it twice in `linked_sources`. The tool now
+  uses the new `linkSourceIfAbsent`, so both calls succeed and link it once.
 - A project's state kept every connector sync report with the import plans
   of every item the sync mapped, so a server that keeps project state, such
   as legacy-mode MCP, grew with each `longmemory_sync_connector` call, dry
```

**File**: `docs/project-memory.md` (modified, +2/-0)
```diff
@@ -127,6 +127,8 @@ Source-backed facts become exocortex nodes. Agent guesses and working interpreta
 
 Project updates are immutable revisions. Architecture, decisions, requirements, goals, tasks, conventions, deployments, agent state, and code facts supersede the prior node for the same topic. Independent assertions can set `replace_current: false`; conflicting claims then create executable `contradicts` edges instead of pretending one source is correct.
 
+Writes to one project manager run one at a time. Event ingests, connector links, session imports, skill and asset changes, and the recording of a finished connector sync each wait until earlier writes to that manager finish, so each write supersedes the version the previous one left. For events that take their time when they are written, the summary the manager keeps matches what a replay of the store builds; an event given an earlier `at` is placed by that time on replay. Reads do not wait. An event ingest takes its place in the queue when it is called and computes its embedding while it waits, so simultaneous ingests embed in parallel and still apply in call order. Session imports and skill and asset changes embed during their turn, since they first check the project's sessions or read the stored version. A connector sync fetches, maps, embeds and imports its source's items before it waits, since that reads only the link and the project's worlds, not its events, so writes made during a sync do not wait for its fetch; its turn then records the nodes it wrote, the sync times and the source's asset. A sync that fails part way still records, in its turn, the nodes the store applied before the failure, which the connector's cursor already lists, and then reports the error. Syncs through one connector run one at a time, in call order, since each starts from the cursor the one before it left. Linking a connector connects to its source before it waits; `linkSourceIfAbsent` links a connector only when the project does not link it yet, so overlapping first syncs of one connector all succeed and link it once.
+
 ## Decisions
 
 Decision events preserve:
```

**File**: `src/core/connectors/connector_ingest.ts` (modified, +2/-1)
```diff
@@ -52,7 +52,8 @@ export type connector_sync_report = {
     completed_at: number;
 };
 
-export async function sync_connector(connector: Connector, memory: long_memory, options: connector_sync_options = {}): Promise<connector_sync_report> {
+// memory needs only applyImportPlan, so a caller can observe each import the sync applies.
+export async function sync_connector(connector: Connector, memory: Pick<long_memory, 'applyImportPlan'>, options: connector_sync_options = {}): Promise<connector_sync_report> {
     const now = options.now ?? Date.now;
     const started_at = now();
     const mode = options.mode ?? 'incremental';
```

**File**: `src/core/connectors/source_event.ts` (modified, +2/-0)
```diff
@@ -83,6 +83,8 @@ export type planned_node = {
     grounding_source: GroundingSource;
     metadata: Record<string, unknown>;
     conflict_behavior?: 'auto' | 'supersede' | 'contradict' | 'none';
+    // The content's vector from long_memory.embedImportContent; applyImportPlan embeds the content when it is absent.
+    vector?: number[] | null;
 };
 
 export type planned_edge = {
```

**File**: `src/core/create_memory.ts` (modified, +16/-6)
```diff
@@ -172,6 +172,10 @@ export interface long_memory {
     getStats(): Promise<memory_stats>;
     recallMultilingual(query: crosslingual_recall_query): Promise<crosslingual_recall_result>;
     applyImportPlan(plan: HydrographImportPlan): Promise<hydrograph_import_result>;
+    // The vector applyImportPlan stores for a planned node with this content: the same provider,
+    // fallback and cache, and the same errors on a closed or read-only store. Passing it as the
+    // node's `vector` lets a caller embed before it builds the plan.
+    embedImportContent(content: string): Promise<number[] | null>;
     runDecay(params?: decay_cycle_params): Promise<decay_cycle_result>;
     reinforce(id: string, params?: reinforcement_params): Promise<HydroNode>;
     close(): Promise<void>;
@@ -311,6 +315,12 @@ export function create_memory(config: memory_config = {}): long_memory {
     const ensure_open = () => {
         if (closed) throw new Error('longmemory instance is closed');
     };
+    const assert_importable = () => {
+        ensure_open();
+        if (config.readonly === true) throw new Error('connector import is unavailable in readonly mode');
+    };
+    const embed_import_content = (content: string) =>
+        embed(cfg.embedding_provider, multilingual_embeddings, embedding_cache, content, detect_language(content).language ?? cfg.default_language, 'document');
     const deps = () => ({
         index: engine.index,
         world_graph: engine.worlds,
@@ -549,8 +559,7 @@ export function create_memory(config: memory_config = {}): long_memory {
             });
         },
         async applyImportPlan(plan) {
-            ensure_open();
-            if (config.readonly === true) throw new Error('connector import is unavailable in readonly mode');
+            assert_importable();
             if (!plan.connector_id || !plan.source_type || !plan.sync_item_id) throw new Error('connector plan identity is required');
             for (const node of plan.nodes_to_create) {
                 if (!node.source_type || !node.external_id || !node.recorded_at || !node.provenance) {
@@ -559,10 +568,7 @@ export function create_memory(config: memory_config = {}): long_memory {
             }
             // The import transaction is synchronous, so embed before entering it, as ingest() does.
             const vectors = new Map<(typeof plan.nodes_to_create)[number], number[] | null>();
-            for (const node of plan.nodes_to_create) {
-                const language = detect_language(node.content).language ?? cfg.default_language;
-                vectors.set(node, await embed(cfg.embedding_provider, multilingual_embeddings, embedding_cache, node.content, language, 'document'));
-            }
+            for (const node of plan.nodes_to_create) vectors.set(node, node.vector !== undefined ? node.vector : await embed_import_content(node.content));
             return import_transaction().run(() => {
                 const before_nodes = new Set(engine.graph.node_list().map((node) => node.id));
                 const before_edges = new Set(engine.graph.edge_list().map((edge) => edge.id));
@@ -769,6 +775,10 @@ export function create_memory(config: memory_config = {}): long_memory {
                 };
             });
         },
+        async embedImportContent(content) {
+            assert_importable();
+            return embed_import_content(content);
+        },
         async runDecay(params = {}) {
             ensure_open();
             if (config.readonly === true) throw new Error('decay maintenance is unavailable in readonly mode');
```

**File**: `src/core/project/project_ingest.ts` (modified, +56/-15)
```diff
@@ -32,7 +32,7 @@ const event_world: Record<project_event['kind'], project_world_kind> = {
 
 const replace_by_default = new Set<project_event['kind']>(['architecture', 'decision', 'requirement', 'goal', 'constraint', 'task', 'preference', 'convention', 'deployment', 'agent_state', 'code_fact', 'skill', 'asset']);
 
-const event_plan = (project: ProjectWorld, state: project_state, event: project_event, at: number): { plan: HydrographImportPlan; event_id: string; node_id: string } => {
+const event_plan = (project: ProjectWorld, state: project_state, event: project_event, at: number, vector?: number[] | null): { plan: HydrographImportPlan; event_id: string; node_id: string } => {
     const topic = event.topic ?? event.kind;
     const event_id = event.id ?? `project-event:${hash_canonical([project.project_id, event.kind, topic, event.text, at]).slice(0, 24)}`;
     const checksum = event.checksum ?? hash_canonical([event.text, event.metadata ?? {}, event.commit ?? null, event.file_path ?? null]);
@@ -105,6 +105,7 @@ const event_plan = (project: ProjectWorld, state: project_state, event: project_
             citation: { source_type: event.source_type ?? 'project_fact', external_id: event.external_id ?? event_id, url: event.url ?? null, repo: event.repo ?? null, branch: event.branch ?? null, commit: event.commit ?? null, file_path: event.file_path ?? null, line_start: event.line_start ?? null, line_end: event.line_end ?? null, checksum },
         },
         conflict_behavior: (event.replace_current ?? replace_by_default.has(event.kind)) ? 'none' : 'contradict',
+        vector,
     };
     const current = state.current_by_topic.get(`${event.kind}:${topic}`);
     // An identical event in the same millisecond plans the current node itself, which it must not supersede.
@@ -128,9 +129,10 @@ const event_plan = (project: ProjectWorld, state: project_state, event: project_
     return { plan, event_id, node_id: node.id };
 };
 
-export async function ingest_project_event(memory: long_memory, project: ProjectWorld, state: project_state, event: project_event): Promise<string> {
+// vector, when given, is memory.embedImportContent(event.text), computed before the call.
+export async function ingest_project_event(memory: long_memory, project: ProjectWorld, state: project_state, event: project_event, vector?: number[] | null): Promise<string> {
     const at = event.at ?? Date.now();
-    const built = event_plan(project, state, event, at);
+    const built = event_plan(project, state, event, at, vector);
     await memory.applyImportPlan(built.plan);
     // The node id hashes the event and its time, so an identical event in the same millisecond
     // plans the node the first one created, and the import reuses it instead of creating one.
@@ -179,21 +181,60 @@ export function scope_connector_plan(project: ProjectWorld, link: project_source
     };
 }
 
-export async function sync_project_source(memory: long_memory, project: ProjectWorld, state: project_state, link: project_source_link, options: connector_sync_options = {}): Promise<connector_sync_report> {
-    const report = await sync_connector(link.connector, memory, {
-        ...options,
-        default_permission: project_permission(project.project_id),
-        transform_plan: (plan) => scope_connector_plan(project, link, plan),
-    });
-    state.record_sync(report);
-    link.last_synced_at = report.completed_at;
-    project.updated_at = report.completed_at;
-    for (const id of report.node_ids) {
+// What an import of a linked source left in the store: the ids of the nodes its plans created,
+// collected from the store as it applied each plan, and the sync's report, or the error that
+// stopped the import part way, after some plans may already have been applied.
+export type project_source_import =
+    | { ok: true; report: connector_sync_report; node_ids: string[] }
+    | { ok: false; error: unknown; node_ids: string[] };
+
+// Fetches the link's source and maps its changed items, scoped to the project; unless the sync is a
+// dry run, imports them into the store and advances the connector's cursor. It reads only the link
+// and the project's id and worlds, and changes no project state; record_project_sync records the
+// result, whether the import finished or failed.
+export async function import_project_source(memory: long_memory, project: ProjectWorld, link: project_source_link, options: connector_sync_options = {}): Promise<project_source_import> {
+    const node_ids: string[] = [];
+    const store = {
+        applyImportPlan: async (plan: HydrographImportPlan) => {
+            const applied = await memory.applyImportPlan(plan);
+            node_ids.push(...applied.node_ids);
+            return applied;
+        },
+    };
+    try {
+        const report = await sync_connector(link.connector, store, {
+            ...options,
+            default_permission: project_permission(project.project_id),
+            transform_plan: (plan)
```

**File**: `src/core/project/project_memory.test.ts` (modified, +418/-2)
```diff
@@ -13,13 +13,15 @@
  */
 
 import assert from 'node:assert/strict';
-import { mkdtempSync, rmSync } from 'node:fs';
+import { mkdtempSync, rmSync, writeFileSync } from 'node:fs';
 import { tmpdir } from 'node:os';
 import { join } from 'node:path';
 import test from 'node:test';
+import { default_connector_registry } from '../../connectors/registry.js';
+import { ConnectorRegistry } from '../connectors/connector_registry.js';
 import { public_permission } from '../connectors/permission.js';
 import type { SourceDocument } from '../connectors/source_document.js';
-import { createMemory } from '../create_memory.js';
+import { createMemory, type long_memory } from '../create_memory.js';
 import { project_memory } from './project_memory.js';
 import { project_state, type project_event } from './project_state.js';
 
@@ -145,6 +147,220 @@ test('the project summary an ingest keeps equals the summary a replay of the sam
     await memory.close();
 });
 
+// Holds the next import into memory until a later import has finished, as a slow embedding would,
+// so the write that started first finishes last. A later write that waits for the held one, as a
+// serialized write does, cannot finish first, so the hold also ends after 200 ms. Returns the log
+// of import starts and ends, each named by the kind of project event it writes.
+const hold_next_import = (memory: long_memory): string[] => {
+    const imports: string[] = [];
+    const original = memory.applyImportPlan.bind(memory);
+    let release = () => { };
+    const released = new Promise<void>((resolve) => { release = resolve; });
+    let held = false;
+    memory.applyImportPlan = async (plan) => {
+        const kind = String(plan.nodes_to_create[0]?.metadata.project_event_kind ?? plan.sync_item_id);
+        imports.push(`start ${kind}`);
+        if (!held) {
+            held = true;
+            const timer = setTimeout(release, 200);
+            await released;
+            clearTimeout(timer);
+        }
+        const result = await original(plan);
+        imports.push(`end ${kind}`);
+        release();
+        return result;
+    };
+    return imports;
+};
+
+const replayed_summary = async (memory: long_memory) => {
+    const config = { tenant_id: 'default', project_id: 'release', name: 'Release' };
+    const { created_at: _created, updated_at: _updated, ...summary } = await new project_memory({ memory, ...config }).openProject(config);
+    return summary;
+};
+
+const kept_summary = (manager: project_memory) => {
+    const { created_at: _created, updated_at: _updated, ...summary } = manager.getProject('release');
+    return summary;
+};
+
+test('overlapping writes to one project run one at a time, in the order a replay of the store uses', async () => {
+    const memory = createMemory({ store: 'memory' });
+    const config = { tenant_id: 'default', project_id: 'release', name: 'Release' };
+    const manager = new project_memory({ memory, ...config });
+    await manager.createProject(config);
+    await manager.ingestProjectEvent('release', { kind: 'decision', text: 'Seed decision.', topic: 'seed' });
+    await manager.ingestProjectEvent('release', { kind: 'task', text: 'Ship v2', topic: 'Ship v2', status: 'open' });
+
+    const decisions = hold_next_import(memory);
+    await Promise.all([
+        manager.ingestProjectEvent('release', { kind: 'decision', text: 'Slow decision A.', topic: 'a' }),
+        manager.ingestProjectEvent('release', { kind: 'decision', text: 'Fast decision B.', topic: 'b' }),
+    ]);
+    assert.deepEqual(decisions, ['start decision', 'end decision', 'start decision', 'end decision'], 'the second write must start its import only after the first one finished');
+    assert.deepEqual(kept_summary(manager).current_decisions, ['Seed decision.', 'Slow decision A.', 'Fast decision B.']);
+    assert.deepEqual(kept_summary(manager), await replayed_summary(memory));
+
+    hold_next_import(memory);
+    await Promise.all([
+        manager.ingestProjectEvent('release', { kind: 'task', text: 'Ship v2', topic: 'Ship v2', status: 'completed' }),
+        manager.ingestProjectEvent('release', { kind: 'task', text: 'Ship v2', topic: 'Ship v2', status: 'open' }),
+    ]);
+    assert.deepEqual(kept_summary(manager).open_tasks, ['Ship v2'], 'the task reopened after it was completed');
+    assert.deepEqual(kept_summary(manager), await replayed_summary(memory));
+    await memory.close();
+});
+
+test('a write that calls another write of the same manager runs it inline, and a concurrent write waits for the whole outer write', { timeout: 30_000 }, async () => {
+    const memory = createMemory({ store: 'memory' });
+    const config = { tenant_id: 'default', project_id: 'release', name: 'Release' };
+    const manager = new project_memory({ memory, ...config });
+    await manager.createProject(config);
+
+    // createSkill writes the skill event, then registers its asset, which writes an asset event.
+    const imports 
```

**File**: `src/core/project/project_memory.ts` (modified, +193/-108)
```diff
@@ -13,6 +13,7 @@
  */
 
 
+import { AsyncLocalStorage } from 'node:async_hooks';
 import { create_memory, type memory_explanation, type long_memory } from '../create_memory.js';
 import type { World } from '../types/world.js';
 import type { Connector, connector_config } from '../connectors/connector.js';
@@ -22,7 +23,7 @@ import type { HydrographImportPlan } from '../connectors/source_event.js';
 import { default_connector_registry } from '../../connectors/registry.js';
 import { get_project_context_packet, type project_context_packet } from './project_context.js';
 import { get_project_decisions, type project_decision } from './project_decisions.js';
-import { ingest_project_event, sync_project_source } from './project_ingest.js';
+import { import_project_source, ingest_project_event, record_project_sync } from './project_ingest.js';
 import { recall_project_memory, type project_recall_mode, type project_recall_query, type project_recall_result } from './project_recall.js';
 import { project_state, type project_event, type project_source_link } from './project_state.js';
 import { get_project_tasks, type project_task } from './project_tasks.js';
@@ -99,13 +100,25 @@ const empty_project = (config: project_config, contract: ProjectMemoryContract,
     updated_at: at,
 });
 
+// The project managers whose write section the current asynchronous call runs inside.
+const write_sections = new AsyncLocalStorage<ReadonlySet<project_memory>>();
+
+// Runs work once tail settles. Returns work's result and the queue's next tail, which settles with
+// it but holds neither its value nor its error, so a queue keeps no finished result alive.
+const run_after = <T>(tail: Promise<void>, work: () => Promise<T>): [Promise<T>, Promise<void>] => {
+    const run = tail.then(work);
+    return [run, run.then(() => undefined, () => undefined)];
+};
+
 export class project_memory {
     readonly memory: long_memory;
     readonly connector_registry: ConnectorRegistry;
     private readonly states = new Map<string, project_state>();
     private readonly owns_memory: boolean;
     private readonly max_context_tokens: number;
     private readonly readonly: boolean;
+    private writes: Promise<void> = Promise.resolve();
+    private readonly connector_syncs = new WeakMap<Connector, Promise<void>>();
 
     constructor(config: project_memory_config) {
         this.memory = config.memory ?? create_memory({
@@ -121,115 +134,130 @@ export class project_memory {
         this.readonly = config.readonly ?? false;
     }
 
-    async createProject(config: project_config): Promise<ProjectWorld> {
-        if (this.states.has(config.project_id)) return this.states.get(config.project_id)!.project;
-        const at = config.created_at ?? Date.now();
-        const contract = { ...default_project_contract(), ...(config.contract ?? {}) };
-        let worlds = await this.memory.listWorlds();
-        const existing = worlds.some((world) => world.metadata.project_id === config.project_id && world.metadata.hierarchy === 'project');
-        if (!existing) {
-            if (this.readonly) throw new Error(`project hierarchy does not exist and the memory is read-only: ${config.project_id}`);
-            const plan: HydrographImportPlan = {
-                connector_id: `project:${config.project_id}`,
-                source_type: 'project_system',
-                sync_item_id: `project-create:${config.project_id}`,
-                recorded_at: at,
-                nodes_to_create: [],
-                edges_to_create: [],
-                worlds_to_create: project_hierarchy(config, contract, at),
-                entities_to_resolve: [],
-                grounding_refs: [],
-                contracts: [],
-                provenance: [],
-                deletion_or_supersession_actions: [],
-                checksum: `project:${config.project_id}:${at}`,
-                warnings: [],
-            };
-            await this.memory.applyImportPlan(plan);
-            worlds = await this.memory.listWorlds();
-        }
-        return this.build_state(config, contract, at, worlds, !this.readonly);
+    createProject(config: project_config): Promise<ProjectWorld> {
+        return this.serialized(async () => {
+            if (this.states.has(config.project_id)) return this.states.get(config.project_id)!.project;
+            const at = config.created_at ?? Date.now();
+            const contract = { ...default_project_contract(), ...(config.contract ?? {}) };
+            let worlds = await this.memory.listWorlds();
+            const existing = worlds.some((world) => world.metadata.project_id === config.project_id && world.metadata.hierarchy === 'project');
+            if (!existing) {
+                if (this.readonly) throw new Error(`project hierarchy does not exist and the memory is read-only: ${config.project_id}`);
+                const plan: HydrographImportPlan = {
+                    connector_id: `project:${config.project_id}
```

---

### Incident Patch 2: `bf7bc04a` (2026-11-30)
**Commit Message**: fix(project): keep one sync report per connector, without its plans

A project's state appended every connector sync report to sync_reports,
and a report carries the import plan of every item the sync mapped, with
the item's full content. Nothing reads the field. A server that keeps a
project's state, as legacy-mode MCP does for its whole life, so grew
with each longmemory_sync_connector call; a dry run, the tool's default,
maps the whole source again each time without advancing the cursor, so
repeated dry runs kept the whole source once per call.

project_state.record_sync now keeps each connector's latest report, by
the report's connector_id, with plans left out, in place of the earlier
one. The field and its type stay as they were. The sync still returns
the full report, plans included, so the MCP reply is unchanged.

Tests: a core test syncs one connector five times as dry runs and checks
that every sync returns its three plans while the project state keeps
one report, the latest, with no plans. An HTTP test does the same
through MCP in legacy and in control mode and checks every project state
the server kept.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

**File**: `CHANGELOG.md` (modified, +5/-0)
```diff
@@ -56,6 +56,11 @@ the end of this file for historical context.
 
 ### Fixes
 
+- A project's state kept every connector sync report with the import plans
+  of every item the sync mapped, so a server that keeps project state, such
+  as legacy-mode MCP, grew with each `longmemory_sync_connector` call, dry
+  runs included. The state now keeps only each connector's latest report,
+  without its plans; the sync still returns them.
 - The project summary (`longmemory://project/{project_id}/summary`) kept a
   task in `open_tasks` after `longmemory_update_task_state` marked it
   `completed`, `resolved` or `stale`, until the server restarted. A finished
```

**File**: `docs/project-memory.md` (modified, +1/-1)
```diff
@@ -201,7 +201,7 @@ const report = await projects.syncProjectSource("longmemory", "github", {
 
 Before application, every connector plan is namespaced with the project ID. Top-level source worlds attach under the project repository, document, issue, or deployment world. Node IDs, plan keys, edge keys, permissions, provenance, and metadata are project-scoped. The same external connector can therefore be linked to multiple projects without collisions or leakage.
 
-Connector cursors and checksums provide incremental sync. The project records linked source refs and sync reports. Use `setProjectSourceRef` when a repository branch/commit advances.
+Connector cursors and checksums provide incremental sync. The project records linked source refs and each connector's latest sync report, without its plans, which the sync returns. Use `setProjectSourceRef` when a repository branch/commit advances.
 
 ## Code memory and freshness
 
```

**File**: `src/core/project/project_ingest.ts` (modified, +1/-1)
```diff
@@ -185,7 +185,7 @@ export async function sync_project_source(memory: long_memory, project: ProjectW
         default_permission: project_permission(project.project_id),
         transform_plan: (plan) => scope_connector_plan(project, link, plan),
     });
-    state.sync_reports.push(report);
+    state.record_sync(report);
     link.last_synced_at = report.completed_at;
     project.updated_at = report.completed_at;
     for (const id of report.node_ids) {
```

**File**: `src/core/project/project_memory.test.ts` (modified, +34/-1)
```diff
@@ -17,9 +17,11 @@ import { mkdtempSync, rmSync } from 'node:fs';
 import { tmpdir } from 'node:os';
 import { join } from 'node:path';
 import test from 'node:test';
+import { public_permission } from '../connectors/permission.js';
+import type { SourceDocument } from '../connectors/source_document.js';
 import { createMemory } from '../create_memory.js';
 import { project_memory } from './project_memory.js';
-import type { project_event } from './project_state.js';
+import { project_state, type project_event } from './project_state.js';
 
 // better-sqlite3 refuses `readonly` on a temporary database, so the read-only store has to be a
 // file that already exists; the guard is what must stop the write, not the store error.
@@ -142,3 +144,34 @@ test('the project summary an ingest keeps equals the summary a replay of the sam
     assert.deepEqual(kept, rebuilt, 'the summary kept across ingests must equal the one a replay of the store builds');
     await memory.close();
 });
+
+// Three documents for the docs connector, so every sync maps three import plans.
+const release_documents: SourceDocument[] = [1, 2, 3].map((index) => ({
+    id: `release-note-${index}`, source_type: 'document', external_id: `release-note-${index}`, url: null, title: `Release note ${index}`, author: null,
+    created_at: 1_790_000_000_000, updated_at: 1_790_000_000_000, fetched_at: 1_790_000_000_000,
+    content: `# Release note ${index}\n\nThe release ships feature ${index}.\n`, metadata: {}, permissions: public_permission(), version: '1', checksum: `release-note-${index}-v1`,
+}));
+
+// A dry run maps every document again and never advances the cursor, so each one returns all
+// three plans; the project state, kept for the life of a server, must not keep each of them.
+test('repeated syncs of a connector keep only its latest report, without plans, in the project state', async (t) => {
+    const recorded = t.mock.method(project_state.prototype, 'record');
+    const memory = createMemory({ store: 'memory' });
+    const config = { tenant_id: 'default', project_id: 'release', name: 'Release' };
+    const manager = new project_memory({ memory, ...config });
+    await manager.createProject(config);
+    await manager.ingestProjectEvent('release', { kind: 'decision', text: 'Ship monthly.', topic: 'cadence' });
+    await manager.linkSourceToProject('release', { connector_id: 'docs', config: { documents: release_documents } });
+
+    const reports = [];
+    for (let sync = 0; sync < 5; sync++) reports.push(await manager.syncProjectSource('release', 'docs', { dry_run: true, now: () => 1_790_000_100_000 + sync }));
+    assert.deepEqual(reports.map((report) => report.plans.length), [3, 3, 3, 3, 3], 'each sync must still return the plans it mapped');
+
+    const states = [...new Set(recorded.mock.calls.map((call) => call.this))].filter((state) => state instanceof project_state);
+    assert.equal(states.length, 1, 'the manager keeps one state for the project');
+    const kept = states[0].sync_reports;
+    assert.deepEqual(kept.map((report) => ({ connector_id: report.connector_id, plans: report.plans.length })), [{ connector_id: 'docs', plans: 0 }],
+        'the state must keep one report for the connector, without its plans');
+    assert.equal(kept[0].started_at, reports[4].started_at, 'the report kept is the latest one');
+    await memory.close();
+});
```

**File**: `src/core/project/project_state.ts` (modified, +11/-0)
```diff
@@ -84,6 +84,7 @@ export class project_state {
     readonly nodes = new Map<string, project_node_record>();
     readonly current_by_topic = new Map<string, string>();
     readonly sources = new Map<string, project_source_link>();
+    // The latest sync report of each connector, by the report's connector_id, without its plans.
     readonly sync_reports: connector_sync_report[] = [];
     readonly code_nodes = new Set<string>();
     readonly decision_nodes = new Set<string>();
@@ -105,6 +106,16 @@ export class project_state {
 
     constructor(readonly project: ProjectWorld) { }
 
+    // Keeps report as its connector's latest, without the plans: the caller of the sync received
+    // them with the report, and they hold the content of every item the sync mapped, so keeping
+    // every report would grow the state with each sync for as long as the state is kept.
+    record_sync(report: connector_sync_report): void {
+        const kept = { ...report, plans: [] };
+        const prior = this.sync_reports.findIndex((item) => item.connector_id === report.connector_id);
+        if (prior < 0) this.sync_reports.push(kept);
+        else this.sync_reports[prior] = kept;
+    }
+
     record(node: HydroNode, event: project_event, event_id: string): void {
         const topic = event.topic ?? event.kind;
         this.nodes.set(node.id, { node_id: node.id, event_id, kind: event.kind, topic, text: event.text, status: event.status ?? null, at: event.at ?? node.temporal.recorded_at });
```

**File**: `src/server/mcp_sync_reports.test.ts` (added, +143/-0)
```diff
@@ -0,0 +1,143 @@
+/*
+*      __                      __  ___
+*     / /   ____  ____  ____ _/  |/  /__  ____ ___  ____  _______  __
+*    / /   / __ `/ __ `/ __ `/ /|_/ / _ \/ __ `__ \/ __ \/ ___/ / / /
+*   / /___/ /_/ / / / / /_/ / /  / /  __/ / / / / / /_/ / /  / /_/ /
+*  /_____/\____/_/ /_/\__, /_/  /_/\___/_/ /_/ /_/ /_/\____/_/   \__, /
+                     /____/                                 /____/
+ *
+ *  cavira oss (c) 2026  -  nullure (c) 2026
+ *  ----------------------------------------------------------
+ *  file  : src/server/mcp_sync_reports.test.ts
+ *  usage : verifies that repeated MCP connector syncs do not grow the project state a server keeps
+ */
+
+import assert from 'node:assert/strict';
+import { mkdtempSync, rmSync } from 'node:fs';
+import { createServer, type Server } from 'node:http';
+import type { AddressInfo } from 'node:net';
+import { tmpdir } from 'node:os';
+import { join } from 'node:path';
+import test, { type TestContext } from 'node:test';
+import { default_connector_registry } from '../connectors/registry.js';
+import { control_db } from '../control/control_db.js';
+import { public_permission } from '../core/connectors/permission.js';
+import type { SourceDocument } from '../core/connectors/source_document.js';
+import { project_state } from '../core/project/project_state.js';
+import { create_long_memory_app } from './app.js';
+import type { server_config } from './config.js';
+
+const api_key = 'test-key';
+
+const legacy_config = (directory: string): server_config => ({
+    host: '127.0.0.1',
+    port: 0,
+    api_key,
+    control_db_path: null,
+    mcp_http: true,
+    max_payload_size: 1_048_576,
+    rate_limit: { enabled: false, window_ms: 60_000, max_requests: 100 },
+    log_auth: false,
+    telemetry: false,
+    allowed_origins: [],
+    max_active_requests: 64,
+    embedding: null,
+    memory: { store: 'sqlite', db_path: join(directory, 'memory.db'), tenant_id: 'tenant-1', user_id: 'default', max_context_tokens: 2048 },
+});
+
+// A control-mode server whose one user, Alice, writes to her personal space with a token.
+const control_config = (directory: string): server_config => ({
+    ...legacy_config(directory),
+    api_key: null,
+    control_db_path: join(directory, 'control.db'),
+});
+
+const seed_alice = (path: string): string => {
+    const db = new control_db(path);
+    db.create_user({ id: 'alice', display_name: 'Alice' });
+    const token = db.create_token({ user_id: 'alice', label: 'alice' }).token;
+    db.close();
+    return token;
+};
+
+const listen = (server: Server): Promise<string> => new Promise((resolve) => {
+    server.listen(0, '127.0.0.1', () => resolve(`http://127.0.0.1:${(server.address() as AddressInfo).port}`));
+});
+
+// Three documents, so every sync of the connector maps three import plans.
+const release_documents: SourceDocument[] = [1, 2, 3].map((index) => ({
+    id: `release-note-${index}`, source_type: 'document', external_id: `release-note-${index}`, url: null, title: `Release note ${index}`, author: null,
+    created_at: 1_790_000_000_000, updated_at: 1_790_000_000_000, fetched_at: 1_790_000_000_000,
+    content: `# Release note ${index}\n\nThe release ships feature ${index}.\n`, metadata: {}, permissions: public_permission(), version: '1', checksum: `release-note-${index}-v1`,
+}));
+
+// The docs connector, connected to the three documents whatever configuration the sync passes.
+default_connector_registry.register('test_release_docs', () => {
+    const connector = default_connector_registry.load('docs');
+    const connect = connector.connect.bind(connector);
+    connector.connect = () => connect({ documents: release_documents });
+    return connector;
+});
+
+type sync_reply = { connector_id: string; dry_run: boolean; plans: unknown[]; started_at: number };
+
+// Syncs the connector into one project through MCP five times, each call its own HTTP request, and
+// checks every project state the server kept. longmemory_sync_connector is a dry run by default, so
+// each call maps all three documents again and returns their plans.
+const assert_syncs_keep_latest_report = async (t: TestContext, config: server_config, auth: Record<string, string>) => {
+    const recorded = t.mock.method(project_state.prototype, 'record');
+    const app = create_long_memory_app({ config });
+    const server = createServer(app.handler);
+    const base = await listen(server);
+    const tool = async (name: string, args: Record<string, unknown>) => {
+        const response = await fetch(`${base}/mcp`, {
+            method: 'POST',
+            headers: { 'content-type': 'application/json', accept: 'application/json, text/event-stream', ...auth },
+            body: JSON.stringify({ jsonrpc: '2.0', id: 1, method: 'tools/call', params: { name, arguments: args } }),
+        });
+        assert.equal(response.status, 200, `${name} returned HTTP ${response.status}`);
+        const text = await response.text();

```

---

### Incident Patch 3: `a30dc7df` (2026-11-30)
**Commit Message**: fix(project): drop a finished task from the summary's open tasks

A project manager keeps its summary up to date as it writes events, and
a replay of the store rebuilds the same summary from the current events.
The two disagreed on tasks: marking a task completed, resolved or stale
added nothing to open_tasks but left the task's earlier open entry there,
while a replay never lists it. Legacy-mode MCP keeps one manager for the
life of the server, so longmemory://project/{project_id}/summary listed
a finished task as open until a restart.

A finished task event now removes the text of the event it follows on
its topic from open_tasks, the same step every other event takes before
adding its own text. A replay applies the same update to each current
event, so both reach one summary. A summary that a replay built from
MCP-written tasks is unchanged.

Tests: a core test writes one task through every status change, a task
started in each status, a task finished in each finished status and a
replaced decision, and compares the summary with a replay's; an HTTP
test makes the same writes through legacy-mode MCP and compares the
summary, current-context, decisions and tasks reads with a resta

**File**: `CHANGELOG.md` (modified, +4/-0)
```diff
@@ -56,6 +56,10 @@ the end of this file for historical context.
 
 ### Fixes
 
+- The project summary (`longmemory://project/{project_id}/summary`) kept a
+  task in `open_tasks` after `longmemory_update_task_state` marked it
+  `completed`, `resolved` or `stale`, until the server restarted. A finished
+  task now leaves `open_tasks` at once, as a restarted server reports it.
 - Notes with newline-separated preferences or facts now keep each claim in
   stored summaries without splitting wrapped lines into separate statements.
 - Embedded project-scoped writes. `longmemory_ingest` with a `project_id`,
```

**File**: `docs/mcp.md` (modified, +3/-0)
```diff
@@ -108,6 +108,9 @@ or else the name of the server process's working directory. A
 - `longmemory://world/{world_id}`
 - `longmemory://memory/{node_id}`
 
+The summary's `open_tasks` lists the tasks whose latest status is `open`,
+`active` or `blocked`; a task marked `completed`, `resolved` or `stale` leaves it.
+
 Direct memory, entity, and world reads enforce configured user and project
 scope. Denied candidates are removed from MCP diagnostic traces as well as
 result items.
```

**File**: `src/core/project/project_memory.test.ts` (modified, +49/-0)
```diff
@@ -19,6 +19,7 @@ import { join } from 'node:path';
 import test from 'node:test';
 import { createMemory } from '../create_memory.js';
 import { project_memory } from './project_memory.js';
+import type { project_event } from './project_state.js';
 
 // better-sqlite3 refuses `readonly` on a temporary database, so the read-only store has to be a
 // file that already exists; the guard is what must stop the write, not the store error.
@@ -93,3 +94,51 @@ test('an identical project event in the same millisecond returns the existing no
     }
     await memory.close();
 });
+
+type task_status = NonNullable<project_event['status']>;
+const task_statuses: readonly task_status[] = ['open', 'active', 'blocked', 'completed', 'resolved', 'stale'];
+
+// One walk through the task statuses that makes every change from one status to another exactly
+// once (an Eulerian circuit of the complete directed graph on the statuses), starting at open.
+const every_status_change = (): task_status[] => {
+    const unused = new Map(task_statuses.map((status) => [status, task_statuses.filter((other) => other !== status)]));
+    const path: task_status[] = [task_statuses[0]];
+    const walk: task_status[] = [];
+    while (path.length) {
+        const next = unused.get(path[path.length - 1])?.shift();
+        if (next) path.push(next);
+        else walk.push(...path.splice(-1));
+    }
+    return walk.reverse();
+};
+
+test('the project summary an ingest keeps equals the summary a replay of the same events builds', async () => {
+    const memory = createMemory({ store: 'memory' });
+    const config = { tenant_id: 'default', project_id: 'release', name: 'Release' };
+    const writer = new project_memory({ memory, ...config });
+    await writer.createProject(config);
+    let at = 1_790_000_000_000;
+    const write = (event: project_event) => writer.ingestProjectEvent('release', { ...event, at: at++ });
+
+    const walk = every_status_change();
+    assert.equal(walk.length, task_statuses.length * (task_statuses.length - 1) + 1);
+    for (const status of walk) await write({ kind: 'task', text: 'Ship v2', topic: 'Ship v2', status });
+    for (const status of task_statuses) await write({ kind: 'task', text: `Start ${status}`, topic: `Start ${status}`, status });
+    for (const status of ['completed', 'resolved', 'stale'] as const) {
+        await write({ kind: 'task', text: `Finish ${status}`, topic: `Finish ${status}`, status: 'open' });
+        await write({ kind: 'task', text: `Finish ${status}`, topic: `Finish ${status}`, status });
+    }
+    await write({ kind: 'task', text: 'Write docs', topic: 'Write docs', status: 'open' });
+    await write({ kind: 'task', text: 'Write docs', topic: 'Write docs', status: 'completed', replace_current: false });
+    await write({ kind: 'decision', text: 'Use SQLite.', topic: 'database' });
+    await write({ kind: 'decision', text: 'Use Postgres.', topic: 'database' });
+
+    const { created_at: _created, updated_at: _updated, ...kept } = writer.getProject('release');
+    assert.deepEqual(kept.open_tasks, ['Ship v2', 'Start open', 'Start active', 'Start blocked'], 'a finished task must leave the open tasks');
+    assert.deepEqual(kept.current_decisions, ['Use Postgres.'], 'a replaced decision must leave the current decisions');
+
+    const reader = new project_memory({ memory, ...config });
+    const { created_at: _rebuilt_created, updated_at: _rebuilt_updated, ...rebuilt } = await reader.openProject(config);
+    assert.deepEqual(kept, rebuilt, 'the summary kept across ingests must equal the one a replay of the store builds');
+    await memory.close();
+});
```

**File**: `src/core/project/project_memory.ts` (modified, +7/-2)
```diff
@@ -478,18 +478,23 @@ export class project_memory {
         return code_symbols_from_nodes(nodes.filter((node): node is NonNullable<typeof node> => !!node && node.state.status === 'active'));
     }
 
+    // An ingest applies this to the event it writes, and a replay applies it to each current event in
+    // order, so both must reach the same summary. An event takes the place of the earlier event on its
+    // topic; a finished task removes that earlier text from the open tasks and adds nothing.
     private update_summary(state: project_state, event: project_event, prior_text: string | null): void {
+        const without_prior = (values: string[]) => prior_text ? values.filter((value) => value !== prior_text) : [...values];
         const replace = (values: string[]) => {
-            const next = prior_text ? values.filter((value) => value !== prior_text) : [...values];
+            const next = without_prior(values);
             if (!next.includes(event.text)) next.push(event.text);
             return next;
         };
+        const finished = ['completed', 'resolved', 'stale'].includes(event.status ?? 'open');
         if (event.kind === 'goal') state.project.active_goals = replace(state.project.active_goals);
         if (event.kind === 'constraint' || event.kind === 'requirement') state.project.active_constraints = replace(state.project.active_constraints);
         if (event.kind === 'architecture') state.project.current_architecture_summary = event.text;
         if (event.kind === 'decision') state.project.current_decisions = replace(state.project.current_decisions);
         if (event.kind === 'question') state.project.unresolved_questions = replace(state.project.unresolved_questions);
-        if (event.kind === 'task' && !['completed', 'resolved', 'stale'].includes(event.status ?? 'open')) state.project.open_tasks = replace(state.project.open_tasks);
+        if (event.kind === 'task') state.project.open_tasks = finished ? without_prior(state.project.open_tasks) : replace(state.project.open_tasks);
         if (event.kind === 'convention' || event.kind === 'preference') state.project.coding_conventions = replace(state.project.coding_conventions);
         if (event.kind === 'deployment') state.project.deployment_targets = replace(state.project.deployment_targets);
         if (event.kind === 'risk') state.project.risk_register = replace(state.project.risk_register);
```

**File**: `src/server/mcp_project_reads.test.ts` (added, +153/-0)
```diff
@@ -0,0 +1,153 @@
+/*
+*      __                      __  ___
+*     / /   ____  ____  ____ _/  |/  /__  ____ ___  ____  _______  __
+*    / /   / __ `/ __ `/ __ `/ /|_/ / _ \/ __ `__ \/ __ \/ ___/ / / /
+*   / /___/ /_/ / / / / /_/ / /  / /  __/ / / / / / /_/ / /  / /_/ /
+*  /_____/\____/_/ /_/\__, /_/  /_/\___/_/ /_/ /_/ /_/\____/_/   \__, /
+                     /____/                                 /____/
+ *
+ *  cavira oss (c) 2026  -  nullure (c) 2026
+ *  ----------------------------------------------------------
+ *  file  : src/server/mcp_project_reads.test.ts
+ *  usage : verifies that project reads from kept project state equal a restarted server's
+ */
+
+import assert from 'node:assert/strict';
+import { mkdtempSync, rmSync } from 'node:fs';
+import { createServer, type Server } from 'node:http';
+import type { AddressInfo } from 'node:net';
+import { tmpdir } from 'node:os';
+import { join } from 'node:path';
+import test from 'node:test';
+import { create_long_memory_app } from './app.js';
+import type { server_config } from './config.js';
+
+const api_key = 'test-key';
+
+const legacy_config = (directory: string): server_config => ({
+    host: '127.0.0.1',
+    port: 0,
+    api_key,
+    control_db_path: null,
+    mcp_http: true,
+    max_payload_size: 1_048_576,
+    rate_limit: { enabled: false, window_ms: 60_000, max_requests: 100 },
+    log_auth: false,
+    telemetry: false,
+    allowed_origins: [],
+    max_active_requests: 64,
+    embedding: null,
+    memory: { store: 'sqlite', db_path: join(directory, 'memory.db'), tenant_id: 'tenant-1', user_id: 'default', max_context_tokens: 2048 },
+});
+
+const listen = (server: Server): Promise<string> => new Promise((resolve) => {
+    server.listen(0, '127.0.0.1', () => resolve(`http://127.0.0.1:${(server.address() as AddressInfo).port}`));
+});
+
+// A server on the databases in directory, and a client that sends each MCP call as its own request.
+const start = async (config: server_config, auth: Record<string, string>) => {
+    const app = create_long_memory_app({ config });
+    const server = createServer(app.handler);
+    const base = await listen(server);
+    const rpc = async (method: string, params: Record<string, unknown>) => {
+        const response = await fetch(`${base}/mcp`, {
+            method: 'POST',
+            headers: { 'content-type': 'application/json', accept: 'application/json, text/event-stream', ...auth },
+            body: JSON.stringify({ jsonrpc: '2.0', id: 1, method, params }),
+        });
+        assert.equal(response.status, 200, `${method} returned HTTP ${response.status}`);
+        const text = await response.text();
+        const line = text.split('\n').find((entry) => entry.startsWith('data: '));
+        const reply = JSON.parse(line ? line.slice('data: '.length) : text) as {
+            error?: { message: string };
+            result?: { isError?: boolean; content?: Array<{ text?: string }>; contents?: Array<{ text?: string }> };
+        };
+        assert.equal(reply.error, undefined, `${method} failed: ${reply.error?.message}`);
+        return reply.result;
+    };
+    return {
+        tool: async (name: string, args: Record<string, unknown>) => {
+            const result = await rpc('tools/call', { name, arguments: args });
+            assert.notEqual(result?.isError, true, `${name} failed: ${result?.content?.[0]?.text}`);
+        },
+        resource: async (uri: string): Promise<unknown> => JSON.parse((await rpc('resources/read', { uri }))?.contents?.[0]?.text ?? ''),
+        stop: async () => {
+            await new Promise<void>((resolve) => server.close(() => resolve()));
+            await app.close();
+        },
+    };
+};
+
+type client = Awaited<ReturnType<typeof start>>;
+
+const task_statuses = ['open', 'active', 'blocked', 'completed', 'resolved', 'stale'] as const;
+
+// One walk through the task statuses that makes every change from one status to another exactly
+// once (an Eulerian circuit of the complete directed graph on the statuses), starting at open.
+const every_status_change = (): string[] => {
+    const unused = new Map<string, string[]>(task_statuses.map((status) => [status, task_statuses.filter((other) => other !== status)]));
+    const path: string[] = [task_statuses[0]];
+    const walk: string[] = [];
+    while (path.length) {
+        const next = unused.get(path[path.length - 1])?.shift();
+        if (next) path.push(next);
+        else walk.push(...path.splice(-1));
+    }
+    return walk.reverse();
+};
+
+// Every MCP project write whose effect on project state a replay has to reproduce: a decision
+// replaced by a later one on its topic, one task through every status change, a task started in
+// each status, and a task finished in each finished status.
+const write_project = async (client: client) => {
+    const decide = (reason: string) => client.tool('longmemory_remember_decision', { project_id: 'roadmap', decision: 'Use SQLi
```

#### Recent Merged Pull Requests:
- **PR #224** (2026-12-01): Fix lost MCP saves, oversized recalls and slow writes on large stores (@jungdaesuh)
- **PR #222** (2026-11-10): fix(memory): keep claims on every line of a note (@GPT-AGI)
- **PR #220** (closed): docs: add an approved research-to-memory workflow with Parallel MCP (@georgeatparallel)
- **PR #217** (2026-10-17): fix(ingest): embed project-scoped writes (#216) (@RockinPaul)
- **PR #213** (closed): fix: return hits for contextual HSG queries instead of timing out (@vincenzopalazzo)
- **PR #212** (closed): Stop default openmemory_query from dropping the HTTP session (@vincenzopalazzo)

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

## X. project): serialize writes to a project's state

**RULE**:
When implementing operations in `CHANGELOG.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in CaviraOSS/LongMemory. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `9ec666cd`: project): serialize writes to a project's state. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `CHANGELOG.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
- Two writes to one project at the same time, such as two MCP calls, could
  each read the project's state before the other finished, so the kept
  summary, decisions and tasks could differ from what a restarted server
  reports. Writes to one project's state now run one at a time. An event
  ingest takes its place in call order and computes its embedding while it
  waits, so simultaneous saves still embed in parallel; the new
  `embedImportContent` and the optional `vector` of a planned node let a
  caller embed before it builds an import plan. A connector sync fetches and
  imports its source outside that queue and waits only to record what it
  wrote, so saves during a sync do not wait for it; syncs through one
  connector run one at a time, in call order. An implementation of the
  `long_memory` interface outside this package must add
  `embedImportContent`, which a project manager calls for every event ingest.
- A connector sync that failed part way, after the store applied some of its
  items and the connector's cursor advanced past them, left those items out of
  the project state a server keeps, so `longmemory_code_graph` and
  `longmemory_report_conflicts` missed them unti
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `9ec666cd` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
