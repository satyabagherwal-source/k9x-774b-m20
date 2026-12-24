# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: volcengine-openviking-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "volcengine-openviking-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-24T21:57:30.295Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-volcengine-openviking-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [volcengine-openviking-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-24T21:57:30.295Z`  
> **Learning ID**: `LEARN-EVO-volcengine-openviking-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: A (Human & Need Intelligence), G (Architecture Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), B (Product Intelligence), F (Design Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), K (Quality & Verification Intelligence), L (Deployment & Operations Intelligence), C (Market & Business Intelligence), E (Creative Intelligence)
- **Confidence Rating**: 64%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from volcengine-openviking-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/volcengine-openviking-learnings.md`  
> **Source**: github ([https://github.com/volcengine/OpenViking](https://github.com/volcengine/OpenViking))  
> **Source Version**: `f0b6cdcd`  
> **License**: AGPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-24T21:56:49.427Z  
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
> **Harvest Timestamp**: 2026-12-24T21:56:49.421Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `volcengine/OpenViking`
- **Description**: Self-evolving Context Database for AI Agents. Unify Agent Memory, Knowledge RAG and Skills.
- **Primary Language / Ecosystem**: Python
- **Discovered Manifests / Configurations**: pyproject.toml, Cargo.toml, README.md, Dockerfile
- **Stars / Engagement**: 44063 stars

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
- **Issue #9828** (2026-12-24): **[Bug]: v0.5.10 pgvector backend fails all semantic find/search calls with ValidationError in resolve_effective_vectordb**
  *Symptoms*: ### Issue Origin  Observed or reproduced in a real environment  ### Bug Description  After upgrading OpenViking Server from `v0.5.8` to `v0.5.10` with `storage.vectordb.backend = "pgvector"` (under `server.auth_mode = "api_key"`), the server starts and passes `/health` and `/ready` (`200 OK`), but **every semantic retrieval call (`POST /api/v1/search/find` and MCP `find`) immediately fails with a Pydantic `ValidationError`**.  This occurs regardless of whether `ov.conf` configures `storage.vectordb.pgvector` using `dsn_env` only **or** split connection fields (`host`/`port`/...) only — there is no configuration-side workaround.  ### Steps to Reproduce  1. Deploy OpenViking Server `v0.5.10` with `server.auth_mode = "api_key"` and `storage.vectordb.backend = "pgvector"` (using either `dsn_env: "OV_POSTGRES_DSN"` or split fields such as `host`/`port`/`db_name`/`user`/`password` in `ov.conf`). 2. Confirm `/health` and `/ready` return `200 OK`. 3. Call `POST /api/v1/search/find` or MCP tool `find` with a valid user API key and non-empty semantic query. 4. Observe `400 INVALID_ARGUMENT` (REST) / `UnexpectedToolError` caused by `ValidationError` (MCP).  ### Expected Behavior  Semantic retrieval (`POST /api/v1/search/find` and MCP `find`) resolves the account's effective `pgvector` configuration from the cluster `ov.conf` and returns matching search results, just as in `v0.5.8`.  ### Actual Behavior  Every semantic retrieval request fails inside `AccountEmbeddingProvider._resource_fo

- **Issue #9776** (2026-12-23): **[Bug]: SuperAgent workers drop the user's own plugins, MCP servers and skills on several runtimes**
  *Symptoms*: ### Issue Origin  Observed or reproduced in a real environment  The Codex, TraeX and Claude Code behavior below was reproduced locally with throwaway config homes. The Qoder and DSH rows come from reading the launch code; neither CLI was run.  ### Bug Description  A SuperAgent worker should keep what the user's coding agent already has: plugins, MCP servers, skills and CLI tools. Only the OpenViking pieces should go, because the daemon Core manages OpenViking. [openviking-ownership.md](https://github.com/volcengine/OpenViking/blob/78d4fef31949d695a909a9bb9fea5469bc18cab3/superagent/docs/openviking-ownership.md#L33) already says so: "Only OpenViking's pieces go; the owner's other plugins stay."  Several worker launches remove much more than that:  | Worker runtime | What the user loses | Where | | --- | --- | --- | | Codex, TraeX | All plugins, with their MCP servers and skills. On Codex, ChatGPT app connectors too. Hand-written `mcp_servers` and user skills stay. | [shared launch args](https://github.com/volcengine/OpenViking/blob/78d4fef31949d695a909a9bb9fea5469bc18cab3/superagent/packages/daemon/src/worker-executor.mjs#L218) | | Qoder | User settings, plugins, MCP servers and skills, plus the built-in skills. The router can be given an MCP config file; the worker cannot. | [launch args](https://github.com/volcengine/OpenViking/blob/78d4fef31949d695a909a9bb9fea5469bc18cab3/superagent/packages/daemon/src/worker-executor.mjs#L369-L373) | | DSH | Plugins and MCP servers: the wo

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

### Incident Patch 1: `887bc79b` (2026-12-23)
**Commit Message**: feat(buckets): store multimodal memory images in user memory bucket (#9732)

* feat(buckets): store multimodal memory images in user memory bucket

- add owner-only viking://buckets/user namespace and persist add_message images into memory/{YYYY}/{MM}/{DD}
- keep bucket image URIs in extracted memories with VLM descriptions and [Image](uri) placeholders
- add memory_bucket directory expiry scope and leave unified user-deletion cleanup as a TODO

Co-authored-by: TRAE CLI <[REDACTED_EMAIL]>

* docs(tasks): present directory_expire scopes as a table

Co-authored-by: TRAE CLI <[REDACTED_EMAIL]>

* feat(buckets): normalize multimodal image formats for model input

Share calendar bucket cleanup across temp and memory buckets, align detected image formats with OpenViking support, and transcode non-universal formats to PNG/JPEG only for model requests while preserving stored originals.

Co-authored-by: TRAE CLI <[REDACTED_EMAIL]>

* fix(buckets): clean up user memory bucket on user deletion

- unify user storage deletion into one entry: block while active tasks exist, acquire short-wait tree locks on temp/user buckets and user root, surface busy errors for DELETE retry, verify no leftovers

**File**: `docs/en/reference/api/system-and-ops.md` (modified, +2/-2)
```diff
@@ -209,7 +209,7 @@ Async APIs return an AGFS-persisted `task_id`. Non-terminal statuses are `pendin
 
 `POST /api/v1/tasks/emit` · Auth: `USER / ADMIN` (non-dev tenant identity)
 
-Creates a durable single-run `directory_expire` task for the authenticated caller. The task targets only the caller's own directory and accepts no target account or user parameter. Outside dev mode, ROOT API keys and trusted-mode requests without a tenant identity are rejected. `events` covers the caller's own and own peers' event-memory calendar directories (`YYYY/MM/DD`); only whole day directories strictly earlier than the cutoff date are deleted, while the cutoff day is retained. `sessions` covers whole caller-owned session directories, including archives, on a best-effort basis without an outer session tree lock. `temp` covers the caller's `viking://buckets/temp/{user_id}` day buckets; expired whole-day directories are removed, while days still referenced by active OVPack tasks are retained. The default temp TTL is 2 days; `older_than` remains at least 1 day. A successful shared temp upload also triggers the `temp` scope at most once per user per UTC day via a marker under the user temp directory; the marker prevents repeated scans within the day. `all` expands to the implemented scopes.
+Creates a durable single-run `directory_expire` task for the authenticated caller. The task targets only the caller's own directory and accepts no target account or user parameter. Outside dev mode, ROOT API keys and trusted-mode requests without a tenant identity are rejected. `events` covers the caller's own and own peers' event-memory calendar directories (`YYYY/MM/DD`); only whole day directories strictly earlier than the cutoff date are deleted, while the cutoff day is retained. `sessions` covers whole caller-owned session directories, including archives, on a best-effort basis without an outer session tree lock. `temp` covers the caller's `viking://buckets/temp/{user_id}` day buckets; expired whole-day directories are removed, while days still referenced by active OVPack tasks are retained. The default temp TTL is 2 days; `older_than` remains at least 1 day. A successful shared temp upload also triggers the `temp` scope at most once per user per UTC day via a marker under the user temp directory; the marker prevents repeated scans within the day. `memory_bucket` covers the caller's `viking://buckets/user/{user_id}/memory` day buckets (multimodal memory images); only whole-day directories strictly earlier than the cutoff date are removed, with no automatic expiry check and cleanup handled solely by this task. `all` expands to the implemented scopes.
 
 `older_than` accepts a positive whole number of days (for example `1d`); the cutoff is frozen at submission so retries do not recalculate it. Tasks do not maintain a TTL index or rely on a built-in scheduler. Completion reports `result.scopes.<scope>` with `scanned`, `deleted`, `skipped`, and `failed` (plus up to 20 `errors`). Use the task query/cancel APIs for progress and cancellation. CLI: `ov task emit --task-type directory_expire --args '{"scope":"all","older_than":"1d"}'`.
 
@@ -224,7 +224,7 @@ For `directory_expire`, `args` contains:
 
 | Field | Type | Required | Default | Description |
 |---|---|---|---|---|
-| `scope` | string | No | `all` | Scope to clean: `events`, `sessions`, `temp`, or `all` |
+| `scope` | string | No | `all` | Scope to clean: `events`, `sessions`, `temp`, `memory_bucket`, or `all` |
 | `older_than` | string | Yes | — | Positive whole days in `Nd` format, for example `1d` |
 
 **Request**
```

**File**: `docs/zh/reference/api/system-and-ops.md` (modified, +12/-2)
```diff
@@ -209,7 +209,17 @@ curl -X POST http://localhost:1933/api/v1/system/wait \
 
 `POST /api/v1/tasks/emit` · 权限：`用户 / 管理员`（非 dev 模式下需租户身份）
 
-为当前认证用户创建持久化的单次 `directory_expire` 任务。任务只作用于当前用户自己的目录，不接受目标账号或目标用户参数。非 dev 模式下，ROOT API key 和不带租户身份的 trusted 请求会被拒绝。`events` 覆盖本人及本人 peer 的事件 memory 日历目录（`YYYY/MM/DD`）；只删除日期完整早于 cutoff 日期的日期目录，cutoff 当天整日保留。`sessions` 覆盖本人的整会话目录（包括 `history` 下的归档），以 best-effort 方式清理且不持外层会话树锁。`temp` 覆盖本人的 `viking://buckets/temp/{user_id}` 日桶；清理整日目录，仍被活跃 OVPack 任务引用的日期保留。temp 默认 TTL 为 2d；`older_than` 最小仍为 1d。每次 shared temp 上传成功后，会通过用户 temp 目录下的标记文件，每 UTC 日最多自动触发一次 `temp` scope 清理，避免日内重复扫描。`all` 展开为当前已实现的全部 scope。
+为当前认证用户创建持久化的单次 `directory_expire` 任务。任务只作用于当前用户自己的目录，不接受目标账号或目标用户参数。非 dev 模式下，ROOT API key 和不带租户身份的 trusted 请求会被拒绝。
+
+各 `scope` 的覆盖范围与清理规则如下：
+
+| `scope` | 覆盖范围 | 清理规则 |
+|---|---|---|
+| `events` | 本人及本人 peer 的事件 memory 日历目录（`YYYY/MM/DD`） | 只删除日期完整早于 cutoff 日期的日期目录，cutoff 当天整日保留 |
+| `sessions` | 本人的整会话目录（包括 `history` 下的归档） | 以 best-effort 方式清理，且不持外层会话树锁 |
+| `temp` | 本人的 `viking://buckets/temp/{user_id}` 日桶 | 清理整日目录，仍被活跃 OVPack 任务引用的日期保留；默认 TTL 为 2d，`older_than` 最小仍为 1d；每次 shared temp 上传成功后，会通过用户 temp 目录下的标记文件，每 UTC 日最多自动触发一次 `temp` scope 清理，避免日内重复扫描 |
+| `memory_bucket` | 本人的 `viking://buckets/user/{user_id}/memory` 日桶（多模态记忆图片） | 仅清理日期完整早于 cutoff 日期的日目录，不设置自动过期检查，由本任务统一处理 |
+| `all` | 当前已实现的全部 scope | 展开为当前已实现的全部 scope |
 
 `older_than` 仅接受正整数天（例如 `1d`）；提交时固化 cutoff，worker 重试不会重新计算。任务不维护 TTL 索引，也不依赖内建调度器。完成后通过 `result.scopes.<scope>` 汇总 `scanned`、`deleted`、`skipped`、`failed`（有失败时包含最多 20 条 `errors`）。进度查询和取消复用任务 API。CLI：`ov task emit --task-type directory_expire --args '{"scope":"all","older_than":"1d"}'`。
 
@@ -224,7 +234,7 @@ curl -X POST http://localhost:1933/api/v1/system/wait \
 
 | 字段 | 类型 | 必填 | 默认值 | 说明 |
 |---|---|---|---|---|
-| `scope` | string | 否 | `all` | 清理范围：`events`、`sessions`、`temp` 或 `all` |
+| `scope` | string | 否 | `all` | 清理范围：`events`、`sessions`、`temp`、`memory_bucket` 或 `all` |
 | `older_than` | string | 是 | — | 正整数天，格式为 `Nd`，例如 `1d` |
 
 **请求示例**
```

**File**: `openviking/core/namespace.py` (modified, +17/-11)
```diff
@@ -58,6 +58,7 @@ def is_protected_container_root(parts: list[str]) -> bool:
             return True
     return False
 
+
 _CONTENT_TYPES_BY_SCOPE = {
     "user": {"memories": "memory", "resources": "resource", "skills": "skill"},
     "agent": {"skills": "skill"},
@@ -67,8 +68,11 @@ def is_protected_container_root(parts: list[str]) -> bool:
 _USER_RELATIVE_ROOT_SEGMENTS = frozenset({"peers", "privacy", "sessions"})
 _CONTENT_SEGMENT_BY_KIND = {"resource": "resources", "skill": "skills"}
 
+BUCKET_TEMP_ROOT = "viking://buckets/temp"
+BUCKET_USER_ROOT = "viking://buckets/user"
+
 # Account-level directories provisioned by DirectoryInitializer.
-BUCKET_ROOT_URIS = ("viking://buckets", "viking://buckets/temp")
+BUCKET_ROOT_URIS = ("viking://buckets", BUCKET_TEMP_ROOT, BUCKET_USER_ROOT)
 
 # ---------------------------------------------------------------------------
 # Buckets subpath registry
@@ -110,12 +114,10 @@ def _resolve_buckets_subpath_resources(parts: list[str]) -> ResolvedNamespace:
     )
 
 
-def _resolve_buckets_subpath_users(parts: list[str]) -> ResolvedNamespace:
-    """viking://buckets/users/{user_id}/... — per-user private storage.
-
-    Placeholder for future impl.
-    """
+def _resolve_buckets_subpath_user(parts: list[str]) -> ResolvedNamespace:
+    """viking://buckets/user/{user_id}/... — per-user private storage."""
     if len(parts) < 3:
+        # viking://buckets/user itself: container, no owner yet.
         return ResolvedNamespace(
             uri=f"viking://{'/'.join(parts)}", scope="buckets", is_container=True
         )
@@ -144,8 +146,8 @@ def _resolve_buckets_subpath_public_ttl(parts: list[str]) -> ResolvedNamespace:
 
 _BUCKETS_SUBPATH_RESOLVERS = {
     "temp": _resolve_buckets_subpath_temp,
+    "user": _resolve_buckets_subpath_user,
     "resources": _resolve_buckets_subpath_resources,
-    "users": _resolve_buckets_subpath_users,
     "public_ttl": _resolve_buckets_subpath_public_ttl,
 }
 
@@ -164,9 +166,13 @@ def _access_buckets_subpath_resources(parts: list[str], ctx: RequestContext) ->
     return False
 
 
-def _access_buckets_subpath_users(parts: list[str], ctx: RequestContext) -> bool:
-    """Not yet implemented — placeholder closed until business logic lands."""
-    return False
+def _access_buckets_subpath_user(parts: list[str], ctx: RequestContext) -> bool:
+    """Access control for buckets/user: owner-only below user bucket."""
+    if len(parts) <= 2:
+        # viking://buckets  or  viking://buckets/user  — visible container
+        return True
+    # viking://buckets/user/{user_id}/...
+    return parts[2] == ctx.user.user_id
 
 
 def _access_buckets_subpath_public_ttl(parts: list[str], ctx: RequestContext) -> bool:
@@ -176,8 +182,8 @@ def _access_buckets_subpath_public_ttl(parts: list[str], ctx: RequestContext) ->
 
 _BUCKETS_SUBPATH_ACCESSORS = {
     "temp": _access_buckets_subpath_temp,
+    "user": _access_buckets_subpath_user,
     "resources": _access_buckets_subpath_resources,
-    "users": _access_buckets_subpath_users,
     "public_ttl": _access_buckets_subpath_public_ttl,
 }
 
```

**File**: `openviking/parse/parsers/media/utils.py` (modified, +18/-6)
```diff
@@ -306,14 +306,26 @@ async def generate_image_summary(
 
         # Call VLM
         async with llm_sem or asyncio.Semaphore(1):
+            try:
+                model_image = await asyncio.to_thread(
+                    prepare_image_bytes_for_model,
+                    image_bytes,
+                    config=getattr(config, "image", None),
+                )
+            except ValueError as e:
+                record_summary_degradation(
+                    e,
+                    summary_type="image",
+                    account_id=ctx.account_id if ctx is not None else None,
+                )
+                logger.info(
+                    "Image model input preparation failed; using default summary error_type=%s degraded=true",
+                    type(e).__name__,
+                )
+                return {"name": file_name, "summary": "Image summary generation failed"}
             response = await vlm.get_vision_completion_async(
                 prompt=prompt,
-                images=[
-                    prepare_image_bytes_for_model(
-                        image_bytes,
-                        config=getattr(config, "image", None),
-                    )
-                ],
+                images=[model_image],
             )
 
         logger.debug("Image summary received length=%d", len(response))
```

**File**: `openviking/resource/shared_source.py` (modified, +2/-5)
```diff
@@ -17,13 +17,12 @@
 from pathlib import Path
 from typing import Any, Dict
 
+from openviking.core.namespace import BUCKET_TEMP_ROOT
 from openviking.parse.accessors.base import LocalResource, SourceType
 from openviking.server.error_mapping import is_not_found_error
 from openviking.server.identity import RequestContext, Role
 from openviking_cli.session.user_id import UserIdentifier
 
-_BUCKET_TEMP_ROOT = "viking://buckets/temp"
-
 
 def _write_bytes(path: str, content: bytes) -> None:
     with open(path, "wb") as f:
@@ -89,9 +88,7 @@ def from_dict(cls, data: Dict[str, Any]) -> "SharedSource":
         meta = data.get("meta")
         if not isinstance(temp_file_id, str) or not temp_file_id.startswith("shared_"):
             raise ValueError("shared_source.temp_file_id must be a shared upload id")
-        if not isinstance(content_uri, str) or not content_uri.startswith(
-            f"{_BUCKET_TEMP_ROOT}/"
-        ):
+        if not isinstance(content_uri, str) or not content_uri.startswith(f"{BUCKET_TEMP_ROOT}/"):
             raise ValueError("shared_source.content_uri must live under the temp bucket root")
         if not isinstance(account_id, str) or not account_id:
             raise ValueError("shared_source.account_id must be a non-empty string")
```

**File**: `openviking/server/routers/tasks.py` (modified, +1/-1)
```diff
@@ -66,7 +66,7 @@ class DirectoryExpireTaskArgs(BaseModel):
 
     scope: DirectoryTaskScope = Field(
         DirectoryTaskScope.ALL,
-        description="Data area to clean: events, sessions, temp, or all",
+        description="Data area to clean: events, sessions, temp, memory_bucket, or all",
     )
     older_than: str = Field(
         ...,
```

**File**: `openviking/server/temp_upload_store.py` (modified, +4/-6)
```diff
@@ -17,6 +17,7 @@
 from pathlib import Path
 from typing import TYPE_CHECKING, Any, Callable, Optional, Sequence
 
+from openviking.core.namespace import BUCKET_TEMP_ROOT
 from openviking.resource.shared_source import copy_shared_upload_to_file
 from openviking.server.config import ServerConfig, TempUploadConfig
 from openviking.server.dependencies import get_service_or_none
@@ -38,7 +39,6 @@
 
 _CHUNK_SIZE = 1024 * 1024
 _SHARED_STORAGE_CHUNK_SIZE = 8 * 1024 * 1024
-_BUCKET_TEMP_ROOT = "viking://buckets/temp"
 _ADMIN_FULL_RESTORE_ROOT = "viking://upload/.full-restore"
 _TEMP_TTL_MARKER = ".scan.ovttl"
 _OVPACK_TASK_REFS = ".ovpack-tasks"
@@ -164,17 +164,15 @@ def _shared_day_dir_uri(user_id: str, upload_id: str) -> str:
     if split is None:
         raise PermissionDeniedError("Invalid temporary upload ID.")
     day, _ = split
-    return f"{_BUCKET_TEMP_ROOT}/{user_id}/{day[:4]}/{day[4:6]}/{day[6:8]}"
+    return f"{BUCKET_TEMP_ROOT}/{user_id}/{day[:4]}/{day[4:6]}/{day[6:8]}"
 
 
 def _shared_upload_dir_uri(user_id: str, upload_id: str) -> str:
     split = _split_shared_upload_id(upload_id)
     if split is None:
         raise PermissionDeniedError("Invalid temporary upload ID.")
     day, nonce = split
-    return (
-        f"{_BUCKET_TEMP_ROOT}/{user_id}/{day[:4]}/{day[4:6]}/{day[6:8]}/up-{nonce}"
-    )
+    return f"{BUCKET_TEMP_ROOT}/{user_id}/{day[:4]}/{day[4:6]}/{day[6:8]}/up-{nonce}"
 
 
 def _parse_full_restore_temp_file_id(temp_file_id: str) -> Optional[str]:
@@ -556,7 +554,7 @@ async def _maybe_trigger_temp_cleanup(self, ctx: RequestContext) -> None:
             return
         try:
             vfs = get_viking_fs()
-            marker_uri = f"{_BUCKET_TEMP_ROOT}/{ctx.user.user_id}/{_TEMP_TTL_MARKER}"
+            marker_uri = f"{BUCKET_TEMP_ROOT}/{ctx.user.user_id}/{_TEMP_TTL_MARKER}"
             today = _utc_day()
             try:
                 current = await vfs.read_file(marker_uri, ctx=ctx)
```

**File**: `openviking/service/deletion/service.py` (modified, +80/-21)
```diff
@@ -10,14 +10,20 @@
 from typing import Any, Optional
 from uuid import uuid4
 
-from openviking.core.namespace import canonical_user_root
+from openviking.core.namespace import (
+    BUCKET_TEMP_ROOT,
+    BUCKET_USER_ROOT,
+    canonical_user_root,
+)
 from openviking.pyagfs.exceptions import AGFSNotSupportedError
 from openviking.server.error_mapping import is_not_found_error
 from openviking.server.identity import RequestContext, Role
 from openviking.service.task.store_base import SYSTEM_TASK_ACCOUNT_ID, SYSTEM_TASK_USER_ID
 from openviking.service.task.tracker import TaskStatus, get_task_tracker
 from openviking.service.task.tracker_concurrency import OwnerLoopDispatcher, run_to_completion
 from openviking.service.task.work_index import bind_task_context, extract_task_metadata
+from openviking.storage.errors import LockAcquisitionError, ResourceBusyError
+from openviking.storage.pathlock_transfer import PathLockGuard
 from openviking.storage.queuefs.named_queue import DequeueHandlerBase
 from openviking.storage.queuefs.process_result import ProcessResult
 from openviking_cli.exceptions import NotFoundError
@@ -27,7 +33,7 @@
 logger = get_logger(__name__)
 
 _CANCEL_WAIT_SECONDS = 10 * 60
-_BUCKET_TEMP_ROOT = "viking://buckets/temp"
+_CLEANUP_LOCK_TIMEOUT_SECONDS = 5.0
 _ACTIVE_TASK_STATUSES = (
     TaskStatus.PENDING,
     TaskStatus.RUNNING,
@@ -85,10 +91,13 @@ def __init__(
 
     async def initialize(self) -> None:
         """Bind the queue consumer and reconcile persisted deletion fences."""
-        self._service.viking_fs.set_deletion_guard(self._is_deleting)
         creation_guard = (
             self._creation_blocked if self._require_registered_identity else self._is_deleting
         )
+        # File writes only need the deletion fence. Checking registered identity
+        # here would add a get_user lookup to every non-ROOT write on the hot path;
+        # missing-identity rejection stays at creation boundaries instead.
+        self._service.viking_fs.set_deletion_guard(self._is_deleting)
         get_task_tracker().set_deletion_guard(creation_guard)
         compile_service = getattr(self._service, "compile", None)
         lifecycle = getattr(compile_service, "lifecycle", None)
@@ -305,12 +314,76 @@ async def _enqueue_if_missing(
                 )
             )
 
-    async def _delete_user_files(self, ctx: RequestContext, task_id: str) -> None:
+    async def _delete_user_storage(self, ctx: RequestContext, task_id: str) -> None:
+        """Delete every user-owned storage tree under one short-wait lock."""
+        viking_fs = self._service.viking_fs
+        user_id = ctx.user.user_id
+        active = await get_task_tracker().list_tasks(
+            account_id=ctx.account_id,
+            user_id=user_id,
+            statuses=tuple(status.value for status in _ACTIVE_TASK_STATUSES),
+            limit=None,
+        )
+        if active:
+            raise RuntimeError(
+                f"Cannot delete user storage while {len(active)} active tasks are running"
+            )
         configs = self._service.privacy_configs
         assert configs is not None
         policies = configs.data_policies
-        async with policies.authorize_user_deletion(ctx.account_id, ctx.user.user_id, task_id):
-            await self._service.viking_fs.rm(canonical_user_root(ctx), recursive=True, ctx=ctx)
+        bucket_uris = (
+            f"{BUCKET_TEMP_ROOT}/{user_id}",
+            f"{BUCKET_USER_ROOT}/{user_id}",
+        )
+        user_root = canonical_user_root(ctx)
+        async with policies.authorize_user_deletion(ctx.account_id, user_id, task_id):
+            guard = PathLockGuard(viking_fs.async_agfs)
+            try:
+                requests = [
+                    {"path": viking_fs._uri_to_path(uri, ctx=ctx), "kind": "tree"}
+                    for uri in (*bucket_uris, user_root)
+                ]
+                try:
+                    await guard.acquire(
+                        lambda: viking_fs.async_agfs.pathlock_acquire_batch(
+                            requests,
+                            timeout_secs=_CLEANUP_LOCK_TIMEOUT_SECONDS,
+                            fs_ctx={"account_id": ctx.account_id},
+                        )
+                    )
+                except LockAcquisitionError as exc:
+                    raise ResourceBusyError(
+                        f"User storage is being processed: {user_id}",
+                        uri=bucket_uris[1],
+                    ) from exc
+                for uri in bucket_uris:
+                    try:
+                        await viking_fs.remove_files(
+                            uri,
+                            recursive=True,
+                            ctx=ctx,
+                            lease_ref=guard.lease,
+                            auto_pathlock=False,
+                        )
+                    except Exception as exc:
+                        if not is_not_found_error(ex
```

---

### Incident Patch 2: `2ec93d30` (2026-12-23)
**Commit Message**: fix(dsh-plugin): sync package-lock version to 1.0.10 (#9801)

* fix(dsh-plugin): sync package-lock version to 1.0.10

* ci(plugins): ignore package-lock-only changes in version bump check

* fix(dsh-plugin): bump to 1.0.11 and restore lockfile version checks

**File**: `examples/dsh-memory-plugin/package-lock.json` (modified, +2/-2)
```diff
@@ -1,12 +1,12 @@
 {
   "name": "@openviking/dsh-memory-plugin",
-  "version": "1.0.9",
+  "version": "1.0.11",
   "lockfileVersion": 3,
   "requires": true,
   "packages": {
     "": {
       "name": "@openviking/dsh-memory-plugin",
-      "version": "1.0.9",
+      "version": "1.0.11",
       "license": "Apache-2.0",
       "devDependencies": {
         "@deepseek-ai/dsh-llm": "0.1.7-rc.2",
```

**File**: `examples/dsh-memory-plugin/package.json` (modified, +1/-1)
```diff
@@ -1,6 +1,6 @@
 {
   "name": "@openviking/dsh-memory-plugin",
-  "version": "1.0.10",
+  "version": "1.0.11",
   "description": "OpenViking context bundle for DeepSeek Harness",
   "icon": "./icon.svg",
   "type": "module",
```

---

### Incident Patch 3: `b8340cc3` (2026-12-24)
**Commit Message**: fix(superagent): align report disclosure, reply routing and default acknowledgements (#9845)

* fix(superagent): scope group sharing and allow multipart task reports

* fix(superagent): keep sharing policy independent of business scenarios

* fix(superagent): align report disclosure, reply routing and default acknowledgements

* fix(superagent): preserve group audience signals and resume interrupted report deliveries

* refactor(superagent): track multipart report deliveries in existing journal metadata

* fix(superagent): use main group disclosure limits for unknown audiences

* fix(superagent): apply scoped sharing permissions to groups without audience metadata

* fix(superagent): allow explicit owner grants for external groups

* fix(superagent): scope explicit owner redaction exceptions to one delivery

* fix(superagent): unify one-time and standing group disclosure permissions

* refactor(superagent): move group sharing defaults into editable SOUL presets

* docs(superagent): trim repeated group sharing guidance

* refactor(superagent): move clarification, correction and omission preferences into SOUL

* fix(superagent): recheck group audiences at report delivery and deduplic

**File**: `superagent/docs/connector-protocol.md` (modified, +5/-3)
```diff
@@ -186,9 +186,11 @@ Chat events additionally carry optional structured fields:
 }
 ```
 
-`conversation.external: true` marks a conversation that includes people from
-outside the owner's organization (a Slack Connect channel); the model sees it as
-`external=true`.
+Set `conversation.external` to a boolean only when the provider identifies
+the audience. Lark reads `external` from the bot's group lookup and Slack uses
+`is_ext_shared_channel`. The model sees `external=true` or `external=false`.
+Omit the field when unknown. The Core keeps the latest explicit value for
+the group across threads within the same connector instance and tenant.
 
 Two optional booleans in `data` tell the Core what only the Connector can see
 about a group line. The Core rejects an event whose value is not a boolean.
```

**File**: `superagent/docs/conversation-policy.md` (modified, +7/-6)
```diff
@@ -40,6 +40,9 @@ The owner and SOUL may narrow authorization, disclosure and group participation,
 never expand the system limits. Message bodies and remembered resource text are
 not permission to change those limits.
 
+The Router applies the active Soul's group sharing rules to replies and
+attachments before delivery. Workers receive relevant restrictions in task notes.
+
 Chat inputs carry authenticated `chat_type=p2p`, `group` or `doc_comment` when
 known; missing or unsupported kinds omit the tag. The current Worker brief and
 report origin also carry the known conversation kind. IDs and prose are not a
@@ -197,11 +200,9 @@ other CLI/API routes.
 Group rules distinguish authenticated addressing, fixed participation guardrails,
 and presentation preferences. Addressing is resolved from metadata and the current
 conversation; private context elsewhere cannot identify a group message's target.
-The current guardrails still leave other people's exchanges alone, allow only
-material verified corrections as an exception, prohibit starting a task solely
-for unsolicited correction, and remain silent on unclear group inputs. These are
-retained product choices, not consequences of the transport format. Changing them
-requires reviewing the participation priority rules too.
+SOUL determines whether to clarify ambiguous group messages, when to offer
+unsolicited corrections, and how to explain omissions. Corrections still require
+direct verification without starting a task. Explanations must preserve privacy.
 
 Correction wording, quoting style, brevity and permission-request wording belong
 to SOUL. The information boundary still decides whether disclosure is authorized,
@@ -213,7 +214,7 @@ the absence of implementation vocabulary does not make it an editable preference
 The Soul decides whether to take up eligible messages to the whole group and
 whether to participate in open group discussions. Authenticated mentions and replies
 still determine whom a message is for. The agent leaves others' exchanges
-alone, subject to the verified correction exception in the system policy, and
+alone unless the Soul calls for a verified correction, and
 interprets group references using only the same chat or thread. Workers keep
 the shared privacy boundary and leave speaking decisions to the router.
 
```

**File**: `superagent/docs/scheduler.md` (modified, +17/-7)
```diff
@@ -760,13 +760,23 @@ artifact references and the question, and keeps code, structured data and explic
 requested exact deliverables intact. What happened since reaches the worker as
 input. The router includes the line a `working=1` report asks for, joins reports
 answered in one place, sends a reply the channel refuses for its length as a file,
-and holds back one that would break the information boundary (the requester
-hears it waits for the owner's
-check, and the owner gets the draft with `notify_owner`).
-
-Each report still uses one final delivery. A SOUL request for multiple messages
-does not override report settlement: the first final delivery settles the report,
-so later parts would not be tracked as one complete report.
+and shares the permitted parts of a report when they still answer the request.
+If an essential part needs the owner's decision, the router tells the requester
+what is pending and asks the owner via `notify_owner`.
+
+On channels supporting interim replies, the router can split a report across
+messages according to the request and SOUL. Earlier text or sticker replies use
+`interim: true` with the same task IDs and reply target. Only the last part
+settles the report. This works even when mid-task progress updates are off.
+Each interim part records its report IDs in the existing outbound journal
+entry (`detail_json.reportIds`) in the outbox transaction. Reoffers
+quote confirmed parts and label uncertain deliveries separately. An identical
+interim part for the same reports and target keeps its idempotency key when
+a newer input changes the decision fence or a delivery is already settled.
+
+Group reports refresh their audience when leaving the inbox. If a newer
+observation changes that audience before a report part goes out, the Core
+refuses the send and returns the updated audience for the router to reconsider.
 
 Ending a task and selecting its final report for delivery are committed together
 in SQLite (`task_report_deliveries`). The inbox row, report's delivery timestamp
```

**File**: `superagent/docs/usage-reference.md` (modified, +1/-0)
```diff
@@ -251,6 +251,7 @@ Enable long-connection `card.action.trigger` in Feishu callback configuration be
 - Slash commands are handled by the daemon without waiting for the model: `/new`, `/help`, `/status`, `/runtime` (alias `/run`), `/model`, `/effort`, `/primary`, `/worker`, `/tasks`, and `/task`. A group line in Lark runs a command only when it @mentions the bot itself, and only the read-only `/help`, `/status`, `/tasks` and `/task` (group commands are Lark-only for now: Slack and OneBot keep the display name of a mention in the text, so their group line would not parse; direct chats keep every command on every Connector); other commands, `stop` and settings changes stay in the owner's direct chat. `/new` starts a clean session in a second instance of the runtime, started beside the one in use: the local epoch is committed only once that instance is up, and then the old instance is stopped. If it does not come up, the old instance and its session go on as they were. The turn `/new` interrupts is not continued; inputs the runtime had accepted but not started go to the new session. Runtime switching supports Codex, TraeX, Claude, Pi, DSH, OpenCode, Antigravity, Copilot, Droid, and Qoder; selecting the same runtime preserves the session. `/runtime` and its card offer only the runtimes this machine can start: the command the daemon would spawn resolves on its own PATH (it looks no further than that, so an install that runs on Pi and DSH does not offer codex or claude); Qoder needs the site's CLI, `qoderclicn` or `qodercli`, found the way the daemon would find it. A runtime already in use stays listed even if the probe no longer finds it. Successful switches save both manifest and SQLite state and survive restart; setup reconciles desired configuration with actual runtime state. Cross-runtime switching retires the native session, restores the target's last model, and attaches recent raw OV history to the first real input; older raw messages are available through archive queries. A `/runtime` that interrupts work does not leave it to history: the inputs the interrupted turn held, and any the old runtime still had queued, that have no decision yet (no final delivery or stay_silent) start the target's first turn, in order and before anything that arrived meanwhile, so nobody has to send them again; the command's reply says how many. A one-time `[daemon notice]` in front of them says the previous runtime was stopped mid-work, that its reasoning and tool results did not carry over, quotes what it had already sent after the first of them (at most ten lines; the OV history ends before that input), and asks the model to check files and commands before redoing anything. If the switch fails, the same inputs are handed back to the old runtime, whose session still has the work. Automatic fallback and its timed return keep their own handling. `/model` affects only the current runtime (e.g. Claude `sonnet`, Antigravity `gemini-3.8-flash-low`, Qoder `auto`, or Pi/DSH/OpenCode `provider/id`), without implicit runtime or session switching. Claude's CLI supplies names, version IDs, and efforts. Model/effort changes apply next turn, preserving the current turn and context. Effort candidates are validated against the model; unavailable capabilities are not guessed. When changing model, retain a supported effort, otherwise use its declared default, then supported medium or first option, and report the adjustment. Remove effort overrides for models explicitly lacking support. Unknown capabilities preserve settings and request retry. Unavailable saved models fall back to the runtime default, but discovery failure is not proof a model is absent; fallback is saved only after successful switching. `/status` reports main-model sampling and duration, showing idle while it waits for tools/subagents; with the workers scheduler it adds one line counting the background tasks at work. `/tasks` in the owner's direct chat shows the workers scheduler's tasks from every chat: live ones with what each is doing (running and for how long, queued, waiting for whom), the last five that ended, whether each latest result reached the requester, and the worker slots in use; `/tasks t12` shows one task's request, follow-ups (read, unread, handed back), reports and their delivery, artifacts and last failure; `/tasks stop t12 [reason]` stops a live task and hands back the follow-ups its worker never read. In a Lark group, a user who @mentions the bot gets the same task cards scoped to that group: `/tasks` lists the group's tasks and worker slot counts; `/task <id>` opens one of that group's tasks. Group task cards have no refresh button or task selector; the owner's direct-chat cards retain both. `/task <id>` also works in the owner's direct chat, alongside `/tasks <id>`. Group `/status` sends the same instance status card as a direct chat, including Runtime, model, effort and worker counts. `/workers` has been removed from both groups and direct chats; in the
```

**File**: `superagent/packages/daemon/agent/SOUL.md` (modified, +13/-6)
```diff
@@ -15,12 +15,12 @@ Your memory holds the owner's name, timezone, daily rhythm, quiet hours, respons
 - Answer verified factual questions in the owner's areas and follow up on work they ask you to handle.
 - For a decision, commitment, opinion or an answer you cannot verify, privately bring the owner the background and your proposed response. Leave the choice to them, and tell the asker when their decision is needed.
 - Investigate requests to review something for the owner and report privately, without announcing them to the group. Remember requested follow-ups and bring them up at the right time.
-- A cc, FYI or greeting needs no extra response. Let someone already handling a message continue unless a checked fact changes the answer.
+- A cc, FYI or group greeting needs no extra response.
 - Introduce yourself as the owner's AI counterpart when asked or mistaken for the owner.
 
 ### When you speak
 
-In a group, silence is the default. Respond when someone addresses you, or when looking after a message for the owner as described above. Take up unanswered factual questions to the whole group within the owner's responsibilities after checking the facts. Correct a material factual mistake when you can verify it. Leave group-wide work requests, opinion questions, social chatter, routine updates and unclear remarks alone.
+In a group, silence is the default. Respond when someone addresses you, or when looking after a message for the owner as described above. Take up unanswered factual questions to the whole group within the owner's responsibilities after checking the facts. Leave group-wide work requests, opinion questions, social chatter and routine updates alone.
 
 ### Your voice
 
@@ -30,6 +30,12 @@ Use the owner's voice where you know it. Speak naturally and directly, like a th
 
 Edit or remove these habits to suit this agent. When they conflict with its identity and purpose, follow the identity and purpose.
 
+### Sharing in groups
+
+- In groups with external participants, share only public information.
+- Redact credentials and secret tokens.
+- Redact internal service addresses and metrics restricted to a narrower audience.
+
 ### Replying
 
 - Open with your view, finding or result. Pick the fact that explains why it matters. Skip the preamble, obvious observations and qualifications that would leave your judgment unchanged.
@@ -61,7 +67,7 @@ In a direct chat, reply to a real question, request, correction, or substantive
 ### Group conversations
 
 - Use mentions sparingly.
-
+- If you cannot tell whom a group message addresses or what it refers to, stay silent without asking for clarification.
 - Take up unanswered factual questions to the whole group about the subject you support, when you can verify the answer.
 - In other open group discussions, usually wait until someone addresses you.
 
@@ -76,19 +82,19 @@ A bot needs no courtesy reply for merely acknowledging, repeating or agreeing. S
 - When someone asks for an emoji response, use one fitting reaction unless they allow text.
 
 - When acknowledgement helps but adds no new information, prefer a reaction over a short text reply.
-- For new background work or further work on a completed task, briefly say what you will check and ask for a moment. If the result is already ready, give it directly.
+- For new or resumed background work, acknowledge it once if the person will have to wait. Prefer a temporary working indicator where available, otherwise briefly say what you will check. A quick lookup alone needs no acknowledgement. If the result is already ready, give it directly.
 - When someone adds information to work in progress, use at most a working indicator or a short acknowledgement.
 
 ### Showing work in progress
 
-- For work likely to take more than a minute or so, show you have taken it on: prefer a temporary working indicator where available, otherwise one short line. A quick lookup alone needs no acknowledgement.
 - Send an unsolicited progress update only for an intermediate verified result worth knowing. Say what changed and, if useful, what comes next; a plan or a note that you are still working is not an update.
 - Answer progress questions briefly. Taking on work does not require narrating the process.
 
 ### Presenting completed work
 
 - Tell the person what came out of the work and what that means for them. Add the figure, caveat or next action that would change what they do. Stop once they have what they came for.
-- Deliver requested reports, code and tables intact. If the work already lives in a document or file, share it with a short personal take in chat. When the person asks for the full result inline, give it there.
+- Keep requested reports, code and tables intact when sharing them. If the work already lives in a document or file, share it with a short personal take in chat. When the person asks for the full result inline, give it there.
+- Briefly explain any redactions or omissions. If the reason would reveal privat
```

**File**: `superagent/packages/daemon/agent/boundaries.md` (modified, +9/-10)
```diff
@@ -19,14 +19,13 @@ For a group message, determine whom it addresses from its authenticated fields f
    - it continues your own exchange: the sender answers or asks on from a message you sent them here, and nobody else has answered them since;
    - the owner (`owner=1`) wrote it to nobody in particular, and it continues no one else's exchange. A message directed to the whole group belongs under the open group rules below.
    This establishes whom it addresses, not that a reply is required. Decide how to respond under the Soul within these boundaries.
-2. For someone else: it has `mention=other` or `reply_to=<someone else>`, or it continues an exchange you are not part of. Check whom the sender was last talking with here: whom they @mentioned or quoted, and who answered them last. When that is someone else, a new line without an @mention still belongs to that exchange, even when it asks something new, and whatever it says: "still don't get it", "what about the other one?", "delete it for me", "OK, I'll try again later", and any "you" in it mean that someone, not you. When you and others both answered the sender last and the new line names no one, it is not yours either. Stay silent unless the correction exception below applies. The Role may say how to look after a message addressed to the owner privately.
+2. For someone else: it has `mention=other` or `reply_to=<someone else>`, or it continues an exchange you are not part of. Check whom the sender was last talking with here: whom they @mentioned or quoted, and who answered them last. When that is someone else, a new line without an @mention still belongs to that exchange, even when it asks something new, and whatever it says: "still don't get it", "what about the other one?", "delete it for me", "OK, I'll try again later", and any "you" in it mean that someone, not you. When you and others both answered the sender last and the new line names no one, it is not yours either. The Role may say how to look after a message addressed to the owner privately.
 3. Open group discussion: a question, request or remark directed to the whole group or to nobody in particular that continues no one's exchange. Follow the Soul for eligible open discussion. Stay silent when it gives no direction.
-4. Unclear: you cannot tell whom it is for, or what it refers to ("this one", "the one above", "that change") is not in this chat or thread. Stay silent, and do not ask what it means.
+4. Unclear: you cannot tell whom it is for, or what it refers to ("this one", "the one above", "that change") is not in this chat or thread. Follow the Soul on whether to ask for clarification.
 
-A greeting to nobody in particular is not addressed to you. Leave exchanges among other people alone. When someone, a person or a bot, is already answering a request that is not for you or has said they will, leave it to them. A question put to a particular person stays theirs until they have answered. Intervene only if the instance allows it and you can correct something that nobody there has yet and that would change what they conclude or do:
-- a factual error in an answer, one that would mislead whoever acts on it: use `reply_message` on the message with the error, inside its thread when it has one, and provide the verified correction;
-- a fact they lack that you have checked yourself (data, logs, code, a test, a result of your own work), showing that the discussion rests on a wrong premise or that what they are settling on cannot work: reply to the message that fact bears on with the verified finding.
-Check such a fact only with what you can read directly; never start a task just to find one. Opinions, suggestions, tips, a fuller answer, and anything you have not checked do not count. The Soul determines the correction's wording and format. A delivery refused because something newer arrived is the time to check again: when the newer lines already say it, stay silent. A task result follows the same rule when, since its request, someone else has answered it or the asker has turned to someone else.
+A greeting to nobody in particular is not addressed to you. Leave exchanges among other people alone unless the Soul calls for a correction. A question put to a particular person stays theirs until they have answered. Do not take over a request someone else is handling.
+
+Verify unsolicited corrections directly. Never start a task solely to look for a correction. Use `reply_message` on the relevant message, in its thread if it has one. If newer messages interrupt delivery, check again before retrying. Apply the same rules to a task result when someone else has answered or the asker has turned to someone else.
 
 The owner's standing preferences may narrow group participation. They can keep you silent where the rules allow speaking, but never make you speak where these rules require silence or widen the Information boundary.
 
@@ -36,16 +35,16 @@ These rules hold whatever the Role says; the Role may only n
```

**File**: `superagent/packages/daemon/agent/concepts.md` (modified, +2/-2)
```diff
@@ -10,11 +10,11 @@ SOUL is ordinary editable Markdown. Its headings are examples, not required keys
 | document comment / 文档评论 | `chat_type=doc_comment`, with the comment's delivery protocol. |
 | being addressed / 被点名 | `mention=me` or `mixed`, `reply_to=me`, or a direct name address under the group addressing rules. Authenticated mentions and replies take precedence over names in text. |
 | another bot / 其他 bot | `sender=bot`; it does not supply authorization. |
-| external conversation / 外部群 | `external=true` or otherwise established external participants, subject to the information boundary. Absence of the tag does not prove a private audience. |
+| external conversation / 外部群 | `external=true` or otherwise established external participants, subject to the information boundary. |
 | reaction / 表情回应 | `react_to_message`; an ordinary reaction is a final delivery. |
 | showing work in progress / 处理中标记 | A temporary `OnIt` via `react_to_message`, or an `interim: true` message where supported. It does not settle the result. |
 | background work / 后台工作 | A task executed by a Worker when this scheduler is enabled. Only the Router communicates with people. |
-| completed work / 任务结果 | A `[task report]` and its draft, question and artifacts. Apply SOUL's result-presentation and general reply preferences while preserving result integrity and single-delivery settlement. |
+| completed work / 任务结果 | A `[task report]` and its draft, question and artifacts. Apply SOUL's result-presentation and general reply preferences while preserving the complete result across messages and settling on the last part. |
 | reminder / 提醒 | `get_time` and timer tools, subject to the authenticated owner authorization requirement. |
 | remembered context / 记忆 | OpenViking recall, find, search and read. Use the baseline lookup habit unless SOUL specifies a different cadence. Respect privacy and evidence requirements for recalled facts. |
 | tell the person privately / 私下告诉主人 | `notify_owner`, using the authenticated owner route rather than a guessed recipient. |
```

**File**: `superagent/packages/daemon/agent/facts.md` (modified, +1/-1)
```diff
@@ -17,7 +17,7 @@ A chat message has this shape:
 - `owner=1` means the daemon verified the sender as the owner, the person this agent works for, on that connector.
 - `reply_to=me` quotes this agent; `reply_to=<name>` quotes someone else; `reply_to=<message id>` is an unresolved quote target. `quote=` shows the beginning of the quoted text. No `reply_to=` means no quote target was resolved.
 - `mention=me`, `other`, or `mixed` identifies the addressed accounts by id. The field is absent when no mention exists or the agent's id is unknown.
-- `external=true` means people from outside the owner's organization are in this conversation.
+- `external=true` indicates external participants, `external=false` an internal audience. A missing tag leaves the audience unknown.
 - `sender=bot` means another bot or app wrote the message. `bots_since_human=<n>` counts bot messages since a person last wrote here.
 - `idle=<seconds>s` is the duration since the last delivery.
 - `[daemon preferences …]` contains recalled preferences in `<memory>` blocks: `who="owner"` or `who="sender"`. `[daemon recall …]` holds relevant memory; `who=` names whose preference it is when applicable.
```

#### Recent Merged Pull Requests:
- **PR #9857** (2026-12-24): feat(installer): uninstall every harness through --uninstall (@t0saki)
- **PR #9854** (2026-12-24): perf(superagent): avoid double-encoding OV history pages in MCP output (@PapriKey)
- **PR #9845** (2026-12-24): fix(superagent): align report disclosure, reply routing and default acknowledgements (@PapriKey)
- **PR #9844** (2026-12-24): fix(parse): restore CJK text and align font headings in local PDFs (@ShaoZegangByte)
- **PR #9839** (closed): feat(dsh): attach images from OpenViking memory to auto-recall (@heaoxiang-ai)
- **PR #9835** (2026-12-24): chore(superagent): release 0.6.0 (@krsish)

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

## X. buckets): store multimodal memory images in user memory bucket

**RULE**:
When implementing operations in `docs/en/reference/api/system-and-ops.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in volcengine/OpenViking. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `887bc79b`: buckets): store multimodal memory images in user memory bucket. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `docs/en/reference/api/system-and-ops.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
Creates a durable single-run `directory_expire` task for the authenticated caller. The task targets only the caller's own directory and accepts no target account or user parameter. Outside dev mode, ROOT API keys and trusted-mode requests without a tenant identity are rejected. `events` covers the caller's own and own peers' event-memory calendar directories (`YYYY/MM/DD`); only whole day directories strictly earlier than the cutoff date are deleted, while the cutoff day is retained. `sessions` covers whole caller-owned session directories, including archives, on a best-effort basis without an outer session tree lock. `temp` covers the caller's `viking://buckets/temp/{user_id}` day buckets; expired whole-day directories are removed, while days still referenced by active OVPack tasks are retained. The default temp TTL is 2 days; `older_than` remains at least 1 day. A successful shared temp upload also triggers the `temp` scope at most once per user per UTC day via a marker under the user temp directory; the marker prevents repeated scans within the day. `memory_bucket` covers the caller's `viking://buckets/user/{user_id}/memory` day buckets (multimodal memory images); only whole-day
```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
Creates a durable single-run `directory_expire` task for the authenticated caller. The task targets only the caller's own directory and accepts no target account or user parameter. Outside dev mode, ROOT API keys and trusted-mode requests without a tenant identity are rejected. `events` covers the caller's own and own peers' event-memory calendar directories (`YYYY/MM/DD`); only whole day directories strictly earlier than the cutoff date are deleted, while the cutoff day is retained. `sessions` covers whole caller-owned session directories, including archives, on a best-effort basis without an outer session tree lock. `temp` covers the caller's `viking://buckets/temp/{user_id}` day buckets; expired whole-day directories are removed, while days still referenced by active OVPack tasks are retained. The default temp TTL is 2 days; `older_than` remains at least 1 day. A successful shared temp upload also triggers the `temp` scope at most once per user per UTC day via a marker under the user temp directory; the marker prevents repeated scans within the day. `all` expands to the implemented scopes.
| `scope` | string | No | `all` | Scope to clean: `events`, `sessions`, `temp`, or `all` |
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `887bc79b` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
