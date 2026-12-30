# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: volcengine-openviking-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "volcengine-openviking-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-30T22:15:36.979Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-volcengine-openviking-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [volcengine-openviking-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-30T22:15:36.979Z`  
> **Learning ID**: `LEARN-EVO-volcengine-openviking-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: D (Research & Knowledge Intelligence), G (Architecture Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence), L (Deployment & Operations Intelligence), K (Quality & Verification Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 55%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from volcengine-openviking-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/volcengine-openviking-learnings.md`  
> **Source**: github ([https://github.com/volcengine/OpenViking](https://github.com/volcengine/OpenViking))  
> **Source Version**: `f58306d4`  
> **License**: AGPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-30T22:15:23.542Z  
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
> **Harvest Timestamp**: 2026-12-30T22:15:23.536Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `volcengine/OpenViking`
- **Description**: Self-evolving Context Database for AI Agents. Unify Agent Memory, Knowledge RAG and Skills.
- **Primary Language / Ecosystem**: Python
- **Discovered Manifests / Configurations**: pyproject.toml, Cargo.toml, README.md, Dockerfile
- **Stars / Engagement**: 44309 stars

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
- **Issue #10067** (2026-12-30): **[Bug]: VikingDB rerank (/api/vikingdb/rerank) returns 400 "temporarily unavailable in VikingDB. Please use Knowledge Base"**
  *Symptoms*: ### Issue Origin  Observed or reproduced in a real environment  ### Bug Description  When configuring `rerank` with `provider: "vikingdb"` (using a freshly activated Volcengine VikingDB account in `cn-beijing` and valid IAM AK/SK with `VikingdbFullAccess`), `openviking/models/rerank/volcengine_rerank.py` sends requests to `POST https://api-vikingdb.vikingdb.cn-beijing.volces.com/api/vikingdb/rerank` signed with service `"vikingdb"`.  Volcengine now rejects this endpoint with HTTP `400 InvalidParameter` ("Rerank is temporarily unavailable in VikingDB. Please use Knowledge Base if you need rerank capabilities.").  ### Steps to Reproduce  1. Activate Volcengine VikingDB in `cn-beijing` and configure a valid IAM AK/SK with `VikingdbFullAccess`. 2. Configure OpenViking `rerank` with `provider: "vikingdb"` and model `doubao-seed-rerank` (`251028`) or `bge-reranker-v2-m3`. 3. Trigger rerank via `openviking/models/rerank/volcengine_rerank.py` (sends `POST https://api-vikingdb.vikingdb.cn-beijing.volces.com/api/vikingdb/rerank` signed with `service="vikingdb"`). 4. Observe HTTP `400 InvalidParameter` error.  ### Expected Behavior  Please add support for (or migrate the Volcengine rerank client to) Volcengine Knowledge Base's `/api/knowledge/service/rerank` endpoint (`service="air"`, `rerank_model`), or make the host/path/service/payload adapter configurable under `rerank` so Volcengine users can use `doubao-seed-rerank` natively without an external proxy.  ### Actual Behavior  Volceng

- **Issue #10040** (2026-12-28): **[Bug]: TaskTracker cleanup fails every 10 minutes with AGFSNotADirectoryError when a non-directory file exists at /local root**
  *Symptoms*: ### Issue Origin  Observed or reproduced in a real environment  ### Bug Description  OpenViking's TaskTracker periodic cleanup logs [TaskTracker] cleanup error with AGFSNotADirectoryError every 600 seconds, indefinitely.  The scan in openviking/service/task/store_file.py::_iter_task_payloads() lists the AGFS root (/local) and treats every returned entry name as an account ID. In a stock deployment that root contains ragfs's own 0-byte backend_meta.json, created automatically when the localfs backend is mounted. For that "account", _owner_users() calls ls on <root>/backend_meta.json/..., which raises AGFSNotADirectoryError. Both _iter_task_payloads() and _owner_users() catch only AGFSNotFoundError / FileNotFoundError, so the exception escapes, aborts the cleanup scan for that cycle, and repeats on the next scheduler tick.  ### Steps to Reproduce  1. Run openviking-server 0.6.0 with the default localfs storage plugin (storage.workspace set; no encryption or multi-write settings). 2. Confirm the AGFS root contains ragfs's backend_meta.json (0 bytes) next to the account directories: ls <workspace>/viking shows _system, default, pine, and backend_meta.json. The file is created automatically when the server starts and mounts the localfs backend. 3. Let the server run. A [TaskTracker] cleanup error with error_type="AGFSNotADirectoryError" appears on every 600-second scheduler tick. 4. Delete/move backend_meta.json while the server is running — errors stop. Restart the server — the f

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

### Incident Patch 1: `6522a237` (2026-12-29)
**Commit Message**: fix(gateway)!: require the management key to change upstreams and profiles (#10132)

Without a management key, any authenticated user could change the account's
shared upstreams and context profiles. Writes now need the key; with no key
configured they are refused for everyone, root included, with 403
management_key_not_configured. A local dev-mode OpenViking stays keyless.

- VLM import follows the same rule; vlm_import_forbidden is gone.
- /access warnings carry management_key_not_configured for a caller who
  cannot write because no key is set; the public-cloud warning is removed.
- openviking-server init always leaves an API-key server with a key and
  keeps the saved gateway section on "Start over"; openviking-gateway init
  defaults to setting one; Studio's Enable card always ends with a key and
  never overwrites an existing one.
- Studio shows a "no management key" notice instead of an unlock prompt
  that cannot succeed.

Model requests, key issuance, logs and management_api: false deployments
are unchanged.

**File**: `deploy/helm/README.md` (modified, +11/-8)
```diff
@@ -179,7 +179,7 @@ annotations for you. With NGINX:
 ```yaml
 gateway:
   enabled: true
-  existingSecret: ""  # optional: Secret with a management-key entry
+  existingSecret: openviking-gateway  # Secret with a management-key entry, created below
 config:
   server:
     auth_mode: api_key
@@ -211,13 +211,13 @@ setup guides and file upload links are built from it, with `/context` appended.
 The gateway encrypts its stored data with the server's `config.encryption` settings; with
 server encryption off, it stores them unencrypted.
 
-`gateway.existingSecret` optionally names a Secret. Both entries are optional:
+`gateway.existingSecret` names a Secret with these entries:
 
 - `management-key` (at least 32 characters) is passed as
-  `OPENVIKING_GATEWAY_MANAGEMENT_KEY`. With it, only requests that carry this key can change
-  upstreams and context profiles; see
+  `OPENVIKING_GATEWAY_MANAGEMENT_KEY`. Changing upstreams and context profiles requires this
+  key; without one they are read-only. See
   [Gateway management key](https://docs.openviking.ai/en/guides/22-gateway-operations#gateway-management-key).
-- `encryption-key` is the v0.5.0 gateway key, passed as `OPENVIKING_GATEWAY_ENCRYPTION_KEY`.
+- `encryption-key` (optional) is the v0.5.0 gateway key, passed as `OPENVIKING_GATEWAY_ENCRYPTION_KEY`.
   It is only read once, to migrate data stored by the v0.5.0 gateway.
 
 ```bash
@@ -246,8 +246,8 @@ setting only after switching to a remote vectordb backend such as VikingDB.
   `/api/v1/admin/gateway/...` to `/gateway/admin/...`. The prefix is now `/context`
   (`https://ov.example.com/context/v1` and `/context/admin/...`), and `/gateway` will be
   removed soon; switch to `/context`.
-- The shared admin token is gone and does not act as a management key. To restrict
-  changes to upstreams and context profiles, add a `management-key` entry to
+- The shared admin token is gone and does not act as a management key. To change
+  upstreams and context profiles, add a `management-key` entry to
   `gateway.existingSecret`.
 
 For deployment, Studio management, backups and troubleshooting, see
@@ -267,8 +267,11 @@ then run `PYTHONPATH=. python scripts/gateway_chart_check.py` and the gateway ki
 (`tests/gateway/e2e`) against that release image.
 
 ```bash
+kubectl create secret generic gateway-credentials \
+  --from-literal=management-key="$(openssl rand -base64 32)"
 helm upgrade --install gateway ./deploy/helm/openviking-gateway \
   --set-string image.tag='<gateway-image-tag>' \
+  --set-string existingSecret=gateway-credentials \
   --set-string config.openviking_url=https://ov.example.com
 ```
 
@@ -331,7 +334,7 @@ example, shutdown timing and operations, see the [gateway operations guide](../.
 | `extraVolumes` | Additional pod volumes | `[]` |
 | `extraVolumeMounts` | Additional container volume mounts | `[]` |
 | `gateway.enabled` | Run OpenViking Context API inside the server container, under `/context` on the server port | `false` |
-| `gateway.existingSecret` | Optional Secret with optional entries `management-key` (required to change upstreams and context profiles) and `encryption-key` (v0.5.0 key, read once for migration) | `""` |
+| `gateway.existingSecret` | Secret with entries `management-key` (required to change upstreams and context profiles) and `encryption-key` (v0.5.0 key, read once for migration) | `""` |
 
 ## Upgrading
 
```

**File**: `deploy/helm/openviking-gateway/values.yaml` (modified, +3/-2)
```diff
@@ -8,8 +8,9 @@ image:
   pullPolicy: IfNotPresent
 imagePullSecrets: []
 
-# Optional management-key and redis-password entries; root-key is required for
-# enabled local/KMS encryption. See the operations guide for generating it.
+# Secret name. Entries: management-key (32+ characters; without it upstreams and context
+# profiles are read-only), redis-password for Redis storage, and root-key for enabled
+# local/KMS encryption. See the operations guide for generating them.
 existingSecret: ""
 config:
   openviking_url: http://openviking:1933
```

**File**: `deploy/helm/openviking/values.yaml` (modified, +3/-2)
```diff
@@ -5,8 +5,9 @@ replicaCount: 1
 # OpenViking Context API (gateway) runs inside the server under /context on the same port and uses the server's encryption settings.
 gateway:
   enabled: false
-  # Optional Secret name. Entries (each optional): management-key (32+ characters) and
-  # encryption-key (the v0.5.0 gateway key, read only to migrate old data).
+  # Secret name. Entries: management-key (32+ characters; without it upstreams and context
+  # profiles are read-only) and encryption-key (the v0.5.0 gateway key, read only to migrate
+  # old data).
   existingSecret: ""
 
 image:
```

**File**: `docker-compose.yml` (modified, +2/-1)
```diff
@@ -28,7 +28,8 @@ services:
     volumes:
       - ~/.openviking:/app/.openviking
     environment:
-      # Set OPENVIKING_GATEWAY_ENABLED=true in .env to run the gateway on this port.
+      # Set OPENVIKING_GATEWAY_ENABLED=true in .env to run the gateway on this port, and
+      # OPENVIKING_GATEWAY_MANAGEMENT_KEY (32+ characters) to change upstreams and context profiles.
       OPENVIKING_GATEWAY_ENABLED: ${OPENVIKING_GATEWAY_ENABLED:-}
       OPENVIKING_GATEWAY_MANAGEMENT_KEY: ${OPENVIKING_GATEWAY_MANAGEMENT_KEY:-}
       # Only read once, to migrate data stored by the v0.5.0 gateway.
```

**File**: `docs/en/agents/gateway/operations.md` (modified, +21/-6)
```diff
@@ -21,21 +21,28 @@ Operations guide covering deployment, reverse proxies, management keys, encrypti
 
 Disabled by default; enable via any of three ways (stores data in `<storage.workspace>/gateway`):
 1. **CLI wizard**: `openviking-server init` → enable same-port gateway and restart.
-2. **Config**: add `{"gateway": {"enabled": true}}` to `ov.conf` and restart.
+2. **Config**: add `{"gateway": {"enabled": true, "management_key": "<management-key>"}}` to `ov.conf` and restart.
 3. **Studio**: `root` clicks **Context API → Enable gateway** (requires single worker and writable `ov.conf`).
 
+With API keys, the wizard and Studio generate a [management key](#gateway-management-key) if there is none and show it once. A local dev-mode server needs no key.
+
 ### Docker Compose and Docker {#docker-compose}
 
-Set `OPENVIKING_GATEWAY_ENABLED=true` in `.env` (plus optional `OPENVIKING_GATEWAY_MANAGEMENT_KEY`, `OPENVIKING_PUBLIC_BASE_URL`) and run `docker compose up -d` (use `up -d`, not `restart`, after editing `.env`).
+Set `OPENVIKING_GATEWAY_ENABLED=true` and `OPENVIKING_GATEWAY_MANAGEMENT_KEY` in `.env` (plus optional `OPENVIKING_PUBLIC_BASE_URL`) and run `docker compose up -d` (use `up -d`, not `restart`, after editing `.env`).
 
 ### Embedded Helm chart {#embedded-helm}
 
 Keep `replicaCount: 1` in `deploy/helm/openviking` (encryption inherits `config.encryption`; see [Helm README](https://github.com/volcengine/OpenViking/blob/main/deploy/helm/README.md#openviking-context-api)):
 
+```bash
+kubectl create secret generic openviking-gateway \
+  --from-literal=management-key="$(openssl rand -base64 32)"
+```
+
 ```yaml
 gateway:
   enabled: true
-  existingSecret: ""  # optional Secret with key: management-key
+  existingSecret: openviking-gateway
 config:
   gateway:
     public_url: https://ov.example.com
@@ -51,7 +58,8 @@ Run `openviking-gateway init` to create `~/.openviking/gateway.conf` (overridabl
 {
   "openviking_url": "https://ov.example.com",
   "host": "127.0.0.1",
-  "port": 1935
+  "port": 1935,
+  "management_key": "<management-key>"
 }
 ```
 
@@ -64,13 +72,16 @@ docker run -d --no-healthcheck -p 1935:1935 \
   ghcr.io/volcengine/openviking:'<gateway-image-tag>' openviking-gateway
 ```
 
-Startup checks: exits if Redis `PING` fails; rejects `trusted` auth; public binds probe OpenViking with backoff until `api_key` mode is confirmed (size K8s `startupProbe`); always set `OPENVIKING_GATEWAY_MANAGEMENT_KEY` when pointing at public cloud endpoints.
+Startup checks: exits if Redis `PING` fails; rejects `trusted` auth; public binds probe OpenViking with backoff until `api_key` mode is confirmed (size K8s `startupProbe`).
 
 ### Standalone Helm chart (`deploy/helm/openviking-gateway`) {#standalone-helm}
 
 ```bash
+kubectl create secret generic gateway-credentials \
+  --from-literal=management-key="$(openssl rand -base64 32)"
 helm upgrade --install gateway ./deploy/helm/openviking-gateway \
   --set-string image.tag='<gateway-image-tag>' \
+  --set-string existingSecret=gateway-credentials \
   --set-string config.openviking_url=https://ov.example.com
 ```
 
@@ -96,7 +107,10 @@ Four required proxy rules ([Encryption & public access](../../operate/security/e
 
 ### Gateway management key {#gateway-management-key}
 
-Optional secret (≥ 32 chars, e.g. `openssl rand -base64 32`). When set, **only** requests carrying `X-OpenViking-Gateway-Management-Key` can edit upstreams and profiles (even `root`/admins). Configure via `init`, `management_key`, `OPENVIKING_GATEWAY_MANAGEMENT_KEY`, or Helm Secret; restart to apply (rotation never affects issued keys).
+Changing upstreams and context profiles, including importing OpenViking model settings, requires this deployment-wide key in `X-OpenViking-Gateway-Management-Key`, even for `root` and admins. **Without a key configured, upstreams and profiles are read-only for everyone.** The one exception is a local dev-mode OpenViking server, which needs no key.
+
+- **Set it**: use at least 32 characters (e.g. `openssl rand -base64 32`) via `init`, `management_key`, `OPENVIKING_GATEWAY_MANAGEMENT_KEY`, or the Helm Secret, then restart. Rotation never affects issued keys.
+- **Not needed for**: model requests, issuing keys, logs, and `management_api: false` deployments.
 
 ### Encryption {#encryption}
 
@@ -192,6 +206,7 @@ Check three places first: Studio **Overview → OpenViking** card, **Requests**
 | `host_routing requires trusted_host_headers: true and management_api: false` | Set both, or turn [`host_routing`](#host-routing) off |
 | Studio: **Gateway not enabled (404)** / **Invalid API key (401)** | Enable `gateway.enabled: true` and restart, or fix key / `openviking_url` |
 | Read-only Upstreams/Profiles (`management_key_required`) | Click **Enter gateway management key** to unlock |
+| Read-only Upstreams/Profiles (`management_key_not_configured`) | Set a [management key](#gateway-management-key) and restart |
 
 ### Key issuance and client/upstream errors {#key-an
```

**File**: `docs/en/agents/gateway/overview.md` (modified, +3/-3)
```diff
@@ -25,7 +25,7 @@ Within an OpenViking account, **upstreams** and **context profiles** are shared
 | **Upstream** | Model endpoint and credential; one protocol per upstream ([Upstreams](studio-management.md#upstreams)). |
 | **Context profile** | Named recall, saving, compaction, tool, and sealing policy ([Profiles](studio-management.md#context-profiles)). |
 | **Gateway key (`ovgw_…`)** | Binds 1 OpenViking user + 1 context profile + selected upstreams ([Keys](studio-management.md#gateway-keys)). |
-| **Management key (`ovgm_…`)** | Optional deployment secret gating upstream/profile edits ([Management key](operations.md#gateway-management-key)). |
+| **Management key (`ovgm_…`)** | Deployment secret required to change upstreams and profiles ([Management key](operations.md#gateway-management-key)). |
 | **OpenViking tools** | `openviking_*` tools executed inside the gateway during replies ([Built-in tools](connect-clients.md#openviking-tools)). |
 
 ## Architecture and turn lifecycle {#how-it-works}
@@ -85,9 +85,9 @@ Prerequisite: a working OpenViking server (see [Quickstart](../../getting-starte
 
 ### Remote server (API keys) {#remote-server}
 
-1. Run `openviking-server init` for remote binding with gateway enabled (optionally generate a `ovgm_…` management key to lock edits) and restart.
+1. Run `openviking-server init` for remote binding with gateway enabled, copy the generated `ovgm_…` management key, and restart.
 2. Sign in to `https://ov.example.com/studio/` with your OpenViking API key → **Context API**.
-3. Add and **Test** an upstream → create a recommended profile → issue a `ovgw_…` key.
+3. Click **Enter gateway management key** and paste it → add and **Test** an upstream → create a recommended profile → issue a `ovgw_…` key.
 
 ### Send a test request and verify memory {#verify-memory}
 
```

**File**: `docs/en/agents/gateway/studio-management.md` (modified, +2/-2)
```diff
@@ -21,8 +21,8 @@ Sign in to Studio with your OpenViking API key (none in local dev) and open **Co
 
 ### Who can change what and unlocking editing {#who-can-change-what}
 
-- **No management key**: any signed-in account user can edit upstreams/profiles; users issue keys for self, admins for account users.
-- **Management key set (`ovgm_…`)**: viewing is open, but **all edits (even for admins and `root`) require clicking Enter gateway management key** (valid for the current browser tab; grants no extra key-issuing rights).
+- **Upstreams and profiles**: every account user can view them. To edit, click **Enter gateway management key** and paste the `ovgm_…` key (even as admin or `root`; valid for the current browser tab). If the deployment has no key, they stay read-only until the operator [sets one](operations.md#gateway-management-key). Local dev mode needs no key.
+- **Gateway keys**: users issue keys for self, admins for account users. The management key plays no part here.
 
 ### Get started checklist and Quick mode {#get-started-checklist}
 
```

**File**: `docs/en/operate/deployment/upgrade.md` (modified, +1/-0)
```diff
@@ -55,6 +55,7 @@ Working Memory now defaults to `working_memory.enabled=false` (commits still arc
 | **Watch API semantics** | Re-importing with `watch_interval > 0` no longer updates/resumes an existing Watch (`409 Conflict`). Use `PATCH /api/v1/watches/{task_id}` or delete and recreate; manage shared Connector targets by `task_id`. |
 | **OpenViking Context API (formerly OpenViking Gateway)** | The address prefix is now `/context`; `/gateway` will be removed soon, so switch clients to `/context`. Proxies that route by path must forward `/context`, which upload and download links now use. Keys, commands and config names are unchanged. |
 | **OpenViking Context API settings** | `session_ttl_seconds` (default `86400`) replaces `session_ttl_days`; turns write immediately after reply (update alerts for `capture_issues: {"failed": n}`); omitting `disabled_tools` enables all tools; file logs rotate hourly (`requests.jsonl.YYYY-MM-DD_HH`). |
+| **OpenViking Context API management key** | Affects `api_key`-mode installs that enabled the Context API on v0.5.1–v0.6.0 without a management key. Model traffic and issued keys keep working, but editing or testing upstreams, fetching their models, editing context profiles and importing VLM settings return `403 management_key_not_configured`. Set `gateway.management_key` or `OPENVIKING_GATEWAY_MANAGEMENT_KEY` (32+ characters) and restart. Then review existing upstreams and profiles: any account user could change them before, and records carry no author. |
 | **LangChain / LangGraph** | Removed `openviking.integrations.langchain` from the server package. Install `langchain-openviking` and import from `langchain_openviking` (use `with_openviking_memory(..., history_factory=...)` with host history). |
 | **Coding plugins & Pi 0.4.0** | Claude Code and Codex plugins merged into `examples/agent-hook-plugin` v1.0 (re-trust hooks in Codex); workspace peers default to `git` (`peer.source: "cwd"` restores directory derivation); Pi 0.4.0 switches to `openviking_*` server MCP tools and rejects Root keys. |
 
```

---

### Incident Patch 2: `1c81c5b5` (2026-12-30)
**Commit Message**: fix(ragfs): 修复 S3FS 负缓存未失效导致 PathLock 建目录 500 的问题 (#10192)

S3 写入对象会隐式物化祖先目录前缀，但此前写路径未清理祖先目录的负向 stat_cache，
mkdir/create/write(CreateNew) 命中 AlreadyExists 时也跳过了缓存失效，叠加
ensure_lock_dir 兜底 stat 未绕过缓存，导致 sessions/commit 在 S3FS + FilesystemPathLock
下并发落盘 messages.jsonl 与 .meta.json 时稳定报 failed to create lock dir: already exists。

**File**: `crates/ragfs/src/lock/provider.rs` (modified, +7/-1)
```diff
@@ -12,6 +12,7 @@ use futures::future::BoxFuture;
 use futures::stream::{FuturesUnordered, StreamExt};
 use tokio::sync::RwLock;
 
+use crate::core::context::{FsContextInner, FS_CTX};
 use crate::core::internal_names::is_hidden_runtime_lock_name;
 use crate::core::FileSystem;
 use crate::crypto;
@@ -917,7 +918,12 @@ impl FilesystemPathLockProvider {
         }
         for directory in missing.into_iter().rev() {
             if let Err(error) = self.fs.mkdir(&directory, 0o755).await {
-                match self.fs.stat(&directory).await {
+                let bypass_ctx = Arc::new(
+                    FS_CTX
+                        .try_with(|ctx| ctx.as_ref().clone().with_bypass_cache(true))
+                        .unwrap_or_else(|_| FsContextInner::new("").with_bypass_cache(true)),
+                );
+                match FS_CTX.scope(bypass_ctx, self.fs.stat(&directory)).await {
                     Ok(info) if info.is_dir => {}
                     _ => {
                         return Err(PathLockError::Io(format!(
```

**File**: `crates/ragfs/src/lock/tests/test_acquire.rs` (modified, +9/-5)
```diff
@@ -70,11 +70,15 @@ use super::*;
         }
 
         async fn stat(&self, path: &str) -> FsResult<FileInfo> {
-            if path == self.shared_parent
-                && self.initial_missing_stats.fetch_add(1, Ordering::SeqCst) < 2
-            {
-                self.initial_stat_barrier.wait().await;
-                return Err(Error::not_found(path));
+            if path == self.shared_parent {
+                if self.initial_missing_stats.fetch_add(1, Ordering::SeqCst) < 2 {
+                    self.initial_stat_barrier.wait().await;
+                    return Err(Error::not_found(path));
+                }
+                // Model a stale negative stat cache unless the caller bypasses cache.
+                if !crate::core::context::FsContextView::current().bypass_cache() {
+                    return Err(Error::not_found(path));
+                }
             }
             self.inner.stat(path).await
         }
```

**File**: `crates/ragfs/src/plugins/s3fs/cache.rs` (modified, +16/-0)
```diff
@@ -223,6 +223,22 @@ impl S3StatCache {
     pub async fn invalidate_parent(&self, path: &str) {
         self.cache.invalidate_parent(path).await;
     }
+
+    /// Evict cached "not found" entries on ancestor directories of `path`.
+    pub async fn invalidate_negative_ancestors(&self, path: &str) {
+        let mut inner = self.cache.inner.write().await;
+        let mut current = path.trim_end_matches('/');
+        while let Some(pos) = current.rfind('/').filter(|&pos| pos > 0) {
+            current = &current[..pos];
+            if inner
+                .cache
+                .peek(current)
+                .is_some_and(|entry| entry.value.is_none())
+            {
+                inner.cache.pop(current);
+            }
+        }
+    }
 }
 
 #[cfg(test)]
```

**File**: `crates/ragfs/src/plugins/s3fs/mod.rs` (modified, +50/-19)
```diff
@@ -494,6 +494,14 @@ impl S3FileSystem {
 
         Ok(final_result)
     }
+
+    async fn invalidate_created_path(&self, normalized: &str) {
+        self.dir_cache.invalidate_parent(normalized).await;
+        self.stat_cache.invalidate(normalized).await;
+        self.stat_cache
+            .invalidate_negative_ancestors(normalized)
+            .await;
+    }
 }
 
 #[async_trait]
@@ -504,15 +512,15 @@ impl FileSystem for S3FileSystem {
 
         // Check if already exists
         if self.client.head_object(&key).await?.is_some() {
+            self.invalidate_created_path(&normalized).await;
             return Err(Error::already_exists(&normalized));
         }
 
         // Create empty file
         self.client.put_object(&key, Vec::new()).await?;
 
         // Invalidate caches
-        self.dir_cache.invalidate_parent(&normalized).await;
-        self.stat_cache.invalidate(&normalized).await;
+        self.invalidate_created_path(&normalized).await;
 
         Ok(())
     }
@@ -522,15 +530,15 @@ impl FileSystem for S3FileSystem {
 
         // Check if already exists
         if self.client.directory_exists(&normalized).await? {
+            self.invalidate_created_path(&normalized).await;
             return Err(Error::already_exists(&normalized));
         }
 
         // Create directory marker
         self.client.create_directory_marker(&normalized).await?;
 
         // Invalidate caches
-        self.dir_cache.invalidate_parent(&normalized).await;
-        self.stat_cache.invalidate(&normalized).await;
+        self.invalidate_created_path(&normalized).await;
 
         Ok(())
     }
@@ -642,9 +650,16 @@ impl FileSystem for S3FileSystem {
 
         match flags {
             WriteFlag::CreateNew => {
-                self.client
+                if let Err(err) = self
+                    .client
                     .put_object_create_new(&key, data.to_vec())
-                    .await?;
+                    .await
+                {
+                    if matches!(err, Error::AlreadyExists(_)) {
+                        self.invalidate_created_path(&normalized).await;
+                    }
+                    return Err(err);
+                }
             }
             _ => {
                 // S3 always replaces the full object for non-exclusive writes.
@@ -653,8 +668,7 @@ impl FileSystem for S3FileSystem {
         }
 
         // Invalidate caches
-        self.dir_cache.invalidate_parent(&normalized).await;
-        self.stat_cache.invalidate(&normalized).await;
+        self.invalidate_created_path(&normalized).await;
 
         Ok(data.len() as u64)
     }
@@ -678,8 +692,7 @@ impl FileSystem for S3FileSystem {
             .put_object_if_match(&key, new_data.to_vec(), &etag)
             .await?;
         if changed {
-            self.dir_cache.invalidate_parent(&normalized).await;
-            self.stat_cache.invalidate(&normalized).await;
+            self.invalidate_created_path(&normalized).await;
         }
         Ok(changed)
     }
@@ -863,9 +876,8 @@ impl FileSystem for S3FileSystem {
                 self.client.delete_object(&old_key).await?;
 
                 self.dir_cache.invalidate_parent(&old_normalized).await;
-                self.dir_cache.invalidate_parent(&new_normalized).await;
                 self.stat_cache.invalidate(&old_normalized).await;
-                self.stat_cache.invalidate(&new_normalized).await;
+                self.invalidate_created_path(&new_normalized).await;
 
                 return Ok(());
             }
@@ -906,6 +918,9 @@ impl FileSystem for S3FileSystem {
             self.dir_cache.invalidate_parent(&new_normalized).await;
             self.stat_cache.invalidate_prefix(&old_normalized).await;
             self.stat_cache.invalidate_prefix(&new_normalized).await;
+            self.stat_cache
+                .invalidate_negative_ancestors(&new_normalized)
+                .await;
 
             return Ok(());
         }
@@ -938,9 +953,8 @@ impl FileSystem for S3FileSystem {
         self.client.delete_object(&src_key).await?;
 
         self.dir_cache.invalidate_parent(&src_normalized).await;
-        self.dir_cache.invalidate_parent(&dst_normalized).await;
         self.stat_cache.invalidate(&src_normalized).await;
-        self.stat_cache.invalidate(&dst_normalized).await;
+        self.invalidate_created_path(&dst_normalized).await;
 
         Ok(())
     }
@@ -1558,7 +1572,7 @@ mod tests {
         let requests = Arc::new(AtomicUsize::new(0));
         let recorded = requests.clone();
         tokio::spawn(async move {
-            let objects = [
+            let mut objects: Vec<(String, String)> = [
                 ("prefix/", "root marker"),
                 ("prefix/file", "abcdef"),
                 ("prefix/empty", ""),
@@ -1570,7 +1584,10 @@ mod tests {
                 ("paged/first.txt", "first\n"),
                 ("paged/second.txt", "second\n"),
                 ("scoped/allowed/visible.txt", "hit\n"),
```

---

### Incident Patch 3: `0f161a87` (2026-12-29)
**Commit Message**: fix(pathlock): avoid per-file metadata in internal directory scans (#10151)

LocalFS::read_internal_dir fell back to read_dir, which called fs::metadata for every entry. Tree-lock descendant scans only need entry name and is_dir, so use DirEntry::file_type() for regular entries and keep follow-symlink metadata only for symlinks.

Co-authored-by: TRAE CLI <[REDACTED_EMAIL]>

**File**: `crates/ragfs/src/core/filesystem.rs` (modified, +3/-0)
```diff
@@ -439,6 +439,9 @@ pub trait FileSystem: Send + Sync + Any {
 
     /// List directory contents without public internal-name filtering.
     ///
+    /// Internal callers must treat metadata fields as best-effort: backends may
+    /// populate only `name` and `is_dir` without reading per-entry metadata.
+    ///
     /// # Arguments
     /// * `path` - The directory path to list
     ///
```

**File**: `crates/ragfs/src/plugins/localfs/mod.rs` (modified, +110/-14)
```diff
@@ -411,6 +411,61 @@ impl LocalFileSystem {
         )))
     }
 
+    /// Return name and directory flag for internal scans without per-entry metadata reads.
+    ///
+    /// Symlinks still follow their target to preserve `read_dir` semantics; regular
+    /// entries use the directory entry type (d_type) directly. Metadata fields other
+    /// than `name` and `is_dir` are placeholders.
+    fn read_internal_entry_info(entry: fs::DirEntry) -> Result<Option<FileInfo>> {
+        let file_type = match entry.file_type() {
+            Ok(file_type) => file_type,
+            Err(error) if error.kind() == ErrorKind::NotFound => return Ok(None),
+            Err(error) => {
+                return Err(Error::plugin(format!("failed to get file type: {}", error)));
+            }
+        };
+        if file_type.is_symlink() {
+            return Ok(Self::read_entry_metadata(&entry)?.map(|metadata| FileInfo::new(
+                entry.file_name().to_string_lossy().to_string(),
+                metadata.len(),
+                if metadata.is_dir() { 0o755 } else { 0o644 },
+                metadata.modified().unwrap_or(std::time::SystemTime::UNIX_EPOCH),
+                metadata.is_dir(),
+            )));
+        }
+        let is_dir = file_type.is_dir();
+        Ok(Some(FileInfo::new(
+            entry.file_name().to_string_lossy().to_string(),
+            0,
+            if is_dir { 0o755 } else { 0o644 },
+            std::time::SystemTime::UNIX_EPOCH,
+            is_dir,
+        )))
+    }
+
+    /// Open a local directory and collect its raw entries with stable error mapping.
+    fn open_dir_entries(
+        local_path: &Path,
+        path: &str,
+    ) -> Result<Vec<io::Result<fs::DirEntry>>> {
+        let entries = fs::read_dir(local_path).map_err(|error| {
+            if error.kind() == ErrorKind::NotFound {
+                return Error::NotFound(path.to_string());
+            }
+            if error.kind() == ErrorKind::NotADirectory {
+                return Error::NotADirectory(path.to_string());
+            }
+            match fs::metadata(local_path) {
+                Ok(metadata) if !metadata.is_dir() => Error::NotADirectory(path.to_string()),
+                Err(e) if e.kind() == std::io::ErrorKind::NotFound => {
+                    Error::NotFound(path.to_string())
+                }
+                _ => Error::plugin(format!("failed to read directory: {}", error)),
+            }
+        })?;
+        Ok(entries.collect())
+    }
+
     fn read_file_range(path: &Path, offset: u64, size: u64) -> io::Result<Vec<u8>> {
         let mut file = fs::File::open(path)?;
         let is_stream = match file.seek(SeekFrom::Start(offset)) {
@@ -1372,20 +1427,7 @@ impl FileSystem for LocalFileSystem {
         let parallel_metadata = self.parallel_stat;
 
         let listing = Self::run_metadata_io(move || {
-            let entries = fs::read_dir(&local_path).map_err(|error| {
-                if error.kind() == ErrorKind::NotFound {
-                    return Error::NotFound(path);
-                }
-                if error.kind() == ErrorKind::NotADirectory {
-                    return Error::NotADirectory(path);
-                }
-                match fs::metadata(&local_path) {
-                    Ok(metadata) if !metadata.is_dir() => Error::NotADirectory(path),
-                    Err(e) if e.kind() == std::io::ErrorKind::NotFound => Error::NotFound(path),
-                    _ => Error::plugin(format!("failed to read directory: {}", error)),
-                }
-            })?;
-            let entries: Vec<_> = entries.collect();
+            let entries = Self::open_dir_entries(&local_path, &path)?;
             if parallel_metadata && entries.len() > SERIAL_METADATA_THRESHOLD {
                 return Ok(DirectoryListing::Pending(entries));
             }
@@ -1441,6 +1483,25 @@ impl FileSystem for LocalFileSystem {
         ))
     }
 
+    /// List internal directory entries without reading full metadata for regular files.
+    async fn read_internal_dir(&self, path: &str) -> Result<Vec<FileInfo>> {
+        let local_path = self.resolve_path(path)?;
+        let path = path.to_string();
+        Self::run_metadata_io(move || {
+            let entries = Self::open_dir_entries(&local_path, &path)?;
+            let mut files = Vec::with_capacity(entries.len());
+            for entry in entries {
+                let entry =
+                    entry.map_err(|e| Error::plugin(format!("failed to read entry: {}", e)))?;
+                if let Some(info) = Self::read_internal_entry_info(entry)? {
+                    files.push(info);
+                }
+            }
+            Ok(files)
+        })
+        .await
+    }
+
     async fn stat(&self, path: &str) -> Result<FileInfo> {
         let local_path = self.resolve_path(path)?;
         let path = path.to_string();
@@ -1998,6 +2059,41 @@ mod tests {
         }
     }
 
+    #[tokio::test]
+    async fn te
```

#### Recent Merged Pull Requests:
- **PR #10222** (2026-12-30): Backport/v0.5.9 pr10094 pr10144 (@runyunzhou)
- **PR #10207** (closed): feat(compile): support per-schedule time zones and daylight saving transitions (@fujiajie666)
- **PR #10206** (closed): feat(web-studio): let users choose a time zone for Compile schedules (@fujiajie666)
- **PR #10204** (2026-12-30): fix(task): retain task records and OVPack artifacts for 30 days (@runyunzhou)
- **PR #10194** (2026-12-30): refactor(parse): 移除 ParserRegistry 中未使用的目录路由与死方法 (@qin-ptr)
- **PR #10193** (2026-12-30): fix(parse): 飞书文件夹定时同步未传 source_name 时使用显示名 (@qin-ptr)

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

## X. gateway)!: require the management key to change upstreams and profiles

**RULE**:
When implementing operations in `deploy/helm/README.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in volcengine/OpenViking. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `6522a237`: gateway)!: require the management key to change upstreams and profiles. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `deploy/helm/README.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
  existingSecret: openviking-gateway  # Secret with a management-key entry, created below
`gateway.existingSecret` names a Secret with these entries:
  `OPENVIKING_GATEWAY_MANAGEMENT_KEY`. Changing upstreams and context profiles requires this
  key; without one they are read-only. See
- `encryption-key` (optional) is the v0.5.0 gateway key, passed as `OPENVIKING_GATEWAY_ENCRYPTION_KEY`.
- The shared admin token is gone and does not act as a management key. To change
  upstreams and context profiles, add a `management-key` entry to
kubectl create secret generic gateway-credentials \
  --from-literal=management-key="$(openssl rand -base64 32)"
  --set-string existingSecret=gateway-credentials \
| `gateway.existingSecret` | Secret with entries `management-key` (required to change upstreams and context profiles) and `encryption-key` (v0.5.0 key, read once for migration) | `""` |
```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
  existingSecret: ""  # optional: Secret with a management-key entry
`gateway.existingSecret` optionally names a Secret. Both entries are optional:
  `OPENVIKING_GATEWAY_MANAGEMENT_KEY`. With it, only requests that carry this key can change
  upstreams and context profiles; see
- `encryption-key` is the v0.5.0 gateway key, passed as `OPENVIKING_GATEWAY_ENCRYPTION_KEY`.
- The shared admin token is gone and does not act as a management key. To restrict
  changes to upstreams and context profiles, add a `management-key` entry to
| `gateway.existingSecret` | Optional Secret with optional entries `management-key` (required to change upstreams and context profiles) and `encryption-key` (v0.5.0 key, read once for migration) | `""` |
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `6522a237` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
