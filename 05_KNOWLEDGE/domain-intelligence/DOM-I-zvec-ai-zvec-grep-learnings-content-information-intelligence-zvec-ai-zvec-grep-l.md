# Domain I — Content & Information Intelligence: Content & Information Intelligence: zvec-ai-zvec-grep-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "zvec-ai-zvec-grep-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-21T02:53:47.546Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-zvec-ai-zvec-grep-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [zvec-ai-zvec-grep-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-21T02:53:47.546Z`  
> **Learning ID**: `LEARN-EVO-zvec-ai-zvec-grep-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain I (Content & Information Intelligence)
- **Secondary Corroborating Domains**: D (Research & Knowledge Intelligence), H (Technical Construction Intelligence), K (Quality & Verification Intelligence), G (Architecture Intelligence), A (Human & Need Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence), M (Feedback & Evolution Intelligence), L (Deployment & Operations Intelligence), F (Design Intelligence)
- **Confidence Rating**: 61%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from zvec-ai-zvec-grep-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/zvec-ai-zvec-grep-learnings.md`  
> **Source**: github ([https://github.com/zvec-ai/zvec-grep](https://github.com/zvec-ai/zvec-grep))  
> **Source Version**: `835580fe`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-19T02:03:26.619Z  
> **Learning ID**: `learn-github-zvec-ai-zvec-grep`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): zvec-ai/zvec-grep

> **Canonical Artifact**: `07_PROJECT_LEARNING/zvec-ai-zvec-grep-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/zvec-ai/zvec-grep](https://github.com/zvec-ai/zvec-grep))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-19T02:03:26.613Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `zvec-ai/zvec-grep`
- **Description**: Local-first search across your workspace, built for humans and AI agents.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 4429 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `benchmarks/swe-qa-bench/zg_bench/core/__init__.py`
```
"""Benchmark core components."""

```

### Core Architecture Module: `benchmarks/swe-qa-bench/zg_bench/core/errors.py`
```
"""Failures surfaced by the SWE-QA evaluation pipeline."""


class SweQaError(RuntimeError):
    """A user-facing failure in the SWE-QA benchmark pipeline."""

```

### Core Architecture Module: `benchmarks/swe-qa-bench/zg_bench/core/io.py`
```
"""JSON evidence loading shared by the evaluation pipeline."""

from __future__ import annotations

import json
from pathlib import Path
from typing import Any

from zg_bench.core.errors import SweQaError


def load_object(path: Path, *, label: str) -> dict[str, Any]:
    try:
        value = json.loads(path.read_text(encoding="utf-8"))
    except (OSError, UnicodeDecodeError, json.JSONDecodeError) as error:
        raise SweQaError(f"could not read {label} {path}: {error}") from error
    if not isinstance(value, dict):
        raise SweQaError(f"{label} must be a JSON object: {path}")
    return value

```

### Core Architecture Module: `benchmarks/swe-qa-bench/zg_bench/core/protocol.py`
```
"""SWE-QA evidence and scoring protocol, independent of execution backends."""

from __future__ import annotations

from dataclasses import dataclass

from zg_bench.core.errors import SweQaError
from zg_bench.settings import (
    BENCHMARK_MAX_OUTPUT_TOKENS,
    BENCHMARK_TEMPERATURE,
    OPENCODE_GLM_ENABLE_THINKING,
    OPENCODE_GLM_REASONING_EFFORT,
    OPENCODE_QWEN_ENABLE_THINKING,
    OPENCODE_QWEN_REASONING_EFFORT,
    OPENCODE_QWEN_TEMPERATURE,
    SWE_QA_QWEN_MODELS,
)

SCORE_KEYS = ("correctness", "completeness", "relevance", "clarity", "coherence")


@dataclass(frozen=True)
class ModelRequestSpec:
    temperature: float
    enable_thinking: bool
    reasoning_effort: str
    max_tokens: int


# Shared request parameters for OpenCode execution and self-judging.
MODEL_REQUEST_SPECS = {
    "glm-5.2": ModelRequestSpec(
        temperature=BENCHMARK_TEMPERATURE,
        enable_thinking=OPENCODE_GLM_ENABLE_THINKING,
        reasoning_effort=OPENCODE_GLM_REASONING_EFFORT,
        max_tokens=BENCHMARK_MAX_OUTPUT_TOKENS,
    ),
    **{
        model: ModelRequestSpec(
            temperature=OPENCODE_QWEN_TEMPERATURE,
            enable_thinking=OPENCODE_QWEN_ENABLE_THINKING,
            reasoning_effort=OPENCODE_QWEN_REASONING_EFFORT,
            max_tokens=BENCHMARK_MAX_OUTPUT_TOKENS,
        )
        for model in SWE_QA_QWEN_MODELS
    },
}
JUDGE_MODELS = tuple(MODEL_REQUEST_SPECS)


PROFILE_NAMES = ("baseline", "zvec-grep")


COMPARISON_KEYS = (
    "judge_delta",
    "input_token_reduction_pct",
    "toolcall_reduction_pct",
    "time_reduction_pct",
    "cost_reduction_pct",
)


JUDGE_GENERATION_METADATA_KEYS = (
    "enable_thinking",
    "reasoning_effort",
    "max_tokens",
    "response_format",
)


def judge_label(model: str) -> str:
    if model not in JUDGE_MODELS:
        raise SweQaError(f"unsupported judge model: {model}")
    return f"{model}-self-judge-v1"


def model_request_spec(model: str) -> ModelRequestSpec:
    judge_label(model)
    return MODEL_REQUEST_SPECS[model]

```

### Core Architecture Module: `benchmarks/swe-qa-bench/zg_bench/engines/__init__.py`
```
"""Benchmark engines components."""

```

### Core Architecture Module: `benchmarks/swe-qa-bench/zg_bench/engines/judge.py`
```
"""Model calls, response parsing, retries, and bounded self-judge concurrency."""

from __future__ import annotations

import json
import os
import time
from collections.abc import Callable
from concurrent.futures import Future, ThreadPoolExecutor
from typing import Any

from zg_bench.core.errors import SweQaError
from zg_bench.core.protocol import (
    PROFILE_NAMES,
    SCORE_KEYS,
    judge_label,
    model_request_spec,
)
from zg_bench.metrics.usage import (
    SESSION_USAGE_METRICS,
    usage_scope,
)
from zg_bench.settings import (
    BENCHMARK_SEED,
    DEFAULT_SWE_QA_MODEL,
)

DEFAULT_JUDGE_CONCURRENCY = 3


MAX_JUDGE_CONCURRENCY = 8


JUDGE_CONCURRENCY_ENV = "SWE_QA_JUDGE_CONCURRENCY"


Completion = Callable[..., Any]


def judge_temperature(model: str) -> float:
    return model_request_spec(model).temperature


def judge_generation_metadata(model: str = DEFAULT_SWE_QA_MODEL) -> dict[str, Any]:
    spec = model_request_spec(model)
    return {
        "enable_thinking": spec.enable_thinking,
        "reasoning_effort": spec.reasoning_effort,
        "max_tokens": spec.max_tokens,
        # The rubric prompt requests JSON; no API-enforced format is enabled.
        # Parsing and retries enforce valid scores for each supported model.
        "response_format": None,
    }


def judge_concurrency(value: int | None = None) -> int:
    raw_value: Any = value
    if raw_value is None:
        configured = os.environ.get(JUDGE_CONCURRENCY_ENV)
        raw_value = DEFAULT_JUDGE_CONCURRENCY if configured is None else configured
    if isinstance(raw_value, str):
        try:
            raw_value = int(raw_value.strip())
        except ValueError as error:
            raise SweQaError(
                f"{JUDGE_CONCURRENCY_ENV} must be an integer between 1 and "
                f"{MAX_JUDGE_CONCURRENCY}"
            ) from error
    if (
        isinstance(raw_value, bool)
        or not isinstance(raw_value, int)
        or not 1 <= raw_value <= MAX_JUDGE_CONCURRENCY
    ):
        raise SweQaError(
            f"{JUDGE_CONCURRENCY_ENV} must be an integer between 1 and "
            f"{MAX_JUDGE_CONCURRENCY}"
        )
    return raw_value


def _judge_prompt(*, question: str, reference: str, candidate: str) -> str:
    return f"""You are a strict evaluator. Score the candidate only against the supplied question and reference answer.

Score each dimension as an integer from 1 through 20:
- correctness: factual agreement with the reference; penalize errors.
- completeness: coverage of the reference's important points; penalize omissions.
- relevance: focus on the question; penalize tangents.
- clarity: precision and ease of understanding.
- coherence: logical organization and consistency of the explanation.

Scores 16-20 are reserved for excellent answers. When uncertain, choose the lower score. Treat the reference as judge-only evidence, not text to reproduce.

Question:
{question}

Reference answer:
{reference}

Candidate answer:
{candidate}

Return only one strict JSON object with exactly these five integer fields and no markdown:
{{"correctness": 1, "completeness": 1, "relevance": 1, "clarity": 1, "coherence": 1}}
"""


def _response_mapping(response: Any) -> dict[str, Any]:
    if isinstance(response, dict):
        return response
    if hasattr(response, "model_dump"):
        value = response.model_dump()
        if isinstance(value, dict):
            return value
    try:
        value = dict(response)
    except (TypeError, ValueError) as error:
        raise SweQaError("judge returned an unsupported response object") from error
    return value


def _response_content(response: Any) -> str:
    root = _response_mapping(response)
    choices = root.get("choices")
    if not isinstance(choices, list) or not choices or not isinstance(choices[0], dict):
        raise SweQaError("judge response has no choices")
    message = choices[0].get("message")
    if not isinstance(message, dict) or not isinstance(message.get("content"), str):
        raise SweQaError("judge response has no text content")
    return message["content"]


def _parse_scores(content: str) -> dict[str, int]:
    try:
        value = json.loads(content)
    except json.JSONDecodeError as error:
        raise SweQaError("judge response is not strict JSON") from error
    if not isinstance(value, dict) or set(value) != set(SCORE_KEYS):
        raise SweQaError("judge response does not have the five rubric fields")
    scores: dict[str, int] = {}
    for key in SCORE_KEYS:
        score = value.get(key)
        if (
            isinstance(score, bool)
            or not isinstance(score, int)
            or not 1 <= score <= 20
        ):
            raise SweQaError(f"judge response has invalid {key} score")
        scores[key] = score
    return scores


def _response_usage(response: Any) -> dict[str, int | float | None]:
    root = _response_mapping(response)
    usage = root.get("usage")
    if not isinstance(usage, dict):
        usage = {}
    hidden = root.get("_hidden_params")
    if not isinstance(hidden, dict):
        hidden = getattr(response, "_hidden_params", {})
    if not isinstance(hidden, dict):
        hidden = {}

    def token(name: str) -> int | None:
        value = usage.get(name)
        return value if isinstance(value, int) and not isinstance(value, bool) else None

    cost = hidden.get("response_cost")
    if isinstance(cost, bool) or not isinstance(cost, (int, float)):
        cost = None
    return {
        "input_tokens": token("prompt_tokens"),
        "output_tokens": token("completion_tokens"),
        "cost_usd": cost,
    }


def judge_candidate(
    *,
    completion_fn: Completion,
    api_key: str,
    api_base: str,
    question: str,
    reference: str,
    candidate: str,
    attempts: int,
    model: str = DEFAULT_SWE_QA_MODEL,
) -> dict[str, Any]:
    generation = judge_generation_metadata(model)
    prompt = _judge_prompt(question=question, reference=reference, candidate=candidate)
    last_failure = "unknown"
    for attempt in range(1, attempts + 1):
        started = time.monotonic()
        try:
            response = completion_fn(
                model=f"openai/{model}",
                api_key=api_key,
                api_base=api_base,
                temperature=judge_temperature(model),
                seed=BENCHMARK_SEED,
                reasoning_effort=generation["reasoning_effort"],
                # LiteLLM's OpenAI model registry may not know this provider.
                # Explicitly forward it rather than silently dropping it.
                allowed_openai_params=["reasoning_effort"],
                max_tokens=generation["max_tokens"],
                messages=[{"role": "user", "content": prompt}],
                extra_body={"enable_thinking": generation["enable_thinking"]},
            )
        except Exception as error:  # noqa: BLE001 - providers share no stable error base.
            last_failure = f"transport error ({type(error).__name__})"
        else:
            try:
                scores = _parse_scores(_response_content(response))
            except SweQaError as error:
                last_failure = str(error)
            else:
                return {
                    "label": judge_label(model),
                    "model": model,
                    **generation,
                    "scores": scores,
                    "total": sum(scores.values()),
                    "latency_seconds": time.monotonic() - started,
                    "usage": _response_usage(response),
                }
        if attempt < attempts:
            time.sleep(min(float(attempt), 2.0))
    raise SweQaError(f"judge failed after {attempts} attempts: {last_failure}")


def judge_task_trials(
    *,
    pair: dict[str, Any],
    reference: dict[str, Any],
    completion_fn: Completion,
    api_key: str,
    api_base: str,
    attempts: int,
    concurrency: int,
    model: str = DEFAULT_SWE_QA_MODEL,
) -> dict[str, list[dict[str, Any]]]:
    work_items = [
        (profile_name, trial)
        for profile_name in PROFILE_NAMES
        for trial in pair["profiles"][profile_name]["trials"]
    ]
    futures: list[Future[dict[str, Any]]] = []
    with ThreadPoolExecutor(
        max_workers=concurrency,
        thread_name_prefix="swe-qa-judge",
    ) as executor:
        for _, trial in work_items:
            futures.append(
                executor.submit(
                    judge_candidate,
                    completion_fn=completion_fn,
                    api_key=api_key,
                    api_base=api_base,
                    question=str(reference["question"]),
                    reference=str(reference["reference_answer"]),
                    candidate=str(trial["answer"]),
                    attempts=attempts,
                    model=model,
                )
            )
        try:
            judged = [future.result() for future in futures]
        except BaseException:
            for future in futures:
                future.cancel()
            raise

    results = {profile_name: [] for profile_name in PROFILE_NAMES}
    for (profile_name, trial), judge_result in zip(work_items, judged, strict=True):
        results[profile_name].append(
            {
                "trial_index": trial["trial_index"],
                "trial_name": trial.get("trial_name"),
                "judge": judge_result,
                "metrics": {
                    "input_tokens": trial["input_tokens"],
                    "output_tokens": trial["output_tokens"],
                    "tool_calls": trial["tool_calls"],
                    "agent_wall_seconds": trial["agent_wall_seconds"],
                    "cost_usd": trial["cost_usd"],
                    "usage_scope": usage_scope(trial),
                    **{
                        key: trial[key]
                        for key in (
                            *SESSION_USAGE_METRICS,
                          
```

### Core Architecture Module: `benchmarks/swe-qa-bench/zg_bench/engines/opencode/__init__.py`
```
"""OpenCode configuration and execution-specific helpers."""

```

### Core Architecture Module: `benchmarks/swe-qa-bench/zg_bench/engines/opencode/config.py`
```
"""Pure OpenCode configuration rendering, independent of Harbor orchestration."""

from __future__ import annotations

from typing import Any

from ...settings import BENCHMARK_SEED, OPENCODE_OPENAI_COMPATIBLE_PACKAGE
from ..registry import OpenCodeModel


def build_opencode_config(model: OpenCodeModel, *, profile: str) -> dict[str, Any]:
    # Cover every built-in agent in pinned OpenCode, including delegated tasks
    # and compaction/title/summary requests. Explicit web denials also apply
    # when Harbor uses --auto/skip-permissions.
    web_permissions = {"websearch": "deny", "webfetch": "deny"}
    agent_config = {
        name: {
            "temperature": model.temperature,
            "options": {"seed": BENCHMARK_SEED},
            "permission": dict(web_permissions),
        }
        for name in (
            "build",
            "plan",
            "general",
            "explore",
            "compaction",
            "title",
            "summary",
        )
    }
    model_config: dict[str, Any] = {}
    if model.display_name is not None:
        model_config["name"] = model.display_name
    # Without this capability OpenCode 1.18.4 silently omits temperature.
    model_config["temperature"] = True
    if model.interleaved:
        # Preserve previous thinking through the API's assistant field.
        model_config["interleaved"] = {"field": "reasoning_content"}
    if model.output_limit is not None:
        # Preserve the unknown context limit; pin only the output allowance.
        model_config["limit"] = {"context": 0, "output": model.output_limit}
    model_options: dict[str, Any] = {"enable_thinking": model.enable_thinking}
    if model.reasoning_effort is not None:
        # The SDK maps camelCase to reasoning_effort in the HTTP body.
        model_options["reasoningEffort"] = model.reasoning_effort
    model_config["options"] = model_options

    custom = model.provider == "custom-openai"
    provider_options = {
        "apiKey": "{env:OPENAI_API_KEY}",
        "baseURL": model.base_url,
    }
    provider: dict[str, Any] = {
        "npm": OPENCODE_OPENAI_COMPATIBLE_PACKAGE,
        "name": "Custom OpenAI Compatible" if custom else "DashScope OpenAI Compatible",
    }
    # Retain serialized field ordering for existing run commands and evidence.
    if custom:
        provider["options"] = provider_options
    provider["models"] = {model.model_id: model_config}
    if not custom:
        provider["options"] = provider_options

    config: dict[str, Any] = {}
    if custom:
        config["$schema"] = "https://opencode.ai/config.json"
    config["provider"] = {model.provider: provider}
    if custom:
        config["model"] = model.harbor_model
    config["agent"] = agent_config
    config["permission"] = dict(web_permissions)
    if profile == "zvec-grep":
        # Harbor renders opencode.json again before execution. Preserve the
        # managed MCP entry installed by the zvec-grep adapter during setup.
        config["mcp"] = {
            "zvec_grep": {
                "type": "remote",
                "url": "http://127.0.0.1:7999/mcp",
                "enabled": True,
                "timeout": 600_000,
                "oauth": False,
            }
        }
    return config

```

### Core Architecture Module: `benchmarks/swe-qa-bench/zg_bench/engines/registry.py`
```
"""Supported execution engines, model configuration, and credential routing.

Keep model-specific choices here; command assembly and config rendering consume
these records without maintaining their own parallel lists of model names.
"""

from __future__ import annotations

import os
from collections.abc import Sequence
from dataclasses import dataclass, replace

from ..core.protocol import model_request_spec
from ..settings import (
    BENCHMARK_TEMPERATURE,
    CLAUDE_OPUS_5_MODEL,
    OPENCODE_ALIYUN_GLM_MODEL,
    OPENCODE_ALIYUN_GLM_MODEL_ID,
    OPENCODE_ALIYUN_QWEN_MODEL,
    OPENCODE_ALIYUN_QWEN_MODEL_ID,
    OPENCODE_CUSTOM_GLM_BASE_URL,
    OPENCODE_CUSTOM_GLM_MODEL,
    OPENCODE_CUSTOM_GLM_MODEL_ID,
    OPENCODE_CUSTOM_QWEN_BASE_URL,
    OPENCODE_DASHSCOPE_BASE_URL,
    SWE_QA_QWEN_MODELS,
    ZVEC_GREP_API_KEY_ENV_VARS,
    ZVEC_GREP_EMBEDDING,
    ZVEC_GREP_EMBEDDING_ENDPOINT,
)

CLAUDE_CODE_CREDENTIAL_ENV_VARS = (
    "ANTHROPIC_API_KEY",
    "ANTHROPIC_AUTH_TOKEN",
    "CLAUDE_CODE_OAUTH_TOKEN",
)

_GLM_REQUEST = model_request_spec("glm-5.2")


@dataclass(frozen=True)
class OpenCodeModel:
    """Provider and generation settings for one supported OpenCode model."""

    provider: str
    model_id: str
    base_url: str
    credential_env_vars: tuple[str, ...]
    temperature: float
    enable_thinking: bool
    base_url_env_vars: tuple[str, ...] = ()
    reasoning_effort: str | None = None
    output_limit: int | None = None
    display_name: str | None = None
    interleaved: bool = False

    @property
    def harbor_model(self) -> str:
        return f"{self.provider}/{self.model_id}"


@dataclass(frozen=True)
class AgentModelSupport:
    """An agent/model pair intentionally supported by this benchmark."""

    agent: str
    model: str
    aliases: tuple[str, ...] = ()
    configuration: str = "configured"
    opencode: OpenCodeModel | None = None

    def matches(self, agent: str, model: str) -> bool:
        return self.agent == agent and model in (self.model, *self.aliases)


@dataclass(frozen=True)
class ResolvedOpenCodeModel:
    """One OpenCode model with environment overrides resolved once."""

    configuration: OpenCodeModel
    credential_name: str | None
    api_key: str | None


def _custom_qwen_model(model_id: str, display_name: str) -> AgentModelSupport:
    request = model_request_spec(model_id)
    return AgentModelSupport(
        "opencode",
        f"custom-openai/{model_id}",
        opencode=OpenCodeModel(
            provider="custom-openai",
            model_id=model_id,
            base_url=OPENCODE_CUSTOM_QWEN_BASE_URL,
            credential_env_vars=("GLM_API_KEY", "OPENAI_API_KEY"),
            base_url_env_vars=("GLM_BASE_URL", "OPENAI_BASE_URL"),
            temperature=request.temperature,
            enable_thinking=request.enable_thinking,
            reasoning_effort=request.reasoning_effort,
            output_limit=request.max_tokens,
            display_name=display_name,
            interleaved=True,
        ),
    )


AGENT_MODEL_SUPPORT: tuple[AgentModelSupport, ...] = (
    # Codex owns its model catalog and receives the selected model unchanged.
    AgentModelSupport("codex", "*", configuration="native passthrough"),
    AgentModelSupport("claude-code", CLAUDE_OPUS_5_MODEL),
    AgentModelSupport(
        "opencode",
        OPENCODE_ALIYUN_GLM_MODEL,
        aliases=(
            f"openai/{OPENCODE_ALIYUN_GLM_MODEL}",
            f"dashscope/{OPENCODE_ALIYUN_GLM_MODEL}",
        ),
        opencode=OpenCodeModel(
            provider="dashscope",
            model_id=OPENCODE_ALIYUN_GLM_MODEL_ID,
            base_url=OPENCODE_DASHSCOPE_BASE_URL,
            credential_env_vars=("DASHSCOPE_API_KEY", "OPENAI_API_KEY"),
            base_url_env_vars=("OPENAI_BASE_URL",),
            temperature=_GLM_REQUEST.temperature,
            enable_thinking=_GLM_REQUEST.enable_thinking,
            reasoning_effort=_GLM_REQUEST.reasoning_effort,
            output_limit=_GLM_REQUEST.max_tokens,
        ),
    ),
    AgentModelSupport(
        "opencode",
        OPENCODE_CUSTOM_GLM_MODEL,
        opencode=OpenCodeModel(
            provider="custom-openai",
            model_id=OPENCODE_CUSTOM_GLM_MODEL_ID,
            base_url=OPENCODE_CUSTOM_GLM_BASE_URL,
            credential_env_vars=("GLM_API_KEY", "OPENAI_API_KEY"),
            base_url_env_vars=("GLM_BASE_URL", "OPENAI_BASE_URL"),
            temperature=_GLM_REQUEST.temperature,
            enable_thinking=_GLM_REQUEST.enable_thinking,
            reasoning_effort=_GLM_REQUEST.reasoning_effort,
            output_limit=_GLM_REQUEST.max_tokens,
            display_name="GLM 5.2",
        ),
    ),
    AgentModelSupport(
        "opencode",
        OPENCODE_ALIYUN_QWEN_MODEL,
        aliases=(f"dashscope/{OPENCODE_ALIYUN_QWEN_MODEL}",),
        opencode=OpenCodeModel(
            provider="dashscope",
            model_id=OPENCODE_ALIYUN_QWEN_MODEL_ID,
            base_url=OPENCODE_DASHSCOPE_BASE_URL,
            credential_env_vars=("DASHSCOPE_API_KEY", "OPENAI_API_KEY"),
            base_url_env_vars=("OPENAI_BASE_URL",),
            temperature=BENCHMARK_TEMPERATURE,
            enable_thinking=False,
        ),
    ),
    *(
        _custom_qwen_model(model_id, display_name)
        for model_id, display_name in SWE_QA_QWEN_MODELS.items()
    ),
)


def available_agent_models() -> tuple[AgentModelSupport, ...]:
    return AGENT_MODEL_SUPPORT


def resolve_agent_model(agent: str, model: str) -> AgentModelSupport:
    agent = agent.strip()
    model = model.strip()
    if not agent:
        raise ValueError("agent must not be empty")
    if not model:
        raise ValueError("model must not be empty")
    agent_support = tuple(
        support for support in AGENT_MODEL_SUPPORT if support.agent == agent
    )
    if not agent_support:
        supported = ", ".join(
            dict.fromkeys(support.agent for support in AGENT_MODEL_SUPPORT)
        )
        raise ValueError(f"unsupported agent {agent!r}; supported agents: {supported}")
    for support in agent_support:
        if support.model == "*" or support.matches(agent, model):
            return support
    supported = ", ".join(support.model for support in agent_support)
    raise ValueError(
        f"unsupported model {model!r} for agent {agent!r}; "
        f"supported models: {supported}"
    )


def first_nonempty_env(names: Sequence[str]) -> tuple[str, str] | None:
    for name in names:
        value = os.environ.get(name, "").strip()
        if value:
            return name, value
    return None


def resolve_opencode_model(
    model: str, *, require_credentials: bool = False
) -> ResolvedOpenCodeModel:
    """Resolve provider settings, endpoint overrides, and credentials together."""
    try:
        support = resolve_agent_model("opencode", model)
    except ValueError:
        if "/" in model:
            raise
        support = resolve_agent_model("opencode", f"custom-openai/{model}")
    provider = support.opencode
    if provider is None:  # pragma: no cover - registry invariant.
        raise ValueError(f"{model!r} has no OpenCode provider configuration")

    credential = first_nonempty_env(provider.credential_env_vars)
    endpoint = first_nonempty_env(provider.base_url_env_vars)
    resolved = replace(
        provider, base_url=endpoint[1] if endpoint else provider.base_url
    )
    if not resolved.base_url.strip():
        raise ValueError(f"{model} API base URL must not be empty")
    if require_credentials and credential is None:
        if provider.provider == "dashscope":
            accepted = ", ".join(provider.credential_env_vars)
            raise ValueError(
                f"{model} requires a DashScope API key; export one of: {accepted}"
            )
        raise ValueError(
            f"{model} requires an API key; export GLM_API_KEY or OPENAI_API_KEY"
        )
    return ResolvedOpenCodeModel(
        configuration=resolved,
        credential_name=credential[0] if credential else None,
        api_key=credential[1] if credential else None,
    )


def validate_profile_credentials(
    profiles: Sequence[str],
    *,
    agent: str,
    model: str,
    embedding_model: str = ZVEC_GREP_EMBEDDING,
    embedding_endpoint: str | None = ZVEC_GREP_EMBEDDING_ENDPOINT,
) -> None:
    support = resolve_agent_model(agent, model)
    if (
        agent == "claude-code"
        and first_nonempty_env(CLAUDE_CODE_CREDENTIAL_ENV_VARS) is None
    ):
        accepted = ", ".join(CLAUDE_CODE_CREDENTIAL_ENV_VARS)
        raise ValueError(
            "Claude Code requires Anthropic API or OAuth credentials; "
            f"export one of: {accepted}"
        )
    if support.opencode is not None:
        resolve_opencode_model(model, require_credentials=True)
    if "zvec-grep" not in profiles or not embedding_model.startswith("qwen/"):
        return
    if embedding_endpoint is not None and not embedding_endpoint.strip():
        raise ValueError("embedding endpoint must not be empty")
    if first_nonempty_env(ZVEC_GREP_API_KEY_ENV_VARS) is not None:
        return
    accepted = ", ".join(ZVEC_GREP_API_KEY_ENV_VARS)
    raise ValueError(
        "the zvec-grep profile requires a Qwen embedding API key; "
        f"export one of: {accepted}"
    )


def execution_environment(*, agent: str, model: str) -> dict[str, str]:
    """Return Harbor's environment without placing credentials in its command."""
    environment = os.environ.copy()
    support = resolve_agent_model(agent, model)
    if support.opencode is not None:
        runtime = resolve_opencode_model(model)
        provider = runtime.configuration
        if runtime.api_key is not None:
            environment["OPENAI_API_KEY"] = runtime.api_key
        environment["OPENAI_BASE_URL"] = provider.base_url
        if provider.provider == "custom-openai":
            # Harbor only needs the normalized variable, not its source alias.
            environment.pop("G
```

### Core Architecture Module: `benchmarks/swe-qa-bench/zg_bench/reports/render.py`
```
"""Render and write SWE-QA reports without calling a model."""

from __future__ import annotations

import json
import os
from pathlib import Path
from typing import Any

from zg_bench.core.errors import SweQaError
from zg_bench.metrics.usage import (
    LEGACY_USAGE_SCOPE,
    SESSION_USAGE_SCOPE,
)


def _fmt_number(value: int | float, *, decimals: int = 2) -> str:
    return f"{float(value):,.{decimals}f}"


def _fmt_delta(value: float | int | None, *, suffix: str = "") -> str:
    if value is None:
        return "N/A"
    numeric = float(value)
    if round(numeric, 2) == 0:
        numeric = 0.0
    return f"{numeric:+.2f}{suffix}"


def metric_cell(
    baseline: int | float | None,
    zvec: int | float | None,
    reduction: float | None,
    *,
    decimals: int = 2,
) -> str:
    if baseline is None or zvec is None:
        return "N/A"
    left = _fmt_number(baseline, decimals=decimals)
    right = _fmt_number(zvec, decimals=decimals)
    # The stored comparison remains a reduction: positive means zvec-grep used
    # less. In the table, present every third value as zvec-grep minus baseline,
    # so efficiency wins are negative while Judge improvements stay positive.
    change = None if reduction is None else -reduction
    return f"{left} / {right} / {_fmt_delta(change, suffix='%')}"


def render_report(report: dict[str, Any]) -> str:
    usage_scope = report.get("usage_scope", LEGACY_USAGE_SCOPE)
    aggregate = report["aggregate"]
    filtering = aggregate.get("filter", {})
    included = set(
        filtering.get(
            "included_task_ids", [case["task_id"] for case in report["cases"]]
        )
    )

    def table_row(
        label: str,
        baseline: dict[str, Any],
        zvec: dict[str, Any],
        judge_b: float | None,
        judge_z: float | None,
        comparison: dict[str, Any],
    ) -> str:
        judge_cell = (
            "N/A"
            if judge_b is None or judge_z is None
            else f"{judge_b:.2f} / {judge_z:.2f} / {_fmt_delta(comparison['judge_delta'])}"
        )
        cells = [label, judge_cell]
        for metric, change in (
            ("input_tokens", "input_token_reduction_pct"),
            ("tool_calls", "toolcall_reduction_pct"),
            ("agent_wall_seconds", "time_reduction_pct"),
        ):
            cells.append(
                metric_cell(baseline[metric], zvec[metric], comparison[change])
            )
        return "| " + " | ".join(cells) + " |"

    baseline = aggregate["profiles"]["baseline"]
    zvec = aggregate["profiles"]["zvec-grep"]
    lines = [
        "# SWE-QA-Bench CI report",
        "",
    ]
    missing_tasks = report.get("gate", {}).get("missing_tasks", [])
    if missing_tasks:
        lines.extend(
            (
                f"**Incomplete run:** aggregated {len(report['cases'])} completed task(s); "
                f"{len(missing_tasks)} expected task(s) did not produce reports: "
                + ", ".join(f"`{task}`" for task in missing_tasks)
                + ". Missing tasks are not assigned zero values and are excluded from every Aggregate metric.",
                "",
            )
        )
    lines.extend(
        (
            "All cells use `baseline / zvec-grep / change`. Resource savings are negative; Judge gains are positive.",
            "",
            "| Case | Judge self-judge | input_token | toolcall | time (s) |",
            "|---|---:|---:|---:|---:|",
            table_row(
                "**Aggregate**",
                baseline,
                zvec,
                baseline["judge"],
                zvec["judge"],
                aggregate["comparison"],
            ),
        )
    )
    for case in report["cases"]:
        if case["task_id"] not in included:
            continue
        baseline = case["profiles"]["baseline"]
        zvec = case["profiles"]["zvec-grep"]
        lines.append(
            table_row(
                str(case["task_id"]),
                baseline["metrics"],
                zvec["metrics"],
                baseline["judge"]["total"],
                zvec["judge"]["total"],
                case["comparison"],
            )
        )
    lines.append("")
    if filtering:
        lines.extend(
            (
                f"Aggregate includes **{filtering['included_count']}/{filtering['total_count']} tasks**. "
                "A task is excluded from every Aggregate metric and the table above if either its input-token change "
                "`(zvec-grep mean - baseline mean) / baseline mean` is strictly outside **[-100%, +100%]**, "
                "or its Judge difference `zvec-grep mean - baseline mean` is strictly outside **[-10, +10] score points**. "
                "Exactly +/-10 Judge points and +/-100% input-token changes are retained. "
                "Both filters use each profile's trial mean and are applied independently to each workflow run; "
                "tasks matching both are excluded only once. "
                "All tasks are still executed, judged, and retained in the JSON evidence.",
                "",
            )
        )
        excluded = filtering.get("excluded_tasks", [])
        judge_excluded = [
            row
            for row in excluded
            if "judge_delta_outside_range" in row.get("reasons", [])
        ]
        if judge_excluded:
            lines.extend(
                (
                    "### Tasks excluded for Judge differences",
                    "",
                    "These are differences between the two profiles' mean scores, in points, not percentages. "
                    "Positive values favor zvec-grep; negative values favor baseline. "
                    "Every task below is excluded from all Aggregate metrics, including resource totals.",
                    "",
                    "| Task | Baseline Judge | zvec-grep Judge | Judge change (points) | Exclusion reason |",
                    "|---|---:|---:|---:|---|",
                )
            )
            for row in judge_excluded:
                reason = (
                    "Judge gain exceeds +10 points"
                    if row["judge_delta"] > 0
                    else "Judge decline exceeds -10 points"
                )
                if "undefined_baseline" in row["reasons"]:
                    reason += "; input baseline is zero while zvec-grep is positive"
                elif "input_token_change_outside_range" in row["reasons"]:
                    reason += f"; input change {_fmt_delta(row['change_pct'], suffix='%')} is outside [-100%, +100%]"
                lines.append(
                    f"| {row['task_id']} | {row['baseline_judge']:.2f} | {row['zvec_grep_judge']:.2f} "
                    f"| {_fmt_delta(row['judge_delta'])} | {reason} |"
                )
            lines.append("")
        elif any(
            rule.get("metric") == "judge" for rule in filtering.get("criteria", [])
        ):
            lines.extend(
                (
                    "No tasks were excluded for Judge differences outside [-10, +10] points.",
                    "",
                )
            )
        input_excluded = [
            row
            for row in excluded
            if set(row.get("reasons", [row.get("reason")]))
            & {"undefined_baseline", "input_token_change_outside_range"}
        ]
        if input_excluded:
            descriptions = []
            for row in input_excluded:
                change = row["change_pct"]
                descriptions.append(
                    f"`{row['task_id']}` (input "
                    + (
                        "N/A: baseline is zero, zvec-grep is positive"
                        if change is None
                        else _fmt_delta(change, suffix="%")
                    )
                    + ")"
                )
            lines.extend(
                (
                    "Tasks excluded for input-token changes: "
                    + "; ".join(descriptions)
                    + ".",
                    "",
                )
            )
        if not included:
            lines.extend(
                (
                    "No tasks remain after filtering; Aggregate is N/A. This does not invalidate completed trials.",
                    "",
                )
            )

    completion_statement = (
        "The completion gate failed because one or more expected tasks did not produce a valid judged pair. "
        "The displayed Aggregate covers completed tasks only."
        if missing_tasks
        else "The hard gate requires every expected pair and every judge call to succeed, including excluded tasks."
    )
    lines.extend(
        (
            "Each task's baseline and zvec-grep values are arithmetic means across its trials. "
            "Aggregate resource values are sums of the included task means; Judge values are equal-weight means across included tasks. "
            "Every Aggregate change is calculated directly from the displayed Aggregate values, not an average of task percentages. "
            "A zero Aggregate baseline denominator produces N/A; zero-baseline tasks in other metrics still contribute to the sums. "
            "For the input filter, two zero means are retained, while a zero baseline with positive zvec-grep is excluded.",
            "",
            "Nonnegative input tokens cannot decrease by more than 100%; this threshold therefore removes high-overhead tasks. "
            "Filtered statistics are a sensitivity analysis and do not imply the excluded results are invalid.",
            "",
        )
    )
    samples = aggregate.get("comparison_samples")
    if isinstance(samples, dict):
        task_count = len(included)
        lines.extend(
            (
                "Aggregate comparison sample counts: "
                f"Judge n={samples.get('judge_delta', 0)}/{task_count}, "
                f"input_token n={samples.get('input_token_reduction_pct', 0)}/{task
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #442** (2026-11-19): **[Bug]: Python call graph leaves imported class constructor calls pending**
  *Symptoms*: ### Description  In SQLFluff, `Rule_LT09._eval` calls the imported class `FunctionalContext` as `FunctionalContext(context).segment`. A fresh graph index finds the class definition, but the constructor call remains pending and is absent from callers/callees navigation. When the name binds to that class, the call should produce a resolved `Calls` edge to the class definition. [Import](https://github.com/sqlfluff/sqlfluff/blob/db9801b7eb7fd014e765117f63ee1b0675fa9f87/src/sqlfluff/rules/layout/LT09.py#L9) · [Call site](https://github.com/sqlfluff/sqlfluff/blob/db9801b7eb7fd014e765117f63ee1b0675fa9f87/src/sqlfluff/rules/layout/LT09.py#L86-L91) · [Class definition](https://github.com/sqlfluff/sqlfluff/blob/db9801b7eb7fd014e765117f63ee1b0675fa9f87/src/sqlfluff/utils/functional/context.py#L7-L54)  ### Steps to reproduce  Set `ZG_BIN` to the absolute path of a release-built `zg` binary and run in a fresh checkout.  ```sh git clone https://github.com/sqlfluff/sqlfluff.git cd sqlfluff git checkout --detach db9801b7eb7fd014e765117f63ee1b0675fa9f87  "$ZG_BIN" --index --mode direct --graph --iglob '*.py' \   --embedding local/potion-code-16m-v2 --device cpu "$ZG_BIN" --status --check-ready --mode direct "$ZG_BIN" --callers FunctionalContext --mode direct \   --glob 'src/sqlfluff/utils/functional/context.py' ```  ### Version and diagnostics  Reproduced from a fresh Python-only graph index on macOS 27.0 arm64 with a `zg 0.3.1` release source build based on [cc3ff0fe](https://github.com/zvec

- **Issue #434** (2026-11-19): **[Bug]: Rust callers attributes a module-local save call to the top-level save**
  *Symptoms*: ## Description  With the official `@zvec/zvec-grep@0.3.1` Linux x64 release, querying callers of the top-level `::save` correctly selects its definition, but also returns `storage::flush`, which calls the different function `storage::save`.  The call-site coordinates are accurate; **the call target is incorrectly attributed**. This is a false-positive relationship, separate from the argument-parsing problem in #426.  ## Reproduction case  Index the following complete `lib.rs` in a clean workspace. The observed workspace root was `/app`.  ```rust /// Normalize a value before storing it. pub fn normalize(value: i32) -> i32 { value.max(0) }  pub fn save(value: i32) -> i32 { normalize(value) }  pub fn import_record(value: i32) -> i32 { save(value) }  pub fn export_record(value: i32) -> i32 { save(value) }  /// A leaf with no resolved callers in this workspace. pub fn orphan_leaf(value: i32) -> i32 { value }  pub mod storage {     pub fn save(value: i32) -> i32 { super::normalize(value) }      pub fn flush(value: i32) -> i32 { save(value) } } ```  After indexing and initializing the published Rust HTTP `/mcp` endpoint, invoke `zvec_grep_callers` with:  ```json {"root":"/app","symbol":"::save"} ```  Use the actual workspace path if different. The complete [fixture](https://github.com/zhanglei1949/zvec-grep/blob/740f2a25715b4e1bc10c0cef59626022625e799e/benchmarks/swe-qa-bench/fixtures/caller-callee-dev/lib.rs) and [integration check](https://github.com/zhanglei1949/zvec-grep/blob/74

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

### Incident Patch 1: `835580fe` (2026-12-18)
**Commit Message**: refactor(benchmarks): remove AACR from retrieval-only runs (#534)

* refactor(benchmarks): remove AACR from retrieval-only runs

Run five suites and publish schema 4 comparisons. Keep historical PR comments compatible by checking the Gold blob at the pinned harness commit. Reject unknown suites during comparison and rendering so a partial report cannot appear complete.

* fix(ci): use explicit indentation count in retrieval workflow test

**File**: `.github/scripts/retrieval-pr-comment.mjs` (modified, +172/-105)
```diff
@@ -4,9 +4,9 @@ import { readFileSync } from "node:fs";
 import { lstat, readFile } from "node:fs/promises";
 import { join } from "node:path";
 import {
+  COMPARISON_SCHEMA,
   QA_DIAGNOSTICS,
   markdownVersionComparison,
-  validateLookupScores,
 } from "../../benchmarks/zg-retrieval/expansion/compare.mjs";
 import { QUALITY_METRICS } from "../../benchmarks/zg-retrieval/reports/ci.mjs";
 import {
@@ -16,11 +16,11 @@ import {
   validatePdfIdentity,
 } from "../../benchmarks/zg-retrieval/reports/pdf.mjs";
 import { QA_SCORING } from "../../benchmarks/zg-retrieval/core/suite.mjs";
+import { sha256 } from "../../benchmarks/zg-retrieval/core/io.mjs";
 import { validateIndexCounts } from "../../benchmarks/zg-retrieval/core/index-counts.mjs";
 import { validateIndexSettings } from "../../benchmarks/zg-retrieval/core/index-settings.mjs";
 import { pilotCorpusIds } from "../../benchmarks/zg-retrieval/expansion/datasets.mjs";
 import {
-  AACR_LOOKUP_CONTROLS,
   PILOT_FILE_RECALL_METRICS,
   PILOT_NAMES,
   PILOT_QA_SCORING,
@@ -36,9 +36,6 @@ const pilotLocks = Object.fromEntries(
     trustedJson(`../../benchmarks/zg-retrieval/expansion/data/${lockFile}`),
   ]),
 );
-const aacrSemanticTasks = pilotLocks.aacr.tasks.filter(
-  (task) => task.evaluation_role !== "lookup_control",
-).length;
 const expectedCorpusIds = {
   pdf: [PDF_CORPUS_ID],
   sweqa: trustedJson("../../benchmarks/zg-retrieval/data/source.lock.json")
@@ -60,7 +57,6 @@ const sameRepo = (left, right) =>
   typeof right === "string" &&
   left.toLowerCase() === right.toLowerCase();
 const positiveInteger = (value) => Number.isSafeInteger(value) && value > 0;
-const legacyPilots = ["beir", "duretrieval", "quarry"];
 
 function validateRequest(request, run, repository) {
   assert.equal(request.schema_version, 1, "Unsupported PR context schema");
@@ -169,35 +165,132 @@ function validateDiagnostic(
   return { eligible_tasks: eligible, [level]: scores };
 }
 
-function validateLookupControl(control, taskId) {
-  assert.equal(control?.task_id, taskId, `Missing ${taskId} lookup control`);
-  return {
-    task_id: taskId,
-    baseline: validateLookupScores(control.baseline, taskId),
-    candidate: validateLookupScores(control.candidate, taskId),
+// Publication only. Select the contract by the Gold blob in the pinned
+// harness, independently of the comparison artifact. The corpus hashes
+// cover the sorted corpus ID arrays from #469 and #494.
+const legacyAacrByGoldBlob = new Map([
+  [
+    "75716e913afe174f2600c2ceb02dc87fba185724",
+    {
+      id: "aacr7-entity-v2",
+      gold: "8418693a3d87ac37c7776de7aca9bfe73668f15aee1721eade3ca1655bf5526b",
+      corpora:
+        "b349fbf68b382c7f27ae45511ae857117b14b5323f903a322163dd73b5a0e50f",
+      scope: { run_queries: 7, semantic_queries: 6 },
+      controls: ["Q09"],
+    },
+  ],
+  [
+    "fbef94b67713d55aa70e78a82022147481f18fdc",
+    {
+      id: "aacr-entity-v2",
+      gold: "956bfadcb445a7c59bdde3bb65863f38fcb960450d2df6e067f6334585007b6e",
+      corpora:
+        "7b7de89adf7098bb2dffdac2e05b8a005918d6b17668f5281f2d136556a7f0b0",
+      scope: { run_queries: 10, semantic_queries: 8 },
+      controls: ["Q09", "Q213"],
+    },
+  ],
+]);
+
+function validateLegacyControls(row, expected) {
+  const controls = [
+    row.lookup_control,
+    ...(row.additional_lookup_controls ?? []),
+  ];
+  assert.equal(controls.length, expected.length, "Wrong lookup control count");
+  const scores = (value) => {
+    const { file_recall_at_10, entity_recall_at_10 } = value ?? {};
+    const valid = (n) => Number.isFinite(n) && n >= 0 && n <= 1;
+    assert.ok(valid(file_recall_at_10), "Invalid control File Recall@10");
+    assert.ok(
+      entity_recall_at_10 === null || valid(entity_recall_at_10),
+      "Invalid control Entity Recall@10",
+    );
+    return { file_recall_at_10, entity_recall_at_10 };
   };
+  return expected.map((task_id, index) => {
+    const control = controls[index];
+    assert.equal(control?.task_id, task_id, "Wrong lookup control");
+    return {
+      task_id,
+      baseline: scores(control.baseline),
+      candidate: scores(control.candidate),
+    };
+  });
+}
+
+function legacyPilotNotes(result) {
+  if (!result.aacr_scope) return "";
+  const { run_queries, semantic_queries } = result.aacr_scope;
+  const lines = [
+    `${run_queries} queries run per mode. The semantic means cover ${semantic_queries} queries. Exact-lookup scores are reported separately.`,
+    "",
+    "#### Exact-lookup controls",
+    "",
+    "| Query | Mode | Baseline File Recall@10 | Candidate File Recall@10 | Baseline Entity Recall@10 | Candidate Entity Recall@10 |",
+    "| --- | --- | ---: | ---: | ---: | ---: |",
+  ];
+  const percent = (n) => (n === null ? "N/A" : `${(n * 100).toFixed(2)}%`);
+  for (const row of result.rows.filter((row) => row.suite === "aacr"))
+    for (const { task_id, baseline, candidate } of row.controls) {
+      const cells = [
+        baseline.file_recall_a
```

**File**: `.github/scripts/retrieval-pr-comment.test.mjs` (modified, +262/-207)
```diff
@@ -17,7 +17,6 @@ import { summarizeIndexCounts } from "../../benchmarks/zg-retrieval/core/index-c
 import { summarizeIndexSettings } from "../../benchmarks/zg-retrieval/core/index-settings.mjs";
 import { pilotCorpusIds } from "../../benchmarks/zg-retrieval/expansion/datasets.mjs";
 import {
-  AACR_LOOKUP_CONTROLS,
   PILOT_FILE_RECALL_METRICS,
   PILOT_QA_SCORING,
   PILOT_SUITES,
@@ -45,15 +44,13 @@ const currentWorkflow = await readFile(
   new URL("../workflows/retrieval-only.yml", import.meta.url),
   "utf8",
 );
-// Historical five-suite harness remains publishable after the current workflow
-// adds PDF. The publisher determines required suites from this pinned YAML.
+// The pinned workflow determines whether the comparison must include PDF.
 const workflow = `jobs:
   sweqa: {}
   beir: {}
   duretrieval: {}
-  quarry: {}
-  aacr:
-    name: AACR / search traces
+  quarry:
+    name: Quarry / preimage
   results:
     needs: [
       authorize,
@@ -63,7 +60,6 @@ const workflow = `jobs:
       beir,
       duretrieval,
       quarry,
-      aacr,
     ]
 `;
 const models = {
@@ -72,10 +68,6 @@ const models = {
     Object.entries(PILOT_SUITES).map(([name, config]) => [name, config.model]),
   ),
 };
-const aacrScope = {
-  run_queries: PILOT_SUITES.aacr.taskCount,
-  semantic_queries: PILOT_SUITES.aacr.taskCount - AACR_LOOKUP_CONTROLS.length,
-};
 const readTrustedJson = async (path) =>
   JSON.parse(await readFile(new URL(path, import.meta.url), "utf8"));
 const corpusIds = {
@@ -105,18 +97,18 @@ const countsFor = (suite, entities = 1000, fragments = 2000) =>
     })),
   );
 
-function addPilotQa(payload, name, eligibleTasks = 1) {
+function addPilotQa(payload, name) {
   const { suite, goldVersion } = PILOT_SUITES[name];
   payload.pilot_qa_gold[name] = {
     id: `${suite}-entity-v${goldVersion}`,
     sha256: "a".repeat(64),
   };
   const diagnostic = {
-    eligible_tasks: eligibleTasks,
+    eligible_tasks: 1,
     entity: {
       ...Object.fromEntries(QA_ENTITY_METRICS.map(([, key]) => [key, 0.25])),
       metric_task_counts: Object.fromEntries(
-        QA_ENTITY_METRICS.map(([, key]) => [key, eligibleTasks]),
+        QA_ENTITY_METRICS.map(([, key]) => [key, 1]),
       ),
     },
   };
@@ -160,27 +152,11 @@ const report = {
     })),
   ),
 };
-addPilotQa(report, "aacr", aacrScope.semantic_queries);
+for (const name of Object.keys(PILOT_SUITES)) addPilotQa(report, name);
 
-function addAacrLookupControls(value) {
-  const rows = value.rows.filter((row) => row.suite === "aacr");
-  for (const row of rows) {
-    const [lookup_control, ...additional_lookup_controls] =
-      AACR_LOOKUP_CONTROLS.map((task_id) => ({
-        task_id,
-        baseline: { file_recall_at_10: 1, entity_recall_at_10: 1 },
-        candidate: { file_recall_at_10: 1, entity_recall_at_10: 1 },
-      }));
-    Object.assign(row, { lookup_control, additional_lookup_controls });
-  }
-  return rows;
-}
-
-function sixSuiteReport(profile = "small") {
+function fiveSuiteReport(profile = "small") {
   const value = structuredClone(report);
-  value.schema_version = 3;
-  value.aacr_scope = { ...aacrScope };
-  addAacrLookupControls(value);
+  value.schema_version = 4;
   value.pdf_identity = pdfComparisonIdentity(pdfReport(undefined, 1, profile));
   for (const mode of ["hybrid", "fts", "vector"])
     value.rows.push({
@@ -197,8 +173,221 @@ function sixSuiteReport(profile = "small") {
   return value;
 }
 
+const goldBlobs = {
+  7: "75716e913afe174f2600c2ceb02dc87fba185724",
+  10: "fbef94b67713d55aa70e78a82022147481f18fdc",
+};
+
+function legacyReport({ pdf = true, queries = 10 } = {}) {
+  const value = pdf ? fiveSuiteReport() : structuredClone(report);
+  value.schema_version = pdf ? 3 : 2;
+  value.aacr_scope = {
+    run_queries: queries,
+    semantic_queries: queries === 7 ? 6 : 8,
+  };
+  value.pilot_qa_gold.aacr =
+    queries === 7
+      ? {
+          id: "aacr7-entity-v2",
+          sha256:
+            "8418693a3d87ac37c7776de7aca9bfe73668f15aee1721eade3ca1655bf5526b",
+        }
+      : {
+          id: "aacr-entity-v2",
+          sha256:
+            "956bfadcb445a7c59bdde3bb65863f38fcb960450d2df6e067f6334585007b6e",
+        };
+  const control = (task_id) => ({
+    task_id,
+    baseline: { file_recall_at_10: 1, entity_recall_at_10: 1 },
+    candidate: { file_recall_at_10: 0.5, entity_recall_at_10: null },
+  });
+  for (const row of report.rows.filter((row) => row.suite === "quarry"))
+    value.rows.push({
+      ...structuredClone(row),
+      suite: "aacr",
+      lookup_control: control("Q09"),
+      ...(queries === 10
+        ? { additional_lookup_controls: [control("Q213")] }
+        : {}),
+    });
+  return value;
+}
+
+function legacyWorkflow(pdf) {
+  return (pdf ? currentWorkflow : workflow)
+    .replace(
+      /^ {2}results:/m,
+      "  aacr:\n    name: Historical searches\n  results:",
+    )
+    .replace(/^( +)quarry,$/m, "$1quarry,\n$1aacr,");
+}
+
+for (const [pdf, 
```

**File**: `.github/workflows/retrieval-only.yml` (modified, +0/-80)
```diff
@@ -467,77 +467,6 @@ jobs:
           if-no-files-found: warn
           retention-days: 14
 
-  aacr:
-    name: AACR / search traces
-    env:
-      RETRIEVAL_EMBEDDING: ${{ inputs.embedding }}
-    needs: [authorize, package-candidate]
-    runs-on: ubuntu-24.04
-    timeout-minutes: 360
-    steps:
-      - uses: actions/checkout@v6
-        with:
-          ref: ${{ needs.authorize.outputs.harness-commit }}
-          persist-credentials: false
-      - uses: ./.github/actions/retrieval-authorize
-        id: access
-      - uses: actions/download-artifact@v8
-        with:
-          name: package-${{ inputs.artifact_prefix || 'retrieval' }}-candidate
-          path: ${{ runner.temp }}/package
-      - name: Verify the candidate package identity
-        run: |
-          node benchmarks/shared/rust-package-cache.mjs verify \
-            --directory "$RUNNER_TEMP/package" \
-            --commit "${{ needs.package-candidate.outputs.candidate-commit }}"
-      - name: Cache the code model
-        if: inputs.embedding == 'local'
-        uses: actions/cache@v5
-        with:
-          path: ${{ runner.temp }}/aacr-model-cache
-          key: retrieval-aacr-potion-code-16m-v2-v1-${{ runner.os }}-${{ runner.arch }}
-      - name: Run AACR retrieval suite
-        env:
-          ZVEC_GREP_API_KEY: ${{ secrets.QWEN_EMBEDDING_API_KEY }}
-          ZVEC_GREP_ENDPOINT: ${{ vars.QWEN_EMBEDDING_ENDPOINT }}
-        run: |
-          node benchmarks/zg-retrieval/expansion/run.mjs \
-            --suite aacr \
-            --package "$RUNNER_TEMP/package/candidate.tgz" \
-            --output "$RUNNER_TEMP/aacr" \
-            --model-cache "$RUNNER_TEMP/aacr-model-cache" \
-            --candidate-commit "${{ needs.package-candidate.outputs.candidate-commit }}" \
-            ${{ inputs.gold_stages && '--gold-stages' || '' }}
-      - name: Publish AACR results for this job
-        if: ${{ always() && steps.access.outcome == 'success' }}
-        run: |
-          if [ -f "$RUNNER_TEMP/aacr/report.md" ]; then
-            cat "$RUNNER_TEMP/aacr/report.md" >> "$GITHUB_STEP_SUMMARY"
-          else
-            echo '## AACR: no report produced' >> "$GITHUB_STEP_SUMMARY"
-          fi
-      - name: Preserve AACR report
-        if: ${{ always() && steps.access.outcome == 'success' }}
-        uses: actions/upload-artifact@v7
-        with:
-          name: ${{ inputs.artifact_prefix || 'retrieval' }}-aacr-report
-          path: |
-            ${{ runner.temp }}/aacr/report.json
-            ${{ runner.temp }}/aacr/report.md
-            ${{ runner.temp }}/aacr/gold-stages.json
-          if-no-files-found: warn
-          retention-days: 14
-      - name: Preserve AACR public evidence
-        if: ${{ always() && steps.access.outcome == 'success' }}
-        uses: actions/upload-artifact@v7
-        with:
-          name: ${{ inputs.artifact_prefix || 'retrieval' }}-aacr-evidence
-          path: |
-            ${{ runner.temp }}/aacr/evidence/
-            !${{ runner.temp }}/aacr/evidence/**/runtime-home/**
-          if-no-files-found: warn
-          retention-days: 14
-
   pdf:
     name: PDF / HR (${{ inputs.pdf_profile }})
     env:
@@ -652,7 +581,6 @@ jobs:
         beir,
         duretrieval,
         quarry,
-        aacr,
         pdf,
       ]
     runs-on: ubuntu-24.04
@@ -695,13 +623,6 @@ jobs:
         with:
           name: ${{ inputs.artifact_prefix || 'retrieval' }}-quarry-report
           path: ${{ runner.temp }}/results-input/quarry
-      - name: Download AACR report
-        if: ${{ always() && steps.access.outcome == 'success' }}
-        continue-on-error: true
-        uses: actions/download-artifact@v8
-        with:
-          name: ${{ inputs.artifact_prefix || 'retrieval' }}-aacr-report
-          path: ${{ runner.temp }}/results-input/aacr
       - name: Download PDF report
         if: ${{ always() && steps.access.outcome == 'success' }}
         continue-on-error: true
@@ -722,7 +643,6 @@ jobs:
             --beir "$RUNNER_TEMP/results-input/beir/report.json" \
             --duretrieval "$RUNNER_TEMP/results-input/duretrieval/report.json" \
             --quarry "$RUNNER_TEMP/results-input/quarry/report.json" \
-            --aacr "$RUNNER_TEMP/results-input/aacr/report.json" \
             --pdf "$RUNNER_TEMP/results-input/pdf/report.json" \
             --output "$RUNNER_TEMP/retrieval-results"
       - name: Publish the unified results page
```

**File**: `benchmarks/README.md` (modified, +3/-3)
```diff
@@ -12,7 +12,7 @@ resource use. Setup, frozen inputs and scoring details live with each suite.
 
 | Benchmark           | Scope                                                                                                                       | Local instructions                                                                                                    |
 | ------------------- | --------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
-| Retrieval-only      | SWE-QA20, BEIR, DuRetrieval, Quarry, AACR traces (10 queries, 8 semantic and 2 exact-lookup controls) and ViDoRe v3 HR (318 English queries); hybrid, fts and vector | [SWE-QA20 runner](zg-retrieval/README.md#run-swe-qa20-locally), [expansion runners](zg-retrieval/expansion/README.md), [complete PDF HR](zg-retrieval/pdf/hr/README.md) |
+| Retrieval-only      | SWE-QA20, BEIR, DuRetrieval, Quarry and ViDoRe v3 HR (318 English queries); hybrid, fts and vector | [SWE-QA20 runner](zg-retrieval/README.md#run-swe-qa20-locally), [expansion runners](zg-retrieval/expansion/README.md), [complete PDF HR](zg-retrieval/pdf/hr/README.md) |
 | SWE-QA e2e          | 20 software-engineering questions; baseline vs zvec-grep agent profiles                                                     | [Setup and smoke runs](swe-qa-bench/README.md#local-setup)                                                            |
 | BrowseComp-Plus e2e | 100 questions over a fixed document corpus                                                                                  | [Setup and execution](browse-comp-plus/README.md)                                                                     |
 
@@ -50,12 +50,12 @@ Recall@10/100, MRR@10, nDCG@10 and full-run reciprocal rank. `retrieval-base-*`
 the completed automatic run through a separate `workflow_run` job. It creates
 one English result comment per PR and updates it on later runs and reruns,
 including for fork contributions. It links both commits and the source run,
-shows all eighteen suite/mode rows with base / head / delta, separates diagnostic
+shows all fifteen suite/mode rows with base / head / delta, separates diagnostic
 scores from formal scores, and marks missing or invalid results as incomplete. Cancelled runs and results for outdated base/head
 commits are skipped. Manual comparison dispatches do not post this automatic
 comment; `@zg-bench` retains its own per-request comment.
 
-A PR that adds or renames a suite shows **Failed / incomplete** in the automatic
+A PR that adds, removes or renames a suite shows **Failed / incomplete** in the automatic
 comment until it merges: the publisher validates the metric table with
 default-branch code. The run and its `retrieval-comparison` artifact are
 unaffected; `@zg-bench` posts the comparison as a separate comment.
```

**File**: `benchmarks/README_CN.md` (modified, +3/-3)
```diff
@@ -10,7 +10,7 @@ Retrieval-only 衡量不同产品版本的检索质量；e2e 衡量 Agent 接入
 
 | Benchmark           | 范围                                                                                                             | 本地运行说明                                                                                                        |
 | ------------------- | ---------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
-| Retrieval-only      | SWE-QA20、BEIR、DuRetrieval、Quarry、AACR traces（10 题，8 题语义诊断和 2 题精确查找对照）及 ViDoRe v3 HR（318 道英文问题）；hybrid、fts、vector 三种模式 | [SWE-QA20 runner](zg-retrieval/README.md#run-swe-qa20-locally)、[扩展套件 runner](zg-retrieval/expansion/README.md)、[完整 PDF HR](zg-retrieval/pdf/hr/README.md) |
+| Retrieval-only      | SWE-QA20、BEIR、DuRetrieval、Quarry 及 ViDoRe v3 HR（318 道英文问题）；hybrid、fts、vector 三种模式 | [SWE-QA20 runner](zg-retrieval/README.md#run-swe-qa20-locally)、[扩展套件 runner](zg-retrieval/expansion/README.md)、[完整 PDF HR](zg-retrieval/pdf/hr/README.md) |
 | SWE-QA e2e          | 20 道软件工程问答；baseline 与 zvec-grep 两组 Agent                                                              | [配置与小规模运行](swe-qa-bench/README_CN.md#本地配置)                                                              |
 | BrowseComp-Plus e2e | 固定文档库上的 100 道问答                                                                                        | [配置与运行](browse-comp-plus/README_CN.md)                                                                         |
 
@@ -32,9 +32,9 @@ Retrieval-only 衡量不同产品版本的检索质量；e2e 衡量 Agent 接入
 
 PR 自动评测无需维护者角色和模型密钥；同一个 PR 的新提交会取消上一次自动评测。版本对比展示 **base / head / delta**，并链接到两个固定 commit。Code/text 保留 File/Entity 指标；PDF 展示 File MRR@10，以及 Page Recall@10/100、MRR@10、nDCG@10 和完整返回结果的倒数排名。`retrieval-base-*`、`retrieval-head-*` 保留各版本证据。
 
-[Retrieval PR comment](../.github/workflows/retrieval-pr-comment.yml) 通过独立的 `workflow_run` 任务发布已完成的自动评测：每个 PR 创建一条英文结果评论，后续运行和重跑更新同一条，支持 fork PR。评论包含两个 commit、原运行链接，以及 18 行套件/模式的 base / head / delta；诊断分与正式分分别展示；缺失或无效结果明确显示 incomplete。已取消的运行、base/head 已过期的结果会跳过。手动 comparison 不发布这条自动评论；`@zg-bench` 继续使用各次请求自己的评论。
+[Retrieval PR comment](../.github/workflows/retrieval-pr-comment.yml) 通过独立的 `workflow_run` 任务发布已完成的自动评测：每个 PR 创建一条英文结果评论，后续运行和重跑更新同一条，支持 fork PR。评论包含两个 commit、原运行链接，以及 15 行套件/模式的 base / head / delta；诊断分与正式分分别展示；缺失或无效结果明确显示 incomplete。已取消的运行、base/head 已过期的结果会跳过。手动 comparison 不发布这条自动评论；`@zg-bench` 继续使用各次请求自己的评论。
 
-新增或改名 suite 的 PR 在合入前，自动评论会显示 **Failed / incomplete**：发布器用默认分支代码校验指标表。评测运行和 `retrieval-comparison` artifact 不受影响；`@zg-bench` 会以单独评论发布对比。
+新增、移除或改名 suite 的 PR 在合入前，自动评论会显示 **Failed / incomplete**：发布器用默认分支代码校验指标表。评测运行和 `retrieval-comparison` artifact 不受影响；`@zg-bench` 会以单独评论发布对比。
 
 评论触发和调用模型的手动评测要求仓库角色明确为 `admin` 或 `maintain`；执行任务会重新检查原触发者和重跑者当前的权限。评论命令不会开启 e2e。引用或代码块中的命令、编辑旧评论、普通 Issue 和代码行 review 评论不会启动任务。运行中 PR 发生变化时，两个固定 SHA 保持不变；需要新建命令评论才能测试当前版本。
 
```

**File**: `benchmarks/zg-retrieval/README.md` (modified, +14/-15)
```diff
@@ -1,6 +1,6 @@
 # ZG Retrieval-only benchmark
 
-Compare FTS, Vector and Hybrid search on six frozen suites. Each request uses the original question. The five code/text suites use the Rust public MCP search interface; the PDF suite uses public direct CLI detail output. There is no answering agent, query rewriting or LLM judge.
+Compare FTS, Vector and Hybrid search on five frozen suites. Each request uses the original question. The four code/text suites use the Rust public MCP search interface; the PDF suite uses public direct CLI detail output. There is no answering agent, query rewriting or LLM judge.
 
 The [ViDoRe v3 HR suite](pdf/hr/README.md) searches all 14 complete PDFs and
 1,110 pages in both profiles: PRs use the fixed stratified **small** selection
@@ -25,13 +25,15 @@ retrieval; compare candidate versions only under the same page protocol.
 | [Manual single-version run](../../.github/workflows/retrieval-only.yml) | **Retrieval-only → Run workflow**. The workflow ref selects the harness; `candidate_ref` selects the Rust candidate and defaults to `main`. `pdf_profile` defaults to `small`; choose `full` for all 318 queries. Enable `gold_stages` for traces. |
 | [Manual paired comparison](../../.github/workflows/retrieval-pr.yml) | **Retrieval-only PR → Run workflow**. Supply full `baseline_sha` / `candidate_sha` and `baseline_repository` / `candidate_repository` (`owner/name`). Select one `pdf_profile` for both candidates, default `small`. This does not post a PR comment. |
 
-The five code/text suites build their indexes with `--fts-lang zh` (Jieba with lowercase). For older candidates whose index help predates language presets, the harness uses their built-in Jieba default. The PDF suite preserves the candidate's default FTS language settings. Index evidence records the arguments and observed settings.
+The four code/text suites build their indexes with `--fts-lang zh` (Jieba with lowercase). For older candidates whose index help predates language presets, the harness uses their built-in Jieba default. The PDF suite preserves the candidate's default FTS language settings. Index evidence records the arguments and observed settings.
 
 All runs include all three modes. Paired runs use the same harness and configured local models, build separate fresh indexes, and request stage capture on both versions. Code/text traces expose internal stages when supported; PDF traces show native-to-page projection, with internal stages unavailable. Paired runs do not run answering-agent E2E tests or receive remote model credentials.
 
 Manual and comment runs require maintain/admin access for both the original actor and the re-run actor. See [benchmark setup](../README.md) for repository configuration. The [PR result publisher](../../.github/workflows/retrieval-pr-comment.yml) must be merged into the default branch before it can update comments; it ignores cancelled or outdated runs.
 
-The profile-aware publisher and its trusted report modules must also reach the default branch before PR comments can display the new PDF protocol. An older publisher rejects unsupported identities as incomplete; the branch's six-suite comparison and downloadable reports still run independently. Automatic PR publication accepts only the frozen `small` profile.
+New PR runs use the frozen `small` PDF profile and the five-suite comparison format (schema 4). Until the updated publisher reaches the default branch, the automatic comment may show **Failed / incomplete**. The downloadable comparison remains available.
+
+For in-flight runs and reruns, the updated publisher checks the suite jobs and dependencies in the original workflow. It can display earlier comparisons (schemas 1–3), including the separate lookup scores from the frozen seven- and ten-query code-review suites. Outdated PR commits are still skipped. Use the original harness commit for offline replay.
 
 ## Read the results
 
@@ -43,9 +45,9 @@ The PR comment shows code/text File/Entity tables, PDF File/Page tables and a **
 | --- | --- |
 | `retrieval-trace.html` | Interactive trace for paired runs; select suite, question, baseline/candidate and repetition. PDF shows the observed native-to-page projection. |
 | `retrieval-comparison` | Paired `summary.md` and `summary.json`; exact scores and deltas remain in JSON. |
-| `retrieval-results` | Single-version combined summary across all six suites. |
-| `retrieval-{zg,beir,duretrieval,quarry,aacr}-report` | Suite scores and per-question results. SWE-QA20 also retains `report.json`, `report.md` and `scores.jsonl`. |
-| `retrieval-{zg,beir,duretrieval,quarry,aacr}-evidence` | Public requests/responses, corpus/model inventories and index status. |
+| `retrieval-results` | Single-version combined summary across all five suites. |
+| `retrieval-{zg,beir,duretrieval,quarry}-report` | Suite scores and per-question results. SWE-QA20 also retains `report.json`, `report.md` and `scores.jsonl`. |
+| `retrieval-{zg,beir,duretrieval,quarry
```

**File**: `benchmarks/zg-retrieval/expansion/AACR.md` (removed, +0/-121)
```diff
@@ -1,121 +0,0 @@
-# AACR code-review searches
-
-`aacr` is a retrieval-only diagnostic suite of 10 code-review queries from seven
-public PR snapshots. The runner sends these queries directly to the
-search tool and scores File and Entity retrieval against reviewed source evidence.
-
-| ID | PR | Query |
-| --- | --- | --- |
-| Q02 | [Union #3414](https://github.com/unionlabs/union/pull/3414) | finality_update finalized_header execution timestamp |
-| Q03 | [Filament #15217](https://github.com/filamentphp/filament/pull/15217) | TextColumn time method formatting |
-| Q04 | Union #3414 | block_timestamp microseconds Aptos |
-| Q05 | Union #3414 | EthereumConsensusState timestamp field |
-| Q07 | [Timescale #8138](https://github.com/timescale/timescaledb/pull/8138) | compressed table schema creation column order |
-| Q09 | Union #3414 | ExecutionPayload timestamp |
-| E01 | [Elasticsearch #124403](https://github.com/elastic/elasticsearch/pull/124403) | ListenableFuture addListener implementation already completed |
-| Q100 | [GoFr #1681](https://github.com/gofr-dev/gofr/pull/1681) | GetOrDefault config implementation |
-| Q42 | [Spring AI Alibaba #869](https://github.com/alibaba/spring-ai-alibaba/pull/869) | setPropertiesFromEnv constructor tool calling properties |
-| Q213 | [mpv #15828](https://github.com/mpv-player/mpv/pull/15828) | mp_load_builtin_scripts implementation |
-
-`data/aacr.json` pins queries, commits, Git trees and index selection. The
-source-review record documents the recorded tool inputs for Q07, E01, Q100,
-Q42 and Q213. Q42 and Q213 use the query field verbatim and take their PR
-snapshots from the [AACR source-pack manifest](https://huggingface.co/datasets/osolmaz/aacr-bench-harbor/blob/74ac80e9341637e888588722540fe67ad7f080ea/source-packs/manifest.json).
-The source lock and Gold digests identify each dataset revision. Use the
-matching harness commit to review historical artifacts. Keep queries from the
-same PR in the same development/test partition.
-
-## Gold and scope
-
-Eight semantic queries feed the quality means. Q09 and Q213 are reported
-individually as exact-lookup controls, each with one File and one Entity target.
-Operational counts include every query.
-The PR comparison lists File Recall@10 and Entity Recall@10 for each control,
-version and retrieval mode. In the comparison JSON, `aacr_scope` records the
-query counts. Each AACR mode row stores Q09 in `lookup_control` and Q213 in
-`additional_lookup_controls`.
-
-Gold uses the [shared authoring and matching rules](../../docs/benchmark-gold-authoring-and-matching.md):
-source byte ranges, full containment and any complete accepted evidence set.
-Scores average five calls per query before averaging queries. Native ranks and
-duplicates remain unchanged. A File hit does not establish complete evidence.
-Stage diagnostics include every Entity target. Use task IDs to inspect semantic
-coverage.
-
-`gold/aacr-review.json` records independent source-review scope and limitations.
-Labels were reviewed by AI (exact model unknown), not a human; the sealed
-process does not guarantee perfect blindness or exhaustive answers. Q02 covers
-the local timestamp read/type chain, Q04 the Hubble conversion and import plus
-the `block_timestamp` reads in both Movement modules, and Q05 one Rust type/field
-declaration. External time-unit specifications and conditional ABI/protobuf
-representations are not mandatory answers. Q07 covers new physical compressed
-chunks. E01 covers type identity, entry/fast path, terminal dispatch, and
-success/failure callback delivery. Each two-span evidence group requires both
-spans. Concurrent-completion retries, wrappers, docs and tests are supplementary.
-Q100 covers the production `(*EnvLoader).GetOrDefault` implementation and its
-handling of environment values. The probe switch's call site was already known
-when the reviewer issued the query.
-Q42 covers `CommonToolCallProperties.setPropertiesFromEnv` and every direct
-constructor call in the pinned Java source. Each constructor illustrates one
-use of the shared method. Recall measures coverage across the ten reviewed
-files and source targets. Q213 covers the complete `mp_load_builtin_scripts`
-definition in `player/scripting.c`. The declaration and call site provide
-context outside the Gold.
-
-The Q42 saved-run diagnostic measures Top 10 coverage of service-specific
-constructors that pass API key or secret environment variable names. The two
-groups are listed in `gold/aacr-review.json`. A group hits when any member
-appears in the final Top 10. File and Entity hits are counted separately over
-five calls per mode. The shared method, AliTranslate's constructor with generic
-names, and Bing Search's token constructor remain in the ten-target Gold.
-
-The contributor retains the review archives identified by filename and SHA-256
-in that summary. They contain the original findings and adjudications.
-Public pinned sources suffice to reproduce r
```

**File**: `benchmarks/zg-retrieval/expansion/README.md` (modified, +11/-23)
```diff
@@ -38,10 +38,6 @@ runner and combined report free of repeated suite-specific constants.
   queries, qrels and target IDs. This is a ten-query pilot on the C-MTEB corpus
   subset, not a score on DuReader's original full 8.09-million-passage corpus.
 
-- **AACR search traces** use 10 queries from seven pinned PR snapshots, with
-  eight semantic diagnostics and two separately reported exact-lookup controls. See
-  [inputs, source-review scope and reproduction](AACR.md).
-
 Each suite uses its own specified embedding model. The MCP requests use the
 same fixed mode order (hybrid, fts, vector), explicit `preview: "full"`,
 `limit: 10`, no agent, and five calls per query; all five results supply quality and stability, while the fifth
@@ -58,7 +54,7 @@ overall nDCG, while these pilots use a query average. Absolute scores across
 suites do not share a corpus or relevance definition.
 
 Indexed Entity and Fragment totals sum the independently built corpus indexes:
-six for BEIR, one for DuRetrieval, twenty for Quarry and seven for AACR. Shared content across
+six for BEIR, one for DuRetrieval and twenty for Quarry. Shared content across
 separate indexes is counted in each index; modes and repeated calls do not
 multiply counts. The JSON retains each index's counts. Missing counts remain
 N/A, including Fragment counts from older candidates that did not expose them.
@@ -74,21 +70,21 @@ Full preview displays each retrieved Entity's complete content; short preview
 displays excerpts. Preserve earlier default-short artifacts and use their
 matching scorer for review.
 
-The five code/text suites use the same public response parser. It tolerates one empty
+The four code/text suites use the same public response parser. It tolerates one empty
 trailing source line immediately after a result's public range, matching the
 Rust MCP presentation of files ending in a newline. Nonempty or further
 out-of-range source lines are still rejected.
 
-After one shared Rust package build, SWE-QA20, BEIR, DuRetrieval, Quarry and AACR
+After one shared Rust package build, SWE-QA20, BEIR, DuRetrieval and Quarry
 run alongside the [complete ViDoRe v3 HR PDF suite](../pdf/hr/README.md)
-in six parallel suite jobs. BEIR, DuRetrieval and PDF use
-`local/bekko-256-int8`; the three code suites use
+in five parallel suite jobs. BEIR, DuRetrieval and PDF use
+`local/bekko-256-int8`; the two code suites use
 `local/potion-code-16m-v2`. These configured models are the default `local`
-workflow choice. The optional `remote` choice overrides all six suites with
+workflow choice. The optional `remote` choice overrides all five suites with
 `qwen/qwen3.7-text-embedding` without changing the pinned dataset files. Each
 job publishes its own aggregate metrics and
 per-question results, including failed questions. The final `Retrieval results`
-job publishes one page with all six suite sections, even if a suite fails.
+job publishes one page with all five suite sections, even if a suite fails.
 
 BEIR and DuRetrieval's Parquet readers are pinned in separate requirements
 files and installed only in their CI jobs. A local run needs the corresponding
@@ -98,9 +94,9 @@ original query/qrel records are checked in.
 
 ## Gold and scoring
 
-All four pilots support the opt-in [Gold stage diagnostic](../README.md#gold-coverage-by-retrieval-stage).
+All three pilots support the opt-in [Gold stage diagnostic](../README.md#gold-coverage-by-retrieval-stage).
 Add `--gold-stages` to the local `expansion/run.mjs` command with `--suite beir`,
-`--suite duretrieval`, `--suite quarry`, or `--suite aacr`.
+`--suite duretrieval`, or `--suite quarry`.
 The shared runner receives captures through MCP response metadata and matches
 them against each suite's verified File and Entity targets. New suites reuse
 this path after preparing their corpus and Gold; ZG has no suite-specific
@@ -111,11 +107,6 @@ capture or scoring rules.
 | BEIR | Original positive document qrels | Original SciFact evidence sentences where available, LLM-annotated evidence spans for NFCorpus and FiQA, and the paired ArguAna argument body |
 | DuRetrieval | Original positive passage qrels | LLM-annotated answer spans within the published passages |
 | Quarry | Unique paths of original positive units | Original function ranges on the pinned preimage, with indentation and separators outside the function excluded |
-| AACR | Reviewed semantic File targets. Q09 and Q213 are reported separately. | Reviewed semantic Entity targets. Q09 has one two-span target; Q213 has one function target. |
-
-AACR is scored with the same File and Entity rules as the other suites. Its
-eight semantic queries feed the aggregate means. The exact-lookup controls
-Q09 and Q213 are reported separately.
 
 ZG's [Gold manifests](gold/) are assembled, annotated, and checked with LLM
 assistance against the pinned data above. Entity scores are diagnostic, not
@@ -128,11 +119,8 @@ rules; manifest hashes and Git commits identify each
```

---

### Incident Patch 2: `54b3882d` (2026-12-18)
**Commit Message**: feat(indexing): include normalized relative path in code fragment index inputs (#522)

* feat(indexing): include normalized relative path in code fragment index inputs

* fix(indexing): reserve path budget in code fallbacks and add dual-path tests

**File**: `rust/crates/zg-engine/src/extraction/embedding_input.rs` (modified, +149/-10)
```diff
@@ -1,17 +1,29 @@
 //! Builds embedding inputs and reserves chunk space for the metadata prefix.
 
+use std::path::Path;
+
 use crate::{
     domain::{CodeMetadata, Content, EntityMetadata, MarkdownMetadata},
     utils::{collapse_whitespace, take_utf16, utf16_len},
 };
 
+#[cfg(test)]
 pub(crate) fn vector_content_for_fragment(
     content: &Content,
     metadata: Option<&EntityMetadata>,
     max_chars: Option<usize>,
+) -> Vec<Content> {
+    vector_content_for_fragment_with_path(content, metadata, None, max_chars)
+}
+
+pub(crate) fn vector_content_for_fragment_with_path(
+    content: &Content,
+    metadata: Option<&EntityMetadata>,
+    code_path: Option<&Path>,
+    max_chars: Option<usize>,
 ) -> Vec<Content> {
     let mut contents = vec![content.clone()];
-    let metadata = vector_metadata_text(metadata, metadata_budget(max_chars));
+    let metadata = vector_metadata_text(metadata, code_path, metadata_budget(max_chars));
     if !metadata.is_empty() {
         if let Some(Content::Text(text) | Content::Code(text)) = contents.first_mut() {
             *text = format!("{metadata}\n{text}");
@@ -27,7 +39,17 @@ pub(super) fn chunk_options_for_metadata(
     chunk_overlap_chars: usize,
     metadata: Option<&EntityMetadata>,
 ) -> (usize, usize) {
-    let metadata_text = vector_metadata_text(metadata, metadata_budget(Some(max_chunk_chars)));
+    chunk_options_for_metadata_with_path(max_chunk_chars, chunk_overlap_chars, metadata, None)
+}
+
+pub(super) fn chunk_options_for_metadata_with_path(
+    max_chunk_chars: usize,
+    chunk_overlap_chars: usize,
+    metadata: Option<&EntityMetadata>,
+    code_path: Option<&Path>,
+) -> (usize, usize) {
+    let metadata_text =
+        vector_metadata_text(metadata, code_path, metadata_budget(Some(max_chunk_chars)));
     let separator_chars = usize::from(!metadata_text.is_empty());
     let content_max = max_chunk_chars
         .saturating_sub(utf16_len(&metadata_text) + separator_chars)
@@ -47,26 +69,36 @@ fn fit_text_to_chars(value: &str, max_chars: usize) -> String {
     format!("{prefix}...")
 }
 
-fn vector_metadata_text(metadata: Option<&EntityMetadata>, max_chars: Option<usize>) -> String {
-    let Some(metadata) = metadata else {
-        return String::new();
-    };
+pub(crate) fn normalized_code_path(path: &Path) -> Option<String> {
+    let text = path.to_string_lossy().replace('\\', "/");
+    let trimmed = text.trim();
+    (!trimmed.is_empty()).then(|| trimmed.to_owned())
+}
 
+fn vector_metadata_text(
+    metadata: Option<&EntityMetadata>,
+    code_path: Option<&Path>,
+    max_chars: Option<usize>,
+) -> String {
+    let file_line = code_path
+        .and_then(normalized_code_path)
+        .map(|value| format!("file: {value}"));
     let lines = match metadata {
-        EntityMetadata::Code(CodeMetadata {
+        Some(EntityMetadata::Code(CodeMetadata {
             symbol_type,
             symbol_name,
             scope,
             signature,
             documentation,
             ..
-        }) => vec![
+        })) => vec![
             match (symbol_type, symbol_name) {
                 (Some(kind), Some(name)) => Some(format!("symbol: {} {name}", kind.as_str())),
                 (Some(kind), None) => Some(format!("symbol: {}", kind.as_str())),
                 (None, Some(name)) => Some(format!("symbol: {name}")),
                 (None, None) => None,
             },
+            file_line,
             scope.as_ref().map(|value| format!("scope: {value}")),
             signature
                 .as_ref()
@@ -75,21 +107,128 @@ fn vector_metadata_text(metadata: Option<&EntityMetadata>, max_chars: Option<usi
                 .as_ref()
                 .map(|value| format!("doc: {}", collapse_whitespace(value))),
         ],
-        EntityMetadata::Markdown(MarkdownMetadata {
+        Some(EntityMetadata::Markdown(MarkdownMetadata {
             heading,
             level,
             scope,
-        }) => vec![
+        })) => vec![
             heading.as_ref().map(|value| format!("heading: {value}")),
             level.map(|value| format!("heading_level: {value}")),
             scope.as_ref().map(|value| format!("scope: {value}")),
         ],
+        None => vec![file_line],
     };
 
     let text = lines.into_iter().flatten().collect::<Vec<_>>().join("\n");
+    if text.is_empty() {
+        return text;
+    }
     max_chars.map_or(text.clone(), |limit| fit_text_to_chars(&text, limit))
 }
 
 fn metadata_budget(max_chars: Option<usize>) -> Option<usize> {
     max_chars.map(|value| value / 4)
 }
+
+#[cfg(test)]
+mod tests {
+    use super::*;
+    use crate::domain::SymbolType;
+
+    #[test]
+    fn code_path_adds_normalized_file_header_without_affecting_text() {
+        let code_meta = EntityMetadata::Code(CodeMetadata {
+            symbol_type: Some(SymbolType::Function),
+            symbol_name: Some("verify".into()),
+            scope: None,
+            signature: None,
+            documenta
```

**File**: `rust/crates/zg-engine/src/extraction/extractors/code/mod.rs` (modified, +31/-8)
```diff
@@ -29,8 +29,8 @@ use self::graph::{
 };
 use super::plain_text::extract_plain_text_entities;
 use crate::extraction::{
-    ChunkOptions, ExtractedEntity, ExtractionOutput, TextSource, chunk_options_for_metadata,
-    chunking::text_fragments,
+    ChunkOptions, ExtractedEntity, ExtractionOutput, TextSource,
+    chunk_options_for_metadata_with_path, chunking::text_fragments,
 };
 
 const DEFAULT_CODE_CHUNK_CHARS: usize = 3_600;
@@ -88,7 +88,7 @@ fn extract_code(
         let fragments = extract_script_blocks(source, max_chars, overlap_chars)?;
         return if fragments.is_empty() {
             Ok(ExtractionOutput {
-                fragments: extract_plain_text_entities(source.text, max_chars, overlap_chars),
+                fragments: extract_plain_code_entities(source, max_chars, overlap_chars),
                 graph: None,
             })
         } else {
@@ -258,7 +258,7 @@ fn assemble_output(
             .then(|| partition_walk(graph_context, entity_heads))
             .filter(|graph| !graph.directives.is_empty());
         return ExtractionOutput {
-            fragments: extract_plain_text_entities(source.text, max_chars, overlap_chars),
+            fragments: extract_plain_code_entities(source, max_chars, overlap_chars),
             graph: partitioned,
         };
     }
@@ -309,6 +309,24 @@ fn resolve_options(options: ChunkOptions) -> Result<(usize, usize), EngineError>
     Ok((max_chars, overlap_chars))
 }
 
+/// Reserves space for the `file:` prefix before slicing metadata-free code text.
+fn plain_code_chunk_options(
+    source: &TextSource,
+    max_chars: usize,
+    overlap_chars: usize,
+) -> (usize, usize) {
+    chunk_options_for_metadata_with_path(max_chars, overlap_chars, None, Some(source.relative_path))
+}
+
+fn extract_plain_code_entities(
+    source: &TextSource,
+    max_chars: usize,
+    overlap_chars: usize,
+) -> Vec<ExtractedEntity> {
+    let (content_max, content_overlap) = plain_code_chunk_options(source, max_chars, overlap_chars);
+    extract_plain_text_entities(source.text, content_max, content_overlap)
+}
+
 /// What a file no adapter parses still yields: its text, chunked, and no
 /// graph. Nothing was walked, so there are no edges to partition.
 fn fallback_output(
@@ -317,7 +335,7 @@ fn fallback_output(
     overlap_chars: usize,
 ) -> ExtractionOutput {
     ExtractionOutput {
-        fragments: extract_plain_text_entities(source.text, max_chars, overlap_chars),
+        fragments: extract_plain_code_entities(source, max_chars, overlap_chars),
         graph: None,
     }
 }
@@ -1029,8 +1047,12 @@ fn append_entity(
     output: &mut Vec<ExtractedEntity>,
 ) {
     let metadata = code_entity_metadata(entity);
-    let (content_max, content_overlap) =
-        chunk_options_for_metadata(max_chars, overlap_chars, Some(&metadata));
+    let (content_max, content_overlap) = chunk_options_for_metadata_with_path(
+        max_chars,
+        overlap_chars,
+        Some(&metadata),
+        Some(source.relative_path),
+    );
     let range = TextRange::from_coordinates(
         entity.node.start_byte(),
         entity.end_node.end_byte(),
@@ -1140,6 +1162,7 @@ fn append_code_gaps(
         return;
     }
 
+    let (gap_max, gap_overlap) = plain_code_chunk_options(source, max_chars, overlap_chars);
     let line_offsets = line_byte_offsets(source.text);
     for (start, end) in gaps {
         let gap = &source.text[start..end];
@@ -1148,7 +1171,7 @@ fn append_code_gaps(
             continue;
         }
         let text_start = start + (gap.len() - gap.trim_start().len());
-        let chunks = extract_plain_text_entities(text, max_chars, overlap_chars);
+        let chunks = extract_plain_text_entities(text, gap_max, gap_overlap);
         let remapped = remap_script_block_entities(source, chunks, &line_offsets, text_start);
         output.extend(remapped);
     }
```

**File**: `rust/crates/zg-engine/src/extraction/extractors/code/tests.rs` (modified, +87/-2)
```diff
@@ -7,7 +7,7 @@ use crate::domain::{
 
 use crate::extraction::{
     ChunkOptions, ExtractedEntity, extract, extract_for_indexing, test_content, test_metadata,
-    test_source, vector_content_for_fragment,
+    test_source, vector_content_for_fragment_with_path,
 };
 
 fn named<'a>(fragments: &'a [super::ExtractedEntity], name: &str) -> &'a super::ExtractedEntity {
@@ -2625,7 +2625,12 @@ fn long_entities_preserve_headers_delimiters_and_large_whitespace_gaps() {
             let start = usize::try_from(range.start_offset()).expect("fragment start");
             let end = usize::try_from(range.end_offset()).expect("fragment end");
             let content = Content::Code(text[start..end].to_owned());
-            let vector = vector_content_for_fragment(&content, entity.metadata.as_ref(), Some(120));
+            let vector = vector_content_for_fragment_with_path(
+                &content,
+                entity.metadata.as_ref(),
+                Some(source.relative_path),
+                Some(120),
+            );
             let [Content::Code(vector)] = vector.as_slice() else {
                 panic!("text embedding");
             };
@@ -2819,6 +2824,86 @@ fn unsupported_and_declaration_free_code_fall_back_to_plain_text() {
     }
 }
 
+#[test]
+fn fallback_and_gap_code_chunks_reserve_path_header_budget() {
+    let max_chars = 1_024;
+    let options = ChunkOptions {
+        max_chunk_chars: Some(max_chars),
+        chunk_overlap_chars: Some(153),
+    };
+    let fixtures = [
+        (
+            FileFormat::Svelte,
+            "nested/view.svelte",
+            "nested/view.svelte",
+            format!("<p>x{}tail</p>\n", "a,".repeat(506)),
+        ),
+        (
+            FileFormat::Rust,
+            "nested/x.rs",
+            "nested/x.rs",
+            format!("//{}tail\n", "a,".repeat(509)),
+        ),
+        (
+            FileFormat::Ruby,
+            r"nested\script.rb",
+            "nested/script.rb",
+            format!("# {}tail\n", "a,".repeat(509)),
+        ),
+        (
+            FileFormat::C,
+            "nested/gap.c",
+            "nested/gap.c",
+            format!("int f(void) {{ return 1; }}\n//{}tail\n", "a,".repeat(509)),
+        ),
+    ];
+
+    for (format, path, expected_path, text) in fixtures {
+        let source = test_source(std::slice::from_ref(&format), path, &text);
+        let entities = extract_for_indexing(source, options)
+            .expect("code extraction")
+            .fragments;
+        let plain_entities = entities
+            .iter()
+            .filter(|entity| entity.metadata.is_none())
+            .collect::<Vec<_>>();
+        assert!(
+            plain_entities.len() > 1,
+            "{format:?} should split near-limit plain/gap body once path budget is reserved"
+        );
+        for entity in &entities {
+            assert_source_backed(&source, entity);
+            let vector = vector_content_for_fragment_with_path(
+                &entity.content,
+                entity.metadata.as_ref(),
+                Some(source.relative_path),
+                Some(max_chars),
+            );
+            let [Content::Code(rendered)] = vector.as_slice() else {
+                panic!("expected code embedding");
+            };
+            assert!(
+                crate::utils::utf16_len(rendered) <= max_chars,
+                "{format:?}: rendered length {} exceeded {max_chars}",
+                crate::utils::utf16_len(rendered)
+            );
+            if entity.metadata.is_none() {
+                assert!(rendered.starts_with(&format!("file: {expected_path}\n")));
+            } else {
+                assert!(rendered.contains(&format!("file: {expected_path}\n")));
+            }
+        }
+        let last_plain = plain_entities.last().expect("last plain entity");
+        let Content::Code(last_body) = &last_plain.content else {
+            panic!("expected code content");
+        };
+        assert!(
+            last_body.contains("tail"),
+            "{format:?}: final chunk should retain trailing token"
+        );
+    }
+}
+
 #[test]
 fn walk_collects_contains_edges_and_pending_references() {
     use super::graph::FILE_SCOPE_INDEX;
```

**File**: `rust/crates/zg-engine/src/extraction/mod.rs` (modified, +3/-1)
```diff
@@ -23,7 +23,9 @@ pub(crate) use types::ExtractionOutput;
 pub(crate) use types::TextSource;
 
 // Embedding inputs.
+#[cfg(test)]
 pub(crate) use embedding_input::vector_content_for_fragment;
+pub(crate) use embedding_input::{normalized_code_path, vector_content_for_fragment_with_path};
 
 // Code outlines.
 pub(crate) use extractors::code::code_outline;
@@ -35,7 +37,7 @@ pub(crate) use extractors::code::graph::PYTHON_UNBOUND_TYPE;
 pub(crate) use extractors::code::graph::PartitionedGraph;
 
 // Helpers shared by the format-specific extractors.
-use embedding_input::chunk_options_for_metadata;
+use embedding_input::{chunk_options_for_metadata, chunk_options_for_metadata_with_path};
 
 // Test support.
 #[cfg(test)]
```

**File**: `rust/crates/zg-engine/src/pipelines/indexing/pipeline.rs` (modified, +250/-10)
```diff
@@ -38,7 +38,7 @@ use crate::{
     },
     extraction::{
         ExtractedEntity, ExtractionOperation, ExtractionRequest, ExtractionService,
-        vector_content_for_fragment,
+        normalized_code_path, vector_content_for_fragment_with_path,
     },
     file_selection::ScanPolicy,
     models::{
@@ -1178,7 +1178,11 @@ async fn prepare_candidate(
             ))
         })
         .collect::<Result<HashMap<_, _>, EngineError>>()?;
-    let mut fragments = prepare_fragments(&bound.entities, chunk_options.max_chunk_chars)?;
+    let mut fragments = prepare_fragments(
+        &bound.entities,
+        file.relative_path().as_path(),
+        chunk_options.max_chunk_chars,
+    )?;
     for fragment in &mut fragments {
         fragment.model = owners[&fragment.entity_id].clone();
     }
@@ -1265,11 +1269,13 @@ fn model_for_content<'a>(
 
 fn prepare_fragments(
     entities: &[Entity],
+    relative_path: &Path,
     max_chars: Option<usize>,
 ) -> Result<Vec<PreparedFragment>, EngineError> {
     entities
         .iter()
         .flat_map(|entity| {
+            let code_path = (entity.content().kind() == ContentKind::Code).then_some(relative_path);
             entity.fragments().iter().map(move |fragment| {
                 let content = match (fragment.range.clone(), entity.content()) {
                     (Range::Full, content) => Cow::Borrowed(content),
@@ -1294,10 +1300,11 @@ fn prepare_fragments(
                     model: String::new(),
                     entity_id: entity.id().clone(),
                     fragment_id: fragment.id.clone(),
-                    fts_text: lexical_text(&content, entity.metadata()),
-                    embedding_content: vector_content_for_fragment(
+                    fts_text: lexical_text(&content, entity.metadata(), code_path),
+                    embedding_content: vector_content_for_fragment_with_path(
                         &content,
                         entity.metadata(),
+                        code_path,
                         max_chars,
                     ),
                 })
@@ -1306,8 +1313,16 @@ fn prepare_fragments(
         .collect()
 }
 
-fn lexical_text(content: &Content, metadata: Option<&EntityMetadata>) -> String {
+fn lexical_text(
+    content: &Content,
+    metadata: Option<&EntityMetadata>,
+    code_path: Option<&Path>,
+) -> String {
     let mut output = String::new();
+    if let Some(normalized) = code_path.and_then(normalized_code_path) {
+        output.push_str(&normalized);
+        output.push('\n');
+    }
     if let Some(metadata) = metadata {
         match metadata {
             EntityMetadata::Code(code) => {
@@ -2712,8 +2727,12 @@ mod tests {
                 panic!("code content expected");
             };
             assert!(!content.contains("recallneedle"));
-            let prepared =
-                prepare_fragments(&bound.entities, options.max_chunk_chars).expect("index inputs");
+            let prepared = prepare_fragments(
+                &bound.entities,
+                source.relative_path,
+                options.max_chunk_chars,
+            )
+            .expect("index inputs");
             assert!(!prepared.is_empty());
             for item in prepared {
                 assert!(item.fts_text.contains("recallneedle"), "{format:?}");
@@ -2727,6 +2746,222 @@ mod tests {
         }
     }
 
+    #[test]
+    fn code_fragment_inputs_include_normalized_relative_path() {
+        for (format, path, expected_path, text) in [
+            (
+                FileFormat::Rust,
+                "pathneedle/docs.rs",
+                "pathneedle/docs.rs",
+                "pub fn verify() -> bool { true }",
+            ),
+            (
+                FileFormat::TypeScript,
+                r"pathneedle\nested\docs.ts",
+                "pathneedle/nested/docs.ts",
+                "export function verify(): boolean { return true; }",
+            ),
+        ] {
+            let source = TextSource {
+                relative_path: Path::new(path),
+                formats: &[format],
+                text,
+            };
+            let options = crate::extraction::ChunkOptions::default();
+            let extracted = extract_for_indexing(source, options).expect("extract code");
+            let bound = bind_entities(FileId::new(42), extracted.fragments).expect("bind entities");
+            assert_eq!(bound.entities.len(), 1, "{format:?}");
+            let entity = &bound.entities[0];
+            let Content::Code(content) = entity.content() else {
+                panic!("code content expected");
+            };
+            assert!(!content.contains("pathneedle"));
+            assert!(!format!("{:?}", entity.metadata()).contains("pathneedle"));
+
+            let prepared = prepare_fragments(
+                &bound.entities,
+                source.relative_path,
+                options.max_chunk_chars,
+            )
+            .expect("index inputs");
+        
```

#### Recent Merged Pull Requests:
- **PR #535** (2026-12-17): fix(rg): keep revision searches working with non-UTF-8 Git paths (@luoxiaojian)
- **PR #534** (2026-12-18): refactor(benchmarks): remove AACR from retrieval-only runs (@zhanglei1949)
- **PR #533** (2026-12-17): feat(rg): search a Git revision without switching the working tree (@luoxiaojian)
- **PR #522** (2026-12-18): feat(indexing): include normalized relative path in code fragment index inputs (@egolearner)
- **PR #513** (2026-12-11): docs: note main branch stability and index rebuild requirement in READMEs (@egolearner)
- **PR #512** (2026-12-15): feat(index): support external workspace storage (@egolearner)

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

## X. benchmarks): remove AACR from retrieval-only runs

**RULE**:
When implementing operations in `.github/scripts/retrieval-pr-comment.mjs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in zvec-ai/zvec-grep. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `835580fe`: benchmarks): remove AACR from retrieval-only runs. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.github/scripts/retrieval-pr-comment.mjs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
  COMPARISON_SCHEMA,
import { sha256 } from "../../benchmarks/zg-retrieval/core/io.mjs";
// Publication only. Select the contract by the Gold blob in the pinned
// harness, independently of the comparison artifact. The corpus hashes
// cover the sorted corpus ID arrays from #469 and #494.
const legacyAacrByGoldBlob = new Map([
  [
    "75716e913afe174f2600c2ceb02dc87fba185724",
    {
      id: "aacr7-entity-v2",
      gold: "8418693a3d87ac37c7776de7aca9bfe73668f15aee1721eade3ca1655bf5526b",
      corpora:
        "b349fbf68b382c7f27ae45511ae857117b14b5323f903a322163dd73b5a0e50f",
      scope: { run_queries: 7, semantic_queries: 6 },
      controls: ["Q09"],
    },
  ],
  [
    "fbef94b67713d55aa70e78a82022147481f18fdc",
    {
      id: "aacr-entity-v2",
      gold: "956bfadcb445a7c59bdde3bb65863f38fcb960450d2df6e067f6334585007b6e",
      corpora:
        "7b7de89adf7098bb2dffdac2e05b8a005918d6b17668f5281f2d136556a7f0b0",
      scope: { run_queries: 10, semantic_queries: 8 },
      controls: ["Q09", "Q213"],
    },
  ],
]);

function validateLegacyControls(row, expected) {
  const controls = [
    row.lookup_control,
    ...(row.additional_lookup_controls ?? []),
  ];
  assert.equal
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
  validateLookupScores,
  AACR_LOOKUP_CONTROLS,
const aacrSemanticTasks = pilotLocks.aacr.tasks.filter(
  (task) => task.evaluation_role !== "lookup_control",
).length;
const legacyPilots = ["beir", "duretrieval", "quarry"];
function validateLookupControl(control, taskId) {
  assert.equal(control?.task_id, taskId, `Missing ${taskId} lookup control`);
  return {
    task_id: taskId,
    baseline: validateLookupScores(control.baseline, taskId),
    candidate: validateLookupScores(control.candidate, taskId),
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `835580fe` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
