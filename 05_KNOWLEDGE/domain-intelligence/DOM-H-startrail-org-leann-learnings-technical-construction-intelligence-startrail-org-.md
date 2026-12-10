# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: startrail-org-leann-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "startrail-org-leann-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-10T04:51:46.868Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-startrail-org-leann-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [startrail-org-leann-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-10T04:51:46.868Z`  
> **Learning ID**: `LEARN-EVO-startrail-org-leann-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: J (Search & Distribution Intelligence), F (Design Intelligence), G (Architecture Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), L (Deployment & Operations Intelligence), B (Product Intelligence), C (Market & Business Intelligence)
- **Confidence Rating**: 51%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from startrail-org-leann-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/startrail-org-leann-learnings.md`  
> **Source**: github ([https://github.com/StarTrail-org/LEANN](https://github.com/StarTrail-org/LEANN))  
> **Source Version**: `2eca0edb`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-10T04:51:38.996Z  
> **Learning ID**: `learn-github-startrail-org-leann`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): StarTrail-org/LEANN

> **Canonical Artifact**: `07_PROJECT_LEARNING/startrail-org-leann-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/StarTrail-org/LEANN](https://github.com/StarTrail-org/LEANN))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-10T04:51:38.989Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `StarTrail-org/LEANN`
- **Description**: [MLsys2026 Best Paper]: https://arxiv.org/abs/2506.08276. RAG on Everything with LEANN. Enjoy 97% storage savings while running a fast, accurate, and 100% private RAG application on your personal device.
- **Primary Language / Ecosystem**: Python
- **Discovered Manifests / Configurations**: pyproject.toml, README.md
- **Stars / Engagement**: 13868 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: pyproject.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `benchmarks/llm_utils.py`
```
"""
LLM utils for RAG benchmarks with Qwen3-8B and Qwen2.5-VL (multimodal)
"""

import time

try:
    import torch
    from transformers import AutoModelForCausalLM, AutoTokenizer

    HF_AVAILABLE = True
except ImportError:
    HF_AVAILABLE = False

try:
    from vllm import LLM, SamplingParams

    VLLM_AVAILABLE = True
except ImportError:
    VLLM_AVAILABLE = False


def is_qwen3_model(model_name):
    """Check if model is Qwen3"""
    return "Qwen3" in model_name or "qwen3" in model_name.lower()


def is_qwen_vl_model(model_name):
    """Check if model is Qwen2.5-VL"""
    return "Qwen2.5-VL" in model_name or "qwen2.5-vl" in model_name.lower()


def apply_qwen3_chat_template(tokenizer, prompt):
    """Apply Qwen3 chat template with thinking enabled"""
    messages = [{"role": "user", "content": prompt}]
    return tokenizer.apply_chat_template(
        messages,
        tokenize=False,
        add_generation_prompt=True,
        enable_thinking=True,
    )


def extract_thinking_answer(response):
    """Extract final answer from Qwen3 thinking model response"""
    if "<think>" in response and "</think>" in response:
        try:
            think_end = response.index("</think>") + len("</think>")
            final_answer = response[think_end:].strip()
            return final_answer
        except (ValueError, IndexError):
            pass

    return response.strip()


def load_hf_model(model_name="Qwen/Qwen3-8B", trust_remote_code=False):
    """Load HuggingFace model

    Args:
        model_name (str): Name of the model to load
        trust_remote_code (bool): Whether to allow execution of code from the model repository.
            Defaults to False for security. Only enable for trusted models.
    """
    if not HF_AVAILABLE:
        raise ImportError("transformers not available")

    if trust_remote_code:
        print(
            "⚠️  WARNING: Loading model with trust_remote_code=True. This can execute arbitrary code."
        )

    print(f"Loading HF: {model_name}")
    tokenizer = AutoTokenizer.from_pretrained(model_name, trust_remote_code=trust_remote_code)
    model = AutoModelForCausalLM.from_pretrained(
        model_name,
        torch_dtype=torch.float16 if torch.cuda.is_available() else torch.float32,
        device_map="auto",
        trust_remote_code=trust_remote_code,
    )
    return tokenizer, model


def load_vllm_model(model_name="Qwen/Qwen3-8B", trust_remote_code=False):
    """Load vLLM model

    Args:
        model_name (str): Name of the model to load
        trust_remote_code (bool): Whether to allow execution of code from the model repository.
            Defaults to False for security. Only enable for trusted models.
    """
    if not VLLM_AVAILABLE:
        raise ImportError("vllm not available")

    if trust_remote_code:
        print(
            "⚠️  WARNING: Loading model with trust_remote_code=True. This can execute arbitrary code."
        )

    print(f"Loading vLLM: {model_name}")
    llm = LLM(model=model_name, trust_remote_code=trust_remote_code)

    # Qwen3 specific config
    if is_qwen3_model(model_name):
        stop_tokens = ["<|im_end|>", "<|end_of_text|>"]
        max_tokens = 2048
    else:
        stop_tokens = None
        max_tokens = 1024

    sampling_params = SamplingParams(temperature=0.7, max_tokens=max_tokens, stop=stop_tokens)
    return llm, sampling_params


def generate_hf(tokenizer, model, prompt, max_tokens=None):
    """Generate with HF - supports Qwen3 thinking models"""
    model_name = getattr(model, "name_or_path", "unknown")
    is_qwen3 = is_qwen3_model(model_name)

    # Apply chat template for Qwen3
    if is_qwen3:
        prompt = apply_qwen3_chat_template(tokenizer, prompt)
        max_tokens = max_tokens or 2048
    else:
        max_tokens = max_tokens or 1024

    inputs = tokenizer(prompt, return_tensors="pt").to(model.device)
    with torch.no_grad():
        outputs = model.generate(
            **inputs,
            max_new_tokens=max_tokens,
            temperature=0.7,
            do_sample=True,
            pad_token_id=tokenizer.eos_token_id,
        )
    response = tokenizer.decode(outputs[0], skip_special_tokens=True)
    response = response[len(prompt) :].strip()

    # Extract final answer for thinking models
    if is_qwen3:
        return extract_thinking_answer(response)
    return response


def generate_vllm(llm, sampling_params, prompt):
    """Generate with vLLM - supports Qwen3 thinking models"""
    outputs = llm.generate([prompt], sampling_params)
    response = outputs[0].outputs[0].text.strip()

    # Extract final answer for Qwen3 thinking models
    model_name = str(llm.llm_engine.model_config.model)
    if is_qwen3_model(model_name):
        return extract_thinking_answer(response)
    return response


def create_prompt(context, query, domain="default"):
    """Create RAG prompt"""
    if domain == "emails":
        return f"Email content:\n{context}\n\nQuestion: {query}\n\nAnswer:"
    elif domain == "finance":
        return f"Financial content:\n{context}\n\nQuestion: {query}\n\nAnswer:"
    elif domain == "multimodal":
        return f"Image context:\n{context}\n\nQuestion: {query}\n\nAnswer:"
    else:
        return f"Context: {context}\n\nQuestion: {query}\n\nAnswer:"


def evaluate_rag(searcher, llm_func, queries, domain="default", top_k=3, complexity=64):
    """Simple RAG evaluation with timing"""
    search_times = []
    gen_times = []
    results = []

    for i, query in enumerate(queries):
        # Search
        start = time.time()
        docs = searcher.search(query, top_k=top_k, complexity=complexity)
        search_time = time.time() - start

        # Generate
        context = "\n\n".join([doc.text for doc in docs])
        prompt = create_prompt(context, query, domain)

        start = time.time()
        response = llm_func(prompt)
        gen_time = time.time() - start

        search_times.append(search_time)
        gen_times.append(gen_time)
        results.append(response)

        if i < 3:
            print(f"Q{i + 1}: Search={search_time:.3f}s, Gen={gen_time:.3f}s")

    return {
        "avg_search_time": sum(search_times) / len(search_times),
        "avg_generation_time": sum(gen_times) / len(gen_times),
        "results": results,
    }


def load_qwen_vl_model(model_name="Qwen/Qwen2.5-VL-7B-Instruct", trust_remote_code=False):
    """Load Qwen2.5-VL multimodal model

    Args:
        model_name (str): Name of the model to load
        trust_remote_code (bool): Whether to allow execution of code from the model repository.
            Defaults to False for security. Only enable for trusted models.
    """
    if not HF_AVAILABLE:
        raise ImportError("transformers not available")

    if trust_remote_code:
        print(
            "⚠️  WARNING: Loading model with trust_remote_code=True. This can execute arbitrary code."
        )

    print(f"Loading Qwen2.5-VL: {model_name}")

    try:
        from transformers import AutoModelForVision2Seq, AutoProcessor

        processor = AutoProcessor.from_pretrained(model_name, trust_remote_code=trust_remote_code)
        model = AutoModelForVision2Seq.from_pretrained(
            model_name,
            torch_dtype=torch.bfloat16,
            device_map="auto",
            trust_remote_code=trust_remote_code,
        )

        return processor, model

    except Exception as e:
        print(f"Failed to load with AutoModelForVision2Seq, trying specific class: {e}")

        # Fallback to specific class
        try:
            from transformers import AutoProcessor, Qwen2VLForConditionalGeneration

            processor = AutoProcessor.from_pretrained(
                model_name, trust_remote_code=trust_remote_code
            )
            model = Qwen2VLForConditionalGeneration.from_pretrained(
                model_name,
                torch_dtype=torch.bfloat16,
                device_map="auto",
                trust_remote_code=trust_remote_code,
            )

            return processor, model

        except Exception as e2:
            raise ImportError(f"Failed to load Qwen2.5-VL model: {e2}")


def generate_qwen_vl(processor, model, prompt, image_path=None, max_tokens=512):
    """Generate with Qwen2.5-VL multimodal model"""
    from PIL import Image

    # Prepare inputs
    if image_path:
        image = Image.open(image_path)
        inputs = processor(text=prompt, images=image, return_tensors="pt").to(model.device)
    else:
        inputs = processor(text=prompt, return_tensors="pt").to(model.device)

    # Generate
    with torch.no_grad():
        generated_ids = model.generate(
            **inputs, max_new_tokens=max_tokens, do_sample=False, temperature=0.1
        )

    # Decode response
    generated_ids = generated_ids[:, inputs["input_ids"].shape[1] :]
    response = processor.decode(generated_ids[0], skip_special_tokens=True)

    return response


def create_multimodal_prompt(context, query, image_descriptions, task_type="images"):
    """Create prompt for multimodal RAG"""
    if task_type == "images":
        return f"""Based on the retrieved images and their descriptions, answer the following question.

Retrieved Image Descriptions:
{context}

Question: {query}

Provide a detailed answer based on the visual content described above."""

    return f"Context: {context}\nQuestion: {query}\nAnswer:"


def evaluate_multimodal_rag(searcher, queries, processor=None, model=None, complexity=64):
    """Evaluate multimodal RAG with Qwen2.5-VL"""
    search_times = []
    gen_times = []
    results = []

    for i, query_item in enumerate(queries):
        # Handle both string and dict formats for queries
        if isinstance(query_item, dict):
            query = query_item.get("query", "")
            image_path = query_item.get("image_path")  # Optional reference image
        else:
            query = str(query_item)
            image_path = None

        # Search
        star
```

### Core Architecture Module: `packages/leann-core/src/leann/__init__.py`
```
# packages/leann-core/src/leann/__init__.py
import os
import platform

# ruff: noqa: E402  (env vars must be set before importing the rest of the package)

# Fix OpenMP/FAISS threading defaults for common platforms
system = platform.system()

if system == "Darwin":
    # macOS ARM64: prevent runaway threading and duplicate lib issues
    os.environ["OMP_NUM_THREADS"] = "1"
    os.environ["MKL_NUM_THREADS"] = "1"
    os.environ["KMP_DUPLICATE_LIB_OK"] = "TRUE"
    os.environ["KMP_BLOCKTIME"] = "0"
    # Additional fixes for PyTorch/sentence-transformers on macOS ARM64 only in CI
    if os.environ.get("CI") == "true":
        os.environ["PYTORCH_ENABLE_MPS_FALLBACK"] = "0"
        os.environ["TOKENIZERS_PARALLELISM"] = "false"
elif system == "Linux":
    # Linux CPU-only: default to single-thread to avoid FAISS/ZMQ hangs (issue #208)
    os.environ.setdefault("OMP_NUM_THREADS", "1")
    os.environ.setdefault("MKL_NUM_THREADS", "1")
    os.environ.setdefault("FAISS_NUM_THREADS", "1")
    os.environ.setdefault("OMP_WAIT_POLICY", "PASSIVE")

from typing import TYPE_CHECKING, Any

if TYPE_CHECKING:
    from .api import LeannBuilder, LeannChat, LeannSearcher
    from .react_agent import ReActAgent, create_react_agent
    from .registry import BACKEND_REGISTRY

# The public API is resolved lazily (PEP 562). Importing a lightweight
# submodule such as ``leann.mcp`` or ``leann.settings`` must not pull in the
# whole stack (api -> chat -> embedding server -> faiss backends), which costs
# gigabytes of resident memory for processes that only need a few helpers.
# Backend auto-discovery runs when ``leann.api`` is first imported.
_LAZY_ATTRS = {
    "LeannBuilder": ".api",
    "LeannChat": ".api",
    "LeannSearcher": ".api",
    "ReActAgent": ".react_agent",
    "create_react_agent": ".react_agent",
    "BACKEND_REGISTRY": ".registry",
}

__all__ = [
    "BACKEND_REGISTRY",
    "LeannBuilder",
    "LeannChat",
    "LeannSearcher",
    "ReActAgent",
    "create_react_agent",
]


def __getattr__(name: str) -> Any:
    module_name = _LAZY_ATTRS.get(name)
    if module_name is None:
        raise AttributeError(f"module {__name__!r} has no attribute {name!r}")
    import importlib

    if name == "BACKEND_REGISTRY":
        # Make sure backends are discovered before handing out the registry.
        importlib.import_module(".api", __name__)
    value = getattr(importlib.import_module(module_name, __name__), name)
    globals()[name] = value  # cache so __getattr__ is only hit once per name
    return value


def __dir__() -> list[str]:
    return sorted(set(globals()) | set(__all__))

```

### Core Architecture Module: `packages/leann-core/src/leann/__main__.py`
```
from leann.cli import main

main()

```

### Core Architecture Module: `packages/leann-core/src/leann/api.py`
```
"""
This file contains the core API for the LEANN project, now definitively updated
with the correct, original embedding logic from the user's reference code.
"""

import json
import logging
import os
import pickle
import re
import threading
import time
import warnings
from abc import ABC, abstractmethod
from dataclasses import dataclass, field
from pathlib import Path
from typing import Any, Literal, Optional, Union

import numpy as np

from leann.interactive_utils import create_api_session
from leann.interface import LeannBackendSearcherInterface

from .chat import get_llm
from .embedding_server_manager import EmbeddingServerManager
from .index_offsets import load_offset_map
from .interface import LeannBackendFactoryInterface
from .metadata_filter import MetadataFilterEngine
from .registry import BACKEND_REGISTRY, autodiscover_backends

logger = logging.getLogger(__name__)

_EMBEDDINGS_PICKLE_GLOBALS = {
    ("numpy", "dtype"),
    ("numpy", "ndarray"),
    ("numpy.core.multiarray", "_reconstruct"),
    ("numpy.core.multiarray", "scalar"),
    ("numpy.core.numeric", "_frombuffer"),
    ("numpy._core.multiarray", "_reconstruct"),
    ("numpy._core.multiarray", "scalar"),
    ("numpy._core.numeric", "_frombuffer"),
}


class _EmbeddingsUnpickler(pickle.Unpickler):
    def find_class(self, module: str, name: str):
        if (module, name) in _EMBEDDINGS_PICKLE_GLOBALS:
            return super().find_class(module, name)
        raise pickle.UnpicklingError(
            f"Global object {module}.{name} is not allowed in an embeddings file"
        )

    def persistent_load(self, pid):
        raise pickle.UnpicklingError("Persistent references are not allowed in an embeddings file")


def _load_embeddings_pickle(path: str) -> tuple[Any, np.ndarray]:
    with open(path, "rb") as handle:
        data = _EmbeddingsUnpickler(handle).load()

    if not isinstance(data, tuple) or len(data) != 2:
        raise ValueError(
            f"Invalid embeddings file format. Expected tuple with 2 elements, got {type(data)}"
        )

    ids, embeddings = data
    if not isinstance(embeddings, np.ndarray):
        raise ValueError(f"Expected embeddings to be numpy array, got {type(embeddings)}")
    if embeddings.dtype.kind in {"O", "V"}:
        raise ValueError("Embeddings must use a numeric dtype")
    return ids, embeddings


# Passage ID schemes recorded in <index>.meta.json["passage_id_scheme"].
# - "sequential": today's default; IDs are str(insertion_index) (api.py:add_text).
# - "content-hash": planned in #329; IDs are sha256(text)[:16], stable across
#   file moves and reorderings.
# Older indexes have no passage_id_scheme field — readers must default to
# "sequential" when the key is absent. See #329 for the rollout plan.
PASSAGE_ID_SCHEME_SEQUENTIAL = "sequential"
PASSAGE_ID_SCHEME_CONTENT_HASH = "content-hash"

_CJK_CHARACTERS = "\u3400-\u4dbf\u4e00-\u9fff\uf900-\ufaff\u3040-\u30ff\uac00-\ud7af"
_CJK_RUN = re.compile(f"[{_CJK_CHARACTERS}]+")


def _fts5_cjk_ngrams(match: re.Match[str]) -> str:
    """Expand a CJK run into unigram and bigram tokens for SQLite FTS5."""
    text = match.group()
    tokens = " ".join([*text, *(text[i : i + 2] for i in range(len(text) - 1))])
    # Keep adjacent non-CJK words separate from the first and last n-grams.
    return f" {tokens} "


def _fts5_cjk_query(query: str) -> str:
    """Build a safe FTS5 query that requires every CJK bigram in each term."""
    # Unicode \w includes CJK, so exclude it from the non-CJK alternative.
    tokens = re.findall(rf"[{_CJK_CHARACTERS}]+|[^\W{_CJK_CHARACTERS}]+", query.lower())
    terms = []
    for token in tokens:
        if _CJK_RUN.fullmatch(token):
            ngrams = (
                [token] if len(token) == 1 else [token[i : i + 2] for i in range(len(token) - 1)]
            )
            terms.append("(" + " AND ".join(f'"{ngram}"' for ngram in ngrams) + ")")
        else:
            terms.append(f'"{token}"')
    return " OR ".join(terms)


def _vector_scores_are_distances(backend_name: str, distance_metric: str | None) -> bool:
    """Whether a backend's returned 'distances' are lower-is-better.

    faiss (HNSW/IVF) and DiskANN return raw inner product for the
    inner-product metrics ("mips"/"cosine") — higher is better — but L2
    distance for "l2". flashlib* backends always return kneighbors L2
    distance regardless of the configured metric.
    """
    metric = (distance_metric or "mips").lower()
    return metric == "l2" or backend_name.startswith("flashlib")


def get_registered_backends() -> list[str]:
    """Get list of registered backend names."""
    return list(BACKEND_REGISTRY.keys())


def compute_embeddings(
    chunks: list[str],
    model_name: str,
    mode: str = "sentence-transformers",
    use_server: bool = True,
    port: Optional[int] = None,
    is_build=False,
    provider_options: Optional[dict[str, Any]] = None,
) -> np.ndarray:
    """
    Computes embeddings using different backends.

    Args:
        chunks: List of text chunks to embed
        model_name: Name of the embedding model
        mode: Embedding backend mode. Options:
            - "sentence-transformers": Use sentence-transformers library (default)
            - "mlx": Use MLX backend for Apple Silicon
            - "openai": Use OpenAI embedding API
            - "gemini": Use Google Gemini embedding API
        use_server: Whether to use embedding server (True for search, False for build)

    Returns:
        numpy array of embeddings
    """
    if use_server:
        # Use embedding server (for search/query)
        if port is None:
            raise ValueError("port is required when use_server is True")
        return compute_embeddings_via_server(chunks, model_name, port=port)
    else:
        # Use direct computation (for build_index)
        from .embedding_compute import (
            compute_embeddings as compute_embeddings_direct,
        )

        return compute_embeddings_direct(
            chunks,
            model_name,
            mode=mode,
            is_build=is_build,
            provider_options=provider_options,
        )


def compute_embeddings_via_server(chunks: list[str], model_name: str, port: int) -> np.ndarray:
    """Computes embeddings using sentence-transformers.

    Args:
        chunks: List of text chunks to embed
        model_name: Name of the sentence transformer model
    """
    logger.info(
        f"Computing embeddings for {len(chunks)} chunks using SentenceTransformer model '{model_name}' (via embedding server)..."
    )
    import msgpack
    import numpy as np
    import zmq

    # Connect to embedding server
    context = zmq.Context()
    socket = context.socket(zmq.REQ)
    socket.connect(f"tcp://localhost:{port}")

    # Send chunks to server for embedding computation
    request = chunks
    socket.send(msgpack.packb(request))

    # Receive embeddings from server
    response = socket.recv()
    embeddings_list = msgpack.unpackb(response)

    # Convert back to numpy array
    embeddings = np.array(embeddings_list, dtype=np.float32)

    socket.close()
    context.term()

    return embeddings


@dataclass
class SearchResult:
    id: str
    score: float
    text: str
    metadata: dict[str, Any] = field(default_factory=dict)


class PassageManager:
    def __init__(
        self, passage_sources: list[dict[str, Any]], metadata_file_path: Optional[str] = None
    ):
        self.offset_maps: dict[str, dict[str, int]] = {}
        self.passage_files: dict[str, str] = {}
        # Avoid materializing a single gigantic global map to reduce memory
        # footprint on very large corpora (e.g., 60M+ passages). Instead, keep
        # per-shard maps and do a lightweight per-shard lookup on demand.
        self._total_count: int = 0
        self.filter_engine = MetadataFilterEngine()  # Initialize filter engine

        # Derive index base name for standard sibling fallbacks, e.g., <index_name>.passages.*
        index_name_base = None
        if metadata_file_path:
            meta_name = Path(metadata_file_path).name
            if meta_name.endswith(".meta.json"):
                index_name_base = meta_name[: -len(".meta.json")]

        for source in passage_sources:
            assert source["type"] == "jsonl", "only jsonl is supported"
            passage_file = source.get("path", "")
            index_file = source.get("index_path", "")  # .idx file

            # Fix path resolution - relative paths should be relative to metadata file directory
            def _resolve_candidates(
                primary: str,
                relative_key: str,
                default_name: Optional[str],
                source_dict: dict[str, Any],
            ) -> list[Path]:
                """
                Build an ordered list of candidate paths. For relative paths specified in
                metadata, prefer resolution relative to the metadata file directory first,
                then fall back to CWD-based resolution, and finally to conventional
                sibling defaults (e.g., <index_base>.passages.idx / .jsonl).
                """
                candidates: list[Path] = []
                # 1) Primary path
                if primary:
                    p = Path(primary)
                    if p.is_absolute():
                        candidates.append(p)
                    else:
                        # Prefer metadata-relative resolution for relative paths
                        if metadata_file_path:
                            candidates.append(Path(metadata_file_path).parent / p)
                        # Also consider CWD-relative as a fallback for legacy layouts
                        candidates.append(Path.cwd() / p)
                # 2) metadata-relative explicit relative key (if present)
                if metadata_file_path and source_dict.get(relative_key):
                    candidates.append(Path(metadata_file_path).parent / source_dict[relative_
```

### Core Architecture Module: `packages/leann-core/src/leann/chat.py`
```
#!/usr/bin/env python3
"""
This file contains the chat generation logic for the LEANN project,
supporting different backends like Ollama, Hugging Face Transformers, and a simulation mode.
"""

import difflib
import logging
import os
from abc import ABC, abstractmethod
from typing import Any, Callable, Optional, cast

from .settings import (
    resolve_anthropic_api_key,
    resolve_anthropic_base_url,
    resolve_atlascloud_api_key,
    resolve_atlascloud_base_url,
    resolve_litellm_api_key,
    resolve_litellm_base_url,
    resolve_minimax_api_key,
    resolve_minimax_base_url,
    resolve_novita_api_key,
    resolve_novita_base_url,
    resolve_ollama_host,
    resolve_openai_api_key,
    resolve_openai_base_url,
)

# Configure logging
logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)


def check_ollama_models(host: str) -> list[str]:
    """Check available Ollama models and return a list"""
    try:
        import requests

        response = requests.get(f"{host}/api/tags", timeout=5)
        if response.status_code == 200:
            data = response.json()
            return [model["name"] for model in data.get("models", [])]
        return []
    except Exception:
        return []


def check_ollama_model_exists_remotely(model_name: str) -> tuple[bool, list[str]]:
    """Check if a model exists in Ollama's remote library and return available tags

    Returns:
        (model_exists, available_tags): bool and list of matching tags
    """
    try:
        import re

        import requests

        # Split model name and tag
        if ":" in model_name:
            base_model, requested_tag = model_name.split(":", 1)
        else:
            base_model, requested_tag = model_name, None

        # First check if base model exists in library
        library_response = requests.get("https://ollama.com/library", timeout=8)
        if library_response.status_code != 200:
            return True, []  # Assume exists if can't check

        # Extract model names from library page
        models_in_library = re.findall(r'href="/library/([^"]+)"', library_response.text)

        if base_model not in models_in_library:
            return False, []  # Base model doesn't exist

        # If base model exists, get available tags
        tags_response = requests.get(f"https://ollama.com/library/{base_model}/tags", timeout=8)
        if tags_response.status_code != 200:
            return True, []  # Base model exists but can't get tags

        # Extract tags for this model - be more specific to avoid HTML artifacts
        tag_pattern = rf"{re.escape(base_model)}:[a-zA-Z0-9\.\-_]+"
        raw_tags = re.findall(tag_pattern, tags_response.text)

        # Clean up tags - remove HTML artifacts and duplicates
        available_tags = []
        seen = set()
        for tag in raw_tags:
            # Skip if it looks like HTML (contains < or >)
            if "<" in tag or ">" in tag:
                continue
            if tag not in seen:
                seen.add(tag)
                available_tags.append(tag)

        # Check if exact model exists
        if requested_tag is None:
            # User just requested base model, suggest tags
            return True, available_tags[:10]  # Return up to 10 tags
        else:
            exact_match = model_name in available_tags
            return exact_match, available_tags[:10]

    except Exception:
        pass

    # If scraping fails, assume model might exist (don't block user)
    return True, []


def search_ollama_models_fuzzy(query: str, available_models: list[str]) -> list[str]:
    """Use intelligent fuzzy search for Ollama models"""
    if not available_models:
        return []

    query_lower = query.lower()
    suggestions = []

    # 1. Exact matches first
    exact_matches = [m for m in available_models if query_lower == m.lower()]
    suggestions.extend(exact_matches)

    # 2. Starts with query
    starts_with = [
        m for m in available_models if m.lower().startswith(query_lower) and m not in suggestions
    ]
    suggestions.extend(starts_with)

    # 3. Contains query
    contains = [m for m in available_models if query_lower in m.lower() and m not in suggestions]
    suggestions.extend(contains)

    # 4. Base model name matching (remove version numbers)
    def get_base_name(model_name: str) -> str:
        """Extract base name without version (e.g., 'llama3:8b' -> 'llama3')"""
        return model_name.split(":")[0].split("-")[0]

    query_base = get_base_name(query_lower)
    base_matches = [
        m
        for m in available_models
        if get_base_name(m.lower()) == query_base and m not in suggestions
    ]
    suggestions.extend(base_matches)

    # 5. Family/variant matching
    model_families = {
        "llama": ["llama2", "llama3", "alpaca", "vicuna", "codellama"],
        "qwen": ["qwen", "qwen2", "qwen3"],
        "gemma": ["gemma", "gemma2"],
        "phi": ["phi", "phi2", "phi3"],
        "mistral": ["mistral", "mixtral", "openhermes"],
        "dolphin": ["dolphin", "openchat"],
        "deepseek": ["deepseek", "deepseek-coder"],
    }

    query_family = None
    for family, variants in model_families.items():
        if any(variant in query_lower for variant in variants):
            query_family = family
            break

    if query_family:
        family_variants = model_families[query_family]
        family_matches = [
            m
            for m in available_models
            if any(variant in m.lower() for variant in family_variants) and m not in suggestions
        ]
        suggestions.extend(family_matches)

    # 6. Use difflib for remaining fuzzy matches
    remaining_models = [m for m in available_models if m not in suggestions]
    difflib_matches = difflib.get_close_matches(query_lower, remaining_models, n=3, cutoff=0.4)
    suggestions.extend(difflib_matches)

    return suggestions[:8]  # Return top 8 suggestions


# Remove this function entirely - we don't need external API calls for Ollama


# Remove this too - no need for fallback


def suggest_similar_models(invalid_model: str, available_models: list[str]) -> list[str]:
    """Use difflib to find similar model names"""
    if not available_models:
        return []

    # Get close matches using fuzzy matching
    suggestions = difflib.get_close_matches(invalid_model, available_models, n=3, cutoff=0.3)
    return suggestions


def check_hf_model_exists(model_name: str) -> bool:
    """Quick check if HuggingFace model exists without downloading"""
    try:
        from huggingface_hub import model_info

        model_info(model_name)
        return True
    except Exception:
        return False


def get_popular_hf_models() -> list[str]:
    """Return a list of popular HuggingFace models for suggestions"""
    try:
        from huggingface_hub import list_models

        # Get popular text-generation models, sorted by downloads
        models = list_models(
            filter="text-generation",
            sort="downloads",
            direction=-1,
            limit=20,  # Get top 20 most downloaded
        )

        # Extract model names and filter for chat/conversation models
        model_names = []
        chat_keywords = ["chat", "instruct", "dialog", "conversation", "assistant"]

        for model in models:
            model_name = model.id if hasattr(model, "id") else str(model)
            # Prioritize models with chat-related keywords
            if any(keyword in model_name.lower() for keyword in chat_keywords):
                model_names.append(model_name)
            elif len(model_names) < 10:  # Fill up with other popular models
                model_names.append(model_name)

        return model_names[:10] if model_names else _get_fallback_hf_models()

    except Exception:
        # Fallback to static list if API call fails
        return _get_fallback_hf_models()


def _get_fallback_hf_models() -> list[str]:
    """Fallback list of popular HuggingFace models"""
    return [
        "microsoft/DialoGPT-medium",
        "microsoft/DialoGPT-large",
        "facebook/blenderbot-400M-distill",
        "microsoft/phi-2",
        "deepseek-ai/deepseek-llm-7b-chat",
        "microsoft/DialoGPT-small",
        "facebook/blenderbot_small-90M",
        "microsoft/phi-1_5",
        "facebook/opt-350m",
        "EleutherAI/gpt-neo-1.3B",
    ]


def search_hf_models_fuzzy(query: str, limit: int = 10) -> list[str]:
    """Use HuggingFace Hub's native fuzzy search for model suggestions"""
    try:
        from huggingface_hub import list_models

        # HF Hub's search is already fuzzy! It handles typos and partial matches
        models = list_models(
            search=query,
            filter="text-generation",
            sort="downloads",
            direction=-1,
            limit=limit,
        )

        model_names = [model.id if hasattr(model, "id") else str(model) for model in models]

        # If direct search doesn't return enough results, try some variations
        if len(model_names) < 3:
            # Try searching for partial matches or common variations
            variations = []

            # Extract base name (e.g., "gpt3" from "gpt-3.5")
            base_query = query.lower().replace("-", "").replace(".", "").replace("_", "")
            if base_query != query.lower():
                variations.append(base_query)

            # Try common model name patterns
            if "gpt" in query.lower():
                variations.extend(["gpt2", "gpt-neo", "gpt-j", "dialoGPT"])
            elif "llama" in query.lower():
                variations.extend(["llama2", "alpaca", "vicuna"])
            elif "bert" in query.lower():
                variations.extend(["roberta", "distilbert", "albert"])

            # Search with variations
            for var in variations[:2]:  # Limit to 2 variations to avoid too many API calls
                try:
                    var_models = list_m
```

### Core Architecture Module: `packages/leann-core/src/leann/chunking_utils.py`
```
"""
Enhanced chunking utilities with AST-aware code chunking support.
Packaged within leann-core so installed wheels can import it reliably.
"""

import logging
import re
from pathlib import Path
from typing import Any, Optional

from llama_index.core.node_parser import SentenceSplitter

logger = logging.getLogger(__name__)

# Flag to ensure AST token warning only shown once per session
_ast_token_warning_shown = False


# Chunk sizes are counted in tiktoken tokens, but BERT-style WordPiece tokenizers
# count ~30% more on web text and code, and SentenceSplitter overshoots on spans it
# cannot split (tables, long lines). At 70% of the model limit, <1% of chunk text is
# truncated by all-MiniLM-L6-v2 (256 tokens) on web pages and Python sources.
CHUNK_TOKEN_BUDGET_RATIO = 0.7


def cap_chunk_size(chunk_size: int, model_token_limit: int) -> int:
    """Cap a SentenceSplitter chunk size (tiktoken tokens) so chunks fit the embedding model."""
    return min(chunk_size, max(1, int(model_token_limit * CHUNK_TOKEN_BUDGET_RATIO)))


def estimate_token_count(text: str) -> int:
    """
    Estimate token count for a text string.
    Uses conservative estimation: ~4 characters per token for natural text,
    ~1.2 tokens per character for code (worse tokenization).

    Args:
        text: Input text to estimate tokens for

    Returns:
        Estimated token count
    """
    try:
        import tiktoken

        encoder = tiktoken.get_encoding("cl100k_base")
        return len(encoder.encode(text, disallowed_special=()))
    except ImportError:
        # Fallback: Conservative character-based estimation
        # Assume worst case for code: 1.2 tokens per character
        return int(len(text) * 1.2)


def calculate_safe_chunk_size(
    model_token_limit: int,
    overlap_size: int,
    chunking_mode: str = "traditional",
    safety_factor: float = 0.9,
) -> int:
    """
    Calculate safe chunk size accounting for overlap and safety margin.

    Args:
        model_token_limit: Maximum tokens supported by embedding model
        overlap_size: Overlap units (tokens for traditional, chars for AST)
        chunking_mode: "traditional" (tokens) or "ast" (characters)
        safety_factor: Safety margin (0.9 = 10% safety margin)

    Returns:
        Safe chunk size: tokens for traditional, characters for AST
    """
    safe_limit = int(model_token_limit * safety_factor)

    if chunking_mode == "traditional":
        # Traditional chunking uses tokens
        # Max chunk = chunk_size + overlap, so chunk_size = limit - overlap
        return max(1, safe_limit - overlap_size)
    else:  # AST chunking
        # AST uses characters, need to convert
        # Conservative estimate: 1.2 tokens per char for code
        overlap_chars = int(overlap_size * 3)  # ~3 chars per token for code
        safe_chars = int(safe_limit / 1.2)
        return max(1, safe_chars - overlap_chars)


def validate_chunk_token_limits(chunks: list[str], max_tokens: int = 512) -> tuple[list[str], int]:
    """
    Validate that chunks don't exceed token limits and truncate if necessary.

    Args:
        chunks: List of text chunks to validate
        max_tokens: Maximum tokens allowed per chunk

    Returns:
        Tuple of (validated_chunks, num_truncated)
    """
    validated_chunks = []
    num_truncated = 0

    for i, chunk in enumerate(chunks):
        estimated_tokens = estimate_token_count(chunk)

        if estimated_tokens > max_tokens:
            # Truncate chunk to fit token limit
            try:
                import tiktoken

                encoder = tiktoken.get_encoding("cl100k_base")
                tokens = encoder.encode(chunk, disallowed_special=())
                if len(tokens) > max_tokens:
                    truncated_tokens = tokens[:max_tokens]
                    truncated_chunk = encoder.decode(truncated_tokens)
                    validated_chunks.append(truncated_chunk)
                    num_truncated += 1
                    logger.warning(
                        f"Truncated chunk {i} from {len(tokens)} to {max_tokens} tokens "
                        f"(from {len(chunk)} to {len(truncated_chunk)} characters)"
                    )
                else:
                    validated_chunks.append(chunk)
            except ImportError:
                # Fallback: Conservative character truncation
                char_limit = int(max_tokens / 1.2)  # Conservative for code
                if len(chunk) > char_limit:
                    truncated_chunk = chunk[:char_limit]
                    validated_chunks.append(truncated_chunk)
                    num_truncated += 1
                    logger.warning(
                        f"Truncated chunk {i} from {len(chunk)} to {char_limit} characters "
                        f"(conservative estimate for {max_tokens} tokens)"
                    )
                else:
                    validated_chunks.append(chunk)
        else:
            validated_chunks.append(chunk)

    if num_truncated > 0:
        logger.warning(f"Truncated {num_truncated}/{len(chunks)} chunks to fit token limits")

    return validated_chunks, num_truncated


# Code file extensions supported by astchunk
CODE_EXTENSIONS = {
    ".py": "python",
    ".java": "java",
    ".cs": "csharp",
    ".ts": "typescript",
    ".tsx": "typescript",
    ".js": "typescript",
    ".jsx": "typescript",
}


def detect_code_files(documents, code_extensions=None) -> tuple[list, list]:
    """Separate documents into code files and regular text files."""
    if code_extensions is None:
        code_extensions = CODE_EXTENSIONS

    code_docs = []
    text_docs = []

    for doc in documents:
        file_path = doc.metadata.get("file_path", "") or doc.metadata.get("file_name", "")
        if file_path:
            file_ext = Path(file_path).suffix.lower()
            if file_ext in code_extensions:
                doc.metadata["language"] = code_extensions[file_ext]
                doc.metadata["is_code"] = True
                code_docs.append(doc)
            else:
                doc.metadata["is_code"] = False
                text_docs.append(doc)
        else:
            doc.metadata["is_code"] = False
            text_docs.append(doc)

    logger.info(f"Detected {len(code_docs)} code files and {len(text_docs)} text files")
    return code_docs, text_docs


def get_language_from_extension(file_path: str) -> Optional[str]:
    """Return language string from a filename/extension using CODE_EXTENSIONS."""
    ext = Path(file_path).suffix.lower()
    return CODE_EXTENSIONS.get(ext)


def _parse_ast_chunk_output(chunk: Any) -> tuple[str | None, dict[str, Any]]:
    """Normalize the various chunk output formats from ASTChunkBuilder.

    astchunk can return objects (with a ``.text`` attr), plain strings, or
    dicts (``{"content": ..., "metadata": ...}``).  This helper returns a
    uniform ``(text, metadata)`` pair regardless of the input shape.
    """
    if hasattr(chunk, "text"):
        return (str(chunk.text) if chunk.text else None, {})
    if isinstance(chunk, str):
        return (chunk, {})
    if isinstance(chunk, dict):
        meta = chunk.get("metadata", {})
        if "content" in chunk:
            return (chunk["content"], meta)
        if "text" in chunk:
            return (chunk["text"], meta)
        return (str(chunk), {})
    return (str(chunk), {})


def _add_missing_text(
    code: str, chunks: list[tuple[str | None, dict[str, Any]]], max_chunk_size: int
) -> list[tuple[str | None, dict[str, Any]]]:
    """Add the source text that no chunk holds, in chunks of at most max_chunk_size characters.

    astchunk pads each node to its tree-sitter row and byte column, so row k of a chunk is
    source row start_line_no + k, byte for byte wherever the chunk is not whitespace.
    """
    # Some astchunk metadata templates (such as "none") give no start_line_no to place chunks by.
    if any("start_line_no" not in metadata for _, metadata in chunks):
        return chunks
    source = code.encode("utf-8").split(b"\n")
    rows = [bytearray(row) for row in source]
    if code.startswith("\ufeff"):
        rows[0][:3] = b"   "  # a byte-order mark is not text; tree-sitter's tree starts after it
    # Blank out every byte a chunk holds; what is left is the missing text, in its columns.
    for text, metadata in chunks:
        for k, line in enumerate((text or "").encode("utf-8").split(b"\n")):
            row = rows[metadata["start_line_no"] + k]
            for held in re.finditer(rb"\S+", line):
                row[held.start() : held.end()] = b" " * len(held[0])

    # Consecutive rows of missing text become chunks; a longer row is cut inside the row.
    added: list[tuple[str | None, dict[str, Any]]] = []
    size = 0  # non-whitespace characters in added[-1]
    in_run = False
    for r, row in enumerate(rows):
        if not row.strip():
            # Blank rows stay inside an added chunk; a row of code the chunks hold ends it.
            in_run = in_run and not source[r].strip()
            continue
        text = row.decode("utf-8")
        cols = [m.start() for m in re.finditer(r"\S", text, re.ASCII)]
        for i in range(0, len(cols), max_chunk_size):
            piece_cols = cols[i : i + max_chunk_size]
            start, end = piece_cols[0], piece_cols[-1] + 1
            piece = " " * len(text[:start].encode("utf-8")) + text[start:end]
            if in_run and i == 0 and size + len(piece_cols) <= max_chunk_size:
                last_text, last_metadata = added[-1]
                gap = "\n" * (r - last_metadata["end_line_no"])
                added[-1] = (f"{last_text}{gap}{piece}", {**last_metadata, "end_line_no": r})
                size += len(piece_cols)
            else:
                added.append((piece, {"start_line_no": r, "end_line_no": r}))
                size = len(piece_cols)
            in_run = True
    return sorted(chunks + added, key=lambda chunk: chunk[1]["
```

### Core Architecture Module: `packages/leann-core/src/leann/cli.py`
```
import argparse
import asyncio
import contextlib
import hashlib
import io
import json
import os
import pickle
import re
import sys
import time
import uuid
from pathlib import Path
from typing import Any, Optional, Union

from llama_index.core import SimpleDirectoryReader
from llama_index.core.node_parser import SentenceSplitter
from tqdm import tqdm

from .api import Fts5BM25Index, LeannBuilder, LeannChat, LeannSearcher
from .embedding_server_manager import EmbeddingServerManager
from .index_offsets import load_offset_map
from .interactive_utils import create_cli_session
from .readers import FallbackTextReader
from .registry import DEFAULT_INDEX_SCAN_DEPTH, iter_index_meta_files, register_project_directory
from .settings import (
    resolve_anthropic_base_url,
    resolve_atlascloud_api_key,
    resolve_atlascloud_base_url,
    resolve_litellm_api_key,
    resolve_litellm_base_url,
    resolve_minimax_api_key,
    resolve_minimax_base_url,
    resolve_novita_api_key,
    resolve_novita_base_url,
    resolve_ollama_host,
    resolve_openai_api_key,
    resolve_openai_base_url,
)
from .sync import DEFAULT_INDEX_EXTENSIONS, FileSynchronizer, parse_include_extensions


def _build_text_file_extractor() -> dict[str, FallbackTextReader]:
    """Map plain-text extensions to a reader that preserves non-UTF-8 text.

    llama-index ships dedicated readers for a few extensions (e.g. .pdf,
    .docx, .pptx, .ipynb); those keep their default reader. Every other
    extension in DEFAULT_INDEX_EXTENSIONS is plain text and would otherwise
    go through SimpleDirectoryReader's standard read, which decodes with
    errors="ignore" and silently drops undecodable bytes ("crème brûlée"
    becomes "crme brle", issue #483). Deriving the already-covered set
    from supported_suffix_fn() keeps this correct across llama-index
    versions. file_extractor values must be reader instances, not classes.
    """
    covered = set(SimpleDirectoryReader.supported_suffix_fn())
    return {
        ext: FallbackTextReader() for ext in DEFAULT_INDEX_EXTENSIONS if ext.lower() not in covered
    }


class _CaseInsensitiveExtensions(frozenset):
    """SimpleDirectoryReader tests `path.suffix in required_exts` with the suffix as spelled."""

    def __contains__(self, suffix: object) -> bool:
        return isinstance(suffix, str) and super().__contains__(suffix.lower())


# Plain-text extensions read through FallbackTextReader so Latin-1 /
# Windows-1252 files keep their accented characters (issue #483).
TEXT_FILE_EXTRACTOR = _build_text_file_extractor()


def _non_negative_int(value: str) -> int:
    parsed_value = int(value)
    if parsed_value < 0:
        raise argparse.ArgumentTypeError("must be non-negative")
    return parsed_value


def _default_embedding_model() -> str:
    """Pick a sensible default embedding model based on platform.

    | Platform   | Default model                                  |
    |------------|------------------------------------------------|
    | NVIDIA GPU | BAAI/bge-base-en-v1.5                          |
    | macOS      | sentence-transformers/all-MiniLM-L6-v2         |
    | Other/CPU  | sentence-transformers/all-MiniLM-L6-v2         |
    """

    try:
        import torch

        if torch.cuda.is_available():
            return "BAAI/bge-base-en-v1.5"
    except ImportError:
        pass

    # macOS (MPS or CPU) and all other platforms: lightweight model
    return "sentence-transformers/all-MiniLM-L6-v2"


def _normalize_path(path: str) -> str:
    """Return absolute path string for consistent keys."""
    if not path:
        return path
    return str(Path(path).resolve())


def _cleanup_path(path: Path) -> None:
    if path.is_dir():
        import shutil

        shutil.rmtree(path)
    elif path.exists():
        path.unlink()


def _existing_index_artifacts(index_dir: Path) -> bool:
    return (
        (index_dir / "documents.leann.meta.json").exists()
        and (index_dir / "documents.leann.passages.jsonl").exists()
        and (index_dir / "documents.leann.passages.idx").exists()
    )


def _publish_rebuilt_index(staging_dir: Path, index_dir: Path) -> None:
    """Publish a staged full rebuild, restoring the previous directory if publish fails."""
    backup_dir = index_dir.with_name(f".{index_dir.name}.backup-{uuid.uuid4().hex}")
    live_moved = False
    published = False
    try:
        if index_dir.exists():
            os.replace(index_dir, backup_dir)
            live_moved = True
        os.replace(staging_dir, index_dir)
        published = True
    except Exception:
        if published:
            _cleanup_path(index_dir)
        if live_moved and backup_dir.exists():
            os.replace(backup_dir, index_dir)
        raise
    else:
        if backup_dir.exists():
            _cleanup_path(backup_dir)


@contextlib.contextmanager
def suppress_cpp_output(suppress: bool = True):
    """Context manager to suppress C++ stdout/stderr output from FAISS/HNSW
    while preserving Python print() output.

    C++ native code writes directly to OS file descriptors (fd 1 / fd 2).
    Python print() goes through sys.stdout / sys.stderr, which are Python
    file objects.  We redirect the OS fds to /dev/null (silencing C++) but
    point sys.stdout / sys.stderr at copies of the *original* fds so that
    Python output still reaches the terminal.
    """
    if not suppress:
        yield
        return

    # 1. Duplicate the original OS file descriptors.
    #    May fail in no-console environments (e.g. pythonw, Windows GUI apps)
    #    where fd 1/2 are not valid — in that case, skip suppression.
    try:
        saved_stdout_fd = os.dup(1)
        saved_stderr_fd = os.dup(2)
    except OSError:
        yield
        return

    # 2. Build Python file objects that write to the saved (real) fds.
    #    closefd=False so closing these wrappers won't close the duped fds.
    py_stdout = io.TextIOWrapper(
        io.FileIO(saved_stdout_fd, mode="w", closefd=False), encoding=sys.stdout.encoding or "utf-8"
    )
    py_stderr = io.TextIOWrapper(
        io.FileIO(saved_stderr_fd, mode="w", closefd=False), encoding=sys.stderr.encoding or "utf-8"
    )

    old_sys_stdout = sys.stdout
    old_sys_stderr = sys.stderr

    try:
        # 3. Redirect OS-level fds to /dev/null → silences C++ output
        devnull = os.open(os.devnull, os.O_WRONLY)
        os.dup2(devnull, 1)
        os.dup2(devnull, 2)
        os.close(devnull)

        # 4. Point Python's sys.stdout/stderr at the real terminal
        sys.stdout = py_stdout
        sys.stderr = py_stderr

        yield
    finally:
        # 5. Restore everything
        #    Flush wrappers first (they still need the saved fds to be open)
        py_stdout.flush()
        py_stderr.flush()

        sys.stdout = old_sys_stdout
        sys.stderr = old_sys_stderr

        os.dup2(saved_stdout_fd, 1)
        os.dup2(saved_stderr_fd, 2)
        os.close(saved_stdout_fd)
        os.close(saved_stderr_fd)


def extract_pdf_text_with_pymupdf(file_path: str) -> str | None:
    """Extract text from PDF using PyMuPDF for better quality."""
    try:
        if os.path.getsize(file_path) == 0:
            # Empty file: nothing to extract, skip instead of letting
            # fitz.EmptyFileError abort the whole build.
            return ""

        import fitz  # PyMuPDF

        doc = fitz.open(file_path)
        text = ""
        for page in doc:
            text += page.get_text()
        doc.close()
        return text
    except ImportError:
        # Fallback to default reader
        return None
    except Exception:
        # Skip corrupted PDFs instead of aborting the whole build
        return ""


def extract_pdf_text_with_pdfplumber(file_path: str) -> str | None:
    """Extract text from PDF using pdfplumber for better quality."""
    try:
        if os.path.getsize(file_path) == 0:
            # Empty file: nothing to extract, skip instead of aborting the build.
            return ""

        import pdfplumber

        text = ""
        with pdfplumber.open(file_path) as pdf:
            for page in pdf.pages:
                text += page.extract_text() or ""
        return text
    except ImportError:
        # Fallback to default reader
        return None
    except Exception:
        # Skip corrupted PDFs instead of aborting the whole build
        return ""


class LeannCLI:
    def __init__(self):
        # Always use project-local .leann directory (like .git)
        self.indexes_dir = Path.cwd() / ".leann" / "indexes"
        self.indexes_dir.mkdir(parents=True, exist_ok=True)

        # Default parser for documents
        self.node_parser = SentenceSplitter(
            chunk_size=256, chunk_overlap=128, separator=" ", paragraph_separator="\n\n"
        )

        # Code-optimized parser
        self.code_parser = SentenceSplitter(
            chunk_size=512,  # Larger chunks for code context
            chunk_overlap=50,  # Less overlap to preserve function boundaries
            separator="\n",  # Split by lines for code
            paragraph_separator="\n\n",  # Preserve logical code blocks
        )

    def get_index_path(self, index_name: str) -> str:
        index_dir = self.indexes_dir / index_name
        return str(index_dir / "documents.leann")

    def index_exists(self, index_name: str) -> bool:
        index_dir = self.indexes_dir / index_name
        meta_file = index_dir / "documents.leann.meta.json"
        return meta_file.exists()

    def create_parser(self) -> argparse.ArgumentParser:
        parser = argparse.ArgumentParser(
            prog="leann",
            description="The smallest vector index in the world. RAG Everything with LEANN!",
            formatter_class=argparse.RawDescriptionHelpFormatter,
            epilog="""
Examples:
  leann build my-docs --docs ./documents                                  # Build index from directory
  leann build my-code --docs ./src ./tests ./config             
```

### Core Architecture Module: `packages/leann-core/src/leann/embedding_compute.py`
```
"""
Unified embedding computation module
Consolidates all embedding computation logic using SentenceTransformer
Preserves all optimization parameters to ensure performance
"""

import json
import logging
import os
import subprocess
import time
from typing import Any, Optional, Protocol, cast

import numpy as np

from .settings import resolve_ollama_host, resolve_openai_api_key, resolve_openai_base_url

# torch and tiktoken are imported lazily inside the functions that use them, so
# `import leann` (e.g. for MCP search over an existing index, BM25-only flows,
# or non-embedding utilities) doesn't pull torch's ~1 GB of state into memory.

# Set up logger with proper level
logger = logging.getLogger(__name__)
LOG_LEVEL = os.getenv("LEANN_LOG_LEVEL", "WARNING").upper()
log_level = getattr(logging, LOG_LEVEL, logging.WARNING)
logger.setLevel(log_level)


class _SentenceTransformerLike(Protocol):
    def eval(self) -> Any: ...
    def parameters(self) -> Any: ...
    def encode(self, *args: Any, **kwargs: Any) -> Any: ...
    def half(self) -> Any: ...


# Token limit registry for embedding models
# Used as fallback when dynamic discovery fails (e.g., LM Studio, OpenAI)
# Ollama models use dynamic discovery via /api/show
EMBEDDING_MODEL_LIMITS = {
    # Nomic models (common across servers)
    "nomic-embed-text": 2048,  # Corrected from 512 - verified via /api/show
    "nomic-embed-text-v1.5": 2048,
    "nomic-embed-text-v2": 512,
    # Other embedding models
    "mxbai-embed-large": 512,
    "all-minilm": 512,
    "bge-m3": 8192,
    "snowflake-arctic-embed": 512,
    # OpenAI models
    "text-embedding-3-small": 8192,
    "text-embedding-3-large": 8192,
    "text-embedding-ada-002": 8192,
}

# Runtime cache for dynamically discovered token limits
# Key: (model_name, base_url), Value: token_limit
# Prevents repeated SDK/API calls for the same model
_token_limit_cache: dict[tuple[str, str], int] = {}


def get_model_token_limit(
    model_name: str,
    base_url: Optional[str] = None,
    default: int = 2048,
    provider: Optional[str] = None,
) -> int:
    """
    Get token limit for a given embedding model.
    Uses hybrid approach: dynamic discovery for Ollama, registry fallback for others.
    Caches discovered limits to prevent repeated API/SDK calls.

    Args:
        model_name: Name of the embedding model
        base_url: Base URL of the embedding server (for dynamic discovery)
        default: Default token limit if model not found
        provider: Optional embedding provider/mode (e.g. "ollama") to bypass URL heuristics

    Returns:
        Token limit for the model in tokens
    """
    # Check cache first to avoid repeated SDK/API calls
    cache_key = (model_name, base_url or "")
    if cache_key in _token_limit_cache:
        cached_limit = _token_limit_cache[cache_key]
        logger.debug(f"Using cached token limit for {model_name}: {cached_limit}")
        return cached_limit

    # Try Ollama dynamic discovery if base_url provided
    if base_url:
        # Detect Ollama servers by explicit provider, default port, or "ollama" in URL
        is_ollama = (provider or "").lower() == "ollama"
        if is_ollama or "11434" in base_url or "ollama" in base_url.lower():
            limit = _query_ollama_context_limit(model_name, base_url)
            if limit:
                _token_limit_cache[cache_key] = limit
                return limit

        # Try LM Studio SDK discovery
        if "1234" in base_url or "lmstudio" in base_url.lower() or "lm.studio" in base_url.lower():
            # Convert HTTP to WebSocket URL
            ws_url = base_url.rstrip("/").replace("https://", "wss://").replace("http://", "ws://")
            # Remove /v1 suffix if present
            if ws_url.endswith("/v1"):
                ws_url = ws_url[:-3]

            limit = _query_lmstudio_context_limit(model_name, ws_url)
            if limit:
                _token_limit_cache[cache_key] = limit
                return limit

    # Fallback to known model registry with version handling (from PR #154)
    # Handle versioned model names (e.g., "nomic-embed-text:latest" -> "nomic-embed-text")
    base_model_name = model_name.split(":")[0]

    # Check exact match first
    if model_name in EMBEDDING_MODEL_LIMITS:
        limit = EMBEDDING_MODEL_LIMITS[model_name]
        _token_limit_cache[cache_key] = limit
        return limit

    # Check base name match
    if base_model_name in EMBEDDING_MODEL_LIMITS:
        limit = EMBEDDING_MODEL_LIMITS[base_model_name]
        _token_limit_cache[cache_key] = limit
        return limit

    # Local Hugging Face models (sentence-transformers) publish their sequence limit
    if not base_url and "/" in model_name:
        limit = _query_huggingface_seq_limit(model_name)
        if limit:
            _token_limit_cache[cache_key] = limit
            return limit

    # Check partial matches for common patterns
    for known_model, registry_limit in EMBEDDING_MODEL_LIMITS.items():
        if known_model in base_model_name or base_model_name in known_model:
            _token_limit_cache[cache_key] = registry_limit
            return registry_limit

    # Default fallback
    logger.warning(f"Unknown model '{model_name}', using default {default} token limit")
    _token_limit_cache[cache_key] = default
    return default


def truncate_to_token_limit(texts: list[str], token_limit: int) -> list[str]:
    """
    Truncate texts to fit within token limit using tiktoken.

    Args:
        texts: List of text strings to truncate
        token_limit: Maximum number of tokens allowed

    Returns:
        List of truncated texts (same length as input)
    """
    if not texts:
        return []

    import tiktoken

    # Use tiktoken with cl100k_base encoding
    enc = tiktoken.get_encoding("cl100k_base")

    truncated_texts = []
    truncation_count = 0
    total_tokens_removed = 0
    max_original_length = 0

    for i, text in enumerate(texts):
        # Encode literal special-token spellings (e.g. "<|endoftext|>") as
        # ordinary text: tiktoken defaults to disallowed_special="all", which
        # raises ValueError on such spellings and would abort the whole
        # embedding batch. The chunking side already passes
        # disallowed_special=() (see chunking_utils.py).
        tokens = enc.encode(text, disallowed_special=())
        original_length = len(tokens)

        if original_length <= token_limit:
            # Text is within limit, keep as is
            truncated_texts.append(text)
        else:
            # Truncate to token_limit
            truncated_tokens = tokens[:token_limit]
            truncated_text = enc.decode(truncated_tokens)
            truncated_texts.append(truncated_text)

            # Track truncation statistics
            truncation_count += 1
            tokens_removed = original_length - token_limit
            total_tokens_removed += tokens_removed
            max_original_length = max(max_original_length, original_length)

            # Log individual truncation at WARNING level (first few only)
            if truncation_count <= 3:
                logger.warning(
                    f"Text {i + 1} truncated: {original_length} → {token_limit} tokens "
                    f"({tokens_removed} tokens removed)"
                )
            elif truncation_count == 4:
                logger.warning("Further truncation warnings suppressed...")

    # Log summary at INFO level
    if truncation_count > 0:
        logger.warning(
            f"Truncation summary: {truncation_count}/{len(texts)} texts truncated "
            f"(removed {total_tokens_removed} tokens total, longest was {max_original_length} tokens)"
        )
    else:
        logger.debug(
            f"No truncation needed - all {len(texts)} texts within {token_limit} token limit"
        )

    return truncated_texts


def _query_huggingface_seq_limit(model_name: str) -> Optional[int]:
    """
    Read ``max_seq_length`` from a Hugging Face sentence-transformers repo.

    Args:
        model_name: Hugging Face repo id, e.g. ``sentence-transformers/all-MiniLM-L6-v2``

    Returns:
        Sequence limit in tokens if published, None otherwise
    """
    try:
        from huggingface_hub import hf_hub_download

        config_path = hf_hub_download(model_name, "sentence_bert_config.json")
        with open(config_path, encoding="utf-8") as f:
            limit = json.load(f).get("max_seq_length")
        if isinstance(limit, int) and limit > 0:
            logger.info(f"Detected {model_name} sequence limit: {limit} tokens")
            return limit
    except Exception as e:
        logger.debug(f"Failed to read Hugging Face sequence limit: {e}")

    return None


def _query_ollama_context_limit(model_name: str, base_url: str) -> Optional[int]:
    """
    Query Ollama /api/show for model context limit.

    Args:
        model_name: Name of the Ollama model
        base_url: Base URL of the Ollama server

    Returns:
        Context limit in tokens if found, None otherwise
    """
    try:
        import requests

        ollama_base = base_url.rstrip("/")
        if ollama_base.endswith("/v1"):
            ollama_base = ollama_base[:-3]

        response = requests.post(
            f"{ollama_base}/api/show",
            json={"name": model_name},
            timeout=5,
        )
        if response.status_code == 200:
            data = response.json()
            if "model_info" in data:
                # Look for *.context_length in model_info
                for key, value in data["model_info"].items():
                    if "context_length" in key and isinstance(value, int):
                        logger.info(f"Detected {model_name} context limit: {value} tokens")
                        return value
    except Exception as e:
        logger.debug(f"Failed to query Ollama context limit: {e}")

    return None


def _query_lmstudio_context_limit(model_name: str, base
```

### Core Architecture Module: `packages/leann-core/src/leann/embedding_server_endpoint.py`
```
"""Shared bind-endpoint handling for LEANN's local ZMQ embedding servers."""

from __future__ import annotations

import os
from collections.abc import Mapping
from typing import Protocol

DEFAULT_EMBEDDING_SERVER_HOST = "127.0.0.1"
EMBEDDING_SERVER_HOST_ENV = "LEANN_EMBEDDING_SERVER_HOST"


class BindableSocket(Protocol):
    def bind(self, endpoint: str) -> None: ...


def zmq_bind_endpoint(port: int, environ: Mapping[str, str] | None = None) -> str:
    """Return a ZMQ endpoint that stays on loopback unless explicitly overridden."""
    env = os.environ if environ is None else environ
    host = env.get(EMBEDDING_SERVER_HOST_ENV, DEFAULT_EMBEDDING_SERVER_HOST).strip()
    host = host or DEFAULT_EMBEDDING_SERVER_HOST
    if ":" in host and not host.startswith("["):
        host = f"[{host}]"
    return f"tcp://{host}:{port}"


def bind_zmq_embedding_socket(
    socket: BindableSocket,
    port: int,
    environ: Mapping[str, str] | None = None,
) -> str:
    """Bind an embedding-server socket and return the endpoint for logging/tests."""
    endpoint = zmq_bind_endpoint(port, environ)
    socket.bind(endpoint)
    return endpoint

```

### Core Architecture Module: `packages/leann-core/src/leann/embedding_server_manager.py`
```
import atexit
import contextlib
import hashlib
import json
import logging
import os
import socket
import subprocess
import sys
import threading
import time
from pathlib import Path
from typing import Any, Optional

import psutil

from .settings import encode_provider_options

# Lightweight, self-contained server manager with no cross-process inspection

# Set up logging based on environment variable
LOG_LEVEL = os.getenv("LEANN_LOG_LEVEL", "WARNING").upper()
logging.basicConfig(
    level=getattr(logging, LOG_LEVEL, logging.INFO),
    format="%(levelname)s - %(name)s - %(message)s",
)
logger = logging.getLogger(__name__)
_LOCK_STALE_SECONDS = 600
_FLOCK_TIMEOUT_SECONDS = 300
_REGISTRY_LOCKS_GUARD = threading.Lock()
_REGISTRY_LOCKS: dict[str, threading.Lock] = {}


def _flock_acquire(lock_file) -> None:
    """Acquire an exclusive file lock for cross-process synchronisation.

    Uses ``fcntl.flock`` on POSIX and ``msvcrt.locking`` on Windows.  Both are
    auto-released when the file descriptor is closed or the owning process
    exits, so a holder crash does not permanently block other waiters.
    """
    try:
        import fcntl

        fcntl.flock(lock_file.fileno(), fcntl.LOCK_EX)
        return
    except ImportError:
        pass
    except OSError:
        return

    if sys.platform != "win32":
        return
    import msvcrt

    # msvcrt.locking operates on byte ranges; ensure the file has content.
    lock_file.seek(0, 2)
    if lock_file.tell() == 0:
        lock_file.write("\n")
        lock_file.flush()
    lock_file.seek(0)

    deadline = time.monotonic() + _FLOCK_TIMEOUT_SECONDS
    while time.monotonic() < deadline:
        try:
            msvcrt.locking(lock_file.fileno(), msvcrt.LK_NBLCK, 1)
            return
        except OSError:
            time.sleep(0.5)
    logger.warning(
        "Cross-process file lock timed out after %ds; proceeding without lock",
        _FLOCK_TIMEOUT_SECONDS,
    )


def _flock_release(lock_file) -> None:
    """Release the file lock acquired by :func:`_flock_acquire`."""
    try:
        import fcntl

        fcntl.flock(lock_file.fileno(), fcntl.LOCK_UN)
        return
    except ImportError:
        pass
    except OSError:
        return

    if sys.platform != "win32":
        return
    try:
        import msvcrt

        lock_file.seek(0)
        msvcrt.locking(lock_file.fileno(), msvcrt.LK_UNLCK, 1)
    except (ImportError, OSError):
        pass


def _is_colab_environment() -> bool:
    """Check if we're running in Google Colab environment."""
    return "COLAB_GPU" in os.environ or "COLAB_TPU" in os.environ


def _get_available_port(start_port: int = 5557) -> int:
    """Get an available port starting from start_port."""
    port = start_port
    while port < start_port + 100:  # Try up to 100 ports
        try:
            with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as s:
                s.bind(("localhost", port))
                return port
        except OSError:
            port += 1
    raise RuntimeError(f"No available ports found in range {start_port}-{start_port + 100}")


def _check_port(port: int) -> bool:
    """Check if a port is in use"""
    with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as s:
        return s.connect_ex(("localhost", port)) == 0


def _pid_is_alive(pid: int) -> bool:
    """Best-effort liveness check for a process id."""
    # Not os.kill(pid, 0): on Windows signal 0 is CTRL_C_EVENT, not an existence check.
    return pid > 0 and psutil.pid_exists(pid)


# Note: All cross-process scanning helpers removed for simplicity


def _safe_resolve(path: Path) -> str:
    """Resolve paths safely even if the target does not yet exist."""
    try:
        return str(path.resolve(strict=False))
    except Exception:
        return str(path)


def _safe_stat_signature(path: Path) -> dict:
    """Return a lightweight signature describing the current state of a path."""
    signature: dict[str, object] = {"path": _safe_resolve(path)}
    try:
        stat = path.stat()
    except FileNotFoundError:
        signature["missing"] = True
    except Exception as exc:  # pragma: no cover - unexpected filesystem errors
        signature["error"] = str(exc)
    else:
        signature["mtime_ns"] = stat.st_mtime_ns
        signature["size"] = stat.st_size
    return signature


def _build_passages_signature(passages_file: Optional[str]) -> Optional[dict]:
    """Collect modification signatures for metadata and referenced passage files."""
    if not passages_file:
        return None

    meta_path = Path(passages_file)
    signature: dict[str, object] = {"meta": _safe_stat_signature(meta_path)}

    try:
        with meta_path.open(encoding="utf-8") as fh:
            meta = json.load(fh)
    except FileNotFoundError:
        signature["meta_missing"] = True
        signature["sources"] = []
        return signature
    except json.JSONDecodeError as exc:
        signature["meta_error"] = f"json_error:{exc}"
        signature["sources"] = []
        return signature
    except Exception as exc:  # pragma: no cover - unexpected errors
        signature["meta_error"] = str(exc)
        signature["sources"] = []
        return signature

    base_dir = meta_path.parent
    seen_paths: set[str] = set()
    source_signatures: list[dict[str, object]] = []

    for source in meta.get("passage_sources", []):
        for key, kind in (
            ("path", "passages"),
            ("path_relative", "passages"),
            ("index_path", "index"),
            ("index_path_relative", "index"),
        ):
            raw_path = source.get(key)
            if not raw_path:
                continue
            candidate = Path(raw_path)
            if not candidate.is_absolute():
                candidate = base_dir / candidate
            resolved = _safe_resolve(candidate)
            if resolved in seen_paths:
                continue
            seen_paths.add(resolved)
            sig = _safe_stat_signature(candidate)
            sig["kind"] = kind
            source_signatures.append(sig)

    signature["sources"] = source_signatures
    return signature


# Note: All cross-process scanning helpers removed for simplicity


class EmbeddingServerManager:
    """
    A simplified manager for embedding server processes that avoids complex update mechanisms.
    """

    def __init__(self, backend_module_name: str):
        """
        Initializes the manager for a specific backend.

        Args:
            backend_module_name (str): The full module name of the backend's server script.
                                       e.g., "leann_backend_diskann.embedding_server"
        """
        self.backend_module_name = backend_module_name
        self.server_process: Optional[subprocess.Popen] = None
        self.server_port: Optional[int] = None
        # Track last-started config for in-process reuse only
        self._server_config: Optional[dict] = None
        self._daemon_mode = False
        self._registry_path: Optional[Path] = None
        self._daemon_log_path: Optional[Path] = None
        self._atexit_registered = False
        # Also register a weakref finalizer to ensure cleanup when manager is GC'ed
        try:
            import weakref

            self._finalizer = weakref.finalize(self, self._finalize_process)
        except Exception:
            self._finalizer = None

    def start_server(
        self,
        port: int,
        model_name: str,
        embedding_mode: str = "sentence-transformers",
        **kwargs,
    ) -> tuple[bool, int]:
        """Start the embedding server."""
        # passages_file may be present in kwargs for server CLI, but we don't need it here
        provider_options = kwargs.pop("provider_options", None)
        passages_file = kwargs.get("passages_file", "")
        distance_metric = kwargs.get("distance_metric", "")
        use_daemon = bool(kwargs.get("use_daemon", True))
        daemon_ttl_seconds = int(kwargs.get("daemon_ttl_seconds", 900))

        config_signature = self._build_config_signature(
            model_name=model_name,
            embedding_mode=embedding_mode,
            provider_options=provider_options,
            passages_file=passages_file,
            distance_metric=distance_metric,
        )

        # If this manager already has a live server, just reuse it
        if (
            self.server_process
            and self.server_process.poll() is None
            and self.server_port
            and self._server_config == config_signature
        ):
            logger.info("Reusing in-process server")
            return True, self.server_port

        # Configuration changed, stop existing ephemeral server before starting a new one
        if self.server_process and self.server_process.poll() is None and not self._daemon_mode:
            logger.info("Existing server configuration differs; restarting embedding server")
            self.stop_server()

        # Reuse an already-running daemon from registry if possible.
        if use_daemon and not _is_colab_environment():
            with self._registry_lock(config_signature):
                adopted = self._adopt_registered_server(config_signature)
                if adopted is not None:
                    self.server_process = None
                    self.server_port = adopted
                    self._server_config = config_signature
                    self._daemon_mode = True
                    return True, adopted

        # For Colab environment, use a different strategy
        if _is_colab_environment():
            logger.info("Detected Colab environment, using alternative startup strategy")
            return self._start_server_colab(
                port,
                model_name,
                embedding_mode,
                config_signature=config_signature,
                provider_options=provider_options,
                **kwargs,
            )

        # Always pick a
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #479** (2026-11-24): **Metadata filters return fewer than top_k results (often none) when the top hits don't match**
  *Symptoms*: ### What happened?  When I search with `--metadata-filters`, the filter is only applied to the top_k hits that come back from the backend. If the best-ranked passages don't match the filter, I get fewer than top_k results, and often an empty list, even though plenty of passages in the index do match.  `docs/metadata_filtering.md` describes this as post-search filtering, but it doesn't mention that the candidate pool isn't widened, so a selective filter can silently return nothing. I have a fix ready and will open a PR.  ### How to reproduce  1. Build an index from a few markdown files, e.g. some of the repo's own docs:    `leann build play --docs <folder with 5 files from docs/>` 2. Search with a filter on one of the files:    `leann search play "metadata" --metadata-filters '{"file_name":{"==":"faq.md"}}' --top-k 3 --json` 3. The output is `[]`, even though faq.md has 18 chunks in the index.  The Python API behaves the same way. On a 5-passage index where only one passage has chapter 8:  ```python searcher.search("...", top_k=1, metadata_filters={"chapter": {">": 7}}) # returns [] ```  ### Error message  ```shell No error, the result is just empty (CLI prints "Search results for 'metadata' (top 0):"). ```  ### LEANN Version  0.3.9 (main at dd64641)  ### Operating System  macOS

- **Issue #424** (2026-09-26): **build_index_from_arrays loses passages when custom IDs follow add_text**
  *Symptoms*: ### What happened?  `build_index_from_arrays()` accepts document IDs with precomputed embeddings. When the same builder has already received real passages through `add_text()`, the build completes but searches cannot return those passages if the supplied IDs differ from the IDs generated by `add_text()`. This affects a common use of the array API: keeping stable IDs from another data source while reusing embeddings computed elsewhere.  The passage JSONL and offset map are written from each chunk's generated ID (`0`, `1`, ...). The vector backend and ID map are built from the explicit `ids` argument (`doc-a`, `doc-b`, ...). Search receives the vector IDs, cannot find matching passages, and skips those hits. Existing array-build examples use `range(n)`, so both sets of IDs happen to match.  Expected: each supplied ID identifies both its embedding and its passage. Actual: the index builds, but the corresponding text is absent from search results. #422 aligns the stored IDs and adds a regression test for this path.  ### How to reproduce  Using a consistent embedding model, add text first and then build from vectors with non-sequential IDs:  ```python from leann.api import LeannBuilder, LeannSearcher, compute_embeddings  texts = ["Alpha document", "Beta document"] model = "facebook/contriever" embeddings = compute_embeddings(     texts, model_name=model, mode="sentence-transformers",     use_server=False, is_build=True, ) builder = LeannBuilder(     backend_name="hnsw", embedding_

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

### Incident Patch 1: `2089a667` (2026-12-09)
**Commit Message**: fix: peer-review blockers — hybrid fusion score direction, IVF backend resolution (#538)

* fix: peer-review blockers — hybrid fusion score direction, IVF backend resolution

Follow-up to the 2026-12 multi-pass review (docs/dev/REVIEW-*-2026-12.md),
ported onto current main after upstream landed overlapping fixes (IVF
nlist clamp, id_map ordering, HNSW append IDs, BM25 update sync).

- Hybrid fusion: negate vector scores only when the backend returns
  lower-is-better distances (_vector_scores_are_distances). faiss
  hnsw/ivf and DiskANN return raw +inner_product for mips/cosine
  (higher=better), so the unconditional similarity assumption inverted
  ranking for "l2" metrics and flashlib* (always kneighbors L2).
- Fts5BM25Index: sqlite connection uses check_same_thread=False —
  concurrent LeannSearcher.search calls shared one connection and
  crashed with ProgrammingError.
- leann build incremental path resolves backend_name from the existing
  index's meta.json (mirroring _existing_index_id_scheme), so IVF and
  other non-default backends no longer fail update_index on every rerun
  when --backend-name is omitted.
- build_index rejects duplicate passage IDs up front (content-hash

**File**: `packages/leann-core/src/leann/api.py` (modified, +90/-33)
```diff
@@ -8,6 +8,7 @@
 import os
 import pickle
 import re
+import threading
 import time
 import warnings
 from abc import ABC, abstractmethod
@@ -107,6 +108,18 @@ def _fts5_cjk_query(query: str) -> str:
     return " OR ".join(terms)
 
 
+def _vector_scores_are_distances(backend_name: str, distance_metric: str | None) -> bool:
+    """Whether a backend's returned 'distances' are lower-is-better.
+
+    faiss (HNSW/IVF) and DiskANN return raw inner product for the
+    inner-product metrics ("mips"/"cosine") — higher is better — but L2
+    distance for "l2". flashlib* backends always return kneighbors L2
+    distance regardless of the configured metric.
+    """
+    metric = (distance_metric or "mips").lower()
+    return metric == "l2" or backend_name.startswith("flashlib")
+
+
 def get_registered_backends() -> list[str]:
     """Get list of registered backend names."""
     return list(BACKEND_REGISTRY.keys())
@@ -392,12 +405,18 @@ def __init__(self, db_path: str, cjk_ngrams: Optional[bool] = None):
         self._db_path = db_path
         self._conn: Optional[Any] = None
         self._cjk_ngrams = cjk_ngrams
+        # One shared connection is not safe for concurrent cursors on every
+        # sqlite3 build; serialize access so search() stays thread-safe.
+        self._lock = threading.Lock()
 
     def _connect(self):
         import sqlite3
 
         if self._conn is None:
-            self._conn = sqlite3.connect(self._db_path)
+            # search() is read-only; the connection is shared across threads
+            # (concurrent LeannSearcher.search calls), so it must not be
+            # bound to the creating thread.
+            self._conn = sqlite3.connect(self._db_path, check_same_thread=False)
             if self._cjk_ngrams is None:
                 self._cjk_ngrams = bool(self._conn.execute("PRAGMA user_version").fetchone()[0])
         return self._conn
@@ -432,48 +451,53 @@ def fit(self, documents: list[dict[str, Any]]) -> None:
 
     def update(self, remove_ids: list[str], documents: list[dict[str, Any]]) -> None:
         """Delete passages by ID and insert new ones, tokenized the way fit() chose."""
-        conn = self._connect()
-        conn.executemany("DELETE FROM bm25_passages WHERE id = ?", ((pid,) for pid in remove_ids))
-        conn.executemany(
-            "INSERT INTO bm25_passages(id, text) VALUES (?, ?)",
-            (
+        with self._lock:
+            conn = self._connect()
+            conn.executemany(
+                "DELETE FROM bm25_passages WHERE id = ?", ((pid,) for pid in remove_ids)
+            )
+            conn.executemany(
+                "INSERT INTO bm25_passages(id, text) VALUES (?, ?)",
                 (
-                    d["id"],
-                    _CJK_RUN.sub(_fts5_cjk_ngrams, d.get("text", ""))
-                    if self._cjk_ngrams
-                    else d.get("text", ""),
-                )
-                for d in documents
-            ),
-        )
-        conn.commit()
+                    (
+                        d["id"],
+                        _CJK_RUN.sub(_fts5_cjk_ngrams, d.get("text", ""))
+                        if self._cjk_ngrams
+                        else d.get("text", ""),
+                    )
+                    for d in documents
+                ),
+            )
+            conn.commit()
 
     def search(self, query: str, top_k: int = 5) -> list["SearchResult"]:
         # Expand CJK terms to the same n-grams used at index time. Older
         # databases retain their legacy query behaviour via PRAGMA user_version.
-        conn = self._connect()
-        if self._cjk_ngrams:
-            fts5_query = _fts5_cjk_query(query)
-        else:
-            terms = re.sub(r"[^\w\s]", "", query).lower().split()
-            fts5_query = " OR ".join(terms)
-        if not fts5_query:
-            return []
-        rows = conn.execute(
-            "SELECT id, -bm25(bm25_passages) AS score "
-            "FROM bm25_passages WHERE bm25_passages MATCH ? "
-            "ORDER BY score DESC LIMIT ?",
-            (fts5_query, top_k),
-        ).fetchall()
+        with self._lock:
+            conn = self._connect()
+            if self._cjk_ngrams:
+                fts5_query = _fts5_cjk_query(query)
+            else:
+                terms = re.sub(r"[^\w\s]", "", query).lower().split()
+                fts5_query = " OR ".join(terms)
+            if not fts5_query:
+                return []
+            rows = conn.execute(
+                "SELECT id, -bm25(bm25_passages) AS score "
+                "FROM bm25_passages WHERE bm25_passages MATCH ? "
+                "ORDER BY score DESC LIMIT ?",
+                (fts5_query, top_k),
+            ).fetchall()
         return [
             SearchResult(id=doc_id, score=float(score), text="", metadata={})
             for doc_id, score in rows
         ]
 
     def close(self) -> None:
-        if self._conn is not None:
-            self._conn.clos
```

**File**: `packages/leann-core/src/leann/cli.py` (modified, +26/-1)
```diff
@@ -2261,6 +2261,22 @@ def _existing_index_id_scheme(self, index_path: str) -> Optional[str]:
         except Exception:
             return None
 
+    def _existing_index_backend_name(self, index_path: str) -> Optional[str]:
+        """Return the backend_name recorded in an existing index's meta.json.
+
+        Returns None when the index doesn't exist yet. Incremental updates
+        must rebuild with the SAME backend — the parser default (hnsw) would
+        otherwise mismatch an IVF/DiskANN index and update_index rejects it.
+        """
+        meta_path = Path(index_path).with_suffix(".leann.meta.json")
+        if not meta_path.exists():
+            return None
+        try:
+            with open(meta_path, encoding="utf-8") as f:
+                return json.load(f).get("backend_name")
+        except Exception:
+            return None
+
     @staticmethod
     def _backend_build_options(args) -> dict[str, Any]:
         """--graph-degree/--complexity/--num-threads when given; otherwise each backend keeps
@@ -2281,8 +2297,17 @@ def _make_incremental_builder(self, args) -> "LeannBuilder":
                 f"Note: --id-scheme={args.id_scheme} ignored — index '{args.index_name}' "
                 f"was built with passage_id_scheme={existing_scheme!r}, keeping that."
             )
+        # Same rule for the backend: an IVF/DiskANN index updated with the
+        # parser-default hnsw builder fails inside update_index every rerun.
+        existing_backend = self._existing_index_backend_name(self.get_index_path(args.index_name))
+        backend_name = existing_backend or args.backend_name
+        if existing_backend and args.backend_name != existing_backend:
+            print(
+                f"Note: --backend-name={args.backend_name} ignored — index '{args.index_name}' "
+                f"was built with backend_name={existing_backend!r}, keeping that."
+            )
         return LeannBuilder(
-            backend_name=args.backend_name,
+            backend_name=backend_name,
             embedding_model=args.embedding_model,
             embedding_mode=args.embedding_mode,
             embedding_options=self._build_embedding_options(args) or None,
```

**File**: `tests/test_fts5_bm25.py` (modified, +29/-0)
```diff
@@ -73,3 +73,32 @@ def test_fts5_bm25_splits_mixed_script_query_terms(tmp_path, query):
         assert [result.id for result in reopened.search(query)] == ["database"]
     finally:
         reopened.close()
+
+
+def test_fts5_bm25_search_is_safe_across_threads(tmp_path):
+    """Concurrent search() calls share one sqlite connection; it must be
+    created with check_same_thread=False or multi-threaded servers crash
+    with ProgrammingError on the second thread."""
+    import threading
+
+    db_path = tmp_path / "threads.sqlite"
+    index = Fts5BM25Index(str(db_path))
+    index.fit([{"id": "doc", "text": "concurrent retrieval test"}])
+
+    errors = []
+
+    def worker():
+        try:
+            for _ in range(20):
+                index.search("concurrent")
+        except Exception as exc:
+            errors.append(exc)
+
+    threads = [threading.Thread(target=worker) for _ in range(4)]
+    for t in threads:
+        t.start()
+    for t in threads:
+        t.join()
+    index.close()
+
+    assert not errors, f"cross-thread search raised: {errors[:1]}"
```

**File**: `tests/test_hybrid_search.py` (modified, +30/-0)
```diff
@@ -164,3 +164,33 @@ def test_hybrid_search_with_metadata_filters(self, sample_index):
         # All results should satisfy the metadata filter
         for r in results:
             assert r.metadata.get("doc_num", 999) < 8
+
+
+class TestVectorScoreDirection:
+    """Hybrid fusion assumes higher-is-better vector scores; the helper must
+    flag backends whose 'distances' are lower-is-better so they get negated."""
+
+    def test_inner_product_metrics_are_similarities(self):
+        from leann.api import _vector_scores_are_distances
+
+        # faiss METRIC_INNER_PRODUCT (hnsw/ivf) and DiskANN INNER_PRODUCT
+        # return raw inner product — higher is better.
+        assert _vector_scores_are_distances("hnsw", "mips") is False
+        assert _vector_scores_are_distances("hnsw", "cosine") is False
+        assert _vector_scores_are_distances("ivf", "mips") is False
+        assert _vector_scores_are_distances("diskann", "cosine") is False
+
+    def test_l2_and_flashlib_are_distances(self):
+        from leann.api import _vector_scores_are_distances
+
+        assert _vector_scores_are_distances("hnsw", "l2") is True
+        assert _vector_scores_are_distances("ivf", "l2") is True
+        assert _vector_scores_are_distances("diskann", "l2") is True
+        # flashlib* kneighbors always returns L2 distance, any metric.
+        assert _vector_scores_are_distances("flashlib", "mips") is True
+        assert _vector_scores_are_distances("flashlib-ivf", "cosine") is True
+
+    def test_missing_metric_defaults_to_mips(self):
+        from leann.api import _vector_scores_are_distances
+
+        assert _vector_scores_are_distances("hnsw", None) is False
```

**File**: `tests/test_passage_id_scheme.py` (modified, +69/-0)
```diff
@@ -115,3 +115,72 @@ def test_migrate_ids_rewrites_passages_offsets_idmap_meta_and_bm25(tmp_path, mon
     finally:
         migrated_bm25.close()
     assert [result.id for result in bm25_results] == [expected_ids[0]]
+
+
+def test_existing_index_backend_name_reads_meta(tmp_path):
+    cli = LeannCLI()
+    index_path = tmp_path / "idx.leann"
+    assert cli._existing_index_backend_name(str(index_path)) is None
+
+    meta_path = tmp_path / "idx.leann.meta.json"
+    meta_path.write_text(json.dumps({"backend_name": "ivf"}), encoding="utf-8")
+    assert cli._existing_index_backend_name(str(index_path)) == "ivf"
+
+
+def test_incremental_builder_uses_existing_index_backend(tmp_path):
+    """Regression: `leann build` rerun without --backend-name must update an
+    IVF index as IVF, not fail on the parser-default hnsw mismatch."""
+    cli = LeannCLI()
+    cli.indexes_dir = tmp_path / ".leann" / "indexes"
+    index_dir = cli.indexes_dir / "sample"
+    index_dir.mkdir(parents=True)
+    (index_dir / "documents.leann.meta.json").write_text(
+        json.dumps({"backend_name": "ivf"}), encoding="utf-8"
+    )
+
+    args = SimpleNamespace(
+        index_name="sample",
+        backend_name="hnsw",  # parser default — must be overridden by meta
+        id_scheme=None,
+        embedding_model="dummy",
+        embedding_mode="sentence-transformers",
+        embedding_host=None,
+        embedding_api_base=None,
+        embedding_api_key=None,
+        query_prompt_template=None,
+        embedding_prompt_template=None,
+        embedding_batch_size=None,
+        graph_degree=None,
+        complexity=None,
+        num_threads=None,
+        compact=False,
+        recompute=True,
+    )
+    builder = cli._make_incremental_builder(args)
+    assert builder.backend_name == "ivf"
+
+
+def test_build_index_rejects_duplicate_content_hash_ids(tmp_path):
+    """Two chunks with identical text under content-hash produce the same ID;
+    building must fail loudly instead of silently dropping a passage."""
+    from unittest.mock import patch
+
+    import leann.api as api
+    import numpy as np
+    import pytest
+    from leann.api import LeannBuilder
+
+    def _embed(texts, *a, **k):
+        return np.stack(
+            [
+                np.random.default_rng(abs(hash(t)) % (2**32)).standard_normal(8).astype(np.float32)
+                for t in texts
+            ]
+        )
+
+    builder = LeannBuilder(backend_name="hnsw", dimensions=8, passage_id_scheme="content-hash")
+    builder.add_text("identical text")
+    builder.add_text("identical text")
+    with patch.object(api, "compute_embeddings", side_effect=_embed):
+        with pytest.raises(ValueError, match="Duplicate passage ID"):
+            builder.build_index(str(tmp_path / "dup.leann"))
```

**File**: `tests/test_properties.py` (added, +444/-0)
```diff
@@ -0,0 +1,444 @@
+"""Generative property tests for the peer-review bug fixes.
+
+Each test encodes an invariant that a fixed bug violated, exercised over
+seeded pseudo-random inputs. No hypothesis dependency: deterministic
+``random.Random`` loops keep the suite fast, reproducible, and runnable
+in CI. Coverage map (bug -> property):
+
+- ``build_index`` silently dropped passages on duplicate IDs (content-hash
+  collisions / explicit-ID collisions) -> it must reject exactly those
+  cases and accept everything else.
+- IVF ``update_index`` could drop, duplicate, or mis-key passages -> after
+  every update the offset map, passages.jsonl, meta.total_passages and the
+  backend add/remove calls must agree on one consistent live ID set.
+- Hybrid fusion assumed every backend returns lower-is-better distances ->
+  ``_vector_scores_are_distances`` must return True exactly for l2 metrics
+  and flashlib* backends.
+- ``Fts5BM25Index`` shared one sqlite connection across threads without
+  ``check_same_thread=False`` -> concurrent search must never raise and
+  must stay deterministic.
+- ``leann build`` incremental path used the parser-default backend ->
+  ``_make_incremental_builder`` must follow the backend recorded in the
+  existing index's meta.json.
+
+Not covered here: real-FAISS HNSW append properties (the vendored bindings
+can abort the whole pytest process on ``index.add`` — see
+``test_update_index_auto_passage_ids.py`` for the platform skips) and the
+transactional/atomic-write machinery, which lives on the local-only
+``peer-review-2026-12-fixes`` branch pending a separate upstream PR.
+"""
+
+import hashlib
+import json
+import pickle
+import random
+import string
+from pathlib import Path
+from types import SimpleNamespace
+from unittest.mock import patch
+
+import leann.api as api
+import leann_backend_ivf
+import numpy as np
+import pytest
+from leann.api import Fts5BM25Index, LeannBuilder
+from leann.cli import LeannCLI
+
+DIM = 8
+
+
+def _rng(seed: int) -> random.Random:
+    return random.Random(seed)
+
+
+def _rand_text(rng: random.Random, alphabet: str = string.ascii_lowercase, n: int = 12) -> str:
+    return "".join(rng.choice(alphabet) for _ in range(rng.randint(1, n)))
+
+
+def _embed(texts, *args, **kwargs):
+    """Deterministic 8-dim embedding per text — same text, same vector."""
+    import hashlib
+
+    rows = []
+    for t in texts:
+        digest = hashlib.sha256(t.encode("utf-8")).digest()
+        rows.append(
+            np.random.default_rng(int.from_bytes(digest[:8], "little"))
+            .standard_normal(DIM)
+            .astype(np.float32)
+        )
+    return np.stack(rows)
+
+
+# ---------------------------------------------------------------------------
+# build_index duplicate-ID rejection
+# ---------------------------------------------------------------------------
+
+
+def _chunk_ids(builder: LeannBuilder) -> list:
+    return [c.get("id") for c in builder.chunks]
+
+
+@pytest.mark.parametrize("seed", range(12))
+def test_property_build_index_rejects_exactly_duplicate_ids(tmp_path, seed):
+    """For any chunk list, build_index raises 'Duplicate passage ID' iff two
+    chunks would share an ID; unique-ID inputs must build successfully."""
+    rng = _rng(seed)
+    scheme = rng.choice(["sequential", "content-hash"])
+    # Tiny text alphabet so content-hash collisions actually occur.
+    texts = [_rand_text(rng, alphabet="abc", n=4) for _ in range(rng.randint(2, 8))]
+    explicit_ids: list = []
+    for _ in texts:
+        # ~30% of chunks carry an explicit ID drawn from a small pool, so
+        # explicit-ID collisions occur too.
+        explicit_ids.append(rng.choice([None, None, _rand_text(rng, n=3)]))
+
+    expected_ids: list = []
+    if scheme == "content-hash":
+        expected_ids = [hashlib.sha256(t.encode()).hexdigest()[:16] for t in texts]
+    else:
+        expected_ids = [str(i) for i in range(len(texts))]
+    for i, eid in enumerate(explicit_ids):
+        if eid is not None:
+            expected_ids[i] = eid
+    has_duplicates = len(expected_ids) != len(set(expected_ids))
+
+    builder = LeannBuilder(backend_name="hnsw", dimensions=DIM, passage_id_scheme=scheme)
+    for text, eid in zip(texts, explicit_ids):
+        meta = {"id": eid} if eid is not None else None
+        builder.add_text(text, metadata=meta)
+
+    index_path = tmp_path / f"prop{seed}.leann"
+    with patch.object(api, "compute_embeddings", side_effect=_embed):
+        if has_duplicates:
+            with pytest.raises(ValueError, match="Duplicate passage ID"):
+                builder.build_index(str(index_path))
+        else:
+            builder.build_index(str(index_path))
+            # Invariant: every chunk ID landed in the offset map exactly once.
+            with open(f"{index_path}.passages.idx", "rb") as f:
+                offset_map = pickle.load(f)
+            assert set(_chunk_ids(builder)) <= set(offset_map)
+            assert len(of
```

**File**: `tests/test_update_index_auto_passage_ids.py` (modified, +24/-0)
```diff
@@ -198,3 +198,27 @@ def test_hnsw_append_after_a_skipped_empty_chunk_keeps_every_passage(tmp_path):
 
     assert _text_of(index, "2") == "c"
     assert _texts_by_label(index, 3) == ["a", "c", "d"]
+
+
+def test_explicit_and_positional_ids_in_one_batch_cannot_collide(tmp_path, monkeypatch):
+    """Regression: an explicit ID kept by a batch was invisible to the
+    positional fill, so a positional chunk could be stamped with the same ID —
+    two passages sharing one offset-map key and one backend label."""
+    index = tmp_path / "docs.leann"
+    _build(index, "abc")
+    calls = _fake_ivf_updates(monkeypatch)
+
+    # Remove "0" and "2" first, then add: explicit "0" (now free) plus a
+    # positional chunk. Before the fix the positional chunk was also stamped
+    # "0", producing duplicate passage IDs.
+    with patch.object(api, "compute_embeddings", side_effect=_embed):
+        builder = _builder()
+        builder.add_text("d", metadata={"id": "0"})
+        builder.add_text("e")
+        builder.update_index(str(index), remove_passage_ids=["0", "2"])
+
+    assert calls["add"] == [["0", "2"]]
+    assert _offset_ids(index) == ["0", "1", "2"]
+    assert _text_of(index, "0") == "d"
+    assert _text_of(index, "1") == "b"
+    assert _text_of(index, "2") == "e"
```

---

### Incident Patch 2: `7f36a35d` (2026-12-09)
**Commit Message**: fix(deps): cap gitignore-parser below 0.1.14 (#532)

Since #517, cli.py imports handle_negation and rule_from_pattern from
gitignore_parser. The package documents only parse_gitignore and
parse_gitignore_str and declares no __all__, so a release may rename or
change the other two. uv.lock pins 0.1.13, so CI would not see such a
release, while a fresh install of leann-core would pick it up and fail
when it builds an index.

The cap admits 0.1.12 and 0.1.13, the two releases checked: both define
the two functions with the same signatures, and the gitignore tests in
tests/test_watch_sync_scope.py pass with each. It sits below the next
patch release rather than below 0.2 because a patch release has changed
these functions before: 0.1.12 stopped normalizing rule_from_pattern's
base_path, so a relative base path that matched on 0.1.11 raises
ValueError on 0.1.12. A later release can be admitted after the same
check.

uv.lock records the new specifier; the locked version is unchanged.

Suggested by ASuresh0524 in the review of #517.

Co-authored-by: Xiaoyuan Wang <[REDACTED_EMAIL]>

**File**: `packages/leann-core/pyproject.toml` (modified, +3/-1)
```diff
@@ -38,7 +38,9 @@ dependencies = [
     "pymupdf>=1.23.0,<2",
     "pdfplumber>=0.10.0",
     "nbconvert>=7.0.0",  # For .ipynb file support
-    "gitignore-parser>=0.1.12",  # For proper .gitignore handling
+    # cli.py imports handle_negation and rule_from_pattern, which are not documented API;
+    # check that a new release keeps them before raising the cap.
+    "gitignore-parser>=0.1.12,<0.1.14",  # For proper .gitignore handling
     "mlx>=0.26.3; sys_platform == 'darwin' and platform_machine == 'arm64'",
     "mlx-lm>=0.26.0; sys_platform == 'darwin' and platform_machine == 'arm64'",
 ]
```

**File**: `pyproject.toml` (modified, +3/-1)
```diff
@@ -48,7 +48,9 @@ dependencies = [
     "pybind11>=3.0.0",
     "pathspec>=0.12.1",
     "nbconvert>=7.16.6",
-    "gitignore-parser>=0.1.12",
+    # cli.py imports handle_negation and rule_from_pattern, which are not documented API;
+    # check that a new release keeps them before raising the cap.
+    "gitignore-parser>=0.1.12,<0.1.14",
     # AST-aware code chunking dependencies
     "astchunk>=0.1.0",
     "tree-sitter>=0.20.0,!=0.26.0",
```

**File**: `uv.lock` (modified, +2/-2)
```diff
@@ -2085,7 +2085,7 @@ requires-dist = [
     { name = "accelerate", specifier = ">=0.20.0" },
     { name = "accelerate", marker = "extra == 'colab'", specifier = ">=0.20.0,<1.0.0" },
     { name = "fastapi", marker = "extra == 'server'", specifier = ">=0.115.0" },
-    { name = "gitignore-parser", specifier = ">=0.1.12" },
+    { name = "gitignore-parser", specifier = ">=0.1.12,<0.1.14" },
     { name = "huggingface-hub", specifier = ">=0.20.0" },
     { name = "litellm", marker = "extra == 'litellm'", specifier = ">=1.85.0,<2.0" },
     { name = "llama-index-core", specifier = ">=0.12.0" },
@@ -2214,7 +2214,7 @@ requires-dist = [
     { name = "docx2txt", marker = "extra == 'documents'", specifier = ">=0.9" },
     { name = "einops" },
     { name = "evaluate" },
-    { name = "gitignore-parser", specifier = ">=0.1.12" },
+    { name = "gitignore-parser", specifier = ">=0.1.12,<0.1.14" },
     { name = "ipykernel", specifier = "==6.29.5" },
     { name = "leann-backend-diskann", marker = "extra == 'diskann'", editable = "packages/leann-backend-diskann" },
     { name = "leann-backend-flashlib", marker = "extra == 'flashlib'", editable = "packages/leann-backend-flashlib" },
```

---

### Incident Patch 3: `9e74999e` (2026-12-09)
**Commit Message**: build: one changelog file per pull request, not one shared file (#529)

docs/CHANGELOG.md is append-only and every entry goes at the bottom, so two
pull requests that both add an entry touch the same lines and conflict even
when none of their code overlaps. Merging a batch makes the queue quadratic:
each merge re-conflicts every pull request still open. Today that left eleven
open pull requests CONFLICTING at once, none for a reason to do with their own
changes, and the ten resolved merges prepared for them went stale the moment
the first one landed.

The merge=union driver I added for this in #504 does not fix it, and this
removes it. Two measurements:

* GitHub does not apply .gitattributes merge drivers to its server-side merge,
  so a pull request still reports CONFLICTING however the merge resolves
  locally. That is the conflict that actually blocks a merge.
* Where the driver does apply, it concatenates in branch order, not date
  order. On nine of the ten branches it put a 2026-12-02 entry above an
  existing 2026-11-28 one, breaking the chronological order the file is
  documented to keep.

A pull request now adds docs/changelog.d/<YYYY-MM-DD>-<slug>.md holding the
same "#

**File**: `.gitattributes` (modified, +8/-9)
```diff
@@ -1,10 +1,9 @@
-# docs/CHANGELOG.md is append-only: every pull request adds its entry at the
-# bottom, so any two concurrent pull requests collide there even when their
-# code does not overlap. Merging a batch makes this quadratic -- each merge
-# re-conflicts every pull request still open.
+# docs/CHANGELOG.md is assembled at release time from the one-file-per-pull-request
+# fragments in docs/changelog.d/, so pull requests no longer touch it and there is
+# nothing here to resolve. See docs/changelog.d/README.md.
 #
-# `union` is a built-in git merge driver that keeps the lines from both sides
-# instead of writing conflict markers, which is the correct resolution for an
-# append-only log. Ordering within the merged region follows the two sides, so
-# check the result when entry order matters.
-docs/CHANGELOG.md merge=union
+# A `merge=union` driver on docs/CHANGELOG.md was tried first (#504) and removed:
+# GitHub does not apply .gitattributes merge drivers to its server-side merge, so
+# pull requests still showed as conflicting; and where the driver did apply it
+# concatenated in branch order rather than date order, which put newer entries
+# above older ones in nine of the ten branches it was measured on.
```

**File**: `.github/workflows/changelog.yml` (added, +32/-0)
```diff
@@ -0,0 +1,32 @@
+name: changelog
+
+on:
+  pull_request:
+    paths:
+      - "docs/CHANGELOG.md"
+      - "docs/changelog.d/**"
+      - "scripts/changelog.py"
+      - ".github/workflows/changelog.yml"
+
+jobs:
+  fragments:
+    runs-on: ubuntu-latest
+    steps:
+      - uses: actions/checkout@v4
+        with:
+          # Need the base commit to diff against, not just this one.
+          fetch-depth: 0
+
+      - uses: actions/setup-python@v5
+        with:
+          python-version: "3.12"
+
+      - name: Validate the script itself
+        run: python scripts/changelog.py --self-test
+
+      - name: Validate fragments, and reject a direct CHANGELOG.md edit
+        run: |
+          git fetch --no-tags --depth=1 origin "${{ github.base_ref }}"
+          mapfile -t changed < <(git diff --name-only "origin/${{ github.base_ref }}...HEAD")
+          printf 'changed: %s\n' "${changed[@]}"
+          python scripts/changelog.py check --changed-files "${changed[@]}"
```

**File**: `CLAUDE.md` (modified, +6/-3)
```diff
@@ -169,9 +169,12 @@ Requires Python 3.10+ (uses PEP 604 union syntax `X | Y`).
 - Welcome everyone to add more, and the craziest feature you want to put here! If people want some feature, all put there.
 
 ## Changelog (for contributors)
-- Maintain `docs/CHANGELOG.md` — append-only log of major changes (new features, breaking changes, important fixes).
-- Format: `## YYYY-MM-DD: <short summary>` followed by bullet points.
-- Update the changelog when merging significant PRs or completing notable work.
+- **Never edit `docs/CHANGELOG.md` in a pull request.** It is assembled at release time, and CI rejects a PR that edits it directly.
+- Instead add one file: `docs/changelog.d/<YYYY-MM-DD>-<short-slug>.md`.
+- Format inside that file is unchanged: `## YYYY-MM-DD: <short summary>` followed by bullet points. The date in the filename must match the date in the heading.
+- Add one for significant changes only (new features, breaking changes, important fixes) — the same bar as before.
+- Check it with `python scripts/changelog.py check`; release with `python scripts/changelog.py release`.
+- Why one file per PR: `CHANGELOG.md` is append-only, so two PRs that both add an entry touch the same lines and conflict even when their code does not. That made the review queue quadratic — in December 2026 it put eleven open PRs in `CONFLICTING` at once. See `docs/changelog.d/README.md`.
 - See `docs/CONTRIBUTING.md` for full contributor workflow (conventional commits, PR process, CI).
 
 ## Personal Dev Notes (gitignored)
```

**File**: `docs/changelog.d/2026-12-07-changelog-fragments.md` (added, +20/-0)
```diff
@@ -0,0 +1,20 @@
+## 2026-12-07: Changelog entries are one file per pull request
+
+- `docs/CHANGELOG.md` is append-only and every entry goes at the bottom, so two pull requests
+  that both added an entry touched the same lines and conflicted even when none of their code
+  overlapped. Merging a batch made the queue quadratic: each merge re-conflicted every pull
+  request still open. On 2026-12-07 this left eleven open pull requests in `CONFLICTING` at
+  once, none of them for a reason to do with their own changes.
+- The `merge=union` driver added for this in #504 was not enough, and is now removed. GitHub
+  does not apply `.gitattributes` merge drivers to its server-side merge, so a pull request
+  still showed as conflicting however the merge resolved locally; and where the driver did
+  apply, it concatenated in branch order rather than date order, placing a `2026-12-02` entry
+  above an existing `2026-11-28` one on nine of the ten branches it was measured on.
+- A pull request now adds `docs/changelog.d/<YYYY-MM-DD>-<slug>.md` holding the same
+  `## YYYY-MM-DD: summary` block as before. Two pull requests never touch the same path, so
+  there is nothing to resolve, and order is decided once at assembly time from the dates.
+- `scripts/changelog.py release`, which `scripts/release.sh` now runs, appends every fragment
+  to `docs/CHANGELOG.md` oldest first and deletes the fragments it consumed.
+  `scripts/changelog.py check` validates fragments and is what CI runs; it rejects a pull
+  request that edits `docs/CHANGELOG.md` directly, exempting a release because that consumes
+  fragments in the same commit.
```

**File**: `docs/changelog.d/README.md` (added, +59/-0)
```diff
@@ -0,0 +1,59 @@
+# Changelog fragments
+
+One file per pull request. `docs/CHANGELOG.md` is assembled from these at release
+time, so **no pull request should edit `docs/CHANGELOG.md` directly**.
+
+## Why
+
+`docs/CHANGELOG.md` is append-only and every entry goes at the bottom, so any two
+pull requests that both add an entry touch the same lines. That makes a review
+queue quadratic: each merge re-conflicts every pull request still open, even when
+none of the code overlaps. In December 2026 this put eleven open pull requests in
+`CONFLICTING` at once, none of them for a reason to do with their own changes.
+
+A `merge=union` driver was tried first (#504) and is not enough:
+
+- GitHub does not apply `.gitattributes` merge drivers to its server-side merge,
+  so a pull request still shows as conflicting however the merge resolves locally.
+- Where it does apply, it concatenates both sides in branch order, not date
+  order. Measured on nine of the ten branches in that queue, it placed a
+  `2026-12-02` entry above an existing `2026-11-28` one, breaking the
+  chronological order this file is supposed to keep.
+
+A separate file per pull request has neither problem: two pull requests never
+touch the same path, so there is nothing to resolve, and ordering is decided once
+at assembly time from the dates.
+
+## Adding an entry
+
+Create `docs/changelog.d/<YYYY-MM-DD>-<short-slug>.md` holding exactly the block
+you would otherwise have appended to the changelog:
+
+```markdown
+## 2026-12-07: Short summary in the imperative
+
+- What was wrong, concretely, and what it cost the user.
+- What changed.
+```
+
+The date in the filename must match the date in the `##` heading. Use the date
+the work landed. Follow the Self-Contained Principle in `CLAUDE.md`: the entry
+has to make sense to someone who has not read the pull request.
+
+Only significant changes need an entry (new features, breaking changes, important
+fixes), the same bar as before.
+
+Check your fragment before pushing:
+
+```bash
+python scripts/changelog.py check
+```
+
+## At release time
+
+```bash
+python scripts/changelog.py release
+```
+
+This appends every fragment to `docs/CHANGELOG.md` in date order, oldest first,
+and deletes the fragments it consumed. Commit that result as part of the release.
```

**File**: `scripts/changelog.py` (added, +310/-0)
```diff
@@ -0,0 +1,310 @@
+#!/usr/bin/env python3
+"""Assemble docs/CHANGELOG.md from per-pull-request fragments in docs/changelog.d/.
+
+Why fragments: CHANGELOG.md is append-only, so two pull requests that both add an
+entry touch the same lines and conflict even when their code does not overlap.
+One file per pull request removes the shared path entirely. docs/changelog.d/README.md
+has the full rationale, including why the merge=union driver tried in #504 was not
+enough.
+
+Commands:
+
+  check [--changed-files F ...]
+      Validate every fragment: filename shape, heading shape, filename date equal to
+      heading date, at least one bullet, no duplicate heading already in CHANGELOG.md.
+      With --changed-files, also reject a change that edits CHANGELOG.md directly
+      without consuming fragments, which is what CI runs on a pull request.
+
+  release [--date YYYY-MM-DD]
+      Append every fragment to CHANGELOG.md in date order, oldest first, and delete
+      the fragments it consumed.
+
+  --self-test
+      Run the unit checks for this script's own parsing and assembly.
+"""
+
+from __future__ import annotations
+
+import argparse
+import re
+import sys
+from datetime import date as date_cls
+from pathlib import Path
+
+REPO_ROOT = Path(__file__).resolve().parent.parent
+CHANGELOG = REPO_ROOT / "docs" / "CHANGELOG.md"
+FRAGMENT_DIR = REPO_ROOT / "docs" / "changelog.d"
+
+# <YYYY-MM-DD>-<slug>.md -- the slug keeps two same-day fragments apart and makes
+# the file recognisable in a diff.
+FILENAME_RE = re.compile(r"^(\d{4})-(\d{2})-(\d{2})-([a-z0-9][a-z0-9-]*)\.md$")
+HEADING_RE = re.compile(r"^## (\d{4}-\d{2}-\d{2}): (.+)$")
+
+
+class FragmentError(Exception):
+    """A fragment that cannot be released as written."""
+
+
+def parse_fragment(path: Path, text: str) -> tuple[date_cls, str, str]:
+    """Return (date, heading line, body) for one fragment, or raise FragmentError.
+
+    The filename and the heading both carry the date deliberately: the filename so
+    ordering needs no parsing, the heading so the released entry reads correctly on
+    its own. They must agree, because a copy-pasted fragment that keeps the old
+    heading would otherwise release under the wrong date.
+    """
+    name_match = FILENAME_RE.match(path.name)
+    if not name_match:
+        raise FragmentError(
+            f"{path.name}: name must be <YYYY-MM-DD>-<lowercase-slug>.md, "
+            "for example 2026-12-07-hnsw-swig-type-table.md"
+        )
+    year, month, day, _slug = name_match.groups()
+    try:
+        file_date = date_cls(int(year), int(month), int(day))
+    except ValueError as exc:
+        raise FragmentError(f"{path.name}: {exc}") from exc
+
+    lines = text.splitlines()
+    first = next((i for i, line in enumerate(lines) if line.strip()), None)
+    if first is None:
+        raise FragmentError(f"{path.name}: file is empty")
+
+    heading_match = HEADING_RE.match(lines[first])
+    if not heading_match:
+        raise FragmentError(
+            f"{path.name}: first line must be '## YYYY-MM-DD: summary', got {lines[first]!r}"
+        )
+    heading_date, summary = heading_match.groups()
+    if heading_date != file_date.isoformat():
+        raise FragmentError(
+            f"{path.name}: heading date {heading_date} does not match the filename date "
+            f"{file_date.isoformat()}"
+        )
+    if not summary.strip():
+        raise FragmentError(f"{path.name}: heading has no summary")
+
+    body = "\n".join(lines[first + 1 :]).strip("\n")
+    if not any(line.lstrip().startswith(("-", "*")) for line in body.splitlines()):
+        raise FragmentError(f"{path.name}: needs at least one '- ' bullet describing the change")
+    return file_date, lines[first], body
+
+
+def load_fragments(fragment_dir: Path = FRAGMENT_DIR) -> list[tuple[date_cls, Path, str, str]]:
+    """Every fragment, oldest first, ties broken by filename so the order is stable."""
+    found = []
+    errors = []
+    for path in sorted(fragment_dir.glob("*.md")):
+        if path.name == "README.md":
+            continue
+        try:
+            file_date, heading, body = parse_fragment(path, path.read_text(encoding="utf-8"))
+        except FragmentError as exc:
+            errors.append(str(exc))
+            continue
+        found.append((file_date, path, heading, body))
+    if errors:
+        raise FragmentError("\n".join(errors))
+    return sorted(found, key=lambda item: (item[0], item[1].name))
+
+
+def render(fragments: list[tuple[date_cls, Path, str, str]]) -> str:
+    """The text to append to CHANGELOG.md for these fragments."""
+    blocks = [f"{heading}\n\n{body}".rstrip() for _d, _p, heading, body in fragments]
+    return "\n\n".join(blocks)
+
+
+def append_to_changelog(changelog_text: str, addition: str) -> str:
+    """Append one blank line then the addition, leaving a single trailing newline."""
+    if not addition:
+        return changelog_text
+    return changelog_text.rstrip
```

**File**: `scripts/release.sh` (modified, +6/-0)
```diff
@@ -11,6 +11,12 @@ VERSION=$1
 # Update version
 ./scripts/bump_version.sh $VERSION
 
+# Fold this release's changelog fragments into docs/CHANGELOG.md and delete them.
+# Pull requests add docs/changelog.d/<date>-<slug>.md rather than editing the
+# changelog, so this is the step that actually writes it. See
+# docs/changelog.d/README.md.
+python3 scripts/changelog.py release || exit 1
+
 # Commit and push
 git add . && git commit -m "chore: bump version to $VERSION" && git push
 
```

#### Recent Merged Pull Requests:
- **PR #541** (2026-12-09): fix(metadata): reject non-dict per-field specs in --metadata-filters instead of crashing (@rtmalikian)
- **PR #539** (2026-12-09): fix(apps): honor --force-export in the WeChat RAG example (@pcbeingused33)
- **PR #538** (2026-12-09): fix: peer-review blockers — hybrid fusion score direction, IVF backend resolution (@tommyalba)
- **PR #537** (2026-12-09): fix(diskann): build under the spawn and forkserver start methods (@XiaoyuanWang111)
- **PR #536** (2026-12-09): fix(chat): apply thinking budget to GPT-5 reasoning models in OpenAIChat (@pcbeingused33)
- **PR #534** (2026-12-09): fix(ollama): discover context limit on non-default host/port (@pcbeingused33)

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

## X. peer-review blockers — hybrid fusion score direction, IVF backend resolution

**RULE**:
When implementing operations in `packages/leann-core/src/leann/api.py`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in StarTrail-org/LEANN. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `2089a667`: peer-review blockers — hybrid fusion score direction, IVF backend resolution. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `packages/leann-core/src/leann/api.py`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
import threading
def _vector_scores_are_distances(backend_name: str, distance_metric: str | None) -> bool:
    """Whether a backend's returned 'distances' are lower-is-better.

    faiss (HNSW/IVF) and DiskANN return raw inner product for the
    inner-product metrics ("mips"/"cosine") — higher is better — but L2
    distance for "l2". flashlib* backends always return kneighbors L2
    distance regardless of the configured metric.
    """
    metric = (distance_metric or "mips").lower()
    return metric == "l2" or backend_name.startswith("flashlib")


        # One shared connection is not safe for concurrent cursors on every
        # sqlite3 build; serialize access so search() stays thread-safe.
        self._lock = threading.Lock()
            # search() is read-only; the connection is shared across threads
            # (concurrent LeannSearcher.search calls), so it must not be
            # bound to the creating thread.
            self._conn = sqlite3.connect(self._db_path, check_same_thread=False)
        with self._lock:
            conn = self._connect()
            conn.executemany(
                "DELETE FROM bm25_passages WHERE id = ?", ((pid,) for pid in remove_ids)

```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
            self._conn = sqlite3.connect(self._db_path)
        conn = self._connect()
        conn.executemany("DELETE FROM bm25_passages WHERE id = ?", ((pid,) for pid in remove_ids))
        conn.executemany(
            "INSERT INTO bm25_passages(id, text) VALUES (?, ?)",
            (
                    d["id"],
                    _CJK_RUN.sub(_fts5_cjk_ngrams, d.get("text", ""))
                    if self._cjk_ngrams
                    else d.get("text", ""),
                )
                for d in documents
            ),
        )
        conn.commit()
        conn = self._connect()
        if self._cjk_ngrams:
            fts5_query = _fts5_cjk_query(query)
        else:
            terms = re.sub(r"[^\w\s]", "", query).lower().split()
            fts5_query = " OR ".join(terms)
        if not fts5_query:
            return []
        rows = conn.execute(
            "SELECT id, -bm25(bm25_passages) AS score "
            "FROM bm25_passages WHERE bm25_passages MATCH ? "
            "ORDER BY score DESC LIMIT ?",
            (fts5_query, top_k),
        ).fetchall()
        if self._conn is not None:
            self._conn.clos
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `2089a667` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
