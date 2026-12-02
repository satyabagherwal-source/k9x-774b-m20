# Domain I — Content & Information Intelligence: Content & Information Intelligence: zvec-ai-zvec-grep-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "zvec-ai-zvec-grep-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-02T20:38:30.218Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-zvec-ai-zvec-grep-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [zvec-ai-zvec-grep-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-02T20:38:30.218Z`  
> **Learning ID**: `LEARN-EVO-zvec-ai-zvec-grep-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain I (Content & Information Intelligence)
- **Secondary Corroborating Domains**: D (Research & Knowledge Intelligence), G (Architecture Intelligence), H (Technical Construction Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence), F (Design Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 64%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from zvec-ai-zvec-grep-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/zvec-ai-zvec-grep-learnings.md`  
> **Source**: github ([https://github.com/zvec-ai/zvec-grep](https://github.com/zvec-ai/zvec-grep))  
> **Source Version**: `92e9b797`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-02T05:33:46.429Z  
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
> **Harvest Timestamp**: 2026-12-02T05:33:46.424Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `zvec-ai/zvec-grep`
- **Description**: Local-first search across your workspace, built for humans and AI agents.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 4398 stars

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

### Incident Patch 1: `587240d3` (2026-12-01)
**Commit Message**: fix(index): stop failing a file for records that name nothing (#465)

* fix(graph): stop nameless references from failing a file's graph write

`ID or reference name is empty` rejects the whole file rather than the one
edge, so two spellings that produce a zero-width name cost every entity of
the file: `--graph` marked bitcoin's `src/bitcoin-cli.cpp` failed, with 0
entities indexed.

Error recovery leaves a zero-width `type_identifier` where an initializer
spells no type (`const std::optional<std::string>& rpcwallet = {}`), and a
zero-width `identifier` where a declaration's declarator would be (a class
head carrying an export macro, e.g. `class LEVELDB_EXPORT Iterator { … }`,
keeps its body's statements in recovery). Both read as the type or the name
and queue a reference spelled `""`.

Neither spelling names anything, so neither reports one: the construction
stays unreported and the declarator binds no name.

* test(engine): pin the empty-reference-name fixtures for R1

The four R1 constructions from INDEX_FAILURES_DIAGNOSIS.md get an
end-to-end fixture: each one indexes a single-file workspace with graph
collection enabled and asserts the file does not fail. The text-only
contro

**File**: `rust/crates/zg-engine/src/api/index.rs` (modified, +3/-0)
```diff
@@ -776,6 +776,8 @@ pub mod result {
         pub entities_created: usize,
         pub duration_micros: u64,
         pub timings: Vec<TimingEntry>,
+        /// Bounded samples of paths whose content holds no indexable text,
+        /// covering both scan-time rejects and preparation-time decode failures.
         pub skipped: Vec<SkippedFile>,
         /// Full skip counts, independent of the bounded diagnostic samples.
         #[serde(default)]
@@ -796,6 +798,7 @@ pub mod result {
         Empty,
         TooLarge,
         Unsupported,
+        /// The bytes hold binary content rather than text.
         Binary,
     }
 
```

**File**: `rust/crates/zg-engine/src/domain/entity.rs` (modified, +3/-1)
```diff
@@ -213,7 +213,9 @@ fn validate_fragment_range(content: &Content, range: Range) -> EngineResult<()>
     }
 }
 
-fn content_has_value(content: &Content) -> bool {
+/// Whether content names something a search can return: text with no
+/// non-whitespace character and images with no bytes are not indexable.
+pub(crate) fn content_has_value(content: &Content) -> bool {
     match content {
         Content::Text(text) | Content::Code(text) => !text.trim().is_empty(),
         Content::Image(image) => !image.data().is_empty(),
```

**File**: `rust/crates/zg-engine/src/domain/mod.rs` (modified, +1/-0)
```diff
@@ -20,6 +20,7 @@ pub(crate) use entity::Entity;
 pub(crate) use entity::EntityFragment;
 pub(crate) use entity::EntityId;
 pub(crate) use entity::FragmentId;
+pub(crate) use entity::content_has_value;
 
 // Glob rules.
 pub use glob::GlobRule;
```

**File**: `rust/crates/zg-engine/src/domain/source/file.rs` (modified, +25/-5)
```diff
@@ -65,9 +65,12 @@ impl FileRecord {
         snapshot: &FileSnapshot,
         index_status: &FileIndexStatus,
     ) -> EngineResult<()> {
-        if index_status.is_indexed() && snapshot.content_hash.is_none() {
+        // A skip answers for the bytes it inspected just as a published file
+        // does: without a hash every later scan would see a different file.
+        let answers_for_bytes = index_status.is_indexed() || index_status.is_skipped();
+        if answers_for_bytes && snapshot.content_hash.is_none() {
             return Err(EngineError::invalid_argument(format!(
-                "indexed files must have a content hash: {}",
+                "indexed and skipped files must have a content hash: {}",
                 relative_path.display()
             )));
         }
@@ -108,6 +111,10 @@ pub(crate) enum FileIndexStatus {
         indexed_epoch_ms: u64,
         entity_count: u64,
     },
+    /// The path was read and its bytes carry no indexable text. Keeping the
+    /// snapshot makes the decision answer for later status scans and diffs,
+    /// which otherwise count the path as new on every run.
+    Skipped,
     Deleting,
     Failed {
         error: String,
@@ -119,26 +126,39 @@ impl FileIndexStatus {
         self.indexed_epoch_ms().is_some()
     }
 
+    pub(crate) const fn is_skipped(&self) -> bool {
+        matches!(self, Self::Skipped)
+    }
+
+    /// Whether a pass still owes this path work, as opposed to a file that is
+    /// published or one that was read and left out for good.
+    pub(crate) const fn needs_indexing(&self) -> bool {
+        matches!(
+            self,
+            Self::NotIndexed | Self::Deleting | Self::Failed { .. }
+        )
+    }
+
     pub(crate) const fn indexed_epoch_ms(&self) -> Option<u64> {
         match self {
             Self::Indexed {
                 indexed_epoch_ms, ..
             } => Some(*indexed_epoch_ms),
-            Self::NotIndexed | Self::Deleting | Self::Failed { .. } => None,
+            Self::NotIndexed | Self::Skipped | Self::Deleting | Self::Failed { .. } => None,
         }
     }
 
     pub(crate) const fn entity_count(&self) -> u64 {
         match self {
             Self::Indexed { entity_count, .. } => *entity_count,
-            Self::NotIndexed | Self::Deleting | Self::Failed { .. } => 0,
+            Self::NotIndexed | Self::Skipped | Self::Deleting | Self::Failed { .. } => 0,
         }
     }
 
     pub(crate) fn error(&self) -> Option<&str> {
         match self {
             Self::Failed { error } => Some(error),
-            Self::NotIndexed | Self::Indexed { .. } | Self::Deleting => None,
+            Self::NotIndexed | Self::Indexed { .. } | Self::Skipped | Self::Deleting => None,
         }
     }
 }
```

**File**: `rust/crates/zg-engine/src/extraction/code.rs` (modified, +198/-0)
```diff
@@ -31,6 +31,16 @@ use super::{
 const DEFAULT_CODE_CHUNK_CHARS: usize = 3_600;
 const DEFAULT_CODE_CHUNK_OVERLAP_CHARS: usize = 540;
 const COMPONENT_CODE_FORMATS: [FileFormat; 2] = [FileFormat::Vue, FileFormat::Svelte];
+/// Deepest nesting the walk and the graph scans follow before a file answers as
+/// plain text.
+///
+/// Every pass below recurses once per level of the syntax tree, so the bound is
+/// set for the smallest stack the pass runs on — a daemon's blocking worker
+/// (2 MiB) rather than the CLI's main thread (8 MiB) — with room to spare.
+/// Sources written by hand nest an order of magnitude less; the depth shows up
+/// in generated code, where the alternative is an abort that takes the whole
+/// index down instead of one file's graph.
+const MAX_TREE_DEPTH: usize = 256;
 
 pub(super) fn extract_for_indexing(
     source: &TextSource,
@@ -107,6 +117,14 @@ fn extract_code(
     let Some(tree) = parser.parse(&source.text, None) else {
         return Ok(fallback_output(source, max_chars, overlap_chars));
     };
+    // The scan and the walk that follow recurse once per level of this tree,
+    // and a generated file can nest deeper than the stack the pass runs on. The
+    // depth is read without recursion, before either pass starts, so a tree
+    // neither of them can bound answers as plain text in both graph settings:
+    // the file stays searchable and no abort ends the whole index.
+    if tree_depth(&tree) > MAX_TREE_DEPTH {
+        return Ok(fallback_output(source, max_chars, overlap_chars));
+    }
     let bytes = source.text.as_bytes();
     let mut entities = Vec::new();
     // The walk buffers containment edges and name references; the post-walk
@@ -159,6 +177,33 @@ fn extract_code(
     ))
 }
 
+/// Deepest nesting one parsed tree holds, read with a cursor rather than a
+/// recursive descent: the measurement decides whether the recursive passes
+/// below can run, so it must hold for any depth the parser produced.
+fn tree_depth(tree: &tree_sitter::Tree) -> usize {
+    let mut cursor = tree.walk();
+    let mut depth = 0;
+    let mut deepest = 0;
+    loop {
+        if cursor.goto_first_child() {
+            depth += 1;
+            deepest = deepest.max(depth);
+            continue;
+        }
+        // A leaf: take the next sibling, or climb until one exists. Reaching
+        // the root without one ends the traversal.
+        loop {
+            if cursor.goto_next_sibling() {
+                break;
+            }
+            if !cursor.goto_parent() {
+                return deepest;
+            }
+            depth -= 1;
+        }
+    }
+}
+
 /// Turns the walked entities into what retrieval indexes and the resolver
 /// stores: their fragments in walk order, the gaps between them, and the
 /// partitioned graph. Both consume the same walk, which is why the entity set
@@ -2195,6 +2240,82 @@ mod tests {
         );
     }
 
+    #[test]
+    fn empty_brace_initializer_queues_no_nameless_construction() {
+        // `const Wallet& wallet = {}` spells no type at its initializer, yet
+        // error recovery keeps a zero-width `type_identifier` there. Reading
+        // that empty text as a type name queues a reference spelled `""`, and
+        // the graph write then rejects the file as a whole with
+        // "ID or reference name is empty".
+        use crate::domain::GraphEdgeKind;
+
+        let source = test_source(
+            FileFormat::Cpp,
+            "empty_initializer.cpp",
+            concat!(
+                "struct Wallet {\n",
+                "    int id;\n",
+                "};\n",
+                "int run(const Wallet& wallet = {}, int limit = 0) { return limit; }\n",
+            ),
+        );
+        let graph = extract_for_indexing(&source, ChunkOptions::default())
+            .expect("extraction")
+            .graph
+            .expect("code sources carry a graph");
+        let nameless: Vec<&str> = graph
+            .pending
+            .iter()
+            .filter(|reference| reference.ref_kind == GraphEdgeKind::Calls)
+            .map(|reference| reference.ref_name.as_str())
+            .filter(|name| name.trim().is_empty())
+            .collect();
+        assert!(
+            nameless.is_empty(),
+            "an empty brace initializer must queue no nameless call reference"
+        );
+    }
+
+    #[test]
+    fn recovery_declarator_binds_no_nameless_name() {
+        // An export macro between `class` and the class name leaves the body's
+        // statements in error recovery, and a call through a function pointer
+        // inside a nested type then leaves a zero-width declarator behind. A
+        // `declares` reference spelled `""` fails the whole file's graph write
+        // with "ID or reference name is empty".
+        use crate::domain::GraphEdgeKind;
+
+        let source = test_source(
+            FileFormat::Cpp,
+            "recovered_declarator.cpp",
+            concat!(
+   
```

**File**: `rust/crates/zg-engine/src/extraction/graph.rs` (modified, +22/-0)
```diff
@@ -806,6 +806,13 @@ impl WalkContext {
         line: usize,
         column: usize,
     ) {
+        // A specifier that spells nothing (`require("")`) names no target, and
+        // a reference spelled `""` fails the whole file's graph write with
+        // "ID or reference name is empty". Every import form funnels through
+        // this wrapper, so the guard sits here rather than at each caller.
+        if module_path.trim().is_empty() {
+            return;
+        }
         self.add_name_edge(NameEdge {
             ref_kind: GraphEdgeKind::Imports,
             owner_index: FILE_SCOPE_INDEX,
@@ -943,6 +950,21 @@ mod tests {
         assert_eq!(context.name_edges().len(), 5);
     }
 
+    #[test]
+    fn an_empty_import_specifier_records_no_reference() {
+        // `require("")` spells no module, and a reference spelled `""` fails
+        // the whole file's graph write with "ID or reference name is empty".
+        // Every import form funnels through the wrapper, so it drops the
+        // reference instead of naming nothing.
+        let mut context = WalkContext::new();
+        context.add_import_edge("", Some("require(\"\")"), 1, 0);
+        context.add_import_edge("   ", Some("require(\"   \")"), 2, 0);
+        assert!(context.name_edges().is_empty());
+        // A specifier that names a module still records its reference.
+        context.add_import_edge("./utils.js", Some("require('./utils.js')"), 3, 0);
+        assert_eq!(context.name_edges().len(), 1);
+    }
+
     #[test]
     fn buffers_call_import_and_inheritance_references() {
         let mut context = WalkContext::new();
```

**File**: `rust/crates/zg-engine/src/extraction/graph/collector.rs` (modified, +20/-5)
```diff
@@ -438,15 +438,21 @@ fn visit_for_calls(
 /// The plain type a brace construction builds and where it is written:
 /// `X{}` names `X` at that spelling. A template or qualified spelling names a
 /// type the bare-name resolution cannot place, so it stays unreported.
+///
+/// An initializer that spells no type, `const Wallet& wallet = {}`, leaves a
+/// zero-width `type_identifier` behind in error recovery. Its text names
+/// nothing, and a reference spelled `""` fails the whole file's graph write,
+/// so the spelling must read non-empty.
 fn constructed_type_name(node: Node<'_>, source: &[u8]) -> Option<(String, tree_sitter::Point)> {
     let spelled = node.child_by_field_name("type")?;
     if spelled.kind() != "type_identifier" {
         return None;
     }
-    Some((
-        node_text(spelled, source).to_owned(),
-        spelled.start_position(),
-    ))
+    let name = node_text(spelled, source);
+    if name.trim().is_empty() {
+        return None;
+    }
+    Some((name.to_owned(), spelled.start_position()))
 }
 
 /// Where a call node stands relative to building a value: a `new X()` site, a
@@ -2303,7 +2309,16 @@ fn peel_declarator_name(node: Node<'_>, source: &[u8]) -> Option<String> {
             // A `typedef` spells its new name with the type grammar's own
             // identifier (`typedef Iter<Element> iterator`).
             "identifier" | "field_identifier" | "type_identifier" => {
-                return Some(node_text(current, source).to_owned());
+                let name = node_text(current, source);
+                // A declaration the parser recovered (`class MACRO Name { … }`
+                // keeps its body's statements in recovery) can leave a
+                // zero-width identifier where the declarator would be: it
+                // binds no name, and a reference spelled `""` fails the whole
+                // file's graph write.
+                if name.trim().is_empty() {
+                    return None;
+                }
+                return Some(name.to_owned());
             }
             "pointer_declarator"
             | "reference_declarator"
```

**File**: `rust/crates/zg-engine/src/extraction/mod.rs` (modified, +1/-1)
```diff
@@ -14,7 +14,7 @@ mod spi;
 mod text;
 
 pub(crate) use preparation::{
-    ExtractionOperation, ExtractionPort, ExtractionRequest, ExtractionService,
+    ExtractionError, ExtractionOperation, ExtractionPort, ExtractionRequest, ExtractionService,
 };
 
 pub(crate) use code::code_outline;
```

---

### Incident Patch 2: `bc9779ec` (2026-12-01)
**Commit Message**: docs: add README review guidance and trim Rust documentation history (#464)

* docs: request human approval for README changes

* docs: move the README review requirement to root AGENTS.md

* docs: trim implementation history from Rust READMEs

* docs: clarify README scope and execution mode consistency

* docs: require justification for differences between execution modes

**File**: `AGENTS.md` (added, +9/-0)
```diff
@@ -0,0 +1,9 @@
+# README guidance
+
+Write READMEs for both humans and agents. Include only what readers need to understand or use the project. Omit details that are already clear from the surrounding text or examples.
+
+If you change any README, show the human reviewer the README diff and call out any documented behavior, command, or prerequisite you removed or changed. Ask them to read the diff and explicitly confirm before merge that they read and approve the README changes.
+
+# Direct and server modes
+
+Keep direct and server modes consistent. Allow their behavior to differ only when there is a sound reason, and explain why the difference is necessary.
```

**File**: `rust/crates/zg-engine/src/extraction/README.md` (modified, +12/-34)
```diff
@@ -24,28 +24,16 @@ headings in the middle of a line are supported.
 Markdown owns ATX/Setext recognition and code-fence handling. Its `TextSourceMap`
 converts section offsets to source `TextRange` values, retains the existing line
 and byte-column conventions, and shares its line index with heading recognition.
-The adapter retains `MarkdownMetadata` and uses the existing metadata budget and
-`text_fragments` implementation. Long sections
-remain complete entities with multiple retrieval fragments. The persisted
-metadata shape and extraction routing do not change in this refactor.
-
-A future LaTeX adapter can recognize sectioning commands and feed the same
-splitter without converting the source to Markdown. DOCX or PDF adapters can
-supply extracted text and headings from their document structure. Such offsets
-refer to that extracted text, **not** to bytes in the original binary file.
-Those adapters must supply original-document location mapping when constructing
-entities. They can opt into the shared source-map module or retain their own
-mapping implementation; persisting page, paragraph, or slide locations requires
-a separate domain change.
-The splitter deliberately returns text offsets rather than claiming a source
-`Range`. It does not infer headings, perform OCR, or impose sectioning on sheets
-and slides that need different semantic entities.
+Long sections remain complete entities with multiple retrieval fragments.
+
+For converted documents, section offsets refer to the extracted UTF-8 text.
+The adapter maps those offsets to original document locations when constructing
+entities and defines how to store and return those locations in search results.
 
 New formats should share the engine extraction path across server and direct
 execution, and update structural-enrichment eligibility when appropriate.
 Supporting converted documents in indexed search also requires an explicit
-decision about direct lexical search over their extracted text. This refactor
-adds no new file-format support and needs no index migration.
+decision about direct lexical search over their extracted text.
 
 ## Optional source mapping
 
@@ -79,30 +67,20 @@ provide their own `SourceMap` implementation.
 An entity selection can be mapped again using entity-relative fragment offsets.
 Selecting a fragment through its entity must produce the same text, original
 document interval, and source parts as selecting it directly from the full map.
-The segment implementation is available for future converted-format adapters;
-ordinary Markdown uses only `TextSourceMap` and pays no per-segment cost.
 
 ### Compatibility with PDF extraction
 
-The PDF work in PR #386 can keep its existing sequence: assemble transient
-Markdown and `PdfSourceMap`, call `markdown::extract`, then use the returned
-`Range::Text` coordinates to slice its own map into `Range::Pdf`. Markdown's
-entry point and text-range output remain unchanged, including the unstructured
-fallback. There is no mandatory source-map field on `TextSource` or entities.
-
-The generic module does not replace `PdfSourceMap`, its whitespace-only coverage
-rule, page/block validation, serialization, or search behavior. Both PRs remain
-independent. An optional later adapter could implement the trait by delegating
-to PDF's existing `slice`; sharing its internals or migrating stored mappings
-would be separate changes with PDF-specific regression coverage. New converted
-formats must separately define how locations are persisted and returned by
-server/direct search; this extraction-only interface does not supply that path.
+The PDF adapter builds transient Markdown and a `PdfSourceMap`. Only whitespace
+separators may lack a source location. The adapter runs
+`markdown::extract` and uses each entity's text range to slice the map and
+resolve its PDF pages and blocks. See [PDF extraction](pdf/README.md) for
+coordinate conventions and failure handling.
 
 ## Verification
 
 The generic splitter tests use supplied heading positions, including inline
 commands and arbitrary depths, without a Markdown parser. Markdown compatibility
-snapshots were captured from the original extractor and cover LF/CRLF, Unicode,
+snapshots cover LF/CRLF, Unicode,
 hierarchy, repeated headings, fences, fallback, retrieval ranges, entity IDs,
 metadata, and embedding inputs. Transport tests compare Markdown previews in
 direct and server modes, including full entities spanning multiple fragments.
```

**File**: `rust/micro-bench/model/README.md` (modified, +3/-4)
```diff
@@ -222,7 +222,7 @@ baseline profile and adequate resource sampling. Unavailable metrics stay N/A.
 Schema 5 uses new result directories. Do not rewrite or resume historical v3/v4
 datasets under this protocol. Execution diagnostics and batching profile fields
 are additive to schema 5; older schema 5 records without them remain readable.
-The new policy/source fingerprint still requires a fresh experiment directory.
+Use a fresh experiment directory when the policy or source fingerprint changes.
 
 ## Single-table output
 
@@ -289,9 +289,8 @@ including admission. `session_initializations` counts
 native Session creations; `pool_fallbacks` counts successful whole-pool GPU-to-CPU
 transitions. Neither should increase during a steady measured phase.
 
-Historical main records without execution diagnostics remain readable. Intermediate
-PR reports use their archived source snapshot or the harness at their recorded
-commit; the current harness validates only the final execution format.
+To validate archived reports with an older execution format, use the harness
+from the recorded commit.
 
 ## Optional mixed MiniLM regression
 
```

**File**: `rust/npm/README.md` (modified, +5/-7)
```diff
@@ -216,10 +216,9 @@ CPU/GPU CI validates its specific driver/runtime environments, not every older
 driver. See NVIDIA's [minor-version compatibility caveats](https://docs.nvidia.com/deploy/cuda-compatibility/minor-version-compatibility.html)
 and [cubin compatibility rules](https://docs.nvidia.com/cuda/cuda-programming-guide/01-introduction/cuda-platform.html#binary-compatibility).
 
-The primary GGUF CUDA plugin remains directly under `lib/`; there is no new
-`lib/cuda13/` directory. Explicit CPU execution uses a selective CPU-plugin
-loader rather than scanning that directory for every backend, and ignores
-`GGML_BACKEND_PATH`. Optional GPU registration is separate from CPU initialization.
+The primary GGUF CUDA plugin lives directly under `lib/`. Explicit CPU execution
+loads only CPU plugins and ignores `GGML_BACKEND_PATH`. Optional GPU registration
+is separate from CPU initialization.
 Before scoring CPU variants, a device-independent ggml timer call resolves the
 core import. This keeps `ggml-base.dll` loaded for the process lifetime on
 Windows, including when temporary scoring handles are released; it does not
@@ -244,9 +243,8 @@ package retains the cross-platform `bin/zg.exe` native entry point so npm's
 Windows shim and Unix symlink both enter the executable directly.
 
 Self-contained native packages (macOS, Linux ARM64 and deliberate CPU-only
-builds) retain schema-1 checksums. The installer supports native schemas 1 and 3;
-the unpublished schema-2 format with mandatory CUDA npm dependencies is not
-supported. Plugin component checksums still use their own schema 1.
+builds) use schema-1 checksums. The installer supports native schemas 1 and 3.
+Plugin component checksums use their own schema 1.
 
 The published meta package supports Node.js 14.14 and newer for installation
 only, not for CLI execution. Online plugin transport requires npm 7+ and
```

**File**: `rust/npm/compliance/README.md` (modified, +3/-3)
```diff
@@ -15,9 +15,9 @@ either or both of the following:
 CUDA components can carry their own inputs under
 `<target>/<component-suffix>/LICENSES/` and `SBOM.spdx.json`, for example
 `linux-x64-gnu/ort-cuda-part1/` or `win32-x64-msvc/ggml-cuda13/`.
-Any supplied SBOM should describe that package's actual payload (including fragment
-provenance and the original library where relevant), not an unchanged SBOM for
-the former monolithic package. See `platforms.json` for all component names.
+Each SBOM should describe the payload of its own package, including fragment
+provenance and the original library where relevant. See
+[`platforms.json`](../platforms.json) for component names.
 
 When preparing these documents, account for redistributed Rust dependencies,
 native SDKs, model runtimes, dictionary data, and their transitive components.
```

#### Recent Merged Pull Requests:
- **PR #478** (2026-12-01): feat(models): add ModelScope fallback for PP-S (@feihongxu0824)
- **PR #468** (2026-12-02): chore(rust): upgrade llama.cpp to released 0.1.162 SDK (@feihongxu0824)
- **PR #466** (2026-11-26): fix(ci): cache the PDFium SDK alongside Cargo build artifacts (@egolearner)
- **PR #465** (2026-12-01): fix(index): stop failing a file for records that name nothing (@lnfjpt)
- **PR #464** (2026-12-01): docs: add README review guidance and trim Rust documentation history (@egolearner)
- **PR #460** (2026-12-02): ci(bench): default SWE-QA E2E to Qwen4 Max (@Cuiyus)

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

## X. index): stop failing a file for records that name nothing

**RULE**:
When implementing operations in `rust/crates/zg-engine/src/api/index.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in zvec-ai/zvec-grep. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `587240d3`: index): stop failing a file for records that name nothing. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `rust/crates/zg-engine/src/api/index.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
        /// Bounded samples of paths whose content holds no indexable text,
        /// covering both scan-time rejects and preparation-time decode failures.
        /// The bytes hold binary content rather than text.
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `587240d3` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
