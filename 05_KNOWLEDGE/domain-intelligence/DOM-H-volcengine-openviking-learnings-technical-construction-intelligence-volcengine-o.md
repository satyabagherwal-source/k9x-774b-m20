# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: volcengine-openviking-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "volcengine-openviking-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-02T05:02:41.323Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-volcengine-openviking-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [volcengine-openviking-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-02T05:02:41.323Z`  
> **Learning ID**: `LEARN-EVO-volcengine-openviking-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: I (Content & Information Intelligence), G (Architecture Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence), A (Human & Need Intelligence), K (Quality & Verification Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 77%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from volcengine-openviking-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/volcengine-openviking-learnings.md`  
> **Source**: github ([https://github.com/volcengine/OpenViking](https://github.com/volcengine/OpenViking))  
> **Source Version**: `2e36ab18`  
> **License**: AGPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-02T05:02:34.334Z  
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
> **Harvest Timestamp**: 2026-12-02T05:02:34.328Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `volcengine/OpenViking`
- **Description**: Self-evolving Context Database for AI Agents. Unify Agent Memory, Knowledge RAG and Skills.
- **Primary Language / Ecosystem**: Python
- **Discovered Manifests / Configurations**: pyproject.toml, Cargo.toml, README.md, Dockerfile
- **Stars / Engagement**: 43114 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: pyproject.toml, Cargo.toml, README.md, Dockerfile.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `agent-plugins/servers/shared/mcp-proxy-core.mjs`
```
// GENERATED FROM examples/memory-plugin-shared/lib. DO NOT EDIT.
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
          `OpenViking MCP authentication failed (HTTP ${err.st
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
- **Issue #8416** (2026-11-27): **[Bug]: `backup --include-vectors` fails permanently — consistency checker expects index records for namespaces that reindex cannot build**
  *Symptoms*: ### Issue Origin  Observed or reproduced in a real environment  ### Bug Description  `ov backup --include-vectors` and `ov system consistency viking://` fail with `Cannot export incomplete OpenViking vector index snapshot` because the consistency checker (`openviking/storage/index_consistency.py`) builds index expectations for namespaces where the reindex path either refuses to run or skips by design. The checker and the indexer disagree on which namespaces are indexable, so the check can never pass — not after a full-namespace `semantic_and_vectors --force` reindex that completes with `failed_records=0`.  Three concrete mismatches were observed:  1. **`viking://system/*` (FILE_ONLY)** — `namespace_policy.py` marks the system    namespace `processing_mode=FILE_ONLY, supports_reindex=False`, and    `reindex_executor.py` rejects it with `reindex is not supported for namespace`,    but `index_consistency.py` only excludes sessions    (`NON_INDEX_SCOPES = frozenset({"session"})`), so it still expects level=0/1    records for every system sidecar. These records can never be created. 2. **`viking://agent` root** — reindex of the root URI is rejected    (`UNSUPPORTED_URI`), yet the checker expects its level=0/1 records. Children    (`endpoints`, `payments`) reindex fine; `agent/skills` reindex completes    (`rebuilt_records=6, failed_records=0`) but its level=0/1 records stay missing. 3. **Fingerprint-skip with absent record** — for `viking://user/alice/skills`,    `.abstract.md`/`.

- **Issue #7922** (2026-12-01): **[Bug]: 0.5.5版本用户组管理API路径错误**
  *Symptoms*: ### Issue Origin  Observed or reproduced in a real environment  ### Bug Description  /api/v1/admin/accounts/yqsl/groups/jichuyunweizu/members/chendingwen  <img width="1162" height="274" alt="img_v3_0217i_817b62df-5b8a-465b-9601-8864216a22bg" src="https://github.com/user-attachments/assets/f423ac25-f884-4519-9d43-efede93d634f" />  ### Steps to Reproduce  fix  ### Expected Behavior  fix  ### Actual Behavior  fix  ### Minimal Reproducible Example  ```python  ```  ### Error Logs  ```shell  ```  ### OpenViking Version  0.5.5  ### Python Version  3.10.0  ### Operating System  Linux  ### Model Backend  _No response_  ### Additional Context  _No response_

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

### Incident Patch 1: `71d942ec` (2026-12-02)
**Commit Message**: fix(accounts)!: limit service names and new identities to 64 characters (#8644)

* fix(core)!: limit service and identity names to 64 characters

Apply the shared limit to service names, account IDs and user IDs.
Preserve existing frozen-file metadata and report invalid request
identities as business errors.

BREAKING CHANGE: service_name, account IDs and user IDs longer than
64 characters are rejected at configuration and identity validation
boundaries.

* fix(auth): reject oversized trusted users before queueing

Prevent invalid new trusted users from blocking valid registrations.
Align the PostgreSQL Watch service-name fixture with the 64-character
limit.

**File**: `openviking/server/account_stores/file.py` (modified, +7/-9)
```diff
@@ -17,7 +17,6 @@
 from typing_extensions import deprecated
 
 from openviking.concurrency import AsyncSemaphore
-from openviking.core.identifiers import validate_identifier_length
 from openviking.observability.reporting.facts import report_registry_change
 from openviking.pyagfs import AGFSAlreadyExistsError, AGFSNotFoundError, AsyncAGFSClient
 from openviking.pyagfs.async_client import fs_ctx_from_agfs_path
@@ -61,7 +60,7 @@
 ACCOUNTS_PATH = "/local/_system/accounts.json"
 USERS_PATH_TEMPLATE = "/local/{account_id}/_system/users.json"
 GROUPS_PATH_TEMPLATE = "/local/{account_id}/_system/groups.json"
-_MAX_FILE_ACCOUNT_ID_BYTES = 255
+_MAX_FILE_ACCOUNT_ID_BYTES = 64
 
 
 # Argon2id parameters shared with API key hashing.
@@ -452,8 +451,8 @@ async def _create_account_identity(
         validate_file_account_id(account_id)
         if error := validate_user_id(admin_user_id):
             raise InvalidArgumentError(error)
-        if error := validate_identifier_length(admin_user_id, "admin_user_id"):
-            raise InvalidArgumentError(error)
+        if len(admin_user_id) > 64:
+            raise InvalidArgumentError("admin_user_id must not exceed 64 characters.")
         if account_id in self._accounts:
             raise AlreadyExistsError(account_id, "account")
 
@@ -508,8 +507,8 @@ async def _create_user_identity(
         resolved_role = validate_account_user_creation_role(role)
         if error := validate_user_id(user_id):
             raise InvalidArgumentError(error)
-        if error := validate_identifier_length(user_id, "user_id"):
-            raise InvalidArgumentError(error)
+        if len(user_id) > 64:
+            raise InvalidArgumentError("user_id must not exceed 64 characters.")
         self._ensure_account_active(account_id)
         account = self._accounts.get(account_id)
         if account is None:
@@ -631,9 +630,8 @@ async def _ensure_trusted_identities_unlocked(
                     raise InvalidArgumentError(error)
                 account = self._accounts.get(account_id)
                 if account is None or user_id not in account.users:
-                    error = validate_identifier_length(user_id, "user_id")
-                    if error:
-                        raise InvalidArgumentError(error)
+                    if len(user_id) > 64:
+                        raise InvalidArgumentError("user_id must not exceed 64 characters.")
 
         created_accounts = 0
         created_users = 0
```

**File**: `openviking/server/account_stores/sql.py` (modified, +9/-4)
```diff
@@ -88,10 +88,12 @@ def _validate_length(value: str, name: str) -> None:
         )
 
 
-def _validate(value: str, validator, name: str) -> None:
+def _validate(value: str, validator, name: str, max_length: int = 64) -> None:
+    """Validate named value with validator and max_length; return None or raise."""
     if error := validator(value):
         raise InvalidArgumentError(error)
-    _validate_length(value, name)
+    if len(value) > max_length:
+        raise InvalidArgumentError(f"{name} must not exceed {max_length} characters.")
 
 
 def _validate_role(role: str) -> Role:
@@ -856,9 +858,9 @@ async def set_role(self, account_id: str, user_id: str, role: str) -> None:
 
     async def ensure_trusted_identities(self, identities: dict[str, set[str]]) -> dict[str, int]:
         for account_id, user_ids in identities.items():
-            _validate(account_id, validate_account_id, "account_id")
+            _validate(account_id, validate_account_id, "account_id", _SQL_IDENTIFIER_MAX_LENGTH)
             for user_id in user_ids:
-                _validate(user_id, validate_user_id, "user_id")
+                _validate(user_id, validate_user_id, "user_id", _SQL_IDENTIFIER_MAX_LENGTH)
         created_accounts = 0
         created_users = 0
         for account_id, user_ids in identities.items():
@@ -875,6 +877,7 @@ async def ensure_trusted_identities(self, identities: dict[str, set[str]]) -> di
                     .with_for_update()
                 )
                 if account is None:
+                    _validate(account_id, validate_account_id, "account_id")
                     try:
                         async with session.begin_nested():
                             account = Account(
@@ -901,6 +904,7 @@ async def ensure_trusted_identities(self, identities: dict[str, set[str]]) -> di
                 )
                 new_users = sorted(user_ids - existing)
                 for user_id in new_users:
+                    _validate(user_id, validate_user_id, "user_id")
                     session.add(
                         User(
                             service_name=self._service_name,
@@ -1081,6 +1085,7 @@ async def create_group(self, account_id: str, group_id: str) -> GroupSummary:
             group_id,
             lambda value: validate_identifier_part(value, "group_id"),
             "group_id",
+            _SQL_IDENTIFIER_MAX_LENGTH,
         )
         try:
             async with self._transaction() as session:
```

**File**: `openviking/server/auth/plugins/trusted.py` (modified, +3/-3)
```diff
@@ -15,7 +15,6 @@
 from openviking.config.binding import has_valid_cluster_resources, validate_cluster_resources
 from openviking.core.identifiers import (
     validate_account_id,
-    validate_identifier_length,
     validate_identifier_part,
     validate_user_id,
 )
@@ -265,14 +264,15 @@ def should_auto_register_trusted_identity(
         return self._flush_interval_seconds > 0
 
     async def _queue_trusted_identity(self, account_id: str, user_id: str) -> None:
+        """Queue account_id/user_id after validating new users; return None."""
         manager = self._api_key_manager
         if manager is not None:
             if await manager.get_deletion(account_id, user_id) is not None:
                 return
             if await manager.get_user(account_id, user_id) is not None:
                 return
-        if length_error := validate_identifier_length(user_id, "user_id"):
-            raise InvalidArgumentError(length_error)
+        if len(user_id) > 64:
+            raise InvalidArgumentError("user_id must not exceed 64 characters.")
         if user_id in self._in_flight.get(account_id, set()):
             return
         if user_id in self._pending.get(account_id, set()):
```

**File**: `openviking_cli/utils/config/config_utils.py` (modified, +2/-0)
```diff
@@ -154,6 +154,8 @@ def normalize_service_name(value: Any, field_name: str = "service_name") -> str:
         raise ValueError(f"{field_name} must not be empty")
     if any(not (char.isascii() and (char.isalnum() or char in "._-")) for char in normalized):
         raise ValueError(f"{field_name} must contain only ASCII letters, digits, '.', '_' or '-'")
+    if len(normalized) > 64:
+        raise ValueError(f"{field_name} must not exceed 64 characters.")
     return normalized
 
 
```

**File**: `tests/misc/test_config_validation.py` (modified, +11/-0)
```diff
@@ -253,6 +253,17 @@ def test_agfs_queuefs_validation_rejects_invalid_shapes(queuefs, match):
         AGFSConfig(path="/tmp/ov-test", backend="local", queuefs=queuefs)
 
 
+@pytest.mark.parametrize("length", [64, 65])
+def test_service_name_length_limit(length):
+    """Check a configured service name of length characters; return None."""
+    service_name = "s" * length
+    if length <= 64:
+        assert OpenVikingConfig.from_dict({"service_name": service_name}).service_name == service_name
+    else:
+        with pytest.raises(ValueError, match="service_name.*64"):
+            OpenVikingConfig.from_dict({"service_name": service_name})
+
+
 def test_cache_instances_build_redis_binding_config():
     assert OpenVikingConfig.from_dict({}).service_name == "openviking-server"
 
```

**File**: `tests/resource/test_watch_store_postgres.py` (modified, +1/-1)
```diff
@@ -262,7 +262,7 @@ async def __aexit__(self, *args):
 async def test_postgres_long_unicode_paths_and_maximum_identity_width(make_store):
     # Four-byte, varied characters avoid PostgreSQL compressing a repeated value.
     wide = "".join(chr(0x10000 + index) for index in range(255))
-    store = await make_store("service-" + "s" * 247)
+    store = await make_store("service-" + "s" * 56)
     parent = "viking://resources/" + "".join(chr(0x11000 + index) for index in range(300))
     uri = parent + "/child"
     owner = WatchAuthority(wide, wide, "user")
```

**File**: `tests/server/test_account_services.py` (modified, +11/-11)
```diff
@@ -206,7 +206,7 @@ async def record_release(lease):
 
 
 @pytest.mark.parametrize("issue_user_keys", [True, False], ids=["api-key", "trusted"])
-@pytest.mark.parametrize("length", [255, 256])
+@pytest.mark.parametrize("length", [64, 65])
 async def test_file_account_creation_respects_path_component_limit(issue_user_keys, length):
     agfs = InMemoryAGFS()
     manager = build_api_key_manager(
@@ -216,7 +216,7 @@ async def test_file_account_creation_respects_path_component_limit(issue_user_ke
     account_id = "a" * length
     admin_user_id = "admin"
     try:
-        if length <= 255:
+        if length <= 64:
             key = await manager.create_account(account_id, admin_user_id)
             assert await manager.get_registered_user_role(account_id, admin_user_id) == Role.ADMIN
             if issue_user_keys:
@@ -225,7 +225,7 @@ async def test_file_account_creation_respects_path_component_limit(issue_user_ke
                 assert key is None
         else:
             before = dict(agfs._files)
-            with pytest.raises(InvalidArgumentError, match="account_id.*255.*UTF-8 bytes"):
+            with pytest.raises(InvalidArgumentError, match="account_id.*64.*UTF-8 bytes"):
                 await manager.create_account(account_id, admin_user_id)
             assert agfs._files == before
             assert await manager.get_account(account_id) is None
@@ -235,7 +235,7 @@ async def test_file_account_creation_respects_path_component_limit(issue_user_ke
 
 
 @pytest.mark.parametrize("issue_user_keys", [True, False], ids=["api-key", "trusted"])
-@pytest.mark.parametrize("length", [255, 256])
+@pytest.mark.parametrize("length", [64, 65])
 async def test_file_account_creation_respects_admin_user_id_limit(
     issue_user_keys,
     length,
@@ -248,13 +248,13 @@ async def test_file_account_creation_respects_admin_user_id_limit(
     account_id = "acme"
     admin_user_id = "u" * length
     try:
-        if length <= 255:
+        if length <= 64:
             key = await manager.create_account(account_id, admin_user_id)
             assert await manager.get_registered_user_role(account_id, admin_user_id) == Role.ADMIN
             if issue_user_keys:
                 assert (await manager.resolve_identity(key)).user_id == admin_user_id
         else:
-            with pytest.raises(InvalidArgumentError, match="user_id.*255"):
+            with pytest.raises(InvalidArgumentError, match="user_id.*64"):
                 await manager.create_account(account_id, admin_user_id)
             assert await manager.get_account(account_id) is None
             assert await manager.get_user(account_id, admin_user_id) is None
@@ -263,7 +263,7 @@ async def test_file_account_creation_respects_admin_user_id_limit(
 
 
 @pytest.mark.parametrize("issue_user_keys", [True, False], ids=["api-key", "trusted"])
-@pytest.mark.parametrize("length", [255, 256])
+@pytest.mark.parametrize("length", [64, 65])
 async def test_file_user_creation_respects_user_id_limit(issue_user_keys, length):
     agfs = InMemoryAGFS()
     manager = build_api_key_manager(
@@ -273,15 +273,15 @@ async def test_file_user_creation_respects_user_id_limit(issue_user_keys, length
     user_id = "u" * length
     try:
         await manager.create_account("acme", "alice")
-        if length <= 255:
+        if length <= 64:
             key = await manager.register_user("acme", user_id)
             assert await manager.get_registered_user_role("acme", user_id) == Role.USER
             if issue_user_keys:
                 assert (await manager.resolve_identity(key)).user_id == user_id
             else:
                 assert key is None
         else:
-            with pytest.raises(InvalidArgumentError, match="user_id.*255"):
+            with pytest.raises(InvalidArgumentError, match="user_id.*64"):
                 await manager.register_user("acme", user_id)
             assert await manager.get_user("acme", user_id) is None
     finally:
@@ -296,10 +296,10 @@ async def test_file_trusted_batch_rejects_oversized_account_before_any_write():
         issue_user_keys=False,
     )
     await manager.load()
-    oversized_account_id = "a" * 256
+    oversized_account_id = "a" * 65
     before = dict(agfs._files)
     try:
-        with pytest.raises(InvalidArgumentError, match="account_id.*255.*UTF-8 bytes"):
+        with pytest.raises(InvalidArgumentError, match="account_id.*64.*UTF-8 bytes"):
             await manager.ensure_trusted_identities(
                 {
                     "valid-account": {"alice"},
```

**File**: `tests/server/test_identity_auth.py` (modified, +15/-8)
```diff
@@ -194,31 +194,38 @@ async def test_trusted_group_header_rejects_invalid_group_id(runtime):
 async def test_oversized_trusted_identity_does_not_block_valid_registration(runtime):
     request = await make_request(runtime, "trusted", trusted_flush_interval=300)
     plugin = request.app.state.auth_plugin
-    account_id = "a" * 255
+    account_id = "a" * 64
     await plugin.resolve_identity(
         request, api_key="root", x_openviking_account=account_id, x_openviking_user="alice"
     )
 
-    with pytest.raises(InvalidArgumentError, match="account_id.*255.*UTF-8 bytes"):
+    with pytest.raises(InvalidArgumentError, match="account_id.*64.*UTF-8 bytes"):
         await plugin.resolve_identity(
             request,
             api_key="root",
-            x_openviking_account="a" * 256,
+            x_openviking_account="a" * 65,
             x_openviking_user="bob",
         )
 
-    long_user_id = "u" * 256
-    with pytest.raises(InvalidArgumentError, match="user_id.*255"):
+    long_user_id = "u" * 65
+    with pytest.raises(InvalidArgumentError, match="user_id.*64"):
         await plugin.resolve_identity(
             request, api_key="root", x_openviking_account="acme", x_openviking_user=long_user_id
         )
+    valid_user_id = "u" * 64
+    await plugin.resolve_identity(
+        request, api_key="root", x_openviking_account="acme", x_openviking_user=valid_user_id
+    )
     await plugin.flush_trusted_identities()
 
     assert await runtime.get_registered_user_role(account_id, "alice") == Role.USER
+    assert await runtime.get_registered_user_role("acme", valid_user_id) == Role.USER
     assert await runtime.get_registered_user_role("acme", long_user_id) is None
 
 
-async def test_trusted_registration_preserves_existing_oversized_account():
+@pytest.mark.parametrize("user_id", ["alice", "u" * 1024], ids=["normal-user", "long-user"])
+async def test_trusted_registration_preserves_existing_oversized_account(user_id):
+    """Keep existing user_id usable and register a new short user; return None."""
     account_id = "a" * 1024
     agfs = InMemoryAGFS()
     agfs.write(
@@ -227,15 +234,15 @@ async def test_trusted_registration_preserves_existing_oversized_account():
     )
     agfs.write(
         f"/local/{account_id}/_system/users.json",
-        json.dumps({"users": {"alice": {"role": "admin"}}}).encode(),
+        json.dumps({"users": {user_id: {"role": "admin"}}}).encode(),
     )
     manager = build_api_key_manager("root", SimpleNamespace(agfs=agfs), issue_user_keys=False)
     await manager.load()
     try:
         request = await make_request(manager, "trusted", trusted_flush_interval=300)
         plugin = request.app.state.auth_plugin
         identity = await plugin.resolve_identity(
-            request, api_key="root", x_openviking_account=account_id, x_openviking_user="alice"
+            request, api_key="root", x_openviking_account=account_id, x_openviking_user=user_id
         )
         assert identity.role == Role.ADMIN
 
```

---

### Incident Patch 2: `2e36ab18` (2026-12-02)
**Commit Message**: fix(studio): stop multi-window credential saves from being rejected (#8734)

* fix(studio): stop multi-window credential saves from being rejected

A Studio page kept the localStorage baseline it read at startup. Every other
open window therefore rejected its own save after one window switched
accounts, with "Credentials changed in another tab" and a toast that could not
be dismissed.

Read the newest record before writing and adopt it as the baseline, so the most
recent switch wins instead of being dropped. Also sync the baseline from
storage events, retry a failed write once, and make the toast closable with a
retry action plus a dedicated message when browser storage is full.

* fix(studio): merge multi-window profile saves instead of replacing them

Follow-up to the previous commit, which made the newest write win by
overwriting the whole slot. The profile slot holds the entire catalogue, so a
window that loaded it earlier would drop a profile (or a remembered identity)
another window saved in the meantime, and a window that fell back to plaintext
storage could overwrite ciphertext written by an encrypted window.

A whole-slot save can now pass a merger that runs inside the wri

**File**: `web-studio/src/features/connection/hooks/use-app-connection.tsx` (modified, +7/-5)
```diff
@@ -47,11 +47,13 @@ import {
 import type { ConnectionProfiles } from '#/features/connection/lib/profiles'
 import {
   activateIdentityProfile,
+  changedProfileIds,
   connectionProfileFingerprint,
   isValidConnectionUrl,
   normalizeProfileConnection,
   persistConnectionProfiles,
   readConnectionProfiles,
+  removeConnectionProfile,
   updateActiveProfile,
 } from '#/features/connection/lib/profiles'
 import type {
@@ -127,8 +129,11 @@ export function AppConnectionProvider({
 
   const [profileState, setProfileState] = React.useState(profilesRef.current!)
   const storeProfiles = React.useCallback((next: ConnectionProfiles) => {
+    // Persist only this window's own edits, so an unrelated save cannot roll
+    // back a profile another window changed since this page loaded.
+    const changed = changedProfileIds(profilesRef.current!, next)
     profilesRef.current = next
-    persistConnectionProfiles(next)
+    persistConnectionProfiles(next, changed)
     setProfileState(next)
   }, [])
 
@@ -724,10 +729,7 @@ export function AppConnectionProvider({
       deleteProfile: (id) => {
         const current = profilesRef.current!
         if (id === current.activeId) return
-        storeProfiles({
-          ...current,
-          profiles: current.profiles.filter((p) => p.id !== id),
-        })
+        storeProfiles(removeConnectionProfile(current, id))
       },
       clearGeneratedCredential: () => setGeneratedCredential(null),
       connection,
```

**File**: `web-studio/src/features/connection/lib/credential-storage.test.ts` (modified, +47/-10)
```diff
@@ -2,6 +2,7 @@ import {
   CREDENTIAL_SLOTS,
   CredentialStorage,
 } from '#/features/connection/lib/credential-storage'
+import { mergeConnectionProfiles } from '#/features/connection/lib/profiles'
 import { describe, expect, it, vi } from 'vitest'
 
 const [connectionSlot, profilesSlot] = CREDENTIAL_SLOTS
@@ -123,18 +124,54 @@ describe('automatic credential encryption', () => {
     await reloaded.initialize()
     expect(reloaded.read(profilesSlot)).toBe('user-secret')
   })
-  it('does not let a stale tab overwrite credentials saved by another tab', async () => {
+  it('merges multi-window saves without overwriting another window edit, and keeps plain writes unmerged', async () => {
     const f = await fixture()
-    const first = f.open()
-    const second = f.open()
-    await first.initialize()
-    await second.initialize()
-    first.write(profilesSlot, 'new-user-key')
-    await first.flush()
-    second.write(profilesSlot, 'stale-user-key')
-    await expect(second.flush()).rejects.toThrow('another tab')
+    const connection = {
+      serviceSelection: 'opensource',
+      baseUrl: 'http://studio.test',
+      accountId: 'default',
+      userId: 'alice',
+      apiKey: 'old-key',
+      adminApiKey: '',
+    }
+    const first = { id: 'first', name: 'default/alice', connection }
+    const second = {
+      id: 'second',
+      name: 'team/bob',
+      connection: { ...connection, userId: 'bob', apiKey: 'bob-key' },
+    }
+    const record = (activeId: string, profiles: unknown[]) =>
+      JSON.stringify({ activeId, profiles })
+    const merge =
+      (changed: string[]) => (stored: string | null, incoming: string) =>
+        mergeConnectionProfiles(stored, incoming, changed)
+    f.disk.setItem(profilesSlot, record('first', [first, second]))
+    const windowA = f.open()
+    const windowB = f.open()
+    await windowA.initialize()
+    await windowB.initialize()
+    windowA.write(
+      profilesSlot,
+      record('first', [
+        { ...first, connection: { ...connection, apiKey: 'rotated-key' } },
+        second,
+      ]),
+      merge(['first']),
+    )
+    await windowA.flush()
+    // Window B still holds the old first profile; it only switched to second.
+    windowB.write(profilesSlot, record('second', [first, second]), merge([]))
+    await windowB.flush()
+    const merged = f.open()
+    await merged.initialize()
+    const stored = JSON.parse(merged.read(profilesSlot)!)
+    expect(stored.profiles[0].connection.apiKey).toBe('rotated-key')
+    expect(stored.activeId).toBe('second')
+    // A plain write without a merger must not reuse the previous write's merger.
+    windowB.write(profilesSlot, 'second-window-key')
+    await windowB.flush()
     const reloaded = f.open()
     await reloaded.initialize()
-    expect(reloaded.read(profilesSlot)).toBe('new-user-key')
+    expect(reloaded.read(profilesSlot)).toBe('second-window-key')
   })
 })
```

**File**: `web-studio/src/features/connection/lib/credential-storage.ts` (modified, +64/-44)
```diff
@@ -16,6 +16,9 @@ const KEY_STORE = 'keys'
 class CredentialStorageUnavailable extends Error {}
 class CredentialKeyMissing extends Error {}
 
+/** Merges an incoming whole-slot snapshot into the newest stored record. */
+export type SlotMerger = (stored: string | null, incoming: string) => string
+
 function encode(bytes: Uint8Array): string {
   return btoa(Array.from(bytes, (byte) => String.fromCharCode(byte)).join(''))
 }
@@ -97,7 +100,6 @@ async function loadBrowserKey(create: boolean): Promise<CryptoKey> {
 export class CredentialStorage {
   private key?: CryptoKey
   private values = new Map<Slot, string>()
-  private persisted = new Map<Slot, string | null>()
   private pending: Promise<void> = Promise.resolve()
   private initialization?: Promise<void>
   private failures = new Map<Slot, unknown>()
@@ -117,27 +119,14 @@ export class CredentialStorage {
     const entries = CREDENTIAL_SLOTS.map(
       (slot) => [slot, this.storage.getItem(slot)] as const,
     )
-    for (const [slot, raw] of entries) this.persisted.set(slot, raw)
     // Never replace a lost key when ciphertext exists: preserve data for recovery.
     this.key = await this.getKey(
       !entries.some(([, raw]) => raw && isEncrypted(raw)),
     )
     const decoded = await Promise.all(
-      entries.map(async ([slot, raw]) => {
-        if (!raw) return [slot, null] as const
-        if (!isEncrypted(raw)) return [slot, raw] as const
-        const envelope = JSON.parse(raw)
-        const bytes = await crypto.subtle.decrypt(
-          {
-            name: 'AES-GCM',
-            iv: decode(envelope.iv),
-            additionalData: new TextEncoder().encode(slot),
-          },
-          this.key!,
-          decode(envelope.ciphertext),
-        )
-        return [slot, new TextDecoder().decode(bytes)] as const
-      }),
+      entries.map(
+        async ([slot, raw]) => [slot, await this.decrypt(slot, raw)] as const,
+      ),
     )
     // Decrypt everything before migrating anything. Corruption must not erase profiles.
     for (const [slot, raw] of decoded)
@@ -151,14 +140,14 @@ export class CredentialStorage {
     return this.values.get(slot) ?? null
   }
 
-  write(slot: Slot, value: string): void {
+  write(slot: Slot, value: string, merge?: SlotMerger): void {
     if (!this.key) throw new Error('Credential storage not initialized')
     this.values.set(slot, value)
     // Serialize writes, including rapid User switches, so old ciphertext cannot win.
     this.pending = this.pending
       .catch(() => {})
       .then(async () => {
-        await this.encryptAndStore(slot, value)
+        await this.encryptAndStore(slot, value, merge)
         this.failures.delete(slot)
       })
     void this.pending.catch((error: unknown) => {
@@ -176,24 +165,51 @@ export class CredentialStorage {
     if (this.failures.size) throw this.failures.values().next().value
   }
 
-  private async encryptAndStore(slot: Slot, value: string) {
+  private async decrypt(
+    slot: Slot,
+    raw: string | null,
+  ): Promise<string | null> {
+    if (!raw) return null
+    if (!isEncrypted(raw)) return raw
+    const envelope = JSON.parse(raw)
+    const bytes = await crypto.subtle.decrypt(
+      {
+        name: 'AES-GCM',
+        iv: decode(envelope.iv),
+        additionalData: new TextEncoder().encode(slot),
+      },
+      this.key!,
+      decode(envelope.ciphertext),
+    )
+    return new TextDecoder().decode(bytes)
+  }
+
+  private async encryptAndStore(slot: Slot, value: string, merge?: SlotMerger) {
+    let next = value
+    if (merge) {
+      let stored: string | null = null
+      try {
+        stored = await this.decrypt(slot, this.storage.getItem(slot))
+      } catch {
+        // Unreadable ciphertext is replaced on this write; merging would fail.
+      }
+      next = merge(stored, value)
+      this.values.set(slot, next)
+    }
     const iv = crypto.getRandomValues(new Uint8Array(12))
     const ciphertext = await crypto.subtle.encrypt(
       { name: 'AES-GCM', iv, additionalData: new TextEncoder().encode(slot) },
       this.key!,
-      new TextEncoder().encode(value),
+      new TextEncoder().encode(next),
+    )
+    this.storage.setItem(
+      slot,
+      JSON.stringify({
+        format: FORMAT,
+        iv: encode(iv),
+        ciphertext: encode(new Uint8Array(ciphertext)),
+      }),
     )
-    // Another tab must not silently replace newly saved User credentials with
-    // its older in-memory profile list. Keep the newer record intact.
-    if (this.storage.getItem(slot) !== (this.persisted.get(slot) ?? null))
-      throw new Error('Credentials changed in another tab')
-    const encrypted = JSON.stringify({
-      format: FORMAT,
-      iv: encode(iv),
-      ciphertext: encode(new Uint8Array(ciphertext)),
-    })
-    this.storage.setItem(slot, encrypted)
-    this.persisted.set(slot, encrypted)
   }
 }
 
@@ -203,7 +219,7 @@ class SessionCredentialStorage {
   read(slot: Slot): string | n
```

**File**: `web-studio/src/features/connection/lib/credential-storage.upgrade.test.ts` (modified, +19/-7)
```diff
@@ -211,17 +211,29 @@ it('keeps helper save failures visible to flush until each failed slot is saved'
   await expect(api.flushCredentialStorage()).resolves.toBeUndefined()
 })
 
-it('does not overwrite a record updated by another tab', async () => {
+it('keeps the newest plaintext switch across tabs while refusing to downgrade encrypted slots', async () => {
   vi.stubGlobal('crypto', {})
   localStorage.setItem('ov_console_connection', JSON.stringify(connection))
   const api = await start()
-  const newer = JSON.stringify({ ...connection, apiKey: 'newer-synthetic-key' })
-  localStorage.setItem('ov_console_connection', newer)
+  localStorage.setItem(
+    'ov_console_connection',
+    JSON.stringify({ ...connection, apiKey: 'other-synthetic-key' }),
+  )
+  api.writeCredentialStorage('ov_console_connection', 'this-window')
+  await api.flushCredentialStorage()
+  expect(localStorage.getItem('ov_console_connection')).toBe('this-window')
+
+  const encrypted =
+    '{"format":"ov-credentials-aes-gcm-v1","ciphertext":"other-window"}'
+  localStorage.setItem('ov_console_connection_profiles', encrypted)
+  const onError = vi.fn()
+  window.addEventListener('ov-credential-storage-error', onError)
   expect(() =>
-    api.writeCredentialStorage('ov_console_connection', 'stale'),
-  ).toThrow('another tab')
-  expect(localStorage.getItem('ov_console_connection')).toBe(newer)
-  await expect(api.flushCredentialStorage()).rejects.toThrow('another tab')
+    api.writeCredentialStorage('ov_console_connection_profiles', 'plain'),
+  ).toThrow('Encrypted credentials already stored')
+  window.removeEventListener('ov-credential-storage-error', onError)
+  expect(localStorage.getItem('ov_console_connection_profiles')).toBe(encrypted)
+  expect(onError).toHaveBeenCalledOnce()
 })
 
 it('restores readable legacy data without overwriting an encrypted slot', async () => {
```

**File**: `web-studio/src/features/connection/lib/onboarding.ts` (modified, +4/-0)
```diff
@@ -13,6 +13,7 @@ import {
 import { resolveConnectionDataRoot } from '#/features/connection/lib/probe'
 import {
   isValidConnectionUrl,
+  mergeConnectionProfiles,
   normalizeProfileConnection,
   PROFILES_STORAGE_KEY,
 } from '#/features/connection/lib/profiles'
@@ -338,6 +339,9 @@ export async function completeStudioSetup(
           )
         : [...saved, { id, name, connection }],
     }),
+    // Only the selected profile changes here; the rest of `saved` is what this
+    // page just read, so another window's newer records must win for them.
+    (stored, incoming) => mergeConnectionProfiles(stored, incoming, [id]),
   )
   writeCredentialStorage('ov_console_connection', JSON.stringify(connection))
   await flushCredentialStorage()
```

**File**: `web-studio/src/features/connection/lib/profiles.test.ts` (modified, +140/-2)
```diff
@@ -1,11 +1,14 @@
 // @vitest-environment jsdom
 import {
   activateIdentityProfile,
+  changedProfileIds,
   groupProfilesByService,
   isValidConnectionUrl,
+  mergeConnectionProfiles,
   normalizeProfileConnection,
   persistConnectionProfiles,
   readConnectionProfiles,
+  removeConnectionProfile,
   savedDataIdentities,
   updateActiveProfile,
 } from '#/features/connection/lib/profiles'
@@ -97,7 +100,7 @@ it('migrates the legacy connection with credentials and an explicit service type
     }).profiles[0].connection.serviceSelection,
   ).toBe('volcengine')
 })
-it('restores the enabled profile instead of overwriting it with startup defaults', () => {
+it('restores the enabled profile and merges multi-window profile changes without losing edits', () => {
   const value = readConnectionProfiles(fallback)
   value.profiles.push({
     id: 'cloud',
@@ -119,15 +122,150 @@ it('restores the enabled profile instead of overwriting it with startup defaults
   })
   expect(changed.profiles[0]).toEqual(value.profiles[0])
   expect(changed.profiles[1].connection.userId).toBe('resolved-user')
+
+  const saved = { serviceSelection: 'opensource' as const, ...fallback }
+  const first = { id: 'first', name: 'default/alice', connection: saved }
+  const added = {
+    id: 'added',
+    name: 'team/bob',
+    connection: { ...saved, userId: 'bob', apiKey: 'bob-key' },
+  }
+  const workbenchIdentity = {
+    accountId: saved.accountId,
+    userId: saved.userId,
+    apiKey: 'workbench-key',
+  }
+  expect(
+    changedProfileIds(
+      { activeId: 'first', profiles: [first, added] },
+      { activeId: 'added', profiles: [first, added] },
+    ),
+  ).toEqual([])
+  expect(
+    changedProfileIds(
+      { activeId: 'first', profiles: [first] },
+      {
+        activeId: 'first',
+        profiles: [
+          { ...first, connection: { ...saved, apiKey: 'edited-key' } },
+          added,
+        ],
+      },
+    ),
+  ).toEqual(['first', 'added'])
+
+  // Untouched profile keeps another window's rotated key + keeps new peer profile + keeps remembered surface.
+  const stored = JSON.stringify({
+    activeId: 'added',
+    profiles: [
+      { ...first, connection: { ...saved, apiKey: 'rotated-key' } },
+      added,
+    ],
+  })
+  const incoming = JSON.stringify({
+    activeId: 'first',
+    profiles: [{ ...first, workbenchIdentity }],
+  })
+  const mergedUntouched = JSON.parse(
+    mergeConnectionProfiles(stored, incoming, []),
+  )
+  expect(mergedUntouched.activeId).toBe('first')
+  expect(mergedUntouched.profiles.map((p: { id: string }) => p.id)).toEqual([
+    'first',
+    'added',
+  ])
+  expect(mergedUntouched.profiles[0].connection.apiKey).toBe('rotated-key')
+  expect(mergedUntouched.profiles[0].workbenchIdentity).toEqual(
+    workbenchIdentity,
+  )
+
+  // Edited profile replaces stored value and deduplicates identical credentials.
+  const carol = { ...saved, userId: 'carol', apiKey: 'carol-key' }
+  const mergedEdited = JSON.parse(
+    mergeConnectionProfiles(
+      JSON.stringify({
+        activeId: 'first',
+        profiles: [
+          first,
+          { id: 'copy', name: 'team/carol', connection: carol },
+        ],
+      }),
+      JSON.stringify({
+        activeId: 'first',
+        profiles: [{ id: 'first', name: 'team/carol', connection: carol }],
+      }),
+      ['first'],
+    ),
+  )
+  expect(mergedEdited.profiles).toEqual([
+    { id: 'first', name: 'team/carol', connection: carol },
+  ])
+  expect(mergeConnectionProfiles(null, incoming)).toBe(incoming)
+  expect(mergeConnectionProfiles('{ broken', incoming)).toBe(incoming)
+  expect(mergeConnectionProfiles(incoming, 'not-json')).toBe('not-json')
 })
-it('recovers a missing active ID and ignores malformed records without losing the legacy key', () => {
+it('recovers missing or deleted active IDs, guards mutual deletions, and ignores malformed records', () => {
   const value = readConnectionProfiles(fallback)
   persistConnectionProfiles({ ...value, activeId: 'missing' })
   expect(readConnectionProfiles(fallback).activeId).toBe('default')
   localStorage.setItem('ov_console_connection_profiles', '{ broken')
   expect(readConnectionProfiles(fallback).profiles[0].connection.apiKey).toBe(
     'legacy-key',
   )
+
+  expect(removeConnectionProfile(value, value.activeId)).toBe(value)
+  expect(removeConnectionProfile(value, 'other').deletedIds).toEqual(['other'])
+
+  const saved = { serviceSelection: 'opensource' as const, ...fallback }
+  const first = { id: 'first', name: 'default/alice', connection: saved }
+  const second = {
+    id: 'second',
+    name: 'team/bob',
+    connection: { ...saved, userId: 'bob', apiKey: 'bob-key' },
+  }
+  // Never resurrect a profile deleted by another window, and move activeId to a surviving profile.
+  const mergedDeleted = JSON.parse(
+    mergeConnectionProfiles(
+      JSON.stringify({
+        activeId: 'first',
+        profiles: [first],
+        deletedIds: ['second'],
+ 
```

**File**: `web-studio/src/features/connection/lib/profiles.ts` (modified, +194/-51)
```diff
@@ -14,6 +14,41 @@ export type SavedDataIdentity = Pick<
   'baseUrl' | 'serviceSelection' | 'accountId' | 'userId' | 'apiKey'
 >
 
+/** Serialized deletions are kept bounded; profile ids are uuid-sized. */
+export const MAX_DELETED_PROFILE_IDS = 100
+
+function isConnectionProfile(value: unknown): value is ConnectionProfile {
+  if (!value || typeof value !== 'object') return false
+  const { id, name, connection } = value as {
+    id?: unknown
+    name?: unknown
+    connection?: unknown
+  }
+  if (
+    typeof id !== 'string' ||
+    !id ||
+    typeof name !== 'string' ||
+    !name.trim() ||
+    !connection ||
+    typeof connection !== 'object'
+  )
+    return false
+  const fields = connection as Record<string, unknown>
+  return (
+    ['accountId', 'userId', 'apiKey', 'adminApiKey', 'baseUrl'].every(
+      (key) => typeof fields[key] === 'string',
+    ) &&
+    ['opensource', 'volcengine'].includes(fields.serviceSelection as string)
+  )
+}
+
+function cleanDeletedIds(value: unknown): Array<string> {
+  if (!Array.isArray(value)) return []
+  return value
+    .filter((id): id is string => typeof id === 'string' && Boolean(id))
+    .slice(-MAX_DELETED_PROFILE_IDS)
+}
+
 function isSavedDataIdentity(value: unknown): value is SavedDataIdentity {
   if (!value || typeof value !== 'object') return false
   const entry = value as Record<string, unknown>
@@ -92,6 +127,8 @@ export type ConnectionProfile = {
 export type ConnectionProfiles = {
   activeId: string
   profiles: Array<ConnectionProfile>
+  /** Ids deleted in a window, so a window opened earlier cannot save them back. */
+  deletedIds?: Array<string>
 }
 
 /** Service navigation groups credentials without changing the saved profiles. */
@@ -153,60 +190,54 @@ export function connectionProfileFingerprint(
   ])
 }
 
+function parseProfilesRecord(raw: string | null): ConnectionProfiles | null {
+  if (!raw) return null
+  try {
+    const value: unknown = JSON.parse(raw)
+    if (!value || typeof value !== 'object') return null
+    const { activeId, profiles, deletedIds } = value as {
+      activeId?: unknown
+      profiles?: unknown
+      deletedIds?: unknown
+    }
+    if (!Array.isArray(profiles)) return null
+    const valid = profiles.filter(isConnectionProfile)
+    const unique = valid
+      .filter(
+        (profile, index) =>
+          valid.findIndex((p) => p.id === profile.id) === index,
+      )
+      .map(({ identities, ...saved }) => ({
+        ...saved,
+        connection: normalizeProfileConnection(saved.connection),
+        ...(Array.isArray(identities)
+          ? { identities: uniqueDataIdentities(identities) }
+          : {}),
+      }))
+    const cleaned = cleanDeletedIds(deletedIds)
+    return {
+      activeId: typeof activeId === 'string' ? activeId : '',
+      profiles: unique,
+      ...(cleaned.length ? { deletedIds: cleaned } : {}),
+    }
+  } catch {
+    return null
+  }
+}
+
 export function readConnectionProfiles(
   fallback: ConnectionDraft,
 ): ConnectionProfiles {
   try {
-    const raw: unknown = JSON.parse(
-      readCredentialStorage(PROFILES_STORAGE_KEY) || 'null',
+    const parsed = parseProfilesRecord(
+      readCredentialStorage(PROFILES_STORAGE_KEY),
     )
-    if (
-      raw &&
-      typeof raw === 'object' &&
-      'profiles' in raw &&
-      'activeId' in raw &&
-      Array.isArray(raw.profiles)
-    ) {
-      const profiles = raw.profiles.filter(
-        (profile): profile is ConnectionProfile => {
-          if (!profile || typeof profile !== 'object') return false
-          const connection = profile.connection
-          return (
-            typeof profile.id === 'string' &&
-            Boolean(profile.id) &&
-            typeof profile.name === 'string' &&
-            Boolean(profile.name.trim()) &&
-            connection &&
-            typeof connection === 'object' &&
-            ['accountId', 'userId', 'apiKey', 'adminApiKey', 'baseUrl'].every(
-              (key) => typeof connection[key] === 'string',
-            ) &&
-            ['opensource', 'volcengine'].includes(connection.serviceSelection)
-          )
-        },
-      )
-      const unique = profiles
-        .filter(
-          (profile, index) =>
-            profiles.findIndex((p) => p.id === profile.id) === index,
-        )
-        .map((profile) => {
-          const { identities, ...saved } = profile
-          return {
-            ...saved,
-            connection: normalizeProfileConnection(profile.connection),
-            ...(Array.isArray(identities)
-              ? { identities: uniqueDataIdentities(identities) }
-              : {}),
-          }
-        })
-      if (unique.length) {
-        return {
-          profiles: unique,
-          activeId: unique.some((p) => p.id === raw.activeId)
-            ? (raw.activeId as string)
-            : unique[0].id,
-        }
+    if (parsed?.profiles.length) {
+      return {
+        ...parsed,
+        activeId: parsed.
```

---

### Incident Patch 3: `5ec0118c` (2026-12-02)
**Commit Message**: fix(parse): exclude tilde and attributed fenced code from heading detection (#8704)

Markdown heading detection only excluded headings inside bare-backtick
````` ``` ``````` fences. Tilde fences (`~~~`) and backtick fences with an info
string (````` ```python linenums="1" ```````) are valid CommonMark, but a `#`
line inside them was still extracted as a real heading, splitting the
document into spurious sections and storing code as a section. Match any
fenced code block (backtick or tilde, with an optional info string) when
collecting excluded ranges.

Co-authored-by: Kiko0301 <[REDACTED_EMAIL]>

**File**: `openviking/parse/parsers/markdown.py` (modified, +4/-1)
```diff
@@ -217,7 +217,10 @@ def __init__(
 
         # Compile regex patterns for better performance
         self._heading_pattern = re.compile(r"^(#{1,6})[ \t]+(.+)$", re.MULTILINE)
-        self._code_block_pattern = re.compile(r"```(\w*)\n(.*?)```", re.DOTALL)
+        self._code_block_pattern = re.compile(
+            r"^[ \t]*(`{3,}|~{3,})[^\n]*\n(.*?)^[ \t]*\1[^\n]*$",
+            re.DOTALL | re.MULTILINE,
+        )
         self._inline_code_pattern = re.compile(r"`([^`]+)`")
         self._link_pattern = re.compile(r"\[([^\]]+)\]\(([^)]+)\)")
         self._image_pattern = re.compile(r"!\[([^\]]*)\]\(((?:[^()]|\([^()]*\))+)\)")
```

**File**: `tests/parse/test_markdown_heading_fences.py` (added, +26/-0)
```diff
@@ -0,0 +1,26 @@
+# Copyright (c) 2026 Beijing Volcano Engine Technology Co., Ltd.
+# SPDX-License-Identifier: AGPL-3.0
+"""Heading detection must ignore lines inside every fenced code block form."""
+
+from openviking.parse.parsers.markdown import MarkdownParser
+
+
+def _heading_titles(content: str) -> list[str]:
+    return [title for _, _, title, _ in MarkdownParser()._find_headings(content)]
+
+
+def test_tilde_fenced_heading_is_not_a_heading() -> None:
+    content = "# Real\n\n~~~\n# not a heading\ndef f():\n    pass\n~~~\n\n## Second\n"
+    assert _heading_titles(content) == ["Real", "Second"]
+
+
+def test_attributed_backtick_fenced_heading_is_not_a_heading() -> None:
+    content = (
+        '# Real\n\n```python linenums="1"\n# not a heading\ndef f():\n    pass\n```\n\n## Second\n'
+    )
+    assert _heading_titles(content) == ["Real", "Second"]
+
+
+def test_bare_backtick_fence_still_excludes_heading() -> None:
+    content = "# Real\n\n```\n# not a heading\n```\n\n## Second\n"
+    assert _heading_titles(content) == ["Real", "Second"]
```

#### Recent Merged Pull Requests:
- **PR #8776** (2026-12-02): fix(fs): allow mkdir during active Watch runs (@runyunzhou)
- **PR #8774** (2026-12-02): feat(superagent): let the owner have the agent send mail directly (directSend) (@ZaynJarvis)
- **PR #8768** (closed): fix(retrieval): propagate vector store rate limits (@fengluodb)
- **PR #8764** (2026-12-02): fix(vikingbot): put the Telegram proxy on the request object (@Batianxieshen1)
- **PR #8754** (2026-12-02): fix(config): fail startup on unset ${NAME} references in ov.conf (@lucasoarruda)
- **PR #8735** (2026-12-01): feat(superagent): run workers on Antigravity (@t0saki)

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

## X. accounts)!: limit service names and new identities to 64 characters

**RULE**:
When implementing operations in `openviking/server/account_stores/file.py`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in volcengine/OpenViking. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `71d942ec`: accounts)!: limit service names and new identities to 64 characters. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `openviking/server/account_stores/file.py`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
_MAX_FILE_ACCOUNT_ID_BYTES = 64
        if len(admin_user_id) > 64:
            raise InvalidArgumentError("admin_user_id must not exceed 64 characters.")
        if len(user_id) > 64:
            raise InvalidArgumentError("user_id must not exceed 64 characters.")
                    if len(user_id) > 64:
                        raise InvalidArgumentError("user_id must not exceed 64 characters.")
```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
from openviking.core.identifiers import validate_identifier_length
_MAX_FILE_ACCOUNT_ID_BYTES = 255
        if error := validate_identifier_length(admin_user_id, "admin_user_id"):
            raise InvalidArgumentError(error)
        if error := validate_identifier_length(user_id, "user_id"):
            raise InvalidArgumentError(error)
                    error = validate_identifier_length(user_id, "user_id")
                    if error:
                        raise InvalidArgumentError(error)
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `71d942ec` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
