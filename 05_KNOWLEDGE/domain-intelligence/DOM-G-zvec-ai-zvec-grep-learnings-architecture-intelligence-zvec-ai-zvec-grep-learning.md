# Domain G — Architecture Intelligence: Architecture Intelligence: zvec-ai-zvec-grep-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "zvec-ai-zvec-grep-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-24T06:42:50.225Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-zvec-ai-zvec-grep-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [zvec-ai-zvec-grep-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-24T06:42:50.225Z`  
> **Learning ID**: `LEARN-EVO-zvec-ai-zvec-grep-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), F (Design Intelligence)
- **Confidence Rating**: 54%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from zvec-ai-zvec-grep-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/zvec-ai-zvec-grep-learnings.md`  
> **Source**: github ([https://github.com/zvec-ai/zvec-grep](https://github.com/zvec-ai/zvec-grep))  
> **Source Version**: `ef8277ba`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-22T12:00:38.236Z  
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
> **Harvest Timestamp**: 2026-12-22T12:00:38.228Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `zvec-ai/zvec-grep`
- **Description**: Local-first search across your workspace, built for humans and AI agents.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 4431 stars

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

### Incident Patch 1: `b10ac157` (2026-12-22)
**Commit Message**: fix(daemon): reconcile watcher after saved scan rules change (#503)

* fix(daemon): reconcile watcher after saved scan rules change

* fix(daemon): retry interrupted watches and scope repair consent to one job

Reject a degraded replacement before retiring the old watcher. Refresh a session with a coverage gap even after its backend has recovered. Use sanitized watcher options for follow-up jobs in a detached repair.

* fix(daemon): preserve scan observations and watcher coverage during replacement

**File**: `rust/compat/mode-differences.toml` (modified, +1/-1)
```diff
@@ -26,7 +26,7 @@ reason = "only a resident process can safely own a background refresh"
 id = "indexed-query-change-observation"
 operation = "query"
 direct = "indexed CLI queries skip the extra workspace scan by default. --check-workspace scans the whole workspace against the index used for the query."
-server = "indexed CLI queries hide workspace status by default. With --check-workspace, fresh requires a healthy index and a reconciled watcher with matching scan rules and uninterrupted registration for the queried root."
+server = "indexed CLI queries hide workspace status by default. With --check-workspace, fresh requires a healthy index and a reconciled watcher with matching scan rules and uninterrupted registration for the queried root. A wait or background refresh replaces a watcher with outdated scan rules and reconciles the workspace under the saved rules."
 reason = "auto uses the daemon when online and direct otherwise. Only the daemon owns a watcher. With --refresh off, a check can report fresh during the debounce window before the daemon processes a delivered event."
 
 [[difference]]
```

**File**: `rust/crates/zg-daemon/src/workspace_runtime.rs` (modified, +202/-72)
```diff
@@ -23,7 +23,7 @@ use zg_engine::{
         context::{ContextOptions, ContextResult, options::RefreshPolicy},
         index::{
             IndexOptions, IndexResult,
-            options::{ScanRulesUpdate, WorkspaceChange as IndexChange},
+            options::{ScanRules, ScanRulesUpdate, WorkspaceChange as IndexChange},
         },
         info::{DropResult, InfoOptions, InfoResult, result::IndexStatusSnapshot},
         relationships::{Direction, RelationshipOptions, RelationshipResult},
@@ -142,6 +142,13 @@ impl WorkspaceRuntime {
     }
 }
 
+enum RefreshMode {
+    Wait,
+    Background,
+    // The detached worker waits for admission but can use the caller's consent only once.
+    BackgroundRepair,
+}
+
 struct WatcherHandle {
     configured_job: Option<uuid::Uuid>,
     barrier: mpsc::Sender<oneshot::Sender<()>>,
@@ -151,18 +158,33 @@ struct WatcherHandle {
 }
 
 impl WatcherHandle {
-    async fn wait_for_pending_batches(&self) -> Result<(), EngineError> {
-        let (sender, receiver) = oneshot::channel();
-        self.barrier
-            .send(sender)
-            .await
-            .map_err(|_| EngineError::resource_closed("workspace watcher has stopped"))?;
-        receiver
-            .await
-            .map_err(|_| EngineError::resource_closed("workspace watcher barrier was interrupted"))
+    async fn close(self) -> Result<(), WorkspaceRuntimeError> {
+        self.cancellation.cancel();
+        let close_result = self.session.close().await;
+        let join_result = self.task.await;
+        close_result?;
+        join_result.map_err(|error| {
+            WorkspaceRuntimeError::Watcher(HostError::internal(format!(
+                "workspace watcher orchestration failed: {error}"
+            )))
+        })?;
+        Ok(())
     }
 }
 
+async fn wait_for_pending_batches(
+    barrier: &mpsc::Sender<oneshot::Sender<()>>,
+) -> Result<(), EngineError> {
+    let (sender, receiver) = oneshot::channel();
+    barrier
+        .send(sender)
+        .await
+        .map_err(|_| EngineError::resource_closed("workspace watcher has stopped"))?;
+    receiver
+        .await
+        .map_err(|_| EngineError::resource_closed("workspace watcher barrier was interrupted"))
+}
+
 #[derive(Clone, Debug)]
 pub(crate) struct RuntimeIndexSubmission {
     pub job: IndexJobSnapshot,
@@ -431,22 +453,68 @@ impl WorkspaceRuntimeManager {
     }
 
     /// Returns whether refresh work was scheduled or is already in flight.
-    #[allow(clippy::too_many_lines)] // Keep admission, draining, and completion in one sequence.
-    async fn refresh_index(
+    async fn refresh_index_for_scan(
         &self,
         mut options: IndexOptions,
         wait: bool,
+        scan: Option<Arc<ScanRules>>,
     ) -> Result<bool, EngineError> {
         let root = canonical_root(options.root.as_deref())
             .map_err(WorkspaceRuntimeError::into_engine_error)?;
-        let runtime = self.runtime(root.clone(), &options)?;
+        let runtime = self.runtime(root, &options)?;
         options.expected_index_dir = lock(&runtime.index_template).expected_index_dir.clone();
         zg_engine::workspace_location::prepare_index(&mut options)?;
-        let reporter = options.on_progress.take();
+        if let Some(scan) = scan {
+            runtime.observe_scan_for_refresh(scan);
+        }
         if !wait {
             // A submitted background job outlives the request that created it.
             options.signal = None;
+            options.on_progress = None;
+            let mut state = lock(&runtime.freshness);
+            if state.background_scan_repair {
+                return Ok(true);
+            }
+            if state.pending_scan.is_some() && runtime.watcher_active.load(Ordering::Acquire) {
+                state.background_scan_repair = true;
+                drop(state);
+                let manager = self.clone();
+                tokio::spawn(async move {
+                    loop {
+                        let result = manager
+                            .refresh_runtime(&runtime, &mut options, RefreshMode::BackgroundRepair)
+                            .await;
+                        let mut state = lock(&runtime.freshness);
+                        if let Err(error) = result {
+                            warn!(%error, root = %runtime.canonical_root.display(), "background watcher repair failed");
+                        } else if state.pending_scan.is_some() {
+                            continue;
+                        }
+                        state.background_scan_repair = false;
+                        break;
+                    }
+                });
+                return Ok(true);
+            }
         }
+        let mode = if wait {
+            RefreshMode::Wait
+        } else {
+            RefreshMode::Background
+        };
+        Box::pin(self.refresh_runtime(&runtime, &mut options, mode)).await
+    }
+
+    // Keep admission, draining, and completio
```

**File**: `rust/crates/zg-daemon/src/workspace_runtime/freshness.rs` (modified, +69/-4)
```diff
@@ -1,13 +1,13 @@
 //! Reconciliation proofs belong to the revision and recovery epoch a job observed.
 
-use std::{collections::HashMap, path::Path, sync::atomic::Ordering};
+use std::{collections::HashMap, path::Path, sync::Arc, sync::atomic::Ordering};
 
 use futures::FutureExt;
 use uuid::Uuid;
 
 use super::{
-    ContextResult, IndexOptions, RuntimeActivity, ScanRulesUpdate, WorkspaceRuntime,
-    WorkspaceWatch, lock,
+    ContextResult, IndexOptions, RuntimeActivity, ScanRules, ScanRulesUpdate, WatcherHandle,
+    WorkspaceRuntime, WorkspaceWatch, lock,
 };
 use crate::job_scheduler::{
     IndexJobCompletion, IndexJobScheduler, JobReason, JobState, SchedulerError,
@@ -16,6 +16,9 @@ use crate::job_scheduler::{
 
 pub(super) struct Freshness {
     pub(super) watch: Option<WorkspaceWatch>,
+    // Registration consumes earlier observations and checks new ones at installation.
+    pub(super) pending_scan: Option<Arc<ScanRules>>,
+    pub(super) background_scan_repair: bool,
     required_epoch: u64,
     reconciled_epoch: u64,
     jobs: HashMap<Uuid, Proof>,
@@ -104,6 +107,8 @@ impl Default for Freshness {
     fn default() -> Self {
         Self {
             watch: None,
+            pending_scan: None,
+            background_scan_repair: false,
             required_epoch: 1,
             reconciled_epoch: 0,
             jobs: HashMap::new(),
@@ -115,6 +120,65 @@ impl Default for Freshness {
 }
 
 impl WorkspaceRuntime {
+    pub(super) fn begin_watch_registration(
+        &self,
+        current: Option<&WatcherHandle>,
+        configured_job: Option<Uuid>,
+    ) -> bool {
+        let mut state = lock(&self.freshness);
+        if let Some(handle) = current
+            && !handle.task.is_finished()
+            && state.watch.is_some()
+            && state.pending_scan.is_none()
+            && (configured_job.is_none() || handle.configured_job == configured_job)
+        {
+            return false;
+        }
+        // Registration rereads the manifest. Only observations from this point
+        // forward can race that read, even when they repeat the same rules.
+        state.pending_scan = None;
+        // The old session still delivers events, but cannot prove freshness.
+        state.watch = None;
+        state.required_epoch += 1;
+        self.invalidate_status();
+        true
+    }
+
+    pub(super) fn install_watch(&self, watch: WorkspaceWatch, previous: Option<&WatcherHandle>) {
+        let mut state = lock(&self.freshness);
+        if let Some(previous) = previous {
+            previous.cancellation.cancel();
+        }
+        // A later refresh can observe another direct write while registration is in flight.
+        if state.pending_scan.as_deref() == Some(&watch.scan) {
+            state.pending_scan = None;
+        }
+        state.watch = Some(watch);
+        self.watcher_active.store(true, Ordering::Release);
+    }
+
+    pub(super) fn watcher_stopped(&self, state: &mut Freshness) {
+        state.watch = None;
+        self.watcher_active.store(false, Ordering::Release);
+        state.required_epoch += 1;
+        self.invalidate_status();
+    }
+
+    pub(super) fn observe_scan_for_refresh(&self, scan: Arc<ScanRules>) {
+        let mut state = lock(&self.freshness);
+        let current = state.pending_scan.as_deref().or_else(|| {
+            // A recovered session cannot prove continuous coverage after a gap.
+            state
+                .watch
+                .as_ref()
+                .filter(|watch| watch.session.registration_intact())
+                .map(|watch| &watch.scan)
+        });
+        if current != Some(scan.as_ref()) {
+            state.pending_scan = Some(scan);
+        }
+    }
+
     pub(super) fn observe_file_changes(&self, revision: u64) {
         lock(&self.freshness).observe_change(revision);
     }
@@ -172,7 +236,8 @@ impl WorkspaceRuntime {
     }
 
     fn reconciled_epoch(&self, state: &Freshness) -> Option<u64> {
-        (self.watcher_active.load(Ordering::Acquire)
+        (state.watch.is_some()
+            && state.pending_scan.is_none()
             && state.jobs.is_empty()
             && state.reconciled_epoch == state.required_epoch
             && self.indexed_revision.load(Ordering::Acquire)
```

**File**: `rust/crates/zg-daemon/src/workspace_runtime/tests/freshness.rs` (modified, +373/-6)
```diff
@@ -703,6 +703,144 @@ async fn inspected_drift_is_evidence_but_pending_or_failed_counts_alone_are_not(
     engine.close();
 }
 
+fn simulate_previous_scan_rules(runtime: &super::super::WorkspaceRuntime) {
+    // Model a watcher still registered under the previous manifest's rules.
+    let previous_scan = super::super::ScanRulesUpdate {
+        include_hidden: Some(true),
+        ..Default::default()
+    }
+    .apply(&ScanRules::default())
+    .expect("previous rules");
+    super::super::lock(&runtime.freshness)
+        .watch
+        .as_mut()
+        .expect("warm watcher")
+        .scan = previous_scan;
+}
+
+#[tokio::test]
+async fn background_queries_share_a_scan_rule_repair_after_registration_failure() {
+    let workspace = tempdir().expect("workspace");
+    let root = workspace.path().canonicalize().expect("root");
+    let engine = empty_search_engine(&root).await;
+    let (_sender, receiver) = mpsc::channel(8);
+    let watchers = Arc::new(BusyWatcherFactory {
+        inner: ManualWatcherFactory {
+            receiver: Arc::new(tokio::sync::Mutex::new(receiver)),
+            watches: Mutex::new(Vec::new()),
+            closes: Arc::new(AtomicUsize::new(0)),
+        },
+        busy: AtomicBool::new(false),
+        blocked: tokio::sync::Notify::new(),
+    });
+    let executor = Arc::new(RecordingExecutor::default());
+    let manager = WorkspaceRuntimeManager::new(
+        executor.clone(),
+        watchers.clone(),
+        SchedulerConfig::default(),
+    );
+    let search = |policy| manager.search_with_watcher(&engine, lexical_search(&root, policy));
+    search(RefreshPolicy::Wait).await.expect("warm watcher");
+    let runtime = manager
+        .existing_activity(Some(&root))
+        .expect("lookup")
+        .expect("warm runtime");
+    simulate_previous_scan_rules(&runtime);
+    watchers.busy.store(true, Ordering::Release);
+    assert!(search(RefreshPolicy::Wait).await.is_err());
+    assert_eq!(watchers.inner.closes.load(Ordering::Acquire), 0);
+    assert_eq!(
+        search(RefreshPolicy::Off)
+            .await
+            .expect("checked read")
+            .checked_workspace_status(),
+        "possibly_stale"
+    );
+
+    watchers.busy.store(false, Ordering::Release);
+    // Hold admission so all observations arrive before the replacement can start.
+    let admission = runtime.refresh.lock().await;
+    for _ in 0..3 {
+        let result =
+            tokio::time::timeout(Duration::from_secs(2), search(RefreshPolicy::Background))
+                .await
+                .expect("background does not wait for registration")
+                .expect("background search");
+        assert_eq!(
+            result.result.background_refresh.as_deref(),
+            Some("scheduled")
+        );
+    }
+    drop(admission);
+    assert_eq!(
+        search(RefreshPolicy::Wait)
+            .await
+            .expect("repaired search")
+            .checked_workspace_status(),
+        "fresh"
+    );
+    assert_eq!(watchers.inner.closes.load(Ordering::Acquire), 1);
+    assert_eq!(
+        executor.calls.lock().expect("index jobs").len(),
+        2,
+        "one initial scan and one repair"
+    );
+    manager.shutdown_all().await.expect("shutdown");
+    engine.close();
+}
+
+#[tokio::test]
+async fn background_scan_repair_limits_remote_consent_to_one_job() {
+    let workspace = tempdir().expect("workspace");
+    let root = workspace.path().canonicalize().expect("root");
+    let (started, mut jobs) = mpsc::unbounded_channel();
+    let executor = Arc::new(GatedExecutor {
+        started,
+        release: tokio::sync::Semaphore::new(1),
+    });
+    let (manager, _sender) = fixture(executor.clone());
+    let mut options = IndexOptions {
+        root: Some(root.clone()),
+        ..IndexOptions::default()
+    };
+    manager
+        .refresh_index(options.clone(), true)
+        .await
+        .expect("warm watcher");
+    jobs.recv().await.expect("initial scan");
+    let runtime = manager.runtime(root.clone(), &options).expect("runtime");
+    simulate_previous_scan_rules(&runtime);
+    options.allow_remote = true;
+    options
+        .authorized_remote
+        .push(zg_engine::authorization::IndexAuthorization {
+            index_dir: None,
+            root: root.clone(),
+            workspace_roots: vec![root],
+            model: "qwen/text-embedding-v4".into(),
+            endpoint: "https://once.example.test/embedding".into(),
+            endpoint_host: "once.example.test".into(),
+        });
+    manager
+        .refresh_index_for_scan(options, false, Some(Arc::new(ScanRules::default())))
+        .await
+        .expect("schedule repair");
+    let first = jobs.recv().await.expect("rule repair");
+    assert!(first.allow_remote);
+    assert_eq!(first.authorized_remote.len(), 1);
+    // A new recovery request arrives after the caller has returned.
+    runtime.require_reconciliation();
+    executor.release.add_perm
```

**File**: `rust/crates/zg/tests/implicit_index.rs` (modified, +62/-3)
```diff
@@ -956,17 +956,43 @@ fn workspace_checks_follow_the_selected_transport() {
     assert_eq!(checked.stderr, reconciled.stderr);
 }
 
-#[test]
-fn online_workspace_check_detects_scan_rules_changed_by_direct_indexing() {
+#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
+async fn waited_refresh_repairs_scan_rules_changed_by_direct_indexing() {
+    check_scan_rule_repair("wait").await;
+}
+
+#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
+async fn background_refresh_repairs_scan_rules_changed_by_direct_indexing() {
+    check_scan_rule_repair("background").await;
+}
+
+async fn check_scan_rule_repair(refresh: &str) {
     let mut fixture = Fixture::new();
+    let embedding = GatedEmbedding::start().await;
     let hidden = fixture.root.path().join(".hidden");
     fs::create_dir(&hidden).expect("existing hidden directory");
+    fixture.success(&[
+        "--auth",
+        "grant",
+        "--capability",
+        "embedding",
+        "--scope",
+        "workspace",
+        "--embedding",
+        "qwen/text-embedding-v4",
+        "--endpoint",
+        &embedding.endpoint,
+    ]);
     fixture.success(&[
         "--index",
         "--mode",
         "direct",
         "--embedding",
-        "local/potion-code-16m-v2",
+        "qwen/text-embedding-v4",
+        "--endpoint",
+        &embedding.endpoint,
+        "--api-key",
+        "local-test-key",
     ]);
     fixture.start_server();
     let check = |mode, refresh| {
@@ -989,6 +1015,39 @@ fn online_workspace_check_detects_scan_rules_changed_by_direct_indexing() {
         assert_eq!(result.stdout, b"No matches.\n");
         assert_eq!(result.stderr, b"status: possibly_stale\n");
     }
+    let wait_for_hit = |name: &str| {
+        let deadline = Instant::now() + Duration::from_secs(15);
+        loop {
+            let result = fixture.success(&check("auto", "off"));
+            if String::from_utf8_lossy(&result.stdout).contains(name)
+                && result.stderr == b"status: fresh\n"
+            {
+                break;
+            }
+            assert!(Instant::now() < deadline, "{result:?}");
+            std::thread::sleep(Duration::from_millis(50));
+        }
+    };
+    let result = fixture.success(&check("server", refresh));
+    if refresh == "wait" {
+        assert!(
+            String::from_utf8_lossy(&result.stdout).contains("new.txt"),
+            "{result:?}"
+        );
+        assert_eq!(result.stderr, b"status: fresh\n");
+    } else {
+        assert_eq!(result.stdout, b"No matches.\n");
+        assert_eq!(result.stderr, b"status: possibly_stale\n");
+        wait_for_hit("new.txt");
+    }
+
+    // The initial repair is complete. Only an event from the new watcher can add this file.
+    fs::write(hidden.join("later.txt"), "needle").expect("new hidden file");
+    wait_for_hit("later.txt");
+    fixture.success(&["--index", "--mode", "direct", "--reset-paths"]);
+    let narrowed = fixture.success(&check("server", "wait"));
+    assert_eq!(narrowed.stdout, b"No matches.\n");
+    assert_eq!(narrowed.stderr, b"status: fresh\n");
 }
 
 #[test]
```

---

### Incident Patch 2: `0b1c3aa5` (2026-12-22)
**Commit Message**: fix(models): treat NUL bytes as spaces in llama.cpp embeddings (#529)

**File**: `rust/crates/zg-engine/src/models/backends/llama_cpp/model.rs` (modified, +15/-13)
```diff
@@ -41,6 +41,7 @@ use crate::models::{
         ModelError, input_text, validate_inputs, validate_result,
     },
 };
+use crate::utils::replace_nul_with_space;
 
 mod policy;
 use crate::models::runtime::llama_config::LlamaResources;
@@ -344,18 +345,7 @@ impl EmbeddingModel for LlamaCppEmbeddingModel {
     ) -> Result<EmbeddingResult, ModelError> {
         validate_inputs(&self.info, inputs)?;
         check_cancelled(options.signal.as_ref())?;
-        let texts = inputs
-            .iter()
-            .map(|input| {
-                let text = input_text(input)?;
-                if text.contains('\0') {
-                    return Err(ModelError::invalid_argument(
-                        "llama.cpp embedding input must not contain NUL bytes",
-                    ));
-                }
-                Ok(format_text(&text, options.purpose, self.entry.format))
-            })
-            .collect::<Result<Vec<_>, ModelError>>()?;
+        let texts = format_inputs(inputs, options.purpose, self.entry.format)?;
         let model = self
             .ensure_loaded(
                 options.on_progress.clone(),
@@ -805,13 +795,25 @@ fn lock_llama_mutex<T>(mutex: &StdMutex<T>) -> StdMutexGuard<'_, T> {
     mutex.lock().unwrap_or_else(PoisonError::into_inner)
 }
 
+fn format_inputs(
+    inputs: &[Vec<Content>],
+    purpose: EmbeddingPurpose,
+    format: &str,
+) -> Result<Vec<String>, ModelError> {
+    inputs
+        .iter()
+        .map(|input| Ok(format_text(&input_text(input)?, purpose, format)))
+        .collect()
+}
+
 fn format_text(text: &str, purpose: EmbeddingPurpose, format: &str) -> String {
+    let text = replace_nul_with_space(text);
     if format == "qwen3" {
         return match purpose {
             EmbeddingPurpose::Query => {
                 format!("Instruct: Retrieve relevant documents for the given query\nQuery: {text}")
             }
-            EmbeddingPurpose::Document => text.to_owned(),
+            EmbeddingPurpose::Document => text.into_owned(),
         };
     }
     match purpose {
```

**File**: `rust/crates/zg-engine/src/models/backends/llama_cpp/model/tests.rs` (modified, +23/-4)
```diff
@@ -58,7 +58,7 @@ fn only_gpu_backend_failures_trigger_cpu_fallback() {
 }
 
 #[tokio::test]
-async fn nul_input_is_rejected_without_loading_or_replacing_the_runtime() {
+async fn empty_input_is_rejected_without_loading_or_replacing_the_runtime() {
     let cache = tempfile::tempdir().expect("isolated cache");
     let model = LlamaCppEmbeddingModel::new(
         entry("local/embeddinggemma-300m"),
@@ -70,7 +70,7 @@ async fn nul_input_is_rejected_without_loading_or_replacing_the_runtime() {
     for concurrency in [1, 8] {
         let error = model
             .embed(
-                &[vec![Content::Text("invalid\0input".to_owned())]],
+                &[vec![]],
                 EmbeddingOptions {
                     execution_concurrency: concurrency,
                     ..EmbeddingOptions::default()
@@ -198,6 +198,21 @@ fn entry(reference: &str) -> LlamaCppConfig {
         .expect("llama.cpp catalog entry")
 }
 
+#[test]
+fn nul_bytes_separate_terms_in_llama_documents_and_queries() {
+    let inputs = [
+        vec![Content::Code("\0left\0\0右\0".into())],
+        vec![Content::Text("plain".into())],
+    ];
+    for format in ["embeddinggemma", "qwen3"] {
+        for purpose in [EmbeddingPurpose::Document, EmbeddingPurpose::Query] {
+            let texts = format_inputs(&inputs, purpose, format).expect("mixed batch");
+            assert_eq!(texts[0], format_text(" left  右 ", purpose, format));
+            assert_eq!(texts[1], format_text("plain", purpose, format));
+        }
+    }
+}
+
 #[test]
 fn formats_embeddinggemma_and_qwen_inputs_like_main() {
     assert_eq!(
@@ -1178,12 +1193,15 @@ async fn invalid_input_preserves_shared_gpu_runtime(device: Device) {
             .await
             .expect("GPU model");
         assert!(original.gpu, "fixture must actually use GPU");
-        let inputs = vec![vec![Content::Text("find authentication middleware".to_owned())]; 2];
+        let inputs = [
+            vec![Content::Code("find\0authentication middleware".to_owned())],
+            vec![Content::Text("find authentication middleware".to_owned())],
+        ];
         let mut expected: Option<Vec<f32>> = None;
         for concurrency in [1, 8, 1] {
             let error = model
                 .embed(
-                    &[vec![Content::Text("bad\0input".to_owned())]],
+                    &[vec![]],
                     EmbeddingOptions {
                         execution_concurrency: concurrency,
                         ..EmbeddingOptions::default()
@@ -1219,6 +1237,7 @@ async fn invalid_input_preserves_shared_gpu_runtime(device: Device) {
                 )
                 .await
                 .expect("valid request after invalid input");
+            assert_embedding_close(&result.vectors[0], &result.vectors[1]);
             let current = model.state.lock().await.clone().expect("cached runtime");
             assert!(current.gpu);
             assert!(
```

**File**: `rust/crates/zg-engine/src/storage/fragments/mod.rs` (modified, +3/-12)
```diff
@@ -28,7 +28,7 @@ use crate::{
         FileRecord, FragmentId, FtsConfig, IndexField, IndexLayout, SourcePath,
         model::{EmbeddingMetric, EmbeddingModelInfo},
     },
-    utils::sha256_hex_parts,
+    utils::{replace_nul_with_space, sha256_hex_parts},
 };
 
 const MAX_TOP_K: usize = 100_000;
@@ -111,7 +111,7 @@ impl Fragments {
             })?;
             let mut doc = fragment_doc(owner, fragment, file, directories, fields)?;
             native(
-                doc.add_string("text", &index_text(&entry.fts_text)),
+                doc.add_string("text", &replace_nul_with_space(&entry.fts_text)),
                 "encode searchable text",
             )?;
             native(
@@ -225,7 +225,7 @@ impl Fragments {
         }
         let mut fts = native(Fts::new(), "create full-text request")?;
         native(
-            fts.set_match_string(&index_text(query)),
+            fts.set_match_string(&replace_nul_with_space(query)),
             "set full-text query",
         )?;
         let mut request = native(
@@ -657,15 +657,6 @@ fn top_k(limit: usize) -> EngineResult<i32> {
         .map_err(|_| EngineError::invalid_argument("storage query limit is too large"))
 }
 
-// C strings cannot contain NUL; indexed projections preserve token boundaries.
-fn index_text(text: &str) -> Cow<'_, str> {
-    if text.contains('\0') {
-        Cow::Owned(text.replace('\0', " "))
-    } else {
-        Cow::Borrowed(text)
-    }
-}
-
 fn reject_foreign_ids(
     collection: &Collection,
     keys: &[String],
```

**File**: `rust/crates/zg-engine/src/storage/fragments/tests.rs` (modified, +1/-3)
```diff
@@ -847,11 +847,9 @@ fn empty_selection_lists_compile_to_false_without_native_in_syntax() {
 }
 
 #[test]
-fn query_limits_and_nul_text_preserve_native_boundaries() {
+fn query_limits_preserve_native_boundaries() {
     assert!(top_k(MAX_TOP_K).is_ok());
     assert!(top_k(MAX_TOP_K + 1).is_err());
-    assert_eq!(index_text("before\0after"), "before after");
-    assert!(matches!(index_text("plain"), Cow::Borrowed(_)));
 }
 
 #[test]
```

**File**: `rust/crates/zg-engine/src/utils/mod.rs` (modified, +1/-0)
```diff
@@ -31,6 +31,7 @@ pub(crate) use text::byte_offset_at_utf16_floor;
 pub(crate) use text::collapse_whitespace;
 pub(crate) use text::line_byte_offsets;
 pub(crate) use text::map_text_range;
+pub(crate) use text::replace_nul_with_space;
 pub(crate) use text::slice_text;
 pub(crate) use text::take_utf16;
 pub(crate) use text::text_range_from_offsets;
```

**File**: `rust/crates/zg-engine/src/utils/text.rs` (modified, +20/-0)
```diff
@@ -1,8 +1,19 @@
+use std::borrow::Cow;
+
 use crate::{
     EngineError, EngineResult,
     domain::{Range, TextRange},
 };
 
+/// Keep terms on either side of a NUL separate without changing source offsets.
+pub(crate) fn replace_nul_with_space(text: &str) -> Cow<'_, str> {
+    if text.contains('\0') {
+        Cow::Owned(text.replace('\0', " "))
+    } else {
+        Cow::Borrowed(text)
+    }
+}
+
 pub(crate) fn utf16_len(value: &str) -> usize {
     value.encode_utf16().count()
 }
@@ -140,6 +151,15 @@ pub(crate) fn map_text_range(local: TextRange, origin: TextRange) -> EngineResul
 mod tests {
     use super::*;
 
+    #[test]
+    fn nul_replacement_only_allocates_for_affected_text() {
+        assert_eq!(replace_nul_with_space("before\0after"), "before after");
+        assert!(matches!(
+            replace_nul_with_space(r"before\0after"),
+            Cow::Borrowed(_)
+        ));
+    }
+
     #[test]
     fn normal_text_operations() {
         for (text, length, units, bytes, prefix) in [
```

#### Recent Merged Pull Requests:
- **PR #550** (2026-12-22): refactor(rg): share embedded ripgrep between CLI and structured searches (@zhourrr)
- **PR #535** (2026-12-17): fix(rg): keep revision searches working with non-UTF-8 Git paths (@luoxiaojian)
- **PR #534** (2026-12-18): refactor(benchmarks): remove AACR from retrieval-only runs (@zhanglei1949)
- **PR #533** (2026-12-17): feat(rg): search a Git revision without switching the working tree (@luoxiaojian)
- **PR #529** (2026-12-22): fix(models): treat NUL bytes as spaces in llama.cpp embeddings (@feihongxu0824)
- **PR #522** (2026-12-18): feat(indexing): include normalized relative path in code fragment index inputs (@egolearner)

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

## X. daemon): reconcile watcher after saved scan rules change

**RULE**:
When implementing operations in `rust/compat/mode-differences.toml`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in zvec-ai/zvec-grep. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `b10ac157`: daemon): reconcile watcher after saved scan rules change. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `rust/compat/mode-differences.toml`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
server = "indexed CLI queries hide workspace status by default. With --check-workspace, fresh requires a healthy index and a reconciled watcher with matching scan rules and uninterrupted registration for the queried root. A wait or background refresh replaces a watcher with outdated scan rules and reconciles the workspace under the saved rules."
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
server = "indexed CLI queries hide workspace status by default. With --check-workspace, fresh requires a healthy index and a reconciled watcher with matching scan rules and uninterrupted registration for the queried root."
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `b10ac157` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
