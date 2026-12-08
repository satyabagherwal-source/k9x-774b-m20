# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: volcengine-openviking-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "volcengine-openviking-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-08T05:33:40.079Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-volcengine-openviking-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [volcengine-openviking-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-08T05:33:40.079Z`  
> **Learning ID**: `LEARN-EVO-volcengine-openviking-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: D (Research & Knowledge Intelligence), G (Architecture Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), F (Design Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 75%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from volcengine-openviking-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/volcengine-openviking-learnings.md`  
> **Source**: github ([https://github.com/volcengine/OpenViking](https://github.com/volcengine/OpenViking))  
> **Source Version**: `efaf7442`  
> **License**: AGPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-08T05:33:30.880Z  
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
> **Harvest Timestamp**: 2026-12-08T05:33:30.874Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `volcengine/OpenViking`
- **Description**: Self-evolving Context Database for AI Agents. Unify Agent Memory, Knowledge RAG and Skills.
- **Primary Language / Ecosystem**: Python
- **Discovered Manifests / Configurations**: pyproject.toml, Cargo.toml, README.md, Dockerfile
- **Stars / Engagement**: 43347 stars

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

### Incident Patch 1: `681aff6b` (2026-12-07)
**Commit Message**: fix(compile): own scheduled tasks, allow add-resource into output dirs, and clarify global policy errors (#8903)

* fix(compile): allow add-resource into compile output directories

Remove the add-resource guard that rejected destinations overlapping compile_target=true directories. Keep compile target tagging and compile-to-compile nesting validation unchanged.

Co-authored-by: TRAE CLI <[REDACTED_EMAIL]>

* fix(compile): protect tagged output directories from resource replacement

Reject add-resource that would delete or replace a tagged Compile output subtree when the import targets an ancestor directory. Explicit writes at or inside the output directory remain allowed.

Preserve compile_target=true when an ordinary tag replace targets a tagged output directory; explicit compile_target=false or a clear operation still removes it.

Co-authored-by: TRAE CLI <[REDACTED_EMAIL]>

* fix(compile): tighten compile-target protection for resource writes

- Reject ancestor imports that add, modify, delete, or replace anything under a tagged Compile output directory, including whole-root replacements.

- Require explicit compile_target=false or tag_mode=clear to remove the marker; ordinary 

**File**: `crates/ragfs/src/global_policy/frontmatter.rs` (modified, +72/-15)
```diff
@@ -71,27 +71,44 @@ fn parse_document(
             "default" => set_once(&mut default_value, value, "default")?,
             "rules" => set_once(&mut rules_value, value, "rules")?,
             _ => {
-                return Err(GlobalPolicyError::invalid(
-                    "policy fields must be type, schema_version, default and rules",
-                ));
+                return Err(GlobalPolicyError::invalid(format!(
+                    "policy field {} is not allowed; allowed fields are type, schema_version, default and rules",
+                    quoted(&key)
+                )));
             }
         }
     }
 
-    let policy_type = expect_string(type_value.ok_or_else(missing_fields)?, "type")?;
+    let policy_type = match type_value.ok_or_else(missing_fields)? {
+        StrictValue::Str(value) => value,
+        other => {
+            return Err(GlobalPolicyError::invalid(format!(
+                "policy field \"type\" must be a string, got {}",
+                yaml_type_name(&other)
+            )));
+        }
+    };
     if policy_type != POLICY_TYPE {
-        return Err(GlobalPolicyError::invalid("invalid policy type"));
+        return Err(GlobalPolicyError::invalid(format!(
+            "invalid policy type: expected {POLICY_TYPE:?}, got {}",
+            quoted(&policy_type)
+        )));
     }
     let schema_version = parse_schema_version(schema_value.ok_or_else(missing_fields)?)?;
-    let default = PolicyEffect::parse(&expect_string(
-        default_value.ok_or_else(missing_fields)?,
-        "default",
-    )?)
-    .ok_or_else(|| GlobalPolicyError::invalid("policy requires an allow/deny default"))?;
+    let default_text = expect_string(default_value.ok_or_else(missing_fields)?, "default")?;
+    let default = PolicyEffect::parse(&default_text).ok_or_else(|| {
+        GlobalPolicyError::invalid(format!(
+            "policy default must be \"allow\" or \"deny\", got {}",
+            quoted(&default_text)
+        ))
+    })?;
     let rules = match rules_value.ok_or_else(missing_fields)? {
         StrictValue::Seq(rules) => rules,
-        _ => {
-            return Err(GlobalPolicyError::invalid("policy requires a rules list"));
+        other => {
+            return Err(GlobalPolicyError::invalid(format!(
+                "policy rules must be a list, got {}",
+                yaml_type_name(&other)
+            )));
         }
     };
 
@@ -170,9 +187,10 @@ fn parse_schema_version(value: StrictValue) -> Result<u32, GlobalPolicyError> {
             let version = i128::try_from(version).unwrap_or(i128::MAX);
             schema_version(version)
         }
-        _ => Err(GlobalPolicyError::invalid(
-            "policy schema_version must be an integer",
-        )),
+        other => Err(GlobalPolicyError::invalid(format!(
+            "policy schema_version must be the integer 1, got {}",
+            describe_value(&other)
+        ))),
     }
 }
 
@@ -215,6 +233,45 @@ fn rule_missing_fields() -> GlobalPolicyError {
     GlobalPolicyError::invalid("policy rule fields must be effect, path and recursive")
 }
 
+/// Quote a user-controlled value for an error message, escaping control
+/// characters and bounding the output so logs stay intact.
+fn quoted(value: &str) -> String {
+    const MAX_CHARS: usize = 256;
+    let length = value.chars().count();
+    if length <= MAX_CHARS {
+        return format!("{value:?}");
+    }
+    let prefix: String = value.chars().take(MAX_CHARS).collect();
+    format!("{prefix:?}... (truncated, {length} chars)")
+}
+
+/// Human-readable YAML type name for one parsed value.
+fn yaml_type_name(value: &StrictValue) -> &'static str {
+    match value {
+        StrictValue::Null => "null",
+        StrictValue::Bool(_) => "boolean",
+        StrictValue::Int(_) | StrictValue::UInt(_) => "integer",
+        StrictValue::Float(_) => "number",
+        StrictValue::Str(_) => "string",
+        StrictValue::Seq(_) => "list",
+        StrictValue::Map(_) => "mapping",
+    }
+}
+
+/// Render a parsed value with its YAML type for an error message.
+fn describe_value(value: &StrictValue) -> String {
+    match value {
+        StrictValue::Str(value) => format!("{} (string)", quoted(value)),
+        StrictValue::Bool(value) => format!("{value} (boolean)"),
+        StrictValue::Int(value) => format!("{value} (integer)"),
+        StrictValue::UInt(value) => format!("{value} (integer)"),
+        StrictValue::Float(value) => format!("{value:?} (number)"),
+        StrictValue::Null => "null".to_string(),
+        StrictValue::Seq(_) => "a list".to_string(),
+        StrictValue::Map(_) => "a mapping".to_string(),
+    }
+}
+
 pub(super) fn hash_policy(text: &str) -> String {
     use sha2::{Digest, Sha256};
     use std::fmt::Write;
```

**File**: `crates/ragfs/src/global_policy/mod.rs` (modified, +4/-1)
```diff
@@ -64,7 +64,10 @@ impl fmt::Display for GlobalPolicyError {
         match self {
             Self::Invalid(message) => formatter.write_str(message),
             Self::UnsupportedSchema { version } => {
-                write!(formatter, "unsupported policy schema_version: {version}")
+                write!(
+                    formatter,
+                    "unsupported policy schema_version {version}: only schema_version 1 is supported"
+                )
             }
         }
     }
```

**File**: `crates/ragfs/tests/global_policy.rs` (modified, +38/-0)
```diff
@@ -132,6 +132,44 @@ fn invalid_policy_never_returns_a_partial_grant() {
     }
 }
 
+#[test]
+fn invalid_policy_messages_identify_the_field_and_value() {
+    for (raw, expected) in [
+        (
+            POLICY.replace("global-access-policy", "abstract-overview"),
+            "invalid policy type: expected \"global-access-policy\", got \"abstract-overview\"",
+        ),
+        (
+            POLICY.replace("type: global-access-policy", "type: 123"),
+            "policy field \"type\" must be a string, got integer",
+        ),
+        (
+            POLICY.replace("schema_version: 1", "schema_version: \"1\""),
+            "policy schema_version must be the integer 1, got \"1\" (string)",
+        ),
+        (
+            POLICY.replace("schema_version: 1", "schema_version: 2"),
+            "unsupported policy schema_version 2: only schema_version 1 is supported",
+        ),
+        (
+            POLICY.replace("default: deny", "default: maybe"),
+            "policy default must be \"allow\" or \"deny\", got \"maybe\"",
+        ),
+        (
+            POLICY.replace("rules:", "extra: true\nrules:"),
+            "policy field \"extra\" is not allowed; allowed fields are type, schema_version, default and rules",
+        ),
+        (
+            "---\ntype: global-access-policy\nschema_version: 1\ndefault: deny\nrules: {}\n---"
+                .to_string(),
+            "policy rules must be a list, got mapping",
+        ),
+    ] {
+        let error = GlobalPolicy::parse(&raw).expect_err("policy should be rejected");
+        assert_eq!(error.to_string(), expected, "raw={raw:?}");
+    }
+}
+
 #[test]
 fn unsupported_version_is_distinct_from_malformed_policy() {
     for version in ["2", "-1"] {
```

**File**: `docs/en/api/23-agent-runtime.md` (modified, +4/-4)
```diff
@@ -27,7 +27,7 @@ POST /api/v1/compile/create
 | `to` | string | Yes | Output directory, writable by the caller and disjoint from the sources |
 | `skill` | string | Yes | Readable Skill directory or its `SKILL.md` URI |
 | `instruction` | string | No | Additional instructions; null uses the Skill's default behavior |
-| `args` | object | No | Runtime arguments and optional `owner_user_id`, `auto_update` / `update_schedule` controls |
+| `args` | object | No | Runtime arguments. `owner_user_id` is GLOBAL-only; `auto_update` / `update_schedule` are scheduling controls |
 
 ```bash
 curl -X POST http://localhost:1933/api/v1/compile/create \
@@ -53,7 +53,7 @@ The response is `200 OK`:
 
 Missing or invalid `compile_name` is rejected; the server never generates a fallback name. Duplicate names, including concurrent creation attempts by the same user within one account, return a conflict without replacing configuration or its baseline. Different users can create configurations with the same name. Configuration names cannot be changed.
 
-`args.owner_user_id` optionally selects the owner within the current account and defaults to the authenticated user. Creation, updates, named execution, and one-off execution use this parameter; for a one-off run it selects the task owner. It has no effect on file permissions or the Runtime credentials used for the run, and it is excluded from saved Runtime arguments. A delegated one-off task is visible to and cancellable by its owner, not the submitting caller. `args.owner_id` does not select a configuration owner.
+`args.owner_user_id` selects the owner within the current account and defaults to the authenticated user. It is accepted only for GLOBAL callers; ordinary users must omit it and receive `403` otherwise. Creation, updates, named execution, and one-off execution use this parameter; for a one-off run it selects the task owner. It has no effect on file permissions or the Runtime credentials used for the run, and it is excluded from saved Runtime arguments. A delegated one-off task is visible to and cancellable by its owner, not the submitting caller. `args.owner_id` does not select a configuration owner.
 
 Creation validates inputs and permissions and creates `to` if needed. It does not wait for the target tag to become searchable. Creating a configuration does not start Compile or create a run.
 
@@ -89,7 +89,7 @@ This endpoint accepts exactly one of these request shapes:
 }
 ```
 
-Passing `compile_name` when executing Compile reuses the configuration's saved `from`, `to`, `skill`, and `instruction`. Optional `args` can select the configuration owner or set `session-id` and `loop_turn` for that run.
+Passing `compile_name` when executing Compile reuses the configuration's saved `from`, `to`, `skill`, and `instruction`. Optional `args` can set `session-id` and `loop_turn` for that run. `owner_user_id` selects the configuration owner but is accepted only for GLOBAL callers.
 
 Submitting `from`, `to`, and a Skill URI directly is deprecated. Accepted requests include the deprecation date and migration guide in the `Deprecation` and `Link` response headers. Send the inputs and a `compile_name` to `POST /api/v1/compile/create` once, then use `compile_name` to start each run via `POST /api/v1/compile`.
 
@@ -118,7 +118,7 @@ Every accepted execution returns `202 Accepted` with the ordinary TaskRecord:
 }
 ```
 
-Use `Idempotency-Key` for execution retries and `/api/v1/tasks/{task_id}` for status or cancellation. Manual execution uses the current caller's credentials. A one-off run may set `args.owner_user_id` to make another user the task owner; the task is then visible to and cancellable by that owner, while files and Runtime still use the caller's credentials.
+Use `Idempotency-Key` for execution retries and `/api/v1/tasks/{task_id}` for status or cancellation. Manual execution uses the current caller's credentials. A GLOBAL caller may set `args.owner_user_id` on a one-off run to make another user the task owner; the task is then visible to and cancellable by that owner, while files and Runtime still use the caller's credentials.
 
 If a source directory has been deleted or moved, a new execution returns HTTP `404` / `NOT_FOUND` before creating a task. The error identifies the missing Viking URI with `details.type="compile source directory"` and asks the caller to update the configuration's source directories before retrying. Permission errors remain separate. Recovering an existing submission with the same `Idempotency-Key` does not revalidate its source directories.
 
```

**File**: `docs/zh/api/23-agent-runtime.md` (modified, +4/-4)
```diff
@@ -27,7 +27,7 @@ POST /api/v1/compile/create
 | `to` | string | 是 | 调用者可写、与来源不重叠的输出目录 |
 | `skill` | string | 是 | 可读的 Skill 目录或其 `SKILL.md` URI |
 | `instruction` | string | 否 | 补充指令；null 使用 Skill 默认行为 |
-| `args` | object | 否 | Runtime 参数，可附带 `owner_user_id` 和 `auto_update` / `update_schedule` 控制 |
+| `args` | object | 否 | Runtime 参数；`owner_user_id` 仅 GLOBAL 调用者可用，`auto_update` / `update_schedule` 为调度控制 |
 
 ```bash
 curl -X POST http://localhost:1933/api/v1/compile/create \
@@ -53,7 +53,7 @@ curl -X POST http://localhost:1933/api/v1/compile/create \
 
 缺少 `compile_name` 或名称非法时直接报错，服务端不会生成备用名称。同一 account 的同一用户重名创建（包括并发创建）返回冲突，不覆盖配置或增量基线；不同用户可以创建同名配置。配置名称不支持修改。
 
-`args.owner_user_id` 可选，用于选择当前 account 内的归属用户，省略时使用当前认证用户。创建、更新、按名称执行和一次性执行都使用该参数；一次性执行时它决定任务归属用户。它不改变文件访问权限，也不改变执行时使用的 Runtime 凭据，且不进入保存的 Runtime 参数。委托的一次性任务仅对归属用户可见并可取消，提交方看不到该任务。`args.owner_id` 不再用于选择配置归属用户。
+`args.owner_user_id` 用于选择当前 account 内的归属用户，省略时使用当前认证用户。仅 GLOBAL 调用者可用，普通用户必须省略，否则返回 403。创建、更新、按名称执行和一次性执行都使用该参数；一次性执行时它决定任务归属用户。它不改变文件访问权限，也不改变执行时使用的 Runtime 凭据，且不进入保存的 Runtime 参数。委托的一次性任务仅对归属用户可见并可取消，提交方看不到该任务。`args.owner_id` 不再用于选择配置归属用户。
 
 创建接口校验输入和权限，必要时创建 `to`，无需等待目标标签可查询。创建配置不会执行 Compile，也不会产生运行记录。
 
@@ -88,7 +88,7 @@ POST /api/v1/compile
 }
 ```
 
-执行 Compile 时传入 `compile_name`，会复用该配置中已保存的 `from`、`to`、`skill` 和 `instruction`。可通过 `args` 选择配置归属用户，或为本次执行设置 `session-id` 和 `loop_turn`。
+执行 Compile 时传入 `compile_name`，会复用该配置中已保存的 `from`、`to`、`skill` 和 `instruction`。可通过 `args` 为本次执行设置 `session-id` 和 `loop_turn`。`owner_user_id` 用于选择配置归属用户，但仅 GLOBAL 调用者可用。
 
 直接提交 `from`、`to` 和 Skill URI 的写法已弃用。受理时，`Deprecation` 和 `Link` 响应头提供弃用日期和迁移指南。请先将这些输入连同 `compile_name` 提交到 `POST /api/v1/compile/create`，之后通过 `POST /api/v1/compile` 按名称执行。
 
@@ -117,7 +117,7 @@ VikingBot 的 Simple 和 Complex 模式均以首次任务 ID 创建本地会话
 }
 ```
 
-执行重试可使用 `Idempotency-Key`；查询和取消使用 `/api/v1/tasks/{task_id}`。手动执行使用当前调用者的权限和连接，不借用保存的调度凭据。一次性执行可通过 `args.owner_user_id` 指定其他用户作为任务归属；该任务仅对归属用户可见并可取消，文件访问和 Runtime 调用仍使用调用方凭据。
+执行重试可使用 `Idempotency-Key`；查询和取消使用 `/api/v1/tasks/{task_id}`。手动执行使用当前调用者的权限和连接，不借用保存的调度凭据。GLOBAL 调用者可在一次性执行中通过 `args.owner_user_id` 指定其他用户作为任务归属；该任务仅对归属用户可见并可取消，文件访问和 Runtime 调用仍使用调用方凭据。
 
 源目录被删除或移动后，新执行在创建任务前返回 HTTP `404` / `NOT_FOUND`。错误标明缺失的 Viking URI，`details.type="compile source directory"`，并提示修改配置中的源目录后重试；权限错误保持独立。使用相同 `Idempotency-Key` 恢复已有提交时，不重新校验源目录。
 
```

**File**: `openviking/service/compile_service.py` (modified, +26/-4)
```diff
@@ -102,7 +102,13 @@ class CompileInputs(BaseModel):
     to: str = Field(min_length=1)
     skill: str = Field(min_length=1)
     instruction: str | None = None
-    args: dict[str, Any] | None = None
+    args: dict[str, Any] | None = Field(
+        default=None,
+        description=(
+            "Runtime arguments. owner_user_id is accepted only for GLOBAL callers; "
+            "ordinary users must omit it."
+        ),
+    )
 
     @property
     def is_memory_mode(self) -> bool:
@@ -166,8 +172,8 @@ class CompileRequest(BaseModel):
     args: dict[str, Any] | None = Field(
         default=None,
         description=(
-            "Ordinary runs accept owner_user_id as the task owner and session-id to "
-            "resume a conversation. Named runs accept only these arguments and loop_turn."
+            "Runtime arguments. session-id resumes a conversation and loop_turn caps rounds. "
+            "owner_user_id is accepted only for GLOBAL callers; ordinary users must omit it."
         ),
     )
 
@@ -465,6 +471,14 @@ def _validate(model: type[BaseModel], body: Any) -> Any:
             ) from exc
 
 
+def _require_global_owner(args: Mapping[str, Any] | None, ctx: RequestContext) -> None:
+    """Only GLOBAL callers may set args.owner_user_id."""
+    if (args or {}).get("owner_user_id") is not None and ctx.role != Role.GLOBAL:
+        raise PermissionDeniedError(
+            "args.owner_user_id is only accepted when the user role is global"
+        )
+
+
 class CompileService:
     """Validate Compile requests and own their external task lifecycle."""
 
@@ -678,6 +692,7 @@ async def create_compile_task(
         self, request: CompileCreateRequest, ctx: RequestContext
     ) -> dict[str, str]:
         """Save configuration and enqueue target tagging without executing Compile or snapshots."""
+        _require_global_owner(request.args, ctx)
         lifecycle = self._require_lifecycle()
         compile_name = validate_compile_name(request.compile_name)
         owner_user_id = (request.args or {}).get("owner_user_id", ctx.user.user_id)
@@ -715,6 +730,7 @@ async def create(
         Submission retries recover the original task and do not refresh its invocation timestamps.
         New executions require a search-visible target tag before task creation and enqueueing.
         """
+        _require_global_owner(request.args, ctx)
         if trigger not in {"manual", "scheduled"}:
             raise InvalidArgumentError("Invalid Compile trigger")
         if request.is_memory_mode:
@@ -726,7 +742,12 @@ async def create(
                 target=request.to, instruction=request.instruction, ctx=ctx
             )
         compile_name = request.compile_name
-        owner_user_id = (request.args or {}).get("owner_user_id", ctx.user.user_id)
+        # A locked configuration owns its runs; the executor only supplies execution credentials.
+        owner_user_id = (
+            locked_record["execution_context"]["owner_user_id"]
+            if locked_record is not None
+            else (request.args or {}).get("owner_user_id", ctx.user.user_id)
+        )
         if compile_name and locked_record is None:
             lifecycle = self._require_lifecycle()
             if (
@@ -1065,6 +1086,7 @@ async def update_config(self, body: CompileConfigUpdate, ctx: RequestContext) ->
         """Replace mutable settings; only the owner or the saved executor may update it."""
         from copy import deepcopy
 
+        _require_global_owner(body.args, ctx)
         owner_user_id = (body.args or {}).get("owner_user_id", ctx.user.user_id)
         configuration = await self._configuration(
             body.compile_name,
```

**File**: `openviking/service/resource_service.py` (modified, +6/-54)
```diff
@@ -27,7 +27,7 @@
     is_external_feishu_auth,
     validate_feishu_auth_args,
 )
-from openviking.core.namespace import classify_uri, is_content_root_uri
+from openviking.core.namespace import is_content_root_uri
 from openviking.observability.log_safety import safe_uri_for_log
 from openviking.parse.backend import ParserBackend, normalize_parser_backend
 from openviking.parse.mode import ParseMode, normalize_parse_mode
@@ -70,7 +70,6 @@
 from openviking.service.task_domain import TaskPatch, collect_queue_work_errors
 from openviking.storage.acl import AclAction, AclSpec
 from openviking.storage.catalog import ITEM_ATTRS_OMITTED, validate_item_declaration
-from openviking.storage.expr import And, Eq, In, Or, PathScope
 from openviking.storage.pathlock_transfer import PathLockGuard
 from openviking.storage.queuefs import QueueManager, get_queue_manager
 from openviking.storage.queuefs.add_resource_msg import AddResourcePhase
@@ -160,7 +159,6 @@
         "as_item",
         "item_attrs",
         "internal_task",
-        "target_validator",
         "on_task_created",
         "task_id",
         "api_key",
@@ -187,7 +185,6 @@
         "parser_backend",
         "resolved_extension",
         "prepared_resource",
-        "target_validator",
         "on_task_created",
         "task_id",
     }
@@ -278,42 +275,6 @@ def set_dependencies(
     def _get_watch_manager(self) -> Optional["WatchManager"]:
         return self._watch_manager
 
-    async def _ensure_resource_target_available(
-        self, uri: str, ctx: RequestContext, *, is_parent: bool = False
-    ) -> None:
-        """Reject ingestion overlapping tagged output nodes without reading compile configuration.
-
-        Parent destinations only test ancestors; exact destinations also protect tagged
-        descendants whose content an ingestion replacement could overwrite.
-        """
-        if not uri:
-            return
-        uri = normalize_storage_target_uri(uri)
-        await self._viking_fs._ensure_access(uri, ctx, action=AclAction.WRITE)
-        store = self._viking_fs._get_vector_store()
-        if store is None:
-            return
-        namespace = classify_uri(uri)
-        boundary = (namespace.content_index or 0) + 1
-        ancestors = [
-            "viking://" + "/".join(namespace.parts[:length])
-            for length in range(boundary, len(namespace.parts) + 1)
-        ]
-        scope = Or([Eq("uri", ancestor) for ancestor in ancestors])
-        if not is_parent:
-            scope = Or([scope, PathScope("uri", uri)])
-        records, _ = await store.scroll(
-            filter=And([scope, In("level", [0, 1]), Eq("search_tags", "compile_target=true")]),
-            limit=1,
-            output_fields=["uri"],
-            ctx=ctx,
-        )
-        if records:
-            raise ConflictError(
-                "Add-resource destination overlaps a tagged Compile output directory.",
-                resource="COMPILE_TARGET",
-            )
-
     async def record_watch_execution(
         self,
         task_id: str,
@@ -1652,9 +1613,6 @@ async def _plan_source_job_target(
             create_parent=create_parent,
         )
         if candidate_uri and defer_candidate_resolution:
-            await self._ensure_resource_target_available(
-                candidate_uri.rpartition("/")[0], ctx, is_parent=True
-            )
             await self._resource_processor.ensure_candidate_parent_write_access(
                 candidate_uri=candidate_uri,
                 ctx=ctx,
@@ -1664,11 +1622,9 @@ async def _plan_source_job_target(
             root_uri, resource_lock = await self._resource_processor.reserve_unique_candidate(
                 candidate_uri=candidate_uri,
                 ctx=ctx,
-                target_validator=self._ensure_resource_target_available,
             )
             return root_uri, resource_lock, False, True
 
-        await self._ensure_resource_target_available(root_uri, ctx)
         await self._viking_fs._ensure_access(root_uri, ctx, action=AclAction.WRITE)
         # A tree lock may materialize an empty directory marker, so ownership
         # must be recorded immediately before acquiring it. The zero-timeout
@@ -2089,10 +2045,11 @@ async def _submit_resource_ingestion(
         self._ensure_single_resource_target(to=to, parent=parent)
         target_to = to or ""
         target_parent = parent or ""
-        await self._ensure_resource_target_available(
-            target_to, ctx, is_parent=is_content_root_uri(target_to, kind="resource")
-        )
-        await self._ensure_resource_target_available(target_parent, ctx, is_parent=True)
+        for target in (target_to, target_parent):
+            if target:
+                await self._viking_fs._ensure_access(
+                    normalize_storage_target_uri(target), ctx, action=AclAction.WRITE
+                )
         target_create_parent = bool(kwargs.get("create_parent", False))
         if acl is not N
```

**File**: `openviking/utils/resource_processor.py` (modified, +1/-14)
```diff
@@ -11,7 +11,7 @@
 import inspect
 import os
 import time
-from collections.abc import Awaitable, Callable
+from collections.abc import Callable
 from dataclasses import replace
 from typing import TYPE_CHECKING, Any, Dict, List, Optional, Union
 
@@ -919,7 +919,6 @@ async def process_resource(
         tags: Optional[List[str]] = None,
         tag_mode: str = "replace",
         acl: AclSpec | Dict[str, Any] | None = None,
-        target_validator: Optional[Callable[[str, RequestContext], Awaitable[None]]] = None,
         target_was_reserved: bool = False,
         as_item: bool = False,
         item_attrs: Any = ITEM_ATTRS_OMITTED,
@@ -934,9 +933,6 @@ async def process_resource(
         3. Source commit moves temp content to the final path
         4. (Optional) Build vector index
         5. (Optional) Summarize
-
-        target_validator rejects the resolved destination before reservation or
-        source commit; its errors propagate after temporary artifact cleanup.
         """
         strict = bool(kwargs.get("strict", False))
         parse_failures = []
@@ -1178,23 +1174,18 @@ async def _set_stage(stage: str) -> None:
                     if candidate_uri:
                         if resource_lock is not None:
                             root_uri = candidate_uri
-                            if target_validator is not None:
-                                await target_validator(root_uri, ctx)
                         else:
                             root_uri, resource_lock = await self.reserve_unique_candidate(
                                 candidate_uri=candidate_uri,
                                 ctx=ctx,
                                 root_is_file=root_is_file,
-                                target_validator=target_validator,
                             )
                             result["root_uri"] = root_uri
                             if root_uri != candidate_uri:
                                 result.setdefault("warnings", []).append(
                                     f"'{candidate_uri}' already exists. Creating '{root_uri}'. "
                                     f"Tip: Use --to <path> to specify exact target."
                                 )
-                    elif target_validator is not None:
-                        await target_validator(root_uri, ctx)
                     dst_path = viking_fs._uri_to_path(root_uri, ctx=ctx)
                     if resource_lock is None:
                         resource_lock = await self.acquire_resource_lock(
@@ -2001,7 +1992,6 @@ async def reserve_unique_candidate(
         ctx: RequestContext,
         max_attempts: int = 100,
         root_is_file: bool = False,
-        target_validator: Optional[Callable[[str, RequestContext], Awaitable[None]]] = None,
     ) -> tuple[str, Dict[str, Any]]:
         """Validate the first free candidate before reserving it with a type-aware lock."""
         from openviking.storage.errors import ResourceBusyError
@@ -2015,9 +2005,6 @@ async def reserve_unique_candidate(
             if await viking_fs.exists(root_uri, ctx=ctx):
                 continue
 
-            if target_validator is not None:
-                await target_validator(root_uri, ctx)
-
             dst_path = viking_fs._uri_to_path(root_uri, ctx=ctx)
             try:
                 resource_lock = await self.acquire_resource_lock(
```

---

### Incident Patch 2: `7e484a96` (2026-12-07)
**Commit Message**: security: TLS 入口后量子加固与 OIDC 签名算法白名单调整 (#8999)

响应 2026-12 生态后量子迁移（Chrome/Edge 2027-03-15 停信 P-256 CA 链、
NSA 建议 RSA-3072/P-384 起步、X25519MLKEM768 成为默认密钥交换）：

- docker-compose: caddy:2 固定为 caddy:2.10，确保 TLS 入口默认启用
  X25519MLKEM768 混合密钥交换
- Caddyfile 域名块模板与文档示例在 tls 块内配置 key_type p384
  （key_type 仅允许出现在 tls 子指令或全局选项块内，站点块一级
  写法会导致 Caddy 解析失败），站点证书迁离 P-256
- 公网访问指南（中/英）新增 TLS 算法与后量子就绪检查小节：证书链
  自检命令、ML-KEM 探测、迁移时间线
- OIDC JWKS 签名算法白名单增加 EdDSA、PS256/384/512（IdP 按生态
  趋势轮换签名密钥时保持兼容）；移除 HS256/384/512——公开 JWKS
  端点不应携带对称密钥，保留 oct key 只会扩大误配面
- 身份映射既有测试由 HS256/oct 改为 RS256/RSA（白名单移除 HS 的
  必要联动调整，测试意图不变）
- dependabot 增加 cargo ecosystem，覆盖 Rust 加密依赖自动更新
- Redis tls_insecure_skip_verify 开启时输出 INFO 日志提示中间人风险
  （按日志规范，WARNING 仅用于安全审计）

Caddyfile 模板语法已用 caddy adapt 实测验证（tls 块内 key_type
合法，站点块一级写法报 unrecognized directive）。

**File**: `.github/dependabot.yml` (modified, +13/-0)
```diff
@@ -21,3 +21,16 @@ updates:
     ignore:
       - dependency-name: "*"
         update-types: ["version-update:semver-major"]
+
+  # Rust 依赖更新（workspace 根 Cargo.toml，含 aes-gcm/hkdf/sha2 等加密依赖）
+  - package-ecosystem: "cargo"
+    directory: "/"
+    schedule:
+      interval: "weekly"
+    labels:
+      - "dependencies"
+      - "rust"
+    # 与 pip 一致：忽略主要版本更新，避免破坏性变更
+    ignore:
+      - dependency-name: "*"
+        update-types: ["version-update:semver-major"]
```

**File**: `Caddyfile` (modified, +6/-1)
```diff
@@ -7,7 +7,12 @@
 #       reverse_proxy openviking:{$OPENVIKING_SERVER_PORT:1933} {
 #           flush_interval -1
 #       }
-#       # tls {$OV_ACME_EMAIL}
+#       # ECDSA P-384 site key: avoids the P-256 keys being phased out of the
+#       # web PKI (Chrome/Edge stop trusting P-256 CA chains on 2027-03-15).
+#       # With an ACME email: tls {$OV_ACME_EMAIL} { key_type p384 }
+#       tls {
+#           key_type p384
+#       }
 #   }
 
 :1934 {
```

**File**: `docker-compose.yml` (modified, +3/-1)
```diff
@@ -50,7 +50,9 @@ services:
   # OPENVIKING_PUBLIC_BASE_URL in .env, uncomment the 80/443 port lines
   # below, and add the caddy volumes at the bottom.
   caddy:
-    image: caddy:2
+    # Pinned minor so TLS termination keeps the X25519MLKEM768 hybrid
+    # post-quantum key agreement (Caddy >= 2.10, on by default).
+    image: caddy:2.10
     container_name: openviking-caddy
     restart: unless-stopped
     ports:
```

**File**: `docs/en/guides/12-public-access.md` (modified, +40/-2)
```diff
@@ -72,8 +72,12 @@ as the issuer in OAuth metadata and `WWW-Authenticate` headers) and Caddy
 ```caddyfile
 {$OPENVIKING_PUBLIC_BASE_URL} {
     reverse_proxy openviking:{$OPENVIKING_SERVER_PORT:1933}
-    # Pin ACME registration email (optional):
-    # tls {$OV_ACME_EMAIL}
+    # ECDSA P-384 site key: avoids the P-256 keys being phased out of the
+    # web PKI (Chrome/Edge stop trusting P-256 CA chains on 2027-03-15).
+    # With an ACME email: tls {$OV_ACME_EMAIL} { key_type p384 }
+    tls {
+        key_type p384
+    }
 }
 ```
 
@@ -169,6 +173,40 @@ ov.your-domain.com {
 
 Configure an HTTPS origin with certificate validation, or a private origin tunnel. Keep direct origin access restricted to the proxy. Set `OPENVIKING_PUBLIC_BASE_URL=https://ov.your-domain.com`, forward the public host/protocol headers, and check that the proxy preserves streaming and allows your request duration and upload sizes.
 
+## TLS cryptography and post-quantum readiness
+
+The OpenViking server never terminates TLS itself; the cryptography of your public HTTPS entrypoint is decided entirely by the reverse proxy / CDN in front of it. The ecosystem began an accelerated post-quantum migration in December 2026 — two dates matter:
+
+- **Dec 2026**: Chrome 124+ already negotiates X25519MLKEM768 hybrid key agreement for TLS 1.3 and QUIC by default, and the enterprise opt-out is scheduled for removal in Chrome 146. The NSA recommends RSA-3072 or P-384 as minimum root-of-trust key sizes.
+- **2027-03-15**: Chrome and Edge will **stop trusting certificate chains that contain an ECDSA P-256 CA key** — any link of the chain counts, even if the site certificate itself is valid. Affected sites show a full-page warning. About 27.5% of newly issued certificates chain through a P-256 CA, so do not assume you are unaffected.
+
+Two checks:
+
+```bash
+# 1. Inspect the full served chain: any layer showing "id-ecPublicKey" with
+#    "prime256v1" must be replaced with a chain that has no P-256 CA key
+#    before 2027-03-15.
+openssl s_client -connect ov.your-domain.com:443 -showcerts </dev/null 2>/dev/null \
+  | awk '/BEGIN CERT/{i++} /BEGIN CERT/,/END CERT/{print > ("/tmp/ov-cert" i ".pem")}'
+for c in /tmp/ov-cert*.pem; do
+  echo "== $c $(openssl x509 -in "$c" -noout -subject)"
+  openssl x509 -in "$c" -noout -text | grep -A1 "Public Key Algorithm"
+done
+
+# 2. Confirm the entrypoint enables ML-KEM hybrid key agreement (mitigates
+#    harvest-now-decrypt-later). With the bundled Compose Caddy, pinning the
+#    image to caddy:2.10 or newer enables it by default.
+docker exec openviking-caddy caddy version
+#    From a browser, https://pq.cloudflareresearch.com/ shows the negotiated result.
+```
+
+Notes:
+
+- Prefer P-384 or RSA-3072 keys for the site (leaf) certificate — the `key_type p384` line inside the `tls` block of the Caddyfile example above (`key_type` must live inside a `tls` block or the global options block, not as a bare site-block directive) — and make sure automated renewal never falls back to a P-256 chain.
+- X25519MLKEM768 protects transport confidentiality only; it does **not** fix certificate-chain trust. Check both.
+- P-384 is an interim option, not post-quantum protection; post-quantum certificate schemes such as Merkle Tree Certificates are expected to become available in early 2027.
+- The agent memories and context OpenViking stores are long-lived sensitive data — exactly what harvest-now-decrypt-later attacks target. Enabling ML-KEM hybrid key agreement at the public entrypoint materially reduces that risk.
+
 ## Telling the server its public URL
 
 OAuth metadata and `WWW-Authenticate` headers need the public origin. The OAuth origin helper resolves it in this order (**highest to lowest**):
```

**File**: `docs/zh/guides/12-public-access.md` (modified, +37/-2)
```diff
@@ -68,8 +68,11 @@ OV_ACME_EMAIL=admin@your-domain.com   # 可选；推荐用于 Let's Encrypt
 ```caddyfile
 {$OPENVIKING_PUBLIC_BASE_URL} {
     reverse_proxy openviking:{$OPENVIKING_SERVER_PORT:1933}
-    # 绑定 ACME 注册邮箱（可选）：
-    # tls {$OV_ACME_EMAIL}
+    # 站点证书使用 ECDSA P-384 密钥，避开正被 Web PKI 淘汰的 P-256；
+    # 需要绑定 ACME 注册邮箱时写成单行：tls {$OV_ACME_EMAIL} { key_type p384 }
+    tls {
+        key_type p384
+    }
 }
 ```
 
@@ -165,6 +168,38 @@ ov.your-domain.com {
 
 配置验证证书的 HTTPS 源站或私有源站隧道，限制源站只接受代理访问。设置 `OPENVIKING_PUBLIC_BASE_URL=https://ov.your-domain.com`，转发公网 host/protocol 请求头，并核对代理能否保留流式响应、允许所需请求时长和上传大小。
 
+## TLS 算法与后量子（PQC）就绪检查
+
+OpenViking 服务端本身不终结 TLS，公网 HTTPS 的算法选择完全取决于入口处的反代 / CDN。2026 年 12 月起生态正在加速后量子迁移，两个时间点需要注意：
+
+- **2026-12**：Chrome 124+ 已默认使用 X25519MLKEM768 混合密钥交换（TLS 1.3 + QUIC），企业退避策略将在 Chrome 146 移除；NSA 建议根信任密钥最低 RSA-3072 或 P-384。
+- **2027-03-15**：Chrome 与 Edge 将**停止信任证书链中含有 ECDSA P-256 CA 密钥的站点**（链上任意一层命中即受影响，与站点证书本身是否有效无关），受影响站点会看到整页警告。约 27.5% 新签发证书的链中含 P-256 CA 密钥，不能默认自己不受影响。
+
+两项检查：
+
+```bash
+# 1. 检查完整证书链：任何一层出现 "id-ecPublicKey" + "prime256v1" 都需要在
+#    2027-03-15 前更换证书（换到不含 P-256 CA 密钥的链）。
+openssl s_client -connect ov.your-domain.com:443 -showcerts </dev/null 2>/dev/null \
+  | awk '/BEGIN CERT/{i++} /BEGIN CERT/,/END CERT/{print > ("/tmp/ov-cert" i ".pem")}'
+for c in /tmp/ov-cert*.pem; do
+  echo "== $c $(openssl x509 -in "$c" -noout -subject)"
+  openssl x509 -in "$c" -noout -text | grep -A1 "Public Key Algorithm"
+done
+
+# 2. 确认入口启用 ML-KEM 混合密钥交换（防先存储后解密）。
+#    Compose 自带 Caddy 时：镜像固定为 caddy:2.10 及以上即默认开启。
+docker exec openviking-caddy caddy version
+#    浏览器侧可直接访问 https://pq.cloudflareresearch.com/ 查看协商结果。
+```
+
+要点：
+
+- 站点证书（leaf）建议使用 P-384 或 RSA-3072 密钥，即上方 Caddyfile 示例中 `tls` 块内的 `key_type p384`（注意 `key_type` 必须写在 `tls` 块或全局选项块内，不能作为站点块一级指令）；自动续期不要回退到 P-256 证书链。
+- X25519MLKEM768 只解决传输层机密性，**不能**修复证书链信任问题，两者都要检查。
+- P-384 是过渡方案而非后量子保护；Merkle Tree Certificates 等后量子证书方案预计 2027 年初起可用。
+- OpenViking 存储的 Agent 记忆与上下文属于长生命周期敏感数据，正是"先存储、后解密"攻击的目标，公网入口开启 ML-KEM 混合密钥交换可以显著降低该风险。
+
 ## 告诉服务端公网 URL
 
 OAuth 元数据和 `WWW-Authenticate` 头需要包含公网 origin。OAuth 地址辅助函数的解析顺序（**优先级从高到低**）：
```

**File**: `openviking/server/account_stores/redis_client.py` (modified, +9/-0)
```diff
@@ -10,8 +10,11 @@
 from urllib.parse import urlparse
 
 from openviking_cli.exceptions import InvalidArgumentError
+from openviking_cli.utils import get_logger
 from openviking_cli.utils.config.agfs_config import RedisCacheConfig
 
+logger = get_logger(__name__)
+
 
 def _secret(value: str, env_name: str, field_name: str) -> str | None:
     if value and env_name:
@@ -83,6 +86,12 @@ def create_redis_client(raw_params: dict[str, object], **options: Any) -> RedisC
         "cache.params.sentinel_password",
     )
     scheme = urlparse(config.endpoints[0]).scheme
+    if scheme == "rediss" and config.tls_insecure_skip_verify:
+        logger.info(
+            "redis tls certificate verification disabled by config "
+            "(tls_insecure_skip_verify=true); rediss:// connections are exposed "
+            "to man-in-the-middle attacks"
+        )
     common: dict[str, Any] = {
         "decode_responses": True,
         "socket_connect_timeout": config.connect_timeout_ms / 1000,
```

**File**: `openviking/server/auth/plugins/oidc.py` (modified, +10/-4)
```diff
@@ -53,17 +53,23 @@ def _check_jwt_available() -> bool:
     return _check_jwt_available._cached
 
 
-# Keep the signing algorithms supported by the previous JWK loader.
+# Signing algorithms accepted from the IdP's JWKS. RS*/ES* cover today's
+# enterprise IdPs; PS* and EdDSA were added for the 2026-12 post-quantum
+# migration (IdPs rotating signing keys off ECDSA P-256; Chrome/Edge stop
+# trusting P-256 CA chains on 2027-03-15). Symmetric HS* was removed: a
+# public JWKS endpoint should not carry shared secrets, and accepting oct
+# keys there only widens the misconfiguration surface.
 _SUPPORTED_ALGORITHMS = (
     "RS256",
     "RS384",
     "RS512",
+    "PS256",
+    "PS384",
+    "PS512",
     "ES256",
     "ES384",
     "ES512",
-    "HS256",
-    "HS384",
-    "HS512",
+    "EdDSA",
 )
 
 _DISCOVERY_PATH = "/.well-known/openid-configuration"
```

**File**: `tests/server/test_identity_auth.py` (modified, +10/-8)
```diff
@@ -505,13 +505,17 @@ async def test_builtin_external_mapping_preserves_identity_and_user_role(
     config.identity.role.value = "root"
 
     if mode == "oidc":
-        import base64
         import time
 
         jwt = pytest.importorskip("jwt", minversion="2.15.1")
+
+        from cryptography.hazmat.primitives.asymmetric import rsa
+
         assert oidc_module._check_jwt_available()
         plugin = oidc_module.OIDCAuthPlugin()
-        secret = b"oidc-identity-mapping-test-secret"
+        signing_key = rsa.generate_private_key(public_exponent=65537, key_size=2048)
+        public_jwk = jwt.algorithms.RSAAlgorithm.to_jwk(signing_key.public_key(), as_dict=True)
+        public_jwk.update(alg="RS256", kid="test")
         claims = {
             "iss": config.issuer,
             "aud": config.audience,
@@ -528,14 +532,12 @@ async def test_builtin_external_mapping_preserves_identity_and_user_role(
             config.identity.account_id.normalize = "lowercase"
             config.identity.user_id.claim = "https://openviking.example/user_id"
             expected = ("team", "Alice")
-        token = jwt.encode(claims, secret, algorithm="HS256", headers={"kid": "test"})
+        token = jwt.encode(claims, signing_key, algorithm="RS256", headers={"kid": "test"})
         headers = [(b"authorization", f"Bearer {token}".encode())]
         server_config = SimpleNamespace(oidc=config)
         plugin.validate_config(server_config)
         await plugin.initialize(None, None, server_config)
-        plugin._jwks["test"] = jwt.PyJWK.from_dict(
-            {"kty": "oct", "k": base64.urlsafe_b64encode(secret).decode(), "alg": "HS256"}
-        )
+        plugin._jwks["test"] = jwt.PyJWK.from_dict(public_jwk)
 
         # Validly signed tokens must not acquire another identity through
         # implicit character replacement, including after an explicit mapping.
@@ -550,8 +552,8 @@ async def test_builtin_external_mapping_preserves_identity_and_user_role(
         for changes, field in invalid_claims:
             invalid_token = jwt.encode(
                 {**claims, **changes},
-                secret,
-                algorithm="HS256",
+                signing_key,
+                algorithm="RS256",
                 headers={"kid": "test"},
             )
             request = await make_request(
```

---

### Incident Patch 3: `21de2a6c` (2026-12-07)
**Commit Message**: fix(memory,content): unify whitespace URIs to underscores and auto-rename on edit (#8839)

* fix(content): keep existing whitespace path segments literal on write

* fix(memory,content): unify whitespace URIs to underscores and auto-rename on edit

* fix(memory,content): seal ACL probe, single-lock rename, and consolidation migration

* test(memory,content): prune added whitespace tests into existing contract tests

* refactor(memory,content): narrow whitespace handling to underscore normalization and auto-rename on edit

* refactor(memory): unify whitespace URIs to underscores without auto-rename

---------

Co-authored-by: qin-ctx <[REDACTED_EMAIL]>

**File**: `openviking/session/memory/utils/uri.py` (modified, +3/-3)
```diff
@@ -73,9 +73,9 @@ def _split_safe_extension(segment: str) -> tuple[str, str]:
 
 
 def _portable_uri_segment(segment: str) -> str:
-    """Rewrite one non-portable segment without collapsing distinct logical names."""
+    """Rewrite one segment so it is portable and free of whitespace."""
     if _is_portable_uri_segment(segment):
-        return segment
+        return re.sub(r"\s+", "_", segment)
 
     digest = hashlib.sha256(segment.encode("utf-8", errors="surrogatepass")).hexdigest()
     suffix = f"{_PORTABLE_SEGMENT_MARKER}{digest[:_PORTABLE_SEGMENT_HASH_LENGTH]}"
@@ -98,7 +98,7 @@ def _portable_uri_segment(segment: str) -> str:
 
     stem, extension = _split_safe_extension(cleaned)
     stem = stem.rstrip(" .") or "_"
-    return f"{stem}{suffix}{extension}"
+    return re.sub(r"\s+", "_", f"{stem}{suffix}{extension}")
 
 
 def _render_portable_uri_template(
```

**File**: `tests/session/memory/test_memory_utils.py` (modified, +2/-2)
```diff
@@ -53,7 +53,7 @@ def test_generate_uri_preferences(self):
             user_space="default",
         )
 
-        assert uri == "viking://user/default/memories/preferences/Python code style.md"
+        assert uri == "viking://user/default/memories/preferences/Python_code_style.md"
 
     def test_generate_uri_tools(self):
         """Test generating URI for tools memory type."""
@@ -190,7 +190,7 @@ def test_generate_uri_keeps_colliding_windows_names_distinct(self):
         ("name", "expected_filename"),
         [
             ("CON.md", "_CON~ov~ab20d2f97c036c47.md"),
-            ("bad:name.md", "bad_name~ov~a5895459cfd9b57c.md"),
+            ("bad name:1.md", "bad_name_1~ov~f4b8074ec7c0fc80.md"),
         ],
     )
     def test_generate_uri_rewrites_other_windows_invalid_names_and_keeps_extension(
```

**File**: `tests/session/memory/test_streaming_memory_updater.py` (modified, +1/-1)
```diff
@@ -1253,7 +1253,7 @@ def test_enforce_merge_group_reapplies_portable_uri_without_changing_memory_name
     )
 
     assert op.memory_fields["note_name"] == "Desktop /new"
-    assert op.uris == ["viking://user/u/peers/conv-42/memories/notes/Desktop _new.md"]
+    assert op.uris == ["viking://user/u/peers/conv-42/memories/notes/Desktop__new.md"]
 
 
 def test_enforce_merge_group_self_scope_removes_peer_id():
```

#### Recent Merged Pull Requests:
- **PR #9065** (2026-12-08): test(superagent): expect DSH among worker runtimes, as #9046 made it (@ZaynJarvis)
- **PR #9064** (closed): test(superagent): expect DSH among the worker runtimes (@zrwangems)
- **PR #9063** (2026-12-08): test(ovpack): 精简 #8895 --fix 单测至既有契约测试 (@qin-ptr)
- **PR #9061** (2026-12-08): feat(superagent): start, stop, restart and upgrade an instance from the console, and read its log (@ZaynJarvis)
- **PR #9060** (2026-12-08): refactor(logging): 统一在安全过滤器保留脱敏异常骨架并移除手工 startup_stage (@qin-ctx)
- **PR #9059** (closed): feat(superagent): approve mail drafts, answer and stop tasks from the console (@ZaynJarvis)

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

## X. compile): own scheduled tasks, allow add-resource into output dirs, and clarify 

**RULE**:
When implementing operations in `crates/ragfs/src/global_policy/frontmatter.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in volcengine/OpenViking. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `681aff6b`: compile): own scheduled tasks, allow add-resource into output dirs, and clarify global policy errors. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/ragfs/src/global_policy/frontmatter.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
                return Err(GlobalPolicyError::invalid(format!(
                    "policy field {} is not allowed; allowed fields are type, schema_version, default and rules",
                    quoted(&key)
                )));
    let policy_type = match type_value.ok_or_else(missing_fields)? {
        StrictValue::Str(value) => value,
        other => {
            return Err(GlobalPolicyError::invalid(format!(
                "policy field \"type\" must be a string, got {}",
                yaml_type_name(&other)
            )));
        }
    };
        return Err(GlobalPolicyError::invalid(format!(
            "invalid policy type: expected {POLICY_TYPE:?}, got {}",
            quoted(&policy_type)
        )));
    let default_text = expect_string(default_value.ok_or_else(missing_fields)?, "default")?;
    let default = PolicyEffect::parse(&default_text).ok_or_else(|| {
        GlobalPolicyError::invalid(format!(
            "policy default must be \"allow\" or \"deny\", got {}",
            quoted(&default_text)
        ))
    })?;
        other => {
            return Err(GlobalPolicyError::invalid(format!(
                "policy rules must be a list, got {}",
          
```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
                return Err(GlobalPolicyError::invalid(
                    "policy fields must be type, schema_version, default and rules",
                ));
    let policy_type = expect_string(type_value.ok_or_else(missing_fields)?, "type")?;
        return Err(GlobalPolicyError::invalid("invalid policy type"));
    let default = PolicyEffect::parse(&expect_string(
        default_value.ok_or_else(missing_fields)?,
        "default",
    )?)
    .ok_or_else(|| GlobalPolicyError::invalid("policy requires an allow/deny default"))?;
        _ => {
            return Err(GlobalPolicyError::invalid("policy requires a rules list"));
        _ => Err(GlobalPolicyError::invalid(
            "policy schema_version must be an integer",
        )),
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `681aff6b` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
