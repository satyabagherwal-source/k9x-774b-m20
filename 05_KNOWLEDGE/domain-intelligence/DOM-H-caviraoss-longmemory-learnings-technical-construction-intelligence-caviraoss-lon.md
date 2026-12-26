# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: caviraoss-longmemory-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "caviraoss-longmemory-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-26T19:18:10.947Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-caviraoss-longmemory-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [caviraoss-longmemory-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-26T19:18:10.947Z`  
> **Learning ID**: `LEARN-EVO-caviraoss-longmemory-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), G (Architecture Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), F (Design Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), B (Product Intelligence), E (Creative Intelligence)
- **Confidence Rating**: 82%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from caviraoss-longmemory-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/caviraoss-longmemory-learnings.md`  
> **Source**: github ([https://github.com/CaviraOSS/LongMemory](https://github.com/CaviraOSS/LongMemory))  
> **Source Version**: `5191fdb7`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-26T19:17:58.026Z  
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
> **Harvest Timestamp**: 2026-12-26T19:17:58.021Z  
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

### Incident Patch 1: `7bba80c3` (2026-12-24)
**Commit Message**: fix(security): close two Qedix findings — path traversal in dashboard proxy and :: wildcard bind

**File**: `dashboard/app/api/longmemory/[...path]/route.ts` (modified, +12/-0)
```diff
@@ -219,6 +219,16 @@ function forbidden(path: string) {
     return NextResponse.json({ error: 'forbidden', message: `Path "${path}" is not exposed through the dashboard proxy` }, { status: 403 })
 }
 
+// Reject URL-normalized paths that contain dot-segment traversal or suspicious chars.
+// Forward-slash nesting (e.g. /v1/recall) is fine — blocked by proxy_target_allowed.
+function normalized_path_safe(pathname: string): boolean {
+    const stripped = pathname.replace(/^\/+/, '')
+    if (!stripped) return true
+    if (/[\u005c\u0000-\u001f]/.test(stripped)) return false
+    if (stripped.split('/').some((segment) => segment === '.' || segment === '..')) return false
+    return true
+}
+
 async function proxy(req: NextRequest, ctx: { params: Promise<{ path?: string[] }> }) {
     const { path: parts = [] } = await ctx.params
     const authorization = authorization_bearer(req.headers.get('authorization'))
@@ -236,6 +246,8 @@ async function proxy(req: NextRequest, ctx: { params: Promise<{ path?: string[]
     if (segments) {
         const candidate = new URL(`${backend}/${segments.map(encodeURIComponent).join('/')}`)
         if (!proxy_target_allowed(candidate)) return forbidden(path)
+        // Defense in depth: reject after WHATWG URL normalization strips `. / ..` segments.
+        if (!normalized_path_safe(candidate.pathname)) return forbidden(path)
         target = candidate
     }
     try {
```

**File**: `dashboard/lib/proxy_path.test.mjs` (modified, +24/-0)
```diff
@@ -5,6 +5,15 @@ import {
     authorization_bearer, safe_dashboard_metadata, dashboard_ingest_body,
 } from './proxy_path.mjs'
 
+// Inline normalized_path_safe mirroring route.ts for testing.
+const normalized_path_safe = (pathname) => {
+    const stripped = pathname.replace(/^\/+/, '')
+    if (!stripped) return true
+    if (/[\u005c\u0000-\u001f]/.test(stripped)) return false
+    if (stripped.split('/').some((segment) => segment === '.' || segment === '..')) return false
+    return true
+}
+
 test('the dashboard proxy accepts only /v1 and /health paths', () => {
     assert.deepEqual(safe_proxy_segments(['v1', 'recall']), ['v1', 'recall'])
     assert.deepEqual(safe_proxy_segments(['health']), ['health'])
@@ -39,6 +48,21 @@ test('a normalized target path must still be under /v1 or /health', () => {
     assert.equal(proxy_target_allowed(new URL('http://127.0.0.1:7331/mcp')), false)
 })
 
+test('normalized_path_safe rejects traversal after WHATWG URL normalization', () => {
+    // Paths that proxy_target_allowed permits — these are checked *first*,
+    // then normalized_path_safe acts as defense-in-depth against
+    // WHATWG URL normalization stripping . / .. segments.
+    assert.equal(normalized_path_safe('/v1/recall'), true)
+    assert.equal(normalized_path_safe('/health'), true)
+    assert.equal(normalized_path_safe('/'), true)
+    // Post-normalization traversal — e.g. backend resolves '../' segments away.
+    assert.equal(normalized_path_safe('/v1/../admin'), false)
+    assert.equal(normalized_path_safe('/health/..'), false)
+    assert.equal(normalized_path_safe('/../etc/passwd'), false)
+    // Null-byte injection in normalized pathname
+    assert.equal(normalized_path_safe('/v1/recall\0inject'), false)
+})
+
 test('compatibility paths still reject traversal segments before any rewrite', () => {
     assert.deepEqual(safe_request_segments(['dashboard', 'stats']), ['dashboard', 'stats'])
     for (const parts of [
```

**File**: `src/server/config.ts` (modified, +2/-1)
```diff
@@ -62,7 +62,8 @@ const bool_alias = (env: NodeJS.ProcessEnv, keys: string[], fallback: boolean) =
     throw new Error(`${keys[0]} must be true or false`);
 };
 
-// `::` and `0.0.0.0` are wildcard binds, not loopback: they accept traffic from every interface.
+// Only real loopback addresses: `127.x.x.x`, `localhost`, `::1`, and their IPv4-mapped forms.
+// `::`, `0.0.0.0` and other wildcard/routable binds must require an API key.
 export function is_loopback_host(host: string): boolean {
     const value = host.trim().toLowerCase().replace(/^\[|\]$/g, '');
     if (!value) return false;
```

---

### Incident Patch 2: `1e8cfecc` (2026-12-26)
**Commit Message**: fix(core): ground a memory only to a fact that states its claims

Without a grounding_ref, ingest attached the top WorldDB search hit. Search
returns every fact that shares a word with the memory, so "the" was enough to
ground an unrelated claim and let it pass strict and world-grounded recall.

Attach the first hit that states every claim of the memory, comparing the
extracted topic, speaker and object. Keep the ref-to-node index on the current
revision of an updated fact, because the speaker is read from that node and the
grounds edge points to it. An explicit grounding_ref and WorldDBAdapter.search
are unchanged.

**File**: `CHANGELOG.md` (modified, +9/-0)
```diff
@@ -18,6 +18,15 @@ All notable changes to LongMemory are documented here. The current project
 follows Semantic Versioning. The archived pre-rewrite releases are retained at
 the end of this file for historical context.
 
+## [Unreleased]
+
+### Fixed
+
+- Ingest no longer grounds a memory to an external fact that only shares words
+  with it. Without a `grounding_ref`, a fact is attached only when it states
+  every claim of the memory. Before, one common word such as "the" was enough
+  for an unrelated claim to pass strict and world-grounded recall.
+
 ## [2.1.6] - 2026-12-24
 
 ### Security
```

**File**: `docs/grounding.md` (modified, +3/-1)
```diff
@@ -49,7 +49,9 @@ Exocortex facts are reached through a `WorldDBAdapter` (`get`, `search`,
 ## Grounding
 
 A subjective memory may be _grounded_ to an external fact through a grounds
-link. Grounding is scored and explainable:
+link. Ingest creates the link when the memory names a `grounding_ref`, or when a
+fact states every claim the memory makes (see [ingest](ingest.md)). Grounding is
+scored and explainable:
 
 ```
 grounding_score = sigmoid(
```

**File**: `docs/ingest.md` (modified, +5/-1)
```diff
@@ -65,7 +65,11 @@ take precedence over text inference.
 - Subjective statements become **endocortex** nodes.
 - A subjective statement can name `grounding_ref`; otherwise the engine searches
   current WorldDB facts and creates an executable `grounds` edge when a matching
-  exocortex node exists.
+  exocortex node exists. A fact matches when every claim extracted from
+  the memory is also extracted from the fact, with the same topic, speaker, and
+  object. Sharing words, or giving the same subject another value, is not a
+  match. To ground a paraphrase, or to tie a memory to a fact it disagrees with,
+  pass `grounding_ref` through the library or the REST API.
 
 Every factual claim receives `valid_from`, `valid_to`, `observed_at`, and
 `recorded_at`. Endocortex facts require grounding by default; preferences remain
```

**File**: `src/core/engine/audit_batch1.test.ts` (modified, +107/-0)
```diff
@@ -503,3 +503,110 @@ test('LM-29 legacy stores without world_placements reopen and ingest without cra
         remove();
     }
 });
+
+const grounding_fixture = async (fact: string) => {
+    const memory = createMemory({ store: 'memory', now: () => at });
+    const external = (await memory.ingest({
+        user_id: 'u1', text: fact, at, external: true, source: { id: 'ops-api', kind: 'api', reliability: 0.95 },
+    })).node;
+    return { memory, fact_ref: external.grounding.worlddb_ref as string };
+};
+
+for (const [reason, fact, text] of [
+    ['shares only function words', 'The weather in Oslo is rainy.', 'The staging database password rotation is on Friday.'],
+    ['shares one content word', 'The server is in Finland.', 'The server password is rotated weekly.'],
+    ['gives the same subject another value', 'The server is in Finland.', 'The server is in Germany.'],
+    ['negates the statement', 'The server is not in Finland.', 'The server is in Finland.'],
+    ['covers only one of two claims', 'The server is in Finland.', 'The server is in Finland. The database is in Germany.'],
+]) {
+    test(`ingest does not ground a memory to a fact that ${reason}`, async () => {
+        const { memory } = await grounding_fixture(fact);
+        const result = await memory.ingest({ user_id: 'u1', text, at });
+        assert.deepEqual(result.node.grounding, { worlddb_ref: null, source_ids: [], grounding_score: 0 });
+        assert.equal(result.edges.some((edge) => edge.type === 'grounds'), false);
+
+        const strict = await memory.recall({ text, mode: 'strict', now: at }) as StrictRecallResult;
+        assert.equal(strict.items.some((item) => item.node.id === result.node.id), false);
+        const grounded = await memory.recall({ text, mode: 'world_grounded', now: at }) as GroundedRecallResult;
+        assert.equal(grounded.items.length, 0);
+        await memory.close();
+    });
+}
+
+for (const [claim, fact, text] of [
+    ['a located_in claim', 'The server is currently in Finland.', 'the server is in Finland'],
+    ['a copula claim', 'The release artifact is signed before tagging.', 'The release artifact is signed before tagging'],
+    ['a claim wrapped over two lines', 'The server is in the Helsinki\ndata center.', 'The server is in the Helsinki data center.'],
+    ['the claim with other spacing', 'The  server is in the  data center.', 'The server is in the data center.'],
+    ['the claim among others', 'The database is in Germany. The server is in Finland.', 'The server is in Finland.'],
+]) {
+    test(`ingest grounds a memory to an external fact that states ${claim}`, async () => {
+        const { memory, fact_ref } = await grounding_fixture(fact);
+        const result = await memory.ingest({ user_id: 'u1', text, at });
+        assert.equal(result.node.grounding.worlddb_ref, fact_ref);
+        assert.equal(result.edges.filter((edge) => edge.type === 'grounds').length, 1);
+
+        const strict = await memory.recall({ text, mode: 'strict', now: at }) as StrictRecallResult;
+        assert.ok(strict.items.some((item) => item.node.id === result.node.id));
+        const grounded = await memory.recall({ text, mode: 'world_grounded', now: at }) as GroundedRecallResult;
+        assert.deepEqual(grounded.items.map((item) => [item.node.id, item.fact_ref]), [[result.node.id, fact_ref]]);
+        await memory.close();
+    });
+}
+
+test('ingest skips a higher-ranked search hit that does not state the claim', async () => {
+    const memory = createMemory({ store: 'memory', now: () => at });
+    const source = { id: 'ops-api', kind: 'api' as const, reliability: 0.95 };
+    // Both facts share every word of the memory, so search breaks the tie by ref.
+    await memory.ingest({
+        user_id: 'u1', text: 'The old server is in Finland and the new one is in Germany.', at, external: true, source, grounding_ref: 'fact:a',
+    });
+    await memory.ingest({ user_id: 'u1', text: 'The new server is in Finland.', at, external: true, source, grounding_ref: 'fact:b' });
+    const result = await memory.ingest({ user_id: 'u1', text: 'The new server is in Finland.', at: at + 1 });
+    assert.equal(result.node.grounding.worlddb_ref, 'fact:b');
+    await memory.close();
+});
+
+for (const text of ["I'm in Paris.", 'Contact me via alice@example.com.']) {
+    test(`ingest compares speakers when it grounds "${text}"`, async () => {
+        const memory = createMemory({ store: 'memory', now: () => at });
+        const external = (await memory.ingest({
+            user_id: 'u1', text, at, speaker: 'Alice', external: true, source: { id: 'ops-api', kind: 'api', reliability: 0.95 },
+        })).node;
+        const same = await memory.ingest({ user_id: 'u1', text, at, speaker: 'Alice' });
+        assert.equal(same.node.grounding.worlddb_ref, external.grounding.worlddb_ref);
+        const other = await memory.ingest({ user_id: 'u1', text, at, speaker: 'Bob' });
+        assert.equal(other.node.
```

**File**: `src/core/engine/claim_extractor.ts` (modified, +5/-0)
```diff
@@ -156,6 +156,11 @@ export function claims_conflict(left: ExtractedClaim, right: ExtractedClaim): bo
     return left.topic === right.topic && left.object !== right.object;
 }
 
+export function claims_match(left: ExtractedClaim, right: ExtractedClaim): boolean {
+    const same = (a: string, b: string): boolean => a.replace(/\s+/g, ' ') === b.replace(/\s+/g, ' ');
+    return same(left.topic, right.topic) && same(left.object, right.object);
+}
+
 export function render_claim(claim: ExtractedClaim): string {
     return claim.predicate.startsWith('table:')
         ? `${claim.subject}: ${claim.predicate.slice(6)} = ${claim.object}`
```

**File**: `src/core/engine/ingest_engine.ts` (modified, +32/-9)
```diff
@@ -33,7 +33,7 @@ import { default_node_state } from '../types/node_state.js';
 import { manual_provenance } from '../types/provenance.js';
 import type { World } from '../types/world.js';
 import { WorldGraph } from '../worlds/recursive_world.js';
-import { claims_conflict, extract_claims, summarize_claims, type ExtractedClaim } from './claim_extractor.js';
+import { claims_conflict, claims_match, extract_claims, summarize_claims, type ExtractedClaim } from './claim_extractor.js';
 import { extract_facets } from './facet_extractor.js';
 import { IngestTransaction } from './ingest_transaction.js';
 import { parse_perception, type MemoryEvent, type ParsedPerception } from './perception_parser.js';
@@ -183,6 +183,16 @@ function node_claims(node: HydroNode): readonly ExtractedClaim[] {
     return node.content.claims ?? extract_claims(node.content.raw);
 }
 
+const is_current = (node: HydroNode): boolean => node.state.status === 'active' && node.temporal.superseded_at === null;
+
+// an index keeps one node per key: a current node before a superseded one, then the latest.
+function replaces(node: HydroNode, prior: HydroNode | undefined): boolean {
+    if (!prior) return true;
+    if (is_current(node) !== is_current(prior)) return is_current(node);
+    return prior.temporal.valid_from < node.temporal.valid_from
+        || (prior.temporal.valid_from === node.temporal.valid_from && prior.temporal.observed_at <= node.temporal.observed_at);
+}
+
 // unlike claims[0], resolves the specific claim a topic key was registered from,
 // so a turn with several clauses reconciles each one against its own history.
 function claim_by_topic(node: HydroNode, topic: string): ExtractedClaim | undefined {
@@ -423,7 +433,23 @@ export class IngestEngine {
     private find_grounding(parsed: ParsedPerception, fact: GroundedFact | null): GroundedFact | null {
         if (fact) return fact;
         if (parsed.event.grounding_ref) return this.worlddb.get(parsed.event.grounding_ref);
-        return this.worlddb.search(parsed.text)[0] ?? null;
+        if (parsed.claims.length === 0) return null;
+        // Search ranks by shared words, so a hit is evidence only when it states every claim of the memory.
+        // Checking the claims' words first avoids extracting claims from every hit.
+        const words = parsed.claims.flatMap((claim) => claim.object.split(/\s+/));
+        this.ensure_relationship_indexes();
+        return this.worlddb.search(parsed.text).find((hit) => {
+            const text = hit.statement.toLowerCase();
+            if (!words.every((word) => text.includes(word))) return false;
+            const stated = this.fact_claims(hit);
+            return parsed.claims.every((claim) => stated.some((other) => claims_match(claim, other)));
+        }) ?? null;
+    }
+
+    // The fact's node knows who spoke, which the statement alone does not. Adapter facts can lack a node or outdate it.
+    private fact_claims(fact: GroundedFact): readonly ExtractedClaim[] {
+        const node = this.graph.get_node(this.grounding_nodes.get(fact.ref) ?? '');
+        return node?.content.raw.trim() === fact.statement ? node_claims(node) : extract_claims(fact.statement);
     }
 
     private contract_for(parsed: ParsedPerception, world: World, grounded: boolean): Contract {
@@ -554,19 +580,16 @@ export class IngestEngine {
     private register_relationship_node(node: HydroNode): void {
         // register every claim the node carries as the "current" pointer for its topic,
         // not just the first one, so later clauses remain reachable for future reconciliation.
-        if (node.metadata.project_event_kind !== 'session_turn' && node.state.status === 'active' && node.temporal.superseded_at === null) {
+        if (node.metadata.project_event_kind !== 'session_turn' && is_current(node)) {
             for (const claim of node_claims(node)) {
                 const key = relationship_key(node.world.world_id, node.metadata.user_id ?? node.provenance.created_by, claim.topic);
                 const prior_id = this.current_claim_nodes.get(key);
                 const prior = prior_id ? this.graph.get_node(prior_id) : undefined;
-                if (!prior || prior.state.status !== 'active' || prior.temporal.superseded_at !== null
-                    || prior.temporal.valid_from < node.temporal.valid_from
-                    || (prior.temporal.valid_from === node.temporal.valid_from && prior.temporal.observed_at <= node.temporal.observed_at)) {
-                    this.current_claim_nodes.set(key, node.id);
-                }
+                if (replaces(node, prior)) this.current_claim_nodes.set(key, node.id);
             }
         }
-        if (node.world.zone === 'exocortex' && node.grounding.worlddb_ref) this.grounding_nodes.set(node.grounding.worlddb_ref, node.id);
+        const fact_ref = node.world.zone === 'exocortex' ? node.grounding.worlddb_ref : null;
+        if (fact_ref && replaces(node, this.graph.ge
```

---

### Incident Patch 3: `905eec2c` (2026-12-22)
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

#### Recent Merged Pull Requests:
- **PR #271** (2026-12-26): fix(cli): list project history from timeline without a target (@hunar2006)
- **PR #269** (2026-12-26): fix(core): ground a memory only to a fact that states its claims (@gvdnikhil)
- **PR #264** (2026-12-24): chore: bump version to 2.1.6 (@nullure)
- **PR #263** (2026-12-24): chore: bump version to 2.1.5.1 (@nullure)
- **PR #262** (2026-12-24): Release/2.1.5 (@nullure)
- **PR #261** (2026-12-22): chore: release 2.1.5 with audit remediation (@nullure)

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

## X. security): close two Qedix findings — path traversal in dashboard proxy and :: w

**RULE**:
When implementing operations in `dashboard/app/api/longmemory/[...path]/route.ts`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in CaviraOSS/LongMemory. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `7bba80c3`: security): close two Qedix findings — path traversal in dashboard proxy and :: wildcard bind. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `dashboard/app/api/longmemory/[...path]/route.ts`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
// Reject URL-normalized paths that contain dot-segment traversal or suspicious chars.
// Forward-slash nesting (e.g. /v1/recall) is fine — blocked by proxy_target_allowed.
function normalized_path_safe(pathname: string): boolean {
    const stripped = pathname.replace(/^\/+/, '')
    if (!stripped) return true
    if (/[\u005c\u0000-\u001f]/.test(stripped)) return false
    if (stripped.split('/').some((segment) => segment === '.' || segment === '..')) return false
    return true
}

        // Defense in depth: reject after WHATWG URL normalization strips `. / ..` segments.
        if (!normalized_path_safe(candidate.pathname)) return forbidden(path)
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `7bba80c3` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
