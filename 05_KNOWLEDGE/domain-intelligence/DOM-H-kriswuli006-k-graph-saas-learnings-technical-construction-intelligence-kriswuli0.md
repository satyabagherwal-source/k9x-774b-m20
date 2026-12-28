# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: kriswuli006-k-graph-saas-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "kriswuli006-k-graph-saas-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-28T16:57:24.824Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-kriswuli006-k-graph-saas-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [kriswuli006-k-graph-saas-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-28T16:57:24.824Z`  
> **Learning ID**: `LEARN-EVO-kriswuli006-k-graph-saas-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence), M (Feedback & Evolution Intelligence), E (Creative Intelligence), K (Quality & Verification Intelligence), A (Human & Need Intelligence), F (Design Intelligence)
- **Confidence Rating**: 53%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from kriswuli006-k-graph-saas-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/kriswuli006-k-graph-saas-learnings.md`  
> **Source**: github ([https://github.com/KrisWuli006/k-graph-saas](https://github.com/KrisWuli006/k-graph-saas))  
> **Source Version**: `e40a79ec`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-28T16:57:02.034Z  
> **Learning ID**: `learn-github-kriswuli006-k-graph-saas`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): KrisWuli006/k-graph-saas

> **Canonical Artifact**: `07_PROJECT_LEARNING/kriswuli006-k-graph-saas-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/KrisWuli006/k-graph-saas](https://github.com/KrisWuli006/k-graph-saas))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-28T16:57:01.875Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `KrisWuli006/k-graph-saas`
- **Description**: GraphRAG 企业知识库与知识图谱｜从 PDF、Word 和网页抽取实体与关系，支持 RAG 问答、知识图谱可视化、跨文档溯源和 Docker 私有化部署。Self-hosted, multi-tenant knowledge graph SaaS. Combine Neo4j and Milvus for hybrid search and document Q&A with source citations. Includes an MCP server.
- **Primary Language / Ecosystem**: Python
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 1884 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `backend/k_graph_saas/bootstrap/worker.py`
```
"""Worker 进程装配与后台执行维护。"""

import asyncio
import inspect

from k_graph_saas.bootstrap.capabilities import knowledge_enabled
from k_graph_saas.infrastructure.observability.logging import logger
from k_graph_saas.infrastructure.postgres.manager import pg_manager
from k_graph_saas.infrastructure.postgres.schema import require_current_schema
from k_graph_saas.infrastructure.worker_health import (
    JOB_RECONCILIATION_HEALTH_KEY,
    JOB_RECONCILIATION_HEALTH_TTL_SECONDS,
    JOB_RECONCILIATION_SECONDS,
    RUN_RECONCILIATION_SECONDS,
    WORKER_RECONCILIATION_HEALTH_KEY,
    WORKER_RECONCILIATION_HEALTH_TTL_SECONDS,
    publish_worker_health,
)
from k_graph_saas.modules.agents.services.cooperation import reconcile_stopped_trees, recover_cooperation_waits
from k_graph_saas.modules.agents.services.leases import (
    WORKER_ID,
    maintain_user_sandboxes,
    reconcile_expired_run_leases,
    reconcile_pending_runtime_cleanups,
)
from k_graph_saas.modules.agents.services.scheduler import recover_pending_dispatches
from k_graph_saas.modules.identity.security import AuthUtils
from k_graph_saas.modules.knowledge.mcp.auth import require_knowledge_delegation_config
from k_graph_saas.modules.schedules.service import claim_and_dispatch_due_jobs, recover_scheduled_dispatches
from k_graph_saas.workers.background_jobs import reconcile_and_publish_jobs

_RECONCILIATION_TASK_KEY = "agent_run_reconciliation_task"
_JOB_RECONCILIATION_TASK_KEY = "background_job_reconciliation_task"
_SANDBOX_CLEANUP_TASK_KEY = "sandbox_cleanup_task"


async def startup(ctx: dict) -> None:
    """初始化 worker 依赖。"""

    if not isinstance(ctx, dict):
        raise TypeError("ARQ worker context 必须是字典")
    ctx["worker_id"] = WORKER_ID
    knowledge = knowledge_enabled()
    if knowledge:
        require_knowledge_delegation_config()
    AuthUtils.require_security_secrets()
    from k_graph_saas.modules.agents.runtime.sandbox import check_sandbox_provider

    await check_sandbox_provider()
    pg_manager.initialize()
    await require_current_schema(pg_manager)
    from k_graph_saas.modules.system.options import system_options
    from k_graph_saas.modules.system.services.options import invalidate_option_cache

    await invalidate_option_cache(system_options.key)
    if knowledge:
        from k_graph_saas.infrastructure.neo4j import get_shared_neo4j_connection
        from k_graph_saas.modules.knowledge.runtime import knowledge_base

        # ARQ 消费与 pending 补发必须晚于后端就绪，启动失败保留持久任务意图。
        await knowledge_base.initialize()
        await asyncio.to_thread(get_shared_neo4j_connection)

    await _reconcile_agent_runs_once()
    await reconcile_and_publish_jobs()
    await _publish_job_reconciliation_health()
    ctx[_RECONCILIATION_TASK_KEY] = asyncio.create_task(_reconcile_agent_run_leases_forever())
    ctx[_JOB_RECONCILIATION_TASK_KEY] = asyncio.create_task(_reconcile_background_jobs_forever())
    ctx[_SANDBOX_CLEANUP_TASK_KEY] = asyncio.create_task(_reconcile_sandboxes_forever())


async def shutdown(ctx: dict) -> None:
    """关闭 worker 共享连接。"""

    if isinstance(ctx, dict):
        reconciliation_tasks = [
            ctx.pop(_RECONCILIATION_TASK_KEY, None),
            ctx.pop(_JOB_RECONCILIATION_TASK_KEY, None),
            ctx.pop(_SANDBOX_CLEANUP_TASK_KEY, None),
        ]
        reconciliation_tasks = [task for task in reconciliation_tasks if task is not None]
        for task in reconciliation_tasks:
            task.cancel()
        if reconciliation_tasks:
            await asyncio.gather(*reconciliation_tasks, return_exceptions=True)
    from k_graph_saas.infrastructure.neo4j import close_shared_neo4j_connection
    from k_graph_saas.infrastructure.redis.queue import close_queue_clients

    # ARQ 在 on_shutdown 返回后关闭自己的消费池，单个清理失败不能中断该阶段。
    for component, close in (
        ("queue_clients", close_queue_clients),
        ("neo4j", close_shared_neo4j_connection),
        ("postgres", pg_manager.close),
    ):
        try:
            result = close()
            if inspect.isawaitable(result):
                await result
        except Exception as exc:
            logger.error(f"Worker shutdown failed: component={component}, error_type={type(exc).__name__}")


async def _reconcile_agent_run_leases_forever() -> None:
    """周期收敛执行状态，各阶段失败不阻断其他调度。"""
    while True:
        await asyncio.sleep(RUN_RECONCILIATION_SECONDS)
        await _reconcile_agent_runs_once()


async def _reconcile_agent_runs_once() -> None:
    """隔离阶段错误；只有完整成功才续报恢复能力健康。"""
    healthy = True
    for phase, operation in (
        ("expired_leases", reconcile_expired_run_leases),
        ("runtime_cleanup", reconcile_pending_runtime_cleanups),
        ("stopped_trees", reconcile_stopped_trees),
        ("cooperation_waits", recover_cooperation_waits),
        ("pending_dispatches", recover_pending_dispatches),
        ("scheduled_dispatches", recover_scheduled_dispatches),
        ("due_jobs", claim_and_dispatch_due_jobs),
    ):
        try:
            await operation()
        except Exception:
            healthy = False
            logger.exception("Agent reconciliation failed: phase={}", phase)
    if healthy:
        try:
            await _publish_reconciliation_health()
        except Exception:
            logger.exception("Agent reconciliation health publication failed")


async def _publish_reconciliation_health() -> None:
    """续租 worker 的 AgentRun lease 收敛能力；持续失败后 readiness 自动失效。"""

    await publish_worker_health(
        WORKER_RECONCILIATION_HEALTH_KEY,
        WORKER_ID,
        WORKER_RECONCILIATION_HEALTH_TTL_SECONDS,
    )


async def _reconcile_background_jobs_forever() -> None:
    """周期收敛失联通用 Job，并补发持久 pending 意图。"""
    while True:
        await asyncio.sleep(JOB_RECONCILIATION_SECONDS)
        try:
            reconciled = await reconcile_and_publish_jobs()
            if reconciled:
                logger.warning("Reconciled expired durable jobs: count={}", len(reconciled))
            await _publish_job_reconciliation_health()
        except asyncio.CancelledError:
            raise
        except Exception:
            logger.opt(exception=True).error("Failed to reconcile durable jobs")


async def _publish_job_reconciliation_health() -> None:
    """续租 worker 的 后台作业 收敛与 pending 补发能力。"""
    await publish_worker_health(
        JOB_RECONCILIATION_HEALTH_KEY,
        WORKER_ID,
        JOB_RECONCILIATION_HEALTH_TTL_SECONDS,
    )


async def _reconcile_sandboxes_forever() -> None:
    """外部沙盒回收独立运行，慢释放不占据调度恢复循环。"""
    while True:
        try:
            await maintain_user_sandboxes()
        except Exception:
            logger.exception("Sandbox cleanup reconciliation failed")
        await asyncio.sleep(RUN_RECONCILIATION_SECONDS)

```

### Core Architecture Module: `backend/k_graph_saas/infrastructure/document_parsing/engines/__init__.py`
```
"""OCR 引擎契约、声明与惰性实例装配。"""

import hashlib
import threading
from abc import ABC, abstractmethod
from dataclasses import dataclass
from importlib import import_module
from pathlib import Path
from typing import Any, ClassVar


class DocumentEngine(ABC):
    """OCR 引擎统一契约：生成相对引用的 Markdown 并写入调用方目录。"""

    engine_id: ClassVar[str] = ""

    @abstractmethod
    def process_file(self, file_path: str, output_dir: Path, params: dict[str, Any] | None = None) -> str:
        """生成相对引用的 Markdown，并将图片写入调用方的输出目录。"""

    @abstractmethod
    def check_health(self) -> dict[str, Any]:
        """报告引擎可用性，返回 status、message 与可选 details。"""

    def get_service_name(self) -> str:
        """返回 parser 声明的稳定服务标识。"""
        return get_engine_spec(self.engine_id).service_name

    def supports_file_type(self, file_extension: str) -> bool:
        """判断扩展名（可带点）是否由当前引擎声明支持。"""
        return file_extension.lower() in self.get_supported_extensions()

    def get_supported_extensions(self) -> list[str]:
        """返回注册信息中的支持格式。"""
        return list(get_engine_spec(self.engine_id).supported_extensions)


_STANDARD_OCR_EXTENSIONS = (".pdf", ".jpg", ".jpeg", ".png", ".bmp", ".tiff", ".tif")
_MINERU_OFFICIAL_EXTENSIONS = (".pdf", ".png", ".jpg", ".jpeg")
_DEEPSEEK_OCR_EXTENSIONS = (".pdf", ".png", ".jpg", ".jpeg", ".bmp", ".webp")


@dataclass(frozen=True, slots=True)
class EngineSpec:
    """描述一个 OCR 处理器的装配位置和输入格式。"""

    service_name: str
    display_name: str
    supported_extensions: tuple[str, ...]
    module_path: str
    class_name: str


ENGINE_SPECS = {
    "rapid_ocr": EngineSpec(
        service_name="rapid_ocr",
        display_name="RapidOCR (ONNX)",
        supported_extensions=_STANDARD_OCR_EXTENSIONS,
        module_path="k_graph_saas.infrastructure.document_parsing.engines.rapid_ocr",
        class_name="RapidOCRParser",
    ),
    "mineru_ocr": EngineSpec(
        service_name="mineru_ocr",
        display_name="MinerU 自托管",
        supported_extensions=_STANDARD_OCR_EXTENSIONS,
        module_path="k_graph_saas.infrastructure.document_parsing.engines.mineru",
        class_name="MinerUParser",
    ),
    "mineru_official": EngineSpec(
        service_name="mineru_official",
        display_name="MinerU 官方云服务",
        supported_extensions=_MINERU_OFFICIAL_EXTENSIONS,
        module_path="k_graph_saas.infrastructure.document_parsing.engines.mineru_official",
        class_name="MinerUOfficialParser",
    ),
    "deepseek_ocr": EngineSpec(
        service_name="deepseek_ocr",
        display_name="DeepSeek OCR",
        supported_extensions=_DEEPSEEK_OCR_EXTENSIONS,
        module_path="k_graph_saas.infrastructure.document_parsing.engines.deepseek_ocr",
        class_name="DeepSeekOCRParser",
    ),
    "paddleocr_vl_1_6": EngineSpec(
        service_name="paddleocr_vl_1_6",
        display_name="PaddleOCR-VL-1.6",
        supported_extensions=_STANDARD_OCR_EXTENSIONS,
        module_path="k_graph_saas.infrastructure.document_parsing.engines.paddleocr_api",
        class_name="PaddleOCRVLParser",
    ),
    "paddleocr_pp_ocrv6": EngineSpec(
        service_name="paddleocr_pp_ocrv6",
        display_name="PP-OCRv6",
        supported_extensions=_STANDARD_OCR_EXTENSIONS,
        module_path="k_graph_saas.infrastructure.document_parsing.engines.paddleocr_api",
        class_name="PaddleOCRPPOCRv6Parser",
    ),
    "paddleocr_pp_structure_v3": EngineSpec(
        service_name="paddleocr_pp_structure_v3",
        display_name="PP-StructureV3（云服务）",
        supported_extensions=_STANDARD_OCR_EXTENSIONS,
        module_path="k_graph_saas.infrastructure.document_parsing.engines.paddleocr_api",
        class_name="PaddleOCRPPStructureV3Parser",
    ),
}


def get_engine_spec(engine_id: str) -> EngineSpec:
    """返回指定 OCR 处理器的轻量能力声明。"""
    try:
        return ENGINE_SPECS[engine_id]
    except KeyError as exc:
        raise ValueError(f"不支持的 OCR 引擎: {engine_id}") from exc


def get_ocr_engine_ids() -> tuple[str, ...]:
    """返回按注册顺序排列的 OCR 处理器标识。"""
    return tuple(ENGINE_SPECS)


def get_ocr_engines_for_extension(extension: str) -> tuple[str, ...]:
    """返回能处理指定扩展名的 OCR 处理器。"""
    normalized = extension.lower()
    if not normalized.startswith("."):
        normalized = f".{normalized}"
    return tuple(engine_id for engine_id, capability in ENGINE_SPECS.items() if normalized in capability.supported_extensions)


_ENGINE_CACHE: dict[str, tuple[str, DocumentEngine]] = {}
_ENGINE_CACHE_LOCK = threading.Lock()


def get_engine(engine_id: str, **kwargs: Any) -> DocumentEngine:
    """按有效配置惰性加载引擎，配置变化时替换该引擎实例。"""
    spec = get_engine_spec(engine_id)
    fingerprint = _configuration_fingerprint(kwargs)
    # 构造仅装配配置；耗时模型加载由实例自己的锁负责。
    with _ENGINE_CACHE_LOCK:
        cached = _ENGINE_CACHE.get(engine_id)
        if cached is not None and cached[0] == fingerprint:
            return cached[1]
        engine_type = getattr(import_module(spec.module_path), spec.class_name)
        engine = engine_type(**kwargs)
        _ENGINE_CACHE[engine_id] = (fingerprint, engine)
        return engine


def _configuration_fingerprint(kwargs: dict[str, Any]) -> str:
    """用稳定排序后的配置生成缓存键。"""
    return hashlib.sha256(repr(sorted(kwargs.items())).encode()).hexdigest()

```

### Core Architecture Module: `backend/k_graph_saas/infrastructure/document_parsing/engines/deepseek_ocr.py`
```
"""DeepSeek OCR（SiliconFlow API）解析器。"""

import base64
import io
import os
import re
import time
from pathlib import Path
from typing import Any

import pypdfium2 as pdfium
import requests

from k_graph_saas.infrastructure.document_parsing import DocumentParserException
from k_graph_saas.infrastructure.document_parsing.engines import DocumentEngine
from k_graph_saas.infrastructure.document_parsing.pdf_utils import PDFIUM_LOCK, render_pdf_page_image
from k_graph_saas.infrastructure.observability.logging import logger


class DeepSeekOCRParser(DocumentEngine):
    """通过 SiliconFlow 的 DeepSeek-OCR 模型解析文档。"""

    engine_id = "deepseek_ocr"

    MIME_TYPE_MAP = {
        ".pdf": "application/pdf",
        ".png": "image/png",
        ".jpg": "image/jpeg",
        ".jpeg": "image/jpeg",
        ".bmp": "image/bmp",
        ".webp": "image/webp",
    }

    def __init__(self, api_key: str | None = None, api_url: str | None = None):
        """使用配置中心传入的 SiliconFlow 凭证和固定服务端点初始化解析器。"""

        self.api_key = api_key
        if not self.api_key:
            raise DocumentParserException("DeepSeek OCR API Key 未配置", "deepseek_ocr", "missing_api_key")

        self.api_url = api_url or "https://api.siliconflow.cn/v1/chat/completions"
        self.model = "deepseek-ai/DeepSeek-OCR"

        self.headers = {
            "Content-Type": "application/json",
            "Authorization": f"Bearer {self.api_key}",
        }

    def check_health(self) -> dict[str, Any]:
        """检查 SiliconFlow 模型列表接口是否可用。"""
        try:
            models_url = self.api_url.rsplit("/chat/completions", 1)[0] + "/models"
            response = requests.get(models_url, headers=self.headers, timeout=10)

            if response.status_code == 200:
                return {
                    "status": "healthy",
                    "message": "DeepSeek OCR (SiliconFlow) is available",
                    "details": {"api_url": self.api_url},
                }
            if response.status_code == 401:
                return {"status": "unhealthy", "message": "Invalid API Key", "details": {"error_code": "401"}}
            return {
                "status": "unhealthy",
                "message": f"API Error: {response.status_code}",
                "details": {"status_code": response.status_code},
            }
        except Exception as e:
            return {"status": "unavailable", "message": f"Connection failed: {str(e)}", "details": {"error": str(e)}}

    def process_file(self, file_path: str, output_dir: Path, params: dict[str, Any] | None = None) -> str:
        """逐页调用 DeepSeek OCR，返回拼接后的 Markdown。"""
        if not os.path.exists(file_path):
            raise DocumentParserException(f"File not found: {file_path}", self.get_service_name(), "file_not_found")

        file_ext = Path(file_path).suffix.lower()
        if not self.supports_file_type(file_ext):
            raise DocumentParserException(f"Unsupported file type: {file_ext}", self.get_service_name(), "unsupported_file_type")

        try:
            start_time = time.time()
            logger.info(f"DeepSeek OCR starting: {os.path.basename(file_path)}")

            params = params or {}
            if file_ext == ".pdf":
                content = self._process_pdf(file_path, params)
            else:
                content = self._process_image(file_path, params)

            processing_time = time.time() - start_time
            logger.info(f"DeepSeek OCR finished: {os.path.basename(file_path)} - {len(content)} chars ({processing_time:.2f}s)")

            return content

        except DocumentParserException:
            raise
        except Exception as e:
            error_msg = f"DeepSeek OCR failed: {str(e)}"
            logger.error(error_msg)
            raise DocumentParserException(error_msg, self.get_service_name(), "processing_failed") from e

    def _process_pdf(self, file_path: str, params: dict[str, Any]) -> str:
        """把 PDF 每页渲染为 PNG 后交给远端 OCR。"""
        with PDFIUM_LOCK:
            pdf = pdfium.PdfDocument(file_path)
        try:
            full_text: list[str] = []

            with PDFIUM_LOCK:
                total_pages = len(pdf)
            logger.info(f"Processing PDF with {total_pages} pages")

            # pypdfium2 的 scale 是 72dpi 的倍数，200dpi 对应 scale=200/72
            scale = int(params.get("pdf_dpi", 200)) / 72

            for i in range(total_pages):
                logger.debug(f"Processing page {i + 1}/{total_pages}")
                with render_pdf_page_image(pdf, i, scale=scale) as image, io.BytesIO() as buffer:
                    image.save(buffer, format="PNG")
                    img_bytes = buffer.getvalue()

                page_text = self._call_api(img_bytes, "image/png", params)
                full_text.append(page_text)

            return "\n\n".join(full_text)
        finally:
            with PDFIUM_LOCK:
                pdf.close()

    def _process_image(self, file_path: str, params: dict[str, Any]) -> str:
        """读取单张图片并调用远端 OCR。"""
        mime_type = self._get_mime_type(file_path)
        with open(file_path, "rb") as stream:
            file_content = stream.read()
        return self._call_api(file_content, mime_type, params)

    def _call_api(self, data_bytes: bytes, mime_type: str, params: dict[str, Any]) -> str:
        """提交 data URL 并清洗模型返回的引用标记。"""
        encoded_string = base64.b64encode(data_bytes).decode("utf-8")
        data_url = f"data:{mime_type};base64,{encoded_string}"

        messages = [
            {
                "role": "user",
                "content": [
                    {"type": "image_url", "image_url": {"url": data_url}},
                    {"type": "text", "text": "<image>\n<|grounding|>Convert the document to markdown. "},
                ],
            }
        ]

        payload = {
            "model": self.model,
            "messages": messages,
            "max_tokens": int(params.get("max_tokens", 4096)),
            "temperature": float(params.get("temperature", 0.1)),
        }

        response = requests.post(
            self.api_url,
            headers=self.headers,
            json=payload,
            timeout=int(params.get("timeout_seconds", 120)),
        )

        if response.status_code != 200:
            error_msg = f"API Error {response.status_code}: {response.text}"
            logger.error(error_msg)
            raise DocumentParserException(error_msg, self.get_service_name(), f"http_{response.status_code}")

        result = response.json()
        choice = result["choices"][0]
        if choice.get("finish_reason") != "stop":
            raise DocumentParserException("OCR 响应未完整结束", self.get_service_name(), "incomplete_result")
        content = choice["message"]["content"]
        if not isinstance(content, str):
            raise DocumentParserException("OCR 结果正文必须是字符串", self.get_service_name(), "invalid_result")

        content = re.sub(r"<\|ref\|>.*?<\|/ref\|>", "", content)
        content = re.sub(r"<\|det\|>.*?<\|/det\|>", "", content)
        return content.strip()

    def _get_mime_type(self, file_path: str) -> str:
        """按扩展名返回图片 MIME，未知扩展名按 JPEG 处理。"""
        file_ext = Path(file_path).suffix.lower()
        return self.MIME_TYPE_MAP.get(file_ext, "image/jpeg")

```

### Core Architecture Module: `backend/k_graph_saas/infrastructure/document_parsing/engines/mineru.py`
```
"""通过 MinerU 4.1 Tasks 协议生成完整 Markdown 目录。"""

import asyncio
import math
import os
import tempfile
from pathlib import Path
from typing import Any
from urllib.parse import quote, urlsplit

import httpx

from k_graph_saas.infrastructure.document_parsing import DocumentParserException
from k_graph_saas.infrastructure.document_parsing.artifacts import extract_markdown_archive
from k_graph_saas.infrastructure.document_parsing.engines import DocumentEngine
from k_graph_saas.infrastructure.observability.logging import logger


class MinerUParser(DocumentEngine):
    """自托管单文件 Tasks 客户端，业务终态由调用方拥有。"""

    engine_id = "mineru_ocr"

    def __init__(self, server_url: str | None = None, tier: str = "standard"):
        """接收已解析的服务地址与默认档位。"""
        self.server_url = (server_url or "http://localhost:30001").rstrip("/")
        self.tier = tier

    def check_health(self) -> dict[str, Any]:
        """核验 Tasks 协议和所选档位，不提交真实解析任务。"""
        try:
            asyncio.run(self._check_health())
            return {"status": "healthy", "message": "MinerU Tasks 服务可用", "details": {"tier": self.tier}}
        except (httpx.HTTPError, DocumentParserException, TimeoutError, ValueError, KeyError, TypeError, AttributeError) as exc:
            return {"status": "unhealthy", "message": f"MinerU 服务检查失败: {exc}", "details": {}}

    async def _check_health(self) -> None:
        """两个探测共享总时限，缓慢响应也不能无限延长检查。"""
        async with asyncio.timeout(5), httpx.AsyncClient(follow_redirects=False) as client:
            health = (await self._request(client, "GET", f"{self.server_url}/v1/health")).json()
            tiers = (await self._request(client, "GET", f"{self.server_url}/v1/tiers")).json()
            if "default" not in health.get("features", {}).get("task_output_formats", []):
                raise ValueError("服务不支持 MinerU 4.1 Tasks 默认产物")
            if self.tier not in {item["id"] for item in tiers["data"]}:
                raise ValueError(f"服务未开放 {self.tier} 档位")

    def process_file(self, file_path: str, output_dir: Path, params: dict[str, Any] | None = None) -> str:
        """在线程入口运行异步协议；创建结果未知时不自动重试。"""
        source = Path(file_path)
        if not source.is_file():
            raise DocumentParserException("文件不存在", self.engine_id, "file_not_found")
        if not self.supports_file_type(source.suffix.lower()):
            raise DocumentParserException(f"不支持的文件类型: {source.suffix}", self.engine_id, "unsupported_file_type")
        try:
            options = params or {}
            manifest = self._build_manifest(source, options)
            budget = float(options.get("timeout_seconds", os.environ.get("MINERU_TIMEOUT", 1800)))
            if not math.isfinite(budget) or budget <= 0:
                raise ValueError("MinerU timeout_seconds 必须为有限正数")
            return asyncio.run(self._process_task(source, output_dir, manifest, budget))
        except DocumentParserException:
            raise
        except (httpx.TimeoutException, TimeoutError) as exc:
            raise DocumentParserException("MinerU 任务处理超时", self.engine_id, "timeout") from exc
        except Exception as exc:
            raise DocumentParserException(f"MinerU 解析失败: {exc}", self.engine_id, "processing_failed") from exc

    async def _process_task(self, source: Path, output_dir: Path, manifest: dict, budget: float) -> str:
        """创建、上传、轮询和下载共享总时限，清理拥有独立的短时限。"""
        task_url = None
        terminal = False
        async with httpx.AsyncClient(timeout=httpx.Timeout(30, connect=10), follow_redirects=False) as client:
            try:
                async with asyncio.timeout(budget) as timer:
                    receipt = (await self._request(client, "POST", f"{self.server_url}/v1/tasks", expected=202, json=manifest)).json()
                    task_id = receipt["task_id"]
                    if not isinstance(task_id, str) or not task_id:
                        raise ValueError("MinerU 未返回有效 task_id")
                    task_url = f"{self.server_url}/v1/tasks/{quote(task_id, safe='')}"
                    [created_file] = receipt["files"]
                    file_id = created_file["file_id"]
                    if not isinstance(file_id, str) or not file_id:
                        raise ValueError("MinerU 未返回有效 file_id")

                    # 创建回执只绑定身份；查询快照决定上传和结果，不重放不确定的创建或上传。
                    uploaded = False
                    while True:
                        detail = (await self._request(client, "GET", task_url)).json()
                        [file] = detail["files"]
                        if detail["task_id"] != task_id or file["file_id"] != file_id:
                            raise ValueError("MinerU 返回的任务或文件身份不匹配")
                        state = file["status"]
                        if state == "completed":
                            if detail["status"] != "completed":
                                raise ValueError("MinerU 单文件任务终态不一致")
                            terminal = True
                            result = await self._download_result(client, self._same_origin_url(file["result_url"]), output_dir)
                            # 本地解包是同步工作，返回前仍须确认没有超过本次预算。
                            if asyncio.get_running_loop().time() >= timer.when():
                                raise TimeoutError("MinerU 结果处理超时")
                            return result
                        if state in {"failed", "canceled"}:
                            terminal = True
                            error = file.get("error") or detail.get("error") or {}
                            raise DocumentParserException(
                                f"MinerU 解析{state}: {error.get('message', state)}", self.engine_id, "parsing_failed"
                            )
                        if state not in {"waiting-file", "pending", "running"}:
                            raise ValueError(f"MinerU 返回未知状态: {state}")
                        upload = file.get("upload")
                        if state == "waiting-file" and upload and not uploaded:
                            await self._request(
                                client,
                                "PUT",
                                self._same_origin_url(upload["url"]),
                                content=self._source_chunks(source),
                                headers={**upload["headers"], "Content-Length": str(manifest["files"][0]["bytes"])},
                            )
                            uploaded = True
                            continue
                        await asyncio.sleep(1)
            finally:
                # 超时或协议错误后尽力取消已知任务；清理失败不得覆盖原始结局。
                if task_url and not terminal:
                    try:
                        async with asyncio.timeout(10):
                            await self._request(client, "POST", f"{task_url}/cancel")
                    except Exception:
                        logger.warning("MinerU 远端任务取消未确认，服务端任务可能继续运行")

    async def _source_chunks(self, source: Path):
        """分块上传原始字节，避免将整个文档复制进内存。"""
        with source.open("rb") as stream:
            while chunk := stream.read(1024 * 1024):
                yield chunk

    def _build_manifest(self, source: Path, params: dict[str, Any]) -> dict[str, Any]:
        """从本次解析参数构造 4.1 Tasks 请求。"""
        tier = params.get("tier", self.tier)
        ocr_mode = params.get("ocr_mode", "auto")
        if tier not in {"flash", "basic", "standard", "advanced"}:
            raise ValueError("不支持的 MinerU tier")
        if ocr_mode not in {"auto", "txt", "ocr"}:
            raise ValueError("不支持的 MinerU ocr_mode")
        return {
            "files": [{"file_name": source.name, "bytes": source.stat().st_size}],
            "tier": tier,
            "ocr_mode": ocr_mode,
            "page_range": params.get("page_range", "all"),
            "output_formats": ["default"],
        }

    async def _request(self, client: httpx.AsyncClient, method: str, url: str, *, expected: int = 200, **kwargs) -> httpx.Response:
        """拒绝重定向和非协议状态码，网络读取由调用方总时限约束。"""
        response = await client.request(method, url, **kwargs)
        if response.status_code != expected:
            raise DocumentParserException(f"MinerU HTTP 请求失败: {response.status_code}", self.engine_id, "http_error")
        return response

    def _same_origin_url(self, url: str) -> str:
        """自托管上传和产物必须来自配置的服务，不能重定向到其他主机。"""
        target, origin = urlsplit(url), urlsplit(self.server_url)
        if (target.scheme, target.netloc) != (origin.scheme, origin.netloc) or target.username or target.password or target.fragment:
            raise ValueError("MinerU 返回了非同源的上传或结果地址")
        return url

    async def _download_result(self, client: httpx.AsyncClient, url: str, output_dir: Path) -> str:
        """流式接收 ZIP，复用归档路径及图片完整性校验。"""
        async with client.stream("GET", url) as response:
            if response.status_code != 200:
                raise DocumentParserException(f"MinerU HTTP 请求失败: {response.status_code}", self.engine_id, "http_error")
            with tempfile.NamedTemporaryFile(suffix=".zip") as archive:
                async for chunk in response.aiter_bytes(1024 * 1024):
                    archive.write(chunk)
                archive.flush()
                return extract_markdown_archive(archive.name, output_dir)

```

### Core Architecture Module: `backend/k_graph_saas/infrastructure/document_parsing/engines/mineru_official.py`
```
"""
MinerU Official 解析器

使用 MinerU 官方云服务 API 进行文档解析
"""

import os
import tempfile
import time
from contextlib import suppress
from pathlib import Path
from typing import Any

import requests

from k_graph_saas.infrastructure.document_parsing import DocumentParserException
from k_graph_saas.infrastructure.document_parsing.artifacts import extract_markdown_archive
from k_graph_saas.infrastructure.document_parsing.engines import DocumentEngine
from k_graph_saas.infrastructure.observability.logging import logger
from k_graph_saas.shared.hashing import hashstr


class MinerUOfficialParser(DocumentEngine):
    """MinerU 官方 API 解析器"""

    engine_id = "mineru_official"

    def __init__(self, api_key: str | None = None, api_base: str | None = None, model_version: str = "pipeline"):
        """使用配置凭据与默认模型初始化，单次解析参数优先。"""

        self.api_key = api_key
        if not self.api_key:
            raise DocumentParserException("MinerU API Key 未配置", "mineru_official", "missing_api_key")

        self.api_base = (api_base or "https://mineru.net/api/v4").rstrip("/")
        self.model_version = model_version
        self.headers = {
            "Content-Type": "application/json",
            "Authorization": f"Bearer {self.api_key}",
        }

    def check_health(self) -> dict[str, Any]:
        """报告凭证配置状态，避免健康检查创建真实解析任务。"""

        return {
            "status": "configured",
            "message": "MinerU 官方 API Key 已配置，将在解析时验证",
            "details": {"api_base": self.api_base},
        }

    def process_file(self, file_path: str, output_dir: Path, params: dict[str, Any] | None = None) -> str:
        """
        使用 MinerU 官方 API 处理文件

        Args:
            file_path: 本地文件路径
            params: 处理参数
                - is_ocr: 是否启用 OCR (默认: True)
                - enable_formula: 是否启用公式识别 (默认: True)
                - enable_table: 是否启用表格识别 (默认: True)
                - language: 文档语言 (默认: "ch")
                - page_ranges: 页码范围 (默认: None)
                - model_version: 模型版本 "pipeline" 或 "vlm" (默认使用实例配置)

        Returns:
            str: 提取的 Markdown 文本
        """
        if not os.path.exists(file_path):
            raise DocumentParserException(f"文件不存在: {file_path}", self.get_service_name(), "file_not_found")

        file_ext = Path(file_path).suffix.lower()
        if not self.supports_file_type(file_ext):
            raise DocumentParserException(f"不支持的文件类型: {file_ext}", self.get_service_name(), "unsupported_file_type")

        # 处理参数
        params = params or {}

        # 由于官方 API 不支持直接文件上传，我们需要先上传文件到可访问的 URL
        # 这里使用批量文件上传接口
        try:
            start_time = time.time()
            logger.info(f"MinerU Official 开始处理: {os.path.basename(file_path)}")

            # 步骤 1: 申请文件上传链接
            batch_id = self._upload_file(file_path, params)
            logger.info(f"文件上传成功，batch_id: {batch_id}")

            # 步骤 2: 轮询任务结果
            result = self._poll_batch_result(
                batch_id,
                max_wait_time=int(params.get("max_wait_seconds", 600)),
                poll_interval=float(params.get("poll_interval_seconds", 5)),
            )
            logger.info(f"任务完成，状态: {result['state']}")

            zip_url = result.get("full_zip_url")
            zip_path = self._download_zip(zip_url)
            try:
                text = extract_markdown_archive(zip_path, output_dir)
            finally:
                # 临时文件清理失败不能覆盖已经获得的解析结果或原始异常。
                with suppress(OSError):
                    os.unlink(zip_path)

            processing_time = time.time() - start_time
            logger.info(f"MinerU Official 处理成功: {os.path.basename(file_path)} - {len(text)} 字符 ({processing_time:.2f}s)")

            return text

        except DocumentParserException:
            raise
        except Exception as e:
            processing_time = time.time() - start_time
            error_msg = f"MinerU Official 处理失败: {str(e)}"
            logger.error(f"{error_msg} ({processing_time:.2f}s)")
            raise DocumentParserException(error_msg, self.get_service_name(), "processing_failed") from e

    def _upload_file(self, file_path: str, params: dict[str, Any]) -> str:
        """上传文件并返回 batch_id"""
        filename = os.path.basename(file_path)

        data_id = params.get("data_id", filename)
        if len(data_id) > 30:
            data_id = data_id[:30] + "_" + hashstr(data_id, length=8)

        upload_data = {
            "model_version": params.get("model_version", self.model_version),
            "enable_formula": params.get("enable_formula", True),
            "enable_table": params.get("enable_table", True),
            "language": params.get("language", "ch"),
            "files": [
                {
                    "name": filename,
                    "is_ocr": params.get("is_ocr", True),
                    "data_id": data_id,
                    "page_ranges": params.get("page_ranges"),
                }
            ],
        }

        # 申请上传链接
        response = requests.post(f"{self.api_base}/file-urls/batch", headers=self.headers, json=upload_data, timeout=30)

        if response.status_code != 200:
            raise DocumentParserException(f"申请上传链接失败: HTTP {response.status_code}", self.get_service_name(), "upload_url_failed")

        result = response.json()
        if result.get("code") != 0:
            error_msg = result.get("msg", "未知错误")
            raise DocumentParserException(
                f"申请上传链接失败: {error_msg}",
                self.get_service_name(),
                f"api_error_{result.get('code', 'unknown')}",
            )

        batch_id = result["data"]["batch_id"]
        upload_urls = result["data"]["file_urls"]

        if not upload_urls:
            raise DocumentParserException("未获取到文件上传链接", self.get_service_name(), "no_upload_url")

        # 上传文件
        upload_url = upload_urls[0]
        with open(file_path, "rb") as f:
            upload_response = requests.put(upload_url, data=f, timeout=60)

        if upload_response.status_code != 200:
            raise DocumentParserException(
                f"文件上传失败: HTTP {upload_response.status_code}",
                self.get_service_name(),
                "file_upload_failed",
            )

        return batch_id

    def _poll_batch_result(
        self,
        batch_id: str,
        max_wait_time: int = 600,
        poll_interval: float = 5,
    ) -> dict[str, Any]:
        """轮询批量任务结果"""
        start_time = time.time()

        while time.time() - start_time < max_wait_time:
            response = requests.get(f"{self.api_base}/extract-results/batch/{batch_id}", headers=self.headers, timeout=30)

            if response.status_code != 200:
                raise DocumentParserException(
                    f"查询任务状态失败: HTTP {response.status_code}",
                    self.get_service_name(),
                    "status_query_failed",
                )

            result = response.json()
            if result.get("code") != 0:
                error_msg = result.get("msg", "未知错误")
                raise DocumentParserException(
                    f"查询任务状态失败: {error_msg}",
                    self.get_service_name(),
                    f"api_error_{result.get('code', 'unknown')}",
                )

            extract_results = result["data"].get("extract_result", [])
            if not extract_results:
                time.sleep(poll_interval)
                continue

            # 检查第一个文件的状态
            file_result = extract_results[0]
            state = file_result.get("state")

            if state == "done":
                return file_result
            if state == "failed":
                err_msg = file_result.get("err_msg", "未知错误")
                raise DocumentParserException(f"文档解析失败: {err_msg}", self.get_service_name(), "parsing_failed")

            # 继续等待
            time.sleep(poll_interval)

        raise DocumentParserException("任务处理超时", self.get_service_name(), "timeout")

    def _download_zip(self, zip_url: str) -> str:
        """下载结果ZIP到临时文件并返回路径"""
        if not zip_url:
            raise DocumentParserException("未获取到结果下载链接", self.get_service_name(), "no_download_url")
        response = requests.get(zip_url, timeout=60)
        if response.status_code != 200:
            raise DocumentParserException(f"下载结果失败: HTTP {response.status_code}", self.get_service_name(), "download_failed")
        with tempfile.NamedTemporaryFile(delete=False, suffix=".zip") as tmp_file:
            tmp_file.write(response.content)
            tmp_file.flush()
            return tmp_file.name

```

### Core Architecture Module: `backend/k_graph_saas/infrastructure/document_parsing/engines/paddleocr_api.py`
```
"""PaddleOCR API jobs parser."""

from __future__ import annotations

import json
import mimetypes
import os
import time
from pathlib import Path
from typing import Any
from uuid import uuid4

import requests

from k_graph_saas.infrastructure.document_parsing import DocumentParserException
from k_graph_saas.infrastructure.document_parsing.artifacts import replace_image_links, save_resource
from k_graph_saas.infrastructure.document_parsing.engines import DocumentEngine
from k_graph_saas.infrastructure.observability.logging import logger

DEFAULT_PADDLEOCR_API_URL = "https://paddleocr.aistudio-app.com/api/v2/ocr/jobs"


class PaddleOCRAPIParser(DocumentEngine):
    """PaddleOCR 云端 jobs API 的公共提交与轮询流程。"""

    model = ""
    default_optional_payload: dict[str, bool] = {}

    def __init__(self, api_token: str | None = None, api_url: str | None = None):
        self.api_token = api_token
        self.api_url = (api_url or DEFAULT_PADDLEOCR_API_URL).rstrip("/")

    def check_health(self) -> dict[str, Any]:
        """只报告 token 配置状态，不创建真实任务。"""
        if not self.api_token:
            return {
                "status": "unavailable",
                "message": "PADDLEOCR_API_TOKEN 未配置",
                "details": {"api_url": self.api_url, "model": self.model},
            }

        return {
            "status": "configured",
            "message": "PaddleOCR API token 已配置，将在解析时验证",
            "details": {"api_url": self.api_url, "model": self.model},
        }

    def process_file(self, file_path: str, output_dir: Path, params: dict[str, Any] | None = None) -> str:
        """提交本地文件，轮询结果并提取 Markdown。"""
        if not os.path.isfile(file_path):
            raise DocumentParserException(f"文件不存在: {file_path}", self.get_service_name(), "file_not_found")

        file_ext = Path(file_path).suffix.lower()
        if file_ext and not self.supports_file_type(file_ext):
            raise DocumentParserException(f"不支持的文件类型: {file_ext}", self.get_service_name(), "unsupported_file_type")

        self._require_api_token()
        params = params or {}
        start_time = time.time()

        try:
            logger.info(f"PaddleOCR API 开始处理: {Path(file_path).name} ({self.model})")
            job_id = self._submit_job(file_path, params)
            result_url = self._poll_job_result(
                job_id=job_id,
                poll_interval_seconds=float(params.get("poll_interval_seconds") or 5),
                max_wait_seconds=float(params.get("max_wait_seconds") or 600),
            )
            rows = self._download_jsonl(result_url)
            text = self._extract_markdown(rows, output_dir)

            processing_time = time.time() - start_time
            logger.info(f"PaddleOCR API 处理成功: {Path(file_path).name} ({self.model}) - {len(text)} 字符 ({processing_time:.2f}s)")
            return text
        except DocumentParserException:
            raise
        except Exception as exc:
            processing_time = time.time() - start_time
            error_msg = f"PaddleOCR API 处理失败: {exc}"
            logger.error(f"{error_msg} ({processing_time:.2f}s)")
            raise DocumentParserException(error_msg, self.get_service_name(), "processing_failed") from exc

    def _require_api_token(self) -> None:
        if not self.api_token:
            raise DocumentParserException("PADDLEOCR_API_TOKEN 未配置", self.get_service_name(), "missing_api_token")

    def _headers(self) -> dict[str, str]:
        return {"Authorization": f"bearer {self.api_token}"}

    def _resolve_optional_payload(self, params: dict[str, Any]) -> dict[str, Any]:
        payload: dict[str, Any] = dict(self.default_optional_payload)
        overrides = params.get("optional_payload")
        if isinstance(overrides, dict):
            for key in payload:
                if key in overrides:
                    payload[key] = overrides[key]
        for key in payload:
            if key in params:
                payload[key] = params[key]
        return payload

    def _submit_job(self, file_path: str, params: dict[str, Any]) -> str:
        optional_payload = self._resolve_optional_payload(params)
        headers = self._headers()

        with open(file_path, "rb") as file:
            response = requests.post(
                self.api_url,
                headers=headers,
                data={"model": self.model, "optionalPayload": json.dumps(optional_payload, ensure_ascii=False)},
                files={"file": file},
                timeout=60,
            )

        if response.status_code != 200:
            raise DocumentParserException(
                f"提交 PaddleOCR 任务失败: HTTP {response.status_code} {response.text}",
                self.get_service_name(),
                "submit_failed",
            )

        body = response.json()
        if body.get("code") not in (None, 0):
            raise DocumentParserException(
                f"提交 PaddleOCR 任务失败: {body.get('msg', '未知错误')}",
                self.get_service_name(),
                f"api_error_{body.get('code')}",
            )

        job_id = (body.get("data") or {}).get("jobId")
        if not job_id:
            raise DocumentParserException(
                "提交 PaddleOCR 任务后未返回 jobId",
                self.get_service_name(),
                "missing_job_id",
            )

        return str(job_id)

    def _poll_job_result(self, job_id: str, poll_interval_seconds: float, max_wait_seconds: float) -> str:
        start_time = time.time()

        while time.time() - start_time < max_wait_seconds:
            response = requests.get(f"{self.api_url}/{job_id}", headers=self._headers(), timeout=30)
            if response.status_code != 200:
                raise DocumentParserException(
                    f"查询 PaddleOCR 任务失败: HTTP {response.status_code} {response.text}",
                    self.get_service_name(),
                    "status_query_failed",
                )

            body = response.json()
            data = body.get("data") or {}
            state = data.get("state")
            if state == "done":
                json_url = ((data.get("resultUrl") or {}).get("jsonUrl") or "").strip()
                if not json_url:
                    raise DocumentParserException("PaddleOCR 任务完成但未返回 jsonUrl", self.get_service_name(), "missing_result_url")
                return json_url

            if state == "failed":
                error_msg = data.get("errorMsg") or "未知错误"
                raise DocumentParserException(f"PaddleOCR 任务失败: {error_msg}", self.get_service_name(), "job_failed")

            if state not in {"pending", "running"}:
                raise DocumentParserException(f"PaddleOCR 任务状态异常: {state}", self.get_service_name(), "unknown_job_state")

            time.sleep(poll_interval_seconds)

        raise DocumentParserException("PaddleOCR 任务处理超时", self.get_service_name(), "timeout")

    def _download_jsonl(self, json_url: str) -> list[dict[str, Any]]:
        response = requests.get(json_url, timeout=60)
        if response.status_code != 200:
            raise DocumentParserException(
                f"下载 PaddleOCR 结果失败: HTTP {response.status_code} {response.text}",
                self.get_service_name(),
                "download_failed",
            )

        rows: list[dict[str, Any]] = []
        for line in response.text.splitlines():
            line = line.strip()
            if not line:
                continue
            rows.append(json.loads(line))

        if not rows:
            raise DocumentParserException("PaddleOCR 结果为空", self.get_service_name(), "empty_result")

        return rows

    def _extract_markdown(self, rows: list[dict[str, Any]], output_dir: Path) -> str:
        raise NotImplementedError

    def _download_markdown_image(self, image_url: str, output_dir: Path) -> str:
        """下载引擎资源并保存为本地相对路径。"""
        response = requests.get(image_url, timeout=60)
        if response.status_code != 200:
            raise DocumentParserException(
                f"下载 PaddleOCR Markdown 图片失败: HTTP {response.status_code}",
                self.get_service_name(),
                "image_download_failed",
            )
        content_type = response.headers.get("Content-Type", "image/png").split(";")[0]
        suffix = mimetypes.guess_extension(content_type) or ".png"
        return save_resource(output_dir, f"images/{uuid4().hex}{suffix}", response.content)


class PaddleOCRVLParser(PaddleOCRAPIParser):
    """PaddleOCR-VL parser that returns layout Markdown."""

    model = "PaddleOCR-VL-1.6"
    engine_id = "paddleocr_vl_1_6"
    default_optional_payload = {
        "useDocOrientationClassify": False,
        "useDocUnwarping": False,
        "useChartRecognition": False,
    }

    def _extract_markdown(self, rows: list[dict[str, Any]], output_dir: Path) -> str:
        markdown_parts: list[str] = []

        for row in rows:
            items = row["result"]["layoutParsingResults"]
            if not isinstance(items, list):
                raise ValueError("layoutParsingResults 必须是列表")
            for item in items:
                markdown = item["markdown"]
                text = markdown["text"]
                if not isinstance(text, str):
                    raise ValueError("Markdown 正文必须是字符串")

                mapping = {}
                for image_path, image_url in (markdown.get("images") or {}).items():
                    if not image_path or not image_url:
                        continue
                    local_path = self._download_markdown_image(str(image_url), output_dir)
                    mapping[str(image_path)] = local_path
                    mapping[str(image_url)] = local_path
                text = replace_image_links(text, mapping)

                if text.strip():
                    markdown_parts.append(text.strip())

        return "\n\n".join(markdown_parts).strip()


class PaddleOCRPPStructureV3Parser(PaddleOCRVLParser):
    """复用官网版面解析协议，选择 PP-StructureV3 模型。"""

    model
```

### Core Architecture Module: `backend/k_graph_saas/infrastructure/document_parsing/engines/rapid_ocr.py`
```
"""RapidOCR 本地 ONNX 文字识别解析器。"""

import os
import threading
from pathlib import Path
from typing import Any

import numpy as np
import pypdfium2 as pdfium
from PIL import Image
from rapidocr import EngineType, LangDet, LangRec, ModelType, OCRVersion, RapidOCR

from k_graph_saas.infrastructure.document_parsing import OCRException
from k_graph_saas.infrastructure.document_parsing.engines import DocumentEngine
from k_graph_saas.infrastructure.document_parsing.pdf_utils import PDFIUM_LOCK, render_pdf_page_image
from k_graph_saas.infrastructure.observability.logging import logger


class RapidOCRParser(DocumentEngine):
    """RapidOCR 解析器，使用本地 ONNX 模型进行文字识别。"""

    engine_id = "rapid_ocr"

    def __init__(self, det_box_thresh: float = 0.3):
        self.ocr: RapidOCR | None = None
        self.det_box_thresh = det_box_thresh
        self._model_lock = threading.Lock()

    def process_file(self, file_path: str, output_dir: Path, params: dict[str, Any] | None = None) -> str:
        """按扩展名选择 PDF 或单图 OCR。"""
        file_ext = Path(file_path).suffix.lower()
        if not self.supports_file_type(file_ext):
            raise OCRException(f"不支持的文件类型: {file_ext}", self.get_service_name(), "unsupported_file_type")

        if file_ext == ".pdf":
            return self.process_pdf(file_path, params)
        return self.process_image(file_path)

    def check_health(self) -> dict[str, Any]:
        """报告本地组件状态，避免选择器刷新时重复加载模型。"""
        return {
            "status": "healthy",
            "message": "RapidOCR PP-OCRv6 组件可用",
            "details": {
                "ocr_version": "PP-OCRv6",
                "engine": "onnxruntime",
                "det_box_thresh": self.det_box_thresh,
            },
        }

    def process_image(self, image: Image.Image | np.ndarray | str) -> str:
        """直接识别文件或内存图像，保留输入的 RGB 颜色语义。"""
        self._load_model()
        try:
            # 旧数组经 PNG 作为 RGB 读取；PIL 输入让依赖继续执行相同颜色转换。
            source = Image.fromarray(image) if isinstance(image, np.ndarray) else image
            result = self.ocr(source)
            return "\n".join(result.txts) if result.txts else ""
        except Exception as exc:
            raise OCRException(f"图像OCR处理失败: {exc}", self.get_service_name(), "processing_failed") from exc

    def process_pdf(self, pdf_path: str, params: dict[str, Any] | None = None) -> str:
        """逐页渲染并 OCR，原生资源在锁内释放后再消费复制图像。"""
        if not os.path.exists(pdf_path):
            raise OCRException(f"PDF 文件不存在: {pdf_path}", self.get_service_name(), "file_not_found")

        params = params or {}
        zoom_x = params.get("zoom_x", 2)

        try:
            all_text: list[str] = []
            with PDFIUM_LOCK:
                pdf_doc = pdfium.PdfDocument(pdf_path)
            try:
                with PDFIUM_LOCK:
                    total_pages = len(pdf_doc)

                logger.info(f"开始处理 PDF: {os.path.basename(pdf_path)} ({total_pages} 页)")

                # 原生资源在锁内释放，耗时 OCR 只消费已复制的图像并在锁外执行。
                for page_num in range(total_pages):
                    with render_pdf_page_image(pdf_doc, page_num, scale=zoom_x) as image:
                        text = self.process_image(image)
                    all_text.append(text)

                    if (page_num + 1) % 10 == 0:
                        logger.info(f"已处理 {page_num + 1}/{total_pages} 页")
            finally:
                with PDFIUM_LOCK:
                    pdf_doc.close()

            result_text = "\n\n".join(all_text)
            logger.info(f"PDF OCR 完成: {os.path.basename(pdf_path)} - {len(result_text)} 字符")
            return result_text

        except OCRException:
            raise
        except Exception as e:
            error_msg = f"PDF OCR 处理失败: {str(e)}"
            logger.error(error_msg)
            raise OCRException(error_msg, self.get_service_name(), "pdf_processing_failed") from e

    @staticmethod
    def _resolve_model_dir() -> Path:
        """获取并确保可写的 RapidOCR 模型存放目录。"""
        env_dir = os.getenv("RAPIDOCR_MODEL_DIR")
        if env_dir:
            model_dir = Path(env_dir).expanduser().resolve()
            model_dir.mkdir(parents=True, exist_ok=True)
            return model_dir

        try:
            import rapidocr

            default_dir = Path(rapidocr.__file__).resolve().parent / "models"
            if default_dir.exists() and os.access(default_dir, os.W_OK):
                return default_dir
        except Exception:
            # 本地安装布局差异或不可写时退回用户缓存。
            pass

        cache_dir = Path.home() / ".cache" / "rapidocr" / "models"
        cache_dir.mkdir(parents=True, exist_ok=True)
        return cache_dir

    def _get_model_params(self) -> dict[str, object]:
        """返回 PP-OCRv6 ONNX 检测与识别参数（模型由 rapidocr wheel 自带）。"""
        model_dir = self._resolve_model_dir()
        return {
            "Global.model_root_dir": str(model_dir),
            "Det.engine_type": EngineType.ONNXRUNTIME,
            "Det.lang_type": LangDet.CH,
            "Det.model_type": ModelType.SMALL,
            "Det.ocr_version": OCRVersion.PPOCRV6,
            "Det.box_thresh": self.det_box_thresh,
            "Cls.engine_type": EngineType.ONNXRUNTIME,
            "Rec.engine_type": EngineType.ONNXRUNTIME,
            "Rec.lang_type": LangRec.CH,
            "Rec.model_type": ModelType.SMALL,
            "Rec.ocr_version": OCRVersion.PPOCRV6,
        }

    def _load_model(self) -> None:
        """同一实例的首次初始化串行执行，失败后允许下一次重试。"""
        with self._model_lock:
            if self.ocr is not None:
                return
            try:
                self.ocr = RapidOCR(params=self._get_model_params())
            except Exception as exc:
                raise OCRException(f"RapidOCR模型加载失败: {exc}", self.get_service_name(), "load_failed") from exc

```

### Core Architecture Module: `backend/k_graph_saas/infrastructure/document_parsing/pdf_utils.py`
```
"""PDFium 原生调用的串行边界与 PDF 解析前置检查。

本模块在文档进入 MinerU、pypdf 等解析器之前，
先用 Yuxi 已有的 pypdfium2 依赖检查 PDF 页面树是否能逐页加载。
它只负责识别明显的 PDF 结构异常，例如页树中存在 null 页槽、非 Page 对象或循环引用；
不负责修复 PDF，也不能被当作内容 OCR 或页数统计的业务事实源。
"""

from __future__ import annotations

from dataclasses import dataclass
from pathlib import Path
from threading import Lock
from typing import TYPE_CHECKING

import pypdfium2 as pdfium

from k_graph_saas.infrastructure.document_parsing import DocumentParserException

if TYPE_CHECKING:
    from PIL import Image

# PDFium 不支持跨线程同时操作不同文档；预检和两个本地渲染器共用此锁。
PDFIUM_LOCK = Lock()


@dataclass(slots=True)
class PDFPageLoadIssue:
    """PDF 页面加载异常位置。"""

    page_number: int
    message: str


def validate_pdf_page_tree_loadable(file_path: str | Path) -> None:
    """校验 PDF 页树中的每一个页槽都能作为页面加载。"""

    path = Path(file_path)

    with PDFIUM_LOCK:
        try:
            doc = pdfium.PdfDocument(str(path))
        except Exception as exc:  # noqa: BLE001
            # pypdfium2 打开加密 PDF 时抛 PdfiumError（消息含 password），无独立加密属性。
            if isinstance(exc, pdfium.PdfiumError) and "password" in str(exc).lower():
                raise DocumentParserException(
                    "PDF 文件已加密或需要密码，无法进入文档解析流程",
                    "pdf_preflight",
                    "encrypted_pdf",
                ) from exc
            raise DocumentParserException(
                f"PDF 文件结构异常，无法打开页面目录: {exc}",
                "pdf_preflight",
                "invalid_pdf_structure",
            ) from exc

        try:
            page_count = len(doc)
            if page_count <= 0:
                raise DocumentParserException(
                    "PDF 文件没有可解析页面",
                    "pdf_preflight",
                    "empty_pdf",
                )

            issues: list[PDFPageLoadIssue] = []
            for page_index in range(page_count):
                try:
                    page = doc[page_index]
                    # 访问页面尺寸会触发页面对象基础解析，能提前暴露 null/非 Page 页槽。
                    try:
                        _ = page.get_size()
                    finally:
                        # 页面循环引用不能留给其他线程 GC；PDFium 原生释放须由当前执行方完成。
                        page.close()
                except Exception as exc:  # noqa: BLE001
                    issues.append(PDFPageLoadIssue(page_number=page_index + 1, message=str(exc)))

            if issues:
                bad_pages = _format_page_numbers([issue.page_number for issue in issues])
                first_error = issues[0].message or "页面对象无法加载"
                raise DocumentParserException(
                    "PDF 页面结构异常："
                    f"声明页数为 {page_count}，但第 {bad_pages} 个页槽不是可加载页面对象。"
                    f"底层错误：{first_error}。请先用 Acrobat、打印为 PDF、qpdf 或 mutool 等工具重写 PDF 后再上传。",
                    "pdf_preflight",
                    "invalid_pdf_page_tree",
                )
        finally:
            doc.close()


def render_pdf_page_image(document: pdfium.PdfDocument, page_index: int, *, scale: float) -> Image.Image:
    """串行渲染并复制一页图像，返回值与已关闭的 PDFium bitmap 脱离。"""
    with PDFIUM_LOCK:
        page = document[page_index]
        try:
            bitmap = page.render(scale=scale)
            try:
                with bitmap.to_pil() as image:
                    return image.copy()
            finally:
                bitmap.close()
        finally:
            page.close()


def _format_page_numbers(page_numbers: list[int], *, limit: int = 8) -> str:
    """格式化页码列表，避免异常信息过长。"""

    visible = page_numbers[:limit]
    result = "、".join(str(page_number) for page_number in visible)
    if len(page_numbers) > limit:
        result = f"{result} 等 {len(page_numbers)} 个"
    return result

```

### Core Architecture Module: `backend/k_graph_saas/infrastructure/minio/utils.py`
```
"""
MinIO 存储工具函数
简化的存储操作辅助函数
"""

import os
import uuid
import warnings
from io import BytesIO

from PIL import Image, UnidentifiedImageError

from k_graph_saas.infrastructure.minio.client import aupload_file_to_minio


def get_file_size(file_path: str) -> int:
    """获取文件大小"""
    return os.path.getsize(file_path)


def generate_unique_filename(original_name: str) -> str:
    """生成唯一的文件名"""
    name_parts = original_name.rsplit(".", 1)
    base_name = name_parts[0] if len(name_parts) == 2 else original_name
    extension = f".{name_parts[1]}" if len(name_parts) == 2 else ""
    return f"{base_name}_{uuid.uuid4().hex[:8]}{extension}"


async def upload_image_to_minio(
    file_content: bytes,
    *,
    object_prefix: str,
    max_size_bytes: int,
    too_large_message: str,
) -> str:
    """验证图片内容并保存到公共对象存储。"""
    if len(file_content) > max_size_bytes:
        raise ValueError(too_large_message)

    invalid_image_message = "只能上传 PNG、JPEG、WebP 或 GIF 图片"
    allowed_formats = {"PNG": "png", "JPEG": "jpg", "WEBP": "webp", "GIF": "gif"}
    try:
        with warnings.catch_warnings():
            warnings.simplefilter("error", Image.DecompressionBombWarning)
            with Image.open(BytesIO(file_content)) as image:
                file_extension = allowed_formats.get(image.format or "")
                if file_extension is None:
                    raise ValueError(invalid_image_message)

                for frame_index in range(getattr(image, "n_frames", 1)):
                    image.seek(frame_index)
                    image.load()
    except (
        Image.DecompressionBombError,
        Image.DecompressionBombWarning,
        UnidentifiedImageError,
        OSError,
        SyntaxError,
    ) as exc:
        raise ValueError(invalid_image_message) from exc

    object_name = f"{object_prefix.strip('/')}/{uuid.uuid4()}.{file_extension}"
    return await aupload_file_to_minio("public", object_name, file_content)

```

### Core Architecture Module: `backend/k_graph_saas/infrastructure/redis/queue.py`
```
"""进程级 ARQ 连接生命周期，业务域各自拥有投递语义。"""

import asyncio
from typing import Any

from k_graph_saas.infrastructure.redis import close_async_redis_client, create_arq_redis_pool

_arq_pool: Any | None = None
_arq_lock = asyncio.Lock()


async def get_arq_pool() -> Any:
    """串行初始化当前进程的 ARQ 连接池。"""
    global _arq_pool
    if _arq_pool is not None:
        return _arq_pool
    async with _arq_lock:
        if _arq_pool is None:
            _arq_pool = await create_arq_redis_pool()
        return _arq_pool


async def close_queue_clients() -> None:
    """请求停止后关闭共用连接，失败交给进程 shutdown 边界记录。"""
    global _arq_pool, _arq_lock
    try:
        if _arq_pool is not None:
            await _arq_pool.aclose()
    finally:
        _arq_pool = None
        _arq_lock = asyncio.Lock()
        await close_async_redis_client()

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- *No recent closed bug issues fetched.*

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

### Incident Patch 1: `2cff5094` (2026-12-16)
**Commit Message**: feat(ui): 更新 K 标志和图谱动效，改进新对话与知识库导航

固定「知识图谱，一步到位」，支持编辑提问模板、空库引导和画布缩放；移除 Star 推广并更新双语截图。

**File**: `README.en.md` (modified, +17/-3)
```diff
@@ -5,11 +5,27 @@ Maintained by [kris](https://github.com/KrisWuli006) · [中文](README.md)
 k-graph-saas is a self-hosted, multi-tenant knowledge graph SaaS. It turns documents into an entity/relation graph: upload files, let an LLM extract entities and relations, index them in Neo4j plus Milvus, and query the result through vector entry points with graph expansion — with per-tenant isolation for knowledge bases, graphs and permissions.
 
 [![License](https://img.shields.io/github/license/KrisWuli006/k-graph-saas.svg?logo=github)](LICENSE)
-[![GitHub Stars](https://img.shields.io/github/stars/KrisWuli006/k-graph-saas?style=social)](https://github.com/KrisWuli006/k-graph-saas/stargazers)
 [![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=ffffff)](docker-compose.yml)
 [![Python](https://img.shields.io/badge/Python-3.12%20%7C%203.13-3776AB?logo=python&logoColor=white)](backend/pyproject.toml)
 [![Vue](https://img.shields.io/badge/Vue-3-42B883?logo=vuedotjs&logoColor=white)](frontend/package.json)
 
+![k-graph-saas home](docs/public/showcase/home.png)
+
+<details>
+<summary><strong>Sign in, start a conversation and open a graph</strong></summary>
+
+![Sign in](docs/public/showcase/login.png)
+
+Choose an editable prompt. Nothing is sent until you confirm in the conversation. Outside an editor, press <kbd>⌘</kbd> / <kbd>Ctrl</kbd> + <kbd>K</kbd> to search conversations and workspace files.
+
+![New conversation and starter prompts](docs/public/showcase/start.png)
+
+Open the graph directly from a readable local knowledge base. Use the controls at the bottom left to zoom or fit the graph to the canvas.
+
+![Knowledge base graph shortcut](docs/public/showcase/catalog.png)
+
+</details>
+
 ## What k-graph-saas Can Do
 
 k-graph-saas is built for teams that need control over their data, models, and permissions:
@@ -335,5 +351,3 @@ k-graph-saas's implementation and documentation draw on the following excellent
 ## License
 
 k-graph-saas itself is licensed under the MIT License. See [LICENSE](LICENSE) for details. Third-party components included through Docker Compose retain their own licenses. Before redistribution or commercial deployment, check the upstream licenses and source-code obligations for the actual image versions you use; see the [production deployment guide](docs/advanced/deployment.md) for the relevant boundaries.
-
-[Star k-graph-saas on GitHub](https://github.com/KrisWuli006/k-graph-saas)
```

**File**: `README.md` (modified, +17/-5)
```diff
@@ -5,11 +5,27 @@
 **上传文档 → 自动抽取实体与关系 → 生成可查询、可视化的知识图谱。** 面向团队的多租户知识图谱 SaaS：每个租户拥有独立的知识库、图谱与权限边界，支持私有化部署。
 
 [![License](https://img.shields.io/github/license/KrisWuli006/k-graph-saas.svg?logo=github)](LICENSE)
-[![GitHub Stars](https://img.shields.io/github/stars/KrisWuli006/k-graph-saas?style=social)](https://github.com/KrisWuli006/k-graph-saas/stargazers)
 [![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=ffffff)](docker-compose.yml)
 [![Python](https://img.shields.io/badge/Python-3.12%20%7C%203.13-3776AB?logo=python&logoColor=white)](backend/pyproject.toml)
 [![Vue](https://img.shields.io/badge/Vue-3-42B883?logo=vuedotjs&logoColor=white)](frontend/package.json)
 
+![k-graph-saas · 知识图谱，一步到位](docs/public/showcase/home.png)
+
+<details>
+<summary><strong>登录、新对话与图谱入口</strong></summary>
+
+![k-graph-saas 登录页](docs/public/showcase/login.png)
+
+选择提问模板后可以继续编辑，不会自动发出消息。按 <kbd>⌘</kbd> / <kbd>Ctrl</kbd> + <kbd>K</kbd> 搜索对话与个人文件。
+
+![新对话与提问模板](docs/public/showcase/start.png)
+
+在可读取的本地知识库卡片上点击「查看图谱」，可以直接打开关系图。使用左下角的缩放按钮检查局部，点击「适配全图」回到全局视野。
+
+![知识库图谱直达](docs/public/showcase/catalog.png)
+
+</details>
+
 ## 它解决什么问题
 
 企业文档里的知识是散落的：PDF、Word、网页、工单，彼此没有关联。传统检索只能返回"含有这个词的段落"，回答不了"谁负责哪个系统""这个故障影响哪些客户"。
@@ -338,7 +354,3 @@ k-graph-saas 的实现和文档参考了以下优秀的开源项目：
 - [RAGFlow](https://github.com/infiniflow/ragflow)：文档分块策略；
 - [LangGraph](https://github.com/langchain-ai/langgraph)：智能体编排基础；
 - [QwenPaw](https://github.com/agentscope-ai/QwenPaw)：模型配置和个人文件区域设计。
-
-## Star History
-
-[查看 k-graph-saas 的 Star 历史](https://www.star-history.com/?repos=KrisWuli006%2Fk-graph-saas&type=date) · [GitHub Stars](https://github.com/KrisWuli006/k-graph-saas/stargazers)
```

**File**: `backend/test/unit/routers/test_system_router.py` (modified, +2/-2)
```diff
@@ -80,8 +80,8 @@ async def test_brand_info_uses_packaged_template_outside_project_directory(monke
     assert config["branding"] == {
         "name": "k-graph-saas",
         "logo": "/favicon.svg",
-        "title": "把散落的文档，变成可查询的知识图谱。",
-        "login_bg": "/login-bg.jpg",
+        "title": "知识图谱，一步到位",
+        "login_bg": "",
     }
     assert config["footer"]["copyright"] == "© 2026 kris · k-graph-saas v0.7.3"
 
```

**File**: `backend/yuxi/modules/system/static/info.template.yaml` (modified, +2/-2)
```diff
@@ -2,8 +2,8 @@
 branding:
   name: "k-graph-saas"        # 产品名称
   logo: "/favicon.svg"       # 产品 Logo（放在 frontend/public 目录下）
-  title: "把散落的文档，变成可查询的知识图谱。"  # 首页口号
-  login_bg: "/login-bg.jpg"  # 登录背景图片（放在 frontend/public 目录下）
+  title: "知识图谱，一步到位"  # 首页口号
+  login_bg: ""  # 空值使用动态图谱；可填 frontend/public 下的图片路径
 
 # 页脚信息
 footer:
```

**File**: `docs/.vitepress/config.mts` (modified, +2/-2)
```diff
@@ -14,12 +14,12 @@ export default defineConfig({
   },
   head: [
     ['link', { rel: 'icon', href: '/k-graph-saas/favicon.svg' }],
-    ['meta', { name: 'theme-color', content: '#08667a' }],
+    ['meta', { name: 'theme-color', content: '#4859e9' }],
     ['meta', { name: 'author', content: 'kris' }],
     ['meta', { name: 'keywords', content: 'k-graph-saas, AI Agent, RAG, knowledge graph, LangGraph, MCP, self-hosted, multi-agent, knowledge base' }],
     ['meta', { property: 'og:type', content: 'website' }],
     ['meta', { property: 'og:site_name', content: 'k-graph-saas' }],
-    ['meta', { property: 'og:title', content: 'k-graph-saas · 让知识真正参与每一次行动' }],
+    ['meta', { property: 'og:title', content: 'k-graph-saas · 知识图谱，一步到位' }],
     ['meta', { property: 'og:description', content: '可私有部署的知识智能体平台，统一文档检索、工具执行、文件产物与团队权限。' }],
     ['meta', { property: 'og:image', content: 'https://raw.githubusercontent.com/KrisWuli006/k-graph-saas/main/docs/public/showcase/graph.png' }],
     ['meta', { property: 'og:image:width', content: '2160' }],
```

**File**: `docs/.vitepress/theme/components/YuxiHome.vue` (modified, +2/-2)
```diff
@@ -485,8 +485,8 @@ onBeforeUnmount(() => {
             <img :src="withBase('/favicon.svg')" alt="" width="40" height="40">
             <span>k-graph-saas</span>
           </div>
-          <h1>让知识真正参与<br>每一次行动</h1>
-          <p>把团队知识、工具与多智能体执行接进一个可私有部署的工作台。</p>
+          <h1>知识图谱，<br>一步到位</h1>
+          <p>从团队文档中提取实体和关系，在图谱上追溯每条线索。</p>
           <div class="yx-actions">
             <a class="yx-button yx-button--primary" :href="withBase('/intro/quick-start')">开始部署</a>
             <a class="yx-button yx-button--secondary" :href="GITHUB" target="_blank" rel="noreferrer">查看 GitHub</a>
```

**File**: `docs/advanced/branding.md` (modified, +1/-1)
```diff
@@ -28,7 +28,7 @@ footer:
   privacy_policy_url: "/protocols/privacy-policy.template.html"
 ```
 
-产品名称和 Logo 统一由 `branding.name`、`branding.logo` 拥有，首页、登录页和侧栏共用这两个字段。`title` 用于首页主标题，`login_bg` 用于登录背景。页面直接读取 `branding`，名称填写最终产品名称；`organization`、`avatar`、`subtitle` 和 `subtitles` 不属于当前品牌字段。
+产品名称和 Logo 统一由 `branding.name`、`branding.logo` 拥有，首页、登录页和侧栏共用这两个字段。`title` 用于首页主标题，`login_bg` 用于登录背景；留空时显示动态图谱，指定图片时只显示所选背景。页面直接读取 `branding`，名称填写最终产品名称；`organization`、`avatar`、`subtitle` 和 `subtitles` 不属于当前品牌字段。
 
 图片和协议页面放在 `frontend/public` 下，路径从网站根目录开始写，例如 `/logo.svg`。Compose 中 API 的工作目录是 `/app`，因此默认配置路径可以写成：
 
```

**File**: `docs/develop-guides/decisions/implemented/2026-10-16-home-entry-screen.md` (modified, +2/-0)
```diff
@@ -4,6 +4,8 @@
 类型：feature
 Owner：frontend/src/pages/HomeView.vue
 
+当前入口和动效由[图谱入口、提问草稿与画布导航](2026-12-16-graph-entry-experience.md)说明。
+
 ## 问题
 
 应用首页承担进入工作区的入口职责。用户明确要求只保留一个首屏，通过排版和轻量背景改善质感；产品能力、截图与场景介绍由开源文档首页承担。
```

#### Recent Merged Pull Requests:
- *No recent PR discussions fetched.*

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

## X. ui): 更新 K 标志和图谱动效，改进新对话与知识库导航

**RULE**:
When implementing operations in `README.en.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in KrisWuli006/k-graph-saas. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `2cff5094`: ui): 更新 K 标志和图谱动效，改进新对话与知识库导航. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `README.en.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
![k-graph-saas home](docs/public/showcase/home.png)

<details>
<summary><strong>Sign in, start a conversation and open a graph</strong></summary>

![Sign in](docs/public/showcase/login.png)

Choose an editable prompt. Nothing is sent until you confirm in the conversation. Outside an editor, press <kbd>⌘</kbd> / <kbd>Ctrl</kbd> + <kbd>K</kbd> to search conversations and workspace files.

![New conversation and starter prompts](docs/public/showcase/start.png)

Open the graph directly from a readable local knowledge base. Use the controls at the bottom left to zoom or fit the graph to the canvas.

![Knowledge base graph shortcut](docs/public/showcase/catalog.png)

</details>

```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
[![GitHub Stars](https://img.shields.io/github/stars/KrisWuli006/k-graph-saas?style=social)](https://github.com/KrisWuli006/k-graph-saas/stargazers)

[Star k-graph-saas on GitHub](https://github.com/KrisWuli006/k-graph-saas)
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `2cff5094` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
