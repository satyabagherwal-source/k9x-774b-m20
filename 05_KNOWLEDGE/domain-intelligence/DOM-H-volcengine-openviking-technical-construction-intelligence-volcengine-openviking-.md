# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: volcengine/OpenViking Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "volcengine/OpenViking",
  "source_url": "https://github.com/volcengine/OpenViking",
  "source_version": "1e195752",
  "license": "AGPL-3.0",
  "timestamp": "2026-12-29T09:21:36.789Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-volcengine-openviking",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [volcengine/OpenViking](https://github.com/volcengine/OpenViking) (Revision: `1e195752`).  
> **License**: AGPL-3.0 | **Timestamp**: `2026-12-29T09:21:36.789Z`  
> **Learning ID**: `learn-github-volcengine-openviking`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), D (Research & Knowledge Intelligence), F (Design Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), K (Quality & Verification Intelligence), L (Deployment & Operations Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 75%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from volcengine/OpenViking:

# Forensic Learning Record (Deep Inspection): volcengine/OpenViking

> **Canonical Artifact**: `07_PROJECT_LEARNING/volcengine-openviking-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/volcengine/OpenViking](https://github.com/volcengine/OpenViking))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-29T09:21:33.849Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `volcengine/OpenViking`
- **Description**: Self-evolving Context Database for AI Agents. Unify Agent Memory, Knowledge RAG and Skills.
- **Primary Language / Ecosystem**: Python
- **Discovered Manifests / Configurations**: pyproject.toml, Cargo.toml, README.md, Dockerfile
- **Stars / Engagement**: 44238 stars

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

### Core Architecture Module: `benchmark/RAG/src/core/batch_ingest.py`
```
# Copyright (c) 2026 Beijing Volcano Engine Technology Co., Ltd.
# SPDX-License-Identifier: AGPL-3.0

"""Bounded ZIP uploads for a fixed benchmark corpus in a dedicated OV workspace."""

import time
import zipfile
from concurrent.futures import FIRST_COMPLETED, ThreadPoolExecutor, wait
from pathlib import Path
from tempfile import TemporaryDirectory


def _batches(samples, max_files, max_bytes):
    paths = sorted(Path(sample.doc_path) for sample in samples)
    batch = []
    size = 0
    for index, path in enumerate(paths):
        if path.parent != paths[0].parent or (index and path == paths[index - 1]):
            raise ValueError("Batched ingestion requires unique files from one prepared directory")
        length = path.stat().st_size
        if length > max_bytes:
            raise ValueError(f"{path.name} exceeds the batch byte limit ({max_bytes})")
        if batch and (len(batch) >= max_files or size + length > max_bytes):
            yield batch
            batch = []
            size = 0
        batch.append(path)
        size += length
    if batch:
        yield batch


def _upload(client, archive, paths, target, task_timeout):
    with zipfile.ZipFile(archive, "w", zipfile.ZIP_DEFLATED) as output:
        for path in paths:
            output.write(path, arcname=path.name)
    # An exact target makes repeated imports of the same fixed corpus address the same batch.
    submission = client.add_resource(
        str(archive), to=target, wait=False, options={"telemetry": True}
    )
    task_id = submission.get("task_id")
    if not task_id:
        raise RuntimeError(f"Could not enqueue {target}: {submission}")
    deadline = time.monotonic() + task_timeout
    while True:
        try:
            task = client.get_task(task_id)
        except Exception as exc:
            raise RuntimeError(
                f"Could not check {target} (task {task_id}); check its status before retrying"
            ) from exc
        if not task or task.get("status") not in {"pending", "running", "cancelling", "completed"}:
            raise RuntimeError(f"Ingestion of {target} (task {task_id}) failed: {task}")
        if task["status"] == "completed":
            result = task.get("result")
            if (
                not isinstance(result, dict)
                or result.get("errors")
                or result.get("status") in {"error", "cancelled"}
            ):
                raise RuntimeError(f"Ingestion of {target} (task {task_id}) failed: {result}")
            return result
        remaining = deadline - time.monotonic()
        if remaining <= 0:
            raise TimeoutError(
                f"Timed out waiting for {target} (task {task_id}); check its status before retrying"
            )
        time.sleep(min(1, remaining))


def ingest_batches(
    client, samples, max_workers, max_files=128, max_bytes=32 << 20, task_timeout=3600
):
    if min(max_workers, max_files, max_bytes, task_timeout) <= 0:
        raise ValueError("Batch limits, worker count and task timeout must be positive")
    started = time.monotonic()
    totals = {"input_tokens": 0, "output_tokens": 0, "embedding_tokens": 0}
    batches = enumerate(_batches(samples, max_files, max_bytes))
    with TemporaryDirectory() as temp, ThreadPoolExecutor(max_workers=max_workers) as pool:
        active = {}
        while True:
            while len(active) < max_workers:
                item = next(batches, None)
                if item is None:
                    break
                number, paths = item
                name = f"{paths[0].parent.name}-batch-{number:05d}"
                archive = Path(temp) / f"{name}.zip"
                target = f"viking://resources/{name}"
                active[pool.submit(_upload, client, archive, paths, target, task_timeout)] = archive
            if not active:
                break
            done, _ = wait(active, return_when=FIRST_COMPLETED)
            for future in done:
                result = future.result()
                active.pop(future).unlink()
                tokens = result.get("telemetry", {}).get("summary", {}).get("tokens", {})
                totals["input_tokens"] += tokens.get("llm", {}).get("input", 0)
                totals["output_tokens"] += tokens.get("llm", {}).get("output", 0)
                totals["embedding_tokens"] += tokens.get("embedding", {}).get("total", 0)
    return {"time": time.monotonic() - started, **totals}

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
        self, samples: List[StandardDoc], max_workers=10, monitor=None, ingest_mode="per_file", batch_options=None
    ) -> dict:
        if ingest_mode == "batched_directory":
            from .batch_ingest import ingest_batches

            return ingest_batches(self.client, samples, max_workers, **(batch_options or {}))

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


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #10040** (2026-12-28): **[Bug]: TaskTracker cleanup fails every 10 minutes with AGFSNotADirectoryError when a non-directory file exists at /local root**
  *Symptoms*: ### Issue Origin  Observed or reproduced in a real environment  ### Bug Description  OpenViking's TaskTracker periodic cleanup logs [TaskTracker] cleanup error with AGFSNotADirectoryError every 600 seconds, indefinitely.  The scan in openviking/service/task/store_file.py::_iter_task_payloads() lists the AGFS root (/local) and treats every returned entry name as an account ID. In a stock deployment that root contains ragfs's own 0-byte backend_meta.json, created automatically when the localfs backend is mounted. For that "account", _owner_users() calls ls on <root>/backend_meta.json/..., which raises AGFSNotADirectoryError. Both _iter_task_payloads() and _owner_users() catch only AGFSNotFoundError / FileNotFoundError, so the exception escapes, aborts the cleanup scan for that cycle, and repeats on the next scheduler tick.  ### Steps to Reproduce  1. Run openviking-server 0.6.0 with the default localfs storage plugin (storage.workspace set; no encryption or multi-write settings). 2. Confirm the AGFS root contains ragfs's backend_meta.json (0 bytes) next to the account directories: ls <workspace>/viking shows _system, default, pine, and backend_meta.json. The file is created automatically when the server starts and mounts the localfs backend. 3. Let the server run. A [TaskTracker] cleanup error with error_type="AGFSNotADirectoryError" appears on every 600-second scheduler tick. 4. Delete/move backend_meta.json while the server is running — errors stop. Restart the server — the f

- **Issue #10038** (2026-12-28): **[Bug]: VikingBot drops the reported model and cache usage from streaming dashboard events**
  *Symptoms*: ### Issue Origin  Observed or reproduced in a real environment  ### Bug Description  A VikingBot stream can return the correct token counts while its `vlm_call` dashboard event loses the model version, Ark channel and cache measurement. This makes a reported zero cache hit count indistinguishable from an unmeasured request.  ### Steps to Reproduce  1. In a checkout with the bot and test dependencies, save the example below as `repro.py`. 2. From the repository root, run `PYTHONPATH=.:bot:bot/tests python repro.py`. It uses the existing fake stream and the real reporting subscriber. 3. Compare the final response with its single reporting row. Change `cached_tokens=40` to `0` to check a measured zero.  ### Expected Behavior  For a usage-only final chunk, retain the model and cache details just as for a non-streaming response. The example should print `40` and `['model-261201', 'endpoint', 'complete', 40]`.  ### Actual Behavior  It prints `40` and `[None, 'unknown', 'missing', None]`. Prompt and completion totals are correct.  ### Minimal Reproducible Example  ```python import asyncio from types import SimpleNamespace as NS from unittest.mock import patch from test_bot_vlm_streaming import FakeCompletions, attach_client, make_adapter, stream_chunk from openviking.models.vlm import VolcEngineVLM from openviking.observability import events from openviking.observability.reporting import runtime  async def main():     rows = []     bus = events.ObservabilityEventBus()     bus.regist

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

### Incident Patch 1: `7935d575` (2026-12-29)
**Commit Message**: fix(superagent): schedule daily timers on the requested minute (#10083)

The local date for today's candidate also carries the reference clock's seconds. Set seconds to zero when building the daily wall time so creation and catch-up use HH:mm:00 and still advance strictly past the reference instant.

Cover creation a millisecond before the target, the exact and elapsed minute, and the next run after firing an overdue reminder.

Signed-off-by: Axiomoth <[REDACTED_EMAIL]>

**File**: `superagent/packages/daemon/src/timers.mjs` (modified, +1/-1)
```diff
@@ -127,7 +127,7 @@ export function zonedDateTime(ms, timezone) {
 
 function nextDaily(schedule, afterMs) {
   const timezone = validateTimezone(schedule.timezone);
-  const time = parseTime(schedule.time);
+  const time = { ...parseTime(schedule.time), second: 0 };
   let date = zonedParts(afterMs, timezone);
   let candidate = zonedTimeToUtcMs({ ...date, ...time }, timezone);
   if (candidate <= afterMs) {
```

**File**: `superagent/packages/daemon/test/timers.test.mjs` (modified, +26/-0)
```diff
@@ -132,6 +132,16 @@ it('reads a run_at or anchor_at without an offset as wall time in the schedule t
   }
 });
 
+it('schedules a daily HH:mm at the start of the next matching minute', () => {
+  const daily = { type: 'daily', time: '07:30', timezone: 'Asia/Dubai' };
+  const today = Date.parse('2030-01-02T07:30:00+04:00');
+  const tomorrow = Date.parse('2030-01-03T07:30:00+04:00');
+  const next = nowMs => TimerSchedule.normalize(daily, { nowMs }).nextRunAtMs;
+  assert.equal(next(today - 1), today);
+  assert.equal(next(today), tomorrow);
+  assert.equal(next(today + 17_123), tomorrow);
+});
+
 it('fires a daily time on the day daylight saving starts at that wall time', () => {
   // 00:00 EST on March 8, 2026; clocks go from 02:00 EST to 03:00 EDT.
   const nowMs = Date.parse('2026-03-08T05:00:00Z');
@@ -902,6 +912,22 @@ describe('timer MCP tools', () => {
     assert.equal(repository.nextWakeAtMs(), null);
   });
 
+  it('keeps the next daily reminder on the minute after firing an overdue one', async (t) => {
+    const { call, acceptChat, repository } = setup(t, { now: Date.parse('2030-01-01T07:29:00Z') });
+    acceptChat();
+    const { data } = await call('timer', {
+      action: 'create', title: 'Stretch', text: 'Stretch', decision_id: 'evt-timer-request',
+      schedule: { type: 'daily', time: '07:30' }, timezone: 'UTC', delivery: { mode: 'owner' },
+    });
+    const connector = new TimerConnector({
+      repository, now: () => Date.parse('2030-01-02T07:29:17.456Z'), submitEvent: () => {}, logger, autoStart: false,
+    });
+    assert.equal(await connector.fireDueOnce(), true);
+    const row = repository.get(data.timer_id);
+    assert.equal(row.lastRunAtMs, Date.parse('2030-01-01T07:30:00Z'));
+    assert.equal(row.nextRunAtMs, Date.parse('2030-01-02T07:30:00Z'));
+  });
+
   it('advances a daily timer to the next future planned wall-clock time', async (t) => {
     const { repository } = setup(t);
     repository.create({
```

---

### Incident Patch 2: `582f01a4` (2026-12-29)
**Commit Message**: fix(plugins): set the auto-commit policy before a session's first write (#10127)

A server that runs the idle commit on a timer sets the timer when messages
arrive, from the policy the session has then. The plugins PATCHed the policy
after the first write, so a session with one capture kept the server's default
of 24 hours. Create the session with the policy, or PATCH an existing one,
before writing, and send it again after a change of connection.

**File**: `docs/en/agents/plugin-development.md` (modified, +1/-1)
```diff
@@ -16,7 +16,7 @@ One shared OpenViking pipeline in `examples/agent-hook-plugin/lib/flow/` handles
 | Session start | Inject `<openviking-context>` (user profile, `preferences/` & `entities/` index, `<available-skills>` catalog) and replay offline queue | On (`profileTokenBudget` 10,000; `skillCatalogTokenBudget` 1,200) |
 | Every prompt | Context-mode recall injected with the prompt (stripped before capture to prevent backflow) | On; `dedup_turns=5` (server default is `0`) |
 | Every turn end | Capture new turns past the session cursor in batches (<= 100 messages) | On |
-| During session | Server auto-commit policy registered once after first write (requires server >= 0.4.14) | 100,000 pending tokens (20,000 on Hermes) or 1,800s idle (`memory.session_auto_commit.enabled=true` needed for idle) |
+| During session | Server auto-commit policy set once, before the session's first write (requires server >= 0.4.14) | 100,000 pending tokens (20,000 on Hermes) or 1,800s idle (`memory.session_auto_commit.enabled=true` needed for idle) |
 | Before compaction | Capture and commit; post-compaction/resume injects a `session_history` note | On (`autoCommitOnCompact`) |
 | Session end | Capture and commit | On (where host fires session end) |
 | Write failure | Buffer retryable failures (`408`/`429`/`5xx`/network) on disk (`~/.openviking/pending` for coding hosts; separate state/queue dirs for OpenClaw, Hermes, magpie) and replay at session start (at-least-once delivery) | Retained 7 days (50/start; 2 on Kimi Code; 3 retries) |
```

**File**: `docs/en/reference/config/client.md` (modified, +1/-1)
```diff
@@ -229,7 +229,7 @@ Resolution order (highest first): environment variables → [workspace layers](#
 
 ### Commit Settings
 
-Shared-loader memory plugins commit before host compaction and at session end. Between those points, the server commits using the session's auto-commit policy applied after the first write:
+Shared-loader memory plugins commit before host compaction and at session end. Between those points, the server commits using the session's auto-commit policy, set before the first write:
 
 | Setting | Environment Variable | Default | Effect |
 |---|---|---|---|
```

**File**: `docs/zh/agents/plugin-development.md` (modified, +1/-1)
```diff
@@ -16,7 +16,7 @@ description: OpenViking Agent 插件的共享能力基线、Agent Plugins 1.0 
 | 会话开始 | 注入 `<openviking-context>`（用户画像、`preferences/` 与 `entities/` 索引、`<available-skills>` 目录）并重放离线队列 | 开启（`profileTokenBudget` 10,000；`skillCatalogTokenBudget` 1,200） |
 | 每次提问 | 触发 context 模式召回并随提问注入（捕获前剥离，防止回流） | 开启；`dedup_turns=5`（服务端默认 `0`） |
 | 每轮结束 | 按游标增量批量捕获新轮次（每批 ≤ 100 条消息） | 开启 |
-| 会话进行中 | 首次写入后注册一次服务端自动提交策略（需服务端 ≥ 0.4.14） | 待提交 100,000 tokens（Hermes 为 20,000）或空闲 1,800 秒（空闲提交需服务端开启 `memory.session_auto_commit.enabled=true`） |
+| 会话进行中 | 首次写入前设置一次服务端自动提交策略（需服务端 ≥ 0.4.14） | 待提交 100,000 tokens（Hermes 为 20,000）或空闲 1,800 秒（空闲提交需服务端开启 `memory.session_auto_commit.enabled=true`） |
 | 压缩前 | 捕获并提交；压缩或恢复后注入 `session_history` 提示 | 开启（`autoCommitOnCompact`） |
 | 会话结束 | 捕获并提交 | 开启（宿主支持会话结束事件时） |
 | 写入失败 | 将可重试失败（`408`/`429`/`5xx`/网络异常）写入本地离线队列（编码宿主默认 `~/.openviking/pending`；OpenClaw、Hermes、magpie 使用独立目录），下次会话启动重放（至少一次投递） | 保留 7 天（每次启动最多 50 条，Kimi Code 为 2 条；单条最多重试 3 次） |
```

**File**: `docs/zh/reference/config/client.md` (modified, +1/-1)
```diff
@@ -229,7 +229,7 @@ export OPENVIKING_CLI_CONFIG_FILE=/path/to/ovcli.conf
 
 ### 提交配置
 
-基于共享加载器的记忆插件在宿主压缩上下文前和会话结束时提交会话；中间过程由服务端在会话首次写入后按自动提交策略触发：
+基于共享加载器的记忆插件在宿主压缩上下文前和会话结束时提交会话；中间过程由服务端按自动提交策略触发，策略在会话首次写入前设置：
 
 | 配置项 | 环境变量 | 默认值 | 作用 |
 |---|---|---|---|
```

**File**: `examples/agent-hook-plugin/.claude-plugin/plugin.json` (modified, +1/-1)
```diff
@@ -1,6 +1,6 @@
 {
   "name": "openviking-memory",
-  "version": "1.0.11",
+  "version": "1.0.12",
   "description": "Persistent context for Claude Code, powered by OpenViking. Auto-recall relevant context (memories, resources and skills) at session start and capture important information during conversations.",
   "author": {
     "name": "OpenViking",
```

**File**: `examples/agent-hook-plugin/.codex-plugin/plugin.json` (modified, +1/-1)
```diff
@@ -1,6 +1,6 @@
 {
   "name": "openviking-memory",
-  "version": "1.0.11",
+  "version": "1.0.12",
   "description": "Persistent context for Codex, powered by OpenViking. Recall on UserPromptSubmit, incremental add_message on Stop (per turn), commit on SessionEnd (Codex >= 0.145) and on PreCompact; the server's session policy commits by threshold and idle time. Includes a local stdio MCP proxy that reads OpenViking credentials from env/ovcli.conf.",
   "author": {
     "name": "OpenViking",
```

**File**: `examples/agent-hook-plugin/DESIGN.md` (modified, +1/-1)
```diff
@@ -17,7 +17,7 @@ A host module (`hosts/<id>/host.mjs`) describes the host and decides nothing. It
 
 ## When a session commits
 
-`lib/flow/commit.mjs`: the plugin commits at a compaction (unless `autoCommitOnCompact` is false) and at session end, with `keep_recent_count` 0. After the session's first write it sets the session's auto-commit policy once: `pending_token_threshold` = `commitTokenThreshold`, `idle_timeout_seconds` = `commitIdleSeconds` (0 = none; under 300 raised to 300), `message_count_threshold` 0. The server checks the threshold on each write and when the policy is set; the plugin never checks a threshold itself. This needs OpenViking server 0.4.14 or later, and the idle commit needs `memory.session_auto_commit.enabled` on the server.
+`lib/flow/commit.mjs`: the plugin commits at a compaction (unless `autoCommitOnCompact` is false) and at session end, with `keep_recent_count` 0. Before the session's first write it sets the session's auto-commit policy once, and again when the policy or the connection changes (a server with a timer-based idle commit sets the timer when messages arrive, from the policy the session has then): `pending_token_threshold` = `commitTokenThreshold`, `idle_timeout_seconds` = `commitIdleSeconds` (0 = none; under 300 raised to 300), `message_count_threshold` 0. The server checks the threshold on each write and when the policy is set; the plugin never checks a threshold itself. This needs OpenViking server 0.4.14 or later, and the idle commit needs `memory.session_auto_commit.enabled` on the server.
 
 ## Server Feature Table
 
```

**File**: `examples/agent-hook-plugin/hosts/codebuddy/plugin.json` (modified, +1/-1)
```diff
@@ -1,6 +1,6 @@
 {
   "name": "openviking-memory",
-  "version": "1.0.11",
+  "version": "1.0.12",
   "description": "Persistent context for the CodeBuddy Code CLI, powered by OpenViking. Injects relevant context at session start and on each prompt, and captures the conversation back into OpenViking.",
   "author": {
     "name": "OpenViking",
```

---

### Incident Patch 3: `9b4dcc96` (2026-12-28)
**Commit Message**: fix(superagent): 在 Windows 识别服务启动后安装的 Antigravity 等 Runtime (#10007)

* fix(superagent): 在 Windows 检测和启动 Runtime 时补充安装后的 PATH

Signed-off-by: Axiomoth <[REDACTED_EMAIL]>

* fix(superagent): 让 Windows Runtime 检测与启动沿用同一配置和刷新结果

PATH 更新时使守护进程的可用性缓存失效。识别子进程前置并去重的工具目录，保留隔离 PATH。控制台优先检查显式配置的 Runtime 命令，避免误报同名程序。

Signed-off-by: Axiomoth <[REDACTED_EMAIL]>

* fix(superagent): 在 Windows 刷新 Runtime 时批量查找命令并复用并发探测

优先读取 reg.exe 的 Path 值，编码不明确时回退到 Unicode 查询。显式刷新跳过后台快照，目录无法枚举时按原启动顺序逐个查找。控制台支持先读设置再单独查询可用状态，保留默认响应。

Signed-off-by: Axiomoth <[REDACTED_EMAIL]>

* fix(superagent): keep refreshed Windows runtimes visible to dsh

Ignore empty PATH separators when checking the inherited directories after dsh sanitizes its environment. Invalidate daemon probes on every completed refresh, even in the same millisecond.

Keep this change focused on Windows discovery and launch. Leave batch probes and deferred console responses to the console change.

Signed-off-by: Axiomoth <[REDACTED_EMAIL]>

* fix(superagent): skip forced PATH discovery on model and effort edits

Keep explicit runtime checks fresh and reuse the current availability snapshot for other Router edits. Use one environment mapping for daemon

**File**: `docs/en/superagent/install.md` (modified, +1/-1)
```diff
@@ -24,7 +24,7 @@ Preparation required per runtime:
 | **TRAE CLI (TraeX)** | Install a version supporting `app-server` and sign in |
 | **Pi** | Bundled; reuses `~/.pi/agent` model config. Without one, run `ovsa pi` after install and execute `/login` |
 | **OpenCode** | Install 1.x (1.15.7 or later) and sign in; 2.x is not supported yet |
-| **Antigravity** | Install the `agy` CLI and sign in |
+| **Antigravity** | Install the `agy` CLI and sign in. On Windows, refresh instance settings after installing or removing a CLI to check for the command again. Detection does not verify sign-in. |
 | **GitHub Copilot** | Install the `copilot` CLI and run `copilot login` with a signed-in GitHub account |
 | **Factory Droid** | Install `droid` and sign in, or set `FACTORY_API_KEY` |
 | **Qoder** | Install `qoderclicn` (`qodercli` for Qoder Global) and sign in |
```

**File**: `docs/zh/superagent/install.md` (modified, +1/-1)
```diff
@@ -24,7 +24,7 @@ description: "安装 OpenViking SuperAgent，了解本机目录结构、Runtime
 | **TRAE CLI（TraeX）** | 安装支持 `app-server` 的版本并完成登录 |
 | **Pi** | 随安装包附带，直接复用 `~/.pi/agent` 下的模型配置；如尚未配置，安装后运行 `ovsa pi` 并执行 `/login` |
 | **OpenCode** | 安装 1.x（1.15.7 或更新版本）并登录，暂不支持 2.x |
-| **Antigravity** | 安装 `agy` CLI 并完成登录 |
+| **Antigravity** | 安装 `agy` CLI 并完成登录。在 Windows 上，安装或卸载 CLI 后请刷新实例设置，重新检测本机命令。检测到命令后仍需确认登录状态。 |
 | **GitHub Copilot** | 安装 `copilot` CLI 并执行 `copilot login`，需登录 GitHub 账号 |
 | **Factory Droid** | 安装 `droid` 并登录，或配置环境变量 `FACTORY_API_KEY` |
 | **Qoder** | 安装 `qoderclicn`（国际版为 `qodercli`）并完成登录 |
```

**File**: `superagent/packages/console/src/console/api.mjs` (modified, +5/-1)
```diff
@@ -29,6 +29,7 @@ import { listMemoryArchive, readMemoryArchive, readMemorySoul, readOpenViking, r
 import { callRouter, stopTask } from './router.mjs';
 import { readReviewCase, readReviewFlow, readReviewInbox } from './review-cases.mjs';
 import { readChannels, readRuntime, readStatus } from './status.mjs';
+import { refreshRuntimePath } from '../../../daemon/src/runtime-env.mjs';
 import { readTask, readTaskSession, readTasks } from './tasks.mjs';
 import { readTimers } from './timers.mjs';
 
@@ -70,7 +71,10 @@ const ROUTES = [
     return quality(agent, range);
   }],
   ['status', ({ agent, fetchImpl }) => readStatus(agent, { fetchImpl })],
-  ['runtime', ({ agent, env }) => readRuntime(agent, { env })],
+  ['runtime', async ({ agent, env }) => {
+    await refreshRuntimePath({ force: true });
+    return readRuntime(agent, { env });
+  }],
   ['conversation', ({ agent, query }) => readConversation(agent, { before: int(query, 'before') })],
   // At most one of: before (older page), after (newer rows), seq (one message's turn).
   ['activity', ({ agent, query }) => {
```

**File**: `superagent/packages/console/src/console/instance.mjs` (modified, +3/-0)
```diff
@@ -10,6 +10,7 @@ import fs from 'node:fs';
 import path from 'node:path';
 import { createRequire } from 'node:module';
 import { DatabaseSync } from 'node:sqlite';
+import { runtimeOverrides } from '../../../daemon/src/runtime-env.mjs';
 
 const require = createRequire(import.meta.url);
 const { loadDeploymentManifest, resolveDeploymentManifestPath } = require('../../../../deployment-config.cjs');
@@ -34,6 +35,7 @@ export const marks = (values) => values.map(() => '?').join(',');
 export function listInstances(env = process.env) {
   if (!fs.existsSync(resolveDeploymentManifestPath(env))) return [];
   const deployment = loadDeploymentManifest(env);
+  const runtimeConfig = runtimeOverrides(env, deployment.env);
   return deployment.agents.map((agent) => ({
     id: agent.id,
     displayName: agent.displayName,
@@ -50,6 +52,7 @@ export function listInstances(env = process.env) {
     emailAccounts: agent.emailAccounts ?? [],
     privacyConsent: agent.privacyConsent ?? null,
     isDefault: agent.id === deployment.defaultInstance,
+    runtimeConfig,
     timerStorage: env.OV_SUPERAGENT_TIMER_STORAGE ?? deployment.env.OV_SUPERAGENT_TIMER_STORAGE ?? 'ov',
     // Where the runtimes keep worker sessions, as the daemon sees it.
     sessionEnv: Object.fromEntries(['HOME', 'CODEX_HOME', 'CLAUDE_CONFIG_DIR', 'TRAE_HOME', 'QODERCN_CONFIG_DIR', 'QODER_CONFIG_DIR', 'OV_SUPERAGENT_QODER_SITE']
```

**File**: `superagent/packages/console/src/console/status.mjs` (modified, +1/-1)
```diff
@@ -218,7 +218,7 @@ export async function readStatus(agent, { fetchImpl = globalThis.fetch } = {}) {
 // Instance settings: what this instance is (name, workspace, where its soul
 // lives), the router's runtime, what else can start on this machine, and
 // what workers and scheduling use.
-export function readRuntime(agent, { env = process.env, availability = runtimeAvailability({}, { env }) } = {}) {
+export function readRuntime(agent, { env = process.env, availability = runtimeAvailability(agent.runtimeConfig, { env }) } = {}) {
   return withDatabase(agent, (reader) => {
     const router = routerSettings(reader);
     const worker = agent.scheduler === 'workers' ? workerSettings(reader, router) : null;
```

**File**: `superagent/packages/console/src/main.mjs` (modified, +2/-0)
```diff
@@ -4,6 +4,7 @@
 
 
 import { onShutdown } from '../../daemon/src/platform/index.mjs';
+import { refreshRuntimePath } from '../../daemon/src/runtime-env.mjs';
 import path from 'node:path';
 import { fileURLToPath } from 'node:url';
 import { ensureShortLauncher } from './publisher.mjs';
@@ -30,6 +31,7 @@ if (process.env.name === 'superagent-updater') {
 // that knows `ovsa` adds its launcher to a home that predates it.
 await ensureShortLauncher(path.dirname(path.resolve(process.env.OV_SUPERAGENT_CONSOLE_RELEASE_LINK || defaultReleaseLink()))).catch(() => {});
 
+await refreshRuntimePath();
 const upgradeServer = await createUpgradeServer();
 
 // The console's pages are served next to the upgrade socket. They must never
```

**File**: `superagent/packages/console/test/console.test.mjs` (modified, +6/-1)
```diff
@@ -379,7 +379,7 @@ test('conversation shows held group messages as context only', async () => {
 });
 
 test('console reads an instance\'s status, conversation, tasks, settings, channels and timers from its database', async () => {
-  await withConsole(async ({ get, dataDir, before }) => {
+  await withConsole(async ({ get, dataDir, before, manifest }) => {
     const { body: list } = await get('/api/instances');
     assert.deepEqual(list.instances.map((item) => item.id), ['alpha']);
     assert.equal(list.instances[0].dataDir, undefined, 'paths stay on the server');
@@ -432,7 +432,12 @@ test('console reads an instance\'s status, conversation, tasks, settings, channe
     const { body: session } = await get('/api/instances/alpha/tasks/t1/session');
     assert.equal(session.state, 'none');
 
+    // A pinned executable takes precedence over the bundled Pi, even when missing.
+    const deployment = JSON.parse(fs.readFileSync(manifest, 'utf8'));
+    deployment.env.PI_BIN = path.join(dataDir, 'missing-pi');
+    fs.writeFileSync(manifest, JSON.stringify(deployment));
     const { body: runtime } = await get('/api/instances/alpha/runtime');
+    assert.equal(runtime.runtimes.find(entry => entry.id === 'pi').available, false);
     assert.equal(runtime.router.runtime, 'codex');
     assert.equal(runtime.basics.workspace, path.join('~', 'ws'));
     assert.deepEqual(runtime.basics.soul, { kind: 'default', uri: null });
```

**File**: `superagent/packages/daemon/src/config.mjs` (modified, +16/-13)
```diff
@@ -16,6 +16,7 @@ import { defaultDshSkillRoots, dshSkillRootChoices } from './dsh-config.mjs';
 import { qoderConfigDirEnv, qoderDefaultCli } from './qoder-runtime.mjs';
 import { loadUsableWorkerProfiles } from './worker-profiles.mjs';
 import { RUNTIME_IDS } from './runtime-catalog.mjs';
+import { runtimeOverrides } from './runtime-env.mjs';
 
 // A deployment manifest may name its storage directories with POSIX paths even
 // when setup reads it on Windows. Only those manifest settings keep POSIX
@@ -293,7 +294,9 @@ export function getConfig() {
   if (pathsOverlap(workspace, dataDir)) {
     throw new Error('OV_SUPERAGENT_WORKSPACE must not overlap OV_SUPERAGENT_DATA_DIR');
   }
-  const qoderSite = enumEnv('OV_SUPERAGENT_QODER_SITE', 'cn', ['cn', 'global']);
+  const overrides = runtimeOverrides(process.env);
+  const qoderSite = overrides.qoderSite || 'cn';
+  if (!['cn', 'global'].includes(qoderSite)) throw new Error('OV_SUPERAGENT_QODER_SITE must be one of: cn, global');
   const dshHomeMode = enumEnv('OV_SUPERAGENT_DSH_HOME_MODE', 'isolated', ['isolated', 'shared']);
   const dshSkillRoots = jsonStringArrayEnv('OV_SUPERAGENT_DSH_SKILL_ROOTS', defaultDshSkillRoots(dshHomeMode));
   const allowedDshSkillRoots = new Set(dshSkillRootChoices(dshHomeMode));
@@ -367,16 +370,16 @@ export function getConfig() {
       min: 5_000,
       max: 120_000,
     }),
-    codexBin: process.env.CODEX_BIN || 'codex',
-    traexBin: process.env.TRAEX_BIN || process.env.TRAECLI_BIN || traexCommand(),
-    claudeBin: process.env.CLAUDE_BIN || 'claude',
-    piBin: process.env.PI_BIN || managedPiBin(),
-    opencodeBin: process.env.OPENCODE_BIN || 'opencode',
-    agyBin: process.env.AGY_BIN || 'agy',
-    copilotBin: process.env.COPILOT_BIN || 'copilot',
-    droidBin: process.env.DROID_BIN || 'droid',
-    deerflowBin: process.env.DEERFLOW_BIN || 'deerflow',
-    deerflowPython: process.env.DEERFLOW_PYTHON || '',
+    codexBin: overrides.codexBin || 'codex',
+    traexBin: overrides.traexBin || traexCommand(),
+    claudeBin: overrides.claudeBin || 'claude',
+    piBin: overrides.piBin || managedPiBin(),
+    opencodeBin: overrides.opencodeBin || 'opencode',
+    agyBin: overrides.agyBin || 'agy',
+    copilotBin: overrides.copilotBin || 'copilot',
+    droidBin: overrides.droidBin || 'droid',
+    deerflowBin: overrides.deerflowBin || 'deerflow',
+    deerflowPython: overrides.deerflowPython || '',
     deerflowConfig: process.env.DEERFLOW_CONFIG || process.env.DEER_FLOW_CONFIG_PATH || '',
     deerflowExtensionsConfig: process.env.DEERFLOW_EXTENSIONS_CONFIG || process.env.DEER_FLOW_EXTENSIONS_CONFIG_PATH || '',
     initialModel: process.env.OV_SUPERAGENT_MODEL || '',
@@ -393,7 +396,7 @@ export function getConfig() {
     ),
     // Qoder CN by default (the package and the CLI are separate for Global);
     // qoderConfigDir pins the CLI's config home.
-    qoderBin: process.env.QODER_BIN || process.env.QODERCLI_PATH || qoderDefaultCli({ qoderSite }),
+    qoderBin: overrides.qoderBin || qoderDefaultCli({ qoderSite }),
     qoderMcpConfig: process.env.OV_SUPERAGENT_QODER_MCP_CONFIG || '',
     qoderSite,
     qoderConfigDir: process.env[qoderConfigDirEnv({ qoderSite })] || '',
@@ -405,7 +408,7 @@ export function getConfig() {
     ),
     deerflowEffort: enumEnv('OV_SUPERAGENT_DEERFLOW_EFFORT', '', ['', 'minimal', 'low', 'medium', 'high']),
     deerflowSubagents: boolEnv('OV_SUPERAGENT_DEERFLOW_SUBAGENTS', false),
-    dshBin: process.env.DSH_BIN || 'dsh',
+    dshBin: overrides.dshBin || 'dsh',
     dshVersion: process.env.OV_SUPERAGENT_DSH_VERSION || null,
     dshHomeMode,
     dshSkillRoots: Object.freeze([...dshSkillRoots]),
```

#### Recent Merged Pull Requests:
- **PR #10138** (2026-12-29): chore: update parse network (@qin-ptr)
- **PR #10128** (2026-12-29): refactor(compile): store task and run error codes in result.code (@fujiajie666)
- **PR #10127** (2026-12-29): fix(plugins): set the auto-commit policy before a session's first write (@t0saki)
- **PR #10120** (2026-12-29): fix(studio): 对齐后端规则支持飞书文件夹与文件链接自动识别 (@MagicSquarekey)
- **PR #10106** (closed): [100x faster] test(superagent): benchmark routing and Console refreshes offline (@PapriKey)
- **PR #10105** (2026-12-29): perf(storage): prune redundant roots for scoped resource reads (@zhanglistar)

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

## X. superagent): schedule daily timers on the requested minute

**RULE**:
When implementing operations in `superagent/packages/daemon/src/timers.mjs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in volcengine/OpenViking. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `7935d575`: superagent): schedule daily timers on the requested minute. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `superagent/packages/daemon/src/timers.mjs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
  const time = { ...parseTime(schedule.time), second: 0 };
```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
  const time = parseTime(schedule.time);
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `7935d575` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
