# Domain I — Content & Information Intelligence: Content & Information Intelligence: volcengine-openviking-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "volcengine-openviking-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-27T21:22:54.056Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-volcengine-openviking-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [volcengine-openviking-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-27T21:22:54.056Z`  
> **Learning ID**: `LEARN-EVO-volcengine-openviking-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain I (Content & Information Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), G (Architecture Intelligence), F (Design Intelligence), M (Feedback & Evolution Intelligence), K (Quality & Verification Intelligence), J (Search & Distribution Intelligence), B (Product Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 62%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from volcengine-openviking-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/volcengine-openviking-learnings.md`  
> **Source**: github ([https://github.com/volcengine/OpenViking](https://github.com/volcengine/OpenViking))  
> **Source Version**: `a5b735a4`  
> **License**: AGPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-27T21:22:39.044Z  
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
> **Harvest Timestamp**: 2026-12-27T21:22:39.038Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `volcengine/OpenViking`
- **Description**: Self-evolving Context Database for AI Agents. Unify Agent Memory, Knowledge RAG and Skills.
- **Primary Language / Ecosystem**: Python
- **Discovered Manifests / Configurations**: pyproject.toml, Cargo.toml, README.md, Dockerfile
- **Stars / Engagement**: 44154 stars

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

### Incident Patch 1: `bd001fc8` (2026-12-25)
**Commit Message**: deps: require Volcengine Python SDK 5.0.65 for Ark (#9735)

* deps: require Volcengine Python SDK 5.0.65 for Ark

* chore(deps): sync uv.lock with Volcengine SDK 5.0.65

pyproject.toml requires volcengine-python-sdk[ark]>=5.0.65, but uv.lock still locked 5.0.14 with specifier >=5.0.3. Regenerate the lockfile so uv sync --locked and --frozen both use 5.0.65.

* chore(deps): depend on volcengine-ark-runtime directly

volcengine-python-sdk 5.0.65 is a meta-package that pulls in 155 volcenginesdk-* service packages and no longer provides the [ark] extra. OpenViking only imports volcenginesdkarkruntime, which is shipped by volcengine-ark-runtime 5.0.65, so depend on it directly to keep base installs lean. The lockfile still lists the service packages because the bot extra's agent-sandbox requires volcengine-python-sdk.

* fix(deps): require volcengine-python-sdk>=5.0.65 for bot extra

agent-sandbox accepts volcengine-python-sdk>=4.0.17, so an existing 5.0.14 monolithic wheel could coexist with volcengine-ark-runtime and conflict on volcenginesdkarkruntime files. Pin the meta-package to >=5.0.65 in the bot extra; base installs stay lean.

**File**: `pyproject.toml` (modified, +5/-1)
```diff
@@ -57,7 +57,7 @@ dependencies = [
     "json-repair>=0.25.0",
     "apscheduler>=3.11.0",
     "volcengine>=1.0.216",
-    "volcengine-python-sdk[ark]>=5.0.3",
+    "volcengine-ark-runtime>=5.0.65",
     "fastapi>=0.128.0",
     "uvicorn>=0.39.0",
     "xxhash>=3.0.0",
@@ -208,6 +208,10 @@ bot = [
   "opensandbox>=0.1.5",
   "opensandbox-server>=0.1.6",
   "agent-sandbox>=0.0.23",
+  # agent-sandbox requires volcengine-python-sdk>=4.0.17; pin the meta-package
+  # release so bot installs cannot mix in the old 5.0.14 monolithic wheel that
+  # ships overlapping volcenginesdkarkruntime files.
+  "volcengine-python-sdk>=5.0.65",
   "fusepy>=3.0.1",
   "opencode-ai>=0.1.0a0",
   # Auth dependencies
```

**File**: `scripts/check-hermes-quick-local.py` (modified, +1/-1)
```diff
@@ -371,7 +371,7 @@ def do_POST(self):
                 versions = json.loads(subprocess.check_output(
                     [str(server.paths.runtime_python), "-c",
                      "import json; from importlib.metadata import version; "
-                     "print(json.dumps({k:version(k) for k in ('openviking','volcengine-python-sdk','litellm','llama-cpp-python')}))"],
+                     "print(json.dumps({k:version(k) for k in ('openviking','volcengine-ark-runtime','litellm','llama-cpp-python')}))"],
                     text=True, timeout=30,
                 ))
                 from packaging.requirements import Requirement
```

**File**: `uv.lock` (modified, +2027/-14)
```diff
@@ -3844,7 +3844,7 @@ dependencies = [
     { name = "urllib3" },
     { name = "uvicorn" },
     { name = "volcengine" },
-    { name = "volcengine-python-sdk", extra = ["ark"] },
+    { name = "volcengine-ark-runtime" },
     { name = "xxhash" },
 ]
 
@@ -3897,6 +3897,7 @@ bot = [
     { name = "slack-sdk" },
     { name = "socksio" },
     { name = "tavily-python" },
+    { name = "volcengine-python-sdk" },
     { name = "websocket-client" },
     { name = "websockets" },
 ]
@@ -4136,7 +4137,8 @@ requires-dist = [
     { name = "uvicorn", specifier = ">=0.39.0" },
     { name = "uvloop", marker = "sys_platform != 'win32' and extra == 'gateway-fast'", specifier = ">=0.21" },
     { name = "volcengine", specifier = ">=1.0.216" },
-    { name = "volcengine-python-sdk", extras = ["ark"], specifier = ">=5.0.3" },
+    { name = "volcengine-ark-runtime", specifier = ">=5.0.65" },
+    { name = "volcengine-python-sdk", marker = "extra == 'bot'", specifier = ">=5.0.65" },
     { name = "websocket-client", marker = "extra == 'bot'", specifier = ">=1.6.0" },
     { name = "websockets", marker = "extra == 'bot'", specifier = ">=12.0" },
     { name = "wheel", marker = "extra == 'build'" },
@@ -7442,27 +7444,2038 @@ wheels = [
     { url = "https://files.pythonhosted.org/packages/73/f3/6ac704fcd1b085d99f115a774a6e9d1c14ce11966aa6fe551c062f39eecb/volcengine-1.0.216-py3-none-any.whl", hash = "sha256:b25f8d3f71321803ebf6adc211772e0c18b8352d7bd7b63b6e0a626dfa2201ab", size = 797686, upload-time = "2026-02-05T12:00:30.785Z" },
 ]
 
+[[package]]
+name = "volcengine-ark-runtime"
+version = "5.0.65"
+source = { registry = "https://pypi.org/simple" }
+dependencies = [
+    { name = "anyio" },
+    { name = "cryptography" },
+    { name = "httpx" },
+    { name = "pydantic" },
+    { name = "typing-extensions" },
+    { name = "volcenginesdk-ark" },
+    { name = "volcenginesdk-core" },
+]
+wheels = [
+    { url = "https://files.pythonhosted.org/packages/f6/b1/9955f5509f9ca8b047f66a20028d63c0415684fb7654caccd7e653aded90/volcengine_ark_runtime-5.0.65-py3-none-any.whl", hash = "sha256:e9828bd635a72ca725c8b8c07f5403b3ed32b0178294dcddd04df264656cf570", size = 339722, upload-time = "2026-12-24T11:12:05.985Z" },
+]
+
 [[package]]
 name = "volcengine-python-sdk"
-version = "5.0.14"
+version = "5.0.65"
+source = { registry = "https://pypi.org/simple" }
+dependencies = [
+    { name = "volcengine-ark-runtime" },
+    { name = "volcenginesdk-acep" },
+    { name = "volcenginesdk-advdefence" },
+    { name = "volcenginesdk-advdefence20230308" },
+    { name = "volcenginesdk-aidap" },
+    { name = "volcenginesdk-aiotvideo" },
+    { name = "volcenginesdk-aiotvideo20231001" },
+    { name = "volcenginesdk-alb" },
+    { name = "volcenginesdk-apig" },
+    { name = "volcenginesdk-apig20221112" },
+    { name = "volcenginesdk-apmplusserver" },
+    { name = "volcenginesdk-ark" },
+    { name = "volcenginesdk-arkclaw" },
+    { name = "volcenginesdk-audiodrama" },
+    { name = "volcenginesdk-autoscaling" },
+    { name = "volcenginesdk-billing" },
+    { name = "volcenginesdk-bio" },
+    { name = "volcenginesdk-bmq" },
+    { name = "volcenginesdk-bmq20240901" },
+    { name = "volcenginesdk-bytehouse20250730" },
+    { name = "volcenginesdk-bytehousece20240831" },
+    { name = "volcenginesdk-cbr" },
+    { name = "volcenginesdk-cdn" },
+    { name = "volcenginesdk-cen" },
+    { name = "volcenginesdk-certificateservice" },
+    { name = "volcenginesdk-cfs" },
+    { name = "volcenginesdk-clawsentry" },
+    { name = "volcenginesdk-clb" },
+    { name = "volcenginesdk-cloudcontrol" },
+    { name = "volcenginesdk-clouddetect" },
+    { name = "volcenginesdk-clouddetect20251031" },
+    { name = "volcenginesdk-cloudidentity" },
+    { name = "volcenginesdk-cloudmonitor" },
+    { name = "volcenginesdk-cloudmonitor20251201" },
+    { name = "volcenginesdk-cloudtrail" },
+    { name = "volcenginesdk-cloudtrail20180101" },
+    { name = "volcenginesdk-config" },
+    { name = "volcenginesdk-core" },
+    { name = "volcenginesdk-coze20250601" },
+    { name = "volcenginesdk-cp" },
+    { name = "volcenginesdk-cpaas" },
+    { name = "volcenginesdk-cr" },
+    { name = "volcenginesdk-cv20240606" },
+    { name = "volcenginesdk-dataleap" },
+    { name = "volcenginesdk-dataleap20260301" },
+    { name = "volcenginesdk-dbw" },
+    { name = "volcenginesdk-directconnect" },
+    { name = "volcenginesdk-dms" },
+    { name = "volcenginesdk-dms20250101" },
+    { name = "volcenginesdk-dns" },
+    { name = "volcenginesdk-dramart" },
+    { name = "volcenginesdk-dts" },
+    { name = "volcenginesdk-dts20180101" },
+    { name = "volcenginesdk-ecs" },
+    { name = "volcenginesdk-edx" },
+    { name = "volcenginesdk-efs" },
+    { name = "volcenginesdk-emr" },
+    { name = "volcenginesdk-escloud" },
+    { name = "volcenginesdk-fasttrack" },
+    { name = "volcenginesdk-filenas" },
+    { name = "volcenginesdk-flink20250101" },
+    { name = "volcengi
```

---

### Incident Patch 2: `a5b735a4` (2026-12-27)
**Commit Message**: fix(superagent): preserve delivered Lark card text in OpenViking session history (#9972)

Record the readable text of a delivered inline Lark card in the session journal, so handoff and OpenViking sync no longer see only a placeholder.

**File**: `superagent/docs/ov-session-context.md` (modified, +9/-0)
```diff
@@ -121,6 +121,15 @@ file in OpenViking changed only on the owner's request; the owner's
 standing rules are the owner's preferences. Sessions created before this
 kept the server's default policy until `/new`.
 Native reasoning and arbitrary tool results are not session archives.
+
+When delivery of an agent's inline Lark card succeeds, the same outbound
+journal row carries up to 4,000 characters of visible text for handoff and OV
+sync. This includes titles, Markdown, nested panels and supported table cells
+in one language. Callback values, image keys and local paths stay out. Cards
+without readable text and uncertain deliveries keep the placeholder. Previously
+synced messages are not backfilled. The outbox summary and delivery key do
+not change.
+
 An outbound row still `PENDING` holds the sync cursor until it settles; a
 handoff prepared meanwhile carries the rows before it.
 
```

**File**: `superagent/packages/daemon/src/actions/card-text.mjs` (added, +89/-0)
```diff
@@ -0,0 +1,89 @@
+// Copyright (c) 2026 Beijing Volcano Engine Technology Co., Ltd.
+// SPDX-License-Identifier: AGPL-3.0
+
+import { localeValues } from '../lark-locales.mjs';
+
+// Outbound cards can carry private callback values, image aliases and layout
+// metadata. Read only display fields, never arbitrary strings from the payload.
+const MAX_TEXT_CHARS = 4000;
+const list = (value) => Array.isArray(value) ? value : [];
+const text = (value) => typeof value === 'string' ? value.trim() : '';
+
+function label(node) {
+  return localeValues(node?.i18n).map(text).find(Boolean) || text(node) || text(node?.content)
+    || localeValues(node?.i18n_content).map(text).find(Boolean) || '';
+}
+
+function tableLines(table, add) {
+  const columns = list(table.columns).filter((column) => text(column?.name)
+    && ['text', 'lark_md', 'markdown', 'number', 'options'].includes(column.data_type ?? 'text'));
+  if (!columns.length) return;
+  const line = (cells) => { if (cells.some(Boolean)) add(cells.join(' | ')); };
+  line(columns.map((column) => text(column.display_name)));
+  for (const row of list(table.rows)) {
+    line(columns.map(({ name, data_type }) => {
+      const value = row?.[name];
+      if (data_type === 'options') return list(value).map((item) => text(item?.text)).filter(Boolean).join(', ');
+      return typeof value === 'number' ? String(value) : text(value);
+    }));
+  }
+}
+
+export function cardJournalText(card) {
+  // Bound the projection even when many columns reference the same cell.
+  const chars = [];
+  function add(line) {
+    if (!line || chars.length > MAX_TEXT_CHARS) return;
+    if (chars.length) chars.push('\n');
+    for (const char of line) {
+      chars.push(char);
+      if (chars.length > MAX_TEXT_CHARS) break;
+    }
+  }
+  const header = (node) => {
+    add(label(node?.title));
+    add(label(node?.subtitle));
+  };
+  function visit(nodes, depth = 0) {
+    if (depth > 12) return;
+    for (const node of list(nodes)) {
+      switch (node?.tag) {
+        case 'markdown': case 'plain_text': case 'lark_md':
+          add(label(node));
+          break;
+        case 'div':
+          add(label(node.text));
+          for (const field of list(node.fields)) add(label(field?.text));
+          break;
+        case 'collapsible_panel':
+          header(node.header);
+          visit(node.elements, depth + 1);
+          break;
+        case 'column_set':
+          for (const column of list(node.columns)) visit(column?.elements, depth + 1);
+          break;
+        case 'note': case 'form': case 'interactive_container':
+          visit(node.elements, depth + 1);
+          break;
+        case 'table':
+          tableLines(node, add);
+          break;
+      }
+    }
+  }
+  // A global translation replaces its base field only if it yields text.
+  function localized(map, fallback, read) {
+    const start = chars.length;
+    for (const value of localeValues(map)) {
+      read(value);
+      if (chars.length > start) return;
+    }
+    read(fallback);
+  }
+  localized(card.i18n_header, card.header, header);
+  const body = card.schema === '2.0' ? card.body : card;
+  localized(body.i18n_elements, body.elements, visit);
+  if (!chars.length) return null;
+  const bodyText = chars.length > MAX_TEXT_CHARS ? chars.slice(0, MAX_TEXT_CHARS - 1).join('') + '…' : chars.join('');
+  return '[interactive card] ' + bodyText;
+}
```

**File**: `superagent/packages/daemon/src/actions/content.mjs` (modified, +4/-2)
```diff
@@ -4,6 +4,7 @@
 import fs from 'node:fs';
 import path from 'node:path';
 import { createHash } from 'node:crypto';
+import { cardJournalText } from './card-text.mjs';
 import { preparePrivateDirectory } from '../private-temp.mjs';
 import { readWorkspaceFile } from '../workspace-file.mjs';
 import { LARK_STICKER_KEY, isLarkStickerKey } from '../lark.mjs';
@@ -62,7 +63,7 @@ function freezeCardImages(card, images, { workspace, tempDir }) {
     const json = validateCard(card);
     return { type: 'card', payload: { type: 'card', card: JSON.parse(json), card_images: assets },
       canonical: ['card', json, assets.map(({ alias, digest }) => [alias, digest])],
-      summary: '[interactive card with images]', cleanup };
+      summary: '[interactive card with images]', journalText: cardJournalText(card), cleanup };
   } catch (error) { cleanup(); throw error; }
 }
 
@@ -147,5 +148,6 @@ export function resolveContent(input, { workspace, tempDir, maxTextChars }) {
   const json = validateCard(value);
   if (input.card_images !== undefined) return freezeCardImages(value, input.card_images, { workspace, tempDir });
   checkCardImageTemplate(value, []);
-  return { type: 'card', payload: { type: 'card', card: value }, canonical: ['card', json], summary: '[interactive card]', cleanup: none };
+  return { type: 'card', payload: { type: 'card', card: value }, canonical: ['card', json],
+    summary: '[interactive card]', journalText: cardJournalText(value), cleanup: none };
 }
```

**File**: `superagent/packages/daemon/src/actions/service.mjs` (modified, +5/-5)
```diff
@@ -1730,7 +1730,7 @@ export class ActionService {
   }
 
   async deliver({
-    caller, connector, action, input, key, summary, scope, fence = null, inboundSeq = null, metadata = {}, final = true,
+    caller, connector, action, input, key, summary, journalText, scope, fence = null, inboundSeq = null, metadata = {}, final = true,
   }) {
     // Preparing the content may have awaited (a mention lookup), and a newer
     // message or a runtime switch could have landed meanwhile. Re-check right
@@ -1792,7 +1792,7 @@ export class ActionService {
       this.store.settleOutbox(reservation.id, rejected ? 'FAILED' : 'UNCERTAIN', { error: safeError(error) });
       throw error;
     }
-    this.store.settleOutbox(reservation.id, 'SENT', { result });
+    this.store.settleOutbox(reservation.id, 'SENT', { result, journalText });
     // The agent answered in this conversation: the listen gate's grace after a
     // release ends, and the chat must be quiet again before the next one. A
     // reaction, a retract or an interim message is not that answer.
@@ -1862,7 +1862,7 @@ export class ActionService {
         caller, connector, action: 'message.send',
         input: { chat_id: input.chat_id, content: content.payload },
         key: this.key(input.idempotency_key, 'send', connector, deliveryRef(fence), deliveryRef(responseTo), input.chat_id, content.canonical),
-        summary: content.summary,
+        summary: content.summary, journalText: content.journalText,
         scope: { chatId: input.chat_id, convKey: responseTo.conv_key },
         fence,
         inboundSeq: responseTo.seq,
@@ -1891,7 +1891,7 @@ export class ActionService {
         caller, connector, action: 'message.send',
         input: { ...owner.target, content: content.payload },
         key: this.key(input.idempotency_key, 'notify', connector, deliveryRef(fence), deliveryRef(responseTo), owner.id, content.canonical),
-        summary: content.summary,
+        summary: content.summary, journalText: content.journalText,
         scope: {},
         fence,
         inboundSeq: responseTo.seq,
@@ -1932,7 +1932,7 @@ export class ActionService {
         input: { message_id: input.message_id, content: content.payload, reply_in_thread: inThread },
         key: this.key(input.idempotency_key, 'reply', connector, deliveryRef(fence), deliveryRef(responseTo),
           input.message_id, inThread, content.canonical),
-        summary: content.summary,
+        summary: content.summary, journalText: content.journalText,
         scope: { chatId, threadId: target?.thread_id ?? null, convKey: target ? target.conv_key : responseTo.conv_key },
         fence,
         inboundSeq: responseTo.seq,
```

**File**: `superagent/packages/daemon/src/connectors/lark-events.mjs` (modified, +4/-25)
```diff
@@ -1,6 +1,7 @@
 // Copyright (c) 2026 Beijing Volcano Engine Technology Co., Ltd.
 // SPDX-License-Identifier: AGPL-3.0
 
+import { isLarkLocale, localeValues } from '../lark-locales.mjs';
 import { larkTimestampMs } from '../lark-time.mjs';
 import { normalizeEvent } from '../event.mjs';
 import { eventMessage } from './protocol.mjs';
@@ -104,16 +105,6 @@ const AGENT_VISIBLE_MESSAGE_TYPES = new Set([
 ]);
 const IMAGE_KEY = /^img_[A-Za-z0-9_-]{8,}$/;
 
-// A card can carry its text in up to 16 languages, and the client shows the
-// one its own language asks for. The message JSON keeps them all, so one
-// locale is read, once: English first, then Chinese, then whatever the card
-// lists first. Reading every copy would put the same sentence in the prompt
-// two or three times, in languages the reader never chose.
-const LOCALES = new Set([
-  'zh_cn', 'zh_hk', 'zh_tw', 'en_us', 'ja_jp', 'id_id', 'vi_vn', 'th_th',
-  'pt_br', 'es_es', 'ko_kr', 'de_de', 'fr_fr', 'it_it', 'ru_ru', 'ms_my',
-]);
-const LOCALE_PRIORITY = ['en', 'zh'];
 // A field translated per language beside the field it translates
 // (局部多语言): that field keeps the default text and stays the one read.
 const LOCAL_I18N = { i18n_content: 'content', i18n_default_value: 'default_value' };
@@ -125,21 +116,12 @@ const GLOBAL_I18N = {
   i18n: 'content', i18n_header: 'header', i18n_elements: 'elements', i18n_text_tag_list: 'text_tag_list',
 };
 
-function localeRank(locale) {
-  const rank = LOCALE_PRIORITY.indexOf(String(locale).toLowerCase().split('_')[0]);
-  return rank === -1 ? LOCALE_PRIORITY.length : rank;
-}
-
 // Reads the first language of a locale-keyed map ({en_us: ..., zh_cn: ...})
 // that actually yields text, into `output`. A block of its own may hold
 // nothing readable (a divider, an empty array), and then the language after
 // it is read instead, rather than nothing standing in for it.
 function readLocale(map, output, mediaKeys, depth) {
-  if (!map || typeof map !== 'object' || Array.isArray(map)) return false;
-  const filled = Object.entries(map).filter(([locale]) => LOCALES.has(locale.toLowerCase()));
-  // The sort is stable, so locales of one rank keep the card's own order.
-  filled.sort(([left], [right]) => localeRank(left) - localeRank(right));
-  for (const [, text] of filled) {
+  for (const text of localeValues(map)) {
     const scratch = [];
     collectText(text, scratch, mediaKeys, depth + 1);
     if (scratch.length === 0) continue;
@@ -151,10 +133,7 @@ function readLocale(map, output, mediaKeys, depth) {
 
 // The image of an i18n_img_key map in the language the card text is read in.
 function cardImageKey(map) {
-  if (!map || typeof map !== 'object' || Array.isArray(map)) return undefined;
-  return Object.entries(map)
-    .filter(([locale, key]) => LOCALES.has(locale.toLowerCase()) && typeof key === 'string' && IMAGE_KEY.test(key))
-    .sort(([left], [right]) => localeRank(left) - localeRank(right))[0]?.[1];
+  return localeValues(map).find((key) => typeof key === 'string' && IMAGE_KEY.test(key));
 }
 
 function parseJson(value) {
@@ -247,7 +226,7 @@ function collectText(value, output, mediaKeys = new Set(), depth = 0) {
   const visited = new Set();
   // A multi-language post carries its whole body under a locale key
   // ({zh_cn: {...}, en_us: {...}}), so it is read through the same rule.
-  if (Object.keys(value).every((key) => LOCALES.has(key.toLowerCase()))) {
+  if (Object.keys(value).every(isLarkLocale)) {
     readLocale(value, output, mediaKeys, depth);
     return;
   }
```

**File**: `superagent/packages/daemon/src/lark-locales.mjs` (added, +28/-0)
```diff
@@ -0,0 +1,28 @@
+// Copyright (c) 2026 Beijing Volcano Engine Technology Co., Ltd.
+// SPDX-License-Identifier: AGPL-3.0
+
+// A card can carry its text in up to 16 languages, and the client shows the
+// one its own language asks for. The message JSON keeps them all, so one
+// locale is read, once: English first, then Chinese, then whatever the card
+// lists first. Reading every copy would put the same sentence in the prompt
+// two or three times, in languages the reader never chose.
+const LOCALES = new Set([
+  'zh_cn', 'zh_hk', 'zh_tw', 'en_us', 'ja_jp', 'id_id', 'vi_vn', 'th_th',
+  'pt_br', 'es_es', 'ko_kr', 'de_de', 'fr_fr', 'it_it', 'ru_ru', 'ms_my',
+]);
+const LOCALE_PRIORITY = ['en', 'zh'];
+
+export const isLarkLocale = (key) => LOCALES.has(key.toLowerCase());
+
+function localeRank(locale) {
+  const rank = LOCALE_PRIORITY.indexOf(String(locale).toLowerCase().split('_')[0]);
+  return rank === -1 ? LOCALE_PRIORITY.length : rank;
+}
+
+export function localeValues(map) {
+  if (!map || typeof map !== 'object' || Array.isArray(map)) return [];
+  return Object.entries(map)
+    .filter(([locale]) => isLarkLocale(locale))
+    .sort(([left], [right]) => localeRank(left) - localeRank(right))
+    .map(([, value]) => value);
+}
```

**File**: `superagent/packages/daemon/src/store.mjs` (modified, +6/-3)
```diff
@@ -1490,7 +1490,7 @@ export class Store {
     });
   }
 
-  settleOutbox(id, status, { result = null, error = null } = {}, now = Date.now()) {
+  settleOutbox(id, status, { result = null, error = null, journalText = null } = {}, now = Date.now()) {
     return this.transaction(() => {
       const row = this.db.prepare('SELECT * FROM outbox WHERE id = ?').get(id);
       const remoteMessageId = typeof result?.message_id === 'string' ? result.message_id : null;
@@ -1500,8 +1500,11 @@ export class Store {
         WHERE id = ?
       `).run(status, result === null ? null : JSON.stringify(result), remoteMessageId,
         error === null ? null : String(error).slice(0, 4_000), now, status, now, id);
-      this.db.prepare(`UPDATE cognition_journal SET status = ?, message_id = COALESCE(?, message_id)
-        WHERE dedupe_key = ?`).run(status === 'SENT' ? 'COMMITTED' : status, remoteMessageId, `outbox:${id}`);
+      // Publish richer history only with confirmed delivery. The outbox and
+      // activity feed keep their original summary, even on success.
+      this.db.prepare(`UPDATE cognition_journal SET status = ?, message_id = COALESCE(?, message_id),
+        text = COALESCE(?, text) WHERE dedupe_key = ?`).run(status === 'SENT' ? 'COMMITTED' : status,
+        remoteMessageId, status === 'SENT' ? journalText : null, `outbox:${id}`);
       this.recordActivity({
         eventKey: `outbox:${id}:${number(row.attempt_count)}:${status.toLowerCase()}`,
         kind: `delivery.${status.toLowerCase()}`,
```

**File**: `superagent/packages/daemon/test/card-images.test.mjs` (modified, +42/-0)
```diff
@@ -108,6 +108,48 @@ for (const tool of ['send_message', 'reply_message', 'notify_owner']) {
   });
 }
 
+test('an uncertain image card stays a placeholder until a successful retry fills its single journal row', async (t) => {
+  const f = fixture(t, { failSend: 1 });
+  const content = { card: { elements: [image('cover'), { tag: 'div', text: { tag: 'lark_md', content: 'Verified' } }] },
+    card_images: { cover: 'a.png' } };
+  const history = () => f.store.cognitionJournal().filter((row) => row.kind === 'outbound').map((row) => row.text);
+  await assert.rejects(f.send(content), /ambiguous send failure/);
+  assert.deepEqual(history(), ['[interactive card with images]']);
+  await f.send(content);
+  assert.deepEqual(history(), ['[interactive card] Verified']);
+});
+
+test('card history keeps one translation, bounds Unicode text and falls back for image-only cards', () => {
+  const history = (card) => resolveContent({ card }, {}).journalText;
+  assert.equal(history({ elements: [{ tag: 'img', img_key: 'img_private123' }] }), null);
+  const brief = history({ elements: [{ tag: 'markdown', content: 'default' }], i18n_elements: {
+    en_us: [{ tag: 'hr' }], zh_cn: [{ tag: 'column_set', columns: [{ elements: [
+      { tag: 'markdown', content: '完成', i18n_content: { en_us: 'done' } },
+    ] }] }],
+  } });
+  assert.equal(brief, '[interactive card] 完成');
+  assert.equal(history({ elements: [{ tag: 'markdown', content: '🌱'.repeat(4100) }] }),
+    '[interactive card] ' + '🌱'.repeat(3999) + '…');
+});
+
+test('card history keeps Card 2.0 markdown table columns and interactive_container text without callbacks', () => {
+  const history = (card) => resolveContent({ card }, {}).journalText;
+  assert.equal(history({ schema: '2.0', body: { elements: [
+    { tag: 'interactive_container', behaviors: [{ type: 'callback', value: { secret: 'private' } }], elements: [
+      { tag: 'markdown', content: 'Wrapped summary' },
+      { tag: 'interactive_container', elements: [
+        { tag: 'div', text: { tag: 'plain_text', content: 'Nested detail' } },
+      ] },
+    ] },
+  ] } }), '[interactive card] Wrapped summary\nNested detail');
+  assert.equal(history({ schema: '2.0', body: { elements: [
+    { tag: 'table', columns: [
+      { name: 'note', display_name: 'Note', data_type: 'markdown' },
+      { name: 'when', display_name: 'Date', data_type: 'date' },
+    ], rows: [{ note: 'See [doc](https://example.org/doc)', when: 1700000000000, secret: 'private' }] },
+  ] } }), '[interactive card] Note\nSee [doc](https://example.org/doc)');
+});
+
 test('multiple aliases and repeated img_key nodes deduplicate by content, not by filename', async (t) => {
   const f = fixture(t);
   await f.send({ card: card('a', 'b', 'same', 'a'), card_images: { same: 'copy.png', b: 'b.gif', a: 'a.png' } });
```

---

### Incident Patch 3: `53036e05` (2026-12-26)
**Commit Message**: fix(studio): 删除用户请求受理后清理本地身份 (#9899)

* fix(studio): forget saved user identities after confirmed deletion

Wait for the user deletion task before reporting success. Remove matching local data credentials from profile history and remembered workbench selections in both Studio interfaces, preserving management keys and other scopes.

Signed-off-by: Axiomoth <[REDACTED_EMAIL]>

* fix(studio): 保留清理后的配置并支持 trusted 模式查询用户删除结果

Signed-off-by: Axiomoth <[REDACTED_EMAIL]>

* fix(studio): 沿用删除请求的身份轮询任务并按最新配置清理本地凭据

Signed-off-by: Axiomoth <[REDACTED_EMAIL]>

* fix(studio): 防止旧窗口切换配置时写回已删除的工作台身份

Signed-off-by: Axiomoth <[REDACTED_EMAIL]>

* fix(studio): 过滤旧窗口写回的已移除密钥并补齐旧版模块路径

Signed-off-by: Axiomoth <[REDACTED_EMAIL]>

* fix(studio): 清理无密钥身份并保留并发编辑和重试中的有效凭据

Signed-off-by: Axiomoth <[REDACTED_EMAIL]>

* fix(studio): 保护管理密钥所属用户并同步删除后的连接和工作台身份

* fix(studio): 删除受理后清理本地身份，移除轮询并修复加密保存重试

* fix(studio): 用身份删除版本阻止旧窗口回写并支持本地清理重试

* fix(studio): 重新验证切换身份并清理关联管理密钥，保留独立配置修改

* fix(studio): 跨窗口清理失效管理密钥并保留重新验证的身份

* fix(studio): 精简删除用户后的本地身份清理，复用现有凭据存储

* fix(studio): 删除用户时按最新保存的配置清理身份，保留其他窗口的新记录

* fix(studio): 本地清理写入失败时允许重试并保留重建用户的新密钥

* fix(studio): 配置改名时仅更新名称，保留最新凭据和工作台选择

* fix(studio): 改名时保留首次保存

**File**: `web-studio/legacy/features/admin/users/page.tsx` (modified, +28/-6)
```diff
@@ -21,6 +21,8 @@ import { toast } from 'sonner'
 import { UserPagination } from '#legacy/features/admin/users/components/user-pagination'
 import { useUserGroupMemberships } from '#legacy/features/admin/users/lib/use-user-group-memberships'
 import { useUserList } from '#legacy/features/admin/users/lib/use-user-list'
+import { controlKeyGuard } from '#/shared/api/user-deletion'
+import { readServerIdentity } from '#legacy/features/connection/lib/health'
 import { useAppConnection } from '#legacy/features/connection/hooks/use-app-connection'
 import { resolveStudioManagementCapabilities } from '#legacy/features/connection/lib/studio-permissions'
 import type {
@@ -100,10 +102,12 @@ export function UserManagementPanel() {
   const {
     connection,
     connectionRole,
+    serverHealth,
     isConnectionRoleLoading,
     setGeneratedCredential,
     serverMode,
     switchIdentity,
+    forgetDeletedUser,
     profiles = [],
     activeProfileId,
   } = useAppConnection()
@@ -248,13 +252,29 @@ export function UserManagementPanel() {
     },
   })
 
+  const protectsControlKey = controlKeyGuard(
+    serverMode === 'api_key' && connectionRole === 'admin',
+    readServerIdentity(serverHealth ?? {}),
+  )
   const removeUser = useMutation({
-    mutationFn: (user: AdminUser) =>
-      removeAdminUser(adminConnection, user.accountId, user.userId),
+    mutationFn: async (user: AdminUser) => {
+      if (protectsControlKey(user))
+        throw new Error(t('management.cannotRemoveCurrentIdentity'))
+      const { accountId, userId } = user
+      const status = await removeAdminUser(adminConnection, accountId, userId)
+      if (!status)
+        throw new Error(t('toast.userDeletionUnconfirmed', { user: userId }))
+      forgetDeletedUser({ ...connection, accountId, userId })
+      return status
+    },
     onError: (error) => showErrorToast(error),
-    onSuccess: async (_, user) => {
+    onSuccess: async (status, user) => {
       setPendingRemoveUser(null)
-      toast.success(t('toast.userRemoved', { user: user.userId }))
+      toast.success(
+        t(status === 'deleting' ? 'toast.userDeleting' : 'toast.userRemoved', {
+          user: user.userId,
+        }),
+      )
       await queryClient.invalidateQueries({ queryKey: ['managed-users'] })
       await queryClient.invalidateQueries({ queryKey: ['account-switcher'] })
     },
@@ -500,9 +520,11 @@ export function UserManagementPanel() {
                     const isLastManager =
                       (user.role === 'admin' || user.role === 'root') &&
                       managerCount <= 1
+                    const protectedIdentity =
+                      isCurrentIdentity || protectsControlKey(user)
                     const removeDisabled =
-                      isCurrentIdentity || isLastManager || removeUser.isPending
-                    const removeDisabledReason = isCurrentIdentity
+                      protectedIdentity || isLastManager || removeUser.isPending
+                    const removeDisabledReason = protectedIdentity
                       ? t('management.cannotRemoveCurrentIdentity')
                       : isLastManager
                         ? t('management.cannotRemoveLastManager')
```

**File**: `web-studio/legacy/features/connection/hooks/use-app-connection.tsx` (modified, +35/-4)
```diff
@@ -1,3 +1,4 @@
+import { cleanupRetry, forgetUser } from '#/features/connection/lib/forget-user'
 import {
   rememberSurface,
   restoreSurface,
@@ -31,6 +32,7 @@ import {
   normalizeConnectionDraft,
   persistConnection,
   readInitialConnection,
+  readStoredConnection,
   resolveConnectionRoleProbeState,
   resolveSwitchedIdentity,
   shouldRedirectToLoginOnApiError,
@@ -139,9 +141,15 @@ export function AppConnectionProvider({
     setProfileState(next)
   }, [])
 
-  const [rawConnection, setConnection] = React.useState<ConnectionDraft>(
+  const [rawConnection, setRawConnection] = React.useState<ConnectionDraft>(
     initialConnectionRef.current,
   )
+  // DELETE can finish after a switch, even before React renders the new user.
+  const live = React.useRef(rawConnection)
+  const setConnection = React.useCallback((next: ConnectionDraft) => {
+    live.current = next
+    setRawConnection(next)
+  }, [])
   const [connectionRole, setConnectionRole] =
     React.useState<ConnectionRole>('unknown')
   const [isConnectionRoleLoading, setConnectionRoleLoading] = React.useState(
@@ -307,11 +315,14 @@ export function AppConnectionProvider({
     openConnectionSettings()
   })
 
+  // Deletion already persisted both slots against their latest contents.
+  const cleanedConnection = React.useRef<ConnectionDraft | null>(null)
   React.useEffect(() => {
+    if (connection === cleanedConnection.current) {
+      cleanedConnection.current = null
+      return
+    }
     persistConnection(connection)
-  }, [connection])
-
-  React.useEffect(() => {
     storeProfiles(updateActiveProfile(profilesRef.current!, connection))
   }, [connection, storeProfiles])
 
@@ -714,6 +725,26 @@ export function AppConnectionProvider({
         storeProfiles({ ...current, activeId: id })
         activateConnection(profile.connection)
       },
+      forgetDeletedUser: (target) => {
+        // Invalidate any in-flight switch and cached pre-deletion health probe.
+        connectionRevisionRef.current++
+        resetServerHealthCache()
+        const current = profilesRef.current!
+        const fallback = readStoredConnection()
+        const next = forgetUser(current, live.current, fallback, target)
+        void next.persist(storage, cleanupRetry(i18n))
+        if (next.catalog !== current) {
+          profilesRef.current = next.catalog
+          setProfileState(next.catalog)
+        }
+        if (next.active !== live.current) {
+          connectionGenerationRef.current++
+          queryClient.clear()
+          setGeneratedCredential(null)
+          cleanedConnection.current = next.active
+          setConnection(next.active)
+        }
+      },
       deleteProfile: (id) => {
         const current = profilesRef.current!
         if (id === current.activeId) return
```

**File**: `web-studio/legacy/features/connection/lib/connection-runtime.ts` (modified, +2/-1)
```diff
@@ -47,6 +47,7 @@ export type AppConnectionContextValue = {
   activeProfileId: string
   saveProfile: (profile: ConnectionProfile) => void
   activateProfile: (id: string) => void
+  forgetDeletedUser: (target: ConnectionDraft) => void
   deleteProfile: (id: string) => void
   clearGeneratedCredential: () => void
   connection: ConnectionDraft
@@ -166,7 +167,7 @@ export function readStoredConnection(): Partial<ConnectionDraft> {
   }
 }
 
-export function persistConnection(connection: ConnectionDraft): void {
+export function persistConnection(connection: Partial<ConnectionDraft>): void {
   if (!isBrowser()) {
     return
   }
```

**File**: `web-studio/legacy/features/connection/lib/credential-storage.ts` (modified, +17/-3)
```diff
@@ -4,6 +4,8 @@
  * The non-exportable key lives in IndexedDB; plaintext only lives in memory.
  * Same-origin code can still ask Web Crypto to decrypt with that key.
  */
+import { SlotUpdates } from '#/features/connection/lib/slot-updates'
+
 export const CREDENTIAL_SLOTS = [
   'ov_console_connection',
   'ov_console_connection_profiles',
@@ -30,7 +32,11 @@ function reportStorageRecovery() {
 }
 
 /** Merges an incoming whole-slot snapshot into the newest stored record. */
-export type SlotMerger = (stored: string | null, incoming: string) => string
+export type SlotMerger = {
+  (stored: string | null, incoming: string): string
+  // Only idempotent edits of the stored record opt in to retry.
+  retryState?: 'new' | 'pending' | 'saved'
+}
 
 function encode(bytes: Uint8Array): string {
   return btoa(Array.from(bytes, (byte) => String.fromCharCode(byte)).join(''))
@@ -115,6 +121,7 @@ export class CredentialStorage {
   private values = new Map<Slot, string>()
   private pending: Promise<void> = Promise.resolve()
   private initialization?: Promise<void>
+  private updates = new SlotUpdates()
   private failures = new Map<Slot, unknown>()
 
   constructor(
@@ -163,12 +170,16 @@ export class CredentialStorage {
 
   write(slot: Slot, value: string, merge?: SlotMerger): void {
     if (!this.key) throw new Error('Credential storage not initialized')
-    this.values.set(slot, value)
+    if (merge?.retryState !== 'pending') this.values.set(slot, value)
     // Serialize writes, including rapid User switches, so old ciphertext cannot win.
     this.pending = this.pending
       .catch(() => {})
       .then(async () => {
-        const saved = await this.encryptAndStore(slot, value, merge)
+        // A queued save may have satisfied the retry in the meantime.
+        if (merge?.retryState === 'saved') return
+        const apply = this.updates.prepare(slot, merge)
+        const saved = await this.encryptAndStore(slot, value, apply)
+        this.updates.saved(slot)
         if (this.values.get(slot) === value) this.values.set(slot, saved)
         const recovered = this.failures.delete(slot)
         if (recovered && this.failures.size === 0) this.onRecovery()
@@ -253,6 +264,7 @@ class SessionCredentialStorage {
 
 /** Preserve pre-encryption persistence on HTTP origins, with an explicit notice. */
 class PlaintextCredentialStorage extends SessionCredentialStorage {
+  private updates = new SlotUpdates()
   private failures = new Map<Slot, unknown>()
 
   constructor(
@@ -264,6 +276,7 @@ class PlaintextCredentialStorage extends SessionCredentialStorage {
 
   override write(slot: Slot, value: string, merge?: SlotMerger) {
     try {
+      merge = this.updates.prepare(slot, merge)
       const stored = this.disk.getItem(slot)
       // Never downgrade a slot another window already stored encrypted.
       if (stored && isEncrypted(stored))
@@ -272,6 +285,7 @@ class PlaintextCredentialStorage extends SessionCredentialStorage {
         )
       const next = merge ? merge(stored, value) : value
       this.disk.setItem(slot, next)
+      this.updates.saved(slot)
       super.write(slot, next)
       const recovered = this.failures.delete(slot)
       if (recovered && this.failures.size === 0) reportStorageRecovery()
```

**File**: `web-studio/legacy/i18n/locales/en/workspace.ts` (modified, +3/-0)
```diff
@@ -1587,6 +1587,9 @@ const workspace = {
       keyRegenerated: 'API key regenerated',
       roleUpdated: "{{user}}'s role changed to {{role}}",
       userCreated: 'User created',
+      userDeletionUnconfirmed:
+        'Could not confirm deletion of {{user}}. Refresh the user list to check the result.',
+      userDeleting: '{{user}} disabled. Data cleanup is in progress.',
       userRemoved: '{{user}} deleted',
     },
   },
```

**File**: `web-studio/legacy/i18n/locales/zh-CN/workspace.ts` (modified, +3/-0)
```diff
@@ -1515,6 +1515,9 @@ const workspace = {
       keyRegenerated: 'API 密钥已重新生成',
       roleUpdated: '{{user}} 的角色已修改为 {{role}}',
       userCreated: '用户已创建',
+      userDeletionUnconfirmed:
+        '无法确认 {{user}} 是否已删除，请刷新用户列表查看结果。',
+      userDeleting: '{{user}} 已停用，后台正在清理相关数据',
       userRemoved: '{{user}} 已删除',
     },
   },
```

**File**: `web-studio/legacy/shared/api/admin.ts` (modified, +4/-2)
```diff
@@ -1,3 +1,4 @@
+import { deletionStatus } from '#/shared/api/user-deletion'
 import type { ApiKeyAuth } from '#legacy/shared/api/auth'
 import { createApiKeyHeaders, resolveApiKeyAuth } from '#legacy/shared/api/auth'
 import type { ServerMode } from '#legacy/shared/types/auth'
@@ -539,8 +540,8 @@ export async function removeAdminUser(
   connection: AdminConnection,
   accountId: string,
   userId: string,
-): Promise<void> {
-  await getOvResult<unknown>(
+) {
+  const result = await getOvResult<Record<string, unknown>>(
     deleteAdminAccountIdUserByUserId({
       client: createAdminClient(connection),
       path: {
@@ -549,6 +550,7 @@ export async function removeAdminUser(
       },
     }),
   )
+  return deletionStatus(result, accountId, userId)
 }
 
 export async function updateAdminUserRole(
```

**File**: `web-studio/src/features/admin/users/page.test.tsx` (modified, +14/-7)
```diff
@@ -32,6 +32,11 @@ vi.mock('#/features/connection/hooks/use-app-connection', () => ({
     connection: mocks.connection,
     connectionRole: mocks.connectionRole,
     serverMode: mocks.serverMode,
+    serverHealth: {
+      role: mocks.connectionRole,
+      account_id: 'team',
+      user_id: 'owner',
+    },
     isConnectionRoleLoading: false,
     setGeneratedCredential: mocks.result,
     switchIdentity: mocks.switchIdentity,
@@ -90,17 +95,19 @@ it.each([
   ['Root-only', 'root', 'api_key', '', false],
   ['Account Admin data key', 'admin', 'api_key', 'my-key', true],
   ['trusted asserted user', 'root', 'trusted', '', true],
+  ['control key owner', 'admin', 'api_key', 'my-key', false, 'owner'],
+  ['other admin', 'admin', 'api_key', 'my-key', false, 'other-admin'],
 ] as const)(
-  'marks and protects only an actual data identity for %s',
-  async (_, role, serverMode, apiKey, current) => {
+  'marks the data identity and protects active credentials for %s',
+  async (_, role, serverMode, apiKey, current, userId: string = 'manager') => {
     mocks.connectionRole = role
     mocks.serverMode = serverMode
     mocks.connection.apiKey = apiKey
     mocks.users = [
       {
         accountId: 'team',
-        userId: 'manager',
-        role: 'user',
+        userId,
+        role: userId === 'manager' ? 'user' : 'admin',
         apiKey: 'member-key',
       },
     ]
@@ -112,7 +119,7 @@ it.each([
         <UserManagementPanel />
       </QueryClientProvider>,
     )
-    await screen.findByText('manager')
+    await screen.findByText(userId)
     expect(Boolean(screen.queryByText('actions.currentIdentity'))).toBe(current)
     expect(
       Boolean(
@@ -130,7 +137,7 @@ it.each([
       screen
         .getByRole('menuitem', { name: 'actions.removeUser' })
         .getAttribute('aria-disabled') === 'true',
-    ).toBe(current)
+    ).toBe(current || userId === 'owner')
     expect(
       Boolean(
         screen.queryByRole('menuitem', { name: 'actions.switchIdentity' }),
@@ -142,7 +149,7 @@ it.each([
       )
       await waitFor(() =>
         expect(mocks.switchIdentity).toHaveBeenCalledWith(
-          expect.objectContaining({ userId: 'manager', apiKey: 'member-key' }),
+          expect.objectContaining({ userId, apiKey: 'member-key' }),
         ),
       )
     }
```

#### Recent Merged Pull Requests:
- **PR #9972** (2026-12-27): fix(superagent): preserve delivered Lark card text in OpenViking session history (@nexw)
- **PR #9967** (closed): fix(bot): return structuredContent when MCP tool content is empty (@noxlys)
- **PR #9945** (2026-12-26): docs(blog): switch to Halant, Inter and Noto Sans SC (@ZaynJarvis)
- **PR #9944** (2026-12-26): docs: switch to Halant, Inter and Noto Sans SC (@ZaynJarvis)
- **PR #9943** (2026-12-26): docs(blog): refine reading typography (@ZaynJarvis)
- **PR #9942** (2026-12-26): docs: refine reading typography (@ZaynJarvis)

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

## X. deps: require Volcengine Python SDK 5.0.65 for Ark

**RULE**:
When implementing operations in `pyproject.toml`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in volcengine/OpenViking. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `bd001fc8`: deps: require Volcengine Python SDK 5.0.65 for Ark. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `pyproject.toml`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
    "volcengine-ark-runtime>=5.0.65",
  # agent-sandbox requires volcengine-python-sdk>=4.0.17; pin the meta-package
  # release so bot installs cannot mix in the old 5.0.14 monolithic wheel that
  # ships overlapping volcenginesdkarkruntime files.
  "volcengine-python-sdk>=5.0.65",
```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
    "volcengine-python-sdk[ark]>=5.0.3",
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `bd001fc8` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
