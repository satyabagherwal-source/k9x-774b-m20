# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: startrail-org-leann-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "startrail-org-leann-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2027-01-02T16:27:46.654Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-startrail-org-leann-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [startrail-org-leann-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2027-01-02T16:27:46.654Z`  
> **Learning ID**: `LEARN-EVO-startrail-org-leann-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: F (Design Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), G (Architecture Intelligence), D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), L (Deployment & Operations Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), B (Product Intelligence), C (Market & Business Intelligence)
- **Confidence Rating**: 61%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from startrail-org-leann-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/startrail-org-leann-learnings.md`  
> **Source**: github ([https://github.com/StarTrail-org/LEANN](https://github.com/StarTrail-org/LEANN))  
> **Source Version**: `e84ba1c7`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2027-01-02T16:27:35.795Z  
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
> **Harvest Timestamp**: 2027-01-02T16:27:35.789Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `StarTrail-org/LEANN`
- **Description**: [MLsys2026 Best Paper]: https://arxiv.org/abs/2506.08276. RAG on Everything with LEANN. Enjoy 97% storage savings while running a fast, accurate, and 100% private RAG application on your personal device.
- **Primary Language / Ecosystem**: Python
- **Discovered Manifests / Configurations**: pyproject.toml, README.md
- **Stars / Engagement**: 13885 stars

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
    from .chat import ChatError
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
    "ChatError": ".chat",
}

__all__ = [
    "BACKEND_REGISTRY",
    "ChatError",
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
import unicodedata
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

# Hybrid search fuses the best _HYBRID_POOL passages of each list: never fewer than top_k, and
# never more than the search's complexity (the candidate list the vector search keeps) or the
# number of passages. 50 fits under the default complexity of 64.
_HYBRID_POOL = 50

_CJK_CHARACTERS = "\u3400-\u4dbf\u4e00-\u9fff\uf900-\ufaff\u3040-\u30ff\uac00-\ud7af"
_CJK_RUN = re.compile(f"[{_CJK_CHARACTERS}]+")
# Letters and marks of Thai, Lao, Burmese and Khmer, which put no spaces between words.
_UNSPACED_CHARACTERS = (
    "\u0e01-\u0e3a\u0e40-\u0e4e\u0e81-\u0ece\u1000-\u103f\u1050-\u108f\u1780-\u17d3"
)
_UNSPACED_RUN = re.compile(f"[{_UNSPACED_CHARACTERS}]+")
# Characters that do not change which word is meant: Hebrew points, Arabic vowel signs and
# tatweel, the zero-width joiner, variation selectors, and zero-width spaces in unspaced text.
_FTS5_IGNORED = re.compile(
    "[\u0591-\u05bd\u05bf\u05c1\u05c2\u05c4\u05c5\u05c7"
    "\u0610-\u061a\u0640\u064b-\u0652\u0656-\u065f\u0670"
    "\u06d6-\u06dc\u06df-\u06e4\u06e7\u06e8\u06ea-\u06ed"
    "\u200d\ufe00-\ufe0f]"
    f"|(?<=[{_UNSPACED_CHARACTERS}])\u200b+(?=[{_UNSPACED_CHARACTERS}])"
)

# How passages were written to an FTS5 index, stored in its PRAGMA user_version. A search has
# to read an index the way it was written, so older indexes keep their format until a rebuild.
_FTS5_FORMAT_PLAIN = 0
_FTS5_FORMAT_CJK = 1  # CJK n-grams
_FTS5_FORMAT_MARKS = 2  # also whole words with combining marks, and n-grams for unspaced scripts


def _fts5_cjk_ngrams(match: re.Match[str]) -> str:
    """Expand a CJK run into unigram and bigram tokens for SQLite FTS5."""
    text = match.group()
    tokens = " ".join([*text, *(text[i : i + 2] for i in range(len(text) - 1))])
    # Keep adjacent non-CJK words separate from the first and last n-grams.
    return f" {tokens} "


def _fts5_cjk_query(query: str) -> str:
    """Build a safe FTS5 query that requires every CJK bigram in each term."""
    # Compose accents before splitting so a combining mark cannot break a word in two.
    query = unicodedata.normalize("NFC", query)
    # Unicode \w includes CJK, so exclude it from the non-CJK alternative.
    tokens = re.findall(rf"[{_CJK_CHARACTERS}]+|[^\W{_CJK_CHARACTERS}]+", query.lower())
    return " OR ".join(_fts5_term(token) for token in tokens)


def _fts5_term(token: str) -> str:
    """Quote a query token, requiring every bigram of a CJK one."""
    if not _CJK_RUN.fullmatch(token):
        return f'"{token}"'
    ngrams = [token] if len(token) == 1 else [token[i : i + 2] for i in range(len(token) - 1)]
    return "(" + " AND ".join(f'"{ngram}"' for ngram in ngrams) + ")"


def _is_combining_mark(char: str) -> bool:
    return unicodedata.category(char) in ("Mn", "Mc")


def _fts5_normalize(text: str) -> str:
    return _FTS5_IGNORED.sub("", unicodedata.normalize("NFC", text))


def _split_letters(text: str) -> list[str]:
    """Split text into letters, each with the marks that follow it."""
    letters: list[str] = []
    for char in text:
        if letters and _is_combining_mark(char):
            letters[-1] += char
        else:
            letters.append(char)
    return letters


def _fts5_unspaced_ngrams(match: re.Match[str]) -> str:
    """Expand a run of unspaced text into tokens of one and two letters."""
    letters = _split_letters(match.group())
    return f" {' '.join(letters + _letter_pairs(letters))} "


def _letter_pairs(letters: list[str]) -> list[str]:
    return [first + second for first, second in zip(letters, letters[1:])]


def _fts5_passage(text: str, text_format: int) -> str:
    """Prepare a passage for an FTS5 index of the given format."""
    if text_format >= _FTS5_FORMAT_MARKS:
        text = _UNSPACED_RUN.sub(_fts5_unspaced_ngrams, _fts5_normalize(text))
    if text_format >= _FTS5_FORMAT_CJK:
        text = _CJK_RUN.sub(_fts5_cjk_ngrams, text)
    return text


def _fts5_query(query: str, text_format: int) -> str:
    """Build a safe FTS5 query for an index of the given format."""
    if text_format == _FTS5_FORMAT_PLAIN:
        return " OR ".join(re.sub(r"[^\w\s]", "", query).lower().split())
    if text_format == _FTS5_FORMAT_CJK:
        return _fts5_cjk_query(query)
    # \w does not match combining marks, so blank out everything else here and split on spaces.
    query = "".join(
        char if char.isalnum() or char == "_" or _is_combining_mark(char) else " "
        for char in _fts5_normalize(query).lower()
    )
    terms = []
    ngram_scripts = _CJK_CHARACTERS + _UNSPACED_CHARACTERS
    for token in re.findall(
        rf"[{_CJK_CHARACTERS}]+|[{_UNSPACED_CHARACTERS}]+|[^\s{ngram_scripts}]+", query
    ):
        if _UNSPACED_RUN.fullmatch(token):
            # A run can be a whole sentence, so match any of its pairs and let BM25 rank them.
            letters = _split_letters(token)
            terms.extend(f'"{pair}"' for pair in _letter_pairs(letters) or letters)
        else:
            terms.append(_fts5_term(token))
    return " OR ".join(terms)


def _vector_scores_are_distances(backend_name: str, distance_metric: str | None) -> bool:
    """Whether a backend's returned 'distances' are lower-is-better.

    faiss (HNSW/IVF) returns raw inner product for the inner-product
    metrics ("mips"/"cosine") — higher is better — but L2 distance for
    "l2", which IVF uses when the index records no metric. DiskANN returns
    inner product for "mips" but L2 distance between the normalized
    vectors for "cosine". flashlib* backends always return kneighbors L2
    distance regardless of the configured metric.
    """
    metric = (distance_metric or ("l2" if backend_name == "ivf" else "mips")).lower()
    return (
        metric == "l2"
        or (backend_name == "diskann" and metric == "cosine")
        or backend_name.startswith("flashlib")
    )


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
        # Use direct computation (for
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

DEFAULT_OPENAI_MODEL = "gpt-6-luna"
# With the provider prefix, LiteLLM releases that don't know the model yet can route it too.
DEFAULT_LITELLM_MODEL = f"openai/{DEFAULT_OPENAI_MODEL}"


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
from llama_index.core.node_parser.text.utils import split_by_sentence_tokenizer_internal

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


def split_into_sentences(text: str) -> list[str]:
    """Split text into the same sentences as SentenceSplitter does by default.

    The default also loads nltk's stopwords, which it does not use. nltk refuses to read them
    from an environment that uv or conda hard-linked (nltk/nltk#4034) or that is group-writable.
    """
    from nltk.tokenize import PunktSentenceTokenizer

    return split_by_sentence_tokenizer_internal(text, PunktSentenceTokenizer())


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
```

### Core Architecture Module: `packages/leann-core/src/leann/cli.py`
```
import argparse
import asyncio
import contextlib
import hashlib
import io
import json
import logging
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
from llama_index.core.readers.file.base import default_file_metadata_func
from tqdm import tqdm

from .api import Fts5BM25Index, LeannBuilder, LeannChat, LeannSearcher
from .chat import ChatError
from .chunking_utils import split_into_sentences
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
from .sync import (
    DEFAULT_INDEX_EXTENSIONS,
    FileSynchronizer,
    MerkleTree,
    parse_include_extensions,
)


class MetadataFilterError(ValueError):
    """A `--metadata-filters` value that cannot be used as given.

    Carries the message shown to the user, without the "Error: " prefix the
    callers add.
    """


def parse_metadata_filters(raw_filters: Optional[str]) -> Optional[dict[str, dict[str, Any]]]:
    """Parse and validate the `--metadata-filters` JSON string.

    Returns the parsed filters, or None when nothing was passed. Raises
    MetadataFilterError when the value is unusable, so `leann search` and
    `leann ask` reject it identically and fail before doing any real work.

    A per-field value must itself be an operator dict, e.g. {"chapter": {"<=": 5}}.
    A bare value like {"chapter": 5} used to reach the filter engine and crash the
    search with AttributeError (#540).
    """
    if not raw_filters:
        return None
    try:
        filters = json.loads(raw_filters)
    except json.JSONDecodeError as e:
        raise MetadataFilterError(f"--metadata-filters is not valid JSON: {e}") from e
    if not isinstance(filters, dict) or any(
        not isinstance(spec, dict) for spec in filters.values()
    ):
        raise MetadataFilterError(
            '--metadata-filters must be a JSON object, e.g. \'{"chapter": {"<=": 5}}\''
        )
    return filters


def _build_text_file_extractor(
    extensions: list[str] | None = None,
) -> dict[str, FallbackTextReader]:
    """Map plain-text extensions to a reader that preserves non-UTF-8 text.

    llama-index ships dedicated readers for a few extensions (e.g. .pdf,
    .docx, .pptx, .ipynb); those keep their default reader. Every other
    selected extension uses the generic text reader and would otherwise
    go through SimpleDirectoryReader's standard read, which decodes with
    errors="ignore" and silently drops undecodable bytes ("crème brûlée"
    becomes "crme brle", issue #483). Deriving the already-covered set
    from supported_suffix_fn() keeps this correct across llama-index
    versions. file_extractor values must be reader instances, not classes.
    """
    covered = set(SimpleDirectoryReader.supported_suffix_fn())
    if extensions is None:
        extensions = DEFAULT_INDEX_EXTENSIONS
    return {ext: FallbackTextReader() for ext in extensions if ext.lower() not in covered}


class _CaseInsensitiveExtensions(frozenset):
    """SimpleDirectoryReader tests `path.suffix in required_exts` with the suffix as spelled."""

    def __contains__(self, suffix: object) -> bool:
        return isinstance(suffix, str) and super().__contains__(suffix.lower())


# Plain-text extensions read through FallbackTextReader so Latin-1 /
# Windows-1252 files keep their accented characters (issue #483).
TEXT_FILE_EXTRACTOR = _build_text_file_extractor()


def _overlap_covers(previous: str, chunk: str, first_line: str) -> bool:
    """Whether chunk's first line is overlap, so that the previous chunk holds all of it.

    A line can also be cut because it did not fit the previous chunk. The rest of it is then
    in no other chunk.
    """
    start = previous.rfind(first_line)
    return start >= 0 and chunk.startswith(previous[start:])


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


def _file_list_snapshot_path(index_dir: Path, explicit_files: list[str]) -> str:
    """Return the sync snapshot path for the files named one by one on --docs."""
    tag = hashlib.sha256("|".join(explicit_files).encode()).hexdigest()[:12]
    return str(index_dir / f"sync_files_{tag}.pickle")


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


# Files that the ID map and the HNSW, IVF and FlashLib backends name by an index's stem.
_STEM_FILE_SUFFIXES = (
    ".ids.txt",
    ".index",
    ".ivf_id_map.json",
    ".flashlib.npy",
    ".flashlib_id_map.json",
    ".flashlib_ivf.pt",
    ".flashlib_ivf_id_map.json",
)


def _app_index_files(index_dir: Path, file_base: str) -> list[Path]:
    """Files of the app index <file_base>.leann. The stem files are listed by name: a
    <file_base>.* glob would also catch another index's or the user's own files."""
    stem_files = [index_dir / f"{file_base}{suffix}" for suffix in _STEM_FILE_SUFFIXES]
    return [*index_dir.glob(f"{file_base}.leann*"), *(f for f in stem_files if f.is_file())]


def _has_indexes_below(index_dir: Path) -> bool:
    """Whether folders below index_dir hold other indexes, as `team` does for `team/notes`."""
    return any((path / "documents.leann.meta.json").exists() for path in index_dir.rglob("*"))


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

    # Logging handlers keep the stream they were created with, and the old sys.stderr
    # writes to fd 2, so move them to the real stderr too, or library warnings vanish.
    loggers = [logging.getLogger()] + [
        candidate
        for candidate in logging.Logger.manager.loggerDict.values()
        if isinstance(candidate, logging.Logger)
    ]
    stderr_handlers: list[logging.StreamHandler[Any]] = [
        handler
        for logger in loggers
        for handler in logger.handlers
        if isinstance(handler, logging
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
- **Issue #670** (2027-01-02): **leann build indexes nothing when the folder has a .pptx or .docx file (python-pptx and docx2txt aren't installed)**
  *Symptoms*: ### What happened?  On a new install, `leann build` stops at the first .pptx or .docx file and nothing gets indexed. Both types are read by default, but python-pptx and docx2txt aren't in leann-core's dependencies. If the index already exists, the run exits 0 and skips every other new file too.  #168 reported docx2txt in 2025. It was added to the repo's `documents` extra, not to the package. Adding both to packages/leann-core/pyproject.toml fixes it for me. Would a PR with a test help?  AI helped me check this.  ### How to reproduce  1. `uv pip install leann` in a new Python 3.12 environment 2. Put one .pptx and one .md in `docs/` 3. `leann build demo --docs ./docs`  Same result with main (84bb082).  ### Error message  ```shell ImportError: No module named 'pptx' ```  ### LEANN Version  0.3.9  ### Operating System  Linux

- **Issue #479** (2026-11-24): **Metadata filters return fewer than top_k results (often none) when the top hits don't match**
  *Symptoms*: ### What happened?  When I search with `--metadata-filters`, the filter is only applied to the top_k hits that come back from the backend. If the best-ranked passages don't match the filter, I get fewer than top_k results, and often an empty list, even though plenty of passages in the index do match.  `docs/metadata_filtering.md` describes this as post-search filtering, but it doesn't mention that the candidate pool isn't widened, so a selective filter can silently return nothing. I have a fix ready and will open a PR.  ### How to reproduce  1. Build an index from a few markdown files, e.g. some of the repo's own docs:    `leann build play --docs <folder with 5 files from docs/>` 2. Search with a filter on one of the files:    `leann search play "metadata" --metadata-filters '{"file_name":{"==":"faq.md"}}' --top-k 3 --json` 3. The output is `[]`, even though faq.md has 18 chunks in the index.  The Python API behaves the same way. On a 5-passage index where only one passage has chapter 8:  ```python searcher.search("...", top_k=1, metadata_filters={"chapter": {">": 7}}) # returns [] ```  ### Error message  ```shell No error, the result is just empty (CLI prints "Search results for 'metadata' (top 0):"). ```  ### LEANN Version  0.3.9 (main at dd64641)  ### Operating System  macOS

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

### Incident Patch 1: `05944acb` (2027-01-02)
**Commit Message**: fix(readers): read Chrome history while its database is locked (#689)

Chromium keeps History in SQLite's exclusive locking mode. The reader
in apps/history_data then returned nothing ("database is locked"), and
leann.readers.ChromeHistoryReader never returned, because backup()
retries a locked source without a limit.

Both now copy History with its journal or WAL file into a temporary
directory and read the copy. The copy is not atomic.

apps/history_data imports the new helper optionally, because the apps
also run against the released leann-core, which does not have it yet.

Co-authored-by: Nico Bauer <[REDACTED_EMAIL]>

**File**: `apps/history_data/history.py` (modified, +10/-2)
```diff
@@ -7,6 +7,14 @@
 from llama_index.core import Document
 from llama_index.core.readers.base import BaseReader
 
+# Optional import: older PyPI builds may not include open_browser_history_snapshot
+try:
+    from leann.readers import open_browser_history_snapshot
+except ImportError:
+
+    def open_browser_history_snapshot(history_db: str | Path) -> sqlite3.Connection:
+        return sqlite3.connect(history_db)
+
 
 class ChromeHistoryReader(BaseReader):
     """
@@ -49,7 +57,7 @@ def load_data(self, input_dir: str | None = None, **load_kwargs: Any) -> list[Do
         try:
             # Connect to the Chrome history database
             print(f"Connecting to database: {history_db_path}")
-            conn = sqlite3.connect(history_db_path)
+            conn = open_browser_history_snapshot(history_db_path)
             cursor = conn.cursor()
 
             # Query to get browsing history with metadata (removed created_time column)
@@ -166,7 +174,7 @@ def export_history_to_file(
             return
 
         try:
-            conn = sqlite3.connect(history_db_path)
+            conn = open_browser_history_snapshot(history_db_path)
             cursor = conn.cursor()
 
             query = """
```

**File**: `docs/changelog.d/2026-12-31-browser-history-locked.md` (added, +10/-0)
```diff
@@ -0,0 +1,10 @@
+## 2026-12-31: Read Chrome history while its database is locked
+
+- Chromium keeps its `History` database in SQLite's exclusive locking mode. The reader in
+  `apps/history_data` then indexed nothing and reported `database is locked`, and
+  `leann.readers.ChromeHistoryReader` never returned, because `Connection.backup()` retries a
+  locked source without a limit.
+- Both readers now copy `History`, with its rollback journal or WAL file, into a private
+  temporary directory that is deleted right away, and read the copy
+  (`leann.readers.open_browser_history_snapshot`). The copy is not atomic, so a write by the
+  browser during the copy can still make one run fail or return mixed rows.
```

**File**: `packages/leann-core/src/leann/readers.py` (modified, +29/-9)
```diff
@@ -1,5 +1,8 @@
+import contextlib
 import os
+import shutil
 import sqlite3
+import tempfile
 from codecs import BOM_UTF8, BOM_UTF16_BE, BOM_UTF16_LE, BOM_UTF32_BE, BOM_UTF32_LE
 from datetime import datetime, timezone
 from pathlib import Path
@@ -58,6 +61,31 @@ def _open_sqlite_snapshot(db_path: Path) -> sqlite3.Connection:
     return conn
 
 
+def open_browser_history_snapshot(history_db: str | Path) -> sqlite3.Connection:
+    """Copy a Chromium ``History`` database into memory, also while the browser is running.
+
+    Chromium holds the file in SQLite's exclusive locking mode, so SQLite cannot read it:
+    a query raises "database is locked" and ``backup()`` retries without a limit. The files
+    are copied instead, with the rollback journal or WAL, so that SQLite can undo
+    uncommitted changes or add rows that are not in the main file yet. The copy is not
+    atomic, so a write by the browser during it can leave the copy inconsistent.
+    """
+    conn = sqlite3.connect(":memory:")
+    try:
+        with tempfile.TemporaryDirectory() as tmp:
+            copy = Path(tmp) / "History"
+            shutil.copyfile(history_db, copy)
+            for suffix in ("-journal", "-wal"):
+                with contextlib.suppress(FileNotFoundError):
+                    shutil.copyfile(f"{history_db}{suffix}", f"{copy}{suffix}")
+            with contextlib.closing(sqlite3.connect(copy)) as copy_conn:
+                copy_conn.backup(conn)
+    except Exception:
+        conn.close()
+        raise
+    return conn
+
+
 class ChromeHistoryReader(BaseReader):
     """
     Chrome/Brave browser history reader that extracts browsing data from SQLite database.
@@ -84,15 +112,9 @@ def load_data(
             print(f"⚠️ Browser history database not found at: {history_db_path}")
             return docs
 
-        source_conn = None
         conn = None
         try:
-            # SQLite's backup API captures committed rows from the main database and its WAL
-            # while keeping the live browser database untouched.
-            source_uri = f"{Path(history_db_path).resolve().as_uri()}?mode=ro"
-            source_conn = sqlite3.connect(source_uri, uri=True)
-            conn = sqlite3.connect(":memory:")
-            source_conn.backup(conn)
+            conn = open_browser_history_snapshot(history_db_path)
             cursor = conn.cursor()
 
             query = """
@@ -133,8 +155,6 @@ def load_data(
         finally:
             if conn is not None:
                 conn.close()
-            if source_conn is not None:
-                source_conn.close()
 
         return docs
 
```

**File**: `tests/test_chrome_history_reader.py` (modified, +90/-0)
```diff
@@ -2,11 +2,15 @@
 import os
 import shutil
 import sqlite3
+import subprocess
 import sys
+import threading
 import types
 from pathlib import Path
 from typing import Any
 
+import pytest
+
 
 def _stub_module(name: str) -> Any:
     """A stand-in module object whose attributes are set dynamically below."""
@@ -98,3 +102,89 @@ def redirected_exists(path):
     source.close()
 
     assert [document.metadata["url"] for document in documents] == ["https://example.com/recent"]
+
+
+# Holds a History file the way Chromium does while it runs: exclusive locking mode, so SQLite
+# lets nobody else read it. The one-page cache pushes uncommitted rows into the files, so a
+# reader also needs the rollback journal (or WAL) to get the committed titles.
+_BROWSER = """
+import sqlite3, sys
+db = sqlite3.connect(sys.argv[1], isolation_level=None)
+db.execute("PRAGMA locking_mode=EXCLUSIVE")
+db.execute(f"PRAGMA journal_mode={sys.argv[2]}")
+db.execute(
+    "CREATE TABLE urls (last_visit_time INTEGER, url TEXT, title TEXT,"
+    " visit_count INTEGER, typed_count INTEGER, hidden INTEGER)"
+)
+db.execute("BEGIN")
+db.executemany(
+    "INSERT INTO urls VALUES (?, ?, ?, 1, 0, 0)",
+    [(13300000000000000 + i, f"https://example.com/{i}", f"Page {i}") for i in range(2000)],
+)
+db.execute("COMMIT")
+db.execute("PRAGMA cache_size=1")
+db.execute("BEGIN")
+db.execute("UPDATE urls SET title = 'uncommitted'")
+print("locked", flush=True)
+sys.stdin.read()
+"""
+
+
+@pytest.mark.parametrize("journal_mode", ["truncate", "wal"])
+@pytest.mark.parametrize("source", ["core", "app"])
+def test_history_is_read_while_the_browser_holds_it(tmp_path, source, journal_mode):
+    if source == "app":
+        from apps.history_data.history import ChromeHistoryReader as Reader
+    else:
+        Reader = ChromeHistoryReader
+
+    profile_dir = tmp_path / "profile"
+    profile_dir.mkdir()
+    browser = subprocess.Popen(
+        [sys.executable, "-c", _BROWSER, str(profile_dir / "History"), journal_mode],
+        stdin=subprocess.PIPE,
+        stdout=subprocess.PIPE,
+        text=True,
+    )
+    documents = []
+    try:
+        assert browser.stdout is not None
+        assert browser.stdout.readline() == "locked\n"
+        # In a thread, so that a reader that waits for the lock fails instead of hanging.
+        reading = threading.Thread(
+            target=lambda: documents.extend(
+                Reader().load_data(chrome_profile_path=str(profile_dir), max_count=5000)
+            ),
+            daemon=True,
+        )
+        reading.start()
+        reading.join(timeout=30)
+        assert not reading.is_alive(), "the reader is still waiting for the lock"
+    finally:
+        browser.communicate()
+
+    titles = [document.metadata["title"] for document in documents]
+    assert titles == [f"Page {i}" for i in reversed(range(2000))]
+
+
+def test_app_reader_reads_with_a_leann_core_that_has_no_snapshot(tmp_path, monkeypatch):
+    # The apps also run against the released leann-core, which may be older than the checkout.
+    history = sqlite3.connect(tmp_path / "History")
+    history.execute(
+        "CREATE TABLE urls (last_visit_time INTEGER, url TEXT, title TEXT,"
+        " visit_count INTEGER, typed_count INTEGER, hidden INTEGER)"
+    )
+    history.execute("INSERT INTO urls VALUES (13300000000000000, 'https://a.test', 'A', 1, 0, 0)")
+    history.commit()
+    history.close()
+
+    monkeypatch.setitem(sys.modules, "leann.readers", _stub_module("leann.readers"))
+    app_path = Path(__file__).parents[1] / "apps/history_data/history.py"
+    spec = importlib.util.spec_from_file_location("history_with_old_core", app_path)
+    assert spec is not None and spec.loader is not None
+    app = importlib.util.module_from_spec(spec)
+    spec.loader.exec_module(app)
+
+    documents = app.ChromeHistoryReader().load_data(chrome_profile_path=str(tmp_path))
+
+    assert [document.metadata["title"] for document in documents] == ["A"]
```

---

### Incident Patch 2: `79a4f65c` (2027-01-02)
**Commit Message**: fix(cli): index a --docs directory that is inside node_modules or venv (#614)

Indexing the docs or source of an installed package creates no index:

    leann build lib-docs --docs ./node_modules/some-lib

On main this prints

    Index up to date.

although there is no index. If other --docs paths are given too, the
index is built without the package's files ("Loaded 0 documents from
node_modules/some-lib").

When the --docs directory has no .gitignore, a fallback skips `.git`,
`.DS_Store`, `__pycache__`, `node_modules`, `.venv` and `venv`. It looked
for those names in the whole absolute path, so every file below such a
directory was skipped, even when the user named that directory. It now
looks only at the part of the path below the --docs directory. With this
change the command above indexes the package:

    Loaded 2 documents from node_modules/some-lib
    Building index 'lib-docs' with hnsw backend...

A `node_modules` folder inside the --docs directory is still skipped.

Limit: `.venv` is also a hidden directory, and the directory scan needs
`--include-hidden` for text files below one. That is unchanged.

Tests: the new test in tests/test_watch_sync_scope.py checks the file

**File**: `docs/changelog.d/2026-12-22-build-inside-node-modules.md` (added, +8/-0)
```diff
@@ -0,0 +1,8 @@
+## 2026-12-22: `leann build --docs` indexes a directory inside `node_modules` or `venv`
+
+- When the `--docs` directory has no `.gitignore`, `leann build` skips `.git`, `.DS_Store`,
+  `__pycache__`, `node_modules`, `.venv` and `venv`. It looked for those names in the whole
+  absolute path, so `leann build lib-docs --docs ./node_modules/some-lib` skipped every file,
+  printed "Index up to date." and created no index.
+- Only the part of the path below the `--docs` directory is checked now. A `node_modules`
+  folder inside that directory is still skipped.
```

**File**: `packages/leann-core/src/leann/cli.py` (modified, +3/-1)
```diff
@@ -1138,7 +1138,9 @@ def scope(directory: Path) -> tuple[bool, list]:
 
         def matches(file_path) -> bool:
             path = Path(file_path)
-            if use_essential_patterns and any(part in essential_patterns for part in path.parts):
+            # Only names below the root count: --docs can itself point inside node_modules.
+            parts = path.relative_to(root).parts if path.is_relative_to(root) else path.parts
+            if use_essential_patterns and any(part in essential_patterns for part in parts):
                 return True
             ignored, rules = scope(path.parent)
             return ignored or handle_negation(path.as_posix(), rules)
```

**File**: `tests/test_watch_sync_scope.py` (modified, +18/-0)
```diff
@@ -2,6 +2,7 @@
 
 from pathlib import Path
 
+import pytest
 from leann.cli import LeannCLI
 from leann.sync import FileSynchronizer
 
@@ -163,3 +164,20 @@ def test_nested_gitignore_rules_take_precedence_as_in_git(tmp_path):
     }
 
     assert ignored == {"notes.txt", "keep/draft.txt", "build/out.md"}
+
+
+@pytest.mark.parametrize("parent", ["node_modules", "venv"])
+def test_a_root_inside_a_skipped_directory_is_indexed(tmp_path, parent):
+    """Naming a package on --docs indexes it; only what is skipped below it stays out."""
+    docs = tmp_path / parent / "some-lib"
+    (docs / "node_modules" / "dep").mkdir(parents=True)
+    (docs / "README.md").write_text("How to use some-lib.", encoding="utf-8")
+    (docs / "node_modules" / "dep" / "README.md").write_text("A dependency.", encoding="utf-8")
+    cli = LeannCLI()
+
+    scanned = {chunk["metadata"]["file_path"] for chunk in cli.load_documents([str(docs)])}
+    [fs] = cli._build_synchronizers([str(docs)], tmp_path / "index")
+
+    expected = {str((docs / "README.md").resolve())}
+    assert {str(Path(p).resolve()) for p in scanned} == expected
+    assert set(fs.generate_file_hashes()) == expected
```

---

### Incident Patch 3: `1fd6a5bb` (2027-01-02)
**Commit Message**: fix(cli): rebuild and watch an index in the project that holds it (#599)

`leann rebuild` and `leann watch` find an index by name in every
registered project, like `leann search`, but the build they start writes
to `.leann/indexes` of the current directory:

    cd ~/project-a && leann build my-docs --docs ./docs
    echo "second note" > docs/b.md
    cd ~/elsewhere && leann rebuild my-docs

On main the last command ends with

    Index built at ~/elsewhere/.leann/indexes/my-docs/documents.leann

The index in project-a still has 1 passage, and a second full copy with
2 passages now sits in `elsewhere`. From then on `rebuild` and `watch`
in that directory only update the copy, so searches in project-a keep
returning old content. `leann watch my-docs --once` does the same.

With this change both commands update the index they found:

    Index updated at ~/project-a/.leann/indexes/my-docs/documents.leann

`rebuild_index()` and `watch_index()` now point `self.indexes_dir` at the
project of the resolved index, and `register_project_dir()` registers
that project instead of the current directory. Nothing changes for an
index in the current project, or for `leann build`.

Limit: a copy th

**File**: `docs/changelog.d/2026-12-22-rebuild-in-index-project.md` (added, +9/-0)
```diff
@@ -0,0 +1,9 @@
+## 2026-12-22: `leann rebuild` and `leann watch` update an index of another project in place
+
+- `leann rebuild <name>` and `leann watch <name>` also find an index that belongs to another
+  registered project (a directory listed in `~/.leann/projects.json`), but the build they
+  started wrote to `.leann/indexes` of the current directory. The index they had found stayed
+  out of date, and a second full copy appeared under the current directory, which later
+  commands run there used instead.
+- Both commands now build in the project that holds the index. For an index in the current
+  project nothing changes. A copy left by an earlier run can be deleted with `leann remove`.
```

**File**: `packages/leann-core/src/leann/cli.py` (modified, +10/-2)
```diff
@@ -1109,8 +1109,8 @@ def _add_index_args(p, default_name):
         return parser
 
     def register_project_dir(self):
-        """Register current project directory in global registry"""
-        register_project_directory()
+        """Register the project directory that holds self.indexes_dir in global registry"""
+        register_project_directory(self.indexes_dir.parent.parent)
 
     def _build_gitignore_parser(self, docs_dir: str, announce: bool = True):
         """Build a matcher that applies every .gitignore under docs_dir the way git does."""
@@ -3332,6 +3332,11 @@ async def rebuild_index(self, args) -> None:
         only re-indexes added/changed/removed files). Pass --force to do a full
         rebuild from scratch.
         """
+        resolved = self._resolve_index_for_watch(args.index_name)
+        if not resolved:
+            return
+        # The index can be in another registered project; build_index() must write there.
+        self.indexes_dir = resolved["index_dir"].parent
         build_args_list = self._reconstruct_build_args(
             args.index_name, force=getattr(args, "force", False), verbose=True
         )
@@ -3509,6 +3514,9 @@ async def watch_index(self, args):
             )
             return
 
+        # The index can be in another registered project; build_index() must write there.
+        self.indexes_dir = index_dir.parent
+
         dry_run = getattr(args, "dry_run", False)
         once = getattr(args, "once", False)
         interval = getattr(args, "interval", 5)
```

**File**: `tests/test_rebuild_cli.py` (modified, +39/-0)
```diff
@@ -6,6 +6,7 @@
 import numpy as np
 import pytest
 from leann.cli import LeannCLI
+from leann.registry import register_project_directory
 
 
 def test_reconstruct_build_args_replays_stored_build_config(tmp_path, monkeypatch):
@@ -458,3 +459,41 @@ def test_rebuild_follows_an_update_that_asks_for_no_recompute(
 
     replayed = cli.create_parser().parse_args(cli._reconstruct_build_args("sample", force=True))
     assert replayed.recompute is recompute
+
+
+@pytest.mark.parametrize("command", [["rebuild", "notes"], ["watch", "notes", "--once"]])
+def test_rebuild_and_watch_update_the_index_of_another_project(tmp_path, monkeypatch, command):
+    """An index found in another registered project is updated there, not copied to the cwd."""
+    home = tmp_path / "home"
+    monkeypatch.setattr(Path, "home", lambda: home)
+    project = tmp_path / "project"
+    docs_root = project / "docs"
+    docs_root.mkdir(parents=True)
+    (docs_root / "a.md").write_text("first note", encoding="utf-8")
+    index_dir = project / ".leann" / "indexes" / "notes"
+    index_dir.mkdir(parents=True)
+    (index_dir / "documents.leann.meta.json").write_text(
+        json.dumps({"backend_name": "hnsw"}), encoding="utf-8"
+    )
+    (index_dir / "sync_roots.json").write_text(
+        json.dumps({"directories": [str(docs_root)], "ignore_patterns": ["**/.*"]}),
+        encoding="utf-8",
+    )
+    register_project_directory(project)
+    elsewhere = tmp_path / "elsewhere"
+    elsewhere.mkdir()
+    monkeypatch.chdir(elsewhere)
+
+    cli = LeannCLI()
+    built: list[Path] = []
+
+    async def fake_build_index(args):
+        built.append(Path(cli.get_index_path(args.index_name)).parent)
+        cli.register_project_dir()
+
+    monkeypatch.setattr(cli, "build_index", fake_build_index)
+    asyncio.run(cli.run(cli.create_parser().parse_args(command)))
+
+    assert [path.resolve() for path in built] == [index_dir.resolve()]
+    registered = json.loads((home / ".leann" / "projects.json").read_text(encoding="utf-8"))
+    assert registered == [str(project.resolve())]
```

#### Recent Merged Pull Requests:
- **PR #693** (2027-01-02): fix(core): report an index that was updated while a searcher had it open (@masatakashiwagi)
- **PR #692** (2027-01-02): fix(core): declare docx and pptx reader dependencies (@lorenzozanee)
- **PR #689** (2027-01-02): fix(readers): read Chrome history while its database is locked (@NicoBauer1)
- **PR #687** (2027-01-02): fix(cli): load explicit input files independently in load_documents (@ahadkhan9)
- **PR #683** (2027-01-02): fix(settings): use Ollama's default port when OLLAMA_HOST has none (@Adidimble)
- **PR #682** (closed): fix(settings): use Ollama's default port when OLLAMA_HOST has none (@Adidimble)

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

## X. readers): read Chrome history while its database is locked

**RULE**:
When implementing operations in `apps/history_data/history.py`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in StarTrail-org/LEANN. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `05944acb`: readers): read Chrome history while its database is locked. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `apps/history_data/history.py`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
# Optional import: older PyPI builds may not include open_browser_history_snapshot
try:
    from leann.readers import open_browser_history_snapshot
except ImportError:

    def open_browser_history_snapshot(history_db: str | Path) -> sqlite3.Connection:
        return sqlite3.connect(history_db)

            conn = open_browser_history_snapshot(history_db_path)
            conn = open_browser_history_snapshot(history_db_path)
```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
            conn = sqlite3.connect(history_db_path)
            conn = sqlite3.connect(history_db_path)
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `05944acb` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
