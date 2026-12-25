# Domain D — Research & Knowledge Intelligence: Research & Knowledge Intelligence: zvec-ai-zvec-grep-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "zvec-ai-zvec-grep-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-25T19:09:37.075Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-zvec-ai-zvec-grep-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [zvec-ai-zvec-grep-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-25T19:09:37.075Z`  
> **Learning ID**: `LEARN-EVO-zvec-ai-zvec-grep-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain D (Research & Knowledge Intelligence)
- **Secondary Corroborating Domains**: L (Deployment & Operations Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), H (Technical Construction Intelligence), G (Architecture Intelligence), J (Search & Distribution Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence), A (Human & Need Intelligence), B (Product Intelligence)
- **Confidence Rating**: 60%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from zvec-ai-zvec-grep-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/zvec-ai-zvec-grep-learnings.md`  
> **Source**: github ([https://github.com/zvec-ai/zvec-grep](https://github.com/zvec-ai/zvec-grep))  
> **Source Version**: `00fc6507`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-24T23:42:51.500Z  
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
> **Harvest Timestamp**: 2026-12-24T23:42:51.494Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `zvec-ai/zvec-grep`
- **Description**: Local-first search across your workspace, built for humans and AI agents.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 4437 stars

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
- **Issue #542** (2026-12-24): **Report encrypted PDFs as skipped without blocking index readiness**
  *Symptoms*: ## Problem  Two encrypted Elasticsearch PDF test fixtures fail PDF extraction. ZG publishes the successful files, but the two persistent extraction failures cause `zg --index` to exit 1 and leave the workspace index unready. We hit the same two files across 13 Elasticsearch PR snapshots while preparing an AACR-Bench v2.1 index batch.  ## Reproduce  Tested with ZG 0.3.1 built from `835580fe9fa7c270f6de594f58232453a64e16a0` on Linux x86_64, direct mode, CPU, and `local/potion-code-16m-v2`.  1. Check out [Elasticsearch at `4d9b96f4ac1af0cb871f1d3b77169f9f1e83d194`](https://github.com/elastic/elasticsearch/tree/4d9b96f4ac1af0cb871f1d3b77169f9f1e83d194) in a fresh checkout. 2. From the checkout root, run the commands below. The glob limits indexing to the three PDF fixtures in the attachment processor tests.  ```sh zg --index . --mode direct --graph --embedding local/potion-code-16m-v2 --device cpu \   -g 'modules/ingest-attachment/**/sample-files/*.pdf' zg --status . --mode direct --check-ready ```  ## Actual behavior  `test.pdf` indexes successfully. The index command reports three scanned files and two failures, then exits 1. These are the original errors, with paths relative to `modules/ingest-attachment/src/test/resources/org/elasticsearch/ingest/attachment/test/sample-files/`:  ```text encrypted-with-key.pdf: prepare: Cannot extract PDF: unsupported security handler encrypted.pdf: prepare: Cannot extract PDF: password required Error: indexing completed with 2 failed files; s

- **Issue #442** (2026-11-19): **[Bug]: Python call graph leaves imported class constructor calls pending**
  *Symptoms*: ### Description  In SQLFluff, `Rule_LT09._eval` calls the imported class `FunctionalContext` as `FunctionalContext(context).segment`. A fresh graph index finds the class definition, but the constructor call remains pending and is absent from callers/callees navigation. When the name binds to that class, the call should produce a resolved `Calls` edge to the class definition. [Import](https://github.com/sqlfluff/sqlfluff/blob/db9801b7eb7fd014e765117f63ee1b0675fa9f87/src/sqlfluff/rules/layout/LT09.py#L9) · [Call site](https://github.com/sqlfluff/sqlfluff/blob/db9801b7eb7fd014e765117f63ee1b0675fa9f87/src/sqlfluff/rules/layout/LT09.py#L86-L91) · [Class definition](https://github.com/sqlfluff/sqlfluff/blob/db9801b7eb7fd014e765117f63ee1b0675fa9f87/src/sqlfluff/utils/functional/context.py#L7-L54)  ### Steps to reproduce  Set `ZG_BIN` to the absolute path of a release-built `zg` binary and run in a fresh checkout.  ```sh git clone https://github.com/sqlfluff/sqlfluff.git cd sqlfluff git checkout --detach db9801b7eb7fd014e765117f63ee1b0675fa9f87  "$ZG_BIN" --index --mode direct --graph --iglob '*.py' \   --embedding local/potion-code-16m-v2 --device cpu "$ZG_BIN" --status --check-ready --mode direct "$ZG_BIN" --callers FunctionalContext --mode direct \   --glob 'src/sqlfluff/utils/functional/context.py' ```  ### Version and diagnostics  Reproduced from a fresh Python-only graph index on macOS 27.0 arm64 with a `zg 0.3.1` release source build based on [cc3ff0fe](https://github.com/zvec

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

### Incident Patch 1: `1296b5a5` (2026-12-24)
**Commit Message**: fix(index): skip password-protected PDFs and unsupported security handlers (#565)

**File**: `rust/crates/zg-cli/tests/implicit_index.rs` (modified, +89/-0)
```diff
@@ -329,6 +329,95 @@ fn status_check_ready_keeps_direct_and_server_exit_semantics() {
     check(Some("needs update"), false);
 }
 
+// A single blank page. Only the trailer varies, keeping the xref offsets fixed.
+fn protected_pdf(handler: &str) -> String {
+    format!(
+        "%PDF-1.4\n\
+         1 0 obj\n<< /Type /Catalog /Pages 2 0 R >>\nendobj\n\
+         2 0 obj\n<< /Type /Pages /Count 1 /Kids [3 0 R] >>\nendobj\n\
+         3 0 obj\n<< /Type /Page /Parent 2 0 R /MediaBox [0 0 100 100] >>\nendobj\n\
+         xref\n0 4\n0000000000 65535 f \n0000000009 00000 n \n\
+         0000000058 00000 n \n0000000115 00000 n \n\
+         trailer\n<< /Size 4 /Root 1 0 R /ID [<00><00>] /Encrypt << {handler} >> >>\n\
+         startxref\n186\n%%EOF\n"
+    )
+}
+
+#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
+async fn encrypted_pdfs_are_skipped_without_blocking_readiness() {
+    let embedding = GatedEmbedding::start().await;
+    for mode in ["direct", "server"] {
+        let mut fixture = Fixture::new();
+        let root = fixture.root.path();
+        fs::write(root.join("good.txt"), "searchable orchard").expect("text fixture");
+        fs::write(
+            root.join("password.pdf"),
+            protected_pdf(
+                "/Filter /Standard /V 1 /R 2 /P -4 \
+                 /U (00000000000000000000000000000000) /O (00000000000000000000000000000000)",
+            ),
+        )
+        .expect("password fixture");
+        fs::write(root.join("key.pdf"), protected_pdf("/Filter /Unsupported"))
+            .expect("security handler fixture");
+        if mode == "server" {
+            fixture.start_server();
+        }
+        let index = || {
+            let output = fixture.success(&[
+                "--index",
+                "--mode",
+                mode,
+                "--debug",
+                "--embedding",
+                "qwen/text-embedding-v4",
+                "--endpoint",
+                &embedding.endpoint,
+                "--allow-remote",
+                "--api-key",
+                "local-test-key",
+            ]);
+            let stderr = String::from_utf8(output.stderr).expect("index output");
+            let diagnostics = stderr
+                .lines()
+                .find_map(|line| line.strip_prefix("Index diagnostics: "))
+                .expect("index diagnostics");
+            let result =
+                serde_json::from_str::<serde_json::Value>(diagnostics).expect("index JSON");
+            (result, stderr)
+        };
+        let (first, stderr) = index();
+        assert_eq!(first["files_failed"], 0, "{mode}: {first}");
+        let skips = first["skipped"].as_array().expect("skip samples");
+        assert_eq!(skips.len(), 2, "{first}");
+        for (path, reason, message) in [
+            ("password.pdf", "pdf_password_required", "password required"),
+            (
+                "key.pdf",
+                "pdf_unsupported_security_handler",
+                "unsupported security handler",
+            ),
+        ] {
+            assert!(
+                stderr.contains(&format!("Warning: {path}: skipped PDF: {message}")),
+                "{mode}: {stderr}"
+            );
+            assert_eq!(first["skipped_counts"][reason], 1, "{first}");
+            assert!(skips.iter().any(|file| {
+                file["path"].as_str().is_some_and(|p| p.ends_with(path)) && file["reason"] == reason
+            }));
+        }
+        let status = fixture.status_after_index(mode);
+        assert_ready_coverage(&String::from_utf8_lossy(&status.stdout));
+        let hit = fixture.success(&["--mode", mode, "--fts", "orchard", "--refresh", "off"]);
+        assert!(String::from_utf8_lossy(&hit.stdout).contains("good.txt"));
+        let (again, stderr) = index();
+        assert_eq!(again["files_unchanged"], 3, "{again}");
+        assert_eq!(again["skipped"], json!([]), "{again}");
+        assert!(!stderr.contains("skipped PDF"), "{mode}: {stderr}");
+    }
+}
+
 fn with_closed_stdout(mut command: Command) -> Output {
     let (reader, writer) = std::io::pipe().expect("stdout pipe");
     drop(reader);
```

**File**: `rust/crates/zg-engine/src/api/index.rs` (modified, +3/-2)
```diff
@@ -865,8 +865,7 @@ pub mod result {
         pub entities_created: usize,
         pub duration_micros: u64,
         pub timings: Vec<TimingEntry>,
-        /// Bounded samples of paths whose content holds no indexable text,
-        /// covering both scan-time rejects and preparation-time decode failures.
+        /// Bounded samples of files skipped during scanning or source preparation.
         pub skipped: Vec<SkippedFile>,
         /// Full skip counts, independent of the bounded diagnostic samples.
         #[serde(default)]
@@ -889,6 +888,8 @@ pub mod result {
         Unsupported,
         /// The bytes hold binary content rather than text.
         Binary,
+        PdfPasswordRequired,
+        PdfUnsupportedSecurityHandler,
     }
 
     #[derive(Clone, Debug, Deserialize, Eq, PartialEq, Serialize)]
```

**File**: `rust/crates/zg-engine/src/extraction/extractors/pdf/README.md` (modified, +4/-2)
```diff
@@ -35,8 +35,10 @@ dimensions by page without exposing internal block identifiers.
 
 PP-S loading or inference failures and page-rendering failures warn and fall
 back to native text. Invalid predictions are discarded before text filtering.
-PDFium is still required for native parsing. A file commits its complete
-extraction or fails; other files continue indexing.
+PDFium is still required for native parsing. If it reports a required password
+or an unsupported security handler, indexing skips the PDF and reports its
+path and reason. The skip does not block index readiness. Other parsing errors
+still fail the file, and indexing continues with the remaining files.
 
 See [native builds](../../../../../../docs/development/building.md#native-runtime-downloads-and-overrides)
 for PDFium preparation and [validation](../../../../../../docs/development/validation.md)
```

**File**: `rust/crates/zg-engine/src/extraction/extractors/pdf/render.rs` (modified, +6/-1)
```diff
@@ -14,6 +14,7 @@ use std::{
 };
 use tokio::sync::mpsc::Sender;
 use tokio_util::sync::CancellationToken;
+use zg_pdfium::PdfiumError;
 
 pub(super) struct RenderedPage {
     pub page: Page,
@@ -46,7 +47,11 @@ fn with_native_pages<T>(
     check(signal)?;
     let document = library
         .load_document_from_bytes(bytes, None)
-        .map_err(document_error)?;
+        .map_err(|error| match error {
+            PdfiumError::PasswordRequired => PdfExtractionError::PasswordRequired,
+            PdfiumError::UnsupportedSecurity => PdfExtractionError::UnsupportedSecurityHandler,
+            other => document_error(other),
+        })?;
     let outline = stages::outline(&document);
     let extracted = stages::extract(&document, &parser.extract_request(None, usize::MAX))
         .map_err(document_error)?;
```

**File**: `rust/crates/zg-engine/src/extraction/extractors/pdf/service.rs` (modified, +2/-18)
```diff
@@ -13,6 +13,8 @@ use tokio_util::sync::CancellationToken;
 
 #[derive(Debug)]
 pub(crate) enum PdfExtractionError {
+    PasswordRequired,
+    UnsupportedSecurityHandler,
     Document(EngineError),
     Runtime(EngineError),
 }
@@ -21,24 +23,6 @@ impl From<EngineError> for PdfExtractionError {
         Self::Document(e)
     }
 }
-impl PdfExtractionError {
-    pub(crate) fn should_abort(&self) -> bool {
-        match self {
-            Self::Document(e) | Self::Runtime(e) => e.code() == EngineError::CANCELLED,
-        }
-    }
-    pub(crate) fn disables_pdf(&self) -> bool {
-        match self {
-            Self::Runtime(_) => !self.should_abort(),
-            Self::Document(_) => false,
-        }
-    }
-    pub(crate) fn into_engine_error(self) -> EngineError {
-        match self {
-            Self::Document(e) | Self::Runtime(e) => e,
-        }
-    }
-}
 
 #[async_trait]
 pub(crate) trait PdfExtractionPort: Send + Sync {
```

**File**: `rust/crates/zg-engine/src/extraction/extractors/pdf/tests.rs` (modified, +8/-13)
```diff
@@ -16,13 +16,10 @@ async fn pdf_conversion_honors_cancellation_before_native_work() {
             None,
         )
         .await;
-    assert_eq!(
-        result
-            .expect_err("expected failure")
-            .into_engine_error()
-            .code(),
-        EngineError::CANCELLED
-    );
+    assert!(matches!(
+        result,
+        Err(PdfExtractionError::Document(error)) if error.code() == EngineError::CANCELLED
+    ));
     assert_eq!(models.snapshot().cached_runtimes, 0);
 }
 
@@ -39,12 +36,10 @@ async fn pdf_corruption_does_not_download_or_load_models() {
             None,
         )
         .await;
-    let error = result.expect_err("expected failure");
-    assert!(!error.should_abort());
-    assert_eq!(
-        error.into_engine_error().code(),
-        EngineError::INVALID_ARGUMENT
-    );
+    assert!(matches!(
+        result,
+        Err(PdfExtractionError::Document(error)) if error.code() == EngineError::INVALID_ARGUMENT
+    ));
     assert_eq!(models.snapshot().cached_runtimes, 0);
 }
 
```

**File**: `rust/crates/zg-engine/src/extraction/mod.rs` (modified, +1/-0)
```diff
@@ -14,6 +14,7 @@ mod types;
 pub(crate) use service::ExtractionOperation;
 pub(crate) use service::ExtractionRequest;
 pub(crate) use service::ExtractionService;
+pub(crate) use service::Preparation;
 pub(crate) use service::preview_fragments;
 pub(crate) use service::supports;
 
```

**File**: `rust/crates/zg-engine/src/extraction/service/mod.rs` (modified, +50/-25)
```diff
@@ -9,6 +9,7 @@ use super::{
 };
 use crate::{
     EngineError, ErrorReport,
+    api::index::result::SkippedFileReason,
     domain::{FileCategory, FileFormat, ImageContent, SourcePath, model::ModelProgress},
     models::{LayoutModelConfig, ModelRuntimeManager},
     utils::{DecodeFailure, decode_index_text},
@@ -29,16 +30,22 @@ pub(crate) fn preview_fragments(
     bytes: Vec<u8>,
     signal: &CancellationToken,
 ) -> Result<Vec<super::ExtractedEntity>, EngineError> {
-    let source = match source_kind(formats) {
+    let prepared = match source_kind(formats) {
         Some(SourceKind::Text) => prepare_text(path, formats, bytes)?,
         Some(SourceKind::Image) => prepare_image(bytes)?,
-        Some(SourceKind::Pdf) => Some(PreparedSource::Pdf(
-            super::extractors::pdf::native_text(&bytes, signal)
-                .map_err(PdfExtractionError::into_engine_error)?,
-        )),
-        None => None,
+        Some(SourceKind::Pdf) => match super::extractors::pdf::native_text(&bytes, signal) {
+            Ok(pdf) => Preparation::Ready(PreparedSource::Pdf(pdf)),
+            Err(
+                PdfExtractionError::PasswordRequired
+                | PdfExtractionError::UnsupportedSecurityHandler,
+            ) => return Ok(Vec::new()),
+            Err(PdfExtractionError::Document(error) | PdfExtractionError::Runtime(error)) => {
+                return Err(error);
+            }
+        },
+        None => return Ok(Vec::new()),
     };
-    let Some(source) = source else {
+    let Preparation::Ready(source) = prepared else {
         return Ok(Vec::new());
     };
     Ok(source
@@ -89,13 +96,16 @@ pub(crate) struct ExtractionOperation<'a> {
     warnings: Vec<String>,
 }
 
+pub(crate) enum Preparation {
+    Ready(PreparedSource),
+    Skipped(SkippedFileReason),
+}
+
 impl ExtractionOperation<'_> {
-    /// Prepares a source for extraction. Returns `Ok(None)` for binary content
-    /// at a text-typed path or for an empty or unsupported image.
     pub(crate) async fn prepare(
         &mut self,
         request: ExtractionRequest<'_>,
-    ) -> Result<Option<PreparedSource>, EngineError> {
+    ) -> Result<Preparation, EngineError> {
         let ExtractionRequest {
             path,
             formats,
@@ -120,10 +130,7 @@ impl ExtractionOperation<'_> {
             SourceKind::Image => {
                 super::image::run_image_task(Some(signal), move || prepare_image(bytes)).await
             }
-            SourceKind::Pdf => self
-                .prepare_pdf(path, bytes, signal, on_progress)
-                .await
-                .map(Some),
+            SourceKind::Pdf => self.prepare_pdf(path, bytes, signal, on_progress).await,
         }
     }
 
@@ -137,18 +144,33 @@ impl ExtractionOperation<'_> {
         bytes: Vec<u8>,
         signal: CancellationToken,
         on_progress: Option<Arc<dyn Fn(ModelProgress) + Send + Sync>>,
-    ) -> Result<PreparedSource, EngineError> {
+    ) -> Result<Preparation, EngineError> {
         let mut pdf = match self
             .service
             .pdf
             .convert(path, bytes, signal, on_progress)
             .await
         {
             Ok(pdf) => pdf,
-            Err(error) => {
-                let disables_pdf = error.disables_pdf();
-                let error = error.into_engine_error();
-                if disables_pdf {
+            Err(PdfExtractionError::PasswordRequired) => {
+                self.record_warning(format!(
+                    "{}: skipped PDF: password required",
+                    path.display()
+                ));
+                return Ok(Preparation::Skipped(SkippedFileReason::PdfPasswordRequired));
+            }
+            Err(PdfExtractionError::UnsupportedSecurityHandler) => {
+                self.record_warning(format!(
+                    "{}: skipped PDF: unsupported security handler",
+                    path.display()
+                ));
+                return Ok(Preparation::Skipped(
+                    SkippedFileReason::PdfUnsupportedSecurityHandler,
+                ));
+            }
+            Err(PdfExtractionError::Document(error)) => return Err(error),
+            Err(PdfExtractionError::Runtime(error)) => {
+                if error.code() != EngineError::CANCELLED {
                     self.failed.insert(SourceKind::Pdf, error.report());
                 }
                 return Err(error);
@@ -163,7 +185,7 @@ impl ExtractionOperation<'_> {
                 path.display()
             ));
         }
-        Ok(PreparedSource::Pdf(pdf))
+        Ok(Preparation::Ready(PreparedSource::Pdf(pdf)))
     }
 
     fn record_warning(&mut self, warning: String) {
@@ -230,19 +252,22 @@ fn prepare_text(
     path: &SourcePath,
     formats: &[FileFormat],
     bytes: Vec<u8>,
-) -> Result<Option<PreparedSource>, EngineError> {
+) -> Result<Preparation, EngineError> {
     match decode_index_text(formats, bytes) {
-        Ok(text) => Ok(Some(PreparedSourc
```

---

### Incident Patch 2: `0662cf64` (2026-12-23)
**Commit Message**: fix(cli): preserve user edits when updating integrations (#525)

* fix(cli): publish guidance only after MCP configuration succeeds

* fix(cli): stage integration updates and preserve concurrent saves

* fix(cli): recheck shared dependencies and isolate optional cleanup

* fix(cli): keep integration files visible on fallback filesystems

* fix(cli): recognize unsupported rename flags on macOS

* fix(cli): skip redundant chmod and close directory handles before cleanup

**File**: `rust/Cargo.lock` (modified, +2/-0)
```diff
@@ -6793,6 +6793,7 @@ dependencies = [
  "llama-cpp-sys-2",
  "ripgrep",
  "rustix",
+ "same-file",
  "serde",
  "serde_json",
  "sha2 0.11.0",
@@ -6806,6 +6807,7 @@ dependencies = [
  "unicode-width",
  "uuid",
  "winapi-util",
+ "windows-sys 0.61.2",
  "zg-app",
  "zg-daemon",
  "zg-daemon-protocol",
```

**File**: `rust/crates/zg-cli/Cargo.toml` (modified, +6/-2)
```diff
@@ -23,10 +23,12 @@ llama-cpp-sys-2 = { workspace = true, optional = true }
 clap.workspace = true
 crossterm = { workspace = true, features = ["bracketed-paste"] }
 ripgrep.workspace = true
+same-file.workspace = true
 serde = { workspace = true, features = ["derive"] }
 # Configuration objects can contain first-match rules whose order must survive edits.
 serde_json = { workspace = true, features = ["preserve_order"] }
 sha2.workspace = true
+tempfile.workspace = true
 thiserror.workspace = true
 tokio = { workspace = true, features = ["rt-multi-thread", "signal", "process"] }
 tokio-util.workspace = true
@@ -42,8 +44,11 @@ zg-engine = { path = "../zg-engine" }
 zvec-rust.workspace = true
 
 [target.'cfg(windows)'.dependencies]
-tempfile.workspace = true
 winapi-util = "0.1.11"
+windows-sys = { version = "0.61.2", features = ["Win32_Storage_FileSystem"] }
+
+[target.'cfg(unix)'.dependencies]
+rustix = { version = "1.1", features = ["fs"] }
 
 [build-dependencies]
 cc = "1.4.4"
@@ -54,7 +59,6 @@ tempfile.workspace = true
 zvec-rust-build.workspace = true
 
 [dev-dependencies]
-tempfile.workspace = true
 unicode-width = { workspace = true, features = ["cjk"] }
 zg-testkit = { path = "../zg-testkit" }
 
```

**File**: `rust/crates/zg-cli/src/install.rs` (modified, +407/-418)
```diff
@@ -13,7 +13,6 @@ use crossterm::{
 };
 use serde_json::{Map, Value, json};
 use thiserror::Error;
-use uuid::Uuid;
 
 use crate::{
     ColorMode, InstallArgs, McpInstallTransport, McpToolset, MessageKind, UninstallArgs,
@@ -22,7 +21,10 @@ use crate::{
 };
 
 mod antigravity;
+mod file_plan;
 mod upgrade;
+
+use file_plan::{FileUpdatePlan, Kind};
 pub use upgrade::{
     IntegrationLaunch, IntegrationUpgradeEntry, IntegrationUpgradeEntryKind,
     IntegrationUpgradeReport, IntegrationUpgradeSummary, execute_upgrade_installed,
@@ -85,12 +87,15 @@ impl InstallOutcome {
     /// Returns an error when the guidance file cannot be updated.
     pub fn compact_claude_guidance(&self) -> Result<(), InstallError> {
         if let Some(path) = &self.claude_guidance {
-            write_claude_guidance(
+            let mut plan = FileUpdatePlan::default();
+            write_guidance(
+                &mut plan,
                 path,
                 &format!(
                     "{GUIDANCE_START}\n## zvec-grep\n\nFollow the connected zvec-grep MCP server instructions and the zvec_grep_search tool description for workspace retrieval, search routing, and index lifecycle.\n{GUIDANCE_END}"
                 ),
             )?;
+            plan.commit()?;
         }
         Ok(())
     }
@@ -231,8 +236,16 @@ pub fn execute_install(args: &InstallArgs) -> Result<InstallOutcome, InstallErro
     };
 
     writeln!(crate::stdout(), "Installing integrations\n")?;
+    let mut plan = FileUpdatePlan::default();
+    let mut results = Vec::new();
     for agent in &agents {
-        let result = install_agent(*agent, &options)?;
+        results.push(install_agent(&mut plan, *agent, &options)?);
+    }
+    plan.commit()?;
+    for (agent, result) in agents.iter().zip(results) {
+        if let Some(warning) = result.warning {
+            install_warning(&warning);
+        }
         write_installed(
             &mut crate::stdout(),
             agent.label(),
@@ -274,8 +287,12 @@ pub fn execute_uninstall(args: &UninstallArgs) -> Result<(), InstallError> {
 
     writeln!(crate::stdout(), "Removing integrations\n")?;
     let theme = install_theme();
+    let mut plan = FileUpdatePlan::default();
+    for agent in &agents {
+        uninstall_agent(&mut plan, *agent)?;
+    }
+    plan.commit()?;
     for agent in agents {
-        uninstall_agent(agent)?;
         writeln!(
             crate::stdout(),
             "{} {} removed",
@@ -771,46 +788,52 @@ fn qoder_ide_windows_candidates(
 
 #[derive(Default)]
 struct AgentInstallResult {
+    warning: Option<String>,
     config_path: Option<PathBuf>,
     config_note: Option<String>,
 }
 
-fn install_agent(agent: Agent, options: &AgentOptions) -> Result<AgentInstallResult, InstallError> {
+fn install_agent(
+    plan: &mut FileUpdatePlan,
+    agent: Agent,
+    options: &AgentOptions,
+) -> Result<AgentInstallResult, InstallError> {
     match agent {
-        Agent::Claude => install_claude(options),
-        Agent::Codex => install_codex(options),
-        Agent::OpenCode => return install_opencode(options),
-        Agent::Cursor => install_cursor(options),
-        Agent::Qwen => install_qwen(options),
-        Agent::Qoder => install_qoder(options),
+        Agent::Claude => install_claude(plan, options),
+        Agent::Codex => install_codex(plan, options),
+        Agent::OpenCode => return install_opencode(plan, options),
+        Agent::Cursor => install_cursor(plan, options),
+        Agent::Qwen => return install_qwen(plan, options),
+        Agent::Qoder => return install_qoder(plan, options),
         Agent::Copilot => {
-            install_copilot(options)?;
+            install_copilot(plan, options)?;
             return Ok(AgentInstallResult {
+                warning: None,
                 config_path: Some(copilot_config_path()),
                 config_note: None,
             });
         }
-        Agent::VsCode => return install_vscode(options),
-        Agent::Grok => return install_grok(options),
-        Agent::Pi => return install_pi(options),
-        Agent::Antigravity => return antigravity::install(options),
+        Agent::VsCode => return install_vscode(plan, options),
+        Agent::Grok => return install_grok(plan, options),
+        Agent::Pi => return install_pi(plan, options),
+        Agent::Antigravity => return antigravity::install(plan, options),
     }?;
     Ok(AgentInstallResult::default())
 }
 
-fn uninstall_agent(agent: Agent) -> Result<(), InstallError> {
+fn uninstall_agent(plan: &mut FileUpdatePlan, agent: Agent) -> Result<(), InstallError> {
     match agent {
-        Agent::Claude => uninstall_claude(),
-        Agent::Codex => uninstall_codex(),
-        Agent::OpenCode => uninstall_opencode(),
-        Agent::Cursor => uninstall_cursor(),
-        Agent::Qwen => uninstall_qwen(),
-        Agent::Qoder => uninstall_qoder(),
-        Agent::Copilot => uninstall_copilot(),
-        Agent::VsCode => uninstall_vscode
```

**File**: `rust/crates/zg-cli/src/install/antigravity.rs` (modified, +102/-46)
```diff
@@ -1,16 +1,11 @@
-use std::{
-    collections::HashSet,
-    fs, io,
-    path::{Path, PathBuf},
-};
+use std::path::{Path, PathBuf};
 
 use serde_json::{Map, Value, json};
 
 use super::{
-    AgentInstallResult, AgentOptions, InstallError, McpInstallTransport, atomic_write,
+    AgentInstallResult, AgentOptions, FileUpdatePlan, InstallError, Kind, McpInstallTransport,
     ensure_newline, guidance_body, home_dir, jsonc_remove_path, jsonc_set_path, object_field_mut,
-    parse_jsonc_object_options, read_if_exists, remove_jsonc_container, resolve_atomic_target,
-    resolve_server_url, stdio_args,
+    parse_jsonc_object_options, remove_jsonc_container, resolve_server_url, stdio_args,
 };
 
 const MANAGED_KEY: &str = "x-zvec-grep-managed";
@@ -25,23 +20,32 @@ fn is_managed(server: &Value) -> bool {
     server.get(MANAGED_KEY).and_then(Value::as_bool) == Some(true)
 }
 
-pub(super) fn install(options: &AgentOptions) -> Result<AgentInstallResult, InstallError> {
+pub(super) fn install(
+    plan: &mut FileUpdatePlan,
+    options: &AgentOptions,
+) -> Result<AgentInstallResult, InstallError> {
     let path = config_path();
     let body = guidance_body(
         "",
         false,
         "\nUse the tool names below with `call_mcp_tool` on the `zvec_grep` server when tools are lazy-loaded.\n",
     );
     let block = format!("{GUIDANCE_START}\n{body}\n{GUIDANCE_END}");
-    update_files(Some(&block), || install_server(&path, options))?;
+    plan_guidance(plan, &home_dir().join(".gemini/AGENTS.md"), Some(&block))?;
+    install_server(plan, &path, options)?;
     Ok(AgentInstallResult {
+        warning: None,
         config_path: Some(path),
         config_note: None,
     })
 }
 
-fn install_server(path: &Path, options: &AgentOptions) -> Result<(), InstallError> {
-    let source = read_if_exists(path)?;
+fn install_server(
+    plan: &mut FileUpdatePlan,
+    path: &Path,
+    options: &AgentOptions,
+) -> Result<(), InstallError> {
+    let source = plan.read(path, Kind::Config)?;
     let source = if source.trim().is_empty() {
         "{}\n"
     } else {
@@ -75,7 +79,7 @@ fn install_server(path: &Path, options: &AgentOptions) -> Result<(), InstallErro
     }
     if next != source {
         parse_jsonc_object_options(path, &next, "Antigravity", true)?;
-        atomic_write(path, &ensure_newline(next))?;
+        plan.write(path, Kind::Config, ensure_newline(next))?;
     }
     Ok(())
 }
@@ -112,48 +116,34 @@ fn server_settings(
     Ok(server)
 }
 
-pub(super) fn uninstall() -> Result<(), InstallError> {
-    update_files(None, || {
-        remove_jsonc_container(
-            &config_path(),
-            "Antigravity",
-            is_managed,
-            "mcpServers",
-            true,
-        )
-    })
+pub(super) fn uninstall(plan: &mut FileUpdatePlan) -> Result<(), InstallError> {
+    plan_guidance(plan, &home_dir().join(".gemini/AGENTS.md"), None)?;
+    remove_jsonc_container(
+        plan,
+        &config_path(),
+        "Antigravity",
+        is_managed,
+        "mcpServers",
+        true,
+    )
 }
 
-fn update_files(
+fn plan_guidance(
+    plan: &mut FileUpdatePlan,
+    path: &Path,
     block: Option<&str>,
-    write_config: impl FnOnce() -> Result<(), InstallError>,
 ) -> Result<(), InstallError> {
-    let path = resolve_atomic_target(&home_dir().join(".gemini/AGENTS.md"), &mut HashSet::new())?;
-    let original = match fs::read_to_string(&path) {
-        Ok(source) => Some(source),
-        Err(err) if err.kind() == io::ErrorKind::NotFound => None,
-        Err(err) => return Err(err.into()),
-    };
-    let source = original.as_deref().unwrap_or_default();
-    let next = updated_guidance(source, block).ok_or_else(|| {
+    let source = plan.read(path, Kind::Guidance)?;
+    let next = updated_guidance(&source, block).ok_or_else(|| {
         InstallError::Message(format!(
             "Unpaired zvec-grep guidance markers in {}",
             path.display()
         ))
     })?;
-    if next == source {
-        return write_config();
-    }
-    atomic_write(&path, &next)?;
-    if let Err(err) = write_config() {
-        // Restore only our own write if another process edited the rules in the meantime.
-        if read_if_exists(&path)? == next {
-            match original {
-                Some(original) => atomic_write(&path, &original)?,
-                None => fs::remove_file(&path)?,
-            }
-        }
-        return Err(err);
+    // Keep guidance private until the config succeeds. A failed config must never
+    // require restoring or deleting a path that an editor could have replaced.
+    if next != source {
+        plan.write(path, Kind::Guidance, next)?;
     }
     Ok(())
 }
@@ -184,3 +174,69 @@ fn updated_guidance(source: &str, block: Option<&str>) -> Option<String> {
     }
     (!inside).then_some(result)
 }
+
+#[cfg(test)]
+mod tests {
+    use super::*;
+    use std::fs;
+
+    #[test]
+    fn failed_config_never_publishes_guid
```

**File**: `rust/crates/zg-cli/src/install/file_plan.rs` (added, +973/-0)
```diff
@@ -0,0 +1,973 @@
+//! Collect edits before publishing any configuration, then publish guidance last.
+use std::{
+    collections::HashSet,
+    fs::{self, File, Permissions},
+    io::{self, Read, Write},
+    path::{Path, PathBuf},
+};
+
+use same_file::Handle;
+use tempfile::TempPath;
+use uuid::Uuid;
+
+use super::{InstallError, install_warning, resolve_atomic_target};
+
+#[cfg(unix)]
+mod portable;
+
+#[derive(Default)]
+pub(super) struct FileUpdatePlan {
+    files: Vec<PlannedFile>,
+}
+
+struct PlannedFile {
+    paths: Vec<PathBuf>,
+    target: PathBuf,
+    original: Option<Snapshot>,
+    kind: Kind,
+    change: Option<Change>,
+}
+
+struct Snapshot {
+    handle: Handle,
+    permissions: Permissions,
+    text: String,
+}
+
+#[derive(Clone, Copy, PartialEq, Eq)]
+pub(super) enum Kind {
+    Config,
+    Guidance,
+    OptionalGuidance,
+}
+
+enum Change {
+    Write(String),
+    Remove,
+}
+
+enum StagedChange {
+    Write(TempPath),
+    Remove,
+}
+
+#[derive(Default)]
+struct CreatedDirs(Vec<(PathBuf, Handle)>);
+
+impl CreatedDirs {
+    fn ensure(&mut self, path: &Path) -> io::Result<()> {
+        if path.is_dir() {
+            return Ok(());
+        }
+        if let Some(parent) = path.parent() {
+            self.ensure(parent)?;
+        }
+        match fs::create_dir(path) {
+            Ok(()) => self.0.push((path.to_owned(), Handle::from_path(path)?)),
+            Err(err) if err.kind() == io::ErrorKind::AlreadyExists && path.is_dir() => {}
+            Err(err) => return Err(err),
+        }
+        Ok(())
+    }
+}
+
+impl Drop for CreatedDirs {
+    fn drop(&mut self) {
+        // Never recurse or remove directories another process replaced or populated.
+        while let Some((path, original)) = self.0.pop() {
+            if Handle::from_path(&path).is_ok_and(|current| current == original) {
+                drop(original);
+                let _ = fs::remove_dir(path);
+            }
+        }
+    }
+}
+
+struct PreparedPlan<'a> {
+    pending: Vec<(&'a PlannedFile, StagedChange)>,
+    dependencies: Vec<&'a PlannedFile>,
+    // Drop staged files before attempting to remove empty directories.
+    _directories: CreatedDirs,
+}
+
+impl FileUpdatePlan {
+    pub(super) fn read(&mut self, path: &Path, kind: Kind) -> Result<String, InstallError> {
+        let file = self.entry(path, kind)?;
+        Ok(match &file.change {
+            Some(Change::Write(text)) => text.clone(),
+            Some(Change::Remove) => String::new(),
+            None => file
+                .original
+                .as_ref()
+                .map(|s| s.text.clone())
+                .unwrap_or_default(),
+        })
+    }
+
+    pub(super) fn write(
+        &mut self,
+        path: &Path,
+        kind: Kind,
+        text: String,
+    ) -> Result<(), InstallError> {
+        self.entry(path, kind)?.change = Some(Change::Write(text));
+        Ok(())
+    }
+
+    // Only for dedicated, fully managed files. Never unlink a symlink or its referent.
+    pub(super) fn delete_guidance(&mut self, path: &Path) -> Result<(), InstallError> {
+        let file = self.entry(path, Kind::Guidance)?;
+        file.change = Some(if fs::symlink_metadata(path)?.is_symlink() {
+            Change::Write(String::new())
+        } else {
+            Change::Remove
+        });
+        Ok(())
+    }
+
+    fn entry(&mut self, path: &Path, kind: Kind) -> Result<&mut PlannedFile, InstallError> {
+        if let Some(index) = self
+            .files
+            .iter()
+            .position(|file| file.paths.iter().any(|p| p == path))
+        {
+            return self.files[index].require_kind(kind);
+        }
+        let target = resolve_target(path).map_err(|err| {
+            InstallError::Message(format!("Cannot resolve {}: {err}", path.display()))
+        })?;
+        if let Some(index) = self.files.iter().position(|file| file.target == target) {
+            let file = self.files[index].require_kind(kind)?;
+            file.paths.push(path.to_owned());
+            return Ok(file);
+        }
+        let original = Snapshot::read(&target).map_err(|err| {
+            InstallError::Message(format!("Cannot read {}: {err}", path.display()))
+        })?;
+        for file in &self.files {
+            if let (Some(old), Some(new)) = (&file.original, &original)
+                && old.handle == new.handle
+            {
+                return Err(InstallError::Message(format!(
+                    "Conflicting file aliases: {} and {}",
+                    file.target.display(),
+                    path.display()
+                )));
+            }
+            #[cfg(any(windows, target_os = "macos"))]
+            if original.is_none()
+                && file.original.is_none()
+                && file
+                    .target
+                    .as_os_str()
+                    .eq_ignore_ascii_case(target.as_os_str())
+            {
+                return Err(InstallError
```

**File**: `rust/crates/zg-cli/src/install/file_plan/portable.rs` (added, +238/-0)
```diff
@@ -0,0 +1,238 @@
+//! Unix filesystems can support ordinary rename without supporting rename flags.
+use std::{
+    fs::{self, File, OpenOptions},
+    io,
+    os::unix::fs::OpenOptionsExt,
+    path::Path,
+};
+
+use rustix::io::Errno;
+use tempfile::TempPath;
+use uuid::Uuid;
+
+use super::{InstallError, PlannedFile, Snapshot, StagedChange};
+
+pub(super) fn unsupported(error: &io::Error) -> bool {
+    // Darwin assigns different error numbers to ENOTSUP and EOPNOTSUPP.
+    error.kind() == io::ErrorKind::Unsupported
+        || [Errno::INVAL, Errno::NOSYS, Errno::NOTSUP, Errno::OPNOTSUPP]
+            .iter()
+            .any(|errno| Some(errno.raw_os_error()) == error.raw_os_error())
+}
+
+pub(super) fn cannot_link(error: &io::Error) -> bool {
+    unsupported(error) || error.raw_os_error() == Some(Errno::PERM.raw_os_error())
+}
+
+// The exclusive open is the last resort when neither no-replace rename nor
+// hard links are available. Never truncate or unlink a path after a failed copy.
+pub(super) fn copy_exclusive(staged: &Path, target: &Path) -> io::Result<()> {
+    let mut source = File::open(staged)?;
+    let metadata = source.metadata()?;
+    let mut output = OpenOptions::new()
+        .write(true)
+        .create_new(true)
+        .mode(0o600)
+        .open(target)?;
+    let mut copy = || -> io::Result<()> {
+        if io::copy(&mut source, &mut output)? != metadata.len() {
+            return Err(io::Error::other("Staged file changed during copy"));
+        }
+        if output.metadata()?.permissions() != metadata.permissions() {
+            output.set_permissions(metadata.permissions())?;
+        }
+        output.sync_all()
+    };
+    copy().map_err(|err| {
+        io::Error::other(format!(
+            "New file {} may be incomplete: {err}",
+            target.display()
+        ))
+    })
+}
+
+fn remove(target: &Path, original: &Snapshot) -> Result<(), InstallError> {
+    // Only move into a freshly reserved directory. A recursive tempdir cleanup
+    // could otherwise delete the displaced file on a conflict or an I/O error.
+    let directory = tempfile::Builder::new()
+        .prefix(".zg-removed-")
+        .tempdir_in(target.parent().expect("absolute file path"))?
+        .keep();
+    let saved = directory.join("original");
+    let result = match fs::rename(target, &saved) {
+        Ok(()) => original.finish(target, &saved, true),
+        Err(error) if saved.try_exists().unwrap_or(true) => Err(InstallError::Message(format!(
+            "Removal failed: {error}. Check the recovery path {}",
+            saved.display()
+        ))),
+        Err(error) => Err(error.into()),
+    };
+    let _ = fs::remove_dir(directory);
+    result
+}
+
+fn replace(
+    file: &PlannedFile,
+    original: &Snapshot,
+    mut staged: TempPath,
+    link: impl FnOnce(&Path, &Path) -> io::Result<()>,
+) -> Result<(), InstallError> {
+    let target = &file.target;
+    let saved = target.with_file_name(format!(".zg-replaced-{}", Uuid::new_v4()));
+    // Keep the live name in place. A link captures in-place edits, but cannot
+    // capture another rename between these two filesystem operations.
+    match link(target, &saved) {
+        Ok(()) => {
+            if let Err(error) = fs::rename(&staged, target) {
+                if same_file::is_same_file(&saved, target).unwrap_or(false)
+                    && fs::remove_file(&saved).is_ok()
+                {
+                    return Err(error.into());
+                }
+                return Err(InstallError::Message(format!(
+                    "Replacement failed: {error}. Check the recovery path {}",
+                    saved.display()
+                )));
+            }
+            staged.disable_cleanup(true);
+            original.finish(target, &saved, false)
+        }
+        Err(error) if cannot_link(&error) => {
+            // With no exchange or links, recheck immediately before atomic replacement.
+            file.validate()?;
+            fs::rename(&staged, target)?;
+            staged.disable_cleanup(true);
+            Ok(())
+        }
+        Err(error) => Err(error.into()),
+    }
+}
+
+pub(super) fn publish(
+    file: &PlannedFile,
+    original: &Snapshot,
+    staged: StagedChange,
+) -> Result<(), InstallError> {
+    match staged {
+        StagedChange::Remove => remove(&file.target, original),
+        StagedChange::Write(staged) => {
+            replace(file, original, staged, |from, to| fs::hard_link(from, to))
+        }
+    }
+}
+
+#[cfg(test)]
+mod tests {
+    use super::super::{FileUpdatePlan, Kind};
+    use super::*;
+
+    #[test]
+    fn fallback_is_limited_to_unsupported_operations() {
+        for errno in [Errno::INVAL, Errno::NOSYS, Errno::NOTSUP, Errno::OPNOTSUPP] {
+            assert!(unsupported(&errno.into()), "{errno}");
+        }
+        for errno in [Errno::EXIST, Errno::ACCESS, Errno::NOENT, Errno::IO] {
+            assert!(!cannot_link(&errno.into()));
```

**File**: `rust/crates/zg-cli/src/install/upgrade.rs` (modified, +72/-71)
```diff
@@ -1,19 +1,18 @@
 use std::{
-    collections::{BTreeMap, HashSet},
-    env, fs,
+    collections::BTreeMap,
+    env,
     io::{self, Write},
     path::{Path, PathBuf},
 };
 
 use serde::Deserialize;
 use serde_json::{Map, Value, json};
-use uuid::Uuid;
 
 use super::{
-    InstallError, antigravity, atomic_write, copilot_config_path, env_path, env_path_non_empty,
-    grok_home, home_dir, install_theme, jsonc_set_path, parse_json_object,
-    parse_jsonc_object_options, qoder_ide_path, resolve_atomic_target, resolve_opencode_config,
-    resolve_pi_home, resolve_qwen_home, vscode_config_paths,
+    FileUpdatePlan, InstallError, Kind, antigravity, copilot_config_path, env_path,
+    env_path_non_empty, file_plan::resolve_target, grok_home, home_dir, install_theme,
+    jsonc_set_path, parse_json_object, parse_jsonc_object_options, qoder_ide_path,
+    resolve_opencode_config, resolve_pi_home, resolve_qwen_home, vscode_config_paths,
 };
 use crate::{
     ColorMode, InstallArgs, MessageKind,
@@ -164,21 +163,31 @@ pub fn upgrade_installed(
         ));
     }
     let mut report = IntegrationUpgradeReport::default();
-    let mut visited = HashSet::new();
+    // Preserve discovery order and migrate all containers of a shared file together.
+    let mut groups: Vec<(PathBuf, Vec<ConfigFile>)> = Vec::new();
     for candidate in configuration_files() {
-        let result = candidate.and_then(|file| {
-            (|| {
-                let target = resolve_atomic_target(&file.path, &mut HashSet::new())?;
-                if !visited.insert((target.clone(), file.container)) {
-                    return Ok(());
-                }
-                upgrade_file(&file, &target, dry_run, launcher, &mut report)
-            })()
-            .map_err(|error: InstallError| {
+        let resolved = candidate.and_then(|file| {
+            let target = resolve_target(&file.path).map_err(|error| {
                 InstallError::Message(format!("{}: {error}", file.path.display()))
-            })
+            })?;
+            Ok((target, file))
         });
-        if let Err(error) = result {
+        match resolved {
+            Ok((target, file)) => {
+                if let Some((_, files)) = groups.iter_mut().find(|(path, _)| *path == target) {
+                    files.push(file);
+                } else {
+                    groups.push((target, vec![file]));
+                }
+            }
+            Err(error) => {
+                report.summary.failed += 1;
+                report.entry(IntegrationUpgradeEntryKind::Failed, error.to_string());
+            }
+        }
+    }
+    for (target, files) in groups {
+        if let Err(error) = upgrade_file(&files, &target, dry_run, launcher, &mut report) {
             report.summary.failed += 1;
             report.entry(IntegrationUpgradeEntryKind::Failed, error.to_string());
         }
@@ -365,78 +374,70 @@ fn configuration_files() -> Vec<Result<ConfigFile, InstallError>> {
 }
 
 fn upgrade_file(
-    file: &ConfigFile,
+    files: &[ConfigFile],
     target: &Path,
     dry_run: bool,
     launcher: Option<&Path>,
     report: &mut IntegrationUpgradeReport,
 ) -> Result<(), InstallError> {
-    let source = match fs::read_to_string(target) {
-        Ok(source) => source,
-        Err(error) if error.kind() == io::ErrorKind::NotFound => return Ok(()),
-        Err(error) => return Err(error.into()),
-    };
+    let mut plan = FileUpdatePlan::default();
+    let source = plan.read(target, Kind::Config)?;
     if source.trim().is_empty() {
         return Ok(());
     }
-    let (next, changes) = if matches!(file.format, Format::Toml) {
-        upgrade_toml(&source, &file.path, launcher, report)?
-    } else {
-        upgrade_json(&source, file, launcher, report)?
-    };
-    if next != source {
-        if !dry_run {
-            write_upgrade(target, &source, &next, report)?;
+    let mut changes = Vec::new();
+    let mut visited = std::collections::HashSet::new();
+    for file in files {
+        let for_file = |error: InstallError| {
+            InstallError::Message(format!("{}: {error}", file.path.display()))
+        };
+        if resolve_target(&file.path).map_err(for_file)? != target {
+            return Err(for_file(InstallError::Message(
+                "Configuration target changed; retry.".to_owned(),
+            )));
         }
-        report.summary.updated += changes;
+        let current = plan.read(&file.path, Kind::Config)?;
+        if !visited.insert(file.container) {
+            continue;
+        }
+        let (next, count) = if matches!(file.format, Format::Toml) {
+            upgrade_toml(&current, &file.path, launcher, report)
+        } else {
+            upgrade_json(&current, file, launcher, report)
+        }
+        .map_err(for_file)?;
+        if next != current {
+            plan.write(&file.path, Kind::Config, next)?;
+            changes.push((&file.path, count));
+        }
+    }
+    if chan
```

**File**: `rust/crates/zg-cli/tests/install.rs` (modified, +170/-0)
```diff
@@ -386,6 +386,28 @@ fn codex_http_install_rejects_invalid_global_config_before_writing() {
     assert!(!codex_home.join("AGENTS.md").exists());
 }
 
+#[test]
+fn context_warning_is_only_shown_after_guidance_is_installed() {
+    let temporary = TempDir::new().expect("tempdir");
+    let home = temporary.path();
+    let settings = home.join("settings.json");
+    let original = r#"{"context":{"fileName":"custom.md"}}"#;
+    fs::write(&settings, original).expect("settings");
+    fs::write(home.join("QWEN.md"), [0xff]).expect("invalid guidance");
+    let mut command = zg();
+    command
+        .args(["--install", "--target", "qwen", "--yes"])
+        .env("QWEN_HOME", home);
+    let failed = command.output().expect("run");
+    assert!(!failed.status.success());
+    assert!(!String::from_utf8_lossy(&failed.stderr).contains("context.fileName"));
+    assert_eq!(fs::read_to_string(settings).expect("settings"), original);
+    fs::write(home.join("QWEN.md"), "user notes").expect("guidance");
+    let installed = command.output().expect("run");
+    assert!(installed.status.success());
+    assert!(String::from_utf8_lossy(&installed.stderr).contains("context.fileName"));
+}
+
 #[test]
 fn qwen_jsonc_install_is_comment_preserving_and_idempotent() {
     let temporary = TempDir::new().expect("tempdir");
@@ -1146,6 +1168,154 @@ fn vscode_command(action: &str, root: &Path) -> Command {
     command
 }
 
+#[test]
+fn later_invalid_guidance_prevents_all_install_writes() {
+    let temporary = TempDir::new().expect("tempdir");
+    let root = temporary.path();
+    let copilot = root.join("copilot");
+    fs::create_dir(&copilot).expect("mkdir");
+    let guidance = copilot.join("copilot-instructions.md");
+    fs::write(&guidance, [0xff]).expect("invalid text");
+    let output = zg()
+        .args(["--install", "--target", "codex,copilot", "--yes"])
+        .env("HOME", root)
+        .env("USERPROFILE", root)
+        .env("CODEX_HOME", root.join("codex"))
+        .env("COPILOT_HOME", &copilot)
+        .output()
+        .expect("run");
+    assert!(!output.status.success());
+    assert!(String::from_utf8_lossy(&output.stderr).contains("copilot-instructions.md"));
+    assert_eq!(fs::read(guidance).expect("unchanged"), [0xff]);
+    assert!(!copilot.join("mcp-config.json").exists());
+    assert!(!root.join("codex/config.toml").exists());
+    assert!(!root.join("codex/AGENTS.md").exists());
+}
+
+#[test]
+fn invalid_shared_config_preserves_guidance_and_profiles_on_uninstall() {
+    for (command, instructions) in [
+        (
+            copilot_command as fn(&str, &Path) -> Command,
+            "copilot-instructions.md",
+        ),
+        (vscode_command, "instructions/zvec-grep.instructions.md"),
+    ] {
+        let temporary = TempDir::new().expect("tempdir");
+        let root = temporary.path();
+        run_ok(&mut command("--install", root));
+        let guidance = root.join("copilot").join(instructions);
+        let original = fs::read(&guidance).expect("guidance");
+        let profile = root.join("profile/mcp.json");
+        let installed = fs::read(&profile).ok();
+        let shared = root.join("copilot/mcp-config.json");
+        fs::write(&shared, "{broken").expect("invalid config");
+        let output = command("--uninstall", root).output().expect("run");
+        assert!(!output.status.success());
+        assert_eq!(fs::read(&guidance).expect("guidance"), original);
+        assert_eq!(fs::read(&profile).ok(), installed);
+        assert_eq!(fs::read_to_string(shared).expect("config"), "{broken");
+    }
+}
+
+#[test]
+fn uninstall_leaves_unmarked_dedicated_files_untouched() {
+    let temporary = TempDir::new().expect("tempdir");
+    let root = temporary.path();
+    let rules = root.join("grok/rules/zvec-grep.md");
+    let instructions = root.join("copilot/instructions/zvec-grep.instructions.md");
+    let originals = [
+        (&rules, " \t\r\n"),
+        (&instructions, "---\napplyTo: '**'\n---\n"),
+    ];
+    for (path, text) in originals {
+        fs::create_dir_all(path.parent().expect("parent")).expect("mkdir");
+        fs::write(path, text).expect("custom file");
+    }
+    run_ok(
+        zg().args(["--uninstall", "--target", "grok,vscode", "--yes"])
+            .env("HOME", root)
+            .env("USERPROFILE", root)
+            .env("GROK_HOME", root.join("grok"))
+            .env("VSCODE_USER_DIR", root.join("profile"))
+            .env("COPILOT_HOME", root.join("copilot")),
+    );
+    for (path, text) in originals {
+        assert_eq!(fs::read_to_string(path).expect("custom file"), text);
+    }
+}
+
+#[test]
+fn unchanged_config_cannot_be_used_as_guidance() {
+    let temporary = TempDir::new().expect("tempdir");
+    let root = temporary.path();
+    let path = root.join("config/AGENTS.md");
+    let mut install = opencode_command("--install", root);
+    install.env("OPENCODE_CONFIG", &path);
+    run_ok(&mut opencode_command("--install", 
```

---

### Incident Patch 3: `164cf22a` (2026-12-24)
**Commit Message**: fix(benchmarks): tolerate presentation changes in retrieval-only output (#520)

* fix(benchmarks): tolerate presentation changes in retrieval-only output

Parse public ranks and locations without requiring a specific diagnostic layout. Keep source alignment and route checks, and preserve known PDF geometry for replay while treating it as optional for page ranking.

* fix(benchmarks): preserve retrieval paths and distinguish ranks from previews

Recognize only legacy header fields when a route is present. Keep literal filename prefixes, distinguish outline text from numbered source, and parse padded results without treating quoted hits as ranks. Prefer exact PDF manifest paths before removing display padding.

* fix(benchmarks): match complete PDF detail field names consistently

Split labels from values at the first colon so extra statistics do not replace page references. Normalize label casing and padding before checking coverage, file counts and stale results. Preserve filename whitespace and reject malformed Matched references.

**File**: `benchmarks/zg-retrieval/engines/zg/parse.mjs` (modified, +84/-183)
```diff
@@ -1,4 +1,5 @@
 import assert from "node:assert/strict";
+import { stripVTControlCharacters } from "node:util";
 import {
   scoreResponse as evaluateResponse,
   VisibleFormatError,
@@ -67,16 +68,17 @@ function fail(message) {
 }
 
 function visibleText(response) {
+  const content = response?.content;
   if (
-    !response ||
-    !Array.isArray(response.content) ||
-    response.content.length !== 1 ||
-    response.content[0]?.type !== "text" ||
-    typeof response.content[0].text !== "string"
+    !Array.isArray(content) ||
+    !content.length ||
+    !content.every(
+      (block) => block?.type === "text" && typeof block.text === "string",
+    )
   ) {
-    fail("Expected the public search response's single text content block.");
+    fail("Expected public search text content.");
   }
-  return response.content[0].text;
+  return content.map((block) => block.text).join("\n");
 }
 
 function parseRange(text) {
@@ -97,154 +99,76 @@ function parseRange(text) {
   fail(`Unknown range: ${text}`);
 }
 
-function parseCompactResponse(text, lines, freshness) {
-  while (lines.at(-1) === "") lines.pop();
-  if (lines[0] === "status: possibly_stale") {
-    if (freshness === "fresh")
-      fail("Global diagnostics conflict with freshness.");
-    lines.shift();
-    if (lines[0] === "results: served_from_current_index") {
-      lines.shift();
-      if (!/^background_refresh: \S.*$/.test(lines.shift() ?? ""))
-        fail("Missing background refresh status.");
-    }
-    while (lines[0] === "") lines.shift();
-  } else {
-    const status = lines.lastIndexOf("status: possibly_stale");
-    if (status >= 0) {
-      const diagnostics = lines.slice(status);
-      if (
-        diagnostics.length === 1 ||
-        (diagnostics.length === 3 &&
-          diagnostics[1] === "results: served_from_current_index" &&
-          /^background_refresh: \S.*$/.test(diagnostics[2]))
-      ) {
-        if (freshness === "fresh")
-          fail("Global diagnostics conflict with freshness.");
-        lines.splice(status);
-      }
-    }
-  }
-  // An empty string is not a successful empty search. The product has explicit empty labels.
-  if (lines[0] === "No matches." || lines[0] === "No searchable files.") {
-    const emptyReason =
-      lines.shift() === "No matches." ? "no_matches" : "no_searchable_files";
-    if (lines[0]?.startsWith("missing: ")) lines.shift();
-    if (lines.some((line) => line !== ""))
-      fail("Unexpected text after empty result.");
-    return { text, items: [], freshness, empty_reason: emptyReason };
-  }
-  const header =
-    /^#([1-9]\d*) (?!matchedBy=)(.+?):((?:[1-9]\d*(?:-[1-9]\d*)?)|file|page:[1-9]\d*|bytes:\d+-\d+)$/;
-  const items = [];
-  let item;
-  let sourceStarted = false;
-  for (const line of lines) {
-    const match = header.exec(line);
-    if (match) {
-      const rank = Number(match[1]);
-      if (!Number.isSafeInteger(rank) || rank !== items.length + 1 || rank > 10)
-        fail("Expected consecutive native top-10 ranks.");
-      if (!relativePath(match[2]))
-        fail("Expected an unambiguous repository-relative path.");
-      item = {
-        rank,
-        path: match[2],
-        range: parseRange(match[3]),
-        matched_by: null,
-        header: line,
-        metadata: [],
-        outline: [],
-        source_lines: [],
-        unnumbered_source: [],
-        raw_lines: [line],
-        matched_range: null,
-      };
-      items.push(item);
-      sourceStarted = false;
-      continue;
-    }
-    if (!item) {
-      if (line === "") continue;
-      fail("Unknown public search output before the first ranked item.");
-    }
-    item.raw_lines.push(line);
-    if (line === "" || line === "  …") continue;
-    if (
-      !sourceStarted &&
-      /^(?:status: possibly_stale$|symbol: |heading: |heading_level: \d+$|scope: )/.test(
-        line,
-      )
-    ) {
-      item.metadata.push(line);
-      continue;
-    }
-    const source = /^ {2}([1-9]\d*): (.*)$/.exec(line);
-    if (source && item.range.kind === "text") {
-      const number = Number(source[1]);
-      if (
-        !Number.isSafeInteger(number) ||
-        number <= (item.source_lines.at(-1)?.line ?? 0)
-      )
-        fail("Repeated or unordered visible source lines.");
-      if (number < item.range.start_line || number > item.range.end_line)
-        fail("Visible source falls outside the item's public range.");
-      item.source_lines.push({ line: number, text: source[2] });
-      sourceStarted = true;
-      continue;
-    }
-    if (line.startsWith("  ") && item.range.kind === "other") {
-      item.unnumbered_source.push(line.slice(2));
-      sourceStarted = true;
-      continue;
-    }
-    fail(`Unknown line in result #${item.rank}: ${line.slice(0, 80)}`);
+// Only a legacy matchedBy prefix identifies header fields. In compact output
+// even "score=0.1 " can be part of the filename.
+function parseHeader(line) {
+  const match =
+    /^#\s*([1-9]\d*)\s(
```

**File**: `benchmarks/zg-retrieval/pdf/box.mjs` (modified, +68/-12)
```diff
@@ -1,14 +1,70 @@
-import assert from "node:assert/strict";
+const number = "[+-]?(?:\\d+(?:\\.\\d*)?|\\.\\d+)(?:[eE][+-]?\\d+)?";
+const pointPageRecord = new RegExp(
+  `^ {4}Page (\\d+): width: (${number}) {2}height: (${number})$`,
+);
+const pointBoxRecord = new RegExp(
+  `^ {6}x: (${number}) {2}y: (${number}) {2}width: (${number}) {2}height: (${number})$`,
+);
 
-/** Validate normalized CLI box metadata without interpreting relevance. */
-export function validateBox(box) {
-  assert.ok(
-    Array.isArray(box) && box.length === 4,
-    "box must have four coordinates",
-  );
-  assert.ok(
-    box.every((n) => Number.isFinite(n) && n >= 0 && n <= 1),
-    "box outside normalized page",
-  );
-  assert.ok(box[0] < box[2] && box[1] < box[3], "empty or reversed box");
+// Historical replay hashes include the displayed geometry. Keep known formats
+// intact, but never require boxes to derive or validate page rankings.
+export function parseBoxes(lines, pages) {
+  const [heading, ...records] = lines;
+  if (heading === "Boxes: [x0, y0, x1, y1]; top-left; normalized 0..1") {
+    const boxes = [];
+    for (const line of records) {
+      const match =
+        /^ {4}page: (\d+) {2}block: (\d+) {2}box: (\[[^\]]+\])$/.exec(line);
+      if (!match || !pages.includes(Number(match[1]))) return;
+      let box;
+      try {
+        box = JSON.parse(match[3]);
+      } catch {
+        return;
+      }
+      if (
+        box.length !== 4 ||
+        !box.every((n) => Number.isFinite(n) && n >= 0 && n <= 1) ||
+        box[0] >= box[2] ||
+        box[1] >= box[3]
+      )
+        return;
+      boxes.push({ page: Number(match[1]), block: Number(match[2]), box });
+    }
+    return { boxes };
+  }
+  if (heading !== "Boxes:") return;
+  const point_boxes = [];
+  const seen = new Set();
+  let dimensions;
+  for (const line of records) {
+    const group = pointPageRecord.exec(line);
+    if (group) {
+      const [page, page_width, page_height] = group.slice(1).map(Number);
+      if (
+        !pages.includes(page) ||
+        seen.has(page) ||
+        ![page_width, page_height].every((n) => Number.isFinite(n) && n > 0)
+      )
+        return;
+      seen.add(page);
+      dimensions = { page, page_width, page_height };
+      continue;
+    }
+    const rect = pointBoxRecord.exec(line);
+    if (!rect || !dimensions) return;
+    const [x, y, width, height] = rect.slice(1).map(Number);
+    if (
+      ![x, y, width, height].every(Number.isFinite) ||
+      width < 0 ||
+      height < 0
+    )
+      return;
+    point_boxes.push({ ...dimensions, bbox: { x, y, width, height } });
+  }
+  if (
+    point_boxes.length &&
+    new Set(point_boxes.map((b) => b.page)).size === seen.size
+  )
+    return { point_boxes };
 }
```

**File**: `benchmarks/zg-retrieval/pdf/parse.mjs` (modified, +99/-157)
```diff
@@ -1,15 +1,26 @@
 import assert from "node:assert/strict";
 import { stripVTControlCharacters } from "node:util";
 import { posix, win32 } from "node:path";
-import { validateBox } from "./box.mjs";
+import { parseBoxes } from "./box.mjs";
 
-const number = "[+-]?(?:\\d+(?:\\.\\d*)?|\\.\\d+)(?:[eE][+-]?\\d+)?";
-const pointPageRecord = new RegExp(
-  `^ {4}Page (\\d+): width: (${number}) {2}height: (${number})$`,
-);
-const pointBoxRecord = new RegExp(
-  `^ {6}x: (${number}) {2}y: (${number}) {2}width: (${number}) {2}height: (${number})$`,
-);
+function parsePages(value, count, matched) {
+  assert.match(
+    value,
+    /^\d+(?:\s*,\s*\d+)*$/,
+    matched ? "invalid matched page metadata" : "invalid PDF pages",
+  );
+  const pages = value.split(",").map(Number);
+  assert.equal(
+    new Set(pages).size,
+    pages.length,
+    matched ? "duplicate matched page reference" : "duplicate pages",
+  );
+  assert.ok(
+    pages.every((p) => Number.isSafeInteger(p) && p >= 1 && p <= count),
+    matched ? "matched page out of file bounds" : "page out of file bounds",
+  );
+  return pages;
+}
 
 /** Parse only public CLI detail metadata; never interpret Source text as fields. */
 export function parseDetail(
@@ -18,151 +29,94 @@ export function parseDetail(
 ) {
   const paths = platform === "win32" ? win32 : posix;
   const text = stripVTControlCharacters(stdout).replaceAll("\r\n", "\n");
-  assert.match(
-    text,
-    /^Context: .+ (?:workspace )?index$/m,
-    "missing detail context header",
-  );
-  assert.match(
-    text,
-    /^Coverage: ranked_sample$/m,
-    "unexpected search coverage",
-  );
-  const files = /^Files: (\d+)$/m.exec(text);
-  assert.ok(files, "missing file count");
   const docMap = new Map(documents.map((d) => [d.path, d]));
-  let path, item, pointPage;
   const items = [];
-  for (const line of text.split("\n")) {
-    let m;
-    if (line.startsWith("    ") && !item?.inBoxes) continue;
-    if ((m = /^File: (.+)$/.exec(line))) {
-      path = m[1];
-      if (paths.isAbsolute(path))
-        path = paths.relative(root, paths.resolve(path));
-      path = path.replaceAll("\\", "/");
-      assert.ok(docMap.has(path), `unrecognized result file: ${path}`);
-    } else if ((m = /^ {2}#(\d+) (.*)$/.exec(line))) {
+  let path, item, files, boxLines;
+  let empty = false;
+  for (const raw of text.split("\n")) {
+    // Source and box bodies are nested below the result fields. A printed
+    // snippet must never introduce its own hit, page, or empty reason.
+    if (raw.startsWith("    ")) {
+      if (boxLines && raw.trim()) boxLines.push(raw);
+      continue;
+    }
+    const line = raw.trim();
+    if (!line) continue;
+    boxLines = undefined;
+    if (/^#\s*\d/.test(line)) {
       assert.ok(path, "result without file");
-      item = { rank: Number(m[1]), path, summary: m[2], pages: [], boxes: [] };
-      pointPage = undefined;
+      // Preserve the exact summary for replay of earlier metadata hashes.
+      const m = /^#\s*(\d+)(?:\s(.*))?$/.exec(raw.trimStart());
+      assert.ok(m, "invalid native rank");
+      item = {
+        rank: Number(m[1]),
+        path,
+        summary: m[2] ?? "",
+        pages: [],
+        boxes: [],
+      };
       items.push(item);
-    } else if ((m = /^ {2}Pages: ([\d, ]+)$/.exec(line))) {
+      continue;
+    }
+
+    // Split once so a label like "Pages scanned" cannot supply entity pages.
+    // The CLI prints one separator space. Further spaces may belong to a path.
+    const field = /^([^:]+): ?(.*)$/.exec(line);
+    if (!field) {
+      if (/^No matches\.?$/i.test(line)) empty = true;
+      if (/^Matched\b/i.test(line))
+        assert.fail("invalid matched page metadata");
+      continue;
+    }
+    const key = field[1].trimEnd().toLowerCase();
+    const value = field[2].trimStart();
+    if (key === "file") {
+      assert.ok(!path || item, "file without results");
+      path = field[2].replaceAll("\\", "/");
+      if (!docMap.has(path)) path = path.trimStart();
+      assert.ok(path, "missing result file");
+      if (paths.isAbsolute(path))
+        path = paths.relative(root, paths.resolve(path)).replaceAll("\\", "/");
+      assert.ok(docMap.has(path), `unrecognized result file: ${path}`);
+      item = undefined;
+    } else if (key === "pages") {
       assert.ok(item && item.pages.length === 0, "ambiguous pages");
-      item.pages = m[1].split(",").map(Number);
-      assert.equal(
-        new Set(item.pages).size,
-        item.pages.length,
-        "duplicate pages",
-      );
-      assert.ok(
-        item.pages.every(
-          (p) =>
-            Number.isInteger(p) && p >= 1 && p <= docMap.get(item.path).pages,
-        ),
-        "page out of file bounds",
-      );
-    } else if (/^ {2}Matched(?=:|\s|$)/.test(line)) {
+      item.pages = parsePages(value, docMap.get(path).pages, false);
+    } else if (key === "matched") {
       assert.ok(item, "matched pages without result");
-      asser
```

**File**: `benchmarks/zg-retrieval/test/pdf-page-run.test.mjs` (modified, +1/-1)
```diff
@@ -447,7 +447,7 @@ test("malformed successful CLI output is a harness failure, never an ordinary ze
     dep = dependencies(f, () => "not the public detail protocol\n");
   await assert.rejects(
     () => executePageRun(f.options, dep.injected),
-    /header|context/i,
+    /unexplained empty/i,
   );
   const report = await json(join(f.output, "report.json"));
   assert.equal(report.status, "harness_failure");
```

**File**: `benchmarks/zg-retrieval/test/pdf.test.mjs` (modified, +137/-93)
```diff
@@ -50,6 +50,105 @@ test("detail with workspace status hidden preserves the same PDF result", () =>
     /missing PDF pages/,
   );
 });
+test("only native locations are required for PDF page ranking", () => {
+  const text = [
+    "# Search results",
+    "File: manual.pdf",
+    "  #1",
+    "  Pages:  2, 4",
+    "  Matched: pages: 4, 2",
+    "  Extra metadata: value",
+    "  Boxes: new display format",
+    "    Region on page 1",
+    "  Source:",
+    "    Matched: pages:1",
+  ].join("\r\n");
+  const [hit] = parseDetail(text, pointContext);
+  assert.equal(hit.rank, 1);
+  assert.equal(hit.path, "manual.pdf");
+  assert.deepEqual(hit.pages, [2, 4]);
+  assert.deepEqual(hit.matched_pages, [4, 2]);
+  assert.deepEqual(parseDetail("Reason: No matches\n", context), []);
+  assert.deepEqual(
+    parseDetail(detail.replace(head, ""), context),
+    parseDetail(detail, context),
+  );
+});
+
+test("PDF fields tolerate padding and ignore unrelated statistics", () => {
+  const decorated = pointDetail
+    .replace("File:", "FILE :")
+    .replace(
+      "  Pages: 2,4",
+      "  Pages scanned: 100\n  pages : 2, 4\n  Matched terms: 3",
+    )
+    .replace("  Boxes:", "  BOXES :");
+  const [original] = parseDetail(pointDetail, pointContext);
+  assert.deepEqual(parseDetail(decorated, pointContext), [original]);
+  const matched = decorated.replace(
+    "  Status:",
+    "  MATCHED : Pages : 4\n  Status:",
+  );
+  assert.deepEqual(parseDetail(matched, pointContext), [
+    { ...original, matched_pages: [4] },
+  ]);
+  assert.deepEqual(parseDetail("REASON : No matches.", context), []);
+});
+
+test("field spacing and case cannot hide contradictory PDF evidence", () => {
+  for (const [field, changed, error] of [
+    [
+      "Coverage: ranked_sample",
+      "Coverage : rg_exhaustive",
+      /unexpected search coverage/,
+    ],
+    [
+      "Coverage: ranked_sample",
+      "coverage:\tRG_TRUNCATED",
+      /unexpected search coverage/,
+    ],
+    ["Files: 1", "FILES : 2", /file count mismatch/],
+    ["Status: fresh", "status : possibly_stale", /stale PDF status/],
+  ]) {
+    assert.throws(
+      () => parseDetail(pointDetail.replace(field, changed), pointContext),
+      error,
+      changed,
+    );
+  }
+});
+
+test("PDF replay prefers exact file names over display padding", () => {
+  const documents = [
+    ...pointContext.documents,
+    { path: " manual.pdf", pages: 4 },
+  ];
+  const parse = (value) =>
+    parseDetail(pointDetail.replace("File: manual.pdf", `File: ${value}`), {
+      ...pointContext,
+      documents,
+    });
+  const [plain] = parseDetail(pointDetail, pointContext);
+  const spaced = { ...plain, path: " manual.pdf" };
+  assert.deepEqual(parse(" manual.pdf"), [spaced]);
+  assert.deepEqual(parse("   manual.pdf"), [plain]);
+  assert.deepEqual(parse("   /tmp/corpus/ manual.pdf"), [spaced]);
+});
+
+test("PDF replay preserves the original summary whitespace and normalized boxes", () => {
+  const [hit] = parseDetail(
+    detail.replace("#1 paragraph score=0.5", "#1  paragraph "),
+    context,
+  );
+  assert.deepEqual(hit, {
+    rank: 1,
+    path: "a.pdf",
+    summary: " paragraph ",
+    pages: [1],
+    boxes: [{ page: 1, block: 1, box: [0.1, 0.1, 0.2, 0.2] }],
+  });
+});
+
 test("Matched pages stay separate from full entity pages and geometry", () => {
   const [original] = parseDetail(pointDetail, pointContext);
   assert.equal(Object.hasOwn(original, "matched_pages"), false);
@@ -75,11 +174,13 @@ test("Matched pages stay separate from full entity pages and geometry", () => {
 });
 test("Matched metadata rejects malformed, duplicate, and invalid page references", () => {
   const cases = [
+    ["  Matched", /invalid matched page metadata/],
+    ["  Matched :", /invalid matched page metadata/],
+    ["  Matched : 2", /invalid matched page metadata/],
     ["  Matched: pages:", /invalid matched page metadata/],
     ["  Matched: pages:2,", /invalid matched page metadata/],
     ["  Matched: pages:,2", /invalid matched page metadata/],
     ["  Matched: pages:2,,4", /invalid matched page metadata/],
-    ["  Matched: pages:2, 4", /invalid matched page metadata/],
     ["  Matched: pages:2-4", /invalid matched page metadata/],
     ["  Matched: pages:2.5", /invalid matched page metadata/],
     ["  Matched: pages:-1", /invalid matched page metadata/],
@@ -191,77 +292,28 @@ test("current native detail preserves raw point boxes without normalizing or inv
     height: 0,
   });
 });
-test("point box metadata rejects malformed records and invalid page associations", () => {
-  const cases = [
-    [
-      "missing page dimensions",
-      pointDetail.replace("    Page 2: width: 612  height: 792\n", ""),
-      /without page dimensions/,
-    ],
-    [
-      "zero page dimension",
-      pointDetail.replace("width: 612", "width: 0"),
-      /page dimensions/,
-    ],
-    [
-      "nonfinite page dimension",
-      pointDetail.replace("width: 612", "width: 
```

**File**: `benchmarks/zg-retrieval/test/scoring.test.mjs` (modified, +120/-13)
```diff
@@ -165,15 +165,16 @@ test("compact empty results and global CLI diagnostics remain explicit public ev
   ]);
 });
 
-test("compact output keeps the required freshness header and accepts leading global diagnostics", () => {
+test("freshness and refresh diagnostics are optional for both hits and misses", () => {
   for (const body of [
     "No matches.\n",
     "#1 pkg/main.py:20-40\n  20: def wanted():\n",
   ]) {
-    assert.throws(
-      () => parseVisibleResponse({ content: [{ type: "text", text: body }] }),
-      /Missing public MCP freshness header/,
-    );
+    const bare = parseVisibleResponse({
+      content: [{ type: "text", text: body }],
+    });
+    assert.equal(bare.freshness, null);
+    assert.equal(bare.items.length, body.startsWith("#1") ? 1 : 0);
     const parsed = parseVisibleResponse(
       compactResponse(
         `status: possibly_stale\nresults: served_from_current_index\nbackground_refresh: running (2/3)\n\n${body}`,
@@ -185,17 +186,121 @@ test("compact output keeps the required freshness header and accepts leading glo
   }
 });
 
-test("compact framing rejects malformed ranks, source coordinates and diagnostics", () => {
+test("presentation changes preserve public ranking, visible source and raw output", () => {
+  for (const body of ["#1 pkg/main.py:20-40\n  20: def wanted():", item(1)]) {
+    const original = scoreResponse(response(body), gold());
+    const [header, ...lines] = body.split("\n");
+    const blocks = [
+      "Search results\r\nbackground_refresh: running",
+      [
+        "\x1b[36m" + header + "\x1b[0m",
+        "new field: value",
+        ...lines,
+        "extra footer",
+      ].join("\r\n"),
+    ];
+    const changed = { content: blocks.map((text) => ({ type: "text", text })) };
+    const score = scoreResponse(changed, gold());
+    assert.equal(score.status, "scored");
+    assert.equal(score.ranking_sha256, original.ranking_sha256);
+    assert.equal(score.visible_output_sha256, sha(blocks.join("\n")));
+    assert.equal(parseVisibleResponse(changed).text, blocks.join("\n"));
+    assert.deepEqual(
+      score.items[0].source_lines,
+      original.items[0].source_lines,
+    );
+    assert.equal(score.items[0].matched_by, original.items[0].matched_by);
+  }
+});
+
+test("header annotations can move without changing paths or hiding a route mismatch", () => {
+  const { items } = parseVisibleResponse(
+    response(
+      [
+        "#1 score=0.91 matchedBy=vector src/a file.py:2",
+        "#2 docs/lang=en example.md:file",
+        "  #3 fake.py:2",
+        "  No matches.",
+      ].join("\n"),
+    ),
+  );
+  assert.deepEqual(
+    items.map((hit) => hit.path),
+    ["src/a file.py", "docs/lang=en example.md"],
+  );
+  assert.throws(() => validateSearchRoute(items, "fts"), /matchedBy=vector/);
+  assert.doesNotThrow(() => validateSearchRoute(items, "vector"));
+  assert.deepEqual(items[1].unnumbered_source, ["#3 fake.py:2", "No matches."]);
+});
+
+test("header-like filename prefixes remain part of the scored path", () => {
+  for (const [prefix, path] of [
+    ["matchedBy=fts ", "lang=en status.py"],
+    ["score=0.91 matchedBy=vector ", "confidence=high src/a file.py"],
+    ["score=0.91 matchedBy=vector ", "score=0.1 status.py"],
+    ["[global_fill] matchedBy=fts score=0.5 ", "lang=en status.py"],
+    ["", "score=0.1 status.py"],
+    ["", "[global_fill] status.py"],
+    ["", " status.py"],
+  ]) {
+    const { items } = parseVisibleResponse(
+      response("#1 " + prefix + path + ":20-21"),
+    );
+    assert.equal(items[0].path, path);
+    assert.equal(scoreFileRetrieval(items, [{ path }]).hit_at_1, 1, path);
+  }
+});
+
+test("legacy outline text cannot supply source coordinates", () => {
+  const body = [
+    "outline:",
+    "def status(code):",
+    "    200: OK",
+    "    #2 fake.py:1",
+    "matched: 21",
+    "source:",
+    "20\tdef status(code):",
+    "21\t    return str(code)",
+  ];
+  const [hit] = parseVisibleResponse(response(item(1, body.join("\n")))).items;
+  assert.deepEqual(hit.outline, body.slice(1, 4));
+  assert.equal(hit.matched_range.start_line, 21);
+  assert.deepEqual(
+    hit.source_lines.map(({ line }) => line),
+    [20, 21],
+  );
+});
+
+test("a padded final rank still counts toward file retrieval", () => {
+  for (const body of [
+    "#1 other.py:1\n  1: x\n #2 wanted.md:file",
+    "#1 matchedBy=fts other.py:1\noutline:\ndef other():\n# 2 matchedBy=fts wanted.md:file",
+  ]) {
+    const { items } = parseVisibleResponse(response(body));
+    assert.equal(
+      scoreFileRetrieval(items, [{ path: "wanted.md" }]).first_hit_rank,
+      2,
+    );
+  }
+});
+
+test("compact framing rejects malformed ranks, source coordinates and mixed results", () => {
   for (const body of [
     "",
     "#2 pkg/main.py:20-40\n  20: def wanted():\n",
     "#1 ../main.py:20-40\n  20: def wanted():\n",
     "#1 pkg/main.py:20-40\n  19: def wanted():\n",
     "#1 pkg/main.py:20-40\n  20: def wanted():\n  
```

#### Recent Merged Pull Requests:
- **PR #565** (2026-12-24): fix(index): skip protected PDFs without blocking readiness (@feihongxu0824)
- **PR #559** (2026-12-23): chore: add Gitleaks to pre-commit (@feihongxu0824)
- **PR #558** (2026-12-23): feat(cli): add a standalone Lite build for zg --rg (@zhourrr)
- **PR #557** (2026-12-22): ci: scan pull request commits for secrets (@feihongxu0824)
- **PR #556** (2026-12-24): feat(indexing): add structured indexing for Ruby (@lzh-boop-cn)
- **PR #552** (2026-12-23): feat: find symbol definitions with or without an index (@zhanglei1949)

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

## X. index): skip password-protected PDFs and unsupported security handlers

**RULE**:
When implementing operations in `rust/crates/zg-cli/tests/implicit_index.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in zvec-ai/zvec-grep. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `1296b5a5`: index): skip password-protected PDFs and unsupported security handlers. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `rust/crates/zg-cli/tests/implicit_index.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
// A single blank page. Only the trailer varies, keeping the xref offsets fixed.
fn protected_pdf(handler: &str) -> String {
    format!(
        "%PDF-1.4\n\
         1 0 obj\n<< /Type /Catalog /Pages 2 0 R >>\nendobj\n\
         2 0 obj\n<< /Type /Pages /Count 1 /Kids [3 0 R] >>\nendobj\n\
         3 0 obj\n<< /Type /Page /Parent 2 0 R /MediaBox [0 0 100 100] >>\nendobj\n\
         xref\n0 4\n0000000000 65535 f \n0000000009 00000 n \n\
         0000000058 00000 n \n0000000115 00000 n \n\
         trailer\n<< /Size 4 /Root 1 0 R /ID [<00><00>] /Encrypt << {handler} >> >>\n\
         startxref\n186\n%%EOF\n"
    )
}

#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
async fn encrypted_pdfs_are_skipped_without_blocking_readiness() {
    let embedding = GatedEmbedding::start().await;
    for mode in ["direct", "server"] {
        let mut fixture = Fixture::new();
        let root = fixture.root.path();
        fs::write(root.join("good.txt"), "searchable orchard").expect("text fixture");
        fs::write(
            root.join("password.pdf"),
            protected_pdf(
                "/Filter /Standard /V 1 /R 2 /P -4 \
                 /U (000000000000000000000000000000
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `1296b5a5` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
