# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: caviraoss-longmemory-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "caviraoss-longmemory-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-08T15:50:24.498Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-caviraoss-longmemory-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [caviraoss-longmemory-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-08T15:50:24.498Z`  
> **Learning ID**: `LEARN-EVO-caviraoss-longmemory-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), F (Design Intelligence), D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence), B (Product Intelligence), E (Creative Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 70%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from caviraoss-longmemory-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/caviraoss-longmemory-learnings.md`  
> **Source**: github ([https://github.com/CaviraOSS/LongMemory](https://github.com/CaviraOSS/LongMemory))  
> **Source Version**: `0ed80586`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-08T15:49:38.580Z  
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
> **Harvest Timestamp**: 2026-12-08T15:49:38.573Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `CaviraOSS/LongMemory`
- **Description**: Local persistent memory store for LLM applications including claude desktop, github copilot, codex, antigravity, etc.
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json, README.md, Dockerfile
- **Stars / Engagement**: 4618 stars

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

### Incident Patch 1: `0ed80586` (2026-12-08)
**Commit Message**: fix: allow npm trusted publishing authentication

**File**: `.github/workflows/publish-sdks.yml` (modified, +0/-1)
```diff
@@ -56,7 +56,6 @@ jobs:
             - uses: actions/setup-node@v4
               with:
                   node-version: 24
-                  registry-url: https://registry.npmjs.org
                   cache: pnpm
             - run: pnpm install --frozen-lockfile
             - run: pnpm build
```

---

### Incident Patch 2: `9f38e3c4` (2026-12-08)
**Commit Message**: fix: prepare trusted npm releases

**File**: `CHANGELOG.md` (modified, +2/-0)
```diff
@@ -56,6 +56,8 @@ the end of this file for historical context.
 
 ### Fixes
 
+- Updated dashboard dependencies to address reported vulnerabilities and enabled
+  trusted npm publishing with an npm-only manual release option.
 - The dashboard retrieves filtered pages for Memories, activity, and top
   memories, and retrieves compact summaries for statistics and the sector
   timeline instead of downloading complete timeline responses.
```

**File**: `dashboard/package-lock.json` (modified, +427/-197)
```diff
@@ -51,20 +51,20 @@
         "input-otp": "1.4.1",
         "longmemory": "file:..",
         "lucide-react": "^0.454.0",
-        "next": "^16.2.10",
+        "next": "^16.5.1",
         "next-themes": "^0.4.6",
         "react": "^18.3.1",
         "react-chartjs-2": "^5.3.1",
         "react-day-picker": "9.8.0",
         "react-dom": "^18.3.1",
         "react-hook-form": "^7.60.0",
         "react-resizable-panels": "^2.1.7",
-        "sharp": "^0.35.3",
+        "sharp": "^0.35.6",
         "sonner": "^1.7.4",
         "tailwind-merge": "^3.3.1",
         "tailwindcss-animate": "^1.0.7",
         "vaul": "^0.9.9",
-        "zod": "3.25.76"
+        "zod": "^4.6.7"
       },
       "devDependencies": {
         "@tailwindcss/postcss": "^4.1.9",
@@ -79,15 +79,15 @@
       }
     },
     "..": {
-      "name": "longmemory",
-      "version": "1.0.0",
+      "version": "2.1.3",
       "license": "Apache-2.0",
       "dependencies": {
         "@aws-sdk/client-bedrock-runtime": "^3.1093.0",
         "@modelcontextprotocol/sdk": "^1.29.0",
         "better-sqlite3": "^12.11.1",
         "mammoth": "^1.12.0",
         "pdf-parse": "^2.4.5",
+        "stemmer": "^2.0.1",
         "turndown": "^7.2.4",
         "zod": "^4.4.3"
       },
@@ -98,6 +98,7 @@
         "@types/better-sqlite3": "^7.6.13",
         "@types/node": "^20.19.25",
         "@types/turndown": "^5.0.6",
+        "jsonc-parser": "^3.3.1",
         "tsx": "^4.20.6",
         "typescript": "^5.9.3",
         "yaml": "^2.8.1"
@@ -126,9 +127,9 @@
       "license": "MIT"
     },
     "node_modules/@emnapi/runtime": {
-      "version": "1.11.2",
-      "resolved": "https://registry.npmjs.org/@emnapi/runtime/-/runtime-1.11.2.tgz",
-      "integrity": "sha512-kyOl3X0DuTiT1h2ft8r2fYO8JYtU9a9Xis/zBSiGArNaagCOWx90N1k2wxp18czFDH+OgcWGb5ZP/XMt3dcyPA==",
+      "version": "1.11.3",
+      "resolved": "https://registry.npmjs.org/@emnapi/runtime/-/runtime-1.11.3.tgz",
+      "integrity": "sha512-Xz4Tpyki7XyrpbUK1jR1AhdAdaXyhhY4lZ3neLodmhpuWfy2PAQN5B46sAiU4liOXGLkHypn/qU+jvfWSCYYLA==",
       "license": "MIT",
       "optional": true,
       "dependencies": {
@@ -201,9 +202,9 @@
       }
     },
     "node_modules/@img/sharp-darwin-arm64": {
-      "version": "0.35.3",
-      "resolved": "https://registry.npmjs.org/@img/sharp-darwin-arm64/-/sharp-darwin-arm64-0.35.3.tgz",
-      "integrity": "sha512-RMnFX7YQsMoh7lWfcM4NEHHymBX/rLuKNPVM84XE9ONPcaSCDgE7CHIHpSgPcO2xcRthgBy1HfNO319mwhIAkg==",
+      "version": "0.35.6",
+      "resolved": "https://registry.npmjs.org/@img/sharp-darwin-arm64/-/sharp-darwin-arm64-0.35.6.tgz",
+      "integrity": "sha512-KYADSb7k/uEBsH4qROTt7d3Kyw/6EhJ7U3cfAnS3lNLahelMWpLkCNkkYQEcC0fvo2B5v4zbRS+iNvcARKS57A==",
       "cpu": [
         "arm64"
       ],
@@ -219,13 +220,13 @@
         "url": "https://opencollective.com/libvips"
       },
       "optionalDependencies": {
-        "@img/sharp-libvips-darwin-arm64": "1.3.2"
+        "@img/sharp-libvips-darwin-arm64": "1.3.5"
       }
     },
     "node_modules/@img/sharp-darwin-x64": {
-      "version": "0.35.3",
-      "resolved": "https://registry.npmjs.org/@img/sharp-darwin-x64/-/sharp-darwin-x64-0.35.3.tgz",
-      "integrity": "sha512-Xo+5uFBtLN0BKqieTxiFzFPQAUlBbbH5iBKyRX/z1JrbnYsHTfKJnUfL8+p2TPXr1pXqao4eeL4Rl144uDpK9w==",
+      "version": "0.35.6",
+      "resolved": "https://registry.npmjs.org/@img/sharp-darwin-x64/-/sharp-darwin-x64-0.35.6.tgz",
+      "integrity": "sha512-JmPryNzWaIMVgJp0wtGH9Cnzg2y9iZBCh0ZpydpjX81GrrJ6TV5fdZ2iqY/41dzXZNi7zUfNCrOEO/gyxb9WzA==",
       "cpu": [
         "x64"
       ],
@@ -241,20 +242,20 @@
         "url": "https://opencollective.com/libvips"
       },
       "optionalDependencies": {
-        "@img/sharp-libvips-darwin-x64": "1.3.2"
+        "@img/sharp-libvips-darwin-x64": "1.3.5"
       }
     },
     "node_modules/@img/sharp-freebsd-wasm32": {
-      "version": "0.35.3",
-      "resolved": "https://registry.npmjs.org/@img/sharp-freebsd-wasm32/-/sharp-freebsd-wasm32-0.35.3.tgz",
-      "integrity": "sha512-lUxcqWIj2wMQ9BrwNjngcr1gWUr5xgaGThBRqPPalIC2n67Cqj1uPh8NnA/ZhAg8hUbKl+kVHKwgUIwe6ZYPrg==",
+      "version": "0.35.6",
+      "resolved": "https://registry.npmjs.org/@img/sharp-freebsd-wasm32/-/sharp-freebsd-wasm32-0.35.6.tgz",
+      "integrity": "sha512-LJKJXPzEEodPm/sxojGM3Hyw+ZRLEyiGWb7kbFSKp45Myu5z6Nz8AtXvPxRPYLqrovf57fVx2vMJjp8QpyK1kw==",
       "license": "Apache-2.0",
       "optional": true,
       "os": [
         "freebsd"
       ],
       "dependencies": {
-        "@img/sharp-wasm32": "0.35.3"
+        "@img/sharp-wasm32": "0.35.6"
       },
       "engines": {
         "node": ">=20.9.0"
@@ -264,9 +265,9 @@
       }
     },
     "node_modules/@img/sharp-libvips-darwin-arm64": {
-      "version": "1.3.2",
-      "resolved": "https://registry.npmjs.org/@img/sharp-libvips-darwin-arm64/-/sharp-libvips-darwin-arm64-1.3.2.tgz",
-      "integrity": "sha512-9J6ypZFpQBj4YnePGoq/S38w6nz+vqg5WZLrLGY4YuSemdMq47GMLBPO42MzwdGwpg/agZ7xzZcFHa
```

**File**: `dashboard/package.json` (modified, +4/-4)
```diff
@@ -51,20 +51,20 @@
     "input-otp": "1.4.1",
     "longmemory": "file:..",
     "lucide-react": "^0.454.0",
-    "next": "^16.2.10",
+    "next": "^16.5.1",
     "next-themes": "^0.4.6",
     "react": "^18.3.1",
     "react-chartjs-2": "^5.3.1",
     "react-day-picker": "9.8.0",
     "react-dom": "^18.3.1",
     "react-hook-form": "^7.60.0",
     "react-resizable-panels": "^2.1.7",
-    "sharp": "^0.35.3",
+    "sharp": "^0.35.6",
     "sonner": "^1.7.4",
     "tailwind-merge": "^3.3.1",
     "tailwindcss-animate": "^1.0.7",
     "vaul": "^0.9.9",
-    "zod": "3.25.76"
+    "zod": "^4.6.7"
   },
   "devDependencies": {
     "@tailwindcss/postcss": "^4.1.9",
@@ -81,4 +81,4 @@
     "postcss": "$postcss",
     "sharp": "$sharp"
   }
-}
\ No newline at end of file
+}
```

**File**: `package.json` (modified, +1/-1)
```diff
@@ -1,6 +1,6 @@
 {
     "name": "longmemory",
-    "version": "2.1.2",
+    "version": "2.1.3",
     "description": "LongMemory Hydrograph TypeScript package: library, CLI, self-hosted API server, and benchmark harness.",
     "license": "Apache-2.0",
     "author": "CaviraOSS",
```

---

### Incident Patch 3: `02ec09f5` (2026-12-08)
**Commit Message**: Merge pull request #248 from loka0001/fix/project-context-fixed-budget

fix(project): bound fixed context fields within token budget

**File**: `CHANGELOG.md` (modified, +3/-0)
```diff
@@ -112,6 +112,9 @@ the end of this file for historical context.
 - Session turns no longer create false contradictions. Conflict reports are
   compact and paginated, and project memories and conflicts can be archived
   or dismissed through MCP and REST.
+- Project context now bounds summary, constraint, architecture, failure, and
+  next-step text before selecting other content, so those fixed fields cannot
+  consume more than the requested token budget on their own.
 - Notes with newline-separated preferences or facts now keep each claim in
   stored summaries without splitting wrapped lines into separate statements.
 - Embedded project-scoped writes. `longmemory_ingest` with a `project_id`,
```

**File**: `docs/api.md` (modified, +2/-0)
```diff
@@ -156,6 +156,8 @@ Returns the same bounded `longmemory.project-context.v1` coding brief as
 route is read-only and never creates a project hierarchy. The API key fixes the
 server identity used for governed asset access, so callers cannot impersonate a
 different user through request fields.
+Long project summaries and fixed context fields may be shortened or omitted to
+fit the requested `token_budget`.
 
 ```json
 {
```

**File**: `docs/mcp.md` (modified, +3/-0)
```diff
@@ -175,6 +175,9 @@ Space selection precedence:
 4. With several accessible spaces and no explicit scope, reads use `all`; single-space responses keep their shape with additive `space`/`space_label` fields.
 
 `project_context` with `all` returns per-space packets. A missing project yields `project_missing` in the packet and creates nothing.
+When fixed project fields exceed `token_budget`, their text is shortened and
+lower-priority entries are omitted. Constraints are retained ahead of optional
+architecture, failures, and suggested next steps.
 
 ## Authentication
 
```

**File**: `src/core/project/project_context.ts` (modified, +54/-2)
```diff
@@ -46,6 +46,19 @@ const texts = async (memory: long_memory, ids: Iterable<string>): Promise<string
     return values.flatMap((item) => item.node && item.node.state.status === 'active' ? [item.node.content.raw] : []);
 };
 
+const fit_text = (text: string, budget: number): string => {
+    if (count_tokens(text) <= budget) return text;
+    const points = Array.from(text);
+    let low = 0;
+    let high = points.length;
+    while (low < high) {
+        const middle = Math.ceil((low + high) / 2);
+        if (count_tokens(`${points.slice(0, middle).join('')}…`) <= budget) low = middle;
+        else high = middle - 1;
+    }
+    return low ? `${points.slice(0, low).join('')}…` : '';
+};
+
 export async function get_project_context_packet(memory: long_memory, project: ProjectWorld, state: project_state, task: string, token_budget = 2048, skill_matches: project_skill_match[] = [], asset_loadout: memory_asset_loadout | null = null): Promise<project_context_packet> {
     const recalled = await recall_project_memory(memory, project, state, { text: task, token_budget, k: 50 }, 'project_planning');
     const code = await recall_project_memory(memory, project, state, { text: task, token_budget, k: 50 }, 'project_code');
@@ -72,7 +85,8 @@ export async function get_project_context_packet(memory: long_memory, project: P
         suggested_next_steps: state.agent.next_actions.length ? state.agent.next_actions : tasks.slice(0, 5).map((item) => item.task),
         debug_trace: { task, project_world_id: project.root_world_id, planning: recalled.debug_trace, code: code.debug_trace, tokens_used: 0, token_budget, within_budget: true },
     };
-    const fixed = count_tokens(JSON.stringify({
+    // These fields are returned even when recall selects no memories.
+    const fixed_tokens = () => count_tokens(JSON.stringify({
         project_summary: packet.project_summary,
         current_goal: packet.current_goal,
         hard_constraints: packet.hard_constraints,
@@ -83,7 +97,45 @@ export async function get_project_context_packet(memory: long_memory, project: P
         contradictions: packet.contradictions,
         suggested_next_steps: packet.suggested_next_steps,
     }));
-    let used = fixed;
+    if (fixed_tokens() > token_budget) {
+        const text_limit = Math.floor(token_budget / 4);
+        packet.project_summary = fit_text(packet.project_summary, text_limit);
+        if (packet.current_goal) packet.current_goal = fit_text(packet.current_goal, text_limit);
+        packet.hard_constraints = packet.hard_constraints.map((item) => fit_text(item, text_limit));
+        packet.relevant_architecture = packet.relevant_architecture.map((item) => fit_text(item, text_limit));
+        packet.known_failures = packet.known_failures.map((item) => fit_text(item, text_limit));
+        packet.suggested_next_steps = packet.suggested_next_steps.map((item) => fit_text(item, text_limit));
+    }
+    const prune = <K extends 'suggested_next_steps' | 'known_failures' | 'relevant_architecture' | 'open_tasks' | 'active_decisions' | 'hard_constraints'>(field: K) => {
+        if (fixed_tokens() <= token_budget) return;
+        const items = packet[field];
+        let low = 0;
+        let high = items.length;
+        while (low < high) {
+            const middle = Math.ceil((low + high) / 2);
+            packet[field] = items.slice(0, middle) as project_context_packet[K];
+            if (fixed_tokens() <= token_budget) low = middle;
+            else high = middle - 1;
+        }
+        packet[field] = items.slice(0, low) as project_context_packet[K];
+    };
+    for (const field of ['suggested_next_steps', 'known_failures', 'relevant_architecture', 'open_tasks', 'active_decisions', 'hard_constraints'] as const) {
+        prune(field);
+    }
+    if (fixed_tokens() > token_budget) packet.current_goal = null;
+    if (fixed_tokens() > token_budget) {
+        const summary = Array.from(packet.project_summary);
+        let low = 0;
+        let high = summary.length;
+        while (low < high) {
+            const middle = Math.ceil((low + high) / 2);
+            packet.project_summary = summary.slice(0, middle).join('');
+            if (fixed_tokens() <= token_budget) low = middle;
+            else high = middle - 1;
+        }
+        packet.project_summary = summary.slice(0, low).join('');
+    }
+    let used = fixed_tokens();
     for (const conflict of recalled.contradictions) {
         const cost = count_tokens(JSON.stringify(conflict));
         if (used + cost > token_budget) break;
```

**File**: `src/core/project/project_memory.test.ts` (modified, +34/-0)
```diff
@@ -22,6 +22,7 @@ import { ConnectorRegistry } from '../connectors/connector_registry.js';
 import { public_permission } from '../connectors/permission.js';
 import type { SourceDocument } from '../connectors/source_document.js';
 import { createMemory, type long_memory } from '../create_memory.js';
+import { count_tokens } from '../recall/context_builder.js';
 import type { memory_asset_input } from './project_assets.js';
 import { project_memory } from './project_memory.js';
 import type { project_skill_input } from './project_skills.js';
@@ -911,6 +912,39 @@ test('project context bounds conflict text and excludes superseded endpoints', a
     await memory.close();
 });
 
+test('project context bounds fixed summary and constraint fields', async () => {
+    const memory = createMemory({ store: 'memory' });
+    const manager = new project_memory({ memory, tenant_id: 'default', project_id: 'p', name: 'P' });
+    const description = 'Project description '.repeat(300);
+    const constraint = 'Keep the audit trail. '.repeat(300);
+    await manager.createProject({ tenant_id: 'default', project_id: 'p', name: 'P', description });
+    await manager.ingestProjectEvent('p', { kind: 'constraint', text: constraint });
+    for (const budget of [64, 256]) {
+        const packet = await manager.getProjectContext('p', 'planning', budget);
+        const fixed = {
+            project_summary: packet.project_summary,
+            current_goal: packet.current_goal,
+            hard_constraints: packet.hard_constraints,
+            relevant_architecture: packet.relevant_architecture,
+            active_decisions: packet.active_decisions,
+            open_tasks: packet.open_tasks,
+            known_failures: packet.known_failures,
+            contradictions: packet.contradictions,
+            suggested_next_steps: packet.suggested_next_steps,
+        };
+        assert.ok(count_tokens(JSON.stringify(fixed)) <= budget);
+        assert.equal(packet.debug_trace.within_budget, true);
+        if (budget === 256) {
+            assert.ok(packet.project_summary.length > 0);
+            assert.ok(packet.hard_constraints.length > 0);
+        }
+    }
+    const roomy = await manager.getProjectContext('p', 'planning', 4096);
+    assert.equal(roomy.project_summary, description);
+    assert.deepEqual(roomy.hard_constraints, [constraint]);
+    await memory.close();
+});
+
 test('conflict dismissal and memory archival survive reopening and remain project scoped', async () => {
     const directory = mkdtempSync(join(tmpdir(), 'longmemory-conflict-'));
     const db_path = join(directory, 'memory.db');
```

#### Recent Merged Pull Requests:
- **PR #248** (2026-12-08): fix(project): bound fixed context fields within token budget (@loka0001)
- **PR #244** (2026-12-05): fix(dashboard): fetch filtered timeline pages and summaries (@loka0001)
- **PR #243** (closed): fix(server): honor space scoping on GET /v1/entities/:id (@lucivskvn)
- **PR #242** (closed): fix(integrations): bound per-session task and context caches in opencode/kilo plugins (@lucivskvn)
- **PR #241** (closed): fix(cli): restrict .longmemory config file and directory permissions (@lucivskvn)
- **PR #240** (closed): fix(connectors): validate OneDrive cursor URLs before attaching token (@lucivskvn)

---

## 3. Empirical Evidence & Compliance Certification
- **Evidence Provenance**: Fetched directly from verified official GitHub REST API.
- **Zero Disk Footprint**: 0 bytes of unnecessary repository bloat stored locally.
- **TOS & Free-Tier Adherence**: Request pace complied with public API guidelines without fee, penalty, or unauthorized scraping.

---

## 4. Promotion & Integration Status
- **Status**: HARVESTED_DEEP_FORENSIC
- **Master Brain Sync**: Auto-committed to local/remote Master Brain repository.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
