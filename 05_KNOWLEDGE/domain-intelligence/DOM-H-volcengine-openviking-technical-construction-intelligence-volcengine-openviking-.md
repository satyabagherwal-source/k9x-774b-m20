# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: volcengine/OpenViking Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "volcengine/OpenViking",
  "source_url": "https://github.com/volcengine/OpenViking",
  "source_version": "e93e6393",
  "license": "AGPL-3.0",
  "timestamp": "2026-12-19T06:58:22.099Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-volcengine-openviking",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [volcengine/OpenViking](https://github.com/volcengine/OpenViking) (Revision: `e93e6393`).  
> **License**: AGPL-3.0 | **Timestamp**: `2026-12-19T06:58:22.099Z`  
> **Learning ID**: `learn-github-volcengine-openviking`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), F (Design Intelligence), M (Feedback & Evolution Intelligence), K (Quality & Verification Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 77%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from volcengine/OpenViking:

# Forensic Learning Record (Deep Inspection): volcengine/OpenViking

> **Canonical Artifact**: `07_PROJECT_LEARNING/volcengine-openviking-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/volcengine/OpenViking](https://github.com/volcengine/OpenViking))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-19T06:58:19.366Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `volcengine/OpenViking`
- **Description**: Self-evolving Context Database for AI Agents. Unify Agent Memory, Knowledge RAG and Skills.
- **Primary Language / Ecosystem**: Python
- **Discovered Manifests / Configurations**: pyproject.toml, Cargo.toml, README.md, Dockerfile
- **Stars / Engagement**: 43846 stars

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
- **Issue #9368** (2026-12-15): **MCP: list tool description quotes the root URI (defaults to "viking://") — gateway validators silently drop the tool**
  *Symptoms*: ### Issue Origin  Observed or reproduced in a real environment  ### Bug Description  The `list` tool's description (as served by `tools/list` on the MCP endpoint) quotes the root URI:  ``` uri: File or directory URI; defaults to "viking://" like tree and glob. ```  MCP gateways commonly screen federated tool descriptions for injection patterns before admitting them to their catalog. IBM ContextForge (mcp-context-forge) v1.1.0 rejects any quoted string containing `//` — its polyglot pattern `['"].*//['"]` in `SecurityValidator.sanitize_display_text` treats a `//` inside quotes as a JS line-comment polyglot marker. So when OpenViking is federated into such a gateway, the `list` tool is **silently skipped**: 27 of the 28 tools federate, `list` is absent from the gateway catalog, and the rejection reason is only visible in the gateway's refresh `validationErrors`.  Every other OpenViking tool mentions `viking://` unquoted and passes validation — `list` is the only casualty, but it is the primary paginated directory-listing tool (`offset` / `limit` / `sort_by` / `sort_order`), so `viking://` navigation is degraded for any agent reaching OpenViking through an affected gateway.  ### Steps to Reproduce  1. Deploy OpenViking server v0.5.9 (MCP endpoint /mcp). 2. Register it as an upstream MCP server in IBM ContextForge (mcp-context-forge) v1.1.0 (STREAMABLEHTTP), or use any gateway that applies strict polyglot-injection screening to tool descriptions. 3. Trigger tool federation / refr

- **Issue #9280** (2026-12-11): **[Bug]: Startup aborts with AGFSInternalError when pathlock probes a legacy sidecar under a regular file**
  *Symptoms*: ### Issue Origin  Observed or reproduced in a real environment  ### Bug Description  After building the server from source and starting it (`docker compose up`), the ASGI startup fails during system-asset reconciliation. The filesystem pathlock provider probes the legacy in-directory token `<target>/.path.ovlock`. When `<target>` is a regular file (here `_system/system_assets_manifest.json`), localfs `read()` returns `ENOTDIR` as a generic plugin error, which propagates as `PathLockError::Io` → `AGFSInternalError` and aborts startup. The container then restart-loops because of `restart: unless-stopped`.  This is a regression from `52dc8cee4` ("perf(localfs): remove redundant metadata check from file reads"). Previously `read()` ran `fs::metadata(...).map_err(|_| Error::NotFound(...))`, so `ENOTDIR` was treated as an absent token.  ### Steps to Reproduce  1. Checkout `92241fbee`. 2. Use a workspace where `_system/system_assets_manifest.json` already exists as    a regular file (created by any normal earlier run), with the default    pathlock provider (`filesystem`). 3. Start the server, e.g. `docker compose up --build -d` (or `openviking-server`). 4. Startup crashes; the container restart-loops.  ### Expected Behavior  The server starts and `/health` returns `{"status":"ok","healthy":true}`.  ### Actual Behavior  Startup aborts with `AGFSInternalError`; the process exits before becoming healthy:  ``` openviking.pyagfs.exceptions.AGFSInternalError: lock I/O error: failed to rea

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

### Incident Patch 1: `2e3a9e7c` (2026-12-18)
**Commit Message**: fix(compile): keep task and run statuses consistent on failure (#9545)

* fix(compile): finalize run history when external task cleanup fails

* fix(compile): record failed runs without rolling back output during cleanup fallback

* fix(compile): keep task failure independent of run history writes

**File**: `openviking/service/compile/targets.py` (modified, +14/-0)
```diff
@@ -1013,6 +1013,20 @@ async def get_run(
         runs = await self._store.list_runs(account_id, owner_user_id, compile_name, task_id=task_id)
         return runs[0] if runs else None
 
+    async def record_run_failure(self, task: TaskRecord, message: str) -> None:
+        """Save the sanitized error for a running named compile without restoring its output."""
+        name = self._compile_name(task)
+        if not name:
+            return
+        await self._store.update_run(
+            task.account_id,
+            self._owner_user_id(task),
+            name,
+            task.task_id,
+            {"status": "failed", "finished_at": time.time(), "error": message},
+            expected={"status": "running"},
+        )
+
     async def cancel_queued_run(self, task: TaskRecord) -> None:
         meta = (task.meta.get("request") or {}).get("compile") or {}
         name, owner = meta.get("compile_name"), meta.get("owner_user_id")
```

**File**: `openviking/service/external_task/service.py` (modified, +18/-9)
```diff
@@ -470,24 +470,33 @@ def is_recoverable_delivery_error(error: BaseException) -> bool:
     async def settle_failed(
         self, task_id: str, account_id: str, user_id: str, failure: BaseException
     ) -> bool:
-        """Persist a terminal compile failure so its delivery can be ACKed."""
+        """Record an escaped Compile failure in history and Task without retrying cleanup."""
         tracker = get_task_tracker()
         try:
-            task = await tracker.get(task_id, account_id=account_id, user_id=user_id)
+            task = await tracker.get_durable_task(task_id, account_id=account_id, user_id=user_id)
             if task is None:
                 return True
             if task.task_type != "compile":
                 return False  # keep connector deliveries on their existing path
             if task.is_terminal() or task.result is not None or task.error is not None:
                 return True
+            # Cleanup can fail with a different error from the original submission.
+            original = task.auth.get("external_cleanup_failure") or {}
+            code = original.get("code") or getattr(failure, "code", None) or "INTERNAL"
+            message = sanitize_error(
+                original.get("message") or str(failure) or type(failure).__name__
+            )
+            lifecycle = getattr(self._providers.get("compile"), "lifecycle", None)
+            if lifecycle is not None:
+                try:
+                    await lifecycle.record_run_failure(task, message)
+                except Exception as exc:
+                    logger.warning(
+                        "Failed to update Compile run history",
+                        extra={"task_id": task_id, "error_type": type(exc).__name__},
+                    )
             await tracker.fail(
-                task_id,
-                self._format_error(
-                    getattr(failure, "code", None) or "INTERNAL",
-                    sanitize_error(str(failure) or type(failure).__name__),
-                ),
-                account_id=account_id,
-                user_id=user_id,
+                task_id, self._format_error(code, message), account_id=account_id, user_id=user_id
             )
             return True
         except Exception:
```

**File**: `tests/service/test_compile_configuration_lifecycle.py` (modified, +11/-3)
```diff
@@ -1315,7 +1315,7 @@ async def test_unsuccessful_runs_preserve_baseline_and_redact_persisted_errors(
         (None, "UNAUTHENTICATED"),
     ],
 )
-@pytest.mark.parametrize("reentry", ["none", "before_cancel", "during_finish"])
+@pytest.mark.parametrize("reentry", ["none", "before_cancel", "during_finish", "cleanup_failure"])
 async def test_runtime_auth_rejection_finishes_run_without_resubmission(
     setup, registered, monkeypatch, tmp_path, http_status, code, reentry
 ):
@@ -1361,7 +1361,7 @@ async def test_runtime_auth_rejection_finishes_run_without_resubmission(
                 **owner,
             )
             failure = None
-        if reentry != "none":
+        if reentry in {"before_cancel", "during_finish"}:
             method = "on_cancel" if reentry == "before_cancel" else "on_finish"
             with monkeypatch.context() as interruption:
                 interruption.setattr(
@@ -1388,14 +1388,22 @@ async def test_runtime_auth_rejection_finishes_run_without_resubmission(
             provider = restarted
             external.register(provider)
             failure = None
-        await external.cancel_recovered(task.task_id, failure=failure, **owner)
+        if reentry == "cleanup_failure":
+            provider.on_cancel = AsyncMock(side_effect=ValueError("cleanup failed"))
+            with pytest.raises(ValueError, match="cleanup failed") as cleanup:
+                await external.cancel_recovered(task.task_id, failure=failure, **owner)
+            assert await external.settle_failed(task.task_id, failure=cleanup.value, **owner)
+            setup.fs.restore.assert_not_awaited()
+        else:
+            await external.cancel_recovered(task.task_id, failure=failure, **owner)
         submit.assert_not_awaited()
         cancel.assert_not_awaited()
         assert request.await_count == 1
         durable = await tracker.get(task.task_id, **owner)
         run = await setup.store.get_run("acme", "alice", name, task.task_id)
         assert durable is not None and run is not None
         assert durable.status is TaskStatus.FAILED and run["status"] == "failed"
+        assert durable.error == f"{code}: {message}"
         assert run["error"] == message and run["finished_at"] is not None
     finally:
         await tracker.close()
```

---

### Incident Patch 2: `4bd1721d` (2026-12-18)
**Commit Message**: fix(reindex): align inventory and summary handling with add_resource (#9499)

* fix(reindex): avoid count-based inventory scans

Read reindex inventories with the same updated-at pagination used by AddResource, remove executor-level retries, and retain SQL null-timestamp orphan recovery.

Co-authored-by: TRAE CLI <[REDACTED_EMAIL]>
Co-authored-by: TRAE CLI <[REDACTED_EMAIL]>

* fix(resources): fall back to body embedding on summary model errors

Co-authored-by: TRAE CLI <[REDACTED_EMAIL]>

* refactor(resources): report summary fallback through warnings only

Co-authored-by: TRAE CLI <[REDACTED_EMAIL]>

* chore: remove documentation changes from reindex fix

Co-authored-by: TRAE CLI <[REDACTED_EMAIL]>

* chore: update reindex test imports after module move

Co-authored-by: TRAE CLI <[REDACTED_EMAIL]>

* fix(reindex): address inventory recovery and summary fallback regressions

Co-authored-by: TRAE CLI <[REDACTED_EMAIL]>

* perf(reindex): skip known-uri recovery before a full inventory page

Co-authored-by: TRAE CLI <[REDACTED_EMAIL]>

* refactor(reindex): 清理无依赖废弃代码并严格精简单测

移除 reindex 去掉重试后已无生产调用方的 VikingDB retry 指标链路，以及历史遗留的零调用方方法 get_l2_diff_records_under_uri；同时按单测精简规范删除 PR #9499 新

**File**: `openviking/metrics/collectors/vikingdb_operations.py` (modified, +17/-22)
```diff
@@ -1,7 +1,7 @@
 # Copyright (c) 2026 Beijing Volcano Engine Technology Co., Ltd.
 # SPDX-License-Identifier: AGPL-3.0
 
-"""Event collector for VectorDB operation outcomes, latency, and retries."""
+"""Event collector for VectorDB operation outcomes and latency."""
 
 from __future__ import annotations
 
@@ -22,33 +22,28 @@ class VikingDBOperationCollector(EventMetricCollector):
     OPERATION_DURATION_SECONDS: ClassVar[str] = MetricCollector.metric_name(DOMAIN, "operation_duration", unit="seconds")
     RECORDS_TOTAL: ClassVar[str] = MetricCollector.metric_name(DOMAIN, "records", unit="total")
     SEARCH_RESULTS_TOTAL: ClassVar[str] = MetricCollector.metric_name(DOMAIN, "search_results", unit="total")
-    RETRIES_TOTAL: ClassVar[str] = MetricCollector.metric_name(DOMAIN, "retries", unit="total")
-    RETRY_DELAY_SECONDS: ClassVar[str] = MetricCollector.metric_name(DOMAIN, "retry_delay", unit="seconds")
-    SUPPORTED_EVENTS: ClassVar[frozenset[str]] = frozenset({"vikingdb.operation", "vikingdb.retry"})
+    SUPPORTED_EVENTS: ClassVar[frozenset[str]] = frozenset({"vikingdb.operation"})
 
     def collect(self, registry=None) -> None:
         return None
 
     def receive_hook(self, event_name: str, payload: dict, registry) -> None:
-        if event_name == "vikingdb.operation":
-            operation_labels = {key: str(payload.get(key) or "unknown") for key in (
-                "backend", "access_mode", "operation", "outcome", "error_source", "error_code", "error_category", "retryable",
-            )}
-            registry.inc_counter(self.OPERATIONS_TOTAL, labels=operation_labels, label_names=tuple(operation_labels))
-            duration_labels = {key: operation_labels[key] for key in ("backend", "access_mode", "operation", "outcome")}
-            registry.observe_histogram(self.OPERATION_DURATION_SECONDS, float(payload.get("duration_seconds") or 0.0), labels=duration_labels, label_names=tuple(duration_labels))
-            records = int(payload.get("records") or 0)
-            if records > 0:
-                labels = {"backend": operation_labels["backend"], "operation": operation_labels["operation"], "direction": str(payload.get("record_direction") or "unknown")}
-                registry.inc_counter(self.RECORDS_TOTAL, amount=records, labels=labels, label_names=tuple(labels))
-            search_results = int(payload.get("search_results") or 0)
-            if search_results > 0:
-                labels = {"backend": operation_labels["backend"], "search_type": str(payload.get("search_type") or "unknown")}
-                registry.inc_counter(self.SEARCH_RESULTS_TOTAL, amount=search_results, labels=labels, label_names=tuple(labels))
+        if event_name != "vikingdb.operation":
             return
-        labels = {key: str(payload.get(key) or "unknown") for key in ("backend", "operation", "error_source", "error_code")}
-        registry.inc_counter(self.RETRIES_TOTAL, labels=labels, label_names=tuple(labels))
-        registry.observe_histogram(self.RETRY_DELAY_SECONDS, float(payload.get("delay_seconds") or 0.0), labels=labels, label_names=tuple(labels))
+        operation_labels = {key: str(payload.get(key) or "unknown") for key in (
+            "backend", "access_mode", "operation", "outcome", "error_source", "error_code", "error_category", "retryable",
+        )}
+        registry.inc_counter(self.OPERATIONS_TOTAL, labels=operation_labels, label_names=tuple(operation_labels))
+        duration_labels = {key: operation_labels[key] for key in ("backend", "access_mode", "operation", "outcome")}
+        registry.observe_histogram(self.OPERATION_DURATION_SECONDS, float(payload.get("duration_seconds") or 0.0), labels=duration_labels, label_names=tuple(duration_labels))
+        records = int(payload.get("records") or 0)
+        if records > 0:
+            labels = {"backend": operation_labels["backend"], "operation": operation_labels["operation"], "direction": str(payload.get("record_direction") or "unknown")}
+            registry.inc_counter(self.RECORDS_TOTAL, amount=records, labels=labels, label_names=tuple(labels))
+        search_results = int(payload.get("search_results") or 0)
+        if search_results > 0:
+            labels = {"backend": operation_labels["backend"], "search_type": str(payload.get("search_type") or "unknown")}
+            registry.inc_counter(self.SEARCH_RESULTS_TOTAL, amount=search_results, labels=labels, label_names=tuple(labels))
 
 
 __all__ = ["VikingDBOperationCollector"]
```

**File**: `openviking/metrics/datasources/vikingdb.py` (modified, +1/-21)
```diff
@@ -39,7 +39,7 @@ def _exception_fields(error: Exception) -> tuple[str, str, str, str]:
 
 
 class VikingDBEventDataSource(EventMetricDataSource):
-    """Publish operation and retry events without coupling VectorDB code to a registry."""
+    """Publish operation events without coupling VectorDB code to a registry."""
 
     @classmethod
     def enter_operation(cls) -> tuple[bool, object, object]:
@@ -110,25 +110,5 @@ def record_operation(
                 payload["search_type"] = operation.removeprefix("search_") or "vector"
         cls._emit("vikingdb.operation", payload)
 
-    @classmethod
-    def record_retry(
-        cls,
-        *,
-        backend: str,
-        operation: str,
-        delay_seconds: float,
-        error: Exception | None = None,
-        error_source: str | None = None,
-        error_code: str | None = None,
-    ) -> None:
-        """Emit one extra retry attempt; the initial request is intentionally excluded."""
-        if error is not None:
-            error_source, error_code, _, _ = _exception_fields(error)
-        cls._emit("vikingdb.retry", {
-            "backend": str(backend or "unknown"), "operation": str(operation),
-            "error_source": str(error_source or "unknown"), "error_code": str(error_code or "UNKNOWN"),
-            "delay_seconds": max(0.0, float(delay_seconds)),
-        })
-
 
 __all__ = ["VikingDBEventDataSource"]
```

**File**: `openviking/metrics/global_api.py` (modified, +0/-1)
```diff
@@ -299,7 +299,6 @@ def _handle(payload):
         ("task.terminal", task_outcome_collector),
         ("pathlock.recovery_blocked", pathlock_recovery_collector),
         ("vikingdb.operation", vikingdb_operation_collector),
-        ("vikingdb.retry", vikingdb_operation_collector),
     ):
         router.register(event_name, _receiver(collector, event_name))
     return router
```

**File**: `openviking/service/search/reindex.py` (modified, +61/-54)
```diff
@@ -30,7 +30,6 @@
     uri_parts,
 )
 from openviking.core.namespace_policy import namespace_policy_for_uri
-from openviking.metrics.datasources.vikingdb import VikingDBEventDataSource
 from openviking.server.dependencies import get_service
 from openviking.server.identity import RequestContext
 from openviking.service.task.domain import TaskPatch, task_failure_to_error
@@ -78,6 +77,15 @@
     ".relations.json",
     ".ovgitignore",
 }
+_REINDEX_INVENTORY_OUTPUT_FIELDS = [
+    "abstract",
+    "context_type",
+    "owner_user_id",
+    "name",
+    "description",
+    "tags",
+    "search_tags",
+]
 
 
 # Trailing markers VikingFS appends when a directory has no generated .abstract.md/.overview.md
@@ -1758,6 +1766,28 @@ async def _reindex_memory_vectors(
         else:
             file_uris = [uri]
 
+        expected_levels: dict[str, set[int]] = {}
+        if root_is_dir:
+            if not recursive:
+                expected_levels[uri] = {0, 1}
+            else:
+                expected_levels = {directory_uri: set() for directory_uri in directory_uris}
+                for entry in entries:
+                    entry_uri = str(entry.get("uri") or "")
+                    if not entry_uri:
+                        continue
+                    name = entry_uri.rsplit("/", 1)[-1]
+                    parent = entry_uri.rsplit("/", 1)[0] if "/" in entry_uri else entry_uri
+                    if name == ".abstract.md" and parent in expected_levels:
+                        expected_levels[parent].add(0)
+                    elif name == ".overview.md" and parent in expected_levels:
+                        expected_levels[parent].add(1)
+                expected_levels = {key: levels for key, levels in expected_levels.items() if levels}
+            for file_uri in file_uris:
+                expected_levels[file_uri] = {2}
+        else:
+            expected_levels[uri] = {2}
+
         # Read the complete V inventory before mutating any directory or file so a
         # rate-limited or failed vector read never leaves partial directory writes.
         if vector_inventory is None:
@@ -1769,9 +1799,26 @@ async def _reindex_memory_vectors(
                 ctx=self._content_owner_ctx(uri, ctx),
                 recursive=root_is_dir and recursive,
                 include_virtual_chunks=not root_is_dir,
+                expected_levels=expected_levels,
             )
         else:
             inventory = dict(vector_inventory)
+            if len(inventory) >= 100:
+                service = get_service()
+                recover = getattr(
+                    getattr(service, "vikingdb_manager", None),
+                    "recover_missing_inventory_uris",
+                    None,
+                )
+                if callable(recover):
+                    recovered = await recover(
+                        inventory,
+                        expected_levels,
+                        ctx=self._content_owner_ctx(uri, ctx),
+                        output_fields=_REINDEX_INVENTORY_OUTPUT_FIELDS,
+                    )
+                    for record_id, record in recovered.items():
+                        inventory.setdefault(record_id, record)
 
         if not root_is_dir:
             for chunk_uri in sorted(
@@ -2002,60 +2049,20 @@ async def _read_reindex_inventory(
         recursive: bool,
         include_direct_children: bool = False,
         include_virtual_chunks: bool = False,
+        expected_levels: Optional[Mapping[str, set[int]]] = None,
     ) -> dict[str, dict[str, Any]]:
-        retry_delays = (0.0, 0.25, 1.0)
-        for attempt, delay in enumerate(retry_delays, start=1):
-            if delay:
-                await asyncio.sleep(delay)
-            try:
-                kwargs = {"include_direct_children": True} if include_direct_children else {}
-                if include_virtual_chunks:
-                    kwargs["include_virtual_chunks"] = True
-                return await vikingdb.get_reindex_inventory_under_uri(
-                    uri,
-                    ctx=ctx,
-                    output_fields=[
-                        "abstract",
-                        "context_type",
-                        "owner_user_id",
-                        "name",
-                        "description",
-                        "tags",
-                        "search_tags",
-                    ],
-                    recursive=recursive,
-                    **kwargs,
-                )
-            except asyncio.CancelledError:
-                raise
-            except Exception as exc:
-                incomplete = isinstance(exc, RuntimeError) and any(
-                    marker in str(exc)
-                    for marker in (
-                        "cursor ended after",
-                        "ended after",
-                        "records but count was",
-                    )
-                )
-                if attempt == len(retry_delays) or not (
- 
```

**File**: `openviking/service/task/domain.py` (modified, +11/-0)
```diff
@@ -577,6 +577,17 @@ def finalize_task(task: TaskRecord, works: Iterable[WorkRecord]) -> bool:
             task.error = "Task operation interrupted before its result was persisted"
             task.status = TaskStatus.FAILED
     if isinstance(task.result, dict):
+        degradations = task.meta.get("semantic_degradations") or {}
+        if degradations:
+            warnings = list(task.result.get("warnings") or [])
+            for uri, reason in sorted(degradations.items()):
+                warning = sanitize_error(
+                    f"{uri}: summary generation failed; raw-content embedding was enqueued "
+                    f"({reason})"
+                )
+                if warning not in warnings:
+                    warnings.append(warning)
+            task.result["warnings"] = warnings
         if (
             task.task_type in {"pack_import", "pack_restore"}
             and task.status == TaskStatus.COMPLETED
```

**File**: `openviking/storage/queuefs/semantic_executor.py` (modified, +61/-3)
```diff
@@ -20,7 +20,7 @@
 )
 from openviking.server.error_mapping import map_upstream_model_error
 from openviking.server.identity import RequestContext
-from openviking.service.task.domain import make_work_error
+from openviking.service.task.domain import TaskPatch, make_work_error
 from openviking.service.task.tracker_concurrency import run_to_completion
 from openviking.service.task.work_index import (
     bind_task_context,
@@ -1252,6 +1252,7 @@ async def _file_summary_task(self, parent_uri: str, file_path: str) -> None:
         file_name = file_path.split("/")[-1]
         need_vectorize = True
         semantic_succeeded = True
+        fallback_reason = None
         file_content = None
         try:
             summary_dict = None
@@ -1298,7 +1299,33 @@ async def _file_summary_task(self, parent_uri: str, file_path: str) -> None:
                 safe_path_for_log(str(file_path)),
                 type(e).__name__,
             )
-            self._handle_node_failure(file_path, e)
+            if self._context_type == "resource" and self._write_embedding is None:
+                from openviking.utils.embedding_utils import (
+                    _coerce_text_file_content,
+                    _is_text_content,
+                    _looks_like_binary_bytes,
+                    _resolve_resource_content_type,
+                )
+
+                kind = model_error_kind(e)
+                if kind is None:
+                    raise
+                can_fallback = False
+                if file_content and not self._skip_vectorization:
+                    content_type = await _resolve_resource_content_type(
+                        file_path, file_name, self._viking_fs, self._ctx, file_content=file_content
+                    )
+                    can_fallback = (
+                        _is_text_content(file_name, content_type)
+                        and not _looks_like_binary_bytes(file_content)
+                        and bool(_coerce_text_file_content(file_content).strip())
+                    )
+                if can_fallback:
+                    fallback_reason = kind.value
+                else:
+                    self._handle_node_failure(file_path, e)
+            else:
+                self._handle_node_failure(file_path, e)
             record_summary_degradation(e, summary_type="file", account_id=self._ctx.account_id)
             summary_dict = {"name": file_name, "summary": ""}
             semantic_succeeded = False
@@ -1317,7 +1344,7 @@ async def _file_summary_task(self, parent_uri: str, file_path: str) -> None:
         slot = entry.slot(2) if isinstance(entry, SemanticTreeEntry) else None
         if isinstance(entry, SemanticTreeEntry):
             need_vectorize = bool(
-                semantic_succeeded
+                (semantic_succeeded or fallback_reason is not None)
                 and slot is not None
                 and slot.action in {IndexAction.UPSERT, IndexAction.MERGE}
             )
@@ -1344,6 +1371,11 @@ async def _file_summary_task(self, parent_uri: str, file_path: str) -> None:
                     vectorize_kwargs["action"] = slot.action.value if slot is not None else "upsert"
                 elif action := self._file_vector_actions.get(file_path.rstrip("/")):
                     vectorize_kwargs["action"] = action
+                if fallback_reason is not None:
+                    vectorize_kwargs["use_content"] = True
+                    # Only a summary of these same bytes is safe to retain.
+                    if slot is not None and (slot.existing_fields or {}).get("md5") == file_md5:
+                        summary_dict = {"name": file_name, "summary": slot.abstract}
                 enqueued = await self._processor._vectorize_single_file(
                     parent_uri=parent_uri,
                     context_type=self._context_type,
@@ -1359,6 +1391,13 @@ async def _file_summary_task(self, parent_uri: str, file_path: str) -> None:
                     file_md5=file_md5,
                     **vectorize_kwargs,
                 )
+                if fallback_reason is not None:
+                    if not enqueued:
+                        raise OpenVikingError(
+                            f"Raw-content fallback did not enqueue embedding for {file_path}",
+                            code="PROCESSING_ERROR",
+                        )
+                    await self._record_summary_fallback(file_path, fallback_reason)
                 if enqueued and slot is not None:
                     self._scheduled_vector_record_ids.add(slot.record_id)
                     self._stats.indexed_records += 1
@@ -1380,6 +1419,25 @@ async def _file_summary_task(self, parent_uri: str, file_path: str) -> None:
             },
         )
 
+    async def _record_summary_fallback(self, uri: str, reason: str) -> None:
+        task = get_task_context()
+        if task is not None:
+            from openviking.service.task.tracker import get_task_tracker

```

**File**: `openviking/storage/queuefs/semantic_processor.py` (modified, +2/-0)
```diff
@@ -1671,6 +1671,7 @@ async def _vectorize_single_file(
         action: str = "merge",
         telemetry_id: str | None = None,
         write_embedding: EmbeddingWriter | None = None,
+        use_content: bool = False,
     ) -> bool:
         """Vectorize a single file using its content or summary."""
         from openviking.utils.embedding_utils import vectorize_file
@@ -1693,4 +1694,5 @@ async def _vectorize_single_file(
             action=action,
             write_embedding=write_embedding,
             telemetry_id=telemetry_id,
+            use_content=use_content,
         )
```

**File**: `openviking/storage/resource_rfv.py` (modified, +21/-0)
```diff
@@ -205,6 +205,27 @@ async def read_vector_inventory() -> Mapping[str, Mapping[str, Any]]:
         for level, name in ((0, ".abstract.md"), (1, ".overview.md")):
             sidecars[("", level)] = f"{root}/{name}"
 
+    inventory = dict(inventory)
+    expected_levels: dict[str, set[int]] = {}
+    for path, (uri, is_dir) in nodes.items():
+        if is_dir:
+            levels = {level for level in (0, 1) if (path, level) in sidecars}
+        else:
+            levels = {2}
+        if levels:
+            expected_levels[uri] = levels
+    recover = getattr(vikingdb, "recover_missing_inventory_uris", None)
+    # Only full pages can lose same-timestamp ties across a page boundary.
+    if request_intent.vectorize and expected_levels and len(inventory) >= 100 and callable(recover):
+        recovered = await recover(
+            inventory,
+            expected_levels,
+            ctx=ctx,
+            output_fields=sorted(projection),
+        )
+        for record_id, record in recovered.items():
+            inventory.setdefault(record_id, record)
+
     records_by_uri_level: dict[tuple[str, int], Mapping[str, Any]] = {}
     for record in inventory.values():
         uri = str(record.get("uri") or "")
```

---

### Incident Patch 3: `f1b312b1` (2026-12-18)
**Commit Message**: fix(react): copy to clipboard where the async clipboard API is unavailable (#9542)

Plain-http origins (an intranet Studio address) are not secure contexts, so the
browser exposes no `navigator.clipboard`: every copy control in the package wrote
through it and reported failure, while the legacy Studio UI kept working through
its own execCommand fallback.

Route the eight call sites in the package through one shared helper. It uses the
async API when present, then falls back to a hidden textarea and
`document.execCommand('copy')`, which still runs inside the click's user
activation. Selection and focus are restored afterwards, and the fallback is
skipped when execCommand is not available at all instead of stealing focus for a
path that cannot work.

Fixes #9539

**File**: `frontend/packages/react/src/components/agent-connect/use-agent-connect-copy.ts` (modified, +2/-1)
```diff
@@ -1,5 +1,6 @@
 import { useTrack } from '../../shared/analytics/use-track.js';
 import { useCallback, useEffect, useRef, useState } from 'react';
+import { writeTextToClipboard } from '../../shared/clipboard.js';
 import { COPY_FEEDBACK_MS } from '../../shared/path-copy-button/use-copy-feedback.js';
 
 /** 提交阶段切断过期结果；每个复制按钮拥有独立的反馈和请求状态。 */
@@ -33,7 +34,7 @@ export function useAgentConnectCopy(
     clearTimeout(timer.current);
     setStatus('pending');
     try {
-      await navigator.clipboard.writeText(text);
+      await writeTextToClipboard(text);
     } catch {
       track(`agent_connect_${target}_copy_fail`);
       if (mounted.current) showFeedback('failed');
```

**File**: `frontend/packages/react/src/components/command-console/command-console-text.ts` (modified, +3/-6)
```diff
@@ -1,4 +1,5 @@
 import { getResourceLinkHref as getCommandConsoleSafeHref } from '../../shared/resource-uri.js';
+import { writeTextToClipboard } from '../../shared/clipboard.js';
 
 export { getCommandConsoleSafeHref };
 
@@ -23,15 +24,11 @@ export function readCommandConsoleProseUris(text: string): string[] {
 /** 复制文本到剪贴板；不可用时返回 `false`，不抛出。 */
 export async function copyCommandConsoleText(text: string): Promise<boolean> {
   try {
-    if (navigator.clipboard?.writeText) {
-      await navigator.clipboard.writeText(text);
-      return true;
-    }
+    await writeTextToClipboard(text);
+    return true;
   } catch {
     return false;
   }
-
-  return false;
 }
 
 /** Validate JSON, then indent its original tokens without rewriting values. */
```

**File**: `frontend/packages/react/src/components/experience-dashboard/experience-copy-action.tsx` (modified, +2/-1)
```diff
@@ -1,4 +1,5 @@
 import { CheckIcon, CopyIcon } from '../../icons/index.js';
+import { writeTextToClipboard } from '../../shared/clipboard.js';
 import { CopyFeedbackPopover } from '../../shared/path-copy-button/copy-feedback-popover.js';
 import { useCopyFeedback } from '../../shared/path-copy-button/use-copy-feedback.js';
 import type { ExperienceDashboardLabels } from './types.js';
@@ -34,7 +35,7 @@ export function ExperienceCopyAction({
       onClick={() =>
         void copy(async () => {
           if (!value) return false;
-          await navigator.clipboard.writeText(value);
+          await writeTextToClipboard(value);
           return true;
         })
       }
```

**File**: `frontend/packages/react/src/components/file-preview/use-file-preview-actions.ts` (modified, +2/-1)
```diff
@@ -1,5 +1,6 @@
 import { useAnalyticsRef } from '../../shared/analytics/context.js';
 import { useRef } from 'react';
+import { writeTextToClipboard } from '../../shared/clipboard.js';
 import { formatVikingUriLabel } from '../../shared/path-label.js';
 
 import type { FilePreviewFileTab, FilePreviewTab } from './types.js';
@@ -17,7 +18,7 @@ async function copyText(
   report?: (copied: boolean) => void,
 ): Promise<boolean> {
   try {
-    await navigator.clipboard.writeText(value);
+    await writeTextToClipboard(value);
   } catch {
     report?.(false);
     return false;
```

**File**: `frontend/packages/react/src/components/viking-bot/copy-action.tsx` (modified, +4/-19)
```diff
@@ -2,36 +2,21 @@ import { Button } from '@arco-design/web-react';
 import type { ReactNode } from 'react';
 
 import { CopyFeedbackPopover } from '../../shared/path-copy-button/copy-feedback-popover.js';
+import { writeTextToClipboard } from '../../shared/clipboard.js';
 import { useCopyFeedback } from '../../shared/path-copy-button/use-copy-feedback.js';
 import { useI18nRevision } from '../../shared/locale-context.js';
 import { getBuiltInLabels } from './built-in-labels.js';
 import { getBuiltInLabels as getFeedbackLabels } from '../../shared/feedback/built-in-labels.js';
 import { CheckIcon, CopyIcon } from '../../icons/index.js';
 import type { VikingBotLabels } from './model.js';
 
-/** 写入剪贴板；异步剪贴板不可用时降级为隐藏输入框。 */
+/** 写入剪贴板；异步接口不可用时降级为隐藏输入框。 */
 export async function copyToClipboard(text: string) {
   try {
-    await navigator.clipboard.writeText(text);
+    await writeTextToClipboard(text);
     return true;
   } catch {
-    // Embedded pages may not have permission to use the async clipboard.
-    const field = document.createElement('textarea');
-    field.value = text;
-    field.readOnly = true;
-    field.style.cssText = 'position:fixed;inset:0 auto auto 0;opacity:0';
-    const focused = document.activeElement;
-    document.body.appendChild(field);
-    field.select();
-    try {
-      return document.execCommand('copy');
-    } catch {
-      return false;
-    } finally {
-      field.remove();
-      if (focused instanceof HTMLElement)
-        focused.focus({ preventScroll: true });
-    }
+    return false;
   }
 }
 
```

**File**: `frontend/packages/react/src/modules/file-browser/file-browser-preview-action-source.tsx` (modified, +2/-1)
```diff
@@ -1,4 +1,5 @@
 import { markPreviewAction } from '../../shared/analytics/preview-actions.js';
+import { writeTextToClipboard } from '../../shared/clipboard.js';
 import { CopyIcon } from '../../icons/index.js';
 import type {
   FilePreviewAction,
@@ -39,7 +40,7 @@ export function previewActionContext(
             ]),
           },
           className: 'ov-file-browser__preview-action--copy-content',
-          onClick: () => navigator.clipboard.writeText(content),
+          onClick: () => writeTextToClipboard(content),
         },
         'copyContent',
       ),
```

**File**: `frontend/packages/react/src/modules/file-browser/preview-history-file.tsx` (modified, +3/-4)
```diff
@@ -1,4 +1,5 @@
 import { formatVikingUriLabel } from '../../shared/path-label.js';
+import { writeTextToClipboard } from '../../shared/clipboard.js';
 import { PreviewQueryState } from './preview-query-state.js';
 import { IllustratedEmpty } from '../../shared/empty-state/illustrated-empty.js';
 
@@ -94,9 +95,7 @@ export function PreviewHistoryFile(props: PreviewHistoryProps) {
                   path={props.uri}
                   text={text}
                   onCopy={async () => {
-                    await navigator.clipboard.writeText(
-                      formatVikingUriLabel(props.uri),
-                    );
+                    await writeTextToClipboard(formatVikingUriLabel(props.uri));
                     return true;
                   }}
                 />
@@ -146,7 +145,7 @@ export function PreviewHistoryFile(props: PreviewHistoryProps) {
               const body = history.content.data;
               if (typeof body === 'string' && selected)
                 void copy.copy(async () => {
-                  await navigator.clipboard.writeText(body);
+                  await writeTextToClipboard(body);
                   return true;
                 });
             }}
```

**File**: `frontend/packages/react/src/shared/clipboard.ts` (added, +60/-0)
```diff
@@ -0,0 +1,60 @@
+/**
+ * 剪贴板写入。安全上下文走异步接口；内网 http 地址上浏览器不暴露该接口，
+ * 退回隐藏输入框加 execCommand，并在同一次点击手势内同步完成。
+ *
+ * Clipboard writes: the async API in secure contexts, and a hidden-field
+ * execCommand fallback where the API is missing (plain-http intranet origins).
+ * The fallback runs synchronously so the click's user activation still applies.
+ */
+export async function writeTextToClipboard(value: string): Promise<void> {
+  if (typeof navigator !== 'undefined' && navigator.clipboard?.writeText) {
+    try {
+      await navigator.clipboard.writeText(value);
+      return;
+    } catch {
+      // Permission denied or a non-secure origin: fall through to the legacy path.
+    }
+  }
+  if (!writeWithHiddenField(value)) {
+    throw new Error('Clipboard write failed');
+  }
+}
+
+/** 隐藏输入框写入，返回是否成功。Writes through a throwaway field. */
+function writeWithHiddenField(value: string): boolean {
+  if (typeof document === 'undefined') return false;
+  // 没有遗留接口时不碰焦点，避免为一条走不通的路径打断当前交互。
+  // Without execCommand there is nothing to fall back to, so leave focus alone.
+  if (typeof document.execCommand !== 'function') return false;
+  const focused = document.activeElement;
+  const selection = document.getSelection();
+  const ranges: Range[] = [];
+  if (selection) {
+    for (let index = 0; index < selection.rangeCount; index += 1) {
+      ranges.push(selection.getRangeAt(index));
+    }
+  }
+  const field = document.createElement('textarea');
+  field.value = value;
+  field.setAttribute('readonly', '');
+  field.setAttribute('aria-hidden', 'true');
+  field.style.cssText = 'position:fixed;top:0;left:-9999px;opacity:0';
+  document.body.appendChild(field);
+  let copied = false;
+  try {
+    field.focus();
+    field.select();
+    field.setSelectionRange(0, value.length);
+    copied = document.execCommand('copy');
+  } catch {
+    copied = false;
+  } finally {
+    field.remove();
+  }
+  if (focused instanceof HTMLElement) focused.focus({ preventScroll: true });
+  if (selection) {
+    selection.removeAllRanges();
+    for (const range of ranges) selection.addRange(range);
+  }
+  return copied;
+}
```

#### Recent Merged Pull Requests:
- **PR #9584** (2026-12-19): fix(superagent): drop the DSH version upper bound and report a host plugin that did not load (@krsish)
- **PR #9574** (2026-12-18): docs: add missing agent logos to the docs sidebar (@ZaynJarvis)
- **PR #9571** (2026-12-18): fix(server): increase worker healthcheck timeout to 120 seconds (@runyunzhou)
- **PR #9569** (2026-12-18): fix(parse): bind Understanding resource attribution to account context (@runyunzhou)
- **PR #9568** (2026-12-18): fix(parse): bind Understanding resource attribution to account context (@runyunzhou)
- **PR #9563** (2026-12-18): fix(superagent): normalize Lark event timestamps and repair stored card callbacks (@PapriKey)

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

## X. compile): keep task and run statuses consistent on failure

**RULE**:
When implementing operations in `openviking/service/compile/targets.py`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in volcengine/OpenViking. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `2e3a9e7c`: compile): keep task and run statuses consistent on failure. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `openviking/service/compile/targets.py`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
    async def record_run_failure(self, task: TaskRecord, message: str) -> None:
        """Save the sanitized error for a running named compile without restoring its output."""
        name = self._compile_name(task)
        if not name:
            return
        await self._store.update_run(
            task.account_id,
            self._owner_user_id(task),
            name,
            task.task_id,
            {"status": "failed", "finished_at": time.time(), "error": message},
            expected={"status": "running"},
        )

```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `2e3a9e7c` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
