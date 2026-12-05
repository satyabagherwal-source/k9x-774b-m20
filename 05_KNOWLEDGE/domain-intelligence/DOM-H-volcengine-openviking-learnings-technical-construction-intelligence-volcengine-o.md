# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: volcengine-openviking-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "volcengine-openviking-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-05T00:15:54.673Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-volcengine-openviking-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [volcengine-openviking-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-05T00:15:54.673Z`  
> **Learning ID**: `LEARN-EVO-volcengine-openviking-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: D (Research & Knowledge Intelligence), G (Architecture Intelligence), I (Content & Information Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), K (Quality & Verification Intelligence), B (Product Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 67%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from volcengine-openviking-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/volcengine-openviking-learnings.md`  
> **Source**: github ([https://github.com/volcengine/OpenViking](https://github.com/volcengine/OpenViking))  
> **Source Version**: `2b687402`  
> **License**: AGPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-05T00:14:47.800Z  
> **Learning ID**: `learn-github-volcengine-openviking`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): volcengine/OpenViking

> **Canonical Artifact**: `07_PROJECT_LEARNING/volcengine-openviking-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/volcengine/OpenViking](https://github.com/volcengine/OpenViking))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-05T00:14:47.794Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `volcengine/OpenViking`
- **Description**: Self-evolving Context Database for AI Agents. Unify Agent Memory, Knowledge RAG and Skills.
- **Primary Language / Ecosystem**: Python
- **Discovered Manifests / Configurations**: pyproject.toml, Cargo.toml, README.md, Dockerfile
- **Stars / Engagement**: 43211 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: pyproject.toml, Cargo.toml, README.md, Dockerfile.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `agent-plugins/servers/shared/mcp-proxy-core.mjs`
```
// GENERATED FROM examples/agent-hook-plugin/lib. DO NOT EDIT.
/**
 * Shared stdio -> streamable-HTTP MCP proxy core for OpenViking memory plugins.
 *
 * Harness-specific entrypoints provide credential/config loading; this module
 * owns only transport, session retry, SSE parsing, and protocol-clean stdio.
 */

import { statSync } from "node:fs";
import { createInterface } from "node:readline";

import { buildOvHeaders } from "./ov-http.mjs";

const DEFAULT_PROTOCOL_VERSION = "2025-06-18";
const SESSION_HISTORY_TOOL = "session_history";
const DELETE_TIMEOUT_MS = 2000;
const MAX_CONCURRENT_REQUESTS = 16;

class HttpStatusError extends Error {
  constructor(status, statusText, bodyText, messages = []) {
    super(`HTTP ${status}${statusText ? ` ${statusText}` : ""}`);
    this.name = "HttpStatusError";
    this.status = status;
    this.statusText = statusText;
    this.bodyText = bodyText;
    this.messages = messages;
  }
}

function snapshotPaths(paths) {
  const out = new Map();
  for (const path of paths || []) {
    try {
      const st = statSync(path);
      out.set(path, `${st.mtimeMs}:${st.size}`);
    } catch {
      out.set(path, "missing");
    }
  }
  return out;
}

function snapshotsDiffer(a, b) {
  if (a.size !== b.size) return true;
  for (const [key, value] of a.entries()) {
    if (b.get(key) !== value) return true;
  }
  return false;
}

function createSemaphore(limit) {
  let active = 0;
  const queue = [];
  return async function acquire() {
    if (active >= limit) {
      await new Promise((resolve) => queue.push(resolve));
    }
    active += 1;
    let released = false;
    return () => {
      if (released) return;
      released = true;
      active -= 1;
      const next = queue.shift();
      if (next) next();
    };
  };
}

function isRequest(message) {
  return Object.prototype.hasOwnProperty.call(message || {}, "id");
}

function messageId(message) {
  return isRequest(message) ? message.id : undefined;
}

function errorResponse(id, code, message, data) {
  const error = { code, message };
  if (data !== undefined) error.data = data;
  return { jsonrpc: "2.0", id: id ?? null, error };
}

function parseMaybeJson(text) {
  const trimmed = String(text || "").trim();
  if (!trimmed) return null;
  try {
    return JSON.parse(trimmed);
  } catch {
    return null;
  }
}

function parseSseMessages(text) {
  const messages = [];
  let dataLines = [];

  function flush() {
    if (dataLines.length === 0) return;
    const data = dataLines.join("\n").trim();
    dataLines = [];
    if (!data || data === "[DONE]") return;
    messages.push(JSON.parse(data));
  }

  for (const rawLine of String(text || "").split(/\r\n|\r|\n/)) {
    if (rawLine === "") {
      flush();
      continue;
    }
    if (rawLine.startsWith(":")) continue;
    const colon = rawLine.indexOf(":");
    const field = colon === -1 ? rawLine : rawLine.slice(0, colon);
    let value = colon === -1 ? "" : rawLine.slice(colon + 1);
    if (value.startsWith(" ")) value = value.slice(1);
    if (field === "data") dataLines.push(value);
  }
  flush();
  return messages;
}

function parseHttpBody(contentType, text) {
  const ctype = String(contentType || "").toLowerCase();
  if (!String(text || "").trim()) return [];
  if (ctype.includes("text/event-stream")) return parseSseMessages(text);
  const json = parseMaybeJson(text);
  return json == null ? [] : [json];
}

function serializeBodyForError(bodyText) {
  const parsed = parseMaybeJson(bodyText);
  if (parsed?.error?.message) return parsed.error.message;
  if (parsed?.detail) return typeof parsed.detail === "string" ? parsed.detail : JSON.stringify(parsed.detail);
  const compact = String(bodyText || "").replace(/\s+/g, " ").trim();
  return compact.slice(0, 500);
}

function cloneMessage(message) {
  return JSON.parse(JSON.stringify(message));
}

export function createOpenVikingMcpProxy({
  stdin = process.stdin,
  stdout = process.stdout,
  readConfig,
  loggerFactory,
  fetchImpl = globalThis.fetch,
  localToolProvider = null,
  // (params) => the OV session id of the host session making this tools/call,
  // or "" when the harness cannot tell; fills `session_history`'s `session`.
  defaultHistorySession = null,
} = {}) {
  if (typeof fetchImpl !== "function") {
    throw new Error("global fetch is required; use Node.js 18 or newer");
  }
  if (typeof readConfig !== "function") {
    throw new Error("readConfig function is required");
  }
  if (typeof loggerFactory !== "function") {
    throw new Error("loggerFactory function is required");
  }

  let proxyConfig = readConfig();
  let logger = loggerFactory("mcp-proxy", proxyConfig);
  let watchedSnapshot = snapshotPaths(proxyConfig.watchedPaths);
  let sessionId = "";
  let initializeRequest = null;
  let initializedNotification = null;
  let protocolVersion = DEFAULT_PROTOCOL_VERSION;
  let initializeInFlight = null;
  let reinitializeInFlight = null;
  let stdoutChain = Promise.resolve();
  let shuttingDown = false;
  let reinitCounter = 0;
  const acquire = createSemaphore(MAX_CONCURRENT_REQUESTS);

  function log(stage, data) {
    try {
      logger.log(stage, data);
    } catch { /* debug logging must never affect protocol IO */ }
  }

  function logError(stage, err) {
    try {
      logger.logError(stage, err);
    } catch { /* debug logging must never affect protocol IO */ }
  }

  function localTools() {
    if (!localToolProvider || typeof localToolProvider.listTools !== "function") return [];
    const tools = localToolProvider.listTools();
    return Array.isArray(tools) ? tools : [];
  }

  function appendLocalTools(message, outbound) {
    if (message.method !== "tools/list" || !Array.isArray(outbound?.result?.tools)) {
      return outbound;
    }
    const additions = localTools().filter((tool) => tool?.name);
    if (additions.length === 0) return outbound;
    const localNames = new Set(additions.map((tool) => tool.name));
    const upstreamTools = outbound.result.tools.filter((tool) => !localNames.has(tool?.name));
    return {
      ...outbound,
      result: {
        ...outbound.result,
        tools: [...upstreamTools, ...additions],
      },
    };
  }

  async function callLocalTool(message) {
    if (
      message.method !== "tools/call"
      || !localToolProvider
      || typeof localToolProvider.callTool !== "function"
    ) {
      return null;
    }
    const name = message.params?.name;
    if (!localTools().some((tool) => tool?.name === name)) return null;
    reloadIfCredentialFilesChanged("local_tool_call");
    return localToolProvider.callTool(message.params, { config: proxyConfig });
  }

  // A `session` the model passed is kept as is, even one this proxy would not
  // have chosen; only a missing or blank one is filled.
  function withDefaultHistorySession(message) {
    if (
      typeof defaultHistorySession !== "function"
      || message.method !== "tools/call"
      || message.params?.name !== SESSION_HISTORY_TOOL
    ) {
      return message;
    }
    const args = message.params.arguments;
    const given = args && typeof args === "object" ? args.session : undefined;
    if (given != null && (typeof given !== "string" || given.trim())) return message;
    let session = "";
    try {
      session = String(defaultHistorySession(message.params) || "").trim();
    } catch (err) {
      logError("default_history_session", err);
    }
    log("default_history_session", { filled: Boolean(session) });
    if (!session) return message;
    return {
      ...message,
      params: { ...message.params, arguments: { ...(args || {}), session } },
    };
  }

  function reloadConfig(reason) {
    proxyConfig = readConfig();
    logger = loggerFactory("mcp-proxy", proxyConfig);
    watchedSnapshot = snapshotPaths(proxyConfig.watchedPaths);
    log("credentials_reloaded", {
      reason,
      credentialSource: proxyConfig.credentialSource,
      credentialPath: proxyConfig.credentialPath,
      mcpUrl: proxyConfig.mcpUrl,
      hasApiKey: Boolean(proxyConfig.apiKey),
      hasIdentity: Boolean(proxyConfig.account || proxyConfig.user),
      hasPeer: Boolean(proxyConfig.peerId),
    });
  }

  function reloadIfCredentialFilesChanged(reason) {
    const next = snapshotPaths(proxyConfig.watchedPaths);
    if (!snapshotsDiffer(watchedSnapshot, next)) return false;
    reloadConfig(reason);
    return true;
  }

  function headersForRequest(includeSession = true) {
    const built = buildOvHeaders(proxyConfig, {
      actorPeerId: proxyConfig.peerId,
      extraHeaders: {
        "Accept": "application/json, text/event-stream",
        // Always the proxy's current version (default, then server-negotiated) —
        // never the client's un-negotiated ask, which strict upstreams reject
        // with HTTP 400 before initialize negotiation can run.
        "MCP-Protocol-Version": protocolVersion,
        ...(includeSession && sessionId ? { "Mcp-Session-Id": sessionId } : {}),
      },
    });
    // Operator-supplied extras (OPENVIKING_EXTRA_HEADERS) merged with the
    // proxy's own headers winning — the env-only escape hatch fills gaps for
    // strict private-gateway upstreams (tenant/vault names, region hints)
    // without letting a stray env var override authentication or session
    // negotiation.
    const opExtras = proxyConfig.extraHeaders;
    if (opExtras && typeof opExtras === "object") {
      return { ...opExtras, ...built };
    }
    return built;
  }

  function writeMessage(obj) {
    const line = `${JSON.stringify(obj)}\n`;
    stdoutChain = stdoutChain
      .then(() => new Promise((resolve) => stdout.write(line, resolve)))
      .catch(() => {});
    return stdoutChain;
  }

  function mapError(message, err) {
    const id = messageId(message);
    if (err instanceof HttpStatusError) {
      if (err.status === 401 || err.status === 403) {
        return errorResponse(
          id,
          -32001,
          `OpenViking MCP authentication failed (HTTP ${err.statu
```

### Core Architecture Module: `benchmark/RAG/src/core/judge_util.py`
```
import json
import re

from langchain_core.messages import HumanMessage, SystemMessage


def llm_grader(
    llm_client,
    model: str,
    question: str,
    gold_answer: str or list,
    response: str,
    dataset_name: str = "Locomo"
) -> dict:
    """
    Use an LLM as a judge to score a generated answer against a gold answer.

    Return format:
    {
        "score": int,          # LoCoMo: 0 or 4; Qasper/Generic: 0~4
        "reasoning": str,      # grading explanation or fallback parse info
        "prompt_type": str     # which prompt template was used
    }
    """

    dataset_name_lower = (dataset_name or "").lower()
    content = ""
    score = 0
    reasoning = "No reasoning provided."
    prompt_type = "Generic_0-4"
    
    # Handle case when gold_answer is a list
    if isinstance(gold_answer, list):
        gold_answer_str = " | ".join(gold_answer)
    else:
        gold_answer_str = gold_answer

    # -------------------------
    # 1) Route by dataset
    # -------------------------
    if "locomo" in dataset_name_lower:
        prompt_type = "Locomo_0or4"

        system_prompt = """
You are an expert grader that determines if answers to questions match a gold standard answer
"""

        ACCURACY_PROMPT = f"""
Your task is to label an answer to a question by assigning a score of 4 or 0. You will be given the following data:
(1) a question (posed by one user to another user),
(2) a 'gold' (ground truth) answer,
(3) a generated answer

which you will score as 4 or 0.
The point of the question is to ask about something one user should know about the other user based on their prior conversations.
The gold answer will usually be a concise and short answer that includes the referenced topic, for example:
Question: Do you remember what I got the last time I went to Hawaii?
Gold answer: A shell necklace
The generated answer might be much longer, but you should be generous with your grading - as long as it touches on the same topic as the gold answer, it should be counted as correct.
For time related questions, the gold answer will be a specific date, month, year, etc. The generated answer might be much longer or use relative time references (like "last Tuesday" or "next month"), but you should be generous with your grading - as long as it refers to the same date or time period as the gold answer, it should be counted as correct. Even if the format differs (e.g., "May 7th" vs "7 May"), consider it correct if it's the same date.

Scoring rule:
- Output score 4 if the generated answer should be considered CORRECT.
- Output score 0 if the generated answer should be considered WRONG.

Now it's time for the real question:
Question: {question}
Gold answer: {gold_answer_str}
Generated answer: {response}

First, provide a short (one sentence) explanation of your reasoning.
Respond with JSON only: {{"score": 4 or 0, "reasoning": "your explanation"}}
"""

    else:
        prompt_type = "Generic_0-4"

        system_prompt = """
You are an expert evaluator scoring how well an AI-generated answer matches a gold standard (ground truth).
"""

        ACCURACY_PROMPT = f"""
Please score the Generated Answer against the Gold Answers on a scale of 0 to 4.

[Evaluation Rubric]
- Score 4 (Perfect): Fully and accurately captures the core meaning and key facts of any of the Gold Answers. Additional relevant explanation or context is acceptable and does NOT reduce the score, as long as it is consistent with and does not contradict the Gold Answers. Minor differences in wording, capitalization, punctuation, or phrasing are acceptable if the core meaning is preserved.
- Score 3 (Good): Correctly captures the main answer and most key facts, but has minor issues such as slight imprecision, small omissions of non-critical details, or wording that is somewhat vague or ambiguous. The overall answer is still clearly correct.
- Score 2 (Partial): Partially correct, but missing at least one important fact, condition, or detail needed for a fully correct answer. The answer is related to the correct topic, but is incomplete or insufficient.
- Score 1 (Poor): Mostly incorrect, seriously incomplete, or only weakly related to the Gold Answers.
- Score 0 (Wrong): Incorrect, contradictory to the Gold Answers, or contains fabricated / hallucinated core content.

Important Notes:
- Gold answers are multiple possible correct answers separated by " | ". The generated answer only needs to match any one of them.
- The gold answers may be concise, but the generated answer can be longer and include additional explanations - this is acceptable for Score 4 as long as the core information is correct.
- Do NOT penalize for additional relevant information that doesn't contradict the gold answers. Examples of acceptable extra information: titles ("King Padella" vs "Padella"), locations ("Paflagonia" vs "the capital of Paflagonia"), or additional context that supports the answer.
- Only penalize for actual incorrect information, missing key facts, or contradictions.
- Ignore minor differences in capitalization (e.g., "CRIM TARTARY" vs "Crim Tartary") or punctuation (e.g., with or without a period at the end).

Question: {question}
Gold Answers: {gold_answer_str}
Generated Answer: {response}

First, briefly explain the rating in 1 sentence. Then output the integer score.
Respond ONLY with a JSON object: {{"score": 0 to 4, "reasoning": "string"}}
"""

    messages = [
        SystemMessage(content=system_prompt),
        HumanMessage(content=ACCURACY_PROMPT),
    ]

    # -------------------------
    # 2) Unified invoke + parse
    # -------------------------
    try:
        resp = llm_client.invoke(messages)
        content = resp.content if resp and hasattr(resp, "content") else ""

        result = json.loads(content)
        score = int(result.get("score", 0))
        reasoning = result.get("reasoning", "No reasoning provided.")

        # Clamp score by dataset
        if "locomo" in dataset_name_lower:
            # LoCoMo only allows 0 or 4
            score = 4 if score == 4 else 0
        else:
            # Other datasets allow 0~4
            score = max(0, min(4, score))

    except Exception:
        # -------------------------
        # 3) Unified fallback parse
        # -------------------------
        text = (content or "").strip()
        reasoning = (
            f"Parse fallback from raw output: {text}"
            if text
            else "Parse failed or model invocation failed. Defaulted to 0."
        )

        # First try: JSON-like score field
        match = re.search(r'"score"\s*:\s*([0-4])', text)
        if match:
            score = int(match.group(1))
        else:
            # Second try: any standalone integer 0~4 in text
            match = re.search(r'\b([0-4])\b', text)
            if match:
                score = int(match.group(1))
            else:
                score = 0

        # Dataset-specific clamp
        if "locomo" in dataset_name_lower:
            score = 4 if score == 4 else 0
        else:
            score = max(0, min(4, score))

    return {
        "score": score,
        "reasoning": reasoning,
        "prompt_type": prompt_type,
    }

```

### Core Architecture Module: `benchmark/RAG/src/core/llm_client.py`
```
import time
from langchain_openai import ChatOpenAI
from langchain_core.messages import HumanMessage


class LLMClientWrapper:
    def __init__(self, config: dict, api_key: str):
        self.llm = ChatOpenAI(
            model=config['model'],
            temperature=config['temperature'],
            api_key=api_key,
            base_url=config['base_url']
        )
        self.retry_count = 3

    def generate(self, prompt: str) -> str:
        """Call LLM to generate answer with simple exponential backoff retry"""
        last_err = None
        for attempt in range(self.retry_count):
            try:
                resp = self.llm.invoke([HumanMessage(content=prompt)])
                return resp.content
            except Exception as e:
                last_err = e
                if attempt < self.retry_count - 1:
                    time.sleep(1.5 * (attempt + 1))

        raise RuntimeError(
            f"LLM generate failed after {self.retry_count} retries: {type(last_err).__name__}: {last_err}"
        ) from last_err

```

### Core Architecture Module: `benchmark/RAG/src/core/logger.py`
```
import logging
import os


def setup_logging(log_file):
    os.makedirs(os.path.dirname(log_file), exist_ok=True)

    logger = logging.getLogger("Benchmark")
    logger.setLevel(logging.INFO)
    logger.handlers = []

    formatter = logging.Formatter("%(asctime)s | %(levelname)-7s | %(message)s")

    fh = logging.FileHandler(log_file, mode="a", encoding="utf-8")
    fh.setFormatter(formatter)
    logger.addHandler(fh)

    sh = logging.StreamHandler()
    sh.setFormatter(formatter)
    logger.addHandler(sh)

    return logger


def get_logger() -> logging.Logger:
    return logging.getLogger("Benchmark")

```

### Core Architecture Module: `benchmark/RAG/src/core/metrics.py`
```
import re
import string
import collections
from typing import List


class MetricsCalculator:
    @staticmethod
    def normalize_answer(s):
        """Normalize answer text: remove punctuation, convert to lowercase, remove articles"""
        s = str(s).replace(',', "") 
        def remove_articles(text): return re.sub(r'\b(a|an|the|and)\b', ' ', text)
        def white_space_fix(text): return ' '.join(text.split())
        def remove_punc(text):
            exclude = set(string.punctuation)
            return ''.join(ch for ch in text if ch not in exclude)
        return white_space_fix(remove_articles(remove_punc(s.lower())))

    @staticmethod
    def calculate_f1(prediction: str, ground_truth: str) -> float:
        pred_tokens = MetricsCalculator.normalize_answer(prediction).split()
        truth_tokens = MetricsCalculator.normalize_answer(ground_truth).split()
        common = collections.Counter(pred_tokens) & collections.Counter(truth_tokens)
        num_same = sum(common.values())
        if num_same == 0: return 0.0
        precision = 1.0 * num_same / len(pred_tokens)
        recall = 1.0 * num_same / len(truth_tokens)
        return (2 * precision * recall) / (precision + recall)

    @staticmethod
    def check_refusal(text: str) -> bool:
        refusals = ["not mentioned", "no information", "cannot be answered", "none", "unknown", "don't know"]
        return any(r in text.lower() for r in refusals)

    @staticmethod
    def check_recall(retrieved_texts: List[str], evidence_list: List[str], soft_threshold: float = 0.8, min_soft_match_tokens: int = 4) -> float:
        """
        Calculate retrieval recall combining strict substring matching with dynamic token-based soft matching.
        
        Approach:
        - Combine and preprocess: concatenate multiple retrieved text chunks into a single string.
        - Strict matching first: check if evidence exists as a complete substring in the combined retrieved text.
        - Length blocking mechanism: calculate effective token count of evidence. If below threshold (e.g., short IDs or entities), directly determine no hit after strict match failure, prohibiting soft matching.
        - Soft matching fallback: for long text evidence, calculate token coverage in retrieved text, consider hit if threshold is met.
        - Equal weighting: each evidence has equal weight, final score is hit count / total count.
        
        Args:
            retrieved_texts: List[str], list of text chunks returned by retrieval module (required)
            evidence_list: List[str], ground truth evidence list containing IDs or long text evidence (required)
            soft_threshold: float, coverage threshold for soft matching to be considered a hit (optional, 0.0~1.0, default 0.8)
            min_soft_match_tokens: int, minimum effective token count threshold allowing fallback to soft matching (optional, default 4. Short texts below this length require strict matching)
            
        Returns:
            float, retrieval recall score, range 0.0 to 1.0
        """
        if not evidence_list: 
            return 0.0 
            
        combined_retrieved = " ".join(retrieved_texts)
        
        normalized_retrieved = MetricsCalculator.normalize_answer(combined_retrieved)
        ret_tokens = set(normalized_retrieved.split())
        
        hit_count = 0
        
        for evidence in evidence_list:
            if evidence in combined_retrieved:
                hit_count += 1
                continue
                
            normalized_ev = MetricsCalculator.normalize_answer(evidence)
            ev_tokens = set(normalized_ev.split())
            
            if not ev_tokens:
                continue
                
            if len(ev_tokens) < min_soft_match_tokens:
                continue
                
            overlap_count = len(ev_tokens & ret_tokens)
            coverage = overlap_count / len(ev_tokens)
            
            if coverage >= soft_threshold:
                hit_count += 1
                
        return hit_count / len(evidence_list)

```

### Core Architecture Module: `benchmark/RAG/src/core/monitor.py`
```
import threading
import time
from dataclasses import dataclass


@dataclass
class MonitorStats:
    active_threads: int = 0
    completed_tasks: int = 0
    failed_tasks: int = 0
    total_tokens: int = 0
    start_time: float = 0.0


class BenchmarkMonitor:
    def __init__(self):
        self._lock = threading.Lock()
        self.stats = MonitorStats()
        self.stats.start_time = time.time()

    def worker_start(self):
        with self._lock:
            self.stats.active_threads += 1

    def worker_end(self, tokens=0, success=True):
        with self._lock:
            self.stats.active_threads -= 1
            self.stats.completed_tasks += 1
            self.stats.total_tokens += tokens
            if not success:
                self.stats.failed_tasks += 1

    def get_status_dict(self):
        """Return real-time status dictionary for tqdm progress bar display"""
        elapsed = time.time() - self.stats.start_time
        qps = self.stats.completed_tasks / elapsed if elapsed > 0 else 0
        
        tokens = self.stats.total_tokens
        if tokens > 1_000_000:
            token_str = f"{tokens/1_000_000:.1f}M"
        elif tokens > 1_000:
            token_str = f"{tokens/1_000:.1f}k"
        else:
            token_str = str(tokens)

        return {
            "Active": self.stats.active_threads,
            "QPS": f"{qps:.2f}",
            "Tokens": token_str,
            "Errs": self.stats.failed_tasks
        }

```

### Core Architecture Module: `benchmark/RAG/src/core/vector_store.py`
```
import os
import sys
import time
from pathlib import Path
from typing import List

sys.path.append(str(Path(__file__).parent.parent))

import tiktoken
from adapters.base import StandardDoc
from openviking_sdk import SyncHTTPClient


class VikingStoreWrapper:
    def __init__(self):
        self.client = SyncHTTPClient()
        self.client.initialize()

        try:
            self.enc = tiktoken.get_encoding("cl100k_base")
        except Exception as e:
            print(f"[Warning] tiktoken init failed: {e}")
            self.enc = None

    def count_tokens(self, text: str) -> int:
        if not text or not self.enc:
            return 0
        return len(self.enc.encode(str(text)))

    def ingest(
        self, samples: List[StandardDoc], max_workers=10, monitor=None, ingest_mode="per_file"
    ) -> dict:
        start_time = time.time()
        total_input_tokens = 0
        total_output_tokens = 0
        total_embedding_tokens = 0

        if not samples:
            return {"time": time.time() - start_time, "input_tokens": 0, "output_tokens": 0}

        if ingest_mode == "directory":
            doc_paths = [os.path.abspath(s.doc_path) for s in samples]
            common_ancestor = None
            if doc_paths:
                try:
                    common_ancestor = os.path.commonpath(doc_paths)
                except ValueError:
                    common_ancestor = None

            if common_ancestor:
                result = self.client.add_resource(
                    path=common_ancestor,
                    wait=True,
                    options={"telemetry": True},
                )
                telemetry = result.get("telemetry", {})
                summary = telemetry.get("summary", {})
                tokens = summary.get("tokens", {})
                llm_tokens = tokens.get("llm", {})
                embedding_tokens = tokens.get("embedding", {})
                total_input_tokens = llm_tokens.get("input", 0)
                total_output_tokens = llm_tokens.get("output", 0)
                total_embedding_tokens = embedding_tokens.get("total", 0)
            else:
                for sample in samples:
                    result = self.client.add_resource(
                        path=sample.doc_path,
                        wait=True,
                        options={"telemetry": True},
                    )
                    telemetry = result.get("telemetry", {})
                    summary = telemetry.get("summary", {})
                    tokens = summary.get("tokens", {})
                    llm_tokens = tokens.get("llm", {})
                    embedding_tokens = tokens.get("embedding", {})
                    total_input_tokens += llm_tokens.get("input", 0)
                    total_output_tokens += llm_tokens.get("output", 0)
                    total_embedding_tokens += embedding_tokens.get("total", 0)
        else:
            for sample in samples:
                result = self.client.add_resource(
                    path=sample.doc_path,
                    wait=True,
                    options={"telemetry": True},
                )
                telemetry = result.get("telemetry", {})
                summary = telemetry.get("summary", {})
                tokens = summary.get("tokens", {})
                llm_tokens = tokens.get("llm", {})
                embedding_tokens = tokens.get("embedding", {})
                total_input_tokens += llm_tokens.get("input", 0)
                total_output_tokens += llm_tokens.get("output", 0)
                total_embedding_tokens += embedding_tokens.get("total", 0)

        return {
            "time": time.time() - start_time,
            "input_tokens": total_input_tokens,
            "output_tokens": total_output_tokens,
            "embedding_tokens": total_embedding_tokens,
        }

    def retrieve(self, query: str, topk: int, target_uri: str = "viking://resources"):
        """Execute retrieval"""
        return self.client.find(
            query=query,
            target_uri=target_uri,
            limit=topk,
        )

    def read_resource(self, uri: str) -> str:
        """Read resource content"""
        return str(self.client.read(uri))

    def clear(self):
        """Clear the store"""
        self.client.rm("viking://resources", recursive=True)

```

### Core Architecture Module: `benchmark/cuvs/run_service_concurrency_benchmark.py`
```
#!/usr/bin/env python3
"""Benchmark OpenViking's async vector-service facade under concurrency.

This is the pre-embedding service layer: requests go through
VikingVectorIndexBackend and its asyncio.to_thread adapter, but use precomputed
query vectors so embedding and HTTP do not obscure vector-search scheduling.
"""

from __future__ import annotations

import argparse
import asyncio
import gc
import json
import os
import shutil
import statistics
import sys
import tempfile
import time
from datetime import datetime, timezone
from pathlib import Path
from typing import Any, Callable, Sequence

import numpy as np

BENCHMARK_DIR = Path(__file__).resolve().parent
if str(BENCHMARK_DIR) not in sys.path:
    sys.path.insert(0, str(BENCHMARK_DIR))
if not __package__:
    sys.path.insert(0, str(BENCHMARK_DIR.parents[1]))

from run_collection_benchmark import parse_positive_int_list  # noqa: E402
from run_index_benchmark import percentile, prepare_dataset, runtime_metadata  # noqa: E402

from benchmark.vector_config import BenchmarkVectorConfigResolver  # noqa: E402
from openviking.server.identity import RequestContext, Role  # noqa: E402
from openviking.storage.viking_vector_index_backend import (  # noqa: E402
    VikingVectorIndexBackend,
)
from openviking_cli.session.user_id import UserIdentifier  # noqa: E402
from openviking_cli.utils.config.vectordb_config import (  # noqa: E402
    CuVSConfig,
    VectorDBBackendConfig,
)

SUPPORTED_BACKENDS = ("native", "cuvs_brute_force", "auto_cuvs_background")
ACCOUNT_ID = "benchmark"


def collection_schema(collection_name: str, dimension: int) -> dict[str, Any]:
    return {
        "CollectionName": collection_name,
        "Fields": [
            {"FieldName": "id", "FieldType": "string", "IsPrimaryKey": True},
            {"FieldName": "vector", "FieldType": "vector", "Dim": dimension},
            {"FieldName": "account_id", "FieldType": "string"},
            {"FieldName": "uri", "FieldType": "path"},
            {"FieldName": "uniform_bucket", "FieldType": "int64"},
            {"FieldName": "row_number", "FieldType": "int64"},
        ],
        "ScalarIndex": ["account_id", "uri", "uniform_bucket", "row_number"],
    }


def make_record(row_index: int, vector: Sequence[float]) -> dict[str, Any]:
    record_id = f"record-{row_index}"
    return {
        "id": record_id,
        "vector": list(vector),
        "account_id": ACCOUNT_ID,
        "uri": f"viking://resources/bench/cuvs-service/{record_id}",
        "uniform_bucket": row_index % 1000,
        "row_number": row_index,
    }


def make_config(
    backend: str,
    *,
    project_path: Path,
    collection_name: str,
    dimension: int,
    filter_cache_size: int,
    auto_rebuild_debounce_ms: int,
) -> VectorDBBackendConfig:
    common = {
        "name": collection_name,
        "path": str(project_path),
        "index_name": "default",
        "distance_metric": "cosine",
        "dimension": dimension,
        "sparse_weight": 0.0,
    }
    if backend == "native":
        return VectorDBBackendConfig(backend="local", **common)
    if backend == "cuvs_brute_force":
        return VectorDBBackendConfig(
            backend="cuvs",
            cuvs=CuVSConfig(
                algorithm="brute_force",
                fallback_to_native=False,
                filter_cache_size=filter_cache_size,
            ),
            **common,
        )
    if backend == "auto_cuvs_background":
        return VectorDBBackendConfig(
            backend="local",
            cuvs=CuVSConfig(
                algorithm="brute_force",
                auto_enable=True,
                auto_background_rebuild=True,
                auto_rebuild_debounce_ms=auto_rebuild_debounce_ms,
                filter_cache_size=filter_cache_size,
            ),
            **common,
        )
    raise ValueError(f"Unsupported backend: {backend}")


async def wait_for_background_rebuild(manager: VikingVectorIndexBackend, timeout: float) -> float:
    index = manager._shared_adapter.get_collection().get_index("default")
    wait = getattr(index, "wait_for_background_rebuild", None)
    if wait is None:
        raise RuntimeError("auto background benchmark could not access the local index worker")
    started = time.perf_counter()
    completed = await asyncio.to_thread(wait, timeout)
    elapsed = time.perf_counter() - started
    if not completed:
        raise RuntimeError(f"auto background rebuild did not complete within {timeout}s")
    return elapsed


def concurrent_summary(
    latencies_ms: Sequence[float],
    *,
    wall_seconds: float,
    request_count: int,
    success_count: int,
    error_count: int,
) -> dict[str, Any]:
    return {
        "request_count": request_count,
        "success_count": success_count,
        "error_count": error_count,
        "wall_seconds": wall_seconds,
        "qps": success_count / wall_seconds if wall_seconds else 0.0,
        "latency_ms": {
            "mean": statistics.fmean(latencies_ms) if latencies_ms else 0.0,
            "p50": percentile(latencies_ms, 0.50),
            "p95": percentile(latencies_ms, 0.95),
            "p99": percentile(latencies_ms, 0.99),
            "max": max(latencies_ms, default=0.0),
        },
        "raw_latency_ms": list(latencies_ms),
    }


async def run_request_set(
    manager: Any,
    ctx: RequestContext,
    queries: np.ndarray,
    *,
    concurrency: int,
    request_count: int,
    k: int,
    filter_factory: Callable[[int], dict[str, Any] | None],
) -> dict[str, Any]:
    semaphore = asyncio.Semaphore(concurrency)
    start_event = asyncio.Event()
    query_lists = [row.tolist() for row in queries]

    async def one_request(request_index: int) -> tuple[float, str | None]:
        await start_event.wait()
        async with semaphore:
            started = time.perf_counter()
            try:
                records = await manager.query(
                    query_vector=query_lists[request_index % len(query_lists)],
                    filter=filter_factory(request_index),
                    limit=k,
                    output_fields=["id"],
                    ctx=ctx,
                )
                latency_ms = (time.perf_counter() - started) * 1000.0
                if len(records) != k:
                    return latency_ms, f"expected {k} results, received {len(records)}"
                return latency_ms, None
            except Exception as exc:
                latency_ms = (time.perf_counter() - started) * 1000.0
                return latency_ms, f"{type(exc).__name__}: {exc}"

    tasks = [asyncio.create_task(one_request(index)) for index in range(request_count)]
    await asyncio.sleep(0)
    wall_started = time.perf_counter()
    start_event.set()
    outcomes = await asyncio.gather(*tasks)
    wall_seconds = time.perf_counter() - wall_started
    latencies = [latency for latency, _ in outcomes]
    errors = [error for _, error in outcomes if error is not None]
    result = concurrent_summary(
        latencies,
        wall_seconds=wall_seconds,
        request_count=request_count,
        success_count=request_count - len(errors),
        error_count=len(errors),
    )
    result["errors"] = errors[:10]
    return result


def uniform_filter(selectivity: float) -> dict[str, Any]:
    upper_bound = max(1, int(1000 * selectivity))
    return {"op": "range", "field": "uniform_bucket", "lt": upper_bound}


def unique_filter(request_index: int, vector_count: int, salt: int) -> dict[str, Any]:
    width = max(10, min(100, vector_count))
    span = max(1, vector_count - width + 1)
    start = ((request_index + salt) * 997) % span
    return {
        "op": "range",
        "field": "row_number",
        "gte": start,
        "lt": start + width,
    }


async def ingest_dataset(
    manager: VikingVectorIndexBackend,
    dataset: np.ndarray,
    *,
    batch_size: int,
) -> dict[str, Any]:
    # Benchmark setup uses the shared adapter's batch API. Timed requests below
    # go through the public async service facade.
    adapter = manager._shared_adapter
    started = time.perf_counter()
    for start in range(0, dataset.shape[0], batch_size):
        stop = min(start + batch_size, dataset.shape[0])
        records = [make_record(index, dataset[index].tolist()) for index in range(start, stop)]
        await asyncio.to_thread(adapter.upsert, records)
    total_seconds = time.perf_counter() - started
    return {
        "total_seconds": total_seconds,
        "records_per_second": dataset.shape[0] / total_seconds if total_seconds else 0.0,
    }


async def warm_query(
    manager: VikingVectorIndexBackend,
    ctx: RequestContext,
    query: Sequence[float],
    *,
    filter: dict[str, Any] | None,
    k: int,
) -> float:
    started = time.perf_counter()
    records = await manager.query(
        query_vector=list(query),
        filter=filter,
        limit=k,
        output_fields=["id"],
        ctx=ctx,
    )
    if len(records) != k:
        raise RuntimeError(f"Warm query returned {len(records)} records, expected {k}")
    return (time.perf_counter() - started) * 1000.0


async def run_cached_scenario(
    manager: VikingVectorIndexBackend,
    ctx: RequestContext,
    queries: np.ndarray,
    *,
    name: str,
    filter: dict[str, Any] | None,
    concurrency_levels: Sequence[int],
    request_count: int,
    k: int,
) -> dict[str, Any]:
    initial_filter_ms = await warm_query(manager, ctx, queries[0], filter=filter, k=k)
    results = []
    for concurrency in concurrency_levels:
        await warm_query(manager, ctx, queries[0], filter=filter, k=k)
        result = await run_request_set(
            manager,
            ctx,
            queries,
            concurrency=concurrency,
            request_count=request_count,
            k=k,
            filter_factory=lambda _index, value=filter: value,
        )
        result["concurrency"] = concurrency
        results.append(result)
    return {
        "name": name
```

### Core Architecture Module: `benchmark/locomo/vikingbot/progress_utils.py`
```
"""Shared progress bar utilities for LoCoMo benchmark scripts.

Provides a four-state progress bar (successful / failed / running / pending) built on
top of ``rich.progress``, plus helpers for both threaded and asyncio
scenarios.
"""

from __future__ import annotations

import sys
import time
from typing import Optional

from rich.console import Console
from rich.progress import (
    Progress,
    ProgressColumn,
    Task,
    TaskID,
    TextColumn,
)
from rich.table import Column
from rich.text import Text

from openviking.session.train.components.progress import ProgressSummaryColumn


def format_duration(seconds: float) -> str:
    """Format a duration as compact h/m/s text for progress displays."""
    total_seconds = max(0, int(round(seconds)))
    hours, remainder = divmod(total_seconds, 3600)
    minutes, secs = divmod(remainder, 60)
    if hours:
        return f"{hours}h{minutes:02d}m{secs:02d}s"
    if minutes:
        return f"{minutes}m{secs:02d}s"
    return f"{secs}s"


class ElapsedTimeColumn(ProgressColumn):
    """Render wall-clock elapsed time for a progress task."""

    def render(self, task: Task) -> Text:
        started_at = task.fields.get("started_at")
        if started_at is None:
            return Text("elapsed: 0s", style="dim")
        elapsed = format_duration(time.monotonic() - float(started_at))
        return Text(f"elapsed: {elapsed}", style="dim")


# ---------------------------------------------------------------------------
# Multi-state bar column
# ---------------------------------------------------------------------------


class ThreeStateBarColumn(ProgressColumn):
    """A progress bar that renders four states: successful / failed / running / pending.

    - **successful** = solid green
    - **failed**     = solid red
    - **running**    = shaded yellow
    - **pending**    = hollow / background

    The number of in-flight items is read from
    ``task.fields.get("running", 0)``.  The total bar width maps to
    ``task.total``; ``task.completed`` is the processed count and
    ``task.fields["failed"]`` splits failures out of that processed count.
    """

    def __init__(
        self,
        bar_width: int = 28,
        style: str = "bar.complete",
        running_style: str = "bar.finished",
        complete_style: Optional[str] = None,
        finished_style: Optional[str] = None,
        pulse_style: str = "bar.pulse",
        table_column: Optional[Column] = None,
    ) -> None:
        super().__init__(table_column=table_column or Column(ratio=1, no_wrap=True))
        self.bar_width = bar_width
        self.style = style
        # "complete" = done portion, "finished" = running portion.
        # We accept both naming conventions so callers can override freely.
        self.complete_style = complete_style or style
        self.finished_style = finished_style or running_style
        self.pulse_style = pulse_style

    def render(self, task: Task) -> Text:
        """Render the four-state bar."""
        bar_width = self.bar_width or 40

        total = max(task.total or 0, 0)
        processed = max(task.completed or 0, 0)
        failed = max(int(task.fields.get("failed", 0) or 0), 0)
        done = max(int(task.fields.get("succeeded", processed - failed) or 0), 0)
        running = max(int(task.fields.get("running", 0) or 0), 0)

        if total <= 0:
            # Degenerate case: show empty bar
            return Text("─" * bar_width, style="bar.back")

        # Clamp so we don't exceed 100% visually
        done = min(done, total)
        failed = min(failed, total - done)
        running = min(running, total - done - failed)

        done_width = int(bar_width * done / total)
        failed_width = int(bar_width * (done + failed) / total) - done_width
        running_width = (
            int(bar_width * (done + failed + running) / total) - done_width - failed_width
        )
        pending_width = bar_width - done_width - failed_width - running_width

        bar = Text()
        if done_width > 0:
            bar.append("█" * done_width, style="green")
        if failed_width > 0:
            bar.append("█" * failed_width, style="red")
        if running_width > 0:
            bar.append("▓" * running_width, style="yellow")
        if pending_width > 0:
            bar.append("░" * pending_width, style="dim")

        return bar


# ---------------------------------------------------------------------------
# Factory
# ---------------------------------------------------------------------------


def make_three_state_progress(
    description: str = "Progress",
    console: Optional[Console] = None,
    transient: bool = False,
) -> tuple[Progress, TaskID]:
    """Create a :class:`Progress` instance with a four-state bar.

    Returns the ``(progress, task_id)`` pair.  The task starts with
    ``completed=0``, ``total=0``, ``running=0``, ``failed=0``; callers
    should call ``progress.update(task_id, total=N)`` to set the total and
    use a tracker to keep success/failure/running fields in sync.
    """
    console = console or Console(stderr=True, soft_wrap=False)
    progress = Progress(
        ThreeStateBarColumn(),
        TextColumn("[progress.percentage]{task.percentage:>3.0f}%"),
        ProgressSummaryColumn(),
        ElapsedTimeColumn(),
        console=console,
        transient=transient,
    )
    task_id = progress.add_task(
        description,
        total=0,
        running=0,
        succeeded=0,
        failed=0,
        started_at=time.monotonic(),
    )
    return progress, task_id


def should_show_progress(no_progress_flag: bool) -> bool:
    """Decide whether to render a progress bar.

    Disabled when the user explicitly passed ``--no-progress`` or when
    stderr is not a TTY (e.g. redirected to a file / CI logs).
    """
    if no_progress_flag:
        return False
    return sys.stderr.isatty()


# ---------------------------------------------------------------------------
# Thread-safe counter (for run_eval.py's ThreadPoolExecutor)
# ---------------------------------------------------------------------------


class ThreadSafeProgressTracker:
    """Thin wrapper around a rich Progress that keeps ``running`` count
    correct when tasks start/finish from multiple threads.

    Usage::

        tracker = ThreadSafeProgressTracker(progress, task_id, total=N)
        # For each job:
        tracker.job_started()
        try:
            ... do work ...
        finally:
            tracker.job_finished()
    """

    def __init__(self, progress: Progress, task_id: TaskID, total: int) -> None:
        import threading

        self._progress = progress
        self._task_id = task_id
        self._lock = threading.Lock()
        self._running = 0
        self._done = 0
        self._failed = 0
        self._total = total
        self._progress.update(task_id, total=total, completed=0, running=0, succeeded=0, failed=0)

    def job_started(self) -> None:
        """Call when a worker thread picks up a job."""
        with self._lock:
            self._running += 1
            self._progress.update(
                self._task_id,
                running=self._running,
            )

    def job_finished(self, *, failed: bool = False) -> None:
        """Call when a worker thread finishes a job."""
        with self._lock:
            self._running = max(0, self._running - 1)
            self._done += 1
            if failed:
                self._failed += 1
            self._progress.update(
                self._task_id,
                completed=self._done,
                running=self._running,
                succeeded=self._done - self._failed,
                failed=self._failed,
            )

    @property
    def done(self) -> int:
        with self._lock:
            return self._done

    @property
    def running(self) -> int:
        with self._lock:
            return self._running

    @property
    def failed(self) -> int:
        with self._lock:
            return self._failed


# ---------------------------------------------------------------------------
# Async-safe counter (for judge.py's asyncio semaphore pattern)
# ---------------------------------------------------------------------------


class AsyncProgressTracker:
    """Same idea as :class:`ThreadSafeProgressTracker` but for asyncio.

    Since asyncio tasks all run on the same event loop, we don't strictly
    need a lock; we keep one anyway for clarity and in case someone later
    mixes threads in.
    """

    def __init__(self, progress: Progress, task_id: TaskID, total: int) -> None:
        self._progress = progress
        self._task_id = task_id
        self._running = 0
        self._done = 0
        self._failed = 0
        self._total = total
        self._progress.update(task_id, total=total, completed=0, running=0, succeeded=0, failed=0)

    def job_started(self) -> None:
        self._running += 1
        self._progress.update(self._task_id, running=self._running)

    def job_finished(self, *, failed: bool = False) -> None:
        self._running = max(0, self._running - 1)
        self._done += 1
        if failed:
            self._failed += 1
        self._progress.update(
            self._task_id,
            completed=self._done,
            running=self._running,
            succeeded=self._done - self._failed,
            failed=self._failed,
        )

    @property
    def done(self) -> int:
        return self._done

    @property
    def running(self) -> int:
        return self._running

    @property
    def failed(self) -> int:
        return self._failed

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #8887** (2026-12-04): **[Bug]: Codex memory plugin misses auto-commit when the first capture exceeds the token threshold**
  *Symptoms*: ### Issue Origin  Observed or reproduced in a real environment. The API sequence below uses synthetic messages.  ### Bug Description  The Codex memory plugin can miss the token-triggered commit for a new session when its first capture batch already exceeds the configured threshold. The batch is stored, but it stays in the live session and memory extraction has not started.  #8604 moved threshold commits from the plugin to the server. The shared capture flow appends messages before it sets the session's `auto_commit_policy`. The append checks the threshold before the policy exists, and the policy update saves the policy without checking the backlog. This affects sessions without a preconfigured policy and is easiest to observe with idle auto-commit disabled.  ### Steps to Reproduce  1. Start an OpenViking test server with `memory.session_auto_commit.enabled=false` and no `server.user_config_defaults.auto_commit_policy`. 2. Pick an unused session ID. Send a successful `POST /api/v1/sessions/{id}/messages/batch` with synthetic messages that make the returned `pending_tokens` greater than 1,000. This smaller threshold keeps the reproduction short. The plugin default is 100,000. 3. Send `PATCH /api/v1/sessions/{id}/config` with the policy below, matching the sequence used by the plugin. Check the session with `GET /api/v1/sessions/{id}` after allowing time for background work. Do not append another message or send an explicit commit before checking.  ```json {   "auto_commit_polic

- **Issue #8416** (2026-11-27): **[Bug]: `backup --include-vectors` fails permanently — consistency checker expects index records for namespaces that reindex cannot build**
  *Symptoms*: ### Issue Origin  Observed or reproduced in a real environment  ### Bug Description  `ov backup --include-vectors` and `ov system consistency viking://` fail with `Cannot export incomplete OpenViking vector index snapshot` because the consistency checker (`openviking/storage/index_consistency.py`) builds index expectations for namespaces where the reindex path either refuses to run or skips by design. The checker and the indexer disagree on which namespaces are indexable, so the check can never pass — not after a full-namespace `semantic_and_vectors --force` reindex that completes with `failed_records=0`.  Three concrete mismatches were observed:  1. **`viking://system/*` (FILE_ONLY)** — `namespace_policy.py` marks the system    namespace `processing_mode=FILE_ONLY, supports_reindex=False`, and    `reindex_executor.py` rejects it with `reindex is not supported for namespace`,    but `index_consistency.py` only excludes sessions    (`NON_INDEX_SCOPES = frozenset({"session"})`), so it still expects level=0/1    records for every system sidecar. These records can never be created. 2. **`viking://agent` root** — reindex of the root URI is rejected    (`UNSUPPORTED_URI`), yet the checker expects its level=0/1 records. Children    (`endpoints`, `payments`) reindex fine; `agent/skills` reindex completes    (`rebuilt_records=6, failed_records=0`) but its level=0/1 records stay missing. 3. **Fingerprint-skip with absent record** — for `viking://user/alice/skills`,    `.abstract.md`/`.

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

### Incident Patch 1: `c4795017` (2026-12-04)
**Commit Message**: fix(compile): harden configuration updates and empty-source runs (#8871)

* feat(compile): skip execution when source directories are empty

Publish completed runs with result.completion_status=noop when every from directory has zero level-2 records, without creating snapshots or submitting to Runtime. Also mark existing incremental no-change runs with completion_status and noop_reason.

Co-authored-by: TRAE CLI <[REDACTED_EMAIL]>

* fix(compile): restrict configuration updates to owner or saved executor

Only the configuration owner or its saved executor may update it. Unchanged from/to/skill values are no longer revalidated, so revoked target permissions cannot block disabling a scheduled task; a changed target is still validated.

Co-authored-by: TRAE CLI <[REDACTED_EMAIL]>

* fix(compile): keep incremental deletions when sources become empty

Only short-circuit empty sources to a no-op when no successful baseline exists; otherwise let the incremental plan detect deletions. Document update authorization and run meta.noop_reason.

Co-authored-by: TRAE CLI <[REDACTED_EMAIL]>

* fix(compile): require output directory when updating configuration

Make to required on config updates s

**File**: `docs/en/api/23-agent-runtime.md` (modified, +5/-2)
```diff
@@ -188,6 +188,8 @@ List endpoints accept `limit` (1–100, default 20) and an optional `cursor`. Pa
 
 Configuration updates require `compile_name`, `from`, `skill`, and top-level `auto_update`. Optional `instruction` and `args` replace their saved values. Omit `to` or pass null to keep the saved output directory; providing a different directory switches the configuration to it. The old directory keeps its generated outputs and `compile_target=true` tag, and the new directory must not be an ancestor or descendant of the old one.
 
+Only the configuration owner or the executor saved on the configuration can update it. When `from`, `to`, and `skill` match their saved values, directory permissions are not revalidated, so a revoked target permission does not prevent disabling a scheduled task; changed values are still validated.
+
 Omit top-level `update_schedule` or pass null to keep the saved plan. Enabling automatic updates requires a supplied or saved plan. Disabling automatic updates preserves the plan and clears the next trigger time. Do not put scheduling controls in update `args`.
 
 Updating configuration does not start Compile or reset invocation times. Changes to inputs other than `to` keep the last successful incremental baseline; changing `to` clears the baseline, so the next run is a full run. Changing the instruction, Skill, Skill version, or `model_name` requires a full run. During an incremental run, newly added source directories are processed in full.
@@ -203,7 +205,7 @@ Creation and execution times are in Unix seconds.
 
 Manual and scheduled submissions both update `last_run_time`. `last_triggered_slot` and `next_triggered_slot` belong only to scheduling. Manual execution does not advance them.
 
-A saved run freezes `task_id`, `actor`, `status`, `created_at`, `started_at`, `finished_at`, `params`, `result`, `error`, and `meta`. `params` contains the full public inputs and scheduling configuration accepted for that run. `result` contains `created`, `updated`, and `deleted` counts. Its metadata is limited to:
+A saved run freezes `task_id`, `actor`, `status`, `created_at`, `started_at`, `finished_at`, `params`, `result`, `error`, and `meta`. `params` contains the full public inputs and scheduling configuration accepted for that run. `result` contains `created`, `updated`, and `deleted` counts, plus `completion_status: "noop"` when execution was skipped. Its metadata is limited to:
 
 | Field | Meaning |
 |-------|---------|
@@ -213,8 +215,9 @@ A saved run freezes `task_id`, `actor`, `status`, `created_at`, `started_at`, `f
 | `start_snapshot` | Frozen source and target state at execution start |
 | `finish_snapshot` | Retained target state after publication or completed rollback; null until committed |
 | `skill_snapshot_id` | Skill snapshot, or null for a system Skill |
+| `noop_reason` | Present only for no-op runs. `empty_sources` indicates that the source directories meet the skip condition below. `no_changes` indicates that the incremental plan has no changes. |
 
-No-op runs may reuse the start snapshot. Failure and cancellation do not advance the successful source baseline. Public configuration, run and task responses do not expose execution credentials.
+No-op runs may reuse the start snapshot. Compile is skipped when there is no successful baseline and every `from` directory has zero indexed files and is either empty or contains only files whose names start with `.`. The run ends as `completed` with `result.completion_status: "noop"` without submitting to Runtime. With a successful baseline, the incremental plan still runs so deletions are processed. Failure and cancellation do not advance the successful source baseline. Public configuration, run and task responses do not expose execution credentials.
 
 Successful runs publish an output snapshot. A complete run advances the incremental baseline when it adds, modifies, or deletes target files. After partial delivery, an incremental run can also advance the baseline without target changes if it processes every added or modified source and verifies the contents against the frozen source snapshot. After rollback, restored files may take time to become searchable.
 
```

**File**: `docs/zh/api/23-agent-runtime.md` (modified, +5/-2)
```diff
@@ -187,6 +187,8 @@ Python 示例使用 `SyncHTTPClient`；使用 `AsyncHTTPClient` 时添加 `await
 
 配置更新必填 `compile_name`、`from`、`skill` 和顶层 `auto_update`。可选的 `instruction` 和 `args` 替换已保存的值。省略 `to` 或传 null 时沿用已保存的目标目录；传入不同的目录会把配置切换到该目录。旧目录保留已生成的产物和 `compile_target=true` 标签，新目录不能是旧目录的祖先或后代。
 
+只有配置所属用户或该配置保存的执行者可以更新配置。`from`、`to`、`skill` 与已保存值一致时不会重新校验目录权限，因此目标目录权限被回收后仍可关闭定时任务；这些字段发生变化时仍会按新值校验。
+
 省略顶层 `update_schedule` 或传 null 时保留已有计划。开启自动更新需要本次提供或已保存的计划；关闭自动更新会保留计划并清除下次触发时间。更新时不要在 `args` 中传调度参数。
 
 更新配置不会启动 Compile 或重置调用时间。除 `to` 外的输入变化会保留上次成功的增量基线；修改 `to` 会清空基线，下一次运行需要全量编译。指令、Skill、Skill 版本或 `model_name` 变化时，下一次运行需要全量编译。增量运行中新加入的来源目录会完整处理。
@@ -202,7 +204,7 @@ Python 示例使用 `SyncHTTPClient`；使用 `AsyncHTTPClient` 时添加 `await
 
 手动与定时提交均更新 `last_run_time`。`last_triggered_slot`、`next_triggered_slot` 仅用于调度，手动执行不推进 slot。
 
-run 冻结保存 `task_id`、`actor`、`status`、`created_at`、`started_at`、`finished_at`、`params`、`result`、`error`、`meta`。`params` 是本次受理时的完整公开输入及调度配置；`result` 包含 `created`、`updated`、`deleted` 数量。`meta` 仅包含：
+run 冻结保存 `task_id`、`actor`、`status`、`created_at`、`started_at`、`finished_at`、`params`、`result`、`error`、`meta`。`params` 是本次受理时的完整公开输入及调度配置；`result` 包含 `created`、`updated`、`deleted` 数量，未执行时还包含 `completion_status: "noop"`。`meta` 仅包含：
 
 | 字段 | 含义 |
 |------|------|
@@ -212,8 +214,9 @@ run 冻结保存 `task_id`、`actor`、`status`、`created_at`、`started_at`、
 | `start_snapshot` | 执行开始时冻结的来源及目标状态 |
 | `finish_snapshot` | 发布或回滚完成后保留的目标快照；尚未提交时为 null |
 | `skill_snapshot_id` | Skill 快照；系统 Skill 为 null |
+| `noop_reason` | 仅 noop 运行存在：`empty_sources` 表示符合下述源目录跳过条件，`no_changes` 表示增量计划没有变化 |
 
-无变化时可复用开始快照。失败、取消不推进成功源基线。公开的配置、运行记录和任务响应不返回执行凭据。
+无变化时可复用开始快照。没有成功基线，且所有 `from` 目录的文件索引计数为 0 且目录为空或仅包含以 `.` 开头的文件时，跳过编译。运行直接以 `completed` 结束，`result.completion_status` 为 `noop`，不会提交 Runtime。已有成功基线时仍会计算增量计划，以便处理删除。失败、取消不推进成功源基线。公开的配置、运行记录和任务响应不返回执行凭据。
 
 成功运行会发布产物快照。完整交付且目标有文件新增、修改或删除时，会推进增量基线。部分交付后的增量运行即使没有修改目标，也可在处理完所有新增或修改的来源，并核对读取内容与冻结源快照一致后推进基线。回滚后，恢复的文件可能需要一段时间才可检索。
 
```

**File**: `openviking/service/compile_service.py` (modified, +95/-46)
```diff
@@ -628,11 +628,21 @@ async def _settings(
         owner_user_id: str,
         compile_name: str,
         updated_by: str | None = None,
+        *,
+        reuse_target: bool = False,
+        reuse_sources: frozenset[str] = frozenset(),
+        reuse_skill: bool = False,
     ) -> dict[str, Any]:
         """Save the caller's executor identity independently of scheduling."""
         if request.is_memory_mode:
             raise InvalidArgumentError("Persistent Compile does not support skill=memory")
-        normalized = await self._normalize_request(request, ctx)
+        normalized = await self._normalize_request(
+            request,
+            ctx,
+            reuse_target=reuse_target,
+            reuse_sources=reuse_sources,
+            reuse_skill=reuse_skill,
+        )
         CompileLifecycle.validate_layout(normalized.to, normalized.from_)
         public, private = self._split_payload(normalized)
         control, runtime_args = split_control_args(public.get("args"))
@@ -1052,46 +1062,75 @@ async def get_config(self, compile_name: str, ctx: RequestContext) -> dict[str,
         )
 
     async def update_config(self, body: CompileConfigUpdate, ctx: RequestContext) -> dict[str, Any]:
-        """Replace mutable settings under the state lock; a new target resets the baseline."""
+        """Replace mutable settings; only the owner or the saved executor may update it."""
         from copy import deepcopy
 
+        owner_user_id = (body.args or {}).get("owner_user_id", ctx.user.user_id)
         configuration = await self._configuration(
             body.compile_name,
             ctx,
-            action=AclAction.WRITE,
-            owner_user_id=(body.args or {}).get("owner_user_id", ctx.user.user_id),
+            action=None,
+            owner_user_id=owner_user_id,
         )
-        if body.to is None:
-            body = body.model_copy(update={"to": configuration["to"]})
-        target = self._normalize_request_uris(body, ctx).to
         owner_user_id = configuration["execution_context"]["owner_user_id"]
-        args = dict(body.args or {})
-        if {"auto_update", "update_schedule"}.intersection(args):
-            raise InvalidArgumentError(
-                "Use top-level scheduling fields when updating a configuration"
-            )
-        args.update(
-            auto_update=body.auto_update,
-            update_schedule=body.update_schedule or configuration["update_schedule"],
-        )
-        inputs = CompileInputs.model_validate(
-            {
-                "from": body.from_,
-                "to": target,
-                "skill": body.skill,
-                "instruction": body.instruction,
-                "args": args,
-            }
-        )
-        replacement = await self._settings(
-            inputs, ctx, owner_user_id, body.compile_name, updated_by=body.updated_by
-        )
-        await self._fs.ensure_compile_target(replacement["to"], ctx)
+
         lifecycle = self._require_lifecycle()
         async with lifecycle.edit_config(
             ctx.account_id, owner_user_id, body.compile_name
         ) as record:
-            await lifecycle._fs._ensure_access(record["to"], ctx, action=AclAction.WRITE)
+            locked_executor = record["execution_context"].get("executor") or {}
+            if not (
+                record["execution_context"].get("owner_user_id") == ctx.user.user_id
+                or (
+                    locked_executor.get("account_id") == ctx.account_id
+                    and locked_executor.get("user_id") == ctx.user.user_id
+                )
+            ):
+                raise PermissionDeniedError(
+                    "Only the configuration owner or its saved executor can update it"
+                )
+
+            if body.to is None:
+                body = body.model_copy(update={"to": record["to"]})
+
+            normalized = self._normalize_request_uris(body, ctx)
+            target = normalized.to
+            target_unchanged = target == record["to"]
+            saved_sources = set(record["from"])
+            reuse_sources = frozenset(saved_sources.intersection(normalized.from_))
+            reuse_skill = normalized.skill == record["skill"]
+
+            args = dict(body.args or {})
+            if {"auto_update", "update_schedule"}.intersection(args):
+                raise InvalidArgumentError(
+                    "Use top-level scheduling fields when updating a configuration"
+                )
+            args.update(
+                auto_update=body.auto_update,
+                update_schedule=body.update_schedule or record["update_schedule"],
+            )
+            inputs = CompileInputs.model_validate(
+                {
+                    "from": body.from_,
+                    "to": target,
+                    "skill": body.skill,
+                    "instruction": body.instruction,
+                    "args": args,
+                }
+            )
+    
```

**File**: `openviking/service/compile_targets.py` (modified, +97/-1)
```diff
@@ -1249,6 +1249,89 @@ async def _locked_output(self, to: str, ctx: RequestContext) -> AsyncIterator[An
         finally:
             await self._fs._async_agfs.pathlock_release(lease)
 
+    async def _source_has_files(self, uri: str, ctx: RequestContext) -> bool:
+        """Confirm a zero vector count against the filesystem before skipping a run."""
+        path = self._fs._uri_to_path(uri, ctx=ctx)
+        entries = await self._fs._async_agfs.tree_directory(
+            path, show_hidden=False, node_limit=1
+        )
+        return bool(entries)
+
+    async def _sources_are_empty(self, task: Any) -> bool:
+        """Return True only when every source directory has no indexed or stored files."""
+        from_dirs = task.meta["request"].get("from") or []
+        if not from_dirs:
+            return False
+
+        ctx = await self.task_ctx(task)
+        for uri in from_dirs:
+            if classify_uri(uri).is_system:
+                raise InvalidArgumentError("Compile source must not be in the system namespace")
+            info = await self._fs.stat(uri, ctx=ctx, skip_count=False)
+            if not info.get("isDir"):
+                raise InvalidArgumentError(f"Compile source must be a directory: {uri}")
+            count = info.get("count")
+            # A missing count cannot prove the directory is empty (for example an
+            # actor-peer view or a transient vector-store error). Fail open.
+            if count is None or count > 0:
+                return False
+            # A zero count can also mean files exist but are not indexed yet, so
+            # confirm against the filesystem before treating the source as empty.
+            try:
+                if await self._source_has_files(uri, ctx):
+                    return False
+            except Exception as exc:
+                logger.info(
+                    "Failed to confirm empty Compile source %s: %s", uri, type(exc).__name__
+                )
+                return False
+        return True
+
+    def _has_incremental_baseline(self, task: Any, record: Optional[dict]) -> bool:
+        """Return whether a saved successful source snapshot can drive an incremental diff."""
+        baseline = self._checkpoint(task).get("baseline") or {}
+        if baseline.get("source_commit"):
+            return True
+        if record is None:
+            return False
+        compile_meta = task.meta["request"].get("compile") or {}
+        if execution_signature(record) != compile_meta.get("input_signature"):
+            return False
+        return bool((record.get("progress") or {}).get("source_commit"))
+
+    async def _noop_start(self, task: Any, run: dict) -> ExternalTaskSnapshot:
+        """Publish a completed no-op run without creating snapshots or calling Runtime."""
+        from openviking.service.task_tracker import get_task_tracker
+
+        if await get_task_tracker().is_cancellation_requested(
+            task.task_id, account_id=task.account_id, user_id=task.user_id
+        ):
+            return ExternalTaskSnapshot(status="cancelled")
+
+        now = time.time()
+        run["status"] = "completed"
+        run["started_at"] = run.get("started_at") or now
+        run["finished_at"] = now
+        run["result"] = {
+            **dict.fromkeys(_RESULT_KEYS.values(), 0),
+            "completion_status": "noop",
+        }
+        run["meta"]["noop_reason"] = "empty_sources"
+
+        # Publish the run before the checkpoint so a crash between the two writes can
+        # still be replayed through _published_run_pending.
+        await self._save_run(task, run)
+        await self._save_checkpoint(
+            task,
+            {
+                "phase": "finished",
+                "noop": True,
+                "noop_reason": "empty_sources",
+                "outcome": self._run_outcome(task, run),
+            },
+        )
+        return ExternalTaskSnapshot(status="completed", result=run["result"])
+
     async def on_start(self, task: Any) -> Any:
         """Resume a fixed plan; target admission also serializes duplicate task deliveries."""
         compile_name = self._compile_name(task)
@@ -1275,10 +1358,18 @@ async def on_start(self, task: Any) -> Any:
                         status=checkpoint["terminal_status"], error_message=run.get("error")
                     )
                 if not checkpoint.get("plan"):
+                    if not self._has_incremental_baseline(
+                        task, record
+                    ) and await self._sources_are_empty(task):
+                        return await self._noop_start(task, run)
                     await self._begin_run(task, run, record)
                 if self._checkpoint(task).get("noop"):
                     return ExternalTaskSnapshot(
-                        status="completed", result=dict.fromkeys(_RESULT_KEYS.values(), 0)
+                        status="completed",
+                        result={
+     
```

**File**: `tests/server/test_compile_configurations.py` (modified, +67/-23)
```diff
@@ -163,7 +163,7 @@ def test_execution_request_rejects_ambiguous_or_legacy_controls(payload, errors,
 
 
 def test_named_execution_guides_mixed_requests_before_validating_inputs():
-    with pytest.raises(ValidationError, match="send compile_name and optional args to POST"):
+    with pytest.raises(ValidationError, match="send compile_name and optional"):
         CompileRequest.model_validate({"compile_name": "jj", "from": None})
 
 
@@ -225,6 +225,16 @@ async def prepare(service, app, monkeypatch):
     )
     monkeypatch.setattr(service.fs, "ensure_compile_target", AsyncMock())
     monkeypatch.setattr(service.fs, "finalize_compile_directories", AsyncMock())
+    # The test queue is a no-op; mark fixture sources indexed for the empty-source precheck.
+    stat = service.viking_fs.stat
+
+    async def indexed_stat(uri, *args, **kwargs):
+        result = await stat(uri, *args, **kwargs)
+        if not kwargs.get("skip_count") and uri in {SOURCE, SOURCE + "-added"}:
+            result["count"] = result.get("count") or 1
+        return result
+
+    monkeypatch.setattr(service.viking_fs, "stat", indexed_stat)
     monkeypatch.setattr(
         service.viking_fs, "_schedule_restore_reindex_for_paths", AsyncMock(return_value=None)
     )
@@ -459,33 +469,57 @@ async def test_same_name_configuration_and_runs_are_user_scoped(service, app, cl
     assert (await service.compile.get_config(name, other))["instruction"] == "updated"
 
 
-async def test_update_config_switches_output_directory_and_resets_baseline(
+async def test_update_config_revalidates_target_against_locked_state(
     service, app, client, monkeypatch
 ):
     ctx, _ = await prepare(service, app, monkeypatch)
     name = SAVED_INPUTS["compile_name"]
-    created = await client.post("/api/v1/compile/create", json=SAVED_INPUTS)
-    assert created.status_code == 200, created.text
+    assert (await client.post("/api/v1/compile/create", json=SAVED_INPUTS)).status_code == 200
     store = service.compile.lifecycle.store
     scope = (ctx.account_id, ctx.user.user_id, name)
-    assert await store.update_config(
-        *scope, {"progress": {"source_commit": "previous-target-snapshot"}}
-    )
+    await store.update_config(*scope, {"to": "viking://resources/wiki_output_next"})
+    stale = await store.get(*scope)
+    stale["to"] = TARGET
+
+    async def stale_configuration(*args, **kwargs):
+        return stale
 
-    new_target = "viking://resources/wiki_output_next"
+    monkeypatch.setattr(service.compile, "_configuration", stale_configuration)
     response = await client.post(
         "/api/v1/compile/config/update",
-        json={**SAVED_INPUTS, "to": new_target, "auto_update": False},
+        json={**SAVED_INPUTS, "to": TARGET, "auto_update": False},
     )
+
     assert response.status_code == 200, response.text
-    assert response.json()["result"]["to"] == new_target
-    record = await store.get(*scope)
-    assert record["to"] == new_target
-    # The old target's incremental baseline no longer applies, so the next run is full.
-    assert record["progress"] == {}
-    assert any(
-        call.args[0] == new_target for call in service.fs.ensure_compile_target.await_args_list
+    assert any(c.args[0] == TARGET for c in service.fs.ensure_compile_target.await_args_list)
+    assert (await store.get(*scope))["to"] == TARGET
+
+
+async def test_update_config_allows_owner_when_target_access_is_revoked(
+    service, app, client, monkeypatch
+):
+    await prepare(service, app, monkeypatch)
+    assert (await client.post("/api/v1/compile/create", json=SAVED_INPUTS)).status_code == 200
+    denied = AsyncMock(side_effect=PermissionDeniedError("revoked"))
+    monkeypatch.setattr(service.viking_fs, "_ensure_access", denied)
+    body = {key: value for key, value in SAVED_INPUTS.items() if key != "to"}
+    response = await client.post(
+        "/api/v1/compile/config/update", json={**body, "auto_update": False}
     )
+    assert response.status_code == 200, response.text
+    assert response.json()["result"]["to"] == TARGET
+    denied.assert_not_awaited()
+
+
+async def test_update_config_rejects_non_owner_non_executor(service, app, client, monkeypatch):
+    ctx, _ = await prepare(service, app, monkeypatch)
+    assert (await client.post("/api/v1/compile/create", json=SAVED_INPUTS)).status_code == 200
+    body = {**SAVED_INPUTS, "auto_update": False, "args": {"owner_user_id": ctx.user.user_id}}
+
+    for user_id, role in (("intruder", Role.USER), ("admin-user", Role.ADMIN)):
+        actor = RequestContext(user=UserIdentifier(ctx.account_id, user_id), role=role)
+        with pytest.raises(PermissionDeniedError):
+            await service.compile.update_config(CompileConfigUpdate.model_validate(body), actor)
 
 
 @pytest.mark.parametrize("saved", [False, True])
@@ -851,6 +885,9 @@ async def interrupt_poll(*args, **kwargs):
     assert noop.status == "completed", noop.error
     assert noop.task_id != first.task_id
     assert len
```

**File**: `tests/service/test_compile_configuration_lifecycle.py` (modified, +70/-2)
```diff
@@ -87,6 +87,16 @@ async def ls(self, path):
                 names[name] = {"name": name, "isDir": "/" in rest}
         return list(names.values())
 
+    async def tree_directory(self, path, *, show_hidden=False, node_limit=None, **kwargs):
+        prefix = path.rstrip("/") + "/"
+        names = [
+            filename[len(prefix) :]
+            for filename in sorted(self.files)
+            if filename.startswith(prefix)
+            and (show_hidden or not filename.rsplit("/", 1)[-1].startswith("."))
+        ]
+        return [{"info": {"name": name}} for name in names[:node_limit]]
+
     async def rm(self, path, **kwargs):
         self.files.pop(path, None)
 
@@ -171,6 +181,8 @@ def __init__(self, files):
         self.restore = AsyncMock(return_value={"result": "applied", "new_commit_oid": "f" * 40})
         self.source_changes = []
         self.output_changes = []
+        self.source_counts = {}
+        self.source_is_dir = True
         self._can_access_many = AsyncMock(return_value={})
         self._schedule_restore_reindex_for_paths = AsyncMock(return_value=None)
         self._schedule_vector_rebuild = Mock()
@@ -180,6 +192,9 @@ def _uri_to_path(self, uri, **kwargs):
 
     _uri_to_tree_path = _uri_to_path
 
+    async def stat(self, uri, *, ctx=None, skip_count=False, **kwargs):
+        return {"isDir": self.source_is_dir, "count": self.source_counts.get(uri, 1)}
+
     async def commit(self, *, paths, **kwargs):
         self.commits.append(list(paths))
         return {"commit_oid": f"{len(self.commits):040x}"}
@@ -946,6 +961,50 @@ def __getattr__(self, name):
     setup.finalize.assert_not_awaited()
 
 
+async def test_empty_source_counts_publish_completed_noop(setup, registered):
+    _, name, task = registered
+    setup.fs.source_counts = {SOURCE: 0}
+    setup.files.files[f"{setup.fs._uri_to_path(SOURCE)}/.abstract.md"] = "body"
+
+    snapshot = await setup.lifecycle.on_start(task)
+
+    assert snapshot.status == "completed"
+    assert snapshot.result["completion_status"] == "noop"
+    assert setup.fs.commits == []
+    run = await setup.store.get_run("acme", "alice", name, task.task_id)
+    assert run["meta"]["noop_reason"] == "empty_sources"
+
+
+async def test_empty_sources_with_baseline_proceed(setup, registered):
+    _, name, task = registered
+    await setup.store.update_config(
+        "acme", "alice", name, {"progress": {"source_commit": "a" * 40}}
+    )
+    setup.fs.source_counts = {SOURCE: 0}
+    assert await setup.lifecycle.on_start(task) == "proceed"
+
+
+async def test_one_off_empty_sources_publish_completed_noop(setup):
+    task = make_task(setup)
+    setup.fs.source_counts = {SOURCE: 0}
+
+    snapshot = await setup.lifecycle.on_start(task)
+
+    assert snapshot.status == "completed"
+    assert task.auth["compile_execution"]["noop_reason"] == "empty_sources"
+    assert setup.fs.commits == []
+
+
+@pytest.mark.parametrize("count", [None, 0])
+async def test_missing_or_zero_source_count_with_files_proceeds(setup, registered, count):
+    _, _, task = registered
+    setup.fs.source_counts = {SOURCE: count}
+    setup.files.files[f"{setup.fs._uri_to_path(SOURCE)}/note.md"] = "body"
+
+    assert await setup.lifecycle.on_start(task) == "proceed"
+    assert setup.fs.commits == [[TARGET, SOURCE]]
+
+
 @pytest.mark.parametrize("source_changed", [False, True])
 async def test_scheduled_run_without_output_changes_preserves_manual_baseline(
     setup, registered, source_changed
@@ -985,7 +1044,10 @@ async def test_scheduled_run_without_output_changes_preserves_manual_baseline(
     assert run["meta"]["trigger"] == "scheduled"
     assert run["meta"]["base_snapshot"] == first_plan["head"]
     assert (run["meta"]["finish_snapshot"] == run["meta"]["start_snapshot"]) != source_changed
-    assert run["result"] == {"created": 0, "updated": 0, "deleted": 0}
+    expected_result = {"created": 0, "updated": 0, "deleted": 0}
+    if not source_changed:
+        expected_result["completion_status"] = "noop"
+    assert run["result"] == expected_result
     assert (await setup.store.get("acme", "alice", compile_name))["progress"] == state["progress"]
 
 
@@ -1058,7 +1120,13 @@ async def finish_after_restart(lifecycle, task, result):
     setup.fs.source_changes = []
     unchanged = make_task(setup, compile_name=name, record=committed, created_at=500)
     assert await restarted.on_start(unchanged) == ExternalTaskSnapshot(
-        status="completed", result={"created": 0, "updated": 0, "deleted": 0}
+        status="completed",
+        result={
+            "created": 0,
+            "updated": 0,
+            "deleted": 0,
+            "completion_status": "noop",
+        },
     )
     setup.fs.source_changes = [{"uri": SOURCE + "/new.md", "change_type": "added"}]
     changed = make_task(setup, compile_name=name, record=committed, created_at=600)
```

**File**: `web-studio/src/features/workbench/compile/components/compile-form.test.tsx` (modified, +2/-0)
```diff
@@ -385,6 +385,7 @@ it('loads a registered target and disables its schedule without requiring an exe
     expect(api.updateCompileConfig).toHaveBeenCalledWith({
       compile_name: configuredTarget.compile_name,
       from: configuredTarget.from,
+      to: configuredTarget.to,
       skill: savedDraft.skill,
       instruction: savedDraft.instruction,
       args: configuredTarget.args,
@@ -464,6 +465,7 @@ it('loads fresh configuration after a failed read instead of submitting cached s
     expect(api.updateCompileConfig).toHaveBeenCalledWith({
       compile_name: configuredTarget.compile_name,
       from: freshConfig.from,
+      to: freshConfig.to,
       skill: freshConfig.skill,
       instruction: freshConfig.instruction,
       args: freshConfig.args,
```

**File**: `web-studio/src/features/workbench/compile/components/compile-form.tsx` (modified, +1/-0)
```diff
@@ -393,6 +393,7 @@ export function CompileForm({
           await updateCompileConfig({
             compile_name: compileName,
             from: body.from,
+            to: body.to,
             skill: body.skill,
             instruction: draft.instruction.trim() || null,
             // Args are not editable here; updates replace them, so keep the saved ones.
```

---

### Incident Patch 2: `a2f7d3f0` (2026-12-04)
**Commit Message**: fix(session): schedule auto-commit when installing a policy after capture (#8888)

* fix(session): schedule auto-commit when installing a policy after captur

Signed-off-by: wangshun <[REDACTED_EMAIL]>

* docs(session): describe auto-commit after policy updates

* docs(session): keep what a config update still does and name the policy-save check where plugins read it

The rewrite dropped two statements that are still true: a config change takes
effect on later writes, idle scans and commits, and the base session endpoint
does not accept PATCH. Put them back and say the new check once.

The capability reference and the plugin design note describe the flow from
issue #8887 (policy set after the first write) and still said the threshold is
checked only on writes.

* docs(plugins): threshold commits need server 0.4.14, not 0.4.13

The shared flow sets the policy with PATCH /api/v1/sessions/{id}/config, which
first ships in v0.4.14. v0.4.13 accepts a policy only when a session is
created, so against it the PATCH fails and no threshold commit happens.

---------

Signed-off-by: wangshun <[REDACTED_EMAIL]>
Co-authored-by: yufeng <[REDACTED_EMAIL]>
Co-authored-by: Zhengxiao Wu <[REDACTED_E

**File**: `docs/en/agent-integrations/16-capability-reference.md` (modified, +2/-2)
```diff
@@ -337,7 +337,7 @@ Injected context is wrapped in fixed tags such as `<openviking-context>`, and ca
 - **Sessions are created implicitly.** The server creates a session when it receives the first message for it, or on the first context-mode recall with that session ID.
 - **A commit has two phases.** `POST /api/v1/sessions/{id}/commit` returns after phase 1 archives the messages. Its response includes a `task_id` for phase 2, memory extraction, which runs in the background. A successful commit response does not mean extraction has finished.
 - **`keep_recent_count`** sets how many recent messages a commit leaves live in the session. The server default is 0, which archives everything. Every integration built on the shared plugin code and Hermes send 0, except pi in takeover mode, which sends the exact message count of its last 3 user turns; OpenClaw sends 10 on its threshold commit and 0 on reset, `memory_store`, and compaction.
-- **Auto-commit policies.** A session can carry an auto-commit policy: a pending-token threshold the server checks on every message write, and an idle timeout. A policy is set through `POST /api/v1/sessions`, `PATCH /api/v1/sessions/{id}/config`, the SDK, `ov session new --auto-commit-policy-json` and `ov session config set`, or for every new session through `server.user_config_defaults.auto_commit_policy`. Policies need OpenViking server 0.4.13 or later. The idle timeout also needs `memory.session_auto_commit.enabled=true` on the server, which defaults to `false`; while it is off the idle scanner does not start.
+- **Auto-commit policies.** A session can carry an auto-commit policy: a pending-token threshold the server checks on every message write and when the policy is set, and an idle timeout. A policy is set through `POST /api/v1/sessions`, `PATCH /api/v1/sessions/{id}/config`, the SDK, `ov session new --auto-commit-policy-json` and `ov session config set`, or for every new session through `server.user_config_defaults.auto_commit_policy`. Policies need OpenViking server 0.4.13 or later, and setting one on an existing session needs 0.4.14. The idle timeout also needs `memory.session_auto_commit.enabled=true` on the server, which defaults to `false`; while it is off the idle scanner does not start.
 - **Writes are batched.** The shared plugins send up to 100 messages per `POST /messages/batch`, matching the server limit, and fall back to one message at a time when the batch endpoint returns 404 or 405.
 - **Large tool output is stored separately.** The server moves tool output above 20,000 characters into a separate record and leaves a `tool_output_ref`. Plugins raise their own limit (`captureToolMaxChars`) to 1,000,000 only as a safety net.
 
@@ -348,7 +348,7 @@ Injected context is wrapped in fixed tags such as `<openviking-context>`, and ca
 Every integration built on the shared plugin code follows the same rules:
 
 - **Turn end** captures the turns the host's transcript holds past the session's cursor. The cursor moves only past messages the server accepted or the offline queue took.
-- **During a session** the server commits. After the session's first write, the plugin sets the session's auto-commit policy once: `commitTokenThreshold` pending tokens (default 100,000) and `commitIdleSeconds` idle seconds (default 1,800; 0 for none, and values under 300 count as 300). The plugin never checks a threshold itself. On a server older than 0.4.13 there is no threshold commit, and the session is committed only at a compaction or a session end. The idle commit needs `memory.session_auto_commit.enabled` on the server. The OpenViking managed service on Volcengine has it on by default.
+- **During a session** the server commits. After the session's first write, the plugin sets the session's auto-commit policy once: `commitTokenThreshold` pending tokens (default 100,000) and `commitIdleSeconds` idle seconds (default 1,800; 0 for none, and values under 300 count as 300). The plugin never checks a threshold itself. On a server older than 0.4.14 there is no threshold commit, and the session is committed only at a compaction or a session end. The idle commit needs `memory.session_auto_commit.enabled` on the server. The OpenViking managed service on Volcengine has it on by default.
 - **Before a compaction** the plugin captures and commits, unless `autoCommitOnCompact` is `false`. When the host may still be writing the last assistant message, that message waits for the next capture.
 - **At session end** the plugin captures and commits.
 - **At session start** the plugin replays the offline queue, unless capture is off.
```

**File**: `docs/en/api/05-sessions.md` (modified, +4/-1)
```diff
@@ -407,7 +407,10 @@ ov session get a1b2c3d4
 #### 1. API Implementation Introduction
 
 Partially update the mutable configuration of an existing session. Changes take
-effect on subsequent message writes, idle scans, and commits. Only the
+effect on subsequent message writes, idle scans, and commits. Saving an
+`auto_commit_policy` also checks the session's uncommitted messages against its
+thresholds right away, so a backlog already over a threshold is committed in
+the background without waiting for another write. Only the
 `/api/v1/sessions/{session_id}/config` subpath accepts `PATCH`; the base
 `/api/v1/sessions/{session_id}` endpoint does not.
 
```

**File**: `docs/en/configuration/02-client.md` (modified, +1/-1)
```diff
@@ -164,7 +164,7 @@ The memory plugins built on the shared loader commit before a host compaction an
 | `commitIdleSeconds` | `OPENVIKING_COMMIT_IDLE_SECONDS` | `1800` | The server commits a session idle this long; `0` for none, and values under `300` count as `300`. Needs `memory.session_auto_commit.enabled` on the server |
 | `autoCommitOnCompact` | `OPENVIKING_AUTO_COMMIT_ON_COMPACT` | `true` | Commit before a host compaction |
 
-Threshold and idle commits need OpenViking server 0.4.13 or later; on an older server the session is committed only at a compaction or a session end. `commitTurnThreshold` and `commitKeepRecentCount` are no longer read by these plugins (OpenClaw keeps its own `commitKeepRecentCount`). `recallCompress` defaults to `off` for every plugin, Claude Code and Codex included; set it to `auto` for a recall digest.
+Threshold and idle commits need OpenViking server 0.4.14 or later; on an older server the session is committed only at a compaction or a session end. `commitTurnThreshold` and `commitKeepRecentCount` are no longer read by these plugins (OpenClaw keeps its own `commitKeepRecentCount`). `recallCompress` defaults to `off` for every plugin, Claude Code and Codex included; set it to `auto` for a recall digest.
 
 ## Workspace Configuration
 
```

**File**: `docs/en/guides/01-configuration.md` (modified, +1/-1)
```diff
@@ -2261,7 +2261,7 @@ Notes:
   - Sessions without an explicit or deployment-default policy get the built-in policy below.
   - With `idle_backend="local"`, `scheduler` nodes run `SessionAutoCommitScheduler`, which scans immediately and waits at least `check_interval_seconds` between rounds. Session `.meta.json` files are read serially at no more than `scan_rate_limit_files_per_second`.
   - With `idle_backend="redis"`, top-level `expiry` settings control shared scheduling: `scheduler` nodes publish due events and `queue_worker` nodes execute callbacks.
-- Token- and message-count auto commit run inline after message writes, do not depend on the scheduler, but still require the session to carry an `auto_commit_policy`.
+- Token- and message-count auto commits are checked after each message write and after a `PATCH` that saves the policy. They do not depend on the scheduler, but still require the session to carry an `auto_commit_policy`.
 
 #### Distributed Expiry Configuration
 
```

**File**: `docs/zh/agent-integrations/16-capability-reference.md` (modified, +2/-2)
```diff
@@ -337,7 +337,7 @@ OpenClaw 的 context search 默认 15 秒（`autoRecallTimeoutMs`），之前有
 - **会话隐式创建**。服务端收到某个会话的第一条消息时创建该会话；带该会话 ID 的第一次 context 模式召回也会创建。
 - **提交分两个阶段**。`POST /api/v1/sessions/{id}/commit` 在第一阶段归档消息后返回。响应中带有第二阶段（记忆抽取）的 `task_id`，抽取在后台运行。提交请求成功不代表抽取已经完成。
 - **`keep_recent_count`** 决定提交后会话中保留多少条最近的消息。服务端默认 0，即全部归档。基于共享插件代码的每个集成和 Hermes 都发送 0，只有 takeover 模式下的 pi 发送最近 3 个用户轮对应的确切消息数；OpenClaw 在阈值提交时发送 10，在 reset、`memory_store` 和压缩时发送 0。
-- **自动提交策略**。会话可以带一个自动提交策略：服务端在每次写入消息时检查的待提交 token 阈值，以及一个空闲超时。策略可以通过 `POST /api/v1/sessions`、`PATCH /api/v1/sessions/{id}/config`、SDK、`ov session new --auto-commit-policy-json` 与 `ov session config set` 设置，也可以通过 `server.user_config_defaults.auto_commit_policy` 为所有新会话设置。策略需要 OpenViking 服务端 0.4.13 或更高版本。空闲超时还需要服务端开启 `memory.session_auto_commit.enabled=true`，它默认 `false`；关闭时空闲扫描器不会启动。
+- **自动提交策略**。会话可以带一个自动提交策略：服务端在每次写入消息时以及设置策略时检查的待提交 token 阈值，以及一个空闲超时。策略可以通过 `POST /api/v1/sessions`、`PATCH /api/v1/sessions/{id}/config`、SDK、`ov session new --auto-commit-policy-json` 与 `ov session config set` 设置，也可以通过 `server.user_config_defaults.auto_commit_policy` 为所有新会话设置。策略需要 OpenViking 服务端 0.4.13 或更高版本，为已有会话设置策略需要 0.4.14。空闲超时还需要服务端开启 `memory.session_auto_commit.enabled=true`，它默认 `false`；关闭时空闲扫描器不会启动。
 - **批量写入**。共享插件每次 `POST /messages/batch` 最多发送 100 条消息，与服务端上限一致；批量接口返回 404 或 405 时改为逐条发送。
 - **大块工具输出单独存放**。服务端把超过 20,000 字符的工具输出移到单独的记录中，留下 `tool_output_ref`。插件把自己的上限（`captureToolMaxChars`）提高到 1,000,000，只作为兜底。
 
@@ -348,7 +348,7 @@ OpenClaw 的 context search 默认 15 秒（`autoRecallTimeoutMs`），之前有
 基于共享插件代码的每个集成遵循相同的规则：
 
 - **轮次结束**时捕获宿主 transcript 中位于会话游标之后的轮次。游标只越过服务端已接受或离线队列已接收的消息。
-- **会话中**由服务端提交。会话第一次写入后，插件为会话设置一次自动提交策略：`commitTokenThreshold` 个待提交 token（默认 100,000）和 `commitIdleSeconds` 秒空闲（默认 1,800；0 表示不设，低于 300 的值按 300 计）。插件自己从不检查阈值。服务端早于 0.4.13 时没有阈值提交，会话只在压缩或会话结束时提交。空闲提交需要服务端开启 `memory.session_auto_commit.enabled`；火山引擎托管的 OpenViking 服务默认已开启。
+- **会话中**由服务端提交。会话第一次写入后，插件为会话设置一次自动提交策略：`commitTokenThreshold` 个待提交 token（默认 100,000）和 `commitIdleSeconds` 秒空闲（默认 1,800；0 表示不设，低于 300 的值按 300 计）。插件自己从不检查阈值。服务端早于 0.4.14 时没有阈值提交，会话只在压缩或会话结束时提交。空闲提交需要服务端开启 `memory.session_auto_commit.enabled`；火山引擎托管的 OpenViking 服务默认已开启。
 - **压缩前**插件捕获并提交，除非 `autoCommitOnCompact` 为 `false`。宿主可能还在写最后一条助手消息时，这条消息留给下一次捕获。
 - **会话结束时**插件捕获并提交。
 - **会话开始时**插件重放离线队列，除非捕获已关闭。
```

**File**: `docs/zh/api/05-sessions.md` (modified, +3/-1)
```diff
@@ -406,7 +406,9 @@ ov session get a1b2c3d4
 #### 1. API 实现介绍
 
 部分更新已有 session 的可变配置。修改会在后续消息写入、idle 扫描和 commit
-中生效。只有 `/api/v1/sessions/{session_id}/config` 子路径接受 `PATCH`；基础
+中生效。保存 `auto_commit_policy` 时，服务端还会立即按阈值检查已有的未提交消息，
+已超过阈值的积压会在后台 commit，无需等待下一次消息写入。只有
+`/api/v1/sessions/{session_id}/config` 子路径接受 `PATCH`；基础
 `/api/v1/sessions/{session_id}` 端点不支持该方法。
 
 **代码入口**：
```

**File**: `docs/zh/configuration/02-client.md` (modified, +1/-1)
```diff
@@ -161,7 +161,7 @@ export OPENVIKING_CLI_CONFIG_FILE=/path/to/ovcli.conf
 | `commitIdleSeconds` | `OPENVIKING_COMMIT_IDLE_SECONDS` | `1800` | 会话空闲这么久后由服务端提交；`0` 表示不按空闲提交，小于 `300` 的值按 `300` 计。需要服务端开启 `memory.session_auto_commit.enabled` |
 | `autoCommitOnCompact` | `OPENVIKING_AUTO_COMMIT_ON_COMPACT` | `true` | 宿主压缩上下文前提交 |
 
-按阈值和按空闲提交需要 OpenViking 服务端 0.4.13 或更高版本；服务端更旧时，会话只在压缩前和会话结束时提交。这些插件不再读取 `commitTurnThreshold` 和 `commitKeepRecentCount`（OpenClaw 保留自己的 `commitKeepRecentCount`）。所有插件的 `recallCompress` 默认都是 `off`，包括 Claude Code 和 Codex；需要召回摘要时设为 `auto`。
+按阈值和按空闲提交需要 OpenViking 服务端 0.4.14 或更高版本；服务端更旧时，会话只在压缩前和会话结束时提交。这些插件不再读取 `commitTurnThreshold` 和 `commitKeepRecentCount`（OpenClaw 保留自己的 `commitKeepRecentCount`）。所有插件的 `recallCompress` 默认都是 `off`，包括 Claude Code 和 Codex；需要召回摘要时设为 `auto`。
 
 ## 工作区配置
 
```

**File**: `docs/zh/guides/01-configuration.md` (modified, +1/-1)
```diff
@@ -2212,7 +2212,7 @@ openviking-server --config /path/to/ov.conf
   - 既无显式 policy、也无部署级默认 policy 的新 Session 会带上下方内置 policy。
   - `idle_backend="local"` 时，`scheduler` 节点启动 `SessionAutoCommitScheduler` 并立即扫描；扫描过程以 `scan_rate_limit_files_per_second` 为上限串行读取 session `.meta.json`，每轮结束后至少等待 `check_interval_seconds`。
   - `idle_backend="redis"` 时，顶层 `expiry` 配置控制共享调度：`scheduler` 节点发布到期事件，`queue_worker` 节点执行 callback。
-- token 和 message-count 自动触发在消息写入后内联执行，不依赖 scheduler，但同样以 session 是否带有 `auto_commit_policy` 为前提。
+- token 和 message-count 自动触发在每次消息写入后、以及通过 `PATCH` 保存策略后检查，不依赖 scheduler，但同样以 session 是否带有 `auto_commit_policy` 为前提。
 
 #### 分布式 Expiry 配置
 
```

---

### Incident Patch 3: `104af1ba` (2026-12-04)
**Commit Message**: fix(gateway): keep a compaction summary from ending in a tool call and show a failed compaction as degraded (#8907)

* fix(gateway): keep a compaction summary from ending in a tool call

Chat Completions and Responses summary requests set tool_choice none
whenever they carry tools; their prompt cache does not depend on it.
Anthropic summaries keep the client's tool choice so the cache holds.

When a summary reply calls tools anyway, append the reply as it came
with a short refusal as each call's result and ask once more. The
retry extends the first request, so the cached history is reused. A
second tool call still fails with summary_tool_call.

* feat(gateway): show a failed compaction as a degraded request

A failed compaction is now marked with the compaction_failed
degradation, behind any earlier primary one, so the request list,
issues filter, overview and X-OpenViking-Degraded header show it.
A request that skips compaction during the 60-second backoff records
compaction_failed "backoff" and carries the same degradation.

The overview's cache-miss streak reads the degradations list, so a
prefix reset is still recognized when another degradation holds the
primary slot.

**File**: `docs/en/api/25-gateway.md` (modified, +1/-1)
```diff
@@ -90,7 +90,7 @@ The log holds metadata only, never message content, keys or error messages. Ever
 | `capture_messages`, `openviking_session` | On a request that saved its turn: how many messages it wrote, and the OpenViking session it wrote them to |
 | `tool_skip_reason` | Why the request got no OpenViking tools; see [When tools are not offered](../gateway/04-openviking-tools.md#when-tools-are-not-offered) |
 | `tool_stop_reason` | `token_budget` when the tool token budget refused further calls; see [Limits](../gateway/04-openviking-tools.md#limits) |
-| `compaction_failed` | Why compaction failed (with `still_over_threshold` the summary was kept); see [Long conversations hit the context limit](../gateway/12-troubleshooting.md#long-conversations-hit-the-context-limit) |
+| `compaction_failed` | Why compaction failed (with `still_over_threshold` the summary was kept; `backoff` means it was skipped after a failure less than 60 seconds ago); see [Long conversations hit the context limit](../gateway/12-troubleshooting.md#long-conversations-hit-the-context-limit) |
 | `context_tokens`, `context_window` | Estimated context size, and the window it was compared with |
 | `input_tokens`, `output_tokens`, `cached_tokens`, `cache_write_tokens` | Token usage summed over every provider call of the request, OpenViking tool rounds included. `input_tokens` includes cached and cache-write tokens. |
 | `upstream_calls` | Per-call metadata, including `kind` (`model`, `tool_continuation`, `summary`), `upstream_id`, `model`, `auth_mode`, original provider `usage`, status and error identifiers. Usage retains provider details, including cache counters; it never contains message text or credentials. |
```

**File**: `docs/en/gateway/05-long-conversations.md` (modified, +3/-2)
```diff
@@ -49,7 +49,7 @@ To set and check a model's window:
 
 ## How the summary is written {#how-the-summary-is-written}
 
-The gateway sends one extra, non-streaming request to the same upstream and model. The client's system prompt, tools and thinking settings stay the same, so most of the request hits the provider's [prompt cache](01-how-it-works.md#replay). Settings that a plain-text summary cannot follow are removed: a forced tool choice becomes "no tool call", and structured output formats and stop sequences are dropped.
+The gateway sends one extra, non-streaming request to the same upstream and model. The client's system prompt, tools and thinking settings stay the same, so most of the request hits the provider's [prompt cache](01-how-it-works.md#replay). Settings that a plain-text summary cannot follow are removed: a forced tool choice becomes "no tool call", and structured output formats and stop sequences are dropped. With Chat Completions and Responses, any request with tools gets "no tool call", which does not affect their cache; with Anthropic it would, so the choice stays. If the model calls a tool anyway, the gateway answers each call with a note to write plain text and asks once more; a second tool call counts as a failed summary.
 
 The request contains the conversation up to the cut, plus an instruction for the model to summarize it for itself. An earlier summary is folded into the new one. The summary covers:
 
@@ -105,11 +105,12 @@ Expand a request on the **Requests** tab (see [Requests](10-overview-and-request
 | Sent with the earlier history replaced | The request carried a summary in place of the history before the cut |
 | Summary of about *N* tokens written in *T* | This request triggered compaction, and the summary took *T* to write |
 | Compaction failed (*reason*), so the full history was sent | See [When compaction fails](#when-compaction-fails) |
+| Compaction skipped after a recent failure, so no new summary was written | Compaction failed less than 60 seconds ago (`backoff`); see [When compaction fails](#when-compaction-fails) |
 | Summary kept, but usage is still at or above Compact at (`still_over_threshold`) | The summary was written and used, but the conversation still fills the window; see [When compaction fails](#when-compaction-fails) |
 
 ## When compaction fails {#when-compaction-fails}
 
-If the summary request fails, or the reply calls a tool, is empty or is cut off at the length limit, the gateway sends the full history instead. The request detail shows **Compaction failed** with the reason, and the gateway does not try to compact this conversation again for 60 seconds.
+If the summary request fails, or the reply calls a tool, is empty or is cut off at the length limit, the gateway sends the full history instead. The request detail shows **Compaction failed** with the reason, and the gateway does not try to compact this conversation again for 60 seconds; requests in that time record the reason `backoff`. All of these requests show as degraded in the request list.
 
 One case keeps the summary: if usage is still at or above **Compact at** after the summary is written (for example because the system prompt and tools alone fill most of the window), the gateway uses the summary, records the failure, and also waits 60 seconds before trying again.
 
```

**File**: `docs/en/gateway/12-troubleshooting.md` (modified, +3/-1)
```diff
@@ -207,8 +207,9 @@ The **First-call cache hit rate** on the Overview tab is the share of input toke
 | `cut_not_found` | The client's latest messages did not line up with the stored history, so the gateway could not choose a cut point. Usually transient. |
 | `summary_failed` | An unexpected internal error. Check the gateway log for "OpenViking Gateway summary failed". |
 | `still_over_threshold` | The summary was written and kept, but usage is still at or above **Compact at**: the system prompt, tools and summary alone fill most of the window. Lower **Summary length**, or check the model's context window setting. |
+| `backoff` | Compaction failed for this conversation less than 60 seconds ago, so this request skipped it. See the earlier request for the reason. |
 
-For every reason except `still_over_threshold`, the request was sent with the full history. For every reason, the gateway waits 60 seconds before trying to compact that conversation again.
+For every reason except `still_over_threshold`, the request was sent with the full history. For every reason, the gateway waits 60 seconds before trying to compact that conversation again. Each of these requests shows as degraded in the request list (`compaction_failed`).
 
 ## File imports or downloads fail {#file-imports-or-downloads-fail}
 
@@ -239,6 +240,7 @@ A degraded request is one the gateway could not fully handle; the Requests and O
 | OpenViking tools failed (`hidden_tool_loop_failed`) | The model could not finish its answer while using OpenViking tools, and the client received an error. | See [Failure handling](04-openviking-tools.md#failure-handling). |
 | No usable model reply (`hidden_reply_without_anchor`) | The model used OpenViking tools during this request but returned no content to continue the conversation from. The client still got the reply, but the next request cannot reuse those tool results. | Retry the question or start a new conversation. |
 | Reply not saved (`capture_parse_failure`) | A streamed reply could not be parsed, so this request did not save its turn. The client was not affected. | Nothing to do. When the client sends the reply back in the next turn, it is saved with that turn. |
+| Compaction failed (`compaction_failed`) | The conversation was due for compaction, but it failed or was skipped after a recent failure, so the full history was usually sent. | See [Long conversations hit the context limit](#long-conversations-hit-the-context-limit). |
 | Key not verified (`revocation_check_unavailable`) | OpenViking could not confirm the gateway key, so the request was served without checking whether the key was revoked. | Check that OpenViking is reachable and healthy. |
 
 ## Redis unavailable {#redis-unavailable}
```

**File**: `docs/zh/api/25-gateway.md` (modified, +1/-1)
```diff
@@ -90,7 +90,7 @@ OpenViking 拒绝 API 密钥时，返回 401 `openviking_http_401`。
 | `capture_messages`、`openviking_session` | 这次请求保存了一轮时，写入 OpenViking 的消息数和 OpenViking 会话 ID |
 | `tool_skip_reason` | 请求没有拿到 OpenViking 工具的原因，见[什么时候不提供工具](../gateway/04-openviking-tools.md#when-tools-are-not-offered) |
 | `tool_stop_reason` | 工具 Token 预算用完、后续调用被拒绝时为 `token_budget`，见[上限](../gateway/04-openviking-tools.md#limits) |
-| `compaction_failed` | 压缩失败的原因（`still_over_threshold` 时摘要已保留），见[长对话超出上下文长度](../gateway/12-troubleshooting.md#long-conversations-hit-the-context-limit) |
+| `compaction_failed` | 压缩失败的原因（`still_over_threshold` 时摘要已保留；`backoff` 表示上次失败不到 60 秒，这次跳过了压缩），见[长对话超出上下文长度](../gateway/12-troubleshooting.md#long-conversations-hit-the-context-limit) |
 | `context_tokens`、`context_window` | 估算的上下文大小，以及用来比较的上下文窗口 |
 | `input_tokens`、`output_tokens`、`cached_tokens`、`cache_write_tokens` | 本次请求所有服务商调用（含 OpenViking 工具轮次）的 token 用量合计。`input_tokens` 已包含缓存命中和缓存写入的 token。 |
 | `upstream_calls` | 逐次调用元数据，包括 `kind`（`model`、`tool_continuation`、`summary`）、`upstream_id`、`model`、`auth_mode`、服务商原始 `usage`、状态及错误标识。用量保留服务商细分字段，包括缓存计数，不含消息文本或凭证。 |
```

**File**: `docs/zh/gateway/05-long-conversations.md` (modified, +3/-2)
```diff
@@ -49,7 +49,7 @@ description: OpenViking 网关如何压缩长对话、要设置哪个上下文
 
 ## 摘要怎么生成 {#how-the-summary-is-written}
 
-网关向同一个上游、同一个模型额外发一次非流式请求。客户端的系统提示词、工具和思考设置保持不变，所以大部分内容能命中服务商的[提示词缓存](01-how-it-works.md#replay)。纯文本摘要做不到的设置会被去掉：强制的工具选择改为不调用工具，结构化输出格式和停止序列也不保留。
+网关向同一个上游、同一个模型额外发一次非流式请求。客户端的系统提示词、工具和思考设置保持不变，所以大部分内容能命中服务商的[提示词缓存](01-how-it-works.md#replay)。纯文本摘要做不到的设置会被去掉：强制的工具选择改为不调用工具，结构化输出格式和停止序列也不保留。Chat Completions 和 Responses 下，只要请求带工具，工具选择就改为不调用工具，这不影响它们的缓存；Anthropic 下这会让缓存失效，所以保持原样。模型仍然调用工具时，网关给每个调用回一句“请写纯文本”，再请求一次；再次调用工具按摘要失败处理。
 
 这次请求包含截断点之前的对话，以及一条让模型为自己写摘要的指令。之前的摘要会并入新摘要。摘要要覆盖：
 
@@ -105,11 +105,12 @@ description: OpenViking 网关如何压缩长对话、要设置哪个上下文
 | 发送时较早的历史已被替换 | 这次请求用摘要替代了截断点之前的历史 |
 | 生成了约 *N* Token 的摘要，用时 *T* | 这次请求触发了压缩，写摘要用了 *T* |
 | 压缩失败（*原因*），已发送完整历史 | 见[压缩失败时](#when-compaction-fails) |
+| 最近压缩失败，这次跳过压缩，没有生成新摘要 | 不到 60 秒前压缩失败过（`backoff`），见[压缩失败时](#when-compaction-fails) |
 | 摘要已保留，但用量仍达到压缩时机（`still_over_threshold`） | 摘要已写好并用上，但对话仍占满窗口，见[压缩失败时](#when-compaction-fails) |
 
 ## 压缩失败时 {#when-compaction-fails}
 
-摘要请求失败，或者回复里调用了工具、内容为空、因长度上限被截断时，网关改为发送完整历史。请求详情会显示**压缩失败**及原因，并且 60 秒内不再为这段对话尝试压缩。
+摘要请求失败，或者回复里调用了工具、内容为空、因长度上限被截断时，网关改为发送完整历史。请求详情会显示**压缩失败**及原因，并且 60 秒内不再为这段对话尝试压缩，这期间的请求记录原因 `backoff`。这些请求在请求列表中都显示为降级。
 
 只有一种情况会保留摘要：摘要写完后用量仍达到**压缩时机**（例如系统提示词和工具本身就占了窗口的大部分）。这时网关照常使用这份摘要，同时记一次失败，同样等 60 秒再尝试。
 
```

**File**: `docs/zh/gateway/12-troubleshooting.md` (modified, +3/-1)
```diff
@@ -207,8 +207,9 @@ OpenViking 异常期间，请求照常发给模型，只是不带记忆，结束
 | `cut_not_found` | 客户端最新的消息和网关存下的历史对不上，网关无法确定截断点。通常是暂时的。 |
 | `summary_failed` | 意外的内部错误。在网关日志里查找 "OpenViking Gateway summary failed"。 |
 | `still_over_threshold` | 摘要已经写好并保留，但用量仍达到**压缩时机**：系统提示词、工具和摘要本身就占满了大部分窗口。调小**摘要长度上限**，或者检查模型的上下文窗口设置。 |
+| `backoff` | 这段对话不到 60 秒前压缩失败过，这次请求跳过了压缩。原因见之前那次请求。 |
 
-除 `still_over_threshold` 外，其他原因下这次请求都发送了完整历史。无论哪种原因，网关都会等 60 秒再尝试压缩这段对话。
+除 `still_over_threshold` 外，其他原因下这次请求都发送了完整历史。无论哪种原因，网关都会等 60 秒再尝试压缩这段对话。这些请求在请求列表中都显示为降级（`compaction_failed`）。
 
 ## 文件导入或下载失败 {#file-imports-or-downloads-fail}
 
@@ -239,6 +240,7 @@ OpenViking 异常期间，请求照常发给模型，只是不带记忆，结束
 | OpenViking 工具调用失败（`hidden_tool_loop_failed`） | 模型使用 OpenViking 工具时未能完成回答，客户端收到错误。 | 见[失败处理](04-openviking-tools.md#failure-handling)。 |
 | 模型未返回回答（`hidden_reply_without_anchor`） | 模型在这次请求中使用了 OpenViking 工具，但没有返回可用于继续对话的内容。客户端仍收到了回复，但下一轮无法沿用这次工具调用的结果。 | 重试本次提问，或开始一段新对话。 |
 | 回复未保存（`capture_parse_failure`） | 流式回复无法解析，这次请求没有保存这一轮，客户端不受影响。 | 无需处理。客户端在下一轮发回这条回复时，它随下一轮一起保存。 |
+| 压缩失败（`compaction_failed`） | 对话已到压缩时机，但压缩失败，或因最近一次失败而跳过，通常发送了完整历史。 | 见[长对话超出上下文长度](#long-conversations-hit-the-context-limit)。 |
 | 密钥未校验（`revocation_check_unavailable`） | OpenViking 无法确认这把网关密钥，请求在没有检查是否已吊销的情况下照常处理。 | 检查 OpenViking 是否可达、运行是否正常。 |
 
 ## Redis 不可用 {#redis-unavailable}
```

**File**: `openviking_gateway/compaction.py` (modified, +2/-0)
```diff
@@ -41,6 +41,8 @@
     "into this one. Leave out the gateway's opening notes; the gateway adds them again. Write "
     "plain text, do not call tools, and stay under {tokens} tokens."
 )
+# The result of each tool call a summary reply makes; the summary is then asked for once more.
+TOOLS_UNAVAILABLE = "Tools are unavailable while summarizing. Write the summary as plain text."
 # With session_history the cut part stays searchable, but only by exact strings.
 LOOKUP_STRINGS = (
     'End the summary with a short section "Strings to look up later": exact strings from the '
```

**File**: `openviking_gateway/kernel.py` (modified, +23/-8)
```diff
@@ -25,6 +25,7 @@
 from .client import VikingError, peer_argument
 from .compaction import (
     BACKOFF_SECONDS,
+    TOOLS_UNAVAILABLE,
     active_cut,
     apply_cut,
     cut_hint,
@@ -963,7 +964,12 @@ async def compact(self, request, credential, policy, summarize):
         """
         failed_at = request.observation.value.get("compaction", {}).get("failed_at", 0)
         cut = cut_point(request)
-        if cut <= active_cut(request) or time.time() - failed_at < BACKOFF_SECONDS:
+        if cut <= active_cut(request):
+            return
+        if time.time() - failed_at < BACKOFF_SECONDS:
+            # The full history goes out again; the backoff runs from the failure itself.
+            request.metrics["compaction_failed"] = "backoff"
+            degrade(request.metrics, "compaction_failed", keep=True)
             return
         adapter = tool_protocol(request.protocol)
         body, kept = self.assembled(request), request.body[adapter.field][cut + 1 :]
@@ -981,18 +987,25 @@ async def compact(self, request, credential, policy, summarize):
             )
             instruction = summary_instruction(policy.summary_max_tokens, in_progress, lookup)
             limit = policy.summary_max_tokens
+            ask = adapter.summary_request(body, span, instruction, limit)
             try:
-                response = await summarize(
-                    request, adapter.summary_request(body, span, instruction, limit)
-                )
+                response = await summarize(request, ask)
             except SummaryError as error:
                 # Models with a small output limit reject the headroom; ask for the bare cap.
                 if error.reason != "summary_http_400":
                     raise
-                response = await summarize(
-                    request, adapter.summary_request(body, span, instruction, limit, headroom=0)
-                )
-            summary = adapter.summary_text(response).strip()
+                ask = adapter.summary_request(body, span, instruction, limit, headroom=0)
+                response = await summarize(request, ask)
+            try:
+                summary = adapter.summary_text(response)
+            except SummaryError as error:
+                # Anthropic summaries keep the tool choice for the cache, so a model may still
+                # call a tool. Refusing its calls extends the request, which keeps the cache.
+                if error.reason != "summary_tool_call":
+                    raise
+                ask = adapter.refuse_calls(ask, response, TOOLS_UNAVAILABLE)
+                summary = adapter.summary_text(await summarize(request, ask))
+            summary = summary.strip()
             if not summary:
                 raise SummaryError("summary_empty")
         except SummaryError as error:
@@ -1034,6 +1047,8 @@ async def compact(self, request, credential, policy, summarize):
 
     async def compaction_failed(self, request, reason):
         request.metrics["compaction_failed"] = reason
+        # Kept behind an earlier degradation, which may explain a cache miss.
+        degrade(request.metrics, "compaction_failed", keep=True)
         failure = {"failed_at": time.time(), "reason": reason}
         await self.update_observation(request, lambda value: {**value, "compaction": failure})
 
```

#### Recent Merged Pull Requests:
- **PR #8919** (2026-12-04): fix(storage): serialize directory index commits with ACL updates (@CaucherWang)
- **PR #8912** (2026-12-04): feat(frontend): sync December 3 follow-ups and prepare React 0.4.0 (@yufeng201)
- **PR #8907** (2026-12-04): fix(gateway): keep a compaction summary from ending in a tool call and show a failed compaction as degraded (@t0saki)
- **PR #8905** (2026-12-04): fix(gateway): read the whole model list in the upstream connection test (@t0saki)
- **PR #8901** (2026-12-04): fix(ci): make Magpie npm releases opt-in (@yufeng201)
- **PR #8897** (2026-12-04): fix(live-context): create live context mounts store when using it. (@vikinglbx)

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

## X. compile): harden configuration updates and empty-source runs

**RULE**:
When implementing operations in `docs/en/api/23-agent-runtime.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in volcengine/OpenViking. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `c4795017`: compile): harden configuration updates and empty-source runs. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `docs/en/api/23-agent-runtime.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
Only the configuration owner or the executor saved on the configuration can update it. When `from`, `to`, and `skill` match their saved values, directory permissions are not revalidated, so a revoked target permission does not prevent disabling a scheduled task; changed values are still validated.

A saved run freezes `task_id`, `actor`, `status`, `created_at`, `started_at`, `finished_at`, `params`, `result`, `error`, and `meta`. `params` contains the full public inputs and scheduling configuration accepted for that run. `result` contains `created`, `updated`, and `deleted` counts, plus `completion_status: "noop"` when execution was skipped. Its metadata is limited to:
| `noop_reason` | Present only for no-op runs. `empty_sources` indicates that the source directories meet the skip condition below. `no_changes` indicates that the incremental plan has no changes. |
No-op runs may reuse the start snapshot. Compile is skipped when there is no successful baseline and every `from` directory has zero indexed files and is either empty or contains only files whose names start with `.`. The run ends as `completed` with `result.completion_status: "noop"` without submitting to Runtime. With a
```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
A saved run freezes `task_id`, `actor`, `status`, `created_at`, `started_at`, `finished_at`, `params`, `result`, `error`, and `meta`. `params` contains the full public inputs and scheduling configuration accepted for that run. `result` contains `created`, `updated`, and `deleted` counts. Its metadata is limited to:
No-op runs may reuse the start snapshot. Failure and cancellation do not advance the successful source baseline. Public configuration, run and task responses do not expose execution credentials.
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `c4795017` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
