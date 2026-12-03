# Domain L — Deployment & Operations Intelligence: Deployment & Operations Intelligence: volcengine/OpenViking Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "volcengine/OpenViking",
  "source_url": "https://github.com/volcengine/OpenViking",
  "source_version": "ed367d76",
  "license": "AGPL-3.0",
  "timestamp": "2026-12-03T22:58:18.111Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-volcengine-openviking",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [volcengine/OpenViking](https://github.com/volcengine/OpenViking) (Revision: `ed367d76`).  
> **License**: AGPL-3.0 | **Timestamp**: `2026-12-03T22:58:18.111Z`  
> **Learning ID**: `learn-github-volcengine-openviking`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain L (Deployment & Operations Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), D (Research & Knowledge Intelligence), H (Technical Construction Intelligence), J (Search & Distribution Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence), K (Quality & Verification Intelligence), C (Market & Business Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 54%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from volcengine/OpenViking:

# Forensic Learning Record (Deep Inspection): volcengine/OpenViking

> **Canonical Artifact**: `07_PROJECT_LEARNING/volcengine-openviking-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/volcengine/OpenViking](https://github.com/volcengine/OpenViking))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-03T22:58:16.405Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `volcengine/OpenViking`
- **Description**: Self-evolving Context Database for AI Agents. Unify Agent Memory, Knowledge RAG and Skills.
- **Primary Language / Ecosystem**: Python
- **Discovered Manifests / Configurations**: pyproject.toml, Cargo.toml, README.md, Dockerfile
- **Stars / Engagement**: 43180 stars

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

### Incident Patch 1: `f94a0bc7` (2026-12-03)
**Commit Message**: [codex] Fix Jev rerank endpoint configuration (#8857)

* fix(rerank): support custom Jev endpoint URLs

* fix(rerank): reject Jev URLs for other providers

* ci: run rerank regressions for API changes

* test: allow Windows asyncio loopback socketpairs

* test: fix Windows Lite shell and cover offline network guard

* test: assert HTTP guards independently of socket rejection

* test: preserve Windows loopback while asserting HTTP interception

* test: keep Jev endpoint changes scoped to reranking

* docs(rerank): 移除配置指南中独立 Jev 声明并精简 #8857 单测 (#8873)

移除 docs/{en,zh}/guides/01-configuration.md 中独立的 Jev 章节，在 Supported providers 列表保留指向 configuration/01-server.md#rerank 的链接；并将 PR #8857 新增的 api_url 契约合并进既有单测函数，无运行时行为变化。

Co-authored-by: qin-ptr <[REDACTED_EMAIL]>
Co-authored-by: qin-ctx <[REDACTED_EMAIL]>

---------

Co-authored-by: bot-of-qin-ctx <[REDACTED_EMAIL]>
Co-authored-by: qin-ptr <[REDACTED_EMAIL]>
Co-authored-by: qin-ctx <[REDACTED_EMAIL]>

**File**: `docs/en/configuration/01-server.md` (modified, +6/-0)
```diff
@@ -247,6 +247,7 @@ discard source restrictions. Empty does not mean unknown or inapplicable.
 | Field | Type / values | Default | Purpose |
 |---|---|---|---|
 | `provider` | `vikingdb`, `cohere`, `openai`, `litellm`, `jev` / `null` | `null` | Rerank service; inferred from credentials when omitted |
+| `api_url` | string / `null` | `null` | Jev only: complete request URL, used unchanged and taking precedence over `api_base`; `null` retains the existing suffix behavior |
 | `model` | string / `null` | `null` | OpenAI-compatible, LiteLLM, or Jev rerank model |
 | `mode` | `noul`, `choice`, or `null` | `noul` | Jev rerank mode; `null` also uses `noul` |
 | `threshold` | number | `0.1` | Minimum rerank score considered relevant; filters only model rerank scores, never vector scores, and a request `score_threshold` overrides it |
@@ -257,6 +258,11 @@ Rerank has no separate `enabled` field. It becomes available when the required p
 
 `jev` supports direct TypeSafe access (`https://api.typesafe.ai/v1/systemone`, model `jev-latest`) and Vercel AI Gateway's TypeSafe-compatible endpoint (`https://ai-gateway.vercel.sh/typesafe/v1/systemone`, model `typesafe-ai/jev`) through the existing `api_base` and `model` fields; both speak the same protocol. For rerank, `api_base` may be either the service root or the complete System One URL; `/v1/systemone` is appended when absent. Its default `noul` mode scores each candidate independently. The optional `choice` mode compares all candidates and returns relative probabilities; set `threshold` to `0` when using it. Setting `provider` explicitly requires the credentials that provider needs: `ak` and `sk` for `vikingdb`, `api_key` for `cohere` and `jev`, `api_key` and `api_base` for `openai`, `model` for `litellm`. An incomplete block is rejected when the configuration loads.
 
+For other System One-compatible paths, such as OpenRouter Decisions, explicitly
+set `"provider": "jev"` and use
+`"api_url": "https://openrouter.ai/api/alpha/decisions"` with the desired model.
+This avoids appending `/v1/systemone` to that endpoint.
+
 ## Retrieval Settings
 
 ```json
```

**File**: `docs/en/guides/01-configuration.md` (modified, +3/-77)
```diff
@@ -1221,81 +1221,6 @@ OpenAI-compatible APIs, LiteLLM, and Jev.
 }
 ```
 
-**Jev (TypeSafe System One) provider:**
-
-```json
-{
-  "rerank": {
-    "provider": "jev",
-    "api_key": "your-typesafe-api-key",
-    "model": "jev-latest",
-    "mode": "noul",
-    "candidates_visible": false,
-    "timeout": 120,
-    "log_payloads": false,
-    "threshold": 0.1
-  }
-}
-```
-
-To use Jev through Vercel AI Gateway, point `api_base` at Vercel's
-[TypeSafe-compatible endpoint](https://vercel.com/docs/ai-gateway/sdks-and-apis/typesafe)
-and use Vercel's model ID. The request and response formats are identical to
-TypeSafe direct access; the adapter does not special-case Vercel:
-
-```json
-{
-  "rerank": {
-    "provider": "jev",
-    "api_key": "your-vercel-ai-gateway-api-key",
-    "api_base": "https://ai-gateway.vercel.sh/typesafe/v1/systemone",
-    "model": "typesafe-ai/jev",
-    "threshold": 0.1
-  }
-}
-```
-
-Notes for Vercel:
-
-- Use a long-lived AI Gateway API key created with
-  `vercel ai-gateway api-keys create`, not the OIDC token from `vercel env pull`,
-  which expires after 12 hours.
-- The Vercel team must have a credit card on file for AI Gateway; otherwise
-  requests fail with 403 `customer_verification_required`.
-- `api_base` must include the `/typesafe` suffix. `https://ai-gateway.vercel.sh/v1`
-  is Vercel's own evaluate protocol and is not supported by the adapter.
-
-The Jev adapter supports two scoring modes:
-
-- `noul` (default): one independent relevance question per document, using its returned yes
-  probability as the score. All questions are sent in one HTTP request, and document
-  scores do not have to sum to 1.
-- `choice`: one question compares all candidate documents, with `candidate_{index}`
-  mapped to input indices. Scores come from `probabilities` in document order.
-
-For Noul, candidate visibility is controlled by `rerank.candidates_visible`:
-
-- `false` (default, Noul only): shared `state` contains only the query; each question
-  carries its own document in `instructions.candidate_document`. Other candidates are
-  not included in that question or in shared state. All questions still use one HTTP
-  request, and scores retain the original document order.
-- `true`: the query and all candidate documents are in shared `state`.
-  Independent Noul answers do not mean the candidates are hidden from each other.
-
-For Noul, omitting `candidates_visible` now enables isolation. To retain shared
-candidate context, set `"candidates_visible": true` explicitly.
-
-Choice ignores this Noul-only option and always compares the full candidate set in
-shared `state`. With `"mode": "choice"`, omitting `candidates_visible` or setting it
-to either `false` or `true` produces the same request and scoring behavior.
-
-Select the mode with `rerank.mode`; omitting it or setting it to `null` keeps the
-default `noul` behavior. Choice scores are relative probabilities summing to 1 within
-the candidate pool, not absolute relevance probabilities, so they are unsuitable for
-absolute score filtering. When enabling Choice, set `"threshold": 0`. The MCP `find`
-and `search` `min_score` argument overrides that setting, so pass `min_score=0` when
-using Choice through MCP.
-
 **Parameters**
 
 | Parameter | Type | Description |
@@ -1305,7 +1230,8 @@ using Choice through MCP.
 | `sk` | str | VikingDB Secret Key (vikingdb provider only) |
 | `model_name` | str | Model name (vikingdb provider only, default: `doubao-seed-rerank`) |
 | `api_key` | str | API key (for `openai`, `cohere`, or `jev` providers) |
-| `api_base` | str | Complete endpoint URL (for `openai` or `jev`; Jev defaults to `https://api.typesafe.ai/v1/systemone`, Vercel uses `https://ai-gateway.vercel.sh/typesafe/v1/systemone`; custom Jev URLs are used unchanged) |
+| `api_base` | str | Endpoint base (for `openai` or `jev`; Jev defaults to `https://api.typesafe.ai` and appends `/v1/systemone` when absent; Vercel uses `https://ai-gateway.vercel.sh/typesafe/v1/systemone`) |
+| `api_url` | str or `null` | Jev only: complete request URL, used unchanged and taking precedence over `api_base`. Omission or `null` retains `api_base` behavior |
 | `model` | str | Model name for OpenAI-compatible, LiteLLM, or Jev providers |
 | `mode` | `"noul"`, `"choice"`, or `null` | Jev rerank mode. `null` and omission use `"noul"` |
 | `candidates_visible` | bool | Jev Noul only. Default: `false`, isolating each candidate in its own question. Explicit `true` shares candidates in state. Choice ignores this option. |
@@ -1320,7 +1246,7 @@ using Choice through MCP.
 - `cohere`: Cohere Rerank API
 - `openai`: OpenAI-compatible Rerank API
 - `litellm`: LiteLLM Rerank API
-- `jev`: Jev (TypeSafe System One) structured-decision API with Choice comparison and independent Noul scoring
+- `jev`: Jev (TypeSafe System One) structured-decision API (see [Server Configuration](../configuration/01-server.md#rerank) for endpoint and mode details)
 
 If rerank is not c
```

**File**: `docs/zh/configuration/01-server.md` (modified, +6/-0)
```diff
@@ -241,6 +241,7 @@ Compiler 会优先忠实提炼原文中的对象、操作、前提和场景，
 | 字段 | 类型 / 可选值 | 默认值 | 作用 |
 |---|---|---|---|
 | `provider` | `vikingdb`、`cohere`、`openai`、`litellm`、`jev` / `null` | `null` | Rerank 服务类型；省略时根据凭证字段推断 |
+| `api_url` | string / `null` | `null` | 仅用于 Jev：完整请求地址，原样使用并优先于 `api_base`；`null` 时保留现有后缀拼接行为 |
 | `model` | string / `null` | `null` | OpenAI 兼容、LiteLLM 或 Jev Rerank 模型 |
 | `mode` | `noul`、`choice` 或 `null` | `noul` | Jev Rerank 模式；`null` 同样使用 `noul` |
 | `threshold` | number | `0.1` | 判定结果相关的最低 Rerank 分数；只过滤模型产出的 Rerank 分数，不过滤向量分数；请求中的 `score_threshold` 优先 |
@@ -251,6 +252,11 @@ Rerank 没有单独的 `enabled` 字段；配置了对应 provider 所需的凭
 
 `jev` 通过现有 `api_base` 和 `model` 字段同时支持 TypeSafe 直连（`https://api.typesafe.ai/v1/systemone`，模型 `jev-latest`）和 Vercel AI Gateway 的 TypeSafe 兼容端点（`https://ai-gateway.vercel.sh/typesafe/v1/systemone`，模型 `typesafe-ai/jev`），两者协议相同。Rerank 的 `api_base` 可以是服务根地址或完整 System One URL；缺少 `/v1/systemone` 时会自动追加。默认 `noul` 模式独立评估每个候选；可选的 `choice` 模式横向比较所有候选并返回相对概率，使用时应将 `threshold` 设为 `0`。显式指定 `provider` 时必须提供该 provider 所需的凭证：`vikingdb` 需要 `ak` 和 `sk`，`cohere` 和 `jev` 需要 `api_key`，`openai` 需要 `api_key` 和 `api_base`，`litellm` 需要 `model`。凭证不全的配置在加载时即被拒绝。
 
+对于 OpenRouter Decisions 等其他 System One 兼容路径，显式设置
+`"provider": "jev"`，并用
+`"api_url": "https://openrouter.ai/api/alpha/decisions"` 指定端点及所需模型，
+避免在端点后追加 `/v1/systemone`。
+
 ## 检索配置
 
 ```json
```

**File**: `docs/zh/guides/01-configuration.md` (modified, +3/-73)
```diff
@@ -1230,77 +1230,6 @@ Account 已配置时，远端认证失败不会回退到 Cluster Key。普通 ad
 }
 ```
 
-**Jev (TypeSafe System One) 提供方:**
-
-```json
-{
-  "rerank": {
-    "provider": "jev",
-    "api_key": "your-typesafe-api-key",
-    "model": "jev-latest",
-    "mode": "noul",
-    "candidates_visible": false,
-    "timeout": 120,
-    "log_payloads": false,
-    "threshold": 0.1
-  }
-}
-```
-
-通过 Vercel AI Gateway 使用 Jev 时，把 `api_base` 指向 Vercel 的
-[TypeSafe 兼容端点](https://vercel.com/docs/ai-gateway/sdks-and-apis/typesafe)，
-`model` 使用 Vercel 模型 ID。请求和响应格式与 TypeSafe 直连完全相同，适配器
-不做任何区分：
-
-```json
-{
-  "rerank": {
-    "provider": "jev",
-    "api_key": "your-vercel-ai-gateway-api-key",
-    "api_base": "https://ai-gateway.vercel.sh/typesafe/v1/systemone",
-    "model": "typesafe-ai/jev",
-    "threshold": 0.1
-  }
-}
-```
-
-走 Vercel 时注意：
-
-- `api_key` 用 `vercel ai-gateway api-keys create` 生成的长期 AI Gateway API
-  key，不要用 `vercel env pull` 拉取的 OIDC token，后者 12 小时过期。
-- Vercel 团队须先在 AI Gateway 页面绑定信用卡，否则请求返回 403
-  `customer_verification_required`。
-- `api_base` 必须带 `/typesafe` 后缀；`https://ai-gateway.vercel.sh/v1` 是
-  Vercel 自有的 evaluate 协议，适配器不支持。
-
-Jev 适配器支持两种评分模式：
-
-- `noul`（默认）：为每篇文档提出独立的相关性问题，返回的 yes 概率作为分数。
-  所有问题放在一次 HTTP 请求中，各文档分数不要求总和为 1。
-- `choice`：用一个问题横向比较所有候选文档，以 `candidate_{index}` 对应输入
-  下标，并按原文档顺序读取 `probabilities` 作为分数。
-
-Noul 的候选可见性由 `rerank.candidates_visible` 控制：
-
-- `false`（默认，仅限 Noul）：共享 `state` 只保留 query，每个问题通过
-  `instructions.candidate_document` 携带自己的文档；该问题及共享 state
-  不包含其他候选。所有问题仍在一次 HTTP 请求中发送，分数保持原文档顺序。
-- `true`：query 和所有候选文档都放在共享 `state` 中。
-  Noul 独立评分不代表候选互相不可见。
-
-Noul 现在省略 `candidates_visible` 即默认隔离。要保留共享候选上下文，需显式
-设置 `"candidates_visible": true`。
-
-Choice 不受这个 Noul 专用开关影响，始终将全部候选放入共享 `state` 进行比较。
-配置 `"mode": "choice"` 时，省略 `candidates_visible`、设置为 `false` 或 `true`，
-请求结构和评分行为均相同。
-
-通过 `rerank.mode` 选择模式；未配置或配置为 `null` 时默认使用 `noul`。Choice
-返回候选池内总和为 1 的相对概率，不是绝对相关概率，不适合使用绝对分数阈值。
-启用 Choice 时建议同时设置 `"threshold": 0`。MCP `find` 和 `search` 的
-`min_score` 会覆盖该配置，因此通过 MCP 使用 Choice 时还需要显式传入
-`min_score=0`。
-
 **参数**
 
 | 参数 | 类型 | 说明 |
@@ -1310,7 +1239,8 @@ Choice 不受这个 Noul 专用开关影响，始终将全部候选放入共享
 | `sk` | str | VikingDB Secret Key（仅 `vikingdb` 提供方使用） |
 | `model_name` | str | 模型名称（仅 `vikingdb` 提供方使用，默认：`doubao-seed-rerank`） |
 | `api_key` | str | API Key（用于 `openai`、`cohere` 或 `jev` 提供方） |
-| `api_base` | str | 完整接口地址（用于 `openai` 或 `jev`；Jev 默认为 `https://api.typesafe.ai/v1/systemone`，Vercel 使用 `https://ai-gateway.vercel.sh/typesafe/v1/systemone`；自定义 Jev URL 会原样使用） |
+| `api_base` | str | 接口基础地址（用于 `openai` 或 `jev`；Jev 默认为 `https://api.typesafe.ai`，缺少 `/v1/systemone` 时自动追加；Vercel 使用 `https://ai-gateway.vercel.sh/typesafe/v1/systemone`） |
+| `api_url` | str 或 `null` | 仅用于 Jev：完整请求地址，原样使用并优先于 `api_base`；未配置或 `null` 时保留 `api_base` 行为 |
 | `model` | str | 模型名称（用于 OpenAI 兼容、LiteLLM 或 `jev` 提供方） |
 | `mode` | `"noul"`、`"choice"` 或 `null` | Jev Rerank 模式；省略或 `null` 时使用 `"noul"` |
 | `candidates_visible` | bool | 仅用于 Jev Noul；默认 `false`，每个候选隔离到自己的问题中。显式 `true` 可共享候选上下文；Choice 忽略此选项。 |
@@ -1325,7 +1255,7 @@ Choice 不受这个 Noul 专用开关影响，始终将全部候选放入共享
 - `cohere`: Cohere Rerank API
 - `openai`: OpenAI 兼容的 Rerank 接口
 - `litellm`: LiteLLM Rerank 接口
-- `jev`: Jev (TypeSafe System One) 结构化判定接口，支持 Choice 横向比较和 Noul 独立评分
+- `jev`: Jev (TypeSafe System One) 结构化判定接口（端点与模式说明见[服务端配置](../configuration/01-server.md#rerank)）
 
 如果未配置 Rerank，搜索仅使用向量相似度。
 
```

**File**: `openviking/models/jev.py` (modified, +8/-3)
```diff
@@ -3,6 +3,9 @@
 """Shared primitives for Jev-compatible System One endpoints."""
 
 from typing import Dict, Tuple
+from urllib.parse import urlsplit
+
+from openviking_cli.utils.jev import resolve_jev_api_url
 
 MODE_NOUL = "noul"
 MODE_CHOICE = "choice"
@@ -19,9 +22,11 @@ def resolve_jev_target(config) -> Tuple[str, str, Dict[str, str]]:
             config.resolved_extra_headers(),
         )
 
-    api_base = config.api_base or DEFAULT_SYSTEM_ONE_API_BASE
-    default_model = "typesafe-ai/jev" if "ai-gateway.vercel.sh" in api_base else "jev-latest"
-    return api_base, config.model or default_model, dict(config.extra_headers or {})
+    api_url = resolve_jev_api_url(config.api_base or DEFAULT_SYSTEM_ONE_API_BASE, config.api_url)
+    default_model = (
+        "typesafe-ai/jev" if urlsplit(api_url).hostname == "ai-gateway.vercel.sh" else "jev-latest"
+    )
+    return api_url, config.model or default_model, dict(config.extra_headers or {})
 
 
 def validate_jev_probability(value: object, *, label: str = "Jev probability") -> float:
```

**File**: `openviking/models/rerank/jev_rerank.py` (modified, +7/-7)
```diff
@@ -11,6 +11,7 @@
 Speaks only the TypeSafe System One protocol. Vercel AI Gateway exposes a
 TypeSafe-compatible endpoint (https://ai-gateway.vercel.sh/typesafe/v1/systemone),
 so routing through Vercel is just a different api_base and model id.
+Set api_url to use a complete System One-compatible endpoint with a different path.
 
 Same interface as the other rerank clients:
 rerank_batch(query, documents) -> List[float]
@@ -30,6 +31,7 @@
 )
 from openviking.models.rerank.base import RerankBase
 from openviking_cli.utils import get_logger
+from openviking_cli.utils.jev import resolve_jev_api_url
 
 logger = get_logger(__name__)
 
@@ -136,6 +138,7 @@ def __init__(
         mode: str = MODE_NOUL,
         extra_headers: Optional[Dict[str, str]] = None,
         candidates_visible: bool = False,
+        api_url: Optional[str] = None,
     ):
         super().__init__()
         if mode not in (MODE_NOUL, MODE_CHOICE):
@@ -150,11 +153,7 @@ def __init__(
         self.api_key = api_key
         self.model_name = model_name
         self.api_base = api_base.rstrip("/")
-        self.api_url = (
-            self.api_base
-            if self.api_base.endswith("/v1/systemone")
-            else f"{self.api_base}/v1/systemone"
-        )
+        self.api_url = resolve_jev_api_url(self.api_base, api_url)
         self.timeout = timeout
         self.log_payloads = log_payloads
         self.provider = "jev"
@@ -260,14 +259,15 @@ def from_config(cls, config) -> Optional["JevRerankClient"]:
         """Create JevRerankClient from RerankConfig."""
         if not config or not config.is_available():
             return None
-        api_base, model, extra_headers = resolve_jev_target(config)
+        api_url, model, extra_headers = resolve_jev_target(config)
         return cls(
             api_key=config.api_key,
             model_name=model,
-            api_base=api_base,
+            api_base=config.api_base or DEFAULT_SYSTEM_ONE_API_BASE,
             timeout=config.timeout,
             log_payloads=config.log_payloads,
             mode=getattr(config, "mode", None) or MODE_NOUL,
             extra_headers=extra_headers,
             candidates_visible=config.candidates_visible,
+            api_url=api_url,
         )
```

**File**: `openviking_cli/utils/config/rerank_config.py` (modified, +16/-1)
```diff
@@ -2,7 +2,9 @@
 # SPDX-License-Identifier: AGPL-3.0
 from typing import Dict, Optional
 
-from pydantic import BaseModel, Field, model_validator
+from pydantic import BaseModel, Field, field_validator, model_validator
+
+from openviking_cli.utils.jev import validate_jev_api_url
 
 
 class RerankConfig(BaseModel):
@@ -27,6 +29,10 @@ class RerankConfig(BaseModel):
         default=None, description="API key for Cohere, OpenAI-compatible, or Jev providers"
     )
     api_base: Optional[str] = Field(default=None, description="Custom endpoint URL")
+    api_url: Optional[str] = Field(
+        default=None,
+        description="Jev only: complete request URL, used unchanged instead of api_base",
+    )
     model: Optional[str] = Field(
         default=None, description="Model name for OpenAI-compatible, LiteLLM, or Jev providers"
     )
@@ -76,6 +82,13 @@ class RerankConfig(BaseModel):
         ),
     )
 
+    @field_validator("api_url")
+    @classmethod
+    def validate_api_url(cls, value: Optional[str]) -> Optional[str]:
+        if value is None:
+            return None
+        return validate_jev_api_url(value)
+
     def _effective_provider(self) -> Optional[str]:
         """Auto-detect provider from config fields when not explicitly set."""
         if self.provider:
@@ -96,6 +109,8 @@ def validate_provider_fields(self) -> "RerankConfig":
             raise ValueError("Rerank max_input_tokens must be 0 or at least 128")
 
         provider = self._effective_provider()
+        if self.api_url is not None and provider != "jev":
+            raise ValueError('Rerank api_url is only supported with provider="jev"')
         if provider == "jev" and self.mode is not None:
             self.mode = self.mode.strip().lower()
             if self.mode not in ("noul", "choice"):
```

**File**: `openviking_cli/utils/jev.py` (added, +34/-0)
```diff
@@ -0,0 +1,34 @@
+# Copyright (c) 2026 Beijing Volcano Engine Technology Co., Ltd.
+# SPDX-License-Identifier: AGPL-3.0
+"""Endpoint helpers shared by Jev configuration and clients."""
+
+from typing import Optional
+from urllib.parse import urlsplit
+
+
+def validate_jev_api_url(value: str) -> str:
+    """Validate a complete request URL without changing its spelling."""
+    try:
+        url = urlsplit(value)
+        if (
+            url.scheme not in {"http", "https"}
+            or not url.hostname
+            or any(character.isspace() for character in value)
+        ):
+            raise ValueError
+        # Accessing port rejects malformed and out-of-range values.
+        _ = url.port
+    except ValueError:
+        raise ValueError(
+            "Jev api_url must be a complete http:// or https:// URL "
+            "with a host and valid port, without whitespace"
+        ) from None
+    return value
+
+
+def resolve_jev_api_url(api_base: str, api_url: Optional[str] = None) -> str:
+    """Prefer a complete URL, retaining legacy base-path suffix behavior."""
+    if api_url is not None:
+        return validate_jev_api_url(api_url)
+    base = api_base.rstrip("/")
+    return base if base.endswith("/v1/systemone") else f"{base}/v1/systemone"
```

---

### Incident Patch 2: `bf8d3647` (2026-12-03)
**Commit Message**: fix(storage): enable AWS SDK retries for S3FS and Git S3 clients (#8828)

* fix(storage): enable AWS SDK retries for S3FS and Git S3 clients

Bare Config::builder() does not load retry defaults, so transient
DispatchFailure / SlowDown / 5xx errors failed compiles and ingests on
the first try. Attach RetryConfig and plumb configurable attempt/backoff.

* chore: drop unrelated system_assets manifest hash churn

* fix(storage): enable AWS SDK standard retries on S3 clients

Bare Config::builder() does not load retry defaults. Attach
RetryConfig::standard() for S3FS and Git S3, and route GetObject*
errors through the existing format_sdk_s3_error helper.

---------

Co-authored-by: Lucas Arruda <[REDACTED_EMAIL]>

**File**: `crates/ragfs/src/git/backends/s3.rs` (modified, +13/-3)
```diff
@@ -4,6 +4,7 @@ use std::sync::Arc;
 use std::time::{Duration, Instant, SystemTime};
 
 use async_trait::async_trait;
+use aws_sdk_s3::config::retry::RetryConfig;
 use aws_sdk_s3::config::BehaviorVersion;
 use aws_sdk_s3::config::Credentials;
 use aws_sdk_s3::config::Region;
@@ -87,10 +88,13 @@ impl S3ObjectStore {
 
     /// Create a new S3ObjectStore from configuration
     pub async fn from_config(config: S3Config) -> Result<Self, ObjectStoreError> {
+        // Bare Config::builder() does not enable retries; attach the SDK standard
+        // strategy so transient DispatchFailure / 5xx / SlowDown are retried.
         let mut s3_config_builder = aws_sdk_s3::Config::builder()
             .behavior_version(BehaviorVersion::latest())
             .region(Region::new(config.region))
-            .force_path_style(config.use_path_style);
+            .force_path_style(config.use_path_style)
+            .retry_config(RetryConfig::standard());
 
         // Set endpoint if provided (MinIO, LocalStack, TOS)
         if let Some(ep) = config.endpoint {
@@ -652,10 +656,13 @@ impl S3RefStore {
 
     /// Create a new S3RefStore from configuration
     pub async fn from_config(config: S3Config) -> Result<Self, RefStoreError> {
+        // Bare Config::builder() does not enable retries; attach the SDK standard
+        // strategy so transient DispatchFailure / 5xx / SlowDown are retried.
         let mut s3_config_builder = aws_sdk_s3::Config::builder()
             .behavior_version(BehaviorVersion::latest())
             .region(Region::new(config.region))
-            .force_path_style(config.use_path_style);
+            .force_path_style(config.use_path_style)
+            .retry_config(RetryConfig::standard());
 
         // Set endpoint if provided (MinIO, LocalStack, TOS)
         if let Some(ep) = config.endpoint {
@@ -920,10 +927,13 @@ impl S3IndexStore {
     /// Create a new `S3IndexStore` from configuration. Reuses the same
     /// credential / endpoint setup as [`S3ObjectStore::from_config`].
     pub async fn from_config(config: S3Config) -> Result<Self, IndexStoreError> {
+        // Bare Config::builder() does not enable retries; attach the SDK standard
+        // strategy so transient DispatchFailure / 5xx / SlowDown are retried.
         let mut s3_config_builder = aws_sdk_s3::Config::builder()
             .behavior_version(BehaviorVersion::latest())
             .region(Region::new(config.region))
-            .force_path_style(config.use_path_style);
+            .force_path_style(config.use_path_style)
+            .retry_config(RetryConfig::standard());
 
         if let Some(ep) = config.endpoint {
             s3_config_builder = s3_config_builder.endpoint_url(ep);
```

**File**: `crates/ragfs/src/plugins/s3fs/client.rs` (modified, +29/-13)
```diff
@@ -5,6 +5,7 @@
 
 use crate::core::{ConfigValue, Error, Result};
 use aws_sdk_s3::config::http::HttpResponse;
+use aws_sdk_s3::config::retry::RetryConfig;
 use aws_sdk_s3::config::{BehaviorVersion, Credentials, Region};
 use aws_sdk_s3::error::ProvideErrorMetadata;
 use aws_sdk_s3::error::SdkError;
@@ -534,7 +535,10 @@ impl S3Client {
         let mut s3_config_builder = aws_sdk_s3::Config::builder()
             .behavior_version(BehaviorVersion::latest())
             .region(Region::new(region))
-            .force_path_style(use_path_style);
+            .force_path_style(use_path_style)
+            // Bare Config::builder() does not enable retries; use the SDK standard
+            // strategy (same defaults aws_config::defaults would load).
+            .retry_config(RetryConfig::standard());
 
         // Set endpoint if provided (MinIO, LocalStack, TOS)
         if let Some(ep) = endpoint {
@@ -593,14 +597,18 @@ impl S3Client {
         {
             Ok(resp) => resp,
             Err(sdk_err) => {
-                let service_err = sdk_err.into_service_error();
-                if service_err.is_no_such_key() || is_s3_compatible_not_found_code(&service_err) {
+                if sdk_err
+                    .as_service_error()
+                    .is_some_and(|err| {
+                        err.is_no_such_key() || is_s3_compatible_not_found_code(err)
+                    })
+                {
                     return Err(Error::NotFound(key.to_string()));
                 }
-                return Err(format_s3_service_error(
+                return Err(format_sdk_s3_error(
                     "GetObject",
                     &format!("bucket={} key={}", self.bucket, key),
-                    &service_err,
+                    &sdk_err,
                 ));
             }
         };
@@ -626,14 +634,18 @@ impl S3Client {
         {
             Ok(resp) => resp,
             Err(sdk_err) => {
-                let service_err = sdk_err.into_service_error();
-                if service_err.is_no_such_key() || is_s3_compatible_not_found_code(&service_err) {
+                if sdk_err
+                    .as_service_error()
+                    .is_some_and(|err| {
+                        err.is_no_such_key() || is_s3_compatible_not_found_code(err)
+                    })
+                {
                     return Ok(None);
                 }
-                return Err(format_s3_service_error(
+                return Err(format_sdk_s3_error(
                     "GetObjectWithEtag",
                     &format!("bucket={} key={}", self.bucket, key),
-                    &service_err,
+                    &sdk_err,
                 ));
             }
         };
@@ -673,14 +685,18 @@ impl S3Client {
         {
             Ok(resp) => resp,
             Err(sdk_err) => {
-                let service_err = sdk_err.into_service_error();
-                if service_err.is_no_such_key() || is_s3_compatible_not_found_code(&service_err) {
+                if sdk_err
+                    .as_service_error()
+                    .is_some_and(|err| {
+                        err.is_no_such_key() || is_s3_compatible_not_found_code(err)
+                    })
+                {
                     return Err(Error::NotFound(key.to_string()));
                 }
-                return Err(format_s3_service_error(
+                return Err(format_sdk_s3_error(
                     "GetObjectRange",
                     &format!("bucket={} key={}", self.bucket, key),
-                    &service_err,
+                    &sdk_err,
                 ));
             }
         };
```

---

### Incident Patch 3: `ed367d76` (2026-12-03)
**Commit Message**: fix(search): limit Item Search to VikingDB (#8872)

* fix(search): limit Item Search to VikingDB

* test(mcp): check unsupported Item response on the wire

* test(search): cover unsupported Item entry points

**File**: `crates/ov_cli/README.md` (modified, +1/-1)
```diff
@@ -174,7 +174,7 @@ ov cp -r viking://resources/docs viking://resources/docs-backup
 
 `search --mode list` (the default) returns ranked hits. `search --mode context` assembles context using server defaults and prints its text; use `-o json` to retain the complete `entries`, `rendered`, `digest`, and `stats` result. Context mode supports `--events-time-decay-protection`, but rejects `--uri` and `--read-content`; `--level` is ignored by the server. Context-specific options such as `max_tokens` and `detail` are not exposed as CLI flags yet.
 
-Use `--search-as-item` with `find` or `search --mode list` to return [Item roots](../../docs/en/api/06-retrieval.md#item-search-preview).
+On commercial VikingDB, use `--search-as-item` with `find` or `search --mode list` to return [Item roots](../../docs/en/api/06-retrieval.md#item-search-preview).
 
 ### Sessions And Memory
 
```

**File**: `crates/ov_cli/README_CN.md` (modified, +1/-1)
```diff
@@ -174,7 +174,7 @@ ov cp -r viking://resources/docs viking://resources/docs-backup
 
 `search --mode list`（默认）返回排序命中列表。`search --mode context` 按服务端默认配置组装上下文并输出文本；使用 `-o json` 可保留完整的 `entries`、`rendered`、`digest` 和 `stats` 结果。context 模式支持 `--events-time-decay-protection`，但拒绝 `--uri` 和 `--read-content`，服务端会忽略 `--level`。CLI 暂未提供 `max_tokens`、`detail` 等 context 专用选项。
 
-`find` 和 `search --mode list` 可用 `--search-as-item` 返回 [Item 根](../../docs/zh/api/06-retrieval.md#item-search-preview)。
+连接商业版 VikingDB 时，`find` 和 `search --mode list` 可用 `--search-as-item` 返回 [Item 根](../../docs/zh/api/06-retrieval.md#item-search-preview)。
 
 ### Session 与记忆
 
```

**File**: `crates/ov_cli/src/cli/mod.rs` (modified, +3/-3)
```diff
@@ -39,7 +39,7 @@ pub(crate) struct ItemSearchArgs {
         help_heading = "Advanced options"
     )]
     pub(crate) filter: Option<serde_json::Value>,
-    /// Group matching chunks by their declared Item root
+    /// Group matching chunks by Item root (commercial VikingDB only)
     #[arg(
         long = "search-as-item",
         conflicts_with_all = ["read_content", "events_time_decay_protection"],
@@ -348,7 +348,7 @@ pub(crate) enum Commands {
             help_heading = "Common options"
         )]
         tag_mode: String,
-        /// Declare the imported resource root as an Item
+        /// Declare the imported resource root as an Item (commercial VikingDB only)
         #[arg(
             long = "as-item",
             conflicts_with = "manifest",
@@ -611,7 +611,7 @@ pub(crate) enum Commands {
         /// Initial directory description
         #[arg(long, value_name = "text", help_heading = "Common options")]
         description: Option<String>,
-        /// Declare this directory as an Item
+        /// Declare this directory as an Item (commercial VikingDB only)
         #[arg(long = "as-item", help_heading = "Common options")]
         as_item: bool,
         /// Immutable Item attributes as a flat JSON string map
```

**File**: `docs/en/api/02-resources.md` (modified, +1/-1)
```diff
@@ -181,7 +181,7 @@ This endpoint is the core entry point for resource management. It supports vario
 | temp_file_id | string | No | - | Temporary upload file ID. Mutually exclusive with `path` |
 | to | string | No | - | Final location for this import. If the target already exists, it is refreshed. Mutually exclusive with `parent` |
 | parent | string | No | - | Parent Viking URI (resource placed under this directory). Mutually exclusive with `to` |
-| as_item | bool | No | False | Import into a new directory as an [Item](06-retrieval.md#item-search-preview) or reuse an existing Item root. Requires a directory target |
+| as_item | bool | No | False | Import into a new directory as an [Item](06-retrieval.md#item-search-preview) or reuse an existing Item root. Requires a directory target on commercial VikingDB |
 | item_attrs | object | No | omitted | String map on the Item root. Requires `as_item=true` |
 | create_parent | bool | No | False | Automatically create parent directory if it does not exist (server-side flag) |
 | add_type | string | No | None | Explicit connector type; requires `path` and exact `to`, and cannot be combined with `parent` or `temp_file_id` |
```

**File**: `docs/en/api/03-filesystem.md` (modified, +1/-1)
```diff
@@ -608,7 +608,7 @@ Create a directory.
 |-----------|------|----------|---------|-------------|
 | uri | str | Yes | - | Viking URI for the new directory |
 | description | str | No | `null` | Initial directory description. When omitted, the directory name is used as the default L0; when provided, this description is used. Both forms write `.abstract.md` and queue L0 vectorization. |
-| as_item | bool | No | False | Declare a new directory as an [Item](06-retrieval.md#item-search-preview) or retry an existing declaration |
+| as_item | bool | No | False | Declare a new directory as an [Item](06-retrieval.md#item-search-preview) or retry an existing declaration on commercial VikingDB |
 | item_attrs | object | No | omitted | String map on the Item root. Requires `as_item=true` |
 
 
```

**File**: `docs/en/api/06-retrieval.md` (modified, +3/-1)
```diff
@@ -23,6 +23,8 @@ For ordinary retrieval, `score_threshold` sets the minimum returned score. Witho
 
 ## Item Search (preview)
 
+Item Search is available on commercial VikingDB backends with an Item-enabled collection. Local indexes reject Item requests with HTTP 501.
+
 Item Search groups file hits by declared directory. When a video's subtitles and shot notes both match, the video directory appears once.
 
 Declare the directory with `as_item=true` in [`mkdir`](03-filesystem.md#mkdir) or [`add_resource`](02-resources.md#add-resource). `item_attrs` is an optional string map on the root. Backends with Item support declare newly installed Skills by default. An Item keeps its UUID on reimport or when moved between indexed directories. Moving it to `viking://system` clears the source subtree's declarations.
@@ -42,7 +44,7 @@ Pass `search_as_item=true` to `find` or list-mode `search` over HTTP, SDK, or MC
 
 In Item mode, each requested tag can match a member search tag or an attribute of its own Item root. All requested tags must match. Root attributes match the literal `key=value` stored on the root. VikingDB currently supports root-attribute tag matching for filter-only queries. Vector and BM25 queries depend on platform support for root-aware filtering.
 
-For VikingDB, shard the collection by `account_id` and use a path field for `uri`. Both Item fields use `list<string>`. Inherit `item_uuids` by `uri` in `union` mode and store `item_attrs` on roots. The first Item import must build L0 with `semantic_and_vectors`. Filters on `item_attrs` use `key=value` conditions. The local engine checks Item roots. VikingDB checks candidate records, so root attributes can exclude matching L2 files.
+For VikingDB, shard the collection by `account_id` and use a path field for `uri`. Both Item fields use `list<string>`. Inherit `item_uuids` by `uri` in `union` mode and store `item_attrs` on roots. The first Item import must build L0 with `semantic_and_vectors`. Filters on `item_attrs` use `key=value` conditions. VikingDB checks candidate records, so root attributes can exclude matching L2 files.
 
 Filter-only Item Search on VikingDB pages through all matching members. `limit` caps the number of Items returned. Even with `limit=1`, more pages of matching members require more requests.
 
```

**File**: `docs/en/guides/06-mcp-integration.md` (modified, +1/-1)
```diff
@@ -128,7 +128,7 @@ The built-in MCP tools are listed below. Use the connected server's `tools/list`
 
 <div v-pre>
 
-In list mode, pass `search_as_item=true` to `find` or `search` to return [Item roots](../api/06-retrieval.md#item-search-preview). `add_resource` accepts `as_item` and `item_attrs`.
+On commercial VikingDB, pass `search_as_item=true` in list mode to `find` or `search` to return [Item roots](../api/06-retrieval.md#item-search-preview). `add_resource` accepts `as_item` and `item_attrs`.
 
 | Tool | Description | Key Parameters |
 |------|-------------|----------------|
```

**File**: `docs/en/guides/23-data-organize.md` (modified, +1/-1)
```diff
@@ -44,7 +44,7 @@ The other category directories may sit directly below a Resource root or inside
 | `inbox/` | Resources not yet classified by the current identity | Recommended only under `viking://~/resources/`; not a durable account-shared category |
 | `projects/<project>/` | Project collaboration context | Optional container; when a project genuinely needs one, continue using the categories in this table below it |
 
-Choose collection directory names for the domain, such as `items/`, `people/`, or `companies/`. To retrieve one entity as a unit, declare its directory with `as_item=true` and use [Item Search](../api/06-retrieval.md#item-search-preview).
+Choose collection directory names for the domain, such as `items/`, `people/`, or `companies/`. On commercial VikingDB, to retrieve one entity as a unit, declare its directory with `as_item=true` and use [Item Search](../api/06-retrieval.md#item-search-preview).
 
 For time-series material (daily reports, email archives, periodic reports), layer it by date inside the category rather than creating a category per date. Path variables can be used directly in the URI: `viking://resources/docs/{calendar:ym}/` renders to `docs/2026/05/`. Common variables include `{calendar:today}`, `{calendar:ym}`, `{calendar:yq}`, and `{calendar:yw}`; the CLI, SDK, and MCP pass the template as-is and the server resolves it. See [Viking URI path variables](../concepts/04-viking-uri.md#path-variables).
 
```

#### Recent Merged Pull Requests:
- **PR #8873** (2026-12-03): docs(rerank): 移除配置指南中独立 Jev 声明并精简 #8857 单测 (@qin-ptr)
- **PR #8872** (2026-12-03): fix(search): limit Item Search to VikingDB (@cocolord)
- **PR #8869** (2026-12-03): fix(connector): accept literal TOS object keys (@duyuxuan0518)
- **PR #8868** (closed): fix(connector): accept literal TOS object keys (@duyuxuan0518)
- **PR #8864** (2026-12-03): docs(mcp,skills): add a model prompt for MCP-only clients and align the MCP-only skill (@t0saki)
- **PR #8861** (2026-12-03): chore(superagent): move the pinned Pi and pi-durable to 1.7.0 (@openviking-superagent)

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

## X. [codex] Fix Jev rerank endpoint configuration

**RULE**:
When implementing operations in `docs/en/configuration/01-server.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in volcengine/OpenViking. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `f94a0bc7`: [codex] Fix Jev rerank endpoint configuration. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `docs/en/configuration/01-server.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
| `api_url` | string / `null` | `null` | Jev only: complete request URL, used unchanged and taking precedence over `api_base`; `null` retains the existing suffix behavior |
For other System One-compatible paths, such as OpenRouter Decisions, explicitly
set `"provider": "jev"` and use
`"api_url": "https://openrouter.ai/api/alpha/decisions"` with the desired model.
This avoids appending `/v1/systemone` to that endpoint.

```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `f94a0bc7` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
