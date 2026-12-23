# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: caviraoss-longmemory-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "caviraoss-longmemory-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-23T23:25:52.775Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-caviraoss-longmemory-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [caviraoss-longmemory-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-23T23:25:52.775Z`  
> **Learning ID**: `LEARN-EVO-caviraoss-longmemory-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), G (Architecture Intelligence), J (Search & Distribution Intelligence), F (Design Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), B (Product Intelligence), E (Creative Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 74%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from caviraoss-longmemory-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/caviraoss-longmemory-learnings.md`  
> **Source**: github ([https://github.com/CaviraOSS/LongMemory](https://github.com/CaviraOSS/LongMemory))  
> **Source Version**: `7355fc10`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-23T23:24:41.495Z  
> **Learning ID**: `learn-github-caviraoss-longmemory`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): CaviraOSS/LongMemory

> **Canonical Artifact**: `07_PROJECT_LEARNING/caviraoss-longmemory-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/CaviraOSS/LongMemory](https://github.com/CaviraOSS/LongMemory))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-23T23:24:41.488Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `CaviraOSS/LongMemory`
- **Description**: Local persistent memory store for LLM applications including claude desktop, github copilot, codex, antigravity, etc.
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json, README.md, Dockerfile
- **Stars / Engagement**: 4656 stars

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
export type connector_fetch_options = { signal?: AbortSignal };
export type connector_sync_params = Omit<connector_list_params, 'cursor'> & { mode: 'full' | 'incremental'; cursor: SyncCursor | null };

export interface Connector {
    readonly id: string;
    readonly name: string;
    readonly source_type: string;
    readonly cursor_key?: string;
    connect(config: connector_config): Promise<void>;
    testConnection(): Promise<boolean>;
    listSources(params?: connector_list_params): Promise<SourceRef[]>;
    fetchSource(ref: SourceRef, options?: connector_fetch_options): Promise<connector_fetch_result>;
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
import type { HydroNode } from '../types/hydro_node.js';
import type { Connector } from './connector.js';
import { public_permission, type connector_permission } from './permission.js';
import { empty_cursor, type SyncCursor } from './sync_cursor.js';
import type { ConnectorSyncItem, HydrographImportPlan } from './source_event.js';

type node_lookup = (id: string) => Promise<HydroNode | null> | HydroNode | null;

export type connector_sync_memory = Pick<long_memory, 'applyImportPlan'> & Partial<Pick<long_memory, 'explain' | 'getConnectorCursor' | 'setConnectorCursor'>> & {
    /**
     * Cheap point lookup without explain's full edge scan. Core's long_memory does not expose it yet;
     * when present sync prefers it over explain, otherwise it falls back to explain.
     */
    loadNode?: node_lookup;
    getNode?: node_lookup;
};

export type connector_sync_options = {
    mode?: 'full' | 'incremental';
    dry_run?: boolean;
    retry_failed?: number;
    default_permission?: connector_permission;
    signal?: AbortSignal;
    now?: () => number;
    cursor_key?: string;
    /** Persist the staged sync cursor every N committed items and at completion. */
    cursor_flush_interval?: number;
    /** Keep at most N plans on the returned report; larger syncs report plans_omitted. */
    max_report_plans?: number;
    /** @internal Shared owner when memory is wrapped to observe an import. */
    sync_owner?: object;
    transform_plan?: (plan: HydrographImportPlan, item: ConnectorSyncItem, context: { signal?: AbortSignal }) => HydrographImportPlan | Promise<HydrographImportPlan>;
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
    plans_omitted: number;
    failures: Array<{ item_id: string; attempts: number; message: string }>;
    cursor: SyncCursor;
    started_at: number;
    completed_at: number;
};

const pending_syncs = new WeakMap<object, Map<string, Promise<void>>>();
const transient_error_codes = new Set([
    'ECONNRESET', 'ETIMEDOUT', 'ECONNREFUSED', 'ECONNABORTED', 'EPIPE', 'EAI_AGAIN', 'ENOTFOUND',
    'UND_ERR_CONNECT_TIMEOUT', 'UND_ERR_HEADERS_TIMEOUT', 'UND_ERR_BODY_TIMEOUT', 'UND_ERR_SOCKET',
]);

// Cursor persistence is an operational write. Its failure is retried like a transient item error,
// but wrapped so a plain store error still qualifies for the retry policy below.
class retryable_sync_error extends Error {
    constructor(readonly original: unknown) {
        super(original instanceof Error ? original.message : String(original));
        this.name = 'retryable_sync_error';
    }
}

const is_abort_error = (error: unknown, signal?: AbortSignal): boolean =>
    signal?.aborted === true || (error instanceof Error && error.name === 'AbortError');

const is_transient_error = (error: unknown): boolean => {
    if (error instanceof retryable_sync_error) return true;
    if (!error || typeof error !== 'object') return false;
    const record = error as { retryable?: unknown; status?: unknown; code?: unknown; name?: unknown; cause?: { code?: unknown } };
    if (record.retryable === true) return true;
    if (typeof record.status === 'number' && (record.status === 408 || record.status === 429 || record.status >= 500)) return true;
    const code = typeof record.code === 'string' ? record.code : typeof record.cause?.code === 'string' ? record.cause.code : null;
    if (code && transient_error_codes.has(code)) return true;
    return error instanceof Error && (record.name === 'TimeoutError');
};

const has_node_lookup = (memory: connector_sync_memory): boolean => Boolean(memory.loadNode || memory.getNode || memory.explain);

const load_node = async (memory: connector_sync_memory, id: string): Promise<HydroNode | null> => {
    if (memory.loadNode) return await memory.loadNode(id) ?? null;
    if (memory.getNode) return await memory.getNode(id) ?? null;
    if (memory.explain) return (await memory.explain(id)).node;
    return null;
};

// Syncs of one source in the same memory instance must see each other's cursor updates.
export async function sync_connector(connector: Connector, memory: connector_sync_memory, options: connector_sync_options = {}): Promise<connector_sync_report> {
    const owner = options.sync_owner ?? memory;
    const key = options.cursor_key ?? connector.cursor_key ?? connector.id;
    let pending = pending_syncs.get(owner);
    if (!pending) { pending = new Map(); pending_syncs.set(owner, pending); }
    const previous = pending.get(key) ?? Promise.resolve();
    let release!: () => void;
    const done = new Promise<void>((resolve) => { release = resolve; });
    const tail = previous.then(() => done);
    pending.set(key, tail);
    try {
        options.signal?.throwIfAborted();
        await previous;
        options.signal?.throwIfAborted();
        return await run_sync(connector, memory, options);
    } finally {
        release();
        void tail.then(() => { if (pending.get(key) === tail) pending.delete(key); });
    }
}

async function run_sync(connector: Connector, memory: connector_sync_memory, options: connector_sync_options): Promise<connector_sync_report> {
    const now = options.now ?? Date.now;
    const started_at = now();
    const mode = options.mode ?? 'incremental';
    const cursor_key = options.cursor_key ?? connector.cursor_key ?? connector.id;
    const cursor = mode === 'full' ? empty_cursor(connector.id, started_at) :
        (memory.getConnectorCursor ? await memory.getConnectorCursor(cursor_key) : await connector.getCursor()) ?? empty_cursor(connector.id, started_at);
    options.signal?.throwIfAborted();
    // Stage cursor changes in memory and persist them in batches. Mutating this single staged copy
    // avoids cloning and rewriting the whole cursor for every item.
    const staged: SyncCursor = { ...cursor, items: { ...cursor.items }, metadata: { ...cursor.metadata } };
    const report: connector_sync_report = {
        connector_id: connector.id, mode, dry_run: options.dry_run ?? false, discovered: 0,
        created: 0, updated: 0, deleted: 0, unchanged: 0, permission_changed: 0, moved: 0, renamed: 0,
        applied_plans: 0, node_ids: [], edge_ids: [], world_ids: [], plans: [], plans_omitted: 0, failures: [], cursor: staged,
        started_at, completed_at: started_at,
    };
    const retries = Math.max(0, options.retry_failed ?? 2);
    const flush_interval = Math.max(1, Math.floor(options.cursor_flush_interval ?? 50));
    const max_report_plans = Math.max(0, Math.floor(options.max_report_plans ?? 100));
    let dirty_count = 0;
    const dirty_item_ids = new Set<string>();

    const flush_cursor = async (): Promise<void> => {
        if (dirty_count === 0) return;
        const snapshot = structuredClone(staged);
        try {
            await memory.setConnectorCursor?.(cursor_key, snapshot);
            await connector.setCursor(snapshot);
        } catch (error) {
            if (error instanceof Error && error.name === 'AbortError') throw error;
            throw new retryable_sync_error(error);
        }
        dirty_count = 0;
        dirty_item_ids.clear();
    };

    try {
        for await (const item of connector.sync({ mode, cursor, signal: options.signal })) {
            options.signal?.throwIfAborted();
            report.discovered++;
            report[item.event]++;
            if (item.event === 'unchanged') continue;
            const previous = !report.dry_run ? staged.items[item.external_id] ?? null : cursor.items[item.external_id] ?? null;
            let plan: HydrographImportPlan | null = null;
            let applied: Awaited<ReturnType<long_memory['applyImportPlan']>> | null = null;
            let retained: string[] = [];
            let staged_this_item = false;
            let staged_previous: { existed: boolean; value: SyncCursor['items'][string] | undefined; position: string | null; updated_at: number } | null = null;
            for (let attempt = 1; attempt <= retries + 1; attempt++) {
                try {
                    options.signal?.throwIfAborted();
                    if (!plan) {
                        const mapped = await connector.mapToHydrograph(item, {
                            connector_id: connector.id,
                            source_type: connector.source_type,
                            now: now(),
                            previous: previous ? { checksum: previous.checksum, node_ids: previous.node_ids, version: previous.version } : null,
                            default_permission: options.default_permission ?? public_permission(),
                            signal: options.signal,
                        });
                        options.signal?.throwIfAborted();
                        plan = options.transform_plan ? await options.transform_plan(mapped, item, { signal: options.signal }) : mapped;
                        options.signal?.throwIfAborted();
                        if (has_node_lookup(me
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

export type connector_registry_options = {
    allow_env_credentials?: boolean;
    allowed_connector_ids?: readonly string[];
};

export class ConnectorRegistry {
    private readonly factories = new Map<string, connector_factory>();
    private readonly allow_env_credentials: boolean;
    private readonly allowed_connector_ids: ReadonlySet<string> | null;

    constructor(options: connector_registry_options = {}) {
        this.allow_env_credentials = options.allow_env_credentials !== false;
        this.allowed_connector_ids = options.allowed_connector_ids ? new Set(options.allowed_connector_ids) : null;
    }

    register(id: string, factory: connector_factory): this {
        if (this.factories.has(id)) throw new Error(`connector already registered: ${id}`);
        this.factories.set(id, factory);
        return this;
    }

    unregister(id: string): boolean {
        return this.factories.delete(id);
    }

    reset(): this {
        this.factories.clear();
        return this;
    }

    // A child registry keeps per-test registrations and policy overrides away from the shared parent.
    scope(options: connector_registry_options = {}): ConnectorRegistry {
        const scoped = new ConnectorRegistry({
            allow_env_credentials: options.allow_env_credentials ?? this.allow_env_credentials,
            allowed_connector_ids: options.allowed_connector_ids ?? (this.allowed_connector_ids ? [...this.allowed_connector_ids] : undefined),
        });
        for (const [id, factory] of this.factories) scoped.factories.set(id, factory);
        return scoped;
    }

    has(id: string): boolean {
        return this.factories.has(id);
    }

    list(): string[] {
        return [...this.factories.keys()].sort();
    }

    load(id: string, config: connector_config = {}): Connector {
        if (this.allowed_connector_ids && !this.allowed_connector_ids.has(id)) throw new Error(`connector not allowed: ${id}`);
        const factory = this.factories.get(id);
        if (!factory) throw new Error(`unknown connector: ${id}`);
        const allow_env_credentials = this.allow_env_credentials && config.allow_env_credentials !== false;
        return factory({ ...config, allow_env_credentials });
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

### Incident Patch 1: `e18c6700` (2026-12-22)
**Commit Message**: fix(security): close seven reported advisories

- GHSA-jg67-4fc9-jcv3: the dashboard proxy validates decoded, normalized
  segments and the final upstream URL, so `..` cannot escape `/v1` while the
  server API key is attached.
- GHSA-m9qh-pg53-28xw: entity context is stored as digests and entity reads
  return neither context tokens nor drift context, covering legacy rows.
- GHSA-26p3-5v7v-c768: recall and explain enforce each asset's visibility and
  ACL through a node-level gate the server always supplies.
- GHSA-8whw-xm89-mxh8: `serve` re-runs the API-key exposure guard after
  `--host` and `--mcp-http` overrides.
- GHSA-5cgj-33x7-4738: `::` and `0.0.0.0` are wildcard binds, not loopback, so
  they require an API key.
- GHSA-6j9m-5rw6-8q3w: consolidation inherits the strictest source permission
  instead of emitting unrestricted nodes; a consolidation spanning scopes is
  readable by nobody.
- GHSA-w2xq-8p5x-38wq: the HTTP server rejects unexpected Host headers on
  loopback binds and unconfigured cross-site Origins.

**File**: `CHANGELOG.md` (modified, +17/-0)
```diff
@@ -35,6 +35,23 @@ the end of this file for historical context.
   `brace-expansion`, `axios`, `follow-redirects`, `form-data`, `handlebars`,
   `js-yaml`, `markdown-it`, `stream-json`, `undici`, `parse5`, `css-what`,
   `@azure/msal-node`, and `esbuild`.
+- Fixed seven code-level advisories:
+  - The dashboard proxy validates normalized path segments and the final
+    upstream URL, so `..` segments cannot escape `/v1` while the server API key
+    is attached.
+  - Entity records store a digest of context tokens instead of memory text, and
+    entity reads return neither context tokens nor drift context.
+  - Recall and explain enforce each asset's visibility and ACL, so teammates
+    cannot read private or denied assets from a shared project.
+  - Consolidation inherits the strictest source permission instead of emitting
+    unrestricted nodes, and consolidations that span privacy scopes are
+    readable by nobody.
+  - `longmemory serve` re-runs the API-key exposure guard after `--host` and
+    `--mcp-http` overrides.
+  - `::` and other wildcard binds are no longer classified as loopback, so they
+    require an API key.
+  - The HTTP server rejects unexpected `Host` headers on loopback binds and
+    cross-site `Origin` headers unless the origin is configured.
 
 ### Python SDK and package registry migration
 
```

**File**: `dashboard/app/api/longmemory/[...path]/route.ts` (modified, +7/-6)
```diff
@@ -14,6 +14,7 @@
 
 
 import { NextRequest, NextResponse } from 'next/server'
+import { proxy_target_allowed, safe_proxy_segments } from '../../../../lib/proxy_path.mjs'
 
 export const runtime = 'nodejs'
 export const dynamic = 'force-dynamic'
@@ -213,10 +214,8 @@ async function compatibility(req: NextRequest, path: string): Promise<Response |
 // `/mcp` is never proxied here: it is a privileged, stateful transport and this
 // route has no caller auth of its own, so reaching it would hand the injected
 // server API key to anyone who can load the dashboard.
-function isProxyAllowed(path: string): boolean {
-    if (path === 'health') return true
-    if (path === 'v1' || path.startsWith('v1/')) return true
-    return false
+function forbidden(path: string) {
+    return NextResponse.json({ error: 'forbidden', message: `Path "${path}" is not exposed through the dashboard proxy` }, { status: 403 })
 }
 
 async function proxy(req: NextRequest, ctx: { params: Promise<{ path?: string[] }> }) {
@@ -225,8 +224,10 @@ async function proxy(req: NextRequest, ctx: { params: Promise<{ path?: string[]
     try {
         const adapted = await compatibility(req, path)
         if (adapted) return adapted
-        if (!isProxyAllowed(path)) return NextResponse.json({ error: 'forbidden', message: `Path "${path}" is not exposed through the dashboard proxy` }, { status: 403 })
-        const target = new URL(`${backend}/${parts.map(encodeURIComponent).join('/')}`)
+        const segments = safe_proxy_segments(parts)
+        if (!segments) return forbidden(path)
+        const target = new URL(`${backend}/${segments.map(encodeURIComponent).join('/')}`)
+        if (!proxy_target_allowed(target)) return forbidden(path)
         req.nextUrl.searchParams.forEach((value, key) => target.searchParams.append(key, value))
         const init: RequestInit = { method: req.method, headers: headers(!['GET', 'HEAD'].includes(req.method)), cache: 'no-store' }
         if (!['GET', 'HEAD'].includes(req.method)) init.body = await req.arrayBuffer()
```

**File**: `dashboard/lib/proxy_path.d.mts` (added, +2/-0)
```diff
@@ -0,0 +1,2 @@
+export function safe_proxy_segments(parts: string[]): string[] | null
+export function proxy_target_allowed(url: URL): boolean
```

**File**: `dashboard/lib/proxy_path.mjs` (added, +40/-0)
```diff
@@ -0,0 +1,40 @@
+// The dashboard proxy forwards with the server API key attached, so its path allowlist has to run
+// on the same normalized segments the URL parser will use. WHATWG URL removes `.` and `..`
+// segments, which would otherwise let a request pass a `v1/` prefix check and land somewhere else.
+
+const decode_segment = (part) => {
+    if (typeof part !== 'string' || part === '') return null
+    let value = part
+    for (let round = 0; round < 3; round++) {
+        if (value === '' || value === '.' || value === '..') return null
+        if (/[/\\\u0000-\u001f]/.test(value)) return null
+        let decoded
+        try {
+            decoded = decodeURIComponent(value)
+        } catch {
+            return null
+        }
+        if (decoded === value) return value
+        value = decoded
+    }
+    return null
+}
+
+export function safe_proxy_segments(parts) {
+    if (!Array.isArray(parts) || parts.length === 0) return null
+    const segments = []
+    for (const part of parts) {
+        const decoded = decode_segment(part)
+        if (decoded === null) return null
+        segments.push(decoded)
+    }
+    const path = segments.join('/')
+    if (!(path === 'health' || path === 'v1' || path.startsWith('v1/'))) return null
+    return segments
+}
+
+export function proxy_target_allowed(url) {
+    const path = url.pathname
+    if (!(path === '/health' || path === '/v1' || path.startsWith('/v1/'))) return false
+    return !path.split('/').some((segment) => segment === '.' || segment === '..')
+}
```

**File**: `dashboard/lib/proxy_path.test.mjs` (added, +37/-0)
```diff
@@ -0,0 +1,37 @@
+import test from 'node:test'
+import assert from 'node:assert/strict'
+import { safe_proxy_segments, proxy_target_allowed } from './proxy_path.mjs'
+
+test('the dashboard proxy accepts only /v1 and /health paths', () => {
+    assert.deepEqual(safe_proxy_segments(['v1', 'recall']), ['v1', 'recall'])
+    assert.deepEqual(safe_proxy_segments(['health']), ['health'])
+    assert.equal(safe_proxy_segments([]), null)
+    assert.equal(safe_proxy_segments(['mcp']), null)
+    assert.deepEqual(safe_proxy_segments(['v1', 'recall', 'extra']), ['v1', 'recall', 'extra'])
+    assert.deepEqual(safe_proxy_segments(['v1']), ['v1'])
+})
+
+test('dot segments cannot be smuggled past the allowlist', () => {
+    for (const parts of [
+        ['v1', '..', 'admin'],
+        ['v1', '.', 'admin'],
+        ['v1', '%2e%2e', 'admin'],
+        ['v1', '%2E%2E', 'admin'],
+        ['v1', '%252e%252e', 'admin'],
+        ['v1', '..%2fadmin'],
+        ['v1', 'recall%2f..%2fadmin'],
+        ['v1', '', 'admin'],
+        ['v1', '..\\admin'],
+    ]) {
+        assert.equal(safe_proxy_segments(parts), null, `${JSON.stringify(parts)} must be refused`)
+    }
+})
+
+test('a normalized target path must still be under /v1 or /health', () => {
+    assert.equal(proxy_target_allowed(new URL('http://127.0.0.1:7331/v1/recall')), true)
+    assert.equal(proxy_target_allowed(new URL('http://127.0.0.1:7331/health')), true)
+    assert.equal(proxy_target_allowed(new URL('http://127.0.0.1:7331/v1')), true)
+    assert.equal(proxy_target_allowed(new URL('http://127.0.0.1:7331/admin')), false)
+    assert.equal(proxy_target_allowed(new URL('http://127.0.0.1:7331/v1/../admin')), false)
+    assert.equal(proxy_target_allowed(new URL('http://127.0.0.1:7331/mcp')), false)
+})
```

**File**: `dashboard/package.json` (modified, +2/-1)
```diff
@@ -6,7 +6,8 @@
     "dev": "next dev",
     "build": "next build",
     "start": "next start",
-    "lint": "eslint ."
+    "lint": "eslint .",
+    "test": "node --test lib/*.test.mjs"
   },
   "license": "Apache-2.0",
   "dependencies": {
```

**File**: `src/cli/commands/serve.ts` (modified, +18/-5)
```diff
@@ -16,25 +16,38 @@
 import type { AddressInfo } from 'node:net';
 import { createMemory as create_memory } from '../../core/create_memory.js';
 import { create_long_memory_server } from '../../server/app.js';
-import { load_server_config } from '../../server/config.js';
+import { load_server_config, require_api_key_for_exposed_binds, type server_config } from '../../server/config.js';
 import type { cli_command } from '../context/cli_context.js';
 import { command_flags, flag, has, memory_config, number_flag } from '../context/cli_context.js';
 import { cli_error, exit_codes } from '../output/errors.js';
 import { emit } from '../output/pretty.js';
 import { panel } from '../output/panel.js';
 
+// CLI flags change the bind address after the environment config was validated, so the exposure
+// guard has to run again on the merged result.
+export function merge_serve_config(base: server_config, overrides: { host?: string; port?: number; mcp_http?: boolean; memory?: server_config['memory'] }): server_config {
+    const config: server_config = {
+        ...base,
+        host: overrides.host ?? base.host,
+        port: overrides.port ?? base.port,
+        mcp_http: overrides.mcp_http ?? base.mcp_http,
+        memory: overrides.memory ?? base.memory,
+    };
+    require_api_key_for_exposed_binds(config);
+    return config;
+}
+
 export const serve_command: cli_command = async (context) => {
     command_flags(context, ['host', 'port', 'mcp-http']);
     const base = load_server_config(context.env);
     const port = number_flag(context, 'port', base.port)!;
     if (!Number.isInteger(port) || port < 0 || port > 65_535) throw new cli_error('validation_error', '--port must be an integer between 0 and 65535', exit_codes.validation);
-    const config = {
-        ...base,
-        host: flag(context, 'host') ?? base.host,
+    const config = merge_serve_config(base, {
+        host: flag(context, 'host'),
         port,
         mcp_http: has(context, 'mcp-http') || base.mcp_http,
         memory: { ...base.memory, ...memory_config(context), store: 'sqlite' as const },
-    };
+    });
     if (context.dry_run) {
         const result = { ok: true, command: 'serve', dry_run: true, url: `http://${config.host}:${config.port}`, db_path: context.db_path, project: context.project_id, auth: Boolean(config.api_key), mcp_http: config.mcp_http };
         emit(context, result, () => panel('Server configuration is valid; no listener was started.', context.colors, { title: 'Server preview', kind: 'warning', width: context.terminal_width, rows: [['Address', result.url], ['Database', result.db_path], ['Project', result.project], ['Auth', result.auth ? 'enabled' : 'disabled'], ['MCP HTTP', result.mcp_http ? 'enabled' : 'disabled']] }));
```

**File**: `src/core/create_memory.ts` (modified, +3/-2)
```diff
@@ -25,7 +25,7 @@ import { associative_recall, associative_policy_from_env, type AssociativeRecall
 import { grounded_recall, type GroundedRecallResult } from './recall/grounded_recall.js';
 import { historical_recall, type HistoricalRecallResult } from './recall/historical_recall.js';
 import { strict_recall, type StrictRecallResult } from './recall/strict_recall.js';
-import type { Entity, EntityMention } from './types/entity.js';
+import { redact_entity_context, type Entity, type EntityMention } from './types/entity.js';
 import type { HydroEdge } from './types/hydro_edge.js';
 import type { HydroNode } from './types/hydro_node.js';
 import type { GateContext } from './types/recall_mode.js';
@@ -513,7 +513,8 @@ export function create_memory(config: memory_config = {}): long_memory {
         },
         async getEntity(id) {
             ensure_open();
-            return engine.resolver.get_entity(id) ?? null;
+            const entity = engine.resolver.get_entity(id);
+            return entity ? redact_entity_context(entity) : null;
         },
         async resolveEntity(input) {
             ensure_open();
```

---

### Incident Patch 2: `dafed995` (2026-12-22)
**Commit Message**: Merge pull request #253 from sarankumar1325/fix/rest-connector-zero-total-size

# Conflicts:
#	CHANGELOG.md

**File**: `CHANGELOG.md` (modified, +3/-0)
```diff
@@ -96,6 +96,9 @@ the end of this file for historical context.
 - RSS, Atom and sitemap connectors decode numeric character references
   (`&#039;`, `&#x2014;`) and `&apos;` in titles, links and summaries, which were
   shown as written.
+- A REST connector that reads a total (`total_path`) or item size (`fields.size`)
+  of 0 reports 0 instead of null, so an empty collection or a zero-byte item is
+  no longer shown as unknown.
 - A path parameter of the HTTP API whose percent escape does not decode, such as
   `/v1/explain/%E0%A4%A`, is answered with a 400 `validation_error` instead of
   a 500 `internal_error`.
```

**File**: `src/connectors/transports/rest.ts` (modified, +12/-2)
```diff
@@ -56,6 +56,16 @@ const at = (value: unknown, path: string | undefined): any => {
     return path.split('.').filter(Boolean).reduce<any>((current, key) => current?.[key], value);
 };
 
+/** A number at path, or null when the path is unset or the value is missing or not a number; 0 stays 0. */
+const number_at = (value: unknown, path: string | undefined): number | null => {
+    if (!path) return null;
+    const found = at(value, path);
+    // Only a JSON number or a numeric string counts: Number(false) and Number([]) are 0 too.
+    if (typeof found !== 'number' && (typeof found !== 'string' || !found.trim())) return null;
+    const number = Number(found);
+    return Number.isFinite(number) ? number : null;
+};
+
 const string_at = (value: unknown, path: string | undefined, fallback = '') => {
     if (!path) return fallback;
     const found = at(value, path);
@@ -96,7 +106,7 @@ export class rest_transport extends connector_transport {
         return {
             items,
             next_cursor: string_at(payload, this.options.next_cursor_path) || null,
-            total: Number(at(payload, this.options.total_path)) || null,
+            total: number_at(payload, this.options.total_path),
             metadata: { response_headers: Object.fromEntries(response.headers.entries()) },
         };
     }
@@ -134,7 +144,7 @@ export class rest_transport extends connector_transport {
             uri,
             path: string_at(value, fields.path) || null,
             mime_type: string_at(value, fields.mime_type) || null,
-            size: Number(at(value, fields.size)) || null,
+            size: number_at(value, fields.size),
             created_at: string_at(value, fields.created_at) || null,
             updated_at: string_at(value, fields.updated_at) || null,
             etag: string_at(value, fields.etag) || null,
```

**File**: `src/connectors/transports/rest_numbers.test.ts` (added, +38/-0)
```diff
@@ -0,0 +1,38 @@
+import test from 'node:test';
+import assert from 'node:assert/strict';
+import { rest_transport } from './rest.js';
+
+const transport = (payload: unknown) => new rest_transport({
+    id: 'notes',
+    display_name: 'Notes',
+    list_url: 'https://api.example.test/notes',
+    response_path: 'data',
+    total_path: 'meta.total',
+    fields: { size: 'bytes' },
+    requests_per_second: 1_000,
+    fetch: async () => Response.json(payload),
+});
+
+test('a total of 0 and a size of 0 are kept, not reported as unknown', async () => {
+    const page = await transport({ data: [{ id: 'empty', bytes: 0 }], meta: { total: 0 } }).list({});
+    assert.equal(page.total, 0);
+    assert.equal(page.items[0].size, 0);
+});
+
+test('a missing or unreadable total and size are still unknown', async () => {
+    const page = await transport({ data: [{ id: 'a' }, { id: 'b', bytes: 'n/a' }, { id: 'c', bytes: null }], meta: {} }).list({});
+    assert.equal(page.total, null);
+    assert.deepEqual(page.items.map((item) => item.size), [null, null, null]);
+});
+
+test('a boolean, array or object total and size are unknown, not 0', async () => {
+    const page = await transport({ data: [{ id: 'a', bytes: false }, { id: 'b', bytes: [] }, { id: 'c', bytes: {} }], meta: { total: false } }).list({});
+    assert.equal(page.total, null);
+    assert.deepEqual(page.items.map((item) => item.size), [null, null, null]);
+});
+
+test('positive totals and sizes are read as numbers', async () => {
+    const page = await transport({ data: [{ id: 'a', bytes: '2048' }], meta: { total: 42 } }).list({});
+    assert.equal(page.total, 42);
+    assert.equal(page.items[0].size, 2048);
+});
```

---

### Incident Patch 3: `5a6e7a72` (2026-12-22)
**Commit Message**: Merge pull request #254 from sarankumar1325/fix/web-feed-numeric-entities

# Conflicts:
#	CHANGELOG.md

**File**: `CHANGELOG.md` (modified, +3/-0)
```diff
@@ -93,6 +93,9 @@ the end of this file for historical context.
   linked files are listed and fetched, linked directories are walked, and a
   link back to an enclosing directory is skipped. Before, every link was
   skipped even with the option on.
+- RSS, Atom and sitemap connectors decode numeric character references
+  (`&#039;`, `&#x2014;`) and `&apos;` in titles, links and summaries, which were
+  shown as written.
 - A path parameter of the HTTP API whose percent escape does not decode, such as
   `/v1/explain/%E0%A4%A`, is answered with a 400 `validation_error` instead of
   a 500 `internal_error`.
```

**File**: `src/connectors/transports/web.ts` (modified, +9/-1)
```diff
@@ -17,7 +17,15 @@ import { connector_transport, type connector_transport_options } from './base.js
 import { extract_text } from './extractors/file_analysis.js';
 import type { source_capability, source_context, source_document, source_item, source_page, source_query } from './types.js';
 
-const decode = (value: string) => value.replace(/<!\[CDATA\[([\s\S]*?)\]\]>/g, '$1').replace(/&(amp|lt|gt|quot);/g, (entity) => ({ '&amp;': '&', '&lt;': '<', '&gt;': '>', '&quot;': '"' })[entity] ?? entity).trim();
+const named_entities: Record<string, string> = { amp: '&', lt: '<', gt: '>', quot: '"', apos: "'" };
+/** One XML character or entity reference, or the reference unchanged when it is unknown or out of range. */
+const decode_entity = (entity: string, name: string) => {
+    if (name[0] !== '#') return named_entities[name] ?? entity;
+    const code = name[1] === 'x' || name[1] === 'X' ? Number.parseInt(name.slice(2), 16) : Number.parseInt(name.slice(1), 10);
+    return Number.isInteger(code) && code > 0 && code <= 0x10ffff ? String.fromCodePoint(code) : entity;
+};
+// One left-to-right pass, so an escaped reference such as &amp;lt; decodes once, to &lt;.
+const decode = (value: string) => value.replace(/<!\[CDATA\[([\s\S]*?)\]\]>/g, '$1').replace(/&(#[0-9]+|#[xX][0-9a-fA-F]+|[a-zA-Z]+);/g, decode_entity).trim();
 const tag = (xml: string, name: string) => decode(xml.match(new RegExp(`<${name}(?:\\s[^>]*)?>([\\s\\S]*?)<\\/${name}>`, 'i'))?.[1] ?? '');
 
 export type web_transport_options = connector_transport_options & { urls: string[]; id?: string; display_name?: string; headers?: Record<string, string> };
```

**File**: `src/connectors/transports/web_entities.test.ts` (added, +40/-0)
```diff
@@ -0,0 +1,40 @@
+import test from 'node:test';
+import assert from 'node:assert/strict';
+import { rss_transport, sitemap_transport } from './web.js';
+
+const feed = (xml: string) => new rss_transport({
+    feed_url: 'https://blog.example.test/feed.xml',
+    requests_per_second: 1_000,
+    fetch: async () => new Response(xml, { headers: { 'content-type': 'application/rss+xml' } }),
+});
+
+test('feed titles decode numeric references and &apos;', async () => {
+    const page = await feed(`<rss><channel><title>Blog</title>
+        <item><title>It&#039;s here &#8212; &apos;v2&apos; &#x2764;</title><link>https://blog.example.test/a</link></item>
+    </channel></rss>`).list({});
+    assert.equal(page.items[0].name, "It's here \u2014 'v2' \u2764");
+});
+
+test('zero-padded references decode, and an overlong one is kept', async () => {
+    const page = await feed(`<rss><channel>
+        <item><title>It&#000000039;s &#x00000027;ok&#x0000000000027; &#99999999999999999999;</title><link>https://blog.example.test/c</link></item>
+    </channel></rss>`).list({});
+    assert.equal(page.items[0].name, "It's 'ok' &#99999999999999999999;");
+});
+
+test('an escaped reference is decoded once, and malformed or unknown ones are kept', async () => {
+    const page = await feed(`<rss><channel>
+        <item><title>&amp;lt;b&amp;gt; &amp;#039; &#; &#xZZ; &#0; &#1114112; &nbsp;</title><link>https://blog.example.test/b</link></item>
+    </channel></rss>`).list({});
+    assert.equal(page.items[0].name, '&lt;b&gt; &#039; &#; &#xZZ; &#0; &#1114112; &nbsp;');
+});
+
+test('sitemap locations still decode &amp; in query strings', async () => {
+    const sitemap = new sitemap_transport({
+        sitemap_url: 'https://docs.example.test/sitemap.xml',
+        requests_per_second: 1_000,
+        fetch: async () => new Response('<urlset><url><loc>https://docs.example.test/p?a=1&amp;b=2</loc></url></urlset>'),
+    });
+    const page = await sitemap.list({});
+    assert.equal(page.items[0].uri, 'https://docs.example.test/p?a=1&b=2');
+});
```

#### Recent Merged Pull Requests:
- **PR #261** (2026-12-22): chore: release 2.1.5 with audit remediation (@nullure)
- **PR #259** (2026-12-22): fix(dashboard, ci): clarify local replies and restore container checks (@loka0001)
- **PR #256** (2026-12-17): Add a --type (memory_type) filter to LongMemory's memory list CLI command (@chiragroy2007)
- **PR #255** (2026-12-22): fix(connectors): follow symbolic links when follow_symlinks is on (@sarankumar1325)
- **PR #254** (2026-12-22): fix(connectors): decode numeric references and &apos; in feeds and sitemaps (@sarankumar1325)
- **PR #253** (2026-12-22): fix(connectors): keep a zero total and item size in the REST connector (@sarankumar1325)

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

## X. security): close seven reported advisories

**RULE**:
When implementing operations in `CHANGELOG.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in CaviraOSS/LongMemory. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `e18c6700`: security): close seven reported advisories. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `CHANGELOG.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
- Fixed seven code-level advisories:
  - The dashboard proxy validates normalized path segments and the final
    upstream URL, so `..` segments cannot escape `/v1` while the server API key
    is attached.
  - Entity records store a digest of context tokens instead of memory text, and
    entity reads return neither context tokens nor drift context.
  - Recall and explain enforce each asset's visibility and ACL, so teammates
    cannot read private or denied assets from a shared project.
  - Consolidation inherits the strictest source permission instead of emitting
    unrestricted nodes, and consolidations that span privacy scopes are
    readable by nobody.
  - `longmemory serve` re-runs the API-key exposure guard after `--host` and
    `--mcp-http` overrides.
  - `::` and other wildcard binds are no longer classified as loopback, so they
    require an API key.
  - The HTTP server rejects unexpected `Host` headers on loopback binds and
    cross-site `Origin` headers unless the origin is configured.
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `e18c6700` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
