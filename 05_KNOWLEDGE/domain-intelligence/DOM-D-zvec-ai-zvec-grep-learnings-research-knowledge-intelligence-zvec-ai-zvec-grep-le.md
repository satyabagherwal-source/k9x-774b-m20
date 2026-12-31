# Domain D — Research & Knowledge Intelligence: Research & Knowledge Intelligence: zvec-ai-zvec-grep-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "zvec-ai-zvec-grep-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-31T23:14:42.624Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-zvec-ai-zvec-grep-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [zvec-ai-zvec-grep-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-31T23:14:42.624Z`  
> **Learning ID**: `LEARN-EVO-zvec-ai-zvec-grep-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain D (Research & Knowledge Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), K (Quality & Verification Intelligence), G (Architecture Intelligence), I (Content & Information Intelligence), F (Design Intelligence), L (Deployment & Operations Intelligence), M (Feedback & Evolution Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 56%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from zvec-ai-zvec-grep-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/zvec-ai-zvec-grep-learnings.md`  
> **Source**: github ([https://github.com/zvec-ai/zvec-grep](https://github.com/zvec-ai/zvec-grep))  
> **Source Version**: `88dc3af0`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-29T21:37:22.006Z  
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
> **Harvest Timestamp**: 2026-12-29T21:37:21.869Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `zvec-ai/zvec-grep`
- **Description**: Local-first search across your workspace, built for humans and AI agents.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 4463 stars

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

### Incident Patch 1: `db8f039e` (2026-12-29)
**Commit Message**: fix(graph): clear rebuild stale names and skip unchanged resolution sweeps (#572)

* fix(graph): clear rebuild stale names and skip unchanged resolution sweeps

* fix(graph): converge phased resolution sweeps and track external config watermarks

* fix(graph): isolate entity import scopes, guard rust reexport depth cache, and trigger sweep invalidation

* fix(engine): cover varargs imports, deep rust reexports, and file-store sweep watermark

* fix(engine): restore java import arity bounds, fix rust local/cyclic type identity, and defer sweep watermark

* fix(engine): enforce java static/type import precedence and walk single-successor rust globs iteratively

* fix(engine): simplify java static import guards and use order-independent rust reachability

* fix(graph): refine Java inheritance/visibility/varargs scoping and memoize Rust type walk

* fix(graph): preserve Java base file identity, scope varargs to proven receivers, and guard explicit external extends

* fix(graph): requeue Java calls on hierarchy edits, enforce JLS access/overload rules, and cache Java ancestors

* refactor(graph): simplify single-sweep convergence to fixed-point loop over baseline rules

* fix(graph): tr

**File**: `rust/crates/zg-engine/src/domain/resolution.rs` (modified, +6/-0)
```diff
@@ -57,6 +57,12 @@ impl ResolutionSnapshot {
         }
     }
 
+    /// Replaces resolved import scopes from updated `resolved` import edges
+    /// without rebuilding the symbol or path projections.
+    pub(crate) fn refresh_imports(&mut self, resolved_imports: Vec<(u32, String)>) {
+        self.imports = import_scopes(resolved_imports, &self.owners, &self.paths.indexed);
+    }
+
     pub(crate) fn is_conditional(&self, entity_id: &str) -> bool {
         self.conditional_entities.contains(entity_id)
     }
```

**File**: `rust/crates/zg-engine/src/pipelines/indexing/graph_resolver.rs` (modified, +533/-12)
```diff
@@ -24,12 +24,12 @@ mod module_config;
 mod rust_types;
 
 use std::borrow::Borrow;
-use std::collections::HashMap;
-use std::collections::HashSet;
 use std::collections::hash_map::Entry;
+use std::collections::{BTreeMap, BTreeSet, HashMap, HashSet};
 use std::path::Path;
 use std::sync::Arc;
 
+use sha2::{Digest, Sha256};
 use tokio_util::sync::CancellationToken;
 
 use super::pipeline::throw_if_cancelled;
@@ -68,6 +68,362 @@ pub(crate) struct ResolutionSweep {
     pub candidates_recorded: usize,
 }
 
+const CONFIG_DEPENDENCIES_KEY: &str = "config_dependencies";
+const MAX_CONVERGENCE_PASSES: usize = 64;
+
+#[derive(
+    Clone, Copy, Debug, Eq, Ord, PartialEq, PartialOrd, serde::Deserialize, serde::Serialize,
+)]
+#[serde(rename_all = "snake_case")]
+pub(super) enum ConfigScope {
+    Go,
+    JsTs,
+    Rust,
+}
+
+impl ConfigScope {
+    const ALL: [Self; 3] = [Self::Go, Self::JsTs, Self::Rust];
+
+    const fn edge_languages(self) -> &'static [&'static str] {
+        match self {
+            Self::Go => &["go"],
+            Self::JsTs => &["typescript", "javascript"],
+            Self::Rust => &["rust"],
+        }
+    }
+
+    fn matches_formats(self, formats: &[FileFormat]) -> bool {
+        match self {
+            Self::Go => formats.contains(&FileFormat::Go),
+            Self::JsTs => {
+                !formats.contains(&FileFormat::Json)
+                    && (formats.contains(&FileFormat::TypeScript)
+                        || formats.contains(&FileFormat::JavaScript))
+            }
+            Self::Rust => formats.contains(&FileFormat::Rust),
+        }
+    }
+}
+
+#[derive(Clone, Debug, Eq, PartialEq, serde::Deserialize, serde::Serialize)]
+#[serde(rename_all = "snake_case")]
+enum ConfigFingerprint {
+    Missing,
+    Exists,
+    Content(String),
+}
+
+#[derive(Clone, Debug, Eq, PartialEq, serde::Deserialize, serde::Serialize)]
+#[serde(rename_all = "snake_case")]
+enum ScopeConfigState {
+    /// A config change, mid-sweep drift or read error requires requeuing
+    /// this scope before its next sweep.
+    Dirty,
+    /// External config paths consulted by committed work, including a sweep
+    /// that reached its pass limit before converging.
+    Tracked(BTreeMap<String, ConfigFingerprint>),
+}
+
+type PersistedConfigDependencies = BTreeMap<ConfigScope, ScopeConfigState>;
+
+#[derive(Default)]
+struct ConfigSyncPlan {
+    preserved: PersistedConfigDependencies,
+    changed_scopes: BTreeSet<ConfigScope>,
+}
+
+/// Disk-read external configuration files consulted during a resolution sweep
+/// (`tsconfig.json`, inherited bases, `jsconfig.json`, `package.json`,
+/// `go.mod`, `Cargo.toml`), grouped by affected language scope.
+#[derive(Default)]
+pub(super) struct ConfigDependencies {
+    entries: BTreeMap<ConfigScope, BTreeMap<String, ConfigFingerprint>>,
+    io_errors: BTreeSet<ConfigScope>,
+}
+
+impl ConfigDependencies {
+    pub(super) fn record_missing(&mut self, scope: ConfigScope, path: &str) {
+        self.entries
+            .entry(scope)
+            .or_default()
+            .entry(path.to_owned())
+            .or_insert(ConfigFingerprint::Missing);
+    }
+
+    pub(super) fn record_exists(&mut self, scope: ConfigScope, path: &str) {
+        self.entries
+            .entry(scope)
+            .or_default()
+            .insert(path.to_owned(), ConfigFingerprint::Exists);
+    }
+
+    pub(super) fn record_content(&mut self, scope: ConfigScope, path: &str, contents: &str) {
+        let digest = hex::encode(Sha256::digest(contents.as_bytes()));
+        self.entries
+            .entry(scope)
+            .or_default()
+            .insert(path.to_owned(), ConfigFingerprint::Content(digest));
+    }
+
+    pub(super) fn record_io_error(&mut self, scope: ConfigScope) {
+        self.io_errors.insert(scope);
+    }
+}
+
+fn config_fingerprint_changed(root: &Path, relative: &str, expected: &ConfigFingerprint) -> bool {
+    let full_path = root.join(relative);
+    match expected {
+        ConfigFingerprint::Missing => match std::fs::metadata(&full_path) {
+            Ok(metadata) => metadata.is_file(),
+            Err(error) if error.kind() == std::io::ErrorKind::NotFound => false,
+            Err(_) => true,
+        },
+        ConfigFingerprint::Exists => match std::fs::metadata(&full_path) {
+            Ok(metadata) => !metadata.is_file(),
+            Err(_) => true,
+        },
+        ConfigFingerprint::Content(expected_digest) => match std::fs::read_to_string(&full_path) {
+            Ok(source) => hex::encode(Sha256::digest(source.as_bytes())) != *expected_digest,
+            Err(_) => true,
+        },
+    }
+}
+
+fn read_config_dependencies(
+    store: &IndexStore,
+) -> crate::EngineResult<Option<PersistedConfigDependencies>> {
+    Ok(store
+        .resolver_state(CONFIG_DEPENDENCIES_KEY)?
+        .and_then(|raw| serde_json::from_str(&raw).ok()))
+}
+
+fn serialize_config_dependencies(
+    dependencies: &PersistedConfigDepend
```

**File**: `rust/crates/zg-engine/src/pipelines/indexing/graph_resolver/bindings.rs` (modified, +35/-9)
```diff
@@ -14,7 +14,7 @@
 #[cfg(test)]
 mod tests;
 use super::{
-    AliasBinding, Entry, HashSet, IndexStore, NameIndexEntry, Outcome, Resolution,
+    AliasBinding, ConfigScope, Entry, HashSet, IndexStore, NameIndexEntry, Outcome, Resolution,
     ResolutionSnapshot, Rule, RuleCaches, StoredPendingRef, SymbolType, alias_target_file,
     bind_hierarchy_member, collect_base_scopes, declares_in, importing_dir, is_type_scope,
     member_resolution, shadows_import, visible_scopes,
@@ -1675,8 +1675,7 @@ fn exported_value_name(
 }
 
 /// The workspace module prefix anchors Go imports; external packages stay external.
-fn go_module(root: &std::path::Path) -> Option<String> {
-    let source = std::fs::read_to_string(root.join("go.mod")).ok()?;
+fn parse_go_module(source: &str) -> Option<String> {
     source.lines().find_map(|line| {
         let mut words = line.split_whitespace();
         (words.next()? == "module")
@@ -1737,15 +1736,42 @@ fn enclosing_go_module(
     caches: &mut RuleCaches,
     file: u32,
 ) -> Option<(String, String)> {
-    let root = caches.source_root.as_ref()?;
+    let root = caches.source_root.clone()?;
     let mut directory = importing_dir(snapshot.file_path(file)?);
     loop {
-        let module = caches
-            .go_modules
-            .entry(directory.to_owned())
-            .or_insert_with(|| go_module(&root.join(directory)));
+        let module = if let Some(cached) = caches.go_modules.get(directory) {
+            cached.clone()
+        } else {
+            let relative = if directory.is_empty() {
+                "go.mod".to_owned()
+            } else {
+                format!("{directory}/go.mod")
+            };
+            let loaded = match std::fs::read_to_string(root.join(&relative)) {
+                Ok(source) => {
+                    caches
+                        .config_deps
+                        .record_content(ConfigScope::Go, &relative, &source);
+                    parse_go_module(&source)
+                }
+                Err(error) if error.kind() == std::io::ErrorKind::NotFound => {
+                    caches
+                        .config_deps
+                        .record_missing(ConfigScope::Go, &relative);
+                    None
+                }
+                Err(_) => {
+                    caches.config_deps.record_io_error(ConfigScope::Go);
+                    None
+                }
+            };
+            caches
+                .go_modules
+                .insert(directory.to_owned(), loaded.clone());
+            loaded
+        };
         if let Some(module) = module {
-            return Some((directory.to_owned(), module.clone()));
+            return Some((directory.to_owned(), module));
         }
         if directory.is_empty() {
             return None;
```

**File**: `rust/crates/zg-engine/src/pipelines/indexing/graph_resolver/csharp.rs` (modified, +77/-15)
```diff
@@ -64,6 +64,16 @@ pub(super) struct CSharpCaches {
     namespace_prefixes: Option<HashMap<String, HashSet<u32>>>,
 }
 
+impl CSharpCaches {
+    /// Clears graph-derived per-pass caches while retaining the disk-read
+    /// `.csproj` discovery and reference maps synced at the start of the sweep.
+    pub(super) fn reset_for_next_pass(&mut self) {
+        self.using_aliases.clear();
+        self.type_identities.clear();
+        self.namespace_prefixes = None;
+    }
+}
+
 /// Canonical C# namespace/type path: collapses dotted namespace segments
 /// (`Acme.Models::Worker`) into the same `::` form as nested namespaces
 /// (`Acme::Models::Worker`) and qualified type references
@@ -101,32 +111,84 @@ pub(super) fn sync_project_layout(
         }
         return Ok(());
     }
+    let layout = collect_project_layout(
+        dirs.iter().map(String::as_str),
+        root.as_path(),
+        caches,
+        signal,
+    )?;
+    super::throw_if_cancelled(signal)?;
+    let previous = store.resolver_state(PROJECT_LAYOUT_KEY)?;
+    let fingerprint = Value::Object(layout.clone()).to_string();
+    if previous.as_deref() != Some(fingerprint.as_str()) {
+        let requeue_language = previous
+            .as_deref()
+            .is_some_and(|old| project_ownership_changed(old, &layout));
+        // Atomically invalidate `sweep_complete` alongside the layout update so
+        // cancelling before resolution finishes still recovers on the next pass,
+        // even when all C# references were already pending (`requeued == 0`).
+        store.update_language_layout_state(
+            "csharp",
+            PROJECT_LAYOUT_KEY,
+            &fingerprint,
+            requeue_language,
+        )?;
+    }
+    Ok(())
+}
+
+/// Checks whether the `.csproj` project layout for already-indexed C#
+/// directories changed on disk, without projecting a full `ResolutionSnapshot`.
+pub(super) fn project_layout_changed_for_unchanged_index(
+    store: &IndexStore,
+    source_root: Option<&Path>,
+    signal: Option<&CancellationToken>,
+) -> crate::EngineResult<bool> {
+    let Some(root) = source_root else {
+        return Ok(false);
+    };
+    let Some(previous) = store.resolver_state(PROJECT_LAYOUT_KEY)? else {
+        return Ok(false);
+    };
+    let Ok(previous_map) = serde_json::from_str::<serde_json::Map<String, Value>>(&previous) else {
+        return Ok(true);
+    };
+    if previous_map.is_empty() {
+        return Ok(false);
+    }
+    let mut caches = RuleCaches {
+        source_root: Some(root.to_path_buf()),
+        ..RuleCaches::default()
+    };
+    let layout = collect_project_layout(
+        previous_map.keys().map(String::as_str),
+        root,
+        &mut caches,
+        signal,
+    )?;
+    Ok(layout != previous_map)
+}
+
+fn collect_project_layout<'a>(
+    dirs: impl IntoIterator<Item = &'a str>,
+    root: &Path,
+    caches: &mut RuleCaches,
+    signal: Option<&CancellationToken>,
+) -> crate::EngineResult<serde_json::Map<String, Value>> {
     let mut layout = serde_json::Map::new();
     for dir in dirs {
         super::throw_if_cancelled(signal)?;
-        let project = nearest_project(&dir, Some(root.as_path()), &mut caches.csharp.projects);
+        let project = nearest_project(dir, Some(root), &mut caches.csharp.projects);
         let references = match &project {
             CSharpProject::Single(path) => project_references(path, caches).clone(),
             _ => BTreeSet::new(),
         };
         layout.insert(
-            dir,
+            dir.to_owned(),
             serde_json::json!({"project": project.fingerprint(), "references": references}),
         );
     }
-    super::throw_if_cancelled(signal)?;
-    let previous = store.resolver_state(PROJECT_LAYOUT_KEY)?;
-    let fingerprint = Value::Object(layout.clone()).to_string();
-    if previous.as_deref() != Some(fingerprint.as_str()) {
-        if previous
-            .as_deref()
-            .is_some_and(|old| project_ownership_changed(old, &layout))
-        {
-            store.requeue_language_resolutions("csharp")?;
-        }
-        store.set_resolver_state(PROJECT_LAYOUT_KEY, &fingerprint)?;
-    }
-    Ok(())
+    Ok(layout)
 }
 
 fn project_ownership_changed(previous: &str, layout: &serde_json::Map<String, Value>) -> bool {
```

**File**: `rust/crates/zg-engine/src/pipelines/indexing/graph_resolver/module_config.rs` (modified, +55/-26)
```diff
@@ -3,11 +3,12 @@
 #[cfg(test)]
 mod tests;
 
+use std::collections::{HashMap, HashSet};
 use std::sync::Arc;
 
 use serde_json::{Map, Value};
 
-use super::{RuleCaches, importing_dir, join_specifier};
+use super::{ConfigScope, RuleCaches, importing_dir, join_specifier};
 
 #[derive(Clone, Default)]
 pub(super) struct TsConfig {
@@ -17,22 +18,28 @@ pub(super) struct TsConfig {
     pub paths_directory: String,
 }
 
+type TsConfigResult = Result<Option<Arc<TsConfig>>, ()>;
+
+#[derive(Default)]
+pub(super) struct TsConfigCache {
+    // A deep lookup can exhaust its budget where a direct lookup succeeds.
+    // Reusing a direct hit in the opposite direction would bypass the limit.
+    by_budget: HashMap<usize, HashMap<String, TsConfigResult>>,
+    visiting: HashSet<String>,
+}
+
 pub(super) fn read(caches: &mut RuleCaches, path: &str) -> Result<Option<Arc<Value>>, ()> {
-    let Some(root) = &caches.source_root else {
+    let Some(root) = caches.source_root.clone() else {
         return Ok(None);
     };
-    caches
-        .module_configs
-        .entry(path.to_owned())
-        .or_insert_with(|| {
-            let source = match std::fs::read_to_string(root.join(path)) {
-                Ok(source) => source,
-                Err(error) if error.kind() == std::io::ErrorKind::NotFound => return Ok(None),
-                Err(error) => {
-                    tracing::warn!(path, %error, "cannot read module configuration");
-                    return Err(());
-                }
-            };
+    if let Some(cached) = caches.module_configs.get(path) {
+        return cached.clone();
+    }
+    let loaded = match std::fs::read_to_string(root.join(path)) {
+        Ok(source) => {
+            caches
+                .config_deps
+                .record_content(ConfigScope::JsTs, path, &source);
             let options = jsonc_parser::ParseOptions {
                 allow_comments: true,
                 allow_trailing_commas: true,
@@ -56,29 +63,51 @@ pub(super) fn read(caches: &mut RuleCaches, path: &str) -> Result<Option<Arc<Val
                     Err(())
                 }
             }
-        })
-        .clone()
+        }
+        Err(error) if error.kind() == std::io::ErrorKind::NotFound => {
+            caches.config_deps.record_missing(ConfigScope::JsTs, path);
+            Ok(None)
+        }
+        Err(error) => {
+            caches.config_deps.record_io_error(ConfigScope::JsTs);
+            tracing::warn!(path, %error, "cannot read module configuration");
+            Err(())
+        }
+    };
+    caches
+        .module_configs
+        .insert(path.to_owned(), loaded.clone());
+    loaded
 }
 
-pub(super) fn typescript(caches: &mut RuleCaches, path: &str) -> Result<Option<Arc<TsConfig>>, ()> {
+pub(super) fn typescript(caches: &mut RuleCaches, path: &str) -> TsConfigResult {
     typescript_inner(caches, path, 32)
 }
 
-fn typescript_inner(
-    caches: &mut RuleCaches,
-    path: &str,
-    remaining: usize,
-) -> Result<Option<Arc<TsConfig>>, ()> {
+fn typescript_inner(caches: &mut RuleCaches, path: &str, remaining: usize) -> TsConfigResult {
     if remaining == 0 {
         return Err(());
     }
-    if let Some(config) = caches.tsconfigs.get(path) {
+    if let Some(config) = caches
+        .tsconfigs
+        .by_budget
+        .get(&remaining)
+        .and_then(|entries| entries.get(path))
+    {
         return config.clone();
     }
-    // A cycle re-enters this sentinel and fails instead of recursing forever.
-    caches.tsconfigs.insert(path.to_owned(), Err(()));
+    // Detect a cycle by path even though each recursive call has a new budget.
+    if !caches.tsconfigs.visiting.insert(path.to_owned()) {
+        return Err(());
+    }
     let result = load_typescript(caches, path, remaining - 1).map(|config| config.map(Arc::new));
-    caches.tsconfigs.insert(path.to_owned(), result.clone());
+    caches.tsconfigs.visiting.remove(path);
+    caches
+        .tsconfigs
+        .by_budget
+        .entry(remaining)
+        .or_default()
+        .insert(path.to_owned(), result.clone());
     result
 }
 
```

**File**: `rust/crates/zg-engine/src/pipelines/indexing/graph_resolver/rust_types.rs` (modified, +29/-4)
```diff
@@ -9,7 +9,9 @@ use tree_sitter::{Node, Parser};
 
 use crate::domain::EntityId;
 
-use super::{IndexStore, ResolutionSnapshot, RuleCaches, is_type_scope};
+use super::{
+    ConfigDependencies, ConfigScope, IndexStore, ResolutionSnapshot, RuleCaches, is_type_scope,
+};
 
 #[derive(Default)]
 pub(super) struct TypeCache {
@@ -19,6 +21,17 @@ pub(super) struct TypeCache {
     crate_directories: HashMap<String, Option<String>>,
 }
 
+impl TypeCache {
+    /// Clears graph-derived type/import caches between convergence passes while
+    /// retaining `crate_directories` so `Cargo.toml` discovery stays consistent
+    /// with `config_deps`.
+    pub(super) fn reset_for_next_pass(&mut self) {
+        self.identities.clear();
+        self.imports.clear();
+        self.modules.clear();
+    }
+}
+
 #[derive(Default)]
 struct Imports {
     named: HashMap<String, Option<String>>,
@@ -84,6 +97,7 @@ fn identity_inner(
                 source,
                 caches.source_root.as_deref(),
                 &mut caches.rust_types.crate_directories,
+                &mut caches.config_deps,
             )
         })
         .clone();
@@ -329,9 +343,10 @@ impl Module {
         file: &str,
         root: Option<&Path>,
         directories: &mut HashMap<String, Option<String>>,
+        config_deps: &mut ConfigDependencies,
     ) -> Self {
         let parent = super::importing_dir(file);
-        let crate_directory = nearest_crate(parent, root, directories);
+        let crate_directory = nearest_crate(parent, root, directories, config_deps);
         let inferred = file
             .rsplit_once("/src/")
             .map(|(prefix, _)| format!("{prefix}/src"));
@@ -420,6 +435,7 @@ fn nearest_crate(
     directory: &str,
     root: Option<&Path>,
     cache: &mut HashMap<String, Option<String>>,
+    config_deps: &mut ConfigDependencies,
 ) -> Option<String> {
     let root = root?;
     let mut current = directory;
@@ -429,8 +445,17 @@ fn nearest_crate(
             break found.clone();
         }
         visited.push(current.to_owned());
-        if root.join(current).join("Cargo.toml").is_file() {
-            break Some(current.to_owned());
+        let relative = slash_join(current, "Cargo.toml");
+        match std::fs::metadata(root.join(&relative)) {
+            Ok(metadata) if metadata.is_file() => {
+                config_deps.record_exists(ConfigScope::Rust, &relative);
+                break Some(current.to_owned());
+            }
+            Ok(_) => config_deps.record_missing(ConfigScope::Rust, &relative),
+            Err(error) if error.kind() == std::io::ErrorKind::NotFound => {
+                config_deps.record_missing(ConfigScope::Rust, &relative);
+            }
+            Err(_) => config_deps.record_io_error(ConfigScope::Rust),
         }
         if current.is_empty() {
             break None;
```

**File**: `rust/crates/zg-engine/src/pipelines/indexing/pipeline.rs` (modified, +40/-1)
```diff
@@ -156,11 +156,22 @@ pub(super) struct TimedScan {
     pub elapsed: Duration,
 }
 
+#[cfg(test)]
 pub(super) async fn index_workspace_with_snapshot(
     context: &IndexingContext<'_>,
     snapshot: Option<TimedScan>,
     deferred: BTreeMap<CollectionKind, EngineError>,
 ) -> Result<IndexResult, EngineError> {
+    index_workspace_with_snapshot_and_files_digest(context, snapshot, deferred)
+        .await
+        .map(|(result, _)| result)
+}
+
+pub(super) async fn index_workspace_with_snapshot_and_files_digest(
+    context: &IndexingContext<'_>,
+    snapshot: Option<TimedScan>,
+    deferred: BTreeMap<CollectionKind, EngineError>,
+) -> Result<(IndexResult, Option<String>), EngineError> {
     validate_context(context, &deferred)?;
     let mut operation = IndexOperationState {
         extraction: context.extractor.start_operation(),
@@ -256,7 +267,10 @@ pub(super) async fn index_workspace_with_snapshot(
             embedding: None,
         },
     );
-    Ok(result)
+    let unchanged_files_digest = (passes.len() == 1)
+        .then(|| passes[0].unchanged_files_digest.clone())
+        .flatten();
+    Ok((result, unchanged_files_digest))
 }
 
 pub(crate) async fn get_workspace_index_status(
@@ -361,6 +375,7 @@ struct IndexPassResult {
     stats: IndexWriteStats,
     skipped: Vec<SkippedFile>,
     skipped_counts: std::collections::BTreeMap<String, usize>,
+    unchanged_files_digest: Option<String>,
 }
 
 #[derive(Default)]
@@ -520,6 +535,8 @@ async fn run_index_pass(
         diff.deleted.len(),
     );
 
+    let unchanged_files_digest = unchanged_files_watermark(context, &diff, &all_stored)?;
+
     // Preparation-time skips join the samples the scan already collected.
     skipped.append(&mut stats.skipped);
     skipped.truncate(MAX_SKIPPED_FILE_SAMPLES);
@@ -532,9 +549,28 @@ async fn run_index_pass(
         stats,
         skipped,
         skipped_counts,
+        unchanged_files_digest,
     })
 }
 
+/// Computes the canonical file-store watermark only when graph resolution is
+/// enabled and no content or deletion mutations remain (mtime-only snapshot
+/// refreshes preserve id, path, status, entity count, and content hash).
+fn unchanged_files_watermark(
+    context: &IndexingContext<'_>,
+    diff: &DiffPlan,
+    all_stored: &[FileRecord],
+) -> Result<Option<String>, EngineError> {
+    if context.storage.graph_enabled() && diff.pending_count() == 0 && diff.deleted.is_empty() {
+        Ok(Some(crate::storage::files_watermark_digest(
+            all_stored,
+            context.signal.as_ref(),
+        )?))
+    } else {
+        Ok(None)
+    }
+}
+
 fn delete_stale_files(
     context: &IndexingContext<'_>,
     deleted: &[FileRecord],
@@ -3347,6 +3383,7 @@ mod tests {
             },
             skipped: Vec::new(),
             skipped_counts: std::collections::BTreeMap::default(),
+            unchanged_files_digest: None,
         };
         let retry = IndexPassResult {
             files_scanned: 1,
@@ -3357,6 +3394,7 @@ mod tests {
                 SkippedFileReason::Binary,
             )],
             skipped_counts: [("binary".to_owned(), 1)].into_iter().collect(),
+            unchanged_files_digest: None,
         };
 
         let result =
@@ -3390,6 +3428,7 @@ mod tests {
                 skipped_counts: [(skip_reason_key(reason).to_owned(), count)]
                     .into_iter()
                     .collect(),
+                unchanged_files_digest: None,
             };
         let passes = vec![
             pass(
```

**File**: `rust/crates/zg-engine/src/pipelines/indexing/resolution_tests.rs` (modified, +1179/-0)
```diff
@@ -2237,3 +2237,1182 @@ fn csharp_global_qualifiers_wait_for_hidden_parent_types() {
     resolve_pending(&store, Some(home.path()), None).expect("recovered sweep");
     assert_eq!(call_target_files(&store, &owner), vec![library, library]);
 }
+
+#[test]
+fn needs_resolution_sweep_skips_completed_sweeps_and_recovers_after_cancel_or_csproj_change() {
+    use super::graph_resolver::needs_resolution_sweep;
+
+    let home = tempfile::tempdir().expect("workspace");
+    for project in ["App", "Lib"] {
+        std::fs::create_dir(home.path().join(project)).expect("project directory");
+    }
+    let app_csproj = home.path().join("App/App.csproj");
+    std::fs::write(&app_csproj, "<Project/>").expect("app project");
+    std::fs::write(home.path().join("Lib/Lib.csproj"), "<Project/>").expect("lib project");
+    let store = open(&home.path().join("index"));
+    index_source(
+        &store,
+        "Lib/Worker.cs",
+        "class Worker { public static void Run() {} }",
+    );
+    let caller = index_source(
+        &store,
+        "App/Caller.cs",
+        "class Caller { void Go() { Worker.Run(); } }",
+    );
+    let owner = pending_call_owner(&store, caller, "Run");
+    store.clear_stale_resolutions().expect("clear build stale");
+
+    assert!(
+        needs_resolution_sweep(&store, Some(home.path()), None).expect("initial check"),
+        "fresh index requires an initial resolution sweep"
+    );
+
+    // A cancelled sweep must not mark completion so the next 0-change pass finishes it.
+    let cancelled = CancellationToken::new();
+    cancelled.cancel();
+    let error =
+        resolve_pending(&store, Some(home.path()), Some(&cancelled)).expect_err("cancelled sweep");
+    assert_eq!(error.code(), crate::EngineError::CANCELLED);
+    assert!(
+        needs_resolution_sweep(&store, Some(home.path()), None).expect("post-cancel check"),
+        "cancelled sweep must leave sweep pending"
+    );
+
+    // A completed sweep clears the requirement when nothing changes on disk.
+    resolve_pending(&store, Some(home.path()), None).expect("complete sweep");
+    assert!(
+        !needs_resolution_sweep(&store, Some(home.path()), None).expect("post-sweep check"),
+        "unchanged workspace skips redundant sweeps"
+    );
+    assert!(
+        call_target_files(&store, &owner).is_empty(),
+        "without ProjectReference, cross-project call stays unresolved"
+    );
+
+    // Updating .csproj out of band (with 0 source edits) must trigger a new sweep.
+    std::fs::write(
+        &app_csproj,
+        r#"<Project><ItemGroup><ProjectReference Include="../Lib/Lib.csproj"/></ItemGroup></Project>"#,
+    )
+    .expect("add project reference");
+    assert!(
+        needs_resolution_sweep(&store, Some(home.path()), None).expect("csproj change check"),
+        "out-of-band .csproj edit must request a sweep"
+    );
+    resolve_pending(&store, Some(home.path()), None).expect("csproj recovery sweep");
+    assert!(
+        !needs_resolution_sweep(&store, Some(home.path()), None).expect("settled after csproj"),
+        "settled again after updating project fingerprint"
+    );
+    assert_eq!(call_target_files(&store, &owner).len(), 1);
+}
+
+#[test]
+fn single_sweep_converges_java_static_import_and_same_page_ts_inheritance() {
+    use super::graph_resolver::needs_resolution_sweep;
+
+    // 1. Java static import must disambiguate the bare call in a single sweep.
+    let java_home = tempfile::tempdir().expect("java workspace");
+    let java_store = open(java_home.path());
+    let util = index_source(
+        &java_store,
+        "com/acme/Util.java",
+        "package com.acme;\n\npublic class Util {\n  public static void work() {}\n}\n",
+    );
+    index_source(
+        &java_store,
+        "com/acme/Helper.java",
+        "package com.acme;\n\npublic class Helper {\n  public static void work() {}\n}\n",
+    );
+    let app = index_source(
+        &java_store,
+        "com/acme/App.java",
+        "package com.acme;\n\nimport static com.acme.Util.work;\n\nclass App {\n  void run() {\n    work();\n  }\n}\n",
+    );
+    let java_owner = pending_call_owner(&java_store, app, "work");
+    resolve_pending(&java_store, None, None).expect("single java sweep");
+    assert_eq!(
+        call_target_files(&java_store, &java_owner),
+        vec![util],
+        "Java static import call must converge in one sweep before sweep_complete is set"
+    );
+    assert!(!needs_resolution_sweep(&java_store, None, None).expect("java settled"));
+
+    // 2. TypeScript import + extends + super call on the SAME page (0 padding) must converge in one sweep.
+    let ts_home = tempfile::tempdir().expect("ts workspace");
+    let ts_store = open(ts_home.path());
+    let base = index_source(&ts_store, "base.ts", "export class Part { layout() {} }\n");
+    index_source(&ts_store, "other.ts", "export class Part {}\n");
+    let child = index_source(
+        &ts_store,
+        "child.ts",
+       
```

---

### Incident Patch 2: `88dc3af0` (2026-12-29)
**Commit Message**: fix(benchmarks): correct retrieval labels and require exact pilot file paths (#519)

* fix(benchmarks): correct retrieval labels and compare evidence at fixed byte budgets

* docs(benchmarks): explain reviewed scoring, exclusions and replay limits

* fix(benchmarks): remove fixed reading budgets from retrieval scoring

Use the full preview for scoring and keep output bytes as measurements. Validate optional evidence roles independently so older SWE reports remain comparable.

* docs(benchmarks): clarify that output size is a measurement

* fix(benchmarks): correct Quarry callback and API labels and bind traces to Gold

Pin Quarry v3 to v2. Include the stored dialer type and score only the two public API comments for the documentation query. Keep the published projection and validate historical reports against their own revision.

Bind new stage summaries to the Gold checksum. Check per-call eligibility and target identities before showing coverage, and keep quality scores available when trace evidence is stale.

* docs(benchmarks): describe Quarry v3 and stage replay checks

* fix(benchmarks): bind stage traces to responses and report per-metric counts accurately

Check the raw res

**File**: `.github/scripts/retrieval-pr-comment.mjs` (modified, +60/-29)
```diff
@@ -14,13 +14,18 @@ import {
   PDF_MODEL,
   PDF_CORPUS_ID,
   validatePdfIdentity,
+  validatePdfReview,
 } from "../../benchmarks/zg-retrieval/reports/pdf.mjs";
 import { QA_SCORING } from "../../benchmarks/zg-retrieval/core/suite.mjs";
 import { sha256 } from "../../benchmarks/zg-retrieval/core/io.mjs";
 import { validateIndexCounts } from "../../benchmarks/zg-retrieval/core/index-counts.mjs";
 import { validateIndexSettings } from "../../benchmarks/zg-retrieval/core/index-settings.mjs";
-import { pilotCorpusIds } from "../../benchmarks/zg-retrieval/expansion/datasets.mjs";
 import {
+  pilotCorpusIds,
+  pilotDisputes,
+} from "../../benchmarks/zg-retrieval/expansion/datasets.mjs";
+import {
+  LEGACY_PILOT_QA_SCORING,
   PILOT_FILE_RECALL_METRICS,
   PILOT_NAMES,
   PILOT_QA_SCORING,
@@ -256,9 +261,10 @@ function comparisonSuites({ includesAacr, includesPdf }) {
   ];
 }
 
-// Schema 4 spans two scoring protocols. Identify the historical harness by
-// its pinned suite blob without importing code from the workflow run.
+// Identify the scoring rules from pinned files without loading harness code.
+// #546 switched code to line coverage before the reviewed pilot labels landed.
 const V2_SUITE_BLOB = "5d78048992cf88c13b3ac89fda2c16f37a45d5fb";
+const UNREVIEWED_PILOT_CONFIG = "3863365b426299353de38d0426730e8c57159a9d";
 const V2_QA_SCORING = { version: 2, entity_match: "contains" };
 const V2_PILOT_QA_SCORING = {
   ...V2_QA_SCORING,
@@ -274,6 +280,7 @@ export function validateComparison(
     includesPdf = false,
     includesAacr = false,
     aacrGoldBlob,
+    pilotConfigBlob,
     scoringVersion = report.qa_scoring?.version ??
       report.pilot_qa_scoring?.version,
   } = {},
@@ -367,7 +374,11 @@ export function validateComparison(
   );
   const qaScoring = scoringVersion === 2 ? V2_QA_SCORING : QA_SCORING;
   const pilotScoring =
-    scoringVersion === 2 ? V2_PILOT_QA_SCORING : PILOT_QA_SCORING;
+    scoringVersion === 2
+      ? V2_PILOT_QA_SCORING
+      : pilotConfigBlob === UNREVIEWED_PILOT_CONFIG
+        ? LEGACY_PILOT_QA_SCORING
+        : PILOT_QA_SCORING;
   const hasQa =
     Object.hasOwn(report, "qa_scoring") ||
     report.rows.some(
@@ -406,10 +417,12 @@ export function validateComparison(
   for (const [name, gold] of Object.entries(goldIdentities)) {
     if (!(includesAacr && name === "aacr")) {
       assert.ok(PILOT_NAMES.includes(name), "Unknown pilot Gold identity");
-      assert.equal(
-        gold?.id,
-        `${PILOT_SUITES[name].suite}-entity-v${PILOT_SUITES[name].goldVersion}`,
-      );
+      const { suite, goldVersion, baseGoldVersion } = PILOT_SUITES[name];
+      const version =
+        pilotScoring === PILOT_QA_SCORING
+          ? goldVersion
+          : (baseGoldVersion ?? goldVersion);
+      assert.equal(gold?.id, `${suite}-entity-v${version}`);
     }
     assert.match(
       gold?.sha256 ?? "",
@@ -485,6 +498,7 @@ export function validateComparison(
     }
   }
   for (const suite of suites) {
+    const disputes = pilotDisputes(suite, pilotQaGold[suite]?.id);
     for (const mode of ["hybrid", "fts", "vector"]) {
       const matches = report.rows.filter(
         (row) => row?.suite === suite && row.mode === mode,
@@ -520,6 +534,17 @@ export function validateComparison(
         };
       }
       const validated = { suite, mode, model, metrics };
+      if (suite === "pdf" && row.review_diagnostic !== undefined)
+        validated.review_diagnostic = Object.fromEntries(
+          ["baseline", "candidate"].map((side) => [
+            side,
+            validatePdfReview(
+              row.review_diagnostic?.[side],
+              pdfIdentity.profile,
+              metrics.page_recall_at_10[side],
+            ),
+          ]),
+        );
       if (hasControls && suite === "aacr")
         validated.controls = validateLegacyControls(row, legacy.controls);
       else
@@ -544,6 +569,13 @@ export function validateComparison(
             ? legacy.scope.semantic_queries
             : PILOT_SUITES[suite].taskCount;
         assert.ok(diagnostic, "Missing pilot Entity diagnostic");
+        if (disputes?.excluded.length)
+          for (const side of ["baseline", "candidate"])
+            assert.equal(
+              diagnostic[side]?.eligible_tasks,
+              disputes.eligible,
+              `Reviewed ${PILOT_SUITES[suite].report.comparison} scores require ${disputes.eligible} undisputed questions`,
+            );
         if (suite === "aacr")
           assert.ok(
             diagnostic.baseline && diagnostic.candidate,
@@ -567,6 +599,11 @@ export function validateComparison(
       rows.push(validated);
     }
   }
+  if (includesPdf)
+    assert.ok(
+      [0, 3].includes(rows.filter((row) => row.review_diagnostic).length),
+      "Incomplete PDF review diagnostics",
+    );
   // Whitelist data passed to the trusted renderer; artifact Markdown and URLs
   // are never published, interpreted as code, or used to choose the target PR.
```

**File**: `.github/scripts/retrieval-pr-comment.test.mjs` (modified, +94/-3)
```diff
@@ -17,6 +17,7 @@ import { summarizeIndexCounts } from "../../benchmarks/zg-retrieval/core/index-c
 import { summarizeIndexSettings } from "../../benchmarks/zg-retrieval/core/index-settings.mjs";
 import { pilotCorpusIds } from "../../benchmarks/zg-retrieval/expansion/datasets.mjs";
 import {
+  LEGACY_PILOT_QA_SCORING,
   PILOT_FILE_RECALL_METRICS,
   PILOT_QA_SCORING,
   PILOT_SUITES,
@@ -104,7 +105,7 @@ function addPilotQa(payload, name) {
     sha256: "a".repeat(64),
   };
   const diagnostic = {
-    eligible_tasks: 1,
+    eligible_tasks: name === "quarry" ? 18 : 1,
     entity: {
       ...Object.fromEntries(QA_ENTITY_METRICS.map(([, key]) => [key, 0.25])),
       metric_task_counts: Object.fromEntries(
@@ -154,6 +155,21 @@ const report = {
 };
 for (const name of Object.keys(PILOT_SUITES)) addPilotQa(report, name);
 
+test("publisher requires 18 undisputed Quarry questions on both sides", () => {
+  const value = structuredClone(report);
+  const pair = value.rows.find((r) => r.suite === "quarry").entity_diagnostic;
+  const checked = validateComparison(value, request);
+  assert.deepEqual(
+    checked.rows.find((r) => r.suite === "quarry").entity_diagnostic,
+    pair,
+  );
+  for (const side of ["baseline", "candidate"]) {
+    pair[side].eligible_tasks = 20;
+    assert.throws(() => validateComparison(value, request), /18 undisputed/);
+    pair[side].eligible_tasks = 18;
+  }
+});
+
 function fiveSuiteReport(profile = "small") {
   const value = structuredClone(report);
   value.schema_version = 4;
@@ -175,6 +191,7 @@ function fiveSuiteReport(profile = "small") {
 
 // Scoring metadata and Quarry Hybrid row from #540, run 50242374815.
 const v2Blob = "5d78048992cf88c13b3ac89fda2c16f37a45d5fb";
+const unreviewedConfig = "3863365b426299353de38d0426730e8c57159a9d";
 const { quarry, ...v2Metadata } = JSON.parse(
   await readFile(
     new URL(
@@ -192,27 +209,48 @@ test("schema 4 publishing follows the pinned scoring protocol", async (t) => {
   );
   const current = fiveSuiteReport();
   current.qa_scoring = { ...QA_SCORING };
+  const unreviewed = {
+    ...historical,
+    qa_scoring: current.qa_scoring,
+    pilot_qa_scoring: LEGACY_PILOT_QA_SCORING,
+  };
   const checked = validateComparison(historical, request, {
     includesPdf: true,
   });
   assert.equal(checked.rows.length, 15);
   assert.deepEqual(checked.qa_scoring, v2Metadata.qa_scoring);
   assert.deepEqual(checked.pilot_qa_scoring, v2Metadata.pilot_qa_scoring);
-  for (const [value, blob, expected] of [
+  for (const [value, blob, expected, config] of [
     [historical, v2Blob, /Entity scoring v2 requires full byte coverage/],
+    [
+      unreviewed,
+      undefined,
+      /Entity scoring v3 requires full line coverage/,
+      unreviewedConfig,
+    ],
     [current, undefined, /Entity scoring v3 requires full line coverage/],
     [historical, undefined, /Failed \/ incomplete/],
     [current, v2Blob, /Failed \/ incomplete/],
+    [current, undefined, /Failed \/ incomplete/, unreviewedConfig],
+    [unreviewed, undefined, /Failed \/ incomplete/],
+    [
+      { ...current, pilot_qa_gold: unreviewed.pilot_qa_gold },
+      undefined,
+      /Failed \/ incomplete/,
+    ],
   ]) {
     const x = await fixture(t);
     x.workflow = currentWorkflow;
     x.suiteBlob = blob;
+    x.configBlob = config;
     await x.write("comparison/summary.json", value);
     await publish(x);
     const body = x.messages()[0][1].body;
     assert.match(body, expected);
     if (value === historical && blob === v2Blob)
       assert.doesNotMatch(body, /full line coverage/);
+    if (value === unreviewed && config === unreviewedConfig)
+      assert.doesNotMatch(body, /disputed queries|exact relative paths/);
   }
   for (const [swe, pilot] of [
     [historical, current],
@@ -238,6 +276,7 @@ function legacyReport({ pdf = true, queries = 10 } = {}) {
   const value = pdf ? fiveSuiteReport() : structuredClone(report);
   value.schema_version = pdf ? 3 : 2;
   value.pilot_qa_scoring = structuredClone(v2Metadata.pilot_qa_scoring);
+  value.pilot_qa_gold = structuredClone(v2Metadata.pilot_qa_gold);
   value.aacr_scope = {
     run_queries: queries,
     semantic_queries: queries === 7 ? 6 : 8,
@@ -259,10 +298,11 @@ function legacyReport({ pdf = true, queries = 10 } = {}) {
     baseline: { file_recall_at_10: 1, entity_recall_at_10: 1 },
     candidate: { file_recall_at_10: 0.5, entity_recall_at_10: null },
   });
-  for (const row of report.rows.filter((row) => row.suite === "quarry"))
+  for (const row of report.rows.filter((row) => row.suite === "beir"))
     value.rows.push({
       ...structuredClone(row),
       suite: "aacr",
+      model: models.sweqa,
       lookup_control: control("Q09"),
       ...(queries === 10
         ? { additional_lookup_controls: [control("Q213")] }
@@ -495,6 +535,21 @@ test("current pinned workflow requires all fifteen rows and validates PDF identi
   const x = await fixture(t);
   x.workflow = currentWorkflow;

```

**File**: `benchmarks/zg-retrieval/AGENTS.md` (added, +18/-0)
```diff
@@ -0,0 +1,18 @@
+# Retrieval-only benchmark
+
+Apply the [benchmark rules](../AGENTS.md) and [QA authoring and matching guide](../docs/benchmark-gold-authoring-and-matching.md) to this suite.
+
+## Reviewing questions and Gold
+
+- Read the original query and check its premise against the pinned source. If the source contradicts it, record the dispute and evidence. Keep the query in the run and explain any exclusion from reviewed scores.
+- Check File and Entity targets separately. Cite the source location that answers the question. For example, a query about a documented API guarantee needs the relevant documentation. A caller or an implementation that shares the keywords may only provide context.
+- Check for missing answers in the declared annotation sources. Distinguish direct evidence from supporting material. State which alternatives are interchangeable and which pieces must be retrieved together. Record unresolved spans without guessing.
+- Never derive Gold from a search engine's rankings. If saved results suggest an omission, review the source independently of mode and rank, record the review scope and retain the published labels.
+
+## Changing scoring or reports
+
+- Match the full repository-relative path and preserve native ranks. Keep legacy matching confined to explicitly labeled historical comparisons. Do not tune labels, exclusions or scoring to favor a mode.
+- Keep each metric's denominator and reasons for unscored cases in JSON. Show scores in comparison tables. Assign zero only to a confirmed miss in valid results.
+- Check that stage evidence belongs to the same Gold and raw responses as the report. When it cannot be verified, show unavailable coverage and preserve the retrieval scores.
+- Cover a correction with both a true match and a plausible false match, or a valid and an invalid artifact for report changes. Run the relevant suite tests.
+- Version changes to questions, Gold or scoring semantics. In the PR, cite the evidence, explain which results change and compare old and new rules on identical saved responses when available. Describe any limits of the replay. Do not attribute rescoring gains to the search engine.
```

**File**: `benchmarks/zg-retrieval/README.md` (modified, +8/-1)
```diff
@@ -84,14 +84,20 @@ The frozen small selection uses annotation metadata, not retrieval scores. Both
 | Code/text File/Entity Hit@1/5/10, Recall@1/5/10, MRR@10, nDCG@10 | Average five calls within each question, then give scored questions equal weight. PR SWE-QA20 rows use QA diagnostic labels; legacy File scores stay separate. |
 | PDF File MRR@10; Page Recall@10, MRR@10, nDCG@10, Recall@100, MRR@100 | Give every selected query's single call equal weight within each mode (50 small / 318 full). File ranks retain native entity positions; page ranks are independent, distinct-page positions. Original positive grades define relevance; nDCG uses the original linear grades. Page MRR@100 averages reciprocal ranks across queries using the first 100 exported pages; Page MRR@10 uses the first ten. |
 | Stable Top 10 | Code/text: the five ordered public result locations match exactly. PDF: N/A; one call does not measure repeat stability. |
-| Mean output (KiB) | Public MCP text or PDF CLI stdout UTF-8 bytes / 1024. Use successful fifth calls for code/text and the sole successful call per query/mode for PDF. |
+| Mean output (KiB) | Public MCP text or PDF CLI stdout UTF-8 bytes / 1024. Use successful fifth calls for code/text and the sole successful call per query/mode for PDF. Output size is reported separately and does not affect scores. |
 | Avg / P50 RT (ms) | All successful search calls, excluding indexing. Fixed mode order and shared caches prevent interpreting this as a controlled speed comparison. |
 | Indexed Entities / Fragments | Sum each independently built index once, without multiplying by modes or repetitions. Missing counts remain N/A. |
 
 Repeated chunks keep their native ranks. A single result in the same file must cover the entire Gold span. SWE-QA20 and Quarry use inclusive line ranges, including single-line targets. BEIR and DuRetrieval use verified UTF-8 byte ranges. Partial overlap is a miss. Full HR scores original page judgments, not the older pilot's Entity text-containment rule. Unknown matches, missing annotations and parsing failures do not become zero scores. Gold and reports stay outside indexed sources. These development datasets diagnose retrieval regressions; their recorded positives do not establish exhaustive answer coverage. Suite scores remain separate rather than pooled across datasets.
 
 Frozen SWE-QA20 inputs are [the source lock](data/source.lock.json), [queries](data/queries.jsonl), [protocol](configs/protocol.json) and [Gold](gold/). Protocol `sweqa20-zg-rust-three-modes-mcp-full-v8` uses report schema 7. Code Entity scoring v3 counts single-line targets on either result boundary and ignores columns. Distinct definitions on the same line can receive credit together. Compare matching protocols and Gold versions; legacy SWE-QA20 File nDCG retains its repository macro average.
 
+### Reading the reviewed scores
+
+- [Pilot schema 4](expansion/README.md#gold-and-scoring) requires exact relative paths for reviewed scores. Quarry and DuRetrieval also show published scores. Of 20 Quarry queries, 18 are eligible. Each metric averages only the queries it can score.
+- **Evidence roles v1** reports direct and supporting Recall@10 separately for [five queries](metrics/evidence-roles.mjs). Matching any alternative satisfies its group once per call. These AI judgments await owner review and leave Entity scores unchanged.
+- **PDF review v1** adds Page Recall@10 excluding #201 and #206 (48 small or 316 full). The [review notes](reports/pdf.mjs) explain why the cited quantities differ from those requested. Official scores are unchanged. The review covers only a subset of questions.
+
 See [SWE-QA20 design](zg-retrieval-only-sweqa20-design.md), [pilot data and scoring](expansion/README.md), [QA labels](gold/qa-pairs.md) and [matching / nDCG reference](../docs/retrieval-only-qa-reference.md) for full definitions.
 
 ## Gold coverage by retrieval stage
@@ -119,6 +125,7 @@ Stage counts average each question's five observations, then sum across question
 - The runner starts its isolated daemon with `ZG_TRACE_STAGES=1` and `ZG_TRACE_PATHS` (repository-relative watched paths, without Gold labels or target coordinates). Setting only the client environment does not reconfigure an existing daemon.
 - The engine looks up paths directly and returns captures in MCP `_meta.zg_stage_trace`; CLI capture uses `[ZG_STAGE]` records on stderr. ZG writes no diagnostic files. The benchmark retains `gold-stages.json` outside the searchable corpus.
 - Stage summary schema 2 counts Gold once per question. Schema 1 accumulated target-call counts; rebuild from saved calls instead of dividing by an assumed repeat count. The old `static_top10` field kept static rules enabled and cannot be relabeled as the current RRF comparison.
+- After rescoring, rebuild traces from captures covering the revised paths. The viewer checks Gold identity, targets, eligibility and `responses_sha256`, a digest of raw response hashes by qu
```

**File**: `benchmarks/zg-retrieval/engines/zg/report.mjs` (modified, +24/-7)
```diff
@@ -30,7 +30,10 @@ import {
 import { markdownReport } from "../../reports/zg.mjs";
 import { readStageTrace } from "../../core/gold-stage-capture.mjs";
 import { scoreGoldStages } from "../../metrics/gold-stages.mjs";
-import { writeGoldStages } from "../../reports/gold-stages.mjs";
+import {
+  stageResponseHash,
+  writeGoldStages,
+} from "../../reports/gold-stages.mjs";
 import { summarizeIndexCounts } from "../../core/index-counts.mjs";
 import { summarizeIndexSettings } from "../../core/index-settings.mjs";
 import {
@@ -40,6 +43,7 @@ import {
   summarizeRepeatedQaRetrieval,
   summarizeQaRetrieval,
 } from "../../metrics/entities.mjs";
+import { reviewedEvidence } from "../../metrics/evidence-roles.mjs";
 
 async function findRuns(directory) {
   const runs = [];
@@ -410,6 +414,7 @@ export async function aggregate(directory, { expectedTasks } = {}) {
           `${call.task_id}/${call.mode}/${call.repetition}`,
           scoreGoldStages({
             capture,
+            rawSha256: call.raw_sha256,
             pair,
             items: score.items ?? [],
             taskId: call.task_id,
@@ -537,8 +542,12 @@ export async function aggregate(directory, { expectedTasks } = {}) {
               repeats,
               suite.file_gold[row.task_id].targets,
             );
+      const roles =
+        !invalidRepeat &&
+        reviewedEvidence(repeats, row.task_id, suite.qa_pairs[row.task_id]);
       return {
         ...qualityRow,
+        ...(roles ? { evidence_roles: roles } : {}),
         quality_mean: qualityMean,
         qa_quality_mean:
           invalidRepeat || repeats.length !== suite.protocol.repetitions
@@ -631,6 +640,7 @@ export async function aggregate(directory, { expectedTasks } = {}) {
   );
   const report = {
     schema_version: 7,
+    evidence_roles_version: 1,
     file_retrieval_contract: FILE_RETRIEVAL_CONTRACT,
     preview: suite.protocol.preview,
     quality_repetition: suite.protocol.quality_repetition,
@@ -656,6 +666,13 @@ export async function aggregate(directory, { expectedTasks } = {}) {
   };
   if (manifests.some(({ gold_stages }) => gold_stages)) {
     const calls = [];
+    // Shards without capture still have real responses.
+    const hashes = new Map(
+      observations.map(({ task_id, mode, repetition, raw_sha256 }) => [
+        `${task_id}/${mode}/${repetition}`,
+        raw_sha256,
+      ]),
+    );
     for (const taskId of expected) {
       const pair = suite.qa_pairs[taskId];
       const qualification = goldStageQualification(pair);
@@ -665,10 +682,12 @@ export async function aggregate(directory, { expectedTasks } = {}) {
           repetition <= suite.protocol.repetitions;
           repetition++
         ) {
+          const key = `${taskId}/${mode}/${repetition}`;
           calls.push(
-            goldStageCalls.get(`${taskId}/${mode}/${repetition}`) ??
+            goldStageCalls.get(key) ??
               scoreGoldStages({
                 capture: null,
+                rawSha256: hashes.get(key),
                 pair,
                 items: [],
                 taskId,
@@ -680,11 +699,9 @@ export async function aggregate(directory, { expectedTasks } = {}) {
         }
       }
     }
-    report.gold_stages = await writeGoldStages(
-      directory,
-      calls,
-      report.qa_scoring,
-    );
+    // Only the fifth raw response hash survives in each report row.
+    report.responses_sha256 = stageResponseHash(observations);
+    report.gold_stages = await writeGoldStages(directory, calls, report);
   }
   await writeFile(
     join(directory, "scores.jsonl"),
```

**File**: `benchmarks/zg-retrieval/expansion/README.md` (modified, +35/-36)
```diff
@@ -27,8 +27,8 @@ runner and combined report free of repeated suite-specific constants.
   webpack, Vue, Apache POI, StyleCopAnalyzers, s2n-tls and OPA. The twenty
   tasks span Go, Python, Rust, JavaScript, TypeScript, Java, C# and C. Each
   exact preimage revision is indexed separately. Original `positive_units`
-  remain in `data/quarry20.json`; file metrics project their unique paths.
-  A result must cover all lines of the target function in the same file.
+  remain in `data/quarry20.json`. The reviewed projection below also covers
+  declarations, comments and the call site that constructs an error.
 - **DuRetrieval / Chinese web search dev:** ten original Chinese queries sampled
   at equal positions in the sorted dev-query IDs. All 100,001 passages in the
   pinned [C-MTEB DuRetrieval](https://huggingface.co/datasets/C-MTEB/DuRetrieval)
@@ -106,41 +106,43 @@ capture or scoring rules.
 | Suite | File Gold | Entity Gold |
 | --- | --- | --- |
 | BEIR | Original positive document qrels | Original SciFact evidence sentences where available, LLM-annotated evidence spans for NFCorpus and FiQA, and the paired ArguAna argument body |
-| DuRetrieval | Original positive passage qrels | LLM-annotated answer spans within the published passages |
-| Quarry | Unique paths of original positive units | Original function ranges on the pinned preimage, with indentation and separators outside the function excluded |
-
-ZG's [Gold manifests](gold/) are assembled, annotated, and checked with LLM
-assistance against the pinned data above. Entity scores are diagnostic, not
-independently human-validated results.
-
-The manifests record original labels, source file and span checksums, and
-`unresolved` reasons for targets that cannot be established. Source locks bind
-the query, original labels and corpus version. This section defines annotation
-rules; manifest hashes and Git commits identify each generated Gold version.
-Unresolved targets do not enter Entity scoring. A case without any established
-Entity target remains unscored.
-
-Each pilot reads its Gold manifest from `gold/<suite>.json`. Reports record the
-whole-file hash as the Gold identity.
+| DuRetrieval | Original positive passage qrels and one reviewed addition | Verified answer spans in the pinned passages |
+| Quarry | Unique paths of reviewed units | Verified source ranges on the pinned preimage |
+
+Quarry and DuRetrieval score the same calls twice. **Published** uses the
+original labels and allows suffix matches for File scores only. **Reviewed**
+uses corrected labels and exact relative paths. Entity matches always require
+an exact path. Each metric averages the eligible queries it can score.
+Completion, latency and stability include all queries.
+
+- **Quarry** runs all 20 queries. [Gold v2](gold/corrections-quarry-v2.json)
+  excludes #5 and #19 from reviewed quality and stage means because the pinned
+  source contradicts their premises. [Gold v3](gold/corrections-quarry-v3.json)
+  revises API evidence and retains the same 18 eligible queries.
+- **[DuRetrieval v2](gold/corrections-duretrieval-v2.json)** adds one passage and
+  marks one address unresolved for Entity scoring. For the two revised queries,
+  AI review checked 43 distinct top-ten passages across all modes and repetitions
+  at `e676a45c`, with mode, rank and IDs hidden. The addition needs owner review.
+
+The [Gold manifests](gold/) record file and span checksums and reasons for
+unresolved targets. Each correction pins the preceding version by SHA-256.
+The runner verifies original and revised source ranges before indexing and
+reports both Gold identities. Entity scores are diagnostic. The AI-assisted
+labels lack independent human validation and may omit relevant evidence.
 
 BEIR writes a title and a blank line before the body. DuRetrieval writes the
 unchanged passage. The runner checks these materialized bytes before indexing.
 Gold and reports stay outside the searchable corpus.
 
-File Recall uses all original positive paths with the same ranking and
-aggregation rules as the existing File scores. Entity metrics are diagnostic.
-The scored targets cover the established evidence within the published positives.
-Recall uses these recorded targets as its denominator; no exhaustive review of
-the full corpus is required. Known gaps remain in `unresolved`. Some
-Quarry questions ask for declarations or parts of a code path beyond the
-published functions. The Entity scores measure coverage of those published
-functions.
+File Recall counts unique labeled paths. Entity Recall counts verified targets.
+Queries with no verified Entity target remain unscored at that level.
 
 BEIR has 22 verified Entity targets. The cited abstracts for SciFact claims
 `1`, `268`, `552`, `702`, `830` and `975` do not establish the stated
 claim-specific evidence. These cases still count for File and are unscored at
 Entity level. DuRetrieval has 48 verified answer ranges. All ten questions have
-En
```

**File**: `benchmarks/zg-retrieval/expansion/combined.mjs` (modified, +68/-12)
```diff
@@ -16,17 +16,31 @@ import { scoreFileRetrieval } from "../metrics/files.mjs";
 import { scoreNdcg } from "../metrics/ndcg.mjs";
 import { validateSearchRoute } from "../engines/zg/parse.mjs";
 import { summarizeRepeatedQuality } from "../metrics/repetitions.mjs";
-import { PILOT_NAMES, PILOT_SUITES, PILOT_PROTOCOL } from "./config.mjs";
+import {
+  LEGACY_PILOT_QA_SCORING,
+  PILOT_NAMES,
+  PILOT_SUITES,
+  PILOT_PROTOCOL,
+} from "./config.mjs";
 import { summarizePilotEntity } from "./gold.mjs";
-import { loadPilot, pilotCorpusIds, targetsForTask } from "./datasets.mjs";
+import {
+  loadPilot,
+  originalTargetsForTask,
+  pilotCorpusIds,
+  targetsForTask,
+} from "./datasets.mjs";
 import {
   markdownPilotReport,
+  additionalPilotScores,
   summarizePilotBreakdown,
   summarizePilotRows,
 } from "./run.mjs";
 
 async function checkPilot(name, report, candidateCommit) {
-  const pilot = await loadPilot(name);
+  const pilot = await loadPilot(name, {
+    reviewedGoldId:
+      report?.schema_version === 4 ? report.qa_gold?.id : undefined,
+  });
   if (!report)
     return {
       status: "unavailable",
@@ -64,19 +78,27 @@ async function checkPilot(name, report, candidateCommit) {
       );
     }
     assert.ok(
-      [2, 3].includes(report.schema_version),
+      [2, 3, 4].includes(report.schema_version),
       "Unknown pilot report schema",
     );
-    const hasQa = report.schema_version === 3;
+    const hasQa = report.schema_version >= 3;
+    const current = report.schema_version === 4;
+    assert.deepEqual(
+      report.original_qa_gold,
+      current ? pilot.gold.originalIdentity : undefined,
+      "Original pilot Gold changed",
+    );
+    const originalTasks = pilot.gold.originalTasks ?? pilot.gold.tasks;
+    const originalIdentity = pilot.gold.originalIdentity ?? pilot.gold.identity;
     if (hasQa) {
       assert.deepEqual(
         report.qa_gold,
-        pilot.gold.identity,
+        current ? pilot.gold.identity : originalIdentity,
         "Pilot Gold changed",
       );
       assert.deepEqual(
         report.qa_scoring,
-        pilot.config.qaScoring,
+        current ? pilot.config.qaScoring : LEGACY_PILOT_QA_SCORING[name],
         "Pilot scoring rules changed",
       );
     } else {
@@ -120,10 +142,13 @@ async function checkPilot(name, report, candidateCommit) {
       assert.equal(row.query, task.query, `rewritten query ${row.task_id}`);
       assert.deepEqual(
         row.targets,
-        targetsForTask(pilot, task),
+        current
+          ? targetsForTask(pilot, task)
+          : originalTargetsForTask(pilot, task),
         `changed gold ${row.task_id}`,
       );
-      const entry = pilot.gold.tasks[row.task_id];
+      const entry = (current ? pilot.gold.tasks : originalTasks)[row.task_id];
+      assert.equal(row.dispute, entry.dispute, "Changed dispute");
       if (!hasQa || row.status !== "success")
         assert.equal(
           row.qa_quality_mean,
@@ -137,6 +162,12 @@ async function checkPilot(name, report, candidateCommit) {
       );
       for (const call of row.calls) {
         assert.ok(["success", "failed"].includes(call.status));
+        if (current && call.status === "success")
+          assert.ok(
+            Number.isSafeInteger(call.visible_output_bytes) &&
+              call.visible_output_bytes >= 0,
+            "Missing MCP byte count",
+          );
         assert.ok(Number.isFinite(call.latency_ms) && call.latency_ms >= 0);
       }
       if (row.status === "success") {
@@ -155,7 +186,11 @@ async function checkPilot(name, report, candidateCommit) {
               assert.ok(
                 Number.isSafeInteger(end_byte) && end_byte > start_byte,
               );
-              const file = entry.files.find(({ path }) => item.path === path);
+              const file =
+                entry.files.find(({ path }) => item.path === path) ??
+                originalTasks[row.task_id].files.find(
+                  ({ path }) => item.path === path,
+                );
               // The file may instead be labeled by another question in the same group.
               if (file)
                 assert.ok(
@@ -169,24 +204,45 @@ async function checkPilot(name, report, candidateCommit) {
           Number.isSafeInteger(row.output_bytes) && row.output_bytes >= 0,
         );
         assert.deepEqual(row.items, row.calls[4].items);
-        assert.deepEqual(row.file, scoreFileRetrieval(row.items, row.targets));
-        assert.deepEqual(row.ndcg, scoreNdcg(row.items, row.targets));
+        if (current)
+          assert.equal(row.output_bytes, row.calls[4].visible_output_bytes);
+        const fileRules = { exactPaths: current };
+        assert.deepEqual(
+          row.file,
+          scoreFileRetrieval(row.items, row.targets, fileRules),
+        );
+        assert.deepEqual(
+          row.ndcg,
+          scoreNdcg(row.items, row.targets, fileRules),
+        );
         assert.deepEqual(
           row.qualit
```

**File**: `benchmarks/zg-retrieval/expansion/compare.mjs` (modified, +37/-2)
```diff
@@ -12,6 +12,7 @@ import { getPdfProfile } from "../pdf/hr/profiles.mjs";
 import { indexSettingsComparisonMarkdown } from "../reports/index-settings.mjs";
 import { QA_SCORING } from "../core/suite.mjs";
 import { buildCombined } from "./combined.mjs";
+import { pilotDisputes } from "./datasets.mjs";
 import {
   PILOT_FILE_RECALL_METRICS,
   PILOT_NAMES,
@@ -23,7 +24,9 @@ import { QUALITY_METRICS } from "../reports/ci.mjs";
 import {
   PDF_METRICS,
   PDF_METRIC_LABELS,
+  markdownPdfReview,
   pdfComparisonIdentity,
+  pdfReviewDiagnostic,
   validatePdfReport,
 } from "../reports/pdf.mjs";
 import {
@@ -229,6 +232,10 @@ export function compareCombinedResults(baseline, candidate, metadata) {
         suite: "pdf",
         mode,
         model: checked.baseline.model,
+        review_diagnostic: {
+          baseline: pdfReviewDiagnostic(checked.baseline, mode),
+          candidate: pdfReviewDiagnostic(checked.candidate, mode),
+        },
         metrics: Object.fromEntries(
           PDF_METRICS.map((metric) => [
             metric,
@@ -421,14 +428,27 @@ export function markdownVersionComparison(
           `| Mode | ${PDF_METRIC_LABELS.map(([label]) => label).join(" | ")} |`,
           `| --- | ${PDF_METRICS.map(() => "---:").join(" | ")} |`,
         );
+        const reviews = [];
         for (const mode of ["fts", "vector", "hybrid"]) {
           const row = result.rows.find(
             (item) => item.suite === suite && item.mode === mode,
           );
           lines.push(
             `| ${mode} | ${PDF_METRICS.map((metric) => comparisonCell(row?.metrics?.[metric])).join(" | ")} |`,
           );
+          const review = row?.review_diagnostic;
+          if (review)
+            reviews.push({
+              mode,
+              official: comparisonCell(row.metrics.page_recall_at_10),
+              reviewed: comparisonCell({
+                baseline: review.baseline.page_recall_at_10,
+                candidate: review.candidate.page_recall_at_10,
+              }),
+            });
         }
+        if (reviews.length === MODES.length)
+          lines.push(...markdownPdfReview(corpus.queries, reviews));
         continue;
       }
       const qa = suite === "sweqa" && hasQa;
@@ -439,10 +459,21 @@ export function markdownVersionComparison(
       const pilotQa = result.rows.some(
         (row) => row.suite === suite && row.entity_diagnostic,
       );
+      const fileRule =
+        scoring?.file_match === "exact_relative_path"
+          ? "require exact relative paths"
+          : "use the original positive paths";
+      const disputes = pilotDisputes(suite, result.pilot_qa_gold?.[suite]?.id);
       lines.push(
         "",
         `### ${title}`,
         "",
+        ...(disputes?.excluded.length
+          ? [
+              `${PILOT_SUITES[suite].taskCount} queries run. ${disputes.eligible} are eligible for File and Entity means after excluding disputed queries ${disputes.excluded.map((n) => `#${n}`).join(", ")}.`,
+              "",
+            ]
+          : []),
         indexCountComparison(result.index_counts?.[suite]),
         "",
         indexSettingsComparisonMarkdown(
@@ -453,7 +484,7 @@ export function markdownVersionComparison(
         qa
           ? `**Diagnostic QA results.** Scoring v${scoring.version} requires full Gold line coverage in one result from the same file.${scoring.version === 2 ? " Single-line targets at a result boundary are uncertain." : ""} Cells show percentages. N/A means unscored or missing QA data.`
           : pilotQa
-            ? `**Diagnostic Entity results.** File metrics use the original positive paths. Entity scoring v${scoring.version} requires full ${scoring.range === "source_lines" ? "line" : "byte"} coverage. Entity metrics may cover fewer questions. N/A means unscored.`
+            ? `**Diagnostic Entity results.** File metrics ${fileRule}. Entity scoring v${scoring.version} requires full ${scoring.range === "source_lines" ? "line" : "byte"} coverage. Entity metrics may cover fewer questions. N/A means unscored.`
             : "Original File metrics. File Recall and Entity evaluation data are not provided for this run and are shown as N/A.",
         "",
         `| Mode | Level | ${QA_ENTITY_METRICS.map(([label]) => label).join(" | ")} |`,
@@ -483,8 +514,12 @@ export function markdownVersionComparison(
     }
     lines.push(
       "",
-      "Original File metrics remain unchanged in the JSON and full reports. QA metrics average questions equally; original SWE-QA20 File nDCG averages repositories, while the other suites average queries. Quality scores are report-only.",
+      "QA metrics weight each scored question equally. Legacy SWE-QA20 File nDCG averages repositories. Quality scores are report-only.",
     );
+    if (result.pilot_qa_scoring?.quarry?.file_match)
+      lines.push(
+        "The Quarry and DuRetrieval suite reports retain the published-label scores for comparison.",
+      );
   }
   if 
```

---

### Incident Patch 3: `0b993271` (2026-12-28)
**Commit Message**: feat(release): package zg Lite for Linux x64 and arm64 on npm (#580)

**File**: `.github/workflows/rust-ci.yml` (modified, +3/-1)
```diff
@@ -6,6 +6,7 @@ on:
     paths:
       - "rust/**"
       - ".github/workflows/rust-ci.yml"
+      - ".github/workflows/rust-lite-publish.yml"
       - ".github/workflows/rust-package-build.yml"
       - ".github/actions/**"
       - ".gitignore"
@@ -15,6 +16,7 @@ on:
     paths:
       - "rust/**"
       - ".github/workflows/rust-ci.yml"
+      - ".github/workflows/rust-lite-publish.yml"
       - ".github/workflows/rust-package-build.yml"
       - ".github/actions/**"
       - ".gitignore"
@@ -144,7 +146,7 @@ jobs:
       - name: Test LiteParse PDFium staging
         run: python3 scripts/test-prepare-pdfium.py
       - name: Test npm packaging
-        run: node --test scripts/npm-*.test.mjs scripts/standalone-*.test.mjs npm/meta/install.test.cjs
+        run: node --test scripts/npm-*.test.mjs scripts/standalone-*.test.mjs scripts/lite-*.test.mjs npm/meta/install.test.cjs npm/lite/install.test.cjs
 
   lite:
     name: rust lite (${{ matrix.os }})
```

**File**: `.github/workflows/rust-lite-publish.yml` (added, +216/-0)
```diff
@@ -0,0 +1,216 @@
+name: Publish Lite to npm
+
+on:
+  workflow_dispatch:
+    inputs:
+      publish:
+        description: Publish both verified Linux packages and the Lite entry point to npm.
+        type: boolean
+        default: false
+      dist_tag:
+        description: Latest requires the matching lite-vX.Y.Z tag and both registry checks.
+        type: choice
+        options: [rust-canary, latest]
+        default: rust-canary
+
+permissions:
+  contents: read
+
+concurrency:
+  group: rust-lite-${{ inputs.publish && 'publish' || github.ref }}
+  cancel-in-progress: false
+
+defaults:
+  run:
+    working-directory: rust
+    shell: bash
+
+jobs:
+  source:
+    runs-on: ubuntu-22.04
+    outputs:
+      version: ${{ steps.version.outputs.version }}
+    steps:
+      - &checkout
+        uses: actions/checkout@v6
+        with:
+          persist-credentials: false
+      - &node
+        uses: actions/setup-node@v6
+        with:
+          node-version: 24
+          package-manager-cache: false
+      - &npm
+        run: npm install --global npm@11.21.0
+      - id: version
+        name: Check Lite release identity
+        env:
+          PUBLISH: ${{ inputs.publish }}
+          DIST_TAG: ${{ inputs.dist_tag }}
+        run: |
+          version="$(node scripts/lite-release.mjs version)"
+          if [[ "$PUBLISH" == true ]]; then
+            [[ "$GITHUB_REPOSITORY" == zvec-ai/zvec-grep ]] || { echo "::error::Publish from the official repository"; exit 1; }
+            if [[ "$GITHUB_REF" != "refs/tags/lite-v$version" ]]; then
+              [[ "$DIST_TAG" == rust-canary && "$GITHUB_REF" == refs/heads/main ]] || {
+                echo "::error::Select lite-v$version for publication, or main for a canary"
+                exit 1
+              }
+            fi
+          fi
+          echo "version=$version" >> "$GITHUB_OUTPUT"
+      - name: Test packaging and build the shared Lite entry point
+        run: |
+          node --test scripts/lite-*.test.mjs npm/lite/install.test.cjs
+          node scripts/lite-release.mjs meta
+      - uses: actions/upload-artifact@v7
+        with:
+          name: lite-candidate-meta
+          path: rust/dist/npm/lite/tarballs/*.tgz
+          if-no-files-found: error
+
+  build:
+    needs: source
+    strategy: &linux
+      fail-fast: false
+      matrix:
+        include:
+          - target: linux-x64-gnu
+            runner: ubuntu-24.04
+          - target: linux-arm64-gnu
+            runner: ubuntu-24.04-arm
+    runs-on: ${{ matrix.runner }}
+    timeout-minutes: 60
+    env:
+      TARGET: ${{ matrix.target }}
+      VERSION: ${{ needs.source.outputs.version }}
+      SMOKE_MODE: artifacts
+    steps:
+      - *checkout
+      - *node
+      - *npm
+      - name: Build and audit the standalone binary on glibc 2.28
+        working-directory: ${{ github.workspace }}
+        run: |
+          source rust/scripts/linux-release-images.sh "$TARGET"
+          rust_version="$(sed -n 's/^channel = "\(.*\)"/\1/p' rust/rust-toolchain.toml)"
+          build_linux_release_image "$rust_version"
+          mkdir -p "$RUNNER_TEMP/lite-build"
+          docker run --rm --platform "$CONTAINER_PLATFORM" \
+            --volume "$GITHUB_WORKSPACE:/work:ro" \
+            --volume "$RUNNER_TEMP/lite-build:/work-target" \
+            --env CARGO_TARGET_DIR=/work-target --env VERSION \
+            zvec-grep-release-builder bash -euo pipefail -c '
+              test "$(getconf GNU_LIBC_VERSION)" = "glibc 2.28"
+              cargo test --locked -p zg-pattern -p zg-lite --features zg-lite/cli
+              cargo build --locked -p zg-lite --features cli --profile lite --bin zg
+              binary=/work-target/lite/zg
+              python3 scripts/check-glibc.py "$binary" --max 2.28
+              libraries="$(ldd "$binary")"
+              echo "$libraries"
+              [[ "$libraries" != *libpcre2* && "$libraries" != *"not found"* ]]
+              test "$("$binary" --version)" = "$VERSION"
+            '
+      - name: Pack the audited Linux binary
+        run: node scripts/lite-release.mjs platform "$TARGET" "$RUNNER_TEMP/lite-build/lite/zg"
+      - uses: actions/download-artifact@v8
+        with:
+          name: lite-candidate-meta
+          path: rust/dist/npm/lite/tarballs
+      - &smoke
+        name: Verify the installed npm command on clean AlmaLinux 8.10
+        working-directory: ${{ github.workspace }}
+        run: |
+          source rust/scripts/linux-release-images.sh "$TARGET"
+          node_root="$(node -p 'require("node:path").dirname(require("node:path").dirname(process.execPath))')"
+          docker run --rm --platform "$CONTAINER_PLATFORM" \
+            --volume "$GITHUB_WORKSPACE:/work:ro" --workdir /work/rust \
+            --volume "$node_root:/opt/node:ro" \
+            --env PATH=/opt/node/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin \
+            --env SMOKE_MODE --env TARGET --env VERSION
```

**File**: `.github/workflows/rust-package-build.yml` (modified, +13/-13)
```diff
@@ -106,7 +106,7 @@ jobs:
             ${{ runner.os == 'macOS' && '~/Library/Caches' || runner.os == 'Windows' && '~/AppData/Local' || '~/.cache' }}/pdfium-rs/
           # Per-commit keys would exhaust the 10 GB repository cache quota and evict Rust CI caches.
           # Keep objects linked against newer glibc out of the release cache.
-          key: rust-release-${{ runner.os == 'Linux' && 'v6-manylinux2.28' || 'v3' }}-${{ inputs.target }}-${{ inputs.runner }}-${{ hashFiles('rust/Cargo.lock', 'rust/rust-toolchain.toml', 'rust/scripts/release-builder.Dockerfile', 'rust/scripts/prepare-pdfium.py') }}
+          key: rust-release-${{ runner.os == 'Linux' && 'v6-manylinux2.28' || 'v3' }}-${{ inputs.target }}-${{ inputs.runner }}-${{ hashFiles('rust/Cargo.lock', 'rust/rust-toolchain.toml', 'rust/scripts/release-builder.Dockerfile', 'rust/scripts/linux-release-images.sh', 'rust/scripts/prepare-pdfium.py') }}
       - name: Cache the pinned llama native SDK
         uses: actions/cache@v5
         with:
@@ -132,19 +132,19 @@ jobs:
         if: runner.os == 'Linux'
         working-directory: ${{ github.workspace }}
         env:
-          BUILD_IMAGE: ${{ inputs.target == 'linux-arm64-gnu' && 'quay.io/pypa/manylinux_2_28_aarch64:2026.03.01-1@sha256:34368babc008d6405b4b74c77868d6a5d15b6010cb953574d1f2bb9184392a9b' || 'quay.io/pypa/manylinux_2_28_x86_64:2026.03.01-1@sha256:d5f19b5957cf25df7ac15465924cafe2358754a187e510af386bf9596598a372' }}
-        run: >-
-          docker build --platform ${{ inputs.target == 'linux-arm64-gnu' && 'linux/arm64' || 'linux/amd64' }}
-          --file rust/scripts/release-builder.Dockerfile
-          --build-arg BUILD_IMAGE="$BUILD_IMAGE"
-          --build-arg RUST_VERSION=${{ steps.rust-version.outputs.channel }}
-          --tag zvec-grep-release-builder .
+          RELEASE_TARGET: ${{ inputs.target }}
+          RUST_VERSION: ${{ steps.rust-version.outputs.channel }}
+        run: |
+          source rust/scripts/linux-release-images.sh "$RELEASE_TARGET"
+          build_linux_release_image "$RUST_VERSION"
+          echo "CONTAINER_PLATFORM=$CONTAINER_PLATFORM" >> "$GITHUB_ENV"
+          echo "RUNTIME_IMAGE=$RUNTIME_IMAGE" >> "$GITHUB_ENV"
       - name: Build the Linux release on glibc 2.28
         if: runner.os == 'Linux'
         working-directory: ${{ github.workspace }}
         run: |
           mkdir -p "$HOME/.cargo/registry" "$HOME/.cargo/git" "$HOME/.cache/pdfium-rs"
-          docker run --rm --platform ${{ inputs.target == 'linux-arm64-gnu' && 'linux/arm64' || 'linux/amd64' }} \
+          docker run --rm --platform "$CONTAINER_PLATFORM" \
             --volume "${GITHUB_WORKSPACE}:/work:ro" \
             --volume "${GITHUB_WORKSPACE}/rust/target:/work-target" \
             --volume "$HOME/.cargo/registry:/root/.cargo/registry" \
@@ -170,7 +170,7 @@ jobs:
         if: runner.os == 'Linux'
         working-directory: ${{ github.workspace }}
         run: |
-          docker run --rm --network none --platform ${{ inputs.target == 'linux-arm64-gnu' && 'linux/arm64' || 'linux/amd64' }} \
+          docker run --rm --network none --platform "$CONTAINER_PLATFORM" \
             --volume "${GITHUB_WORKSPACE}:/work:ro" \
             --volume "${GITHUB_WORKSPACE}/rust/target:/work-target" \
             --env ORT_TARGET=${{ inputs.target == 'linux-arm64-gnu' && 'aarch64-unknown-linux-gnu' || 'x86_64-unknown-linux-gnu' }} \
@@ -184,7 +184,7 @@ jobs:
         if: inputs.target == 'linux-x64-gnu'
         working-directory: ${{ github.workspace }}
         run: |
-          docker run --rm --platform linux/amd64 \
+          docker run --rm --platform "$CONTAINER_PLATFORM" \
             --volume "${GITHUB_WORKSPACE}:/work:ro" \
             --volume "${GITHUB_WORKSPACE}/rust/target:/work-target" \
             zvec-grep-release-builder bash -euo pipefail -c '
@@ -204,10 +204,10 @@ jobs:
         if: inputs.target == 'linux-x64-gnu'
         working-directory: ${{ github.workspace }}
         run: |
-          docker run --rm --platform linux/amd64 \
+          docker run --rm --platform "$CONTAINER_PLATFORM" \
             --volume "${GITHUB_WORKSPACE}:/workspace:ro" \
             --volume "${GITHUB_WORKSPACE}/rust/target/release/zg-cuda-staging:/opt/zg:ro" \
-            almalinux:8.10@sha256:2d0f2eb2a83cc09dbc2eb92fade4dbe8f709628149e81aa00aec70630406603b bash -euo pipefail -c '
+            "$RUNTIME_IMAGE" bash -euo pipefail -c '
               dnf install --assumeyes --setopt=install_weak_deps=False libstdc++ >/dev/null
               test "$(getconf GNU_LIBC_VERSION)" = "glibc 2.28"
               ldd /opt/zg/lib/libggml-cuda.so | grep -Eq "lib(cuda|cudart|cublas).*not found"
```

**File**: `.github/workflows/rust-publish.yml` (modified, +10/-3)
```diff
@@ -114,6 +114,10 @@ jobs:
           version="$(node --input-type=module -e 'import { cargoPackageVersion } from "./scripts/npm-package-core.mjs"; console.log(cargoPackageVersion())')"
           echo "version=$version" >> "$GITHUB_OUTPUT"
           if [[ "$PUBLISH" == "true" ]]; then
+            if [[ "$RELEASE_REF" == refs/tags/lite-v* ]]; then
+              echo "::error::Use the Lite publishing workflow for Lite tags"
+              exit 1
+            fi
             if [[ "$RELEASE_REF" != "refs/heads/main" && "$RELEASE_REF" != refs/tags/* ]]; then
               echo "::error::npm publishing must run from main or a tag"
               exit 1
@@ -356,18 +360,21 @@ jobs:
         if: runner.os == 'Linux'
         shell: bash
         working-directory: ${{ github.workspace }}
+        env:
+          RELEASE_TARGET: ${{ matrix.target }}
         run: |
+          source rust/scripts/linux-release-images.sh "$RELEASE_TARGET"
           mkdir -p cpu-logs "${RUNNER_TEMP}/zvec-grep-model-cache"
           node_root="$(node -p 'require("node:path").dirname(require("node:path").dirname(process.execPath))')"
           # Only Node and the downloaded artifacts are mounted; no CUDA image or GPU access.
-          docker run --rm --platform ${{ matrix.target == 'linux-arm64-gnu' && 'linux/arm64' || 'linux/amd64' }} \
+          docker run --rm --platform "$CONTAINER_PLATFORM" \
             --volume "${GITHUB_WORKSPACE}:/work" \
             --volume "${node_root}:/opt/node:ro" \
             --volume "${RUNNER_TEMP}/zvec-grep-model-cache:/model-cache" \
             --workdir /work/rust \
-            --env RELEASE_TARGET=${{ matrix.target }} \
+            --env RELEASE_TARGET \
             --env PATH=/opt/node/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin \
-            almalinux:8.10@sha256:2d0f2eb2a83cc09dbc2eb92fade4dbe8f709628149e81aa00aec70630406603b bash -euo pipefail -c '
+            "$RUNTIME_IMAGE" bash -euo pipefail -c '
               dnf install --assumeyes --setopt=install_weak_deps=False python3.12 ca-certificates libstdc++ >/dev/null
               ln -s /usr/bin/python3.12 /usr/local/bin/python3
               test "$(getconf GNU_LIBC_VERSION)" = "glibc 2.28"
```

**File**: `rust/Cargo.lock` (modified, +1/-1)
```diff
@@ -6974,7 +6974,7 @@ dependencies = [
 
 [[package]]
 name = "zg-lite"
-version = "0.3.1"
+version = "0.0.1"
 dependencies = [
  "serde_json",
  "tempfile",
```

**File**: `rust/crates/zg-cli/lite/Cargo.toml` (modified, +1/-1)
```diff
@@ -1,6 +1,6 @@
 [package]
 name = "zg-lite"
-version.workspace = true
+version = "0.0.1"
 edition.workspace = true
 rust-version.workspace = true
 license.workspace = true
```

**File**: `rust/npm/lite/README.md` (added, +3/-0)
```diff
@@ -0,0 +1,3 @@
+# @zvec/zvec-grep-lite
+
+A lightweight edition of zvec-grep.
```

**File**: `rust/npm/lite/bin/zg` (added, +3/-0)
```diff
@@ -0,0 +1,3 @@
+echo "zvec-grep Lite: npm did not install the native zg executable." >&2
+echo "Reinstall with --include=optional --allow-scripts=@zvec/zvec-grep-lite and without --ignore-scripts." >&2
+exit 1
```

#### Recent Merged Pull Requests:
- **PR #580** (2026-12-28): feat(release): package zg Lite for Linux x64 and arm64 on npm (@zhourrr)
- **PR #573** (2026-12-28): fix(daemon): cancel foreground index finalization on request signal (@egolearner)
- **PR #572** (2026-12-29): fix(graph): clear rebuild stale names and skip unchanged resolution sweeps (@egolearner)
- **PR #567** (2026-12-25): fix(rg): align hidden Git traversal and embedded CLI output with ripgrep (@zhourrr)
- **PR #566** (2026-12-29): feat(ranking): expand language-scoped test path recognition and intent overrides (@egolearner)
- **PR #565** (2026-12-24): fix(index): skip protected PDFs without blocking readiness (@feihongxu0824)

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

## X. graph): clear rebuild stale names and skip unchanged resolution sweeps

**RULE**:
When implementing operations in `rust/crates/zg-engine/src/domain/resolution.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in zvec-ai/zvec-grep. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `db8f039e`: graph): clear rebuild stale names and skip unchanged resolution sweeps. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `rust/crates/zg-engine/src/domain/resolution.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    /// Replaces resolved import scopes from updated `resolved` import edges
    /// without rebuilding the symbol or path projections.
    pub(crate) fn refresh_imports(&mut self, resolved_imports: Vec<(u32, String)>) {
        self.imports = import_scopes(resolved_imports, &self.owners, &self.paths.indexed);
    }

```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `db8f039e` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
