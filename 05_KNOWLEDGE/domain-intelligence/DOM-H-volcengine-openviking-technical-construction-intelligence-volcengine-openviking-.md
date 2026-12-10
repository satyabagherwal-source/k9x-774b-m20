# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: volcengine/OpenViking Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "volcengine/OpenViking",
  "source_url": "https://github.com/volcengine/OpenViking",
  "source_version": "974b641d",
  "license": "AGPL-3.0",
  "timestamp": "2026-12-10T07:43:14.712Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-volcengine-openviking",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [volcengine/OpenViking](https://github.com/volcengine/OpenViking) (Revision: `974b641d`).  
> **License**: AGPL-3.0 | **Timestamp**: `2026-12-10T07:43:14.712Z`  
> **Learning ID**: `learn-github-volcengine-openviking`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: I (Content & Information Intelligence), G (Architecture Intelligence), F (Design Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 62%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from volcengine/OpenViking:

# Forensic Learning Record (Deep Inspection): volcengine/OpenViking

> **Canonical Artifact**: `07_PROJECT_LEARNING/volcengine-openviking-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/volcengine/OpenViking](https://github.com/volcengine/OpenViking))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-10T07:43:13.047Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `volcengine/OpenViking`
- **Description**: Self-evolving Context Database for AI Agents. Unify Agent Memory, Knowledge RAG and Skills.
- **Primary Language / Ecosystem**: Python
- **Discovered Manifests / Configurations**: pyproject.toml, Cargo.toml, README.md, Dockerfile
- **Stars / Engagement**: 43459 stars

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
- **Issue #8944** (2026-12-08): **[Bug]: Gateway connection test returns `passed` for `/v1/models` responses over 1 MiB**
  *Symptoms*: ### Issue Origin  Observed or reproduced in a real environment  ### Bug Description  After #8905, the Gateway validates complete model catalogs up to 1 MiB. If a 2xx response is larger, the connection test returns `passed` without validating the catalog. Studio then shows the same success state as for a validated catalog. The original #6823 report includes a 1.37 MB catalog.  ### Steps to Reproduce  1. On upstream main at `2b68740`, configure a mocked OpenAI-compatible upstream with a test key. 2. Return HTTP 200 from `GET /v1/models` with a valid JSON catalog of 1,048,577 bytes (1 MiB + 1 byte). Use an otherwise equivalent 1,048,576-byte catalog as a control. 3. Call `POST /gateway/admin/upstreams/{id}/test` with `{}` and compare the `reason` values.  ### Expected Behavior  The 1 MiB control returns `passed`. For the oversized response, keep the existing model test available but indicate that the key could not be verified by the connection probe. Leave the read limit and 401/403 handling unchanged.  ### Actual Behavior  Both responses return `ok: true`, `status: 200`, and `reason: "passed"`. The oversized body is not parsed.  ### Minimal Reproducible Example  ```python  ```  ### Error Logs  ```shell  ```  ### OpenViking Version  Upstream main at 2b68740 (includes #8905)  ### Python Version  3.12.16  ### Operating System  Linux  ### Model Backend  _No response_  ### Additional Context  Reproduced locally through the real Gateway test endpoint with a mocked upstream. No live p

- **Issue #8887** (2026-12-04): **[Bug]: Codex memory plugin misses auto-commit when the first capture exceeds the token threshold**
  *Symptoms*: ### Issue Origin  Observed or reproduced in a real environment. The API sequence below uses synthetic messages.  ### Bug Description  The Codex memory plugin can miss the token-triggered commit for a new session when its first capture batch already exceeds the configured threshold. The batch is stored, but it stays in the live session and memory extraction has not started.  #8604 moved threshold commits from the plugin to the server. The shared capture flow appends messages before it sets the session's `auto_commit_policy`. The append checks the threshold before the policy exists, and the policy update saves the policy without checking the backlog. This affects sessions without a preconfigured policy and is easiest to observe with idle auto-commit disabled.  ### Steps to Reproduce  1. Start an OpenViking test server with `memory.session_auto_commit.enabled=false` and no `server.user_config_defaults.auto_commit_policy`. 2. Pick an unused session ID. Send a successful `POST /api/v1/sessions/{id}/messages/batch` with synthetic messages that make the returned `pending_tokens` greater than 1,000. This smaller threshold keeps the reproduction short. The plugin default is 100,000. 3. Send `PATCH /api/v1/sessions/{id}/config` with the policy below, matching the sequence used by the plugin. Check the session with `GET /api/v1/sessions/{id}` after allowing time for background work. Do not append another message or send an explicit commit before checking.  ```json {   "auto_commit_polic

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

### Incident Patch 1: `a5ccb222` (2026-12-09)
**Commit Message**: fix(langchain): merge parallel updates to openviking_captured_message_ids (#9143)

The OpenViking capture state declared openviking_captured_message_ids as a
plain channel with no reducer. When a parent agent runs several sub-agents in
the same step (parallel task tool calls), each sub-agent hands its final state
back to the parent as a Command update. Both of the other OpenViking state keys
are private and stay out of that update, so this key arrives more than once in
one superstep and LangGraph raises:

    InvalidUpdateError: At key 'openviking_captured_message_ids':
    Can receive only one value per step.

Give the key a per-scope union reducer. Delivered ids only grow, so merging is
safe, and the stored shape (dict[str, list[str]]) is unchanged.

Co-authored-by: liuxiahuiyi <[REDACTED_EMAIL]>

**File**: `integrations/frameworks/langchain/src/langchain_openviking/middleware.py` (modified, +12/-1)
```diff
@@ -81,10 +81,21 @@ class _PendingContext(TypedDict):
     parts: list[dict[str, Any]]
 
 
+def _merge_captured_message_ids(
+    current: dict[str, list[str]] | None, update: dict[str, list[str]] | None
+) -> dict[str, list[str]]:
+    # Delivery IDs only grow, so parallel updates (for example sub-agents that
+    # return their state to the same parent step) merge as a per-scope union.
+    merged = {scope: list(ids) for scope, ids in (current or {}).items()}
+    for scope, ids in (update or {}).items():
+        merged[scope] = sorted({*merged.get(scope, ()), *ids})
+    return merged
+
+
 class OpenVikingCaptureState(AgentState):
     # Persist delivery IDs in the host checkpointer, independently of message
     # retention, so a compacted tail is not recorded again after a restart.
-    openviking_captured_message_ids: dict[str, list[str]]
+    openviking_captured_message_ids: Annotated[dict[str, list[str]], _merge_captured_message_ids]
     # Recall is request-only, so keep the exact block separately and replay it
     # onto the same user message when the host rebuilds model-bound history.
     openviking_recall_ledger: Annotated[dict[str, dict[str, str]], PrivateStateAttr]
```

**File**: `integrations/frameworks/langchain/tests/unit/test_langchain_host_history.py` (modified, +110/-0)
```diff
@@ -342,3 +342,113 @@ async def capture(session_id, commit):
     assert not client.sessions[committed]
     assert not client.archives[pending]
     assert client.sessions[pending][0]["parts"][0]["text"] == pending
+
+
+class _ParallelToolCalls:
+    """Chat model whose first turn calls two tools in the same graph step."""
+
+    @staticmethod
+    def build():
+        from langchain_core.language_models.chat_models import BaseChatModel
+        from langchain_core.outputs import ChatGeneration, ChatResult
+
+        class Model(BaseChatModel):
+            @property
+            def _llm_type(self):
+                return "parallel-tool-calls"
+
+            def bind_tools(self, tools, **kwargs):
+                return self
+
+            def _generate(self, messages, stop=None, run_manager=None, **kwargs):
+                if messages[-1].type == "tool":
+                    reply = AIMessage(content="done")
+                else:
+                    reply = AIMessage(
+                        content="",
+                        tool_calls=[
+                            {"name": "first_worker", "args": {}, "id": "call-first"},
+                            {"name": "second_worker", "args": {}, "id": "call-second"},
+                        ],
+                    )
+                return ChatResult(generations=[ChatGeneration(message=reply)])
+
+        return Model()
+
+
+def _worker_tool(name, delivered):
+    from langchain.tools import ToolRuntime
+    from langchain_core.messages import ToolMessage
+    from langchain_core.tools import tool
+    from langgraph.types import Command
+
+    @tool(name)
+    def worker(runtime: ToolRuntime) -> Command:
+        """Return the state a finished sub-agent hands back to its parent."""
+        return Command(
+            update={
+                "openviking_captured_message_ids": delivered,
+                "messages": [
+                    ToolMessage(content=f"{name} done", tool_call_id=runtime.tool_call_id)
+                ],
+            }
+        )
+
+    return worker
+
+
+@pytest.mark.parametrize("asynchronous", [False, True])
+@pytest.mark.asyncio
+async def test_parallel_state_updates_merge_captured_message_ids(asynchronous):
+    from langchain.agents import create_agent
+
+    agent = create_agent(
+        _ParallelToolCalls.build(),
+        tools=[
+            _worker_tool("first_worker", {"scope-a": ["a1", "a2"], "shared": ["s1"]}),
+            _worker_tool("second_worker", {"scope-b": ["b1"], "shared": ["s2", "s1"]}),
+        ],
+        middleware=[
+            OpenVikingContextMiddleware(
+                client=InMemoryOpenVikingClient(), capture_on_after_agent=False
+            )
+        ],
+    )
+    inputs = {"messages": [HumanMessage(content="run both workers")]}
+    config = {"configurable": {"thread_id": "parallel-workers"}}
+
+    state = await agent.ainvoke(inputs, config) if asynchronous else agent.invoke(inputs, config)
+
+    assert state["openviking_captured_message_ids"] == {
+        "scope-a": ["a1", "a2"],
+        "scope-b": ["b1"],
+        "shared": ["s1", "s2"],
+    }
+
+
+@pytest.mark.parametrize("asynchronous", [False, True])
+@pytest.mark.asyncio
+async def test_captured_message_ids_accumulate_across_turns_without_parallel_updates(
+    asynchronous,
+):
+    from langchain.agents import create_agent
+    from langgraph.checkpoint.memory import InMemorySaver
+
+    agent = create_agent(
+        FakeListChatModel(responses=["first", "second", "third"]),
+        middleware=[OpenVikingContextMiddleware(client=NoContextClient())],
+        checkpointer=InMemorySaver(),
+    )
+    config = {"configurable": {"thread_id": "sequential-turns"}}
+    seen = []
+
+    for text in ["one", "two", "three"]:
+        inputs = {"messages": [HumanMessage(content=text)]}
+        state = (
+            await agent.ainvoke(inputs, config) if asynchronous else agent.invoke(inputs, config)
+        )
+        (ids,) = state["openviking_captured_message_ids"].values()
+        seen.append(set(ids))
+
+    assert [len(ids) for ids in seen] == [2, 4, 6]
+    assert seen[0] < seen[1] < seen[2], "delivered ids only grow and are never replayed"
```

---

### Incident Patch 2: `28331b2f` (2026-12-10)
**Commit Message**: fix(benchmark): remove hardcoded gateway token and fix deprecated auth docs (#6815)

* fix(benchmark): remove hardcoded gateway token and fix deprecated auth docs

* fix: address the comment

---------

Co-authored-by: finn <[REDACTED_EMAIL]>

**File**: `benchmark/locomo/README.md` (modified, +6/-13)
```diff
@@ -33,22 +33,15 @@ benchmark/locomo/
 ## VikingBot 评测流程
 
 ### 前置配置说明
-- vikingbot评测须确保 OpenViking 服务端已配置 root_api_key，即开启多租户模式。每个sample数据都会使用sample_id如`conv-26`作为user_id，存储在OpenViking中。
-```json
-{
-  "server": {
-    "root_api_key": "your-key"
-  }
-}
-```
+- VikingBot 评测使用 OpenViking API key 认证。首次运行一键脚本时，preflight 会交互式选择 `ov.conf` 配置文件并初始化 API key，初始化成功后自动同步配置到 `ov.conf`。
+- API key 优先读取 `bot.ov_server.api_key`（`ov.conf`），其次 `ovcli.conf.api_key`；preflight 校验通过后同步到 `bot.ov_server.api_key` 持久化。User key 绑定 account/user 身份，所有 sample 共用同一 user（不再按 sample 创建独立 user），仍以 `sample_id` 作为 `peer_id` 隔离记忆。
+- 首次运行若未配置 User key，preflight 会用 `server.root_api_key`（`ov.conf`）自动初始化 default User key（account=default, user=default）。
 - OpenViking数据导入account会优先使用`ovcli.conf`中的account值，若未配置默认使用`default`；
-- vikingbot必须配置OpenViking 的root级别API KEY，默认使用上述的server.root_api_key，也可单独配置；
 - vikingbot查询数据account默认为`default`，如更改必须与导入OpenViking的account一致，即`ovcli.conf`中的account值，可通过`ov.conf`如下配置：
 ```json
 {
   "bot": {
     "ov_server": {
-      "root_api_key": "your-root-key",
       "account_id": "默认default，必须和ovcli.conf中的account_id一致"
     }
   }
@@ -217,7 +210,7 @@ bash run_full_eval.sh --sample 0           # 只处理第 0 个 sample
 |------|------|---------------------------|
 | `INPUT_FILE` | 输入数据文件路径 | `../data/locomo10.json`   |
 | `RESULT_DIR` | 结果输出目录 | `./result`                |
-| `GATEWAY_TOKEN` | OpenClaw Gateway Token | 需要设置为实际 openclaw 网关 token |
+| `GATEWAY_TOKEN` | OpenClaw Gateway Token | 通过 `OPENCLAW_GATEWAY_TOKEN` 环境变量设置 |
 
 ### 分步使用说明
 
@@ -430,7 +423,7 @@ A: 使用 `--force-ingest`（导入）或删除结果 CSV 文件。
 A: 增加 `--threads`（run_eval.py）或 `--parallel`（其他脚本）参数值。
 
 ### Q: 评测效果低，怎么排查 OpenViking 导入与评测查询的 account/user 是否一致？
-A: 先核对三处是否对齐：`ovcli.conf.account`（导入 account）、`ov.conf.bot.ov_server.account_id`（Vikingbot 查询 account）、评测脚本使用的 user（Vikingbot 按 `sample_id`，OpenClaw 默认 `eval-1`）。这几项不一致时，常见现象是“导入看起来成功，但评测回答质量明显下降或查不到上下文”。
+A: 先核对三处是否对齐：`ovcli.conf.account`（导入 account）、`ov.conf.bot.ov_server.account_id`（Vikingbot 查询 account）、评测脚本使用的 user（Vikingbot 在 API key 模式下由 User key 绑定 account/user 身份，所有 sample 共用同一 user（不再按 sample 创建独立 user，仍以 `sample_id` 作为 `peer_id` 隔离记忆）；OpenClaw 默认 `eval-1`）。这几项不一致时，常见现象是"导入看起来成功，但评测回答质量明显下降或查不到上下文"。
 
 ---
 
@@ -499,7 +492,7 @@ grep -i "error" result/qa_results.csv
    - `server.host` / `server.port`
 3. 跑 Vikingbot 脚本时留意 preflight 日志里打印的 `account` 和 `OpenViking URL`，确认和你配置里看到的一致。
 4. 记住查询侧是谁在查：
-   - Vikingbot 评测默认用 `sample_id` 当 user。
+   - Vikingbot 评测在 API key 模式下由 User key 绑定 account/user 身份，所有 sample 共用同一 user（不再按 sample 创建独立 user，仍以 `sample_id` 作为 `peer_id` 隔离记忆）。
    - OpenClaw QA 默认是 `--user eval-1 --agent-id locomo-eval`。
    - 你如果改过 OpenClaw 的 `--user` 或 `--agent-id`，要保证 ingest 和 qa 两边用的是同一套值。
 
```

**File**: `benchmark/locomo/openclaw/run_full_eval.sh` (modified, +5/-1)
```diff
@@ -19,7 +19,11 @@ SCRIPT_DIR="$(cd "$(dirname "$0")" && pwd)"
 INPUT_FILE="$SCRIPT_DIR/../data/locomo10.json"
 RESULT_DIR="$SCRIPT_DIR/result"
 OUTPUT_CSV="$RESULT_DIR/qa_results.csv"
-GATEWAY_TOKEN="90f2d2dc2f7b4d50cb943d3d3345e667bb3e9bcb7ec3a1fb"
+GATEWAY_TOKEN="${OPENCLAW_GATEWAY_TOKEN:-}"
+if [ -z "$GATEWAY_TOKEN" ]; then
+    echo "错误: 请设置 OPENCLAW_GATEWAY_TOKEN 环境变量" >&2
+    exit 1
+fi
 
 
 # 解析参数
```

---

### Incident Patch 3: `51d2de4b` (2026-12-09)
**Commit Message**: feat(frontend): bundle agentic-ui and prepare @openviking/react@0.5.0 release (#9157)

* feat(frontend): bundle agentic-ui and prepare @openviking/react@0.5.0 release

* Fix viewer asset packaging and host notification handling

* Keep provider within frontend lint limits

**File**: `frontend/.changeset/react-stable-release.json` (modified, +1/-1)
```diff
@@ -1,3 +1,3 @@
 {
-  "version": "0.4.0"
+  "version": "0.5.0"
 }
```

**File**: `frontend/.gitignore` (modified, +1/-0)
```diff
@@ -12,3 +12,4 @@ doc_build/
 .rspress-cache/
 *.tsbuildinfo
 *.tgz
+!packages/agentic-ui/vendor/xlsx-0.20.3.tgz
```

**File**: `frontend/.prettierignore` (modified, +1/-0)
```diff
@@ -4,3 +4,4 @@ doc_build/
 .rspress/
 .rspress-cache/
 package-lock.json
+packages/agentic-ui/
```

**File**: `frontend/README.md` (modified, +8/-0)
```diff
@@ -33,14 +33,22 @@ npm test             # Build the library, then run the Node tests, including the
 npm run build        # Build the library and the static docs
 npm run preview      # Serve the built docs at /ui/
 npm run changeset    # Add a release note for @openviking/react
+npm run pack:react   # Build and pack @openviking/react from an isolated staging directory (dist-only manifest)
+npm run publish:react # Build and publish @openviking/react from an isolated staging directory (dist-only manifest)
 ```
 
+Workspace consumers in this monorepo (such as Console and Workbench with EdenX `experiments.sourceBuild: true` and TypeScript `customConditions: ["source"]`) resolve `@openviking/react` directly to `packages/react/src/` via the `source` export condition and `**/*.less` side-effect declaration. Published npm tarballs and registry metadata strictly follow the `dist/` contract without `src/`, `source` conditions, or `**/*.less` — always pack or publish via `pack:release` / `publish:release` (or `pack:react` / `publish:react`), which stage a clean manifest in a temporary directory without mutating the working tree. Do not run bare `npm publish` directly from `packages/react`.
+
 `dev`, `lint`, `lint:fix`, `typecheck`, `test` and `build` run `npm run build:lib` first, so the docs and the tests consume the library's built output. `npm run check` is an alias for `lint`, and `npm run` lists every script. The library is built into `packages/react/dist/` and the docs into `docs/doc_build/`.
 
 The Node test runner limits each test process to 512 MiB of V8 old space and 16 MiB per semi-space, with at most four test files running concurrently. A separate parent timer stops the test process tree after five minutes (exit code 124), including synchronously blocked workers. On macOS/Linux it kills the isolated process group; on Windows it uses `taskkill /T /F`. Interrupts also stop the test tree. These are test execution guards, not a total RSS limit.
 
 After `npm run build:lib`, run selected tests with `node scripts/test.mjs packages/react/test/viking-bot-directory-errors.test.mjs`. Keep DOM identity and absence assertions boolean, for example `assert.equal(document.activeElement === trigger, true)`: Node's assertion diff can deeply inspect jsdom and React references when DOM objects are passed directly. Simulated user clicks that test focus restoration must call `focus()` before `click()`.
 
+For translation tests, initialize i18next through `@openviking/react/i18n` for public SDK entries or through [the private test helper](packages/react/test/helpers/internal-i18n.mjs) for hooks built by the test runner. Use `changeLanguage` inside React `act` for mounted views. The `locale` prop still controls formatting and layout.
+
+The collapsed notification count uses explicit English `_one` and `_other` forms. A host that overrides only the base key leaves both forms in effect; to customize the English count label, override the two plural forms and keep the `{count}` placeholder.
+
 Pass files, directories or quoted globs after `--` to limit formatting and lint rules; type checking always covers the whole configured projects:
 
 ```bash
```

**File**: `frontend/docs/docs/en/components/file-preview.mdx` (modified, +4/-8)
```diff
@@ -10,11 +10,7 @@ A tabbed file preview that renders each file by its format, with a path breadcru
 
 ## Import
 
-FilePreview renders the body with FileViewer from the optional peer `@ark-design/ui`. Install a version that satisfies `>=0.0.0-beta.7`, using the `beta` tag or an exact version. It declares `@arco-design/web-react`, `three` and `@types/three` as required peers, so install them too:
-
-```bash
-npm install @ark-design/ui@beta @arco-design/web-react three@^0.180.0 @types/three@^0.180.0
-```
+FilePreview bundles the built-in FileViewer component and requires no optional `@ark-design/ui` peer dependency:
 
 ```tsx
 import { FilePreview } from '@openviking/react/components/file-preview';
@@ -424,12 +420,12 @@ If the user confirms discarding a draft, `setActiveTab` resumes the switch. Befo
 - Directory tabs: summaries are read-only and have no `editing`; with only one level, the level switch is hidden.
 - Two kinds of `levels`: a file tab's `levels` appear as a button group below the path row, each level may supply its own `editing`, and the callback is `onLevelChange`; a directory tab's `levels` appear as underlined tabs below the header row, and the callback is `onActiveLevelChange`.
 - Keyboard: the tab row and a directory tab's level switch respond to the arrow keys, Home and End; every tab is disabled while a save runs.
-- Exports: the component and its types come from `@openviking/react/components/file-preview`, and the package root does not export `FilePreview`; `FileViewerResource`, `ViewerHandle`, `ConfirmSlotProps` and `DownloadSlotProps` come from `@ark-design/ui/file-viewer/core`.
+- Exports: the component and its types (`FileViewerResource`, `ViewerHandle`, `ConfirmSlotProps`, `DownloadSlotProps`, etc.) come from `@openviking/react/components/file-preview`, and the package root does not export `FilePreview`.
 
 ### Content and formats
 
 - Binary content: pass PDF, Office documents and images through `source.file` or `source.url`, and do not decode them into a string for `content`.
-- Supported formats: Markdown, code, JSON and JSONL, plain text, HTML, diff and patch, CSV, TSV, XLSX, PDF, DOCX, PPTX, images, video, and MP3 and WAV audio; CAD and 3D models are not included. The exact extensions follow the FileViewer renderers in `@ark-design/ui`.
+- Supported formats: Markdown, code, JSON and JSONL, plain text, HTML, diff and patch, CSV, TSV, XLSX, PDF, DOCX, PPTX, images, video, and MP3 and WAV audio; CAD and 3D models are not included. The exact extensions follow the built-in FileViewer renderers.
 - Images and video: they render with native browser elements, recognized by extension (png, jpg, jpeg, gif, webp, avif, bmp, ico, svg; mp4, webm, mov), `fileType` or MIME type, so what displays depends on the browser.
 - Limits of images and video: they have no source view and cannot be edited; audio (mp3, wav) is played by FileViewer.
 - Image display: images are centered and scaled to fit, show their original pixel size at the bottom right and open enlarged in a dialog on click; video uses the native controls and does not autoplay.
@@ -545,7 +541,7 @@ To adjust only this component, override `--ov-ui-file-preview-*` on its root:
 | `--ov-ui-radius`                    | Corner radius of breadcrumb menu items             | `6px`                         |
 | `--ov-ui-font-mono`                 | Font of the path and the editor                    | `ui-monospace, monospace`     |
 
-The body is rendered by `@ark-design/ui`, and its colors mostly come from Arco's `--color-*` and `--primary-*` variables. Load an Arco color theme at your app entry, such as `@ark-design/ui/styles/aml-theme.css` or `@arco-design/web-react/dist/css/arco.css`; without one the variables have no value and the body's color styles do not apply. In dark mode also set `arco-theme="dark"` on `<body>`, together with `.dark` on `<html>`.
+The body is rendered by the built-in FileViewer, and its colors mostly come from Arco's `--color-*` and `--primary-*` variables. Load an Arco color theme at your app entry, such as `@ark-design/ui/styles/aml-theme.css` or `@arco-design/web-react/dist/css/arco.css`; without one the variables have no value and the body's color styles do not apply. In dark mode also set `arco-theme="dark"` on `<body>`, together with `.dark` on `<html>`.
 
 ## Analytics
 
```

**File**: `frontend/docs/docs/en/components/file-tree.mdx` (modified, +2/-1)
```diff
@@ -48,7 +48,7 @@ Switch the trailing position and scroll horizontally to compare the pinned and s
 | selectedIds             | Controlled multiple row selection; takes precedence over selectedId                                                                         | `readonly string[]`                                    | -                                             |
 | renderRowLeading        | Content between the toggle and icon                                                                                                         | `(row: FileTreeEntryRow) => ReactNode`                 | -                                             |
 | rootOrder               | Order of root directories; `'context'` sorts them as `user`, `session`, `agent`, `resources`, with other directories after them             | `'input' \| 'context'`                                 | `'input'`                                     |
-| rowTrailingPosition     | Pins trailing content to the visible right edge or scrolls it with the full row                                                             | `'row-end' \| 'viewport-end'`                          | `'viewport-end'`                              |
+| rowTrailingPosition     | Controls trailing content placement and horizontal scrolling for long names                                                                 | `'row-end' \| 'viewport-end' \| 'viewport-end-scroll'` | `'viewport-end'`                              |
 | isReady                 | Whether the first load has finished; when `false`, `loadingFallback` is shown instead of the rows                                           | `boolean`                                              | `true`                                        |
 | loadingFallback         | Shown during the first load; falls back to `labels.loading`                                                                                 | `ReactNode`                                            | -                                             |
 | errorFallback           | Shown when the whole tree fails to load, usually with a title and a retry entry; falls back to the `message` of the error row               | `ReactNode`                                            | -                                             |
@@ -343,6 +343,7 @@ treeRef.current?.scrollToRow('resources', { block: 'center' });
 - The root element is `100%` tall and scrolls its content internally, so give its container a height.
 - The panel and sticky trailing area share `--ov-ui-color-bg-1` in both light and dark themes. On hover or selection, the trailing area follows the row background.
 - Rows fit the visible width by default. Long names truncate before trailing icons and reveal the full text on hover. With `rowTrailingPosition="row-end"`, names render in full and the container scrolls sideways.
+- With `rowTrailingPosition="viewport-end-scroll"`, long names scroll horizontally and trailing content stays pinned to the tree's visible right edge. Text fades where it runs underneath the pinned area.
 - Descriptions are at most 200px wide and truncate beyond that, so a long description does not stretch the row.
 - Chromium browsers use the same scrollbar styling on every platform. Overflow reserves 12px of space for an 8px rounded thumb, with native macOS light and dark colors. Hovering the scrollbar reveals its track and border; hovering the thumb darkens it in light mode and lightens it in dark mode.
 - `rowTrailingPosition` defaults to `'viewport-end'`, keeping `renderRowTrailing` content at the visible right edge during horizontal scrolling. Set it to `'row-end'` to place the content after level markers at the full row end and scroll it with the row.
```

**File**: `frontend/docs/docs/en/components/viking-bot.mdx` (modified, +12/-14)
```diff
@@ -15,13 +15,9 @@ import { VikingBot } from '@openviking/react/components/viking-bot';
 import '@openviking/react/components/viking-bot/style.css';
 ```
 
-The style entry already contains the theme baseline and the `@ark-design/ui` styles the view uses, so it can be imported on its own.
+The style entry already contains the theme baseline and the built-in Agentic UI styles the view uses, so it can be imported on its own.
 
-The message list and composer are rendered by `@ark-design/ui`. It is an optional peer dependency that is not installed with `@openviking/react`, so install version `0.0.0-beta.7` or later in your app:
-
-```bash
-npm install @ark-design/ui@0.0.0-beta.7
-```
+The message list and composer use the built-in Agentic UI components bundled with `@openviking/react`, so no separate `@ark-design/ui` peer dependency is required.
 
 If you only need the pending-interaction area, import `VikingBotInteraction` from the `interaction` subpath; the style entry is the same:
 
@@ -68,7 +64,7 @@ Reference tags in the composer show the full URI, so files with the same name st
 
 When sending with references, the host organizes the references and the user's question into one prompt for the model, in the same format as the Volcengine console: an opening instruction, each file or directory under `### 引用资料`, and the user's text as typed under `### 用户问题`.
 
-The user message bubble shows the prompt exactly as sent to the model. It does not split the prompt back into a question and reference tags; only the surrounding whitespace is trimmed, and attachments still appear as tags. Users therefore see what the model received.
+The Console shows the user's original question in the message bubble and when copying, with the selected resources displayed separately above it. The complete prompt remains available for model requests and history storage. Hosts can use `displayText` and `references` to provide the same presentation.
 
 ### Pending interaction
 
@@ -166,6 +162,7 @@ When host content fails to render, the component shows the default fallback: an
 | id            | Unique identifier of the message                                                                                                                         | `string`                                                                            | Required |
 | role          | Message role; `system` renders as a notice and `tool` is for standalone tool blocks                                                                      | `'user' \| 'assistant' \| 'system' \| 'tool'`                                       | Required |
 | parts         | Content of the message, made of parts                                                                                                                    | `readonly VikingBotMessagePart[]`                                                   | Required |
+| references    | Selected resources displayed separately above the user query bubble; original `parts` are retained                                                       | `readonly VikingBotReference[]`                                                     | -        |
 | turnId        | Turn identifier; adjacent assistant messages whose `turnId` is equal, or missing on either one, are shown merged as one turn                             | `string`                                                                            | -        |
 | createdAt     | Creation time as an ISO string; shown on hover or focus for user messages and for the last assistant reply with text in each turn, formatted by `locale` | `string`                                                                            | -        |
 | streaming     | Whether the assistant message is still being generated; a loading bubble shows when `true` and there are no parts                                        | `boolean`                                                                           | -        |
@@ -194,11 +191,12 @@ Each part in `VikingBotMessage.parts` is told apart by `type`, and `VikingBotMes
 
 ### VikingBotTextPart
 
-| Property | Description                                                                       | Type                    | Default      |
-| -------- | --------------------------------------------------------------------------------- | ----------------------- | ------------ |
-| type     | Part type                                                                         | `'text'`                | Required     |
-| text     | Text content                                                                      | `string`                | Required     |
-| format   | Text format: `'markdown'` renders Markdown and `'plain'` shows the text literally | `'plain' \| 'markdown'` | `'markdown'` |
+| Property    | Description                                                                       | Type                    | Default      |
+| ----------- | ---------------------------------------
```

**File**: `frontend/docs/docs/en/guide/changelog.md` (modified, +31/-0)
```diff
@@ -5,6 +5,37 @@
 Changes in stable releases of `@openviking/react`.
 
 <details className="ov-release-notes__group" name="ov-release-minors" open>
+<summary>0.5.x</summary>
+
+### 0.5.0
+
+**Minor Changes**
+
+- Bundle built-in Agentic UI components for FilePreview and VikingBot and remove the optional `@ark-design/ui` peer dependency. Replace Arco Design Notification usage with the shared stacked notification component, defer VikingBot citation popover portals until the trigger mounts for SSR safety, keep session ID copying available in read-only session history, and scope command suggestion Escape handling to the console trigger and panel.
+
+- Include PDFium and Noto font licenses in the npm package and restore missing viewer assets during incremental builds. Host errors now appear in the default task stack, and updating the request error callback preserves the SDK client.
+
+- Use single braces for translation variables, such as `{name}`, including in translations supplied through `initI18n` or `addResourceBundle`. The collapsed notification now shows the actual count.
+
+**Patch Changes**
+
+- Show the original user query when rendering and copying Console messages while retaining the complete model prompt and displaying resource references separately. Restore the source selector's bottom border, spacing and primary text color, retain native activation checkbox styling, and close the file preview menu when clicking outside.
+
+- Load the terminal when first selected and preserve its draft and history when switching modes.
+
+- Keep File Browser dashboard indicators aligned at the visible right edge while long names scroll horizontally. Fade names where they pass under the pinned indicators.
+
+- Allow FileBrowser hosts to render metadata beside the preview footer's existing details, using the selected resource's server-reported expiry when available.
+
+- Let file tree directory descriptions use the available width when trailing controls are pinned to the viewport edge.
+
+- Clarify the file search mode and agent setup labels, and make the English search hints and copy button easier to scan.
+
+- Expose a standalone stylesheet for stacked notifications.
+
+</details>
+
+<details className="ov-release-notes__group" name="ov-release-minors">
 <summary>0.4.x</summary>
 
 ### 0.4.0
```

#### Recent Merged Pull Requests:
- **PR #9215** (2026-12-10): fix(superagent): clarify message decisions and improve trace navigation in Console (@PapriKey)
- **PR #9212** (2026-12-10): docs(superagent): update SuperAgent maintainers in CONTRIBUTING (@krsish)
- **PR #9210** (2026-12-10): fix(superagent): list DingTalk in the setup banner (@krsish)
- **PR #9206** (2026-12-10): docs(bot): credit nanobot as a design inspiration (@yeshion23333)
- **PR #9204** (2026-12-10): docs(superagent): link README to openviking.ai/superagent, add README_CN section (@krsish)
- **PR #9203** (2026-12-10): test(accounts): 精简 #9165 批量恢复单测至既有契约测试 (@qin-ptr)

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

## X. langchain): merge parallel updates to openviking_captured_message_ids

**RULE**:
When implementing operations in `integrations/frameworks/langchain/src/langchain_openviking/middleware.py`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in volcengine/OpenViking. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `a5ccb222`: langchain): merge parallel updates to openviking_captured_message_ids. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `integrations/frameworks/langchain/src/langchain_openviking/middleware.py`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
def _merge_captured_message_ids(
    current: dict[str, list[str]] | None, update: dict[str, list[str]] | None
) -> dict[str, list[str]]:
    # Delivery IDs only grow, so parallel updates (for example sub-agents that
    # return their state to the same parent step) merge as a per-scope union.
    merged = {scope: list(ids) for scope, ids in (current or {}).items()}
    for scope, ids in (update or {}).items():
        merged[scope] = sorted({*merged.get(scope, ()), *ids})
    return merged


    openviking_captured_message_ids: Annotated[dict[str, list[str]], _merge_captured_message_ids]
```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
    openviking_captured_message_ids: dict[str, list[str]]
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `a5ccb222` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
