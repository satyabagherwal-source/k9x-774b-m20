# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: volcengine-openviking-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "volcengine-openviking-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-18T00:50:37.777Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-volcengine-openviking-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [volcengine-openviking-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-18T00:50:37.777Z`  
> **Learning ID**: `LEARN-EVO-volcengine-openviking-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: D (Research & Knowledge Intelligence), G (Architecture Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence), K (Quality & Verification Intelligence), L (Deployment & Operations Intelligence), A (Human & Need Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 54%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from volcengine-openviking-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/volcengine-openviking-learnings.md`  
> **Source**: github ([https://github.com/volcengine/OpenViking](https://github.com/volcengine/OpenViking))  
> **Source Version**: `81c17f25`  
> **License**: AGPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-18T00:50:29.264Z  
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
> **Harvest Timestamp**: 2026-12-18T00:50:29.259Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `volcengine/OpenViking`
- **Description**: Self-evolving Context Database for AI Agents. Unify Agent Memory, Knowledge RAG and Skills.
- **Primary Language / Ecosystem**: Python
- **Discovered Manifests / Configurations**: pyproject.toml, Cargo.toml, README.md, Dockerfile
- **Stars / Engagement**: 43802 stars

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

### Incident Patch 1: `b10795dc` (2026-12-17)
**Commit Message**: fix(ragfs): preserve NotFound during LocalFS removal (#9496)

* fix(ragfs): preserve NotFound during LocalFS removal

Choose the non-recursive removal operation from the entry type and preserve the original error if the entry disappears before the deletion. This lets the existing snapshot ignore endpoint honor its idempotent delete contract.

Keep invalid parent paths and non-empty directories distinguishable from missing entries. Cover the distinction with a LocalFS regression test.

* fix(ragfs): normalize non-empty directory removal errors

Map AlreadyExists to DirectoryNotEmpty only for remove_dir, since POSIX permits EEXIST as well as ENOTEMPTY. Keep metadata and file removal error handling unchanged.

Extend real LocalFS regression coverage for files, empty and non-empty directories, concurrent deletion, and symbolic links. Validate all 38 LocalFS tests and deterministic EEXIST/ENOENT syscall injection on Linux.

**File**: `crates/ragfs/src/plugins/localfs/mod.rs` (modified, +117/-20)
```diff
@@ -1059,28 +1059,33 @@ impl FileSystem for LocalFileSystem {
 
     async fn remove(&self, path: &str) -> Result<()> {
         let local_path = self.resolve_path(path)?;
+        let map_remove_error = |error: io::Error| match error.kind() {
+            ErrorKind::NotFound => Error::NotFound(path.to_string()),
+            ErrorKind::NotADirectory => Error::NotADirectory(path.to_string()),
+            ErrorKind::DirectoryNotEmpty => Error::DirectoryNotEmpty(path.to_string()),
+            _ => Error::plugin(format!("failed to remove: {}", error)),
+        };
+        let file_type = fs::symlink_metadata(&local_path)
+            .map_err(map_remove_error)?
+            .file_type();
+        let is_dir = file_type.is_dir();
+        #[cfg(windows)]
+        let is_dir = {
+            use std::os::windows::fs::FileTypeExt;
+            is_dir || file_type.is_symlink_dir()
+        };
 
-        // Check if exists
-        if !local_path.exists() {
-            return Err(Error::NotFound(path.to_string()));
-        }
-
-        // If directory, check if empty
-        if local_path.is_dir() {
-            let entries = fs::read_dir(&local_path)
-                .map_err(|e| Error::plugin(format!("failed to read directory: {}", e)))?;
-
-            if entries.count() > 0 {
-                return Err(Error::plugin(format!("directory not empty: {}", path)));
-            }
+        // The entry can disappear after the metadata lookup. Keep the deletion's
+        // original error so callers can distinguish a missing entry from bad paths.
+        if is_dir {
+            // POSIX permits EEXIST as well as ENOTEMPTY for a non-empty directory.
+            fs::remove_dir(&local_path).map_err(|error| match error.kind() {
+                ErrorKind::AlreadyExists => Error::DirectoryNotEmpty(path.to_string()),
+                _ => map_remove_error(error),
+            })
+        } else {
+            fs::remove_file(&local_path).map_err(map_remove_error)
         }
-
-        // Remove file or empty directory
-        fs::remove_file(&local_path)
-            .or_else(|_| fs::remove_dir(&local_path))
-            .map_err(|e| Error::plugin(format!("failed to remove: {}", e)))?;
-
-        Ok(())
     }
 
     async fn remove_all(&self, path: &str) -> Result<()> {
@@ -1554,6 +1559,98 @@ mod tests {
         std::fs::write(path, content).unwrap();
     }
 
+    #[tokio::test]
+    async fn test_remove_preserves_file_and_directory_errors() {
+        let (dir, fs) = localfs();
+        write_file(dir.path(), "file", "content");
+
+        #[cfg(unix)]
+        assert!(matches!(
+            fs.remove("/file/child").await,
+            Err(Error::NotADirectory(_))
+        ));
+        fs.remove("/file").await.unwrap();
+        assert!(matches!(fs.remove("/file").await, Err(Error::NotFound(_))));
+
+        fs::create_dir(dir.path().join("nonempty")).unwrap();
+        write_file(dir.path(), "nonempty/child", "keep");
+        assert!(matches!(
+            fs.remove("/nonempty").await,
+            Err(Error::DirectoryNotEmpty(_))
+        ));
+        assert!(dir.path().join("nonempty/child").exists());
+        fs.remove("/nonempty/child").await.unwrap();
+        fs.remove("/nonempty").await.unwrap();
+        assert!(matches!(
+            fs.remove("/nonempty").await,
+            Err(Error::NotFound(_))
+        ));
+    }
+
+    #[cfg(unix)]
+    #[test]
+    fn test_remove_handles_concurrent_deletion() {
+        let (dir, fs) = localfs();
+        for _ in 0..8 {
+            write_file(dir.path(), "race", "content");
+            let barrier = std::sync::Barrier::new(2);
+            let results = std::thread::scope(|scope| {
+                let remove = || {
+                    barrier.wait();
+                    futures::executor::block_on(fs.remove("/race"))
+                };
+                let first = scope.spawn(remove);
+                let second = scope.spawn(remove);
+                [first.join().unwrap(), second.join().unwrap()]
+            });
+            assert_eq!(results.iter().filter(|result| result.is_ok()).count(), 1);
+            assert_eq!(
+                results
+                    .iter()
+                    .filter(|result| matches!(result, Err(Error::NotFound(_))))
+                    .count(),
+                1
+            );
+            assert!(!dir.path().join("race").exists());
+        }
+    }
+
+    #[cfg(any(unix, windows))]
+    #[tokio::test]
+    async fn test_remove_symlinks_preserves_target() {
+        let (dir, fs) = localfs();
+        fs::create_dir(dir.path().join("target")).unwrap();
+        write_file(dir.path(), "target/file", "keep");
+        #[cfg(unix)]
+        let link = |target, path| std::os::unix::fs::symlink(target, path);
+        #[cfg(windows)]
+        let link = |target, path| std::os::windows::fs::symlink_dir(target, path);
+        if let Err(error) = link("target", dir.path().join("link")) {
+            #[cfg(window
```

---

### Incident Patch 2: `95006270` (2026-12-17)
**Commit Message**: fix(parse): 图片 URI 重写复用 markdown_safe_viking_uri (#9492)

PR #9487 回退图片文件名 URL 编码为字面拼接后，含 `#`、`%`、`)` 等 ASCII 特殊字符的图片在 Markdown 渲染与 Studio 预览中会被截断或误解码。改为复用 `abstract_overview.markdown_safe_viking_uri`，保留中文等非 ASCII 字符原样，同时转义 ASCII URI/Markdown 语法冲突字符。

Co-authored-by: qin-ptr <[REDACTED_EMAIL]>
Co-authored-by: qin-ctx <[REDACTED_EMAIL]>

**File**: `openviking/parse/image_rewrite.py` (modified, +2/-1)
```diff
@@ -17,6 +17,7 @@
 
 from openviking.observability.log_safety import safe_path_for_log, safe_uri_for_log
 from openviking.server.identity import RequestContext
+from openviking.storage.abstract_overview import markdown_safe_viking_uri
 from openviking.storage.viking_fs import get_viking_fs
 from openviking.utils.path_safety import normalize_storage_path_segments
 from openviking_cli.utils import get_logger
@@ -422,7 +423,7 @@ def _mapped_uri(path: str) -> Optional[str]:
         """viking:// URI for *path* if the mapping covers it, else None."""
         image_name = mappings.get(path)
         if image_name and image_name in available_images:
-            return f"{image_dir}/{image_name}"
+            return markdown_safe_viking_uri(f"{image_dir}/{image_name}")
         if log_stats is not None:
             log_stats["skipped"] = log_stats.get("skipped", 0) + 1
         logger.debug("Image missing; leaving reference unchanged target=%s", safe_uri_for_log(path))
```

**File**: `tests/parse/test_understanding_api_artifact_images.py` (modified, +15/-17)
```diff
@@ -52,7 +52,7 @@ async def delete_temp(self, uri):
         "中文 图",
         "percent%20",
         "hash#image",
-        "plus+image",
+        "plus+closing)paren",
         "中文",
     ],
 )
@@ -106,23 +106,21 @@ async def test_build_artifact_image_mappings_uses_existing_sibling_images(tmp_pa
         mappings["正文.md"],
     )
     assert count == 2
-    assert f"![image](viking://resources/doc/{stored_png})" in rewritten
-    assert f'<img src="viking://resources/doc/{stored_jpg}">' in rewritten
+    if stem in {"plain", "space name", "中文 图", "中文"}:
+        assert f"![image](viking://resources/doc/{stored_png})" in rewritten
+        assert f'<img src="viking://resources/doc/{stored_jpg}">' in rewritten
     assert f"![example]({png_ref})" in rewritten
-    if "%" not in stored_png and "#" not in stored_png:
-        rendered = BeautifulSoup(MarkdownIt("commonmark").render(rewritten), "html.parser")
-        images = rendered.find_all("img")
-        assert (
-            len(images) == 6
-        )  # Two rewritten and four unchanged refs; the fenced example is text.
-        for image, stored_name in zip(images[:2], (stored_png, stored_jpg), strict=True):
-            destination = urlsplit(str(image["src"]))
-            assert destination.scheme == "viking" and destination.netloc == "resources"
-            assert not destination.query and not destination.fragment
-            assert unquote(destination.path) == f"/doc/{stored_name}"
-            assert (root / unquote(destination.path).removeprefix("/doc/")).read_bytes() == (
-                root / stored_name
-            ).read_bytes()
+    rendered = BeautifulSoup(MarkdownIt("commonmark").render(rewritten), "html.parser")
+    images = rendered.find_all("img")
+    assert len(images) == 6  # Two rewritten and four unchanged refs; the fenced example is text.
+    for image, stored_name in zip(images[:2], (stored_png, stored_jpg), strict=True):
+        destination = urlsplit(str(image["src"]))
+        assert destination.scheme == "viking" and destination.netloc == "resources"
+        assert not destination.query and not destination.fragment
+        assert unquote(destination.path) == f"/doc/{stored_name}"
+        assert (root / unquote(destination.path).removeprefix("/doc/")).read_bytes() == (
+            root / stored_name
+        ).read_bytes()
 
 
 @pytest.mark.asyncio
```

---

### Incident Patch 3: `ac8316ac` (2026-12-17)
**Commit Message**: fix(ovpack): remove default full dump size and count limits (#9489)

* fix(ovpack): remove default full dump size and count limits

* test(ovpack): remove redundant full dump limit unit tests

* perf(ovpack): 优化全量备份路径校验并移出主事件循环

取消全量备份默认文件数上限后，validate_paths 会在高文件数清单下因逐条构造 Path.parents 并留在事件循环同步执行而造成明显 CPU 与延迟开销。本次改为单次构建路径集合、预编译正则并按斜杠前缀切片校验父路径冲突，同时将 validate_paths 与 index.json 序列化通过 _disk 移至工作线程。

Co-authored-by: qin-ctx <[REDACTED_EMAIL]>

---------

Co-authored-by: qin-ctx <[REDACTED_EMAIL]>
Co-authored-by: qin-ptr <[REDACTED_EMAIL]>

**File**: `docs/en/api/14-ovpack.md` (modified, +6/-4)
```diff
@@ -27,10 +27,12 @@ rejected with HTTP 400; `wait=false` and `include_vectors=true` are accepted.
 Download each indexed file, verify its SHA-256, and preserve the relative paths.
 Artifacts are available to the submitter after completion and expire with the task.
 
-The default limits are 512 MiB per file (`temp_upload.shared_max_size_bytes`),
-32 GiB per dump (`pack.full_dump_max_bytes`), 10,000 files
-(`pack.full_dump_max_files`) and 32 MiB for `full-dump.json`
-(`pack.full_dump_manifest_max_bytes`). `max_part_size` is a target for inner
+By default, full dumps have no total-size or file-count limit. Administrators
+can set positive `pack.full_dump_max_bytes` and `pack.full_dump_max_files` limits;
+omitted or `null` values mean unlimited, with no fixed file-count ceiling.
+The default limits remain 512 MiB per file (`temp_upload.shared_max_size_bytes`)
+and 32 MiB for `full-dump.json` (`pack.full_dump_manifest_max_bytes`).
+Storage and processing failures still fail the task. `max_part_size` is a target for inner
 OVPack parts. A file that exceeds the upload limit causes the backup task to
 fail before it publishes any files. Allow server disk space to stage the dump.
 Stop business, background, and external storage writers before submitting a full
```

**File**: `docs/zh/api/14-ovpack.md` (modified, +6/-3)
```diff
@@ -24,9 +24,12 @@ MCP 文档和 live-context 绑定。部署配置、API Key、watch 控制文件
 
 逐文件下载并校验 SHA-256，保留归档的相对路径。备份产物仅在任务完成后向提交者开放，并随任务过期。
 
-默认单个文件上限为 512 MiB（`temp_upload.shared_max_size_bytes`），整份归档上限
-32 GiB（`pack.full_dump_max_bytes`），最多 10,000 个文件（`pack.full_dump_max_files`），
-`full-dump.json` 上限 32 MiB（`pack.full_dump_manifest_max_bytes`）。
+全量备份默认不限制整份归档大小和文件数量。管理员仍可通过
+`pack.full_dump_max_bytes` 和 `pack.full_dump_max_files` 配置正数上限；
+省略或设为 `null` 表示不限，文件数量也没有固定的配置上限。
+单个文件默认上限仍为 512 MiB（`temp_upload.shared_max_size_bytes`），
+`full-dump.json` 默认上限仍为 32 MiB（`pack.full_dump_manifest_max_bytes`）。
+实际存储或处理失败仍会使任务失败。
 `max_part_size` 是内部 OVPack 分片的目标大小。如果实际产物有单件超过上传上限，
 备份任务会失败且不发布产物。服务端需要预留整份归档的暂存空间。
 
```

**File**: `openviking/service/full_dump_tasks.py` (modified, +27/-11)
```diff
@@ -19,20 +19,28 @@
 FULL_DUMP_TASK_TYPES = frozenset({"pack_backup_full"})
 FULL_DUMP_ARTIFACT_DIR = "viking://upload/.full-dump-artifacts"
 MANIFEST = "full-dump.json"
+_VALID_PATH_RE = re.compile(r"[A-Za-z0-9_.@/-]+")
+_INVALID_PATH_PARTS = frozenset({"", ".", ".."})
 
 
 def validate_paths(names, limit):
-    if len(names) > limit or MANIFEST not in names or len(set(names)) != len(names):
+    if limit is not None and len(names) > limit:
         raise InvalidArgumentError("Invalid full dump file list")
     paths = set(names)
+    if MANIFEST not in paths or len(paths) != len(names):
+        raise InvalidArgumentError("Invalid full dump file list")
     for name in names:
         if (
             len(name) > 1024
-            or not re.fullmatch(r"[A-Za-z0-9_.@/-]+", name)
-            or any(part in {"", ".", ".."} for part in name.split("/"))
-            or any(parent.as_posix() in paths for parent in Path(name).parents)
+            or _VALID_PATH_RE.fullmatch(name) is None
+            or any(part in _INVALID_PATH_PARTS for part in name.split("/"))
         ):
             raise InvalidArgumentError("Invalid or conflicting full dump file path")
+        idx = name.find("/")
+        while idx != -1:
+            if name[:idx] in paths:
+                raise InvalidArgumentError("Invalid or conflicting full dump file path")
+            idx = name.find("/", idx + 1)
 
 
 def _manifest_inventory(path):
@@ -53,7 +61,10 @@ def check_sizes(self, sizes):
         if (
             sizes[MANIFEST] > self.config.full_dump_manifest_max_bytes
             or max(sizes.values()) > self.store.temp_cfg.shared_max_size_bytes
-            or sum(sizes.values()) > self.config.full_dump_max_bytes
+            or (
+                self.config.full_dump_max_bytes is not None
+                and sum(sizes.values()) > self.config.full_dump_max_bytes
+            )
         ):
             raise InvalidArgumentError("Full dump exceeds its manifest, file or total size limit")
 
@@ -72,8 +83,14 @@ async def check_part(part, _path):
                 count += 1
                 if (
                     part["size"] > self.store.temp_cfg.shared_max_size_bytes
-                    or total > self.config.full_dump_max_bytes
-                    or count >= self.config.full_dump_max_files
+                    or (
+                        self.config.full_dump_max_bytes is not None
+                        and total > self.config.full_dump_max_bytes
+                    )
+                    or (
+                        self.config.full_dump_max_files is not None
+                        and count >= self.config.full_dump_max_files
+                    )
                 ):
                     raise InvalidArgumentError("Full dump parts exceed the file or total budget")
 
@@ -88,7 +105,7 @@ async def check_part(part, _path):
             manifest_size = manifest.stat().st_size
             self.check_sizes({MANIFEST: manifest_size})
             inventory = await _disk(_manifest_inventory, manifest)
-            validate_paths([MANIFEST, *inventory], self.config.full_dump_max_files)
+            await _disk(validate_paths, [MANIFEST, *inventory], self.config.full_dump_max_files)
             _, digest = await _disk(sha256_file, str(manifest))
             files = {MANIFEST: {"size": manifest_size, "sha256": digest}, **inventory}
             self.check_sizes({name: entry["size"] for name, entry in files.items()})
@@ -100,9 +117,8 @@ async def check_part(part, _path):
                     raise InvalidArgumentError("Full dump file changed while publishing")
                 suffix = "manifest" if pos == 0 else f"parts/{pos}"
                 index.append({"path": name, **entry, "download_path": f"{download}/{suffix}"})
-            await vfs.write_file_bytes(
-                f"{root}/index.json", json.dumps({"files": index}).encode(), ctx=ctx
-            )
+            index_bytes = await _disk(lambda: json.dumps({"files": index}).encode())
+            await vfs.write_file_bytes(f"{root}/index.json", index_bytes, ctx=ctx)
             return {"file_count": len(index), "download_path": download}
         except BaseException:
             with anyio.CancelScope(shield=True), suppress(AGFSNotFoundError):
```

**File**: `openviking_cli/utils/config/pack_config.py` (modified, +2/-2)
```diff
@@ -10,6 +10,6 @@ class PackConfig(BaseModel):
 
     max_single_file_bytes: int = Field(256 * 1024 * 1024, gt=0)
     default_part_size_bytes: int = Field(256 * 1024 * 1024, gt=0)
-    full_dump_max_bytes: int = Field(32 * 1024**3, gt=0)
-    full_dump_max_files: int = Field(10_000, gt=0, le=100_000)
+    full_dump_max_bytes: int | None = Field(None, gt=0, description="None means unlimited")
+    full_dump_max_files: int | None = Field(None, gt=0, description="None means unlimited")
     full_dump_manifest_max_bytes: int = Field(32 * 1024**2, gt=0)
```

#### Recent Merged Pull Requests:
- **PR #9530** (2026-12-17): fix(superagent): stop setup warning about ignored settings and Feishu app gaps (@krsish)
- **PR #9526** (closed): feat(session): expose remember through REST and HTTP SDKs (@JerryOMG1)
- **PR #9522** (closed): feat(storage): 配套提供 File 到 SQLite 元数据迁移工具 (@hezhang-1216)
- **PR #9519** (2026-12-17): feat(resources): import parsed ZIP artifacts with parse_mode=none (#9… (@runyunzhou)
- **PR #9517** (2026-12-17): refactor(task): split store backends and clean legacy config (@MaojiaSheng)
- **PR #9516** (closed): feat(superagent): isolate default soul URI per instance and show OV identity in console (@yufeng201)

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

## X. ragfs): preserve NotFound during LocalFS removal

**RULE**:
When implementing operations in `crates/ragfs/src/plugins/localfs/mod.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in volcengine/OpenViking. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `b10795dc`: ragfs): preserve NotFound during LocalFS removal. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/ragfs/src/plugins/localfs/mod.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
        let map_remove_error = |error: io::Error| match error.kind() {
            ErrorKind::NotFound => Error::NotFound(path.to_string()),
            ErrorKind::NotADirectory => Error::NotADirectory(path.to_string()),
            ErrorKind::DirectoryNotEmpty => Error::DirectoryNotEmpty(path.to_string()),
            _ => Error::plugin(format!("failed to remove: {}", error)),
        };
        let file_type = fs::symlink_metadata(&local_path)
            .map_err(map_remove_error)?
            .file_type();
        let is_dir = file_type.is_dir();
        #[cfg(windows)]
        let is_dir = {
            use std::os::windows::fs::FileTypeExt;
            is_dir || file_type.is_symlink_dir()
        };
        // The entry can disappear after the metadata lookup. Keep the deletion's
        // original error so callers can distinguish a missing entry from bad paths.
        if is_dir {
            // POSIX permits EEXIST as well as ENOTEMPTY for a non-empty directory.
            fs::remove_dir(&local_path).map_err(|error| match error.kind() {
                ErrorKind::AlreadyExists => Error::DirectoryNotEmpty(path.to_string()),
                _ => map_remove_error(error),
   
```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
        // Check if exists
        if !local_path.exists() {
            return Err(Error::NotFound(path.to_string()));
        }

        // If directory, check if empty
        if local_path.is_dir() {
            let entries = fs::read_dir(&local_path)
                .map_err(|e| Error::plugin(format!("failed to read directory: {}", e)))?;

            if entries.count() > 0 {
                return Err(Error::plugin(format!("directory not empty: {}", path)));
            }

        // Remove file or empty directory
        fs::remove_file(&local_path)
            .or_else(|_| fs::remove_dir(&local_path))
            .map_err(|e| Error::plugin(format!("failed to remove: {}", e)))?;

        Ok(())
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `b10795dc` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
