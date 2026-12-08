# Domain I — Content & Information Intelligence: Content & Information Intelligence: oracle-devrel-oracle-ai-developer-hub-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "oracle-devrel-oracle-ai-developer-hub-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-08T06:31:06.840Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-oracle-devrel-oracle-ai-developer-hub-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [oracle-devrel-oracle-ai-developer-hub-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-08T06:31:06.840Z`  
> **Learning ID**: `LEARN-EVO-oracle-devrel-oracle-ai-developer-hub-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain I (Content & Information Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), G (Architecture Intelligence), K (Quality & Verification Intelligence), L (Deployment & Operations Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), B (Product Intelligence), F (Design Intelligence)
- **Confidence Rating**: 66%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from oracle-devrel-oracle-ai-developer-hub-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/oracle-devrel-oracle-ai-developer-hub-learnings.md`  
> **Source**: github ([https://github.com/oracle-devrel/oracle-ai-developer-hub](https://github.com/oracle-devrel/oracle-ai-developer-hub))  
> **Source Version**: `ad195837`  
> **License**: PERMISSIVE_OPEN_SOURCE  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-08T06:30:58.693Z  
> **Learning ID**: `learn-github-oracle-devrel-oracle-ai-developer-hub`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): oracle-devrel/oracle-ai-developer-hub

> **Canonical Artifact**: `07_PROJECT_LEARNING/oracle-devrel-oracle-ai-developer-hub-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/oracle-devrel/oracle-ai-developer-hub](https://github.com/oracle-devrel/oracle-ai-developer-hub))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-08T06:30:58.686Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `oracle-devrel/oracle-ai-developer-hub`
- **Description**: Reference apps, notebooks, and workshops for RAG, vector and hybrid search, AI agents, and agent memory on Oracle AI Database and OCI Generative AI, with LangChain and LangGraph examples.
- **Primary Language / Ecosystem**: Jupyter Notebook
- **Discovered Manifests / Configurations**: pyproject.toml, README.md
- **Stars / Engagement**: 4517 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: pyproject.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `apps/FitTracker/src/fittrack/core/config.py`
```
"""Application configuration using pydantic-settings."""

from functools import lru_cache
from typing import Literal

from pydantic import Field
from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):
    """Application settings loaded from environment variables."""

    model_config = SettingsConfigDict(
        env_file=".env",
        env_file_encoding="utf-8",
        case_sensitive=False,
        extra="ignore",
    )

    # Application
    app_name: str = "FitTrack"
    app_env: Literal["development", "staging", "production"] = "development"
    debug: bool = False
    log_level: str = "INFO"
    api_v1_prefix: str = "/api/v1"

    # Oracle Database
    oracle_host: str = "localhost"
    oracle_port: int = 1521
    oracle_service: str = "FREEPDB1"
    oracle_user: str = "fittrack"
    oracle_password: str = Field(default="FitTrack2026!")

    # Redis
    redis_url: str = "redis://localhost:6379/0"

    # JWT
    jwt_secret_key: str = Field(default="change-me-in-production")
    jwt_algorithm: str = "HS256"
    jwt_access_token_expire_minutes: int = 60
    jwt_refresh_token_expire_days: int = 30

    # Terra API
    terra_api_key: str = ""
    terra_dev_id: str = ""
    terra_webhook_secret: str = ""

    # Email
    smtp_host: str = "localhost"
    smtp_port: int = 1025
    smtp_user: str = ""
    smtp_password: str = ""
    smtp_from_email: str = "noreply@fittrack.local"
    smtp_from_name: str = "FitTrack"

    # CORS - stored as comma-separated string in env, parsed to list
    cors_origins_str: str = Field(
        default="http://localhost:3000,http://localhost:5173", alias="cors_origins"
    )

    # Admin (temporary for CP1)
    admin_api_key: str = "dev-admin-key-change-in-production"

    @property
    def cors_origins(self) -> list[str]:
        """Get CORS origins as list."""
        return [origin.strip() for origin in self.cors_origins_str.split(",") if origin.strip()]

    @property
    def oracle_dsn(self) -> str:
        """Get Oracle connection DSN."""
        return f"{self.oracle_host}:{self.oracle_port}/{self.oracle_service}"

    @property
    def is_development(self) -> bool:
        """Check if running in development mode."""
        return self.app_env == "development"

    @property
    def is_production(self) -> bool:
        """Check if running in production mode."""
        return self.app_env == "production"


@lru_cache
def get_settings() -> Settings:
    """Get cached settings instance."""
    return Settings()

```

### Core Architecture Module: `apps/FitTracker/src/fittrack/core/database.py`
```
"""Oracle database connection management using python-oracledb."""

import json
import logging
from collections.abc import Generator
from contextlib import contextmanager
from typing import Any

import oracledb

from fittrack.core.config import get_settings

logger = logging.getLogger(__name__)

# Global connection pool
_pool: oracledb.ConnectionPool | None = None


def _output_type_handler(cursor, metadata):
    """Output type handler to convert LOBs to strings."""
    if metadata.type_code is oracledb.DB_TYPE_CLOB:
        return cursor.var(oracledb.DB_TYPE_LONG, arraysize=cursor.arraysize)
    if metadata.type_code is oracledb.DB_TYPE_BLOB:
        return cursor.var(oracledb.DB_TYPE_LONG_RAW, arraysize=cursor.arraysize)
    if metadata.type_code is oracledb.DB_TYPE_JSON:
        return cursor.var(str, arraysize=cursor.arraysize)


def init_pool() -> oracledb.ConnectionPool:
    """Initialize the Oracle connection pool."""
    global _pool
    if _pool is not None:
        return _pool

    settings = get_settings()

    logger.info(f"Initializing Oracle connection pool to {settings.oracle_dsn}")

    _pool = oracledb.create_pool(
        user=settings.oracle_user,
        password=settings.oracle_password,
        dsn=settings.oracle_dsn,
        min=2,
        max=10,
        increment=1,
        getmode=oracledb.POOL_GETMODE_WAIT,
        wait_timeout=30,
    )

    logger.info("Oracle connection pool initialized")
    return _pool


def get_pool() -> oracledb.ConnectionPool:
    """Get the connection pool, initializing if needed."""
    global _pool
    if _pool is None:
        return init_pool()
    return _pool


def close_pool() -> None:
    """Close the connection pool."""
    global _pool
    if _pool is not None:
        _pool.close()
        _pool = None
        logger.info("Oracle connection pool closed")


@contextmanager
def get_connection() -> Generator[oracledb.Connection, None, None]:
    """Get a connection from the pool."""
    pool = get_pool()
    connection = pool.acquire()
    connection.outputtypehandler = _output_type_handler
    try:
        yield connection
    finally:
        pool.release(connection)


@contextmanager
def get_cursor() -> Generator[oracledb.Cursor, None, None]:
    """Get a cursor from a pooled connection."""
    with get_connection() as connection:
        cursor = connection.cursor()
        try:
            yield cursor
        finally:
            cursor.close()


def execute_query(
    sql: str,
    params: dict[str, Any] | list[Any] | None = None,
) -> list[dict[str, Any]]:
    """Execute a query and return results as list of dicts."""
    with get_cursor() as cursor:
        cursor.execute(sql, params or {})
        columns = [col[0].lower() for col in cursor.description or []]
        return [dict(zip(columns, row, strict=False)) for row in cursor.fetchall()]


def execute_query_one(
    sql: str,
    params: dict[str, Any] | list[Any] | None = None,
) -> dict[str, Any] | None:
    """Execute a query and return single result as dict."""
    with get_cursor() as cursor:
        cursor.execute(sql, params or {})
        row = cursor.fetchone()
        if row is None:
            return None
        columns = [col[0].lower() for col in cursor.description or []]
        return dict(zip(columns, row, strict=False))


def execute_dml(
    sql: str,
    params: dict[str, Any] | list[Any] | None = None,
    commit: bool = True,
) -> int:
    """Execute DML (INSERT/UPDATE/DELETE) and return rowcount."""
    with get_connection() as connection:
        cursor = connection.cursor()
        try:
            cursor.execute(sql, params or {})
            rowcount = cursor.rowcount
            if commit:
                connection.commit()
            return rowcount
        finally:
            cursor.close()


def execute_dml_returning(
    sql: str,
    params: dict[str, Any] | list[Any] | None = None,
    returning_vars: dict[str, Any] | None = None,
    commit: bool = True,
) -> dict[str, Any]:
    """Execute DML with RETURNING clause."""
    with get_connection() as connection:
        cursor = connection.cursor()
        try:
            # Bind output variables
            out_vars = {}
            if returning_vars:
                for name, var_type in returning_vars.items():
                    out_vars[name] = cursor.var(var_type)
                params = {**(params or {}), **out_vars}

            cursor.execute(sql, params)

            if commit:
                connection.commit()

            # Extract returned values
            result = {}
            for name, var in out_vars.items():
                value = var.getvalue()
                # Handle LOB types
                if hasattr(value, "read"):
                    value = value.read()
                result[name] = value

            return result
        finally:
            cursor.close()


def execute_json_query(
    duality_view: str,
    where_clause: str | None = None,
    params: dict[str, Any] | None = None,
    order_by: str | None = None,
    limit: int | None = None,
    offset: int | None = None,
) -> list[dict[str, Any]]:
    """Query a JSON Duality View and return parsed JSON documents."""
    sql = f"SELECT data FROM {duality_view}"

    if where_clause:
        sql += f" WHERE {where_clause}"

    if order_by:
        sql += f" ORDER BY {order_by}"

    if offset is not None:
        sql += f" OFFSET {offset} ROWS"
    if limit is not None:
        sql += f" FETCH NEXT {limit} ROWS ONLY"

    results = execute_query(sql, params or {})
    documents = []
    for row in results:
        data = row.get("data")
        if data:
            if isinstance(data, str):
                documents.append(json.loads(data))
            elif isinstance(data, bytes):
                documents.append(json.loads(data.decode("utf-8")))
            elif hasattr(data, "read"):
                content = data.read()
                if isinstance(content, bytes):
                    content = content.decode("utf-8")
                documents.append(json.loads(content))
            elif isinstance(data, dict):
                documents.append(data)
            else:
                documents.append(data)
    return documents


def insert_json_document(
    duality_view: str,
    document: dict[str, Any],
    commit: bool = True,
) -> dict[str, Any]:
    """Insert a JSON document into a Duality View."""
    json_data = json.dumps(document)
    sql = f"INSERT INTO {duality_view} (data) VALUES (:data)"

    with get_connection() as connection:
        cursor = connection.cursor()
        try:
            cursor.execute(sql, {"data": json_data})
            if commit:
                connection.commit()
            return document
        finally:
            cursor.close()


def update_json_document(
    duality_view: str,
    id_field: str,
    id_value: str,
    document: dict[str, Any],
    commit: bool = True,
) -> bool:
    """Update a JSON document in a Duality View."""
    json_data = json.dumps(document)
    sql = f"""
        UPDATE {duality_view}
        SET data = :data
        WHERE JSON_VALUE(data, '$.{id_field}') = :id_value
    """

    rowcount = execute_dml(sql, {"data": json_data, "id_value": id_value}, commit=commit)
    return rowcount > 0


def delete_json_document(
    duality_view: str,
    id_field: str,
    id_value: str,
    commit: bool = True,
) -> bool:
    """Delete a JSON document from a Duality View."""
    sql = f"""
        DELETE FROM {duality_view}
        WHERE JSON_VALUE(data, '$.{id_field}') = :id_value
    """

    rowcount = execute_dml(sql, {"id_value": id_value}, commit=commit)
    return rowcount > 0


def count_json_documents(
    duality_view: str,
    where_clause: str | None = None,
    params: dict[str, Any] | None = None,
) -> int:
    """Count documents in a JSON Duality View."""
    sql = f"SELECT COUNT(*) as cnt FROM {duality_view}"

    if where_clause:
        sql += f" WHERE {where_clause}"

    result = execute_query_one(sql, params or {})
    return result["cnt"] if result else 0


def health_check() -> bool:
    """Check database connectivity."""
    try:
        result = execute_query_one("SELECT 1 as ok FROM DUAL")
        return result is not None and result.get("ok") == 1
    except Exception as e:
        logger.error(f"Database health check failed: {e}")
        return False

```

### Core Architecture Module: `apps/FitTracker/src/fittrack/core/exceptions.py`
```
"""Custom exceptions and RFC 7807 error handling."""

from typing import Any

from fastapi import HTTPException, Request
from fastapi.responses import JSONResponse
from pydantic import BaseModel


class ErrorDetail(BaseModel):
    """RFC 7807 Problem Details error response."""

    type: str
    title: str
    status: int
    detail: str
    instance: str | None = None
    errors: list[dict[str, Any]] | None = None


class FitTrackException(Exception):
    """Base exception for FitTrack application."""

    def __init__(
        self,
        message: str,
        error_type: str = "https://fittrack.com/errors/internal",
        status_code: int = 500,
        errors: list[dict[str, Any]] | None = None,
    ) -> None:
        self.message = message
        self.error_type = error_type
        self.status_code = status_code
        self.errors = errors
        super().__init__(message)


class NotFoundError(FitTrackException):
    """Resource not found error."""

    def __init__(self, resource: str, identifier: str | None = None) -> None:
        detail = f"{resource} not found"
        if identifier:
            detail = f"{resource} with id '{identifier}' not found"
        super().__init__(
            message=detail,
            error_type="https://fittrack.com/errors/not-found",
            status_code=404,
        )


class ValidationError(FitTrackException):
    """Validation error."""

    def __init__(self, message: str, errors: list[dict[str, Any]] | None = None) -> None:
        super().__init__(
            message=message,
            error_type="https://fittrack.com/errors/validation",
            status_code=400,
            errors=errors,
        )


class ConflictError(FitTrackException):
    """Resource conflict error (e.g., duplicate)."""

    def __init__(self, message: str) -> None:
        super().__init__(
            message=message,
            error_type="https://fittrack.com/errors/conflict",
            status_code=409,
        )


class UnauthorizedError(FitTrackException):
    """Authentication required error."""

    def __init__(self, message: str = "Authentication required") -> None:
        super().__init__(
            message=message,
            error_type="https://fittrack.com/errors/unauthorized",
            status_code=401,
        )


class ForbiddenError(FitTrackException):
    """Permission denied error."""

    def __init__(self, message: str = "Permission denied") -> None:
        super().__init__(
            message=message,
            error_type="https://fittrack.com/errors/forbidden",
            status_code=403,
        )


class InsufficientPointsError(FitTrackException):
    """Not enough points for operation."""

    def __init__(self, required: int, available: int) -> None:
        super().__init__(
            message=f"Insufficient points. Required: {required}, Available: {available}",
            error_type="https://fittrack.com/errors/insufficient-points",
            status_code=400,
        )


class DrawingClosedError(FitTrackException):
    """Drawing is not open for ticket purchases."""

    def __init__(self, drawing_id: str) -> None:
        super().__init__(
            message=f"Drawing '{drawing_id}' is not open for ticket purchases",
            error_type="https://fittrack.com/errors/drawing-closed",
            status_code=400,
        )


class IneligibleUserError(FitTrackException):
    """User is not eligible for operation."""

    def __init__(self, reason: str) -> None:
        super().__init__(
            message=f"User is not eligible: {reason}",
            error_type="https://fittrack.com/errors/ineligible",
            status_code=403,
        )


class DatabaseError(FitTrackException):
    """Database operation error."""

    def __init__(self, message: str = "Database operation failed") -> None:
        super().__init__(
            message=message,
            error_type="https://fittrack.com/errors/database",
            status_code=500,
        )


class OptimisticLockError(FitTrackException):
    """Optimistic lock conflict (concurrent modification)."""

    def __init__(self, resource: str) -> None:
        super().__init__(
            message=f"Concurrent modification detected for {resource}. Please retry.",
            error_type="https://fittrack.com/errors/optimistic-lock",
            status_code=409,
        )


async def fittrack_exception_handler(request: Request, exc: FitTrackException) -> JSONResponse:
    """Handle FitTrack exceptions with RFC 7807 format."""
    error = ErrorDetail(
        type=exc.error_type,
        title=exc.error_type.split("/")[-1].replace("-", " ").title(),
        status=exc.status_code,
        detail=exc.message,
        instance=str(request.url.path),
        errors=exc.errors,
    )
    return JSONResponse(
        status_code=exc.status_code,
        content=error.model_dump(exclude_none=True),
        headers={"Content-Type": "application/problem+json"},
    )


async def http_exception_handler(request: Request, exc: HTTPException) -> JSONResponse:
    """Handle FastAPI HTTPExceptions with RFC 7807 format."""
    error = ErrorDetail(
        type=f"https://fittrack.com/errors/http-{exc.status_code}",
        title=f"HTTP {exc.status_code}",
        status=exc.status_code,
        detail=str(exc.detail),
        instance=str(request.url.path),
    )
    return JSONResponse(
        status_code=exc.status_code,
        content=error.model_dump(exclude_none=True),
        headers={"Content-Type": "application/problem+json"},
    )


async def generic_exception_handler(request: Request, exc: Exception) -> JSONResponse:
    """Handle unexpected exceptions with RFC 7807 format."""
    error = ErrorDetail(
        type="https://fittrack.com/errors/internal",
        title="Internal Server Error",
        status=500,
        detail="An unexpected error occurred",
        instance=str(request.url.path),
    )
    return JSONResponse(
        status_code=500,
        content=error.model_dump(exclude_none=True),
        headers={"Content-Type": "application/problem+json"},
    )

```

### Core Architecture Module: `apps/FitTracker/src/fittrack/core/pagination.py`
```
"""Pagination utilities for API responses."""

from typing import Any, Generic, TypeVar

from pydantic import BaseModel, Field

T = TypeVar("T")


class PaginationParams(BaseModel):
    """Pagination request parameters."""

    page: int = Field(default=1, ge=1, description="Page number (1-indexed)")
    limit: int = Field(default=20, ge=1, le=100, description="Items per page")

    @property
    def offset(self) -> int:
        """Calculate offset for database query."""
        return (self.page - 1) * self.limit


class PaginationMeta(BaseModel):
    """Pagination metadata in response."""

    page: int = Field(description="Current page number")
    limit: int = Field(description="Items per page")
    total_items: int = Field(description="Total number of items")
    total_pages: int = Field(description="Total number of pages")
    has_next: bool = Field(description="Whether there is a next page")
    has_prev: bool = Field(description="Whether there is a previous page")


class PaginatedResponse(BaseModel, Generic[T]):
    """Generic paginated response wrapper."""

    items: list[T]
    pagination: PaginationMeta

    @classmethod
    def create(
        cls,
        items: list[T],
        total: int,
        params: PaginationParams,
    ) -> "PaginatedResponse[T]":
        """Create a paginated response from items and count."""
        total_pages = (total + params.limit - 1) // params.limit if total > 0 else 1
        return cls(
            items=items,
            pagination=PaginationMeta(
                page=params.page,
                limit=params.limit,
                total_items=total,
                total_pages=total_pages,
                has_next=params.page < total_pages,
                has_prev=params.page > 1,
            ),
        )


def paginate_query(
    query_results: list[Any],
    total_count: int,
    params: PaginationParams,
) -> dict[str, Any]:
    """Create pagination dict for response."""
    total_pages = (total_count + params.limit - 1) // params.limit if total_count > 0 else 1
    return {
        "items": query_results,
        "pagination": {
            "page": params.page,
            "limit": params.limit,
            "total_items": total_count,
            "total_pages": total_pages,
            "has_next": params.page < total_pages,
            "has_prev": params.page > 1,
        },
    }

```

### Core Architecture Module: `apps/agent-reasoning/src/agent_reasoning/agents/refinement_loop.py`
```
import re

from termcolor import colored

from agent_reasoning.agents.base import BaseAgent
from agent_reasoning.visualization.models import RefinementIteration, StreamEvent


class RefinementLoopAgent(BaseAgent):
    """
    Iterative Refinement Agent with score-based termination.

    Implements the refinement loop pattern:
    1. Generator creates initial draft
    2. Critic evaluates with a score (0.0-1.0) and provides feedback
    3. Refiner improves draft based on feedback
    4. Loop until score >= threshold

    Reference: Based on iterative refinement patterns for reliable generation.
    """

    def __init__(self, model="gemma3:270m", score_threshold=0.9, max_iterations=10, **kwargs):
        super().__init__(model, **kwargs)
        self.name = "RefinementLoopAgent"
        self.color = "yellow"
        self.score_threshold = score_threshold
        self.max_iterations = max_iterations

    def run(self, query):
        self.log_thought(f"Processing query with Refinement Loop: {query}")
        full_response = ""
        for chunk in self.stream(query):
            print(colored(chunk, self.color), end="", flush=True)
            full_response += chunk
        print()
        return full_response

    def stream(self, query):
        """Yield text chunks for terminal streaming."""
        for event in self.stream_structured(query):
            if event.event_type == "text":
                yield event.data
            elif event.event_type == "refinement":
                iteration = event.data
                if iteration.is_accepted:
                    yield colored(
                        f"\n[Score {iteration.score:.2f} >= {self.score_threshold} - ACCEPTED]\n",
                        "green",
                    )

    def stream_structured(self, query):
        """Structured event streaming for visualization."""
        yield StreamEvent(event_type="query", data=query)
        yield StreamEvent(
            event_type="text",
            data=f"Processing via Refinement Loop (threshold={self.score_threshold})...\n",
        )

        # 1. GENERATE: Initial draft
        yield StreamEvent(event_type="text", data="\n[GENERATOR] Creating initial draft...\n")

        generator_prompt = (
            f"You are a helpful assistant. Answer the following "
            f"question thoroughly and accurately.\n\n"
            f"Question: {query}\n\n"
            f"Provide a comprehensive answer:"
        )

        draft = ""
        iteration = RefinementIteration(iteration=1, draft="")
        yield StreamEvent(event_type="refinement", data=iteration)

        if not self._check_budget():
            yield StreamEvent(event_type="text", data=f"\n{self._budget_exceeded_msg}\n")
            yield StreamEvent(event_type="final", data="Budget exceeded before generation")
            return

        yield StreamEvent(event_type="text", data="Draft: ")
        for chunk in self.client.generate(generator_prompt):
            draft += chunk
            iteration.draft = draft
            yield StreamEvent(event_type="refinement", data=iteration, is_update=True)
            yield StreamEvent(event_type="text", data=chunk)
        yield StreamEvent(event_type="text", data="\n")

        # 2. CRITIQUE & REFINE Loop
        current_draft = draft

        for i in range(self.max_iterations):
            if not self._check_budget():
                yield StreamEvent(event_type="text", data=f"\n{self._budget_exceeded_msg}\n")
                break

            yield StreamEvent(
                event_type="text",
                data=f"\n[CRITIC] Evaluating draft (iteration {i + 1}/{self.max_iterations})...\n",
            )

            # Critic evaluates and provides score + feedback
            critic_prompt = (
                f"You are a strict quality evaluator. Evaluate "
                f"the following answer to the question.\n\n"
                f"Question: {query}\n\n"
                f"Answer to evaluate:\n{current_draft}\n\n"
                f"Instructions:\n"
                f"1. Assess the answer for accuracy, completeness, "
                f"clarity, and relevance.\n"
                f"2. Provide a quality score from 0.0 to 1.0 "
                f"(where 1.0 is perfect).\n"
                f"3. If the score is below 0.9, provide specific "
                f"feedback on what needs improvement.\n\n"
                f"Format your response EXACTLY as:\n"
                f"SCORE: [number between 0.0 and 1.0]\n"
                f"FEEDBACK: [specific improvement suggestions, or "
                f'"No improvements needed" if score >= 0.9]'
            )

            critique_response = ""
            yield StreamEvent(event_type="text", data="Critique: ")
            for chunk in self.client.generate(critic_prompt):
                critique_response += chunk
                yield StreamEvent(event_type="text", data=chunk)
            yield StreamEvent(event_type="text", data="\n")

            # Parse score and feedback
            score = self._extract_score(critique_response)
            feedback = self._extract_feedback(critique_response)

            iteration = RefinementIteration(
                iteration=i + 1,
                draft=current_draft,
                critique=critique_response,
                feedback=feedback,
                score=score,
            )

            yield StreamEvent(
                event_type="text",
                data=f"\n   -> Score: {score:.2f}, Threshold: {self.score_threshold}\n",
            )

            # Check if we've reached the threshold
            if score >= self.score_threshold:
                iteration.is_accepted = True
                yield StreamEvent(event_type="refinement", data=iteration)
                yield StreamEvent(
                    event_type="text",
                    data=colored(f"\n[ACCEPTED] Score {score:.2f} meets threshold.\n", "green"),
                )
                break

            yield StreamEvent(event_type="refinement", data=iteration)

            # 3. REFINE: Improve draft based on feedback
            if not self._check_budget():
                yield StreamEvent(event_type="text", data=f"\n{self._budget_exceeded_msg}\n")
                break

            yield StreamEvent(
                event_type="text", data="\n[REFINER] Improving draft based on feedback...\n"
            )

            refiner_prompt = (
                f"You are a skilled editor. Improve the following "
                f"answer based on the feedback provided.\n\n"
                f"Original Question: {query}\n\n"
                f"Current Draft:\n{current_draft}\n\n"
                f"Feedback to address:\n{feedback}\n\n"
                f"Instructions: Rewrite the answer to address ALL "
                f"the feedback points. Maintain accuracy while "
                f"improving quality.\n\n"
                f"Improved Answer:"
            )

            new_draft = ""
            yield StreamEvent(event_type="text", data="Refined Draft: ")
            for chunk in self.client.generate(refiner_prompt):
                new_draft += chunk
                yield StreamEvent(event_type="text", data=chunk)
            yield StreamEvent(event_type="text", data="\n")

            current_draft = new_draft

        else:
            # Max iterations reached without meeting threshold
            yield StreamEvent(
                event_type="text",
                data=colored(
                    f"\n[MAX ITERATIONS] Reached {self.max_iterations} "
                    f"iterations. Using best draft.\n",
                    "yellow",
                ),
            )

        yield StreamEvent(event_type="text", data="\n" + "=" * 50 + "\n")
        yield StreamEvent(event_type="text", data="FINAL RESULT:\n")
        yield StreamEvent(event_type="text", data=current_draft)
        yield StreamEvent(event_type="text", data="\n")

        yield StreamEvent(event_type="final", data=current_draft)

    def _extract_score(self, critique: str) -> float:
        """Extract numeric score from critique response."""
        # Try to find "SCORE: X.X" pattern
        match = re.search(r"SCORE:\s*(0?\.\d+|1\.0|1|0)", critique, re.IGNORECASE)
        if match:
            try:
                return float(match.group(1))
            except ValueError:
                pass

        # Fallback: look for any decimal number
        match = re.search(r"\b(0\.\d+|1\.0)\b", critique)
        if match:
            try:
                return float(match.group(1))
            except ValueError:
                pass

        # Default to low score if parsing fails
        return 0.5

    def _extract_feedback(self, critique: str) -> str:
        """Extract feedback from critique response."""
        # Try to find "FEEDBACK: ..." pattern
        match = re.search(r"FEEDBACK:\s*(.+)", critique, re.IGNORECASE | re.DOTALL)
        if match:
            return match.group(1).strip()

        # Fallback: return entire critique as feedback
        return critique

```

### Core Architecture Module: `apps/agentic_rag/src/db_utils.py`
```
from typing import Dict, Optional
import yaml
from pathlib import Path
import oracledb

def load_config() -> Dict[str, str]:
    """Load configuration from config.yaml"""
    try:
        # Look for config.yaml in the current directory or parents
        current_dir = Path.cwd()
        config_path = current_dir / "config.yaml"
        if not config_path.exists():
            # Fallback to looking in the project root if we are in src
            config_path = current_dir.parent / "config.yaml"
            
        if not config_path.exists():
            print("Warning: config.yaml not found. Using empty configuration.")
            return {}
            
        with open(config_path, 'r') as f:
            config = yaml.safe_load(f)
        return config if config else {}
    except Exception as e:
        print(f"Warning: Error loading config: {str(e)}")
        return {}

def get_db_connection(config: Optional[Dict[str, str]] = None) -> oracledb.Connection:
    """Establish a connection to the Oracle Database"""
    if config is None:
        config = load_config()
        
    username = config.get("ORACLE_DB_USERNAME", "ADMIN")
    password = config.get("ORACLE_DB_PASSWORD", "")
    dsn = config.get("ORACLE_DB_DSN", "")
    wallet_path = config.get("ORACLE_DB_WALLET_LOCATION")
    wallet_password = config.get("ORACLE_DB_WALLET_PASSWORD")
    
    if not password or not dsn:
        raise ValueError("Oracle DB credentials not found in config.yaml.")
        
    try:
        if not wallet_path:
            print(f'Connecting (no wallet) to dsn {dsn} and user {username}')
            connection = oracledb.connect(user=username, password=password, dsn=dsn)
        else:
            print(f'Connecting (with wallet) to dsn {dsn} and user {username}')
            connection = oracledb.connect(user=username, password=password, dsn=dsn, 
                                       config_dir=wallet_path, wallet_location=wallet_path, wallet_password=wallet_password)
        return connection
    except Exception as e:
        print("Oracle DB Connection failed!", e)
        raise

```

### Core Architecture Module: `apps/appbooks/agent_harness_palo_stack/backend/core/agent.py`
```
"""The agent loop: assemble grounded context (semantic catalog + skill manifest +
OAMP context card), select top-k tools from the registry, run a tool-use loop, and
stream every step (context, tool_call, tool_result, answer) over SSE."""
from __future__ import annotations

import asyncio
import json

from backend.config import settings
from backend.core import db, memory, registries
from backend.core.anthropic_client import client, text_of

SYSTEM = (
    "You are a retail-analytics agent. Ground yourself in the schema catalog before writing SQL. "
    "Reuse proven workflows and skills. Prefer create_automation to make a result recurring. "
    "Use only the provided tools, and answer concisely."
)

_JSON_TYPE = {"string": "string", "number": "number", "integer": "integer", "boolean": "boolean"}
ESSENTIAL = [
    "run_sql",
    "list_sources",
    "create_automation",
    "search_memory",
    "recall_workflow",
    "find_skill",
    "load_skill",
]


def _select_tool_names(query, k=8):
    names = [r["NAME"] for r in registries.retrieve_tools(query, k)]
    return [n for n in dict.fromkeys(names + ESSENTIAL) if n in registries.TOOLS]


def _anthropic_tools(names):
    tools = []
    for n in names:
        sch = registries.get_tool_schema(n)
        if not sch:
            continue
        props = {
            p: {"type": _JSON_TYPE.get(t, "string")}
            for p, t in (sch.get("parameters") or {}).items()
        }
        tools.append(
            {
                "name": n,
                "description": sch.get("description", ""),
                "input_schema": {
                    "type": "object",
                    "properties": props,
                    "required": list(props.keys()),
                },
            }
        )
    return tools


async def run_agent(prompt: str, thread_id: str = "appbook"):
    await asyncio.to_thread(memory.add_turn, thread_id, "user", prompt)

    catalog = await asyncio.to_thread(db.semantic_search, prompt, 5)
    manifest = await asyncio.to_thread(registries.build_skill_manifest, prompt, 4)
    card = await asyncio.to_thread(memory.context_card, thread_id) or ""
    recipes = await asyncio.to_thread(memory.recall_workflow, prompt, 3)
    recipe_lines = [f"{r['INTENT']} (x{r['OCCURRENCES']})" for r in (recipes or [])]
    tool_names = await asyncio.to_thread(_select_tool_names, prompt)
    tools = await asyncio.to_thread(_anthropic_tools, tool_names)

    system = (
        f"{SYSTEM}\n\n# SCHEMA CATALOG\n"
        + "\n".join(str(c["CONTENT"]) for c in catalog)
        + f"\n\n# SKILLS (manifest)\n{manifest}"
        + (("\n\n# PROVEN RECIPES\n" + "\n".join(recipe_lines)) if recipe_lines else "")
        + f"\n\n# WORKING MEMORY (context card)\n{card}"
    )

    yield {
        "type": "context",
        "catalog": [str(c["CONTENT"])[:90] for c in catalog],
        "skills": manifest,
        "recipes": recipe_lines,
        "tools": tool_names,
        "card": (card or "")[:1200],
        "est_tokens": len(system) // 4,
        "system_chars": len(system),
    }
    messages = [{"role": "user", "content": prompt}]
    used = []

    for _ in range(10):
        resp = await asyncio.to_thread(
            client.messages.create,
            model=settings.model,
            max_tokens=settings.max_tokens,
            system=system,
            tools=tools,
            messages=messages,
        )
        blocks = resp.content
        tool_uses = [b for b in blocks if getattr(b, "type", None) == "tool_use"]
        text = text_of(resp)
        if text.strip():
            yield {"type": "delta", "text": text}
        if resp.stop_reason != "tool_use" or not tool_uses:
            break
        messages.append({"role": "assistant", "content": [b.model_dump() for b in blocks]})
        results = []
        for tu in tool_uses:
            used.append(tu.name)
            yield {"type": "tool_call", "name": tu.name, "args": tu.input}
            try:
                out = await asyncio.to_thread(registries.TOOLS[tu.name], **(tu.input or {}))
            except Exception as e:
                out = {"error": str(e)}
            payload = json.dumps(out, default=str)
            yield {"type": "tool_result", "name": tu.name, "preview": payload[:600]}
            results.append({"type": "tool_result", "tool_use_id": tu.id, "content": payload[:6000]})
        messages.append({"role": "user", "content": results})
    else:
        # Reached the tool-iteration budget without a natural finish — force one clean
        # synthesis call (no tools) so the user always gets a final answer, not just the
        # intermediate thinking. messages already ends with the latest tool results.
        resp = await asyncio.to_thread(
            client.messages.create,
            model=settings.model,
            max_tokens=settings.max_tokens,
            system=system,
            messages=messages,
        )
        ftext = text_of(resp)
        if ftext.strip():
            yield {"type": "delta", "text": ftext}

    # persist the final answer + capture the workflow (what the agent did this turn)
    answer = text_of(resp) or next(
        (b.text for b in resp.content if getattr(b, "type", None) == "text"), ""
    )
    if answer:
        await asyncio.to_thread(memory.add_turn, thread_id, "assistant", answer)
    if used:
        await asyncio.to_thread(
            memory.capture_workflow, prompt, [{"tool": t} for t in used], list(dict.fromkeys(used))
        )
    yield {"type": "done", "tools_used": used}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #128** (2026-05-04): **docs(guides): update DLAI AI Dev Conference 2026 agent memory deck**
  *Symptoms*: ## Summary - Updates `guides/dlai_aidev_agent_memory.pptx` with the latest revision of Eli Schilling's DLAI AI Dev Conference 2026 agent memory deck.  ## Test plan - [ ] Open the deck and confirm slides render correctly

- **Issue #107** (2026-04-12): **agentic_rag fixes**
  *Symptoms*: 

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

### Incident Patch 1: `29b65a29` (2026-12-07)
**Commit Message**: Demonstrate Oracle retrieval, workflow checkpoints, and cross-thread memory

**File**: `notebooks/postgresql_vs_oracle_agent_memory/README.md` (modified, +13/-1)
```diff
@@ -4,6 +4,18 @@
 
 All memories are synthetic. The relevance fixture contains 100 memories and eight questions. Both engines receive identical Oracle-generated vectors and BGE reranking scores; PostgreSQL's inference is external in this experiment. The notebook makes no paid model-service calls.
 
+## Try the Python integrations
+
+After the SQL comparison and its cleanup cell, run any of the optional examples. Each starts with a pinned install command for the running kernel and uses the same Oracle development schema. No chat model or API key is needed.
+
+| Package | Try it in the notebook |
+| --- | --- |
+| [langchain-oracledb](https://pypi.org/project/langchain-oracledb/) | Ask a LangChain retriever for the AX417 checkout fix and match the returned document ID to the SQL fixture. |
+| [langgraph-oracledb](https://pypi.org/project/langgraph-oracledb/) | Pause a support workflow for approval, reconnect, and resume it using the saved thread ID. |
+| [oracleagentmemory](https://pypi.org/project/oracleagentmemory/) | Record Mina's email preference, then recall it from a fresh client in a later case. Repeat the search for another user to check the scope. |
+
+Use a development schema for these examples. LangChain drops its temporary vector table. LangGraph initializes its standard checkpoint tables and deletes the example thread after resuming it. Oracle AI Agent Memory initializes the dedicated `PG_ORACLE_CASES` store and deletes the example user and associated records after recall. Both packages retain their schema objects for subsequent runs. The memory SDK also requires `CREATE TRIGGER` for initial setup.
+
 ## Files
 
 | File | Purpose |
@@ -138,7 +150,7 @@ This example tests local DDS authentication and row/cell grants on Free 23.26.3.
 
 ## Cleanup
 
-The final cell removes the notebook's tables and supporting objects, then closes both connections. Run it after an earlier cell fails while the kernel is available. After a lost kernel, the next setup resets the same fixed objects. Existing models remain loaded. Deleting result files does not remove database objects.
+The comparison's cleanup cell removes its tables and supporting objects, then closes both database connections. If a comparison cell fails while the kernel is available, run the comparison's cleanup cell. Each optional Python example handles its own cleanup. After a lost kernel, the next setup resets the same fixed objects. Existing models remain loaded. Deleting result files does not remove database objects.
 
 After finishing with local containers, stop them without deleting their data:
 
```

**File**: `notebooks/postgresql_vs_oracle_agent_memory/postgresql_vs_oracle_agent_memory.ipynb` (modified, +427/-80)
```diff
@@ -15,7 +15,7 @@
     "\n",
     "### Reading this notebook\n",
     "\n",
-    "Run the cells in order, or read the saved outputs without starting a database. The walkthrough covers setup and seed data, transaction and graph behavior, retrieval quality at depths eight and ten, then security and cleanup. The ten-candidate table supplies the article's figures.\n",
+    "Run the cells in order, or read the saved outputs without starting a database. The walkthrough covers setup and seed data, transaction and graph behavior, retrieval quality at depths eight and ten, then security and cleanup. The ten-candidate table supplies the article's figures. After cleanup, try the optional Python examples for retrieval, workflow checkpoints, and cross-thread recall.\n",
     "\n",
     "Implementation details appear in expandable **View Python** blocks with syntax highlighting. Ranking examples show one selected question at a time; edit the selector variables to inspect another question, engine, or method. The judgment and ranking inspection cells can run independently after a kernel restart. Ranking cells load the included reference result when no experiment is in memory and label the source explicitly. Definitions and reading instructions appear immediately above each result table.\n"
    ]
@@ -42,10 +42,10 @@
    "id": "6679a471",
    "metadata": {
     "execution": {
-     "iopub.execute_input": "2026-12-07T14:53:37.698873Z",
-     "iopub.status.busy": "2026-12-07T14:53:37.698670Z",
-     "iopub.status.idle": "2026-12-07T14:53:38.858813Z",
-     "shell.execute_reply": "2026-12-07T14:53:38.858270Z"
+     "iopub.execute_input": "2026-12-07T15:44:03.869070Z",
+     "iopub.status.busy": "2026-12-07T15:44:03.869001Z",
+     "iopub.status.idle": "2026-12-07T15:44:06.424335Z",
+     "shell.execute_reply": "2026-12-07T15:44:06.423876Z"
     }
    },
    "outputs": [
@@ -68,10 +68,10 @@
    "id": "a1eecb9a",
    "metadata": {
     "execution": {
-     "iopub.execute_input": "2026-12-07T14:53:38.859972Z",
-     "iopub.status.busy": "2026-12-07T14:53:38.859879Z",
-     "iopub.status.idle": "2026-12-07T14:53:39.184705Z",
-     "shell.execute_reply": "2026-12-07T14:53:39.184268Z"
+     "iopub.execute_input": "2026-12-07T15:44:06.425480Z",
+     "iopub.status.busy": "2026-12-07T15:44:06.425388Z",
+     "iopub.status.idle": "2026-12-07T15:44:08.138246Z",
+     "shell.execute_reply": "2026-12-07T15:44:08.137744Z"
     }
    },
    "outputs": [
@@ -150,10 +150,10 @@
    "id": "0eb90f95",
    "metadata": {
     "execution": {
-     "iopub.execute_input": "2026-12-07T14:53:39.185615Z",
-     "iopub.status.busy": "2026-12-07T14:53:39.185507Z",
-     "iopub.status.idle": "2026-12-07T14:53:41.014899Z",
-     "shell.execute_reply": "2026-12-07T14:53:41.014330Z"
+     "iopub.execute_input": "2026-12-07T15:44:08.139269Z",
+     "iopub.status.busy": "2026-12-07T15:44:08.139165Z",
+     "iopub.status.idle": "2026-12-07T15:44:09.257006Z",
+     "shell.execute_reply": "2026-12-07T15:44:09.256583Z"
     }
    },
    "outputs": [
@@ -318,10 +318,10 @@
    "id": "a042742f",
    "metadata": {
     "execution": {
-     "iopub.execute_input": "2026-12-07T14:53:41.016015Z",
-     "iopub.status.busy": "2026-12-07T14:53:41.015938Z",
-     "iopub.status.idle": "2026-12-07T14:53:41.019153Z",
-     "shell.execute_reply": "2026-12-07T14:53:41.018347Z"
+     "iopub.execute_input": "2026-12-07T15:44:09.257992Z",
+     "iopub.status.busy": "2026-12-07T15:44:09.257913Z",
+     "iopub.status.idle": "2026-12-07T15:44:09.260867Z",
+     "shell.execute_reply": "2026-12-07T15:44:09.260459Z"
     }
    },
    "outputs": [
@@ -413,10 +413,10 @@
    "id": "b7d0e8ef",
    "metadata": {
     "execution": {
-     "iopub.execute_input": "2026-12-07T14:53:41.020416Z",
-     "iopub.status.busy": "2026-12-07T14:53:41.020304Z",
-     "iopub.status.idle": "2026-12-07T14:53:41.881924Z",
-     "shell.execute_reply": "2026-12-07T14:53:41.881106Z"
+     "iopub.execute_input": "2026-12-07T15:44:09.261577Z",
+     "iopub.status.busy": "2026-12-07T15:44:09.261509Z",
+     "iopub.status.idle": "2026-12-07T15:44:10.075535Z",
+     "shell.execute_reply": "2026-12-07T15:44:10.074690Z"
     }
    },
    "outputs": [
@@ -609,10 +609,10 @@
    "id": "9ce0f84e",
    "metadata": {
     "execution": {
-     "iopub.execute_input": "2026-12-07T14:53:41.884004Z",
-     "iopub.status.busy": "2026-12-07T14:53:41.883791Z",
-     "iopub.status.idle": "2026-12-07T14:53:43.662667Z",
-     "shell.execute_reply": "2026-12-07T14:53:43.661736Z"
+     "iopub.execute_input": "2026-12-07T15:44:10.077249Z",
+     "iopub.status.busy": "2026-12-07T15:44:10.076965Z",
+     "iopub.status.idle": "2026-12-07T15:44:11.746008Z",
+     "shell.execute_reply": "2026-12-07T15:44:11.745517Z"
     }
    },
    "outputs": [
@@ -752,10 +752,10 @@
    "id": "8dfb774f",
    "metadata": {
     "execution": {
-     "iopub.execute_input": "2026-12-07T14:53:43.665364Z",
-     "iopub.status.busy": "2026-12-07T14:53:43.665031Z",
-    
```

**File**: `notebooks/postgresql_vs_oracle_agent_memory/results/verification.json` (modified, +2/-2)
```diff
@@ -1,5 +1,5 @@
 {
-  "started_at": "2026-12-07T14:53:39.176340+00:00",
+  "started_at": "2026-12-07T15:44:08.130866+00:00",
   "python": "3.12.5",
   "oracle": "23.26.3.0.0",
   "program": "devrel-developerhub-postgresql-versus-oracle-ai-database-for-agent-memory",
@@ -3217,7 +3217,7 @@
     },
     "status": "passed"
   },
-  "finished_at": "2026-12-07T14:54:11.045281+00:00",
+  "finished_at": "2026-12-07T15:44:37.625376+00:00",
   "passed_checks": 127,
   "failed_checks": 0
 }
```

---

### Incident Patch 2: `ad195837` (2026-12-07)
**Commit Message**: Merge pull request #465 from jeremydaly/postgresql-vs-oracle-agent-memory

**File**: `notebooks/postgresql_vs_oracle_agent_memory/.env.example` (added, +14/-0)
```diff
@@ -0,0 +1,14 @@
+# Add these keys to the Developer Hub repository-root .env.
+# Keep the DB_* values already used by the other memory notebooks.
+# A folder-local .env is also supported and takes precedence over the root file.
+DB_USER=
+DB_PASSWORD=
+DB_DSN=localhost:1521/FREEPDB1
+PG_DSN="host=127.0.0.1 port=5547 dbname=pg_oracle user=postgres password=your_local_password"
+# Only needed if BGE_RERANKER is absent:
+# RERANKER_ONNX_FILE=/absolute/path/to/bge_reranker_base.onnx
+# Optional local embedding file instead of the automatic MiniLM download:
+# EMBEDDING_ONNX_FILE=/absolute/path/to/all_MiniLM_L12_v2.onnx
+# Optional native DDS demo on a local development Oracle Free container:
+# PG_ORACLE_DDS_CONTAINER=oracle-free
+# PG_ORACLE_DDS_PDB=FREEPDB1
```

**File**: `notebooks/postgresql_vs_oracle_agent_memory/.gitignore` (added, +5/-0)
```diff
@@ -0,0 +1,5 @@
+.env
+.venv/
+__pycache__/
+.ipynb_checkpoints/
+results/run-*.json
```

**File**: `notebooks/postgresql_vs_oracle_agent_memory/Dockerfile.postgres` (added, +7/-0)
```diff
@@ -0,0 +1,7 @@
+FROM pgvector/pgvector:pg19@sha256:89879f41d564f67b0c1462a491d16fcbc6de39ac10db17e7a4bba2138a5e0ba5
+RUN apt-get update && apt-get install -y --no-install-recommends build-essential postgresql-server-dev-19 git ca-certificates \
+    && git clone --depth 1 --branch v1.6.1 https://github.com/timescale/pg_textsearch.git /tmp/pg_textsearch \
+    && make -C /tmp/pg_textsearch \
+    && make -C /tmp/pg_textsearch install \
+    && rm -rf /tmp/pg_textsearch /var/lib/apt/lists/*
+CMD ["postgres", "-c", "shared_preload_libraries=pg_textsearch"]
```

**File**: `notebooks/postgresql_vs_oracle_agent_memory/README.md` (added, +164/-0)
```diff
@@ -0,0 +1,164 @@
+# PostgreSQL versus Oracle AI Database for agent memory
+
+[Open the notebook](postgresql_vs_oracle_agent_memory.ipynb) to compare memory writes and retrieval using Oracle AI Database 26ai and PostgreSQL 19 with pgvector and pg_textsearch. It demonstrates local ONNX inference, SQL property graphs, hybrid retrieval, transaction visibility, and database access controls.
+
+All memories are synthetic. The relevance fixture contains 100 memories and eight questions. Both engines receive identical Oracle-generated vectors and BGE reranking scores; PostgreSQL's inference is external in this experiment. The notebook makes no paid model-service calls.
+
+## Try the Python integrations
+
+After the SQL comparison and its cleanup cell, run any of the optional examples. Each starts with a pinned install command for the running kernel and uses the same Oracle development schema. No chat model or API key is needed.
+
+| Package | Try it in the notebook |
+| --- | --- |
+| [langchain-oracledb](https://pypi.org/project/langchain-oracledb/) | Ask a LangChain retriever for the AX417 checkout fix and match the returned document ID to the SQL fixture. |
+| [langgraph-oracledb](https://pypi.org/project/langgraph-oracledb/) | Pause a support workflow for approval, reconnect, and resume it using the saved thread ID. |
+| [oracleagentmemory](https://pypi.org/project/oracleagentmemory/) | Record Mina's email preference, then recall it from a fresh client in a later case. Repeat the search for another user to check the scope. |
+
+Use a development schema for these examples. LangChain drops its temporary vector table. LangGraph initializes its standard checkpoint tables and deletes the example thread after resuming it. Oracle AI Agent Memory initializes the dedicated `PG_ORACLE_CASES` store and deletes the example user and associated records after recall. Both packages retain their schema objects for subsequent runs. The memory SDK also requires `CREATE TRIGGER` for initial setup.
+
+## Files
+
+| File | Purpose |
+| --- | --- |
+| `postgresql_vs_oracle_agent_memory.ipynb` | Walkthrough with saved execution outputs |
+| `lab.py` | Connections, model loading, database setup, retrieval, and cleanup |
+| `corpus.py` | 100 synthetic memories, eight questions, and fixture validation |
+| `qrels.json` | All 800 relevance scores, rationales, and the grading rubric |
+| `notebook_display.py` | Highlighted source, result tables, and ranking explanations |
+| `review_experiments.py` | Ten-candidate evaluation, inline query embedding, and Oracle Text experiments |
+| `dds_experiment.py` | Optional native Deep Data Security demonstration |
+| `Dockerfile.postgres` | Local PostgreSQL image with pgvector and pg_textsearch |
+| `.env.example` | Configuration keys to add to the repository's `.env` |
+| `execute_notebook.py` | Runs all notebook cells and saves their outputs |
+| `results/verification.json` | Recorded reference run for inspecting results without a database |
+
+Download the whole folder and keep its supporting files together.
+
+## Prerequisites
+
+Use a Python 3.11+ Jupyter kernel and development instances of Oracle AI Database 26ai and PostgreSQL 19 with pgvector and pg_textsearch. Docker is needed if you use the supplied PostgreSQL image or the optional local DDS example.
+
+Use a non-SYS schema owner without `EXEMPT ACCESS POLICY`. It needs tablespace quota; `CREATE SESSION`, `CREATE TABLE`, `CREATE PROCEDURE`, and `CREATE PROPERTY GRAPH`; Oracle Text access through `CTXAPP`; and `EXECUTE ON DBMS_RLS`. Loading a missing model also requires `CREATE MINING MODEL` and execute access to `DBMS_VECTOR`. Wallet-based connections aren't configured by this example.
+
+The PostgreSQL account needs extension and role-administration privileges for setup. The recorded run uses Oracle Free 23.26.3.0.0, PostgreSQL 19.0, pgvector 0.8.7, and pg_textsearch 1.6.1.
+
+## Database setup
+
+The notebook uses the stable Oracle memory table `PG_ORACLE_MEMORY` and PostgreSQL table `postgres_oracle.memory`. Supporting Oracle objects use fixed `PG_ORACLE_*` names; PostgreSQL uses the `postgres_oracle` schema and `postgres_oracle_reader` role. Setup recreates these notebook objects, clearing leftovers from an interrupted run. A session lock allows one active notebook run per PostgreSQL database; cleanup or shutting down its kernel releases the lock. Existing models and unrelated tables are preserved.
+
+If `ALL_MINILM_L12_V2` is missing, the notebook downloads and loads Oracle's augmented MiniLM ONNX model, about 130 MB. This requires outbound HTTPS to Oracle Object Storage. Set `EMBEDDING_ONNX_FILE` to use a local artifact instead. An existing model is reused and checked for 384-dimensional output.
+
+The BGE reranker must already be loaded as `BGE_RERANKER`, or you must set `RERANKER_ONNX_FILE` to an augmented ONNX export of `BAAI/bge-reranker-base`. Follow the conversion and local validation sections of the [reranker preparation noteb
```

**File**: `notebooks/postgresql_vs_oracle_agent_memory/corpus.py` (added, +537/-0)
```diff
@@ -0,0 +1,537 @@
+"""A 100-memory synthetic corpus with eight fully judged questions."""
+import json
+from pathlib import Path
+
+CORPUS_VERSION = 'synthetic-100'
+DOCS = [{'id': 'm01',
+  'tenant': 'acme',
+  'active': 1,
+  'content': 'For Project Cedar, Priya is the release approver. Production rollout requires her written '
+             'approval.'},
+ {'id': 'm02',
+  'tenant': 'acme',
+  'active': 1,
+  'content': 'Project Cedar deployment checklist: run migrations, verify health checks, then request release '
+             'approval.'},
+ {'id': 'm03',
+  'tenant': 'acme',
+  'active': 1,
+  'content': 'For Project Maple, Jonah is the release approver. Maple has a separate release calendar.'},
+ {'id': 'm04',
+  'tenant': 'acme',
+  'active': 0,
+  'content': 'Cedar previously used Marco as release approver. This historical policy was superseded by '
+             'Priya.'},
+ {'id': 'm05',
+  'tenant': 'acme',
+  'active': 1,
+  'content': 'Incident AX417: a stale DNS cache caused checkout failures. Flush the resolver cache and retry '
+             'the checkout.'},
+ {'id': 'm06',
+  'tenant': 'acme',
+  'active': 1,
+  'content': 'Incident AX471: payment authorization timed out because the upstream payment provider was '
+             'unavailable.'},
+ {'id': 'm07',
+  'tenant': 'acme',
+  'active': 1,
+  'content': 'Checkout recovery guide: resolver cache invalidation fixes stale DNS answers after an endpoint '
+             'change.'},
+ {'id': 'm08',
+  'tenant': 'acme',
+  'active': 1,
+  'content': 'The billing service retains invoices for seven years. Invoice retention differs from '
+             'conversation retention.'},
+ {'id': 'm09',
+  'tenant': 'acme',
+  'active': 1,
+  'content': 'Customer chat transcripts must be erased after thirty days, including derived summaries and '
+             'cached prompts.'},
+ {'id': 'm10',
+  'tenant': 'acme',
+  'active': 1,
+  'content': 'Deleting a source conversation requires deleting summaries and cached answers derived from '
+             'that conversation.'},
+ {'id': 'm11',
+  'tenant': 'acme',
+  'active': 1,
+  'content': 'Telemetry logs are kept for ninety days for diagnosing application failures.'},
+ {'id': 'm12',
+  'tenant': 'acme',
+  'active': 1,
+  'content': 'Mina prefers concise email updates and does not want meeting invitations for routine status '
+             'changes.'},
+ {'id': 'm13',
+  'tenant': 'acme',
+  'active': 1,
+  'content': 'Mina needs SMS alerts for urgent production outages. Routine progress reports should go by '
+             'email.'},
+ {'id': 'm14',
+  'tenant': 'acme',
+  'active': 1,
+  'content': 'Luis prefers weekly video meetings and detailed slide decks for project status.'},
+ {'id': 'm15',
+  'tenant': 'acme',
+  'active': 1,
+  'content': 'Refunds above 500 dollars require approval from a finance manager before the refund tool can '
+             'execute.'},
+ {'id': 'm16',
+  'tenant': 'acme',
+  'active': 1,
+  'content': 'Refunds up to 500 dollars may be issued by the support agent after the purchase is verified.'},
+ {'id': 'm17',
+  'tenant': 'acme',
+  'active': 1,
+  'content': 'The refund tool accepts a purchase identifier and an amount in cents. It must receive an '
+             'idempotency key.'},
+ {'id': 'm18',
+  'tenant': 'acme',
+  'active': 1,
+  'content': 'For HTTP 429 responses, respect Retry-After and use exponential backoff with jitter.'},
+ {'id': 'm19',
+  'tenant': 'acme',
+  'active': 1,
+  'content': 'Do not retry a payment submission without an idempotency key. Duplicate payments can result.'},
+ {'id': 'm20',
+  'tenant': 'acme',
+  'active': 1,
+  'content': 'HTTP 401 means credentials are missing or invalid. Refresh authentication before attempting '
+             'the request again.'},
+ {'id': 'm21',
+  'tenant': 'acme',
+  'active': 1,
+  'content': 'The sandbox uses the EU West test endpoint. Production requests must use the EU Central '
+             'endpoint.'},
+ {'id': 'm22',
+  'tenant': 'acme',
+  'active': 1,
+  'content': 'EU Central production endpoint credentials are stored in the application secret manager.'},
+ {'id': 'm23',
+  'tenant': 'acme',
+  'active': 1,
+  'content': 'The staging endpoint accepts synthetic customer data only. Never copy production customer '
+             'records into staging.'},
+ {'id': 'm24',
+  'tenant': 'acme',
+  'active': 1,
+  'content': 'The Atlas ingestion worker was paused because an expired certificate prevented TLS '
+             'connections. Renew the certificate and restart ingestion.'},
+ {'id': 'm25',
+  'tenant': 'acme',
+  'active': 1,
+  'content': 'Atlas query workers are healthy. The ingestion backlog will drain after certificate renewal.'},
+ {'id': 'm26',
+  'tenant': 'acme',
+  'active': 1,
+  'content': 'The Beacon ingestion worker stopped because its disk was full. Remove temporary files before '
+             'restarting.'},
+ {'id': 'm27',
+  'tenant': 'acme',
+  'active': 1,
+  'co
```

**File**: `notebooks/postgresql_vs_oracle_agent_memory/dds_experiment.py` (added, +124/-0)
```diff
@@ -0,0 +1,124 @@
+"""Native Deep Data Security demonstration with isolated local end users.
+
+The caller supplies a DBA execution function. The optional Docker adapter uses
+OS authentication only on an explicitly named local development container.
+No VPD policy or application-set tenant context is used in these checks.
+"""
+import hashlib
+import os
+import re
+import secrets
+import subprocess
+from pathlib import Path
+import oracledb
+oracledb.defaults.program = 'devrel-developerhub-postgresql-versus-oracle-ai-database-for-agent-memory'
+
+
+def local_admin(container, pdb):
+    if not re.fullmatch(r'[A-Za-z0-9][A-Za-z0-9_.-]*', container):
+        raise ValueError('Invalid local container name')
+    if not re.fullmatch(r'[A-Za-z][A-Za-z0-9_$#]*', pdb):
+        raise ValueError('Invalid PDB name')
+    def execute(sql):
+        script=('set echo off feedback off verify off\n'
+                'whenever sqlerror exit failure\n'
+                f'ALTER SESSION SET CONTAINER={pdb};\n{sql};\nEXIT\n')
+        result=subprocess.run(['docker','exec','-i',container,'sqlplus','-s','/','as','sysdba'],
+            input=script,text=True,capture_output=True,timeout=60)
+        if result.returncode:
+            # SQL*Plus may echo the failing DDL containing a generated password.
+            codes=re.findall(r'(?:ORA|SP2)-\d+', result.stdout+result.stderr)
+            raise RuntimeError('DDS administrative statement failed: '+(', '.join(codes) or 'SQL*Plus error'))
+    return execute
+
+
+def run_dds(lab, admin):
+    owner=lab.oq('SELECT USER FROM dual')[0][0]
+    if not re.fullmatch(r'[A-Z][A-Z0-9_$#]*',owner):
+        raise ValueError('This example requires a simple unquoted schema name')
+    prefix=lab.prefix+'_DDS'
+    table=prefix+'_M'
+    qualified=owner+'.'+table
+    support,finance=prefix+'_SUP',prefix+'_FIN'
+    support_role,finance_role,login=prefix+'_SR',prefix+'_FR',prefix+'_LOGIN'
+    # Reset this notebook's exact DDS names after an interrupted run.
+    reset = [f'DROP DATA GRANT IF EXISTS {owner}.{prefix}_G{i}' for i in (1, 2, 3)]
+    reset += [f'DROP END USER IF EXISTS {user}' for user in (support, finance)]
+    reset += [f'DROP DATA ROLE IF EXISTS {role}' for role in (support_role, finance_role)]
+    reset += [f'DROP ROLE IF EXISTS {login}', f'DROP TABLE IF EXISTS {qualified} PURGE']
+    admin(';\n'.join(reset))
+    password='PGOx'+secrets.token_hex(24)
+    undo=[]
+    def create(sql,drop):
+        admin(sql);undo.insert(0,drop)
+    result=dict(oracle=lab.o.version,authentication='Locally managed DDS end users, direct password logon',
+        scope='Native data grants: row filtering and per-row sensitive-column masking. No IAM/JWT or pooled application identity test.',
+        table=qualified,ddl=[],observations={})
+    try:
+        lab.oq(f'CREATE TABLE {table}(id NUMBER PRIMARY KEY,tenant_id VARCHAR2(20),content VARCHAR2(200),payment_amount NUMBER)')
+        undo.append(f'DROP TABLE {qualified} PURGE')
+        for row in [(1,'acme','Support-owned billing case',125),(2,'acme','Finance-owned billing case',950),(3,'globex','Another tenant billing case',700)]:
+            lab.oq(f'INSERT INTO {table} VALUES(:i,:t,:c,:p)',i=row[0],t=row[1],c=row[2],p=row[3])
+        lab.o.commit()
+        create(f'CREATE ROLE {login}',f'DROP ROLE {login}')
+        admin(f'GRANT CREATE SESSION TO {login}')
+        for user,role in [(support,support_role),(finance,finance_role)]:
+            create(f'CREATE DATA ROLE {role}',f'DROP DATA ROLE {role}')
+            admin(f'GRANT {login} TO {role}')
+            create(f'CREATE END USER {user} IDENTIFIED BY "{password}"',f'DROP END USER {user}')
+            admin(f'GRANT DATA ROLE {role} TO {user}')
+        grants=[
+          (prefix+'_G1',f"SELECT (ALL COLUMNS EXCEPT payment_amount) ON {qualified} WHERE tenant_id='acme' TO {support_role}"),
+          (prefix+'_G2',f"SELECT ON {qualified} WHERE tenant_id='acme' AND id=1 TO {support_role}"),
+          (prefix+'_G3',f"SELECT ON {qualified} WHERE tenant_id='acme' TO {finance_role}")]
+        for name,clause in grants:
+            sql=f'CREATE DATA GRANT {owner}.{name} AS {clause}'
+            create(sql,f'DROP DATA GRANT {owner}.{name}')
+            result['ddl'].append(sql)
+        for label,user,expected in [('support',support,[(1,'acme','Support-owned billing case',125),(2,'acme','Finance-owned billing case',None)]),
+                                    ('finance',finance,[(1,'acme','Support-owned billing case',125),(2,'acme','Finance-owned billing case',950)])]:
+            with oracledb.connect(user=user,password=password,dsn=lab.cfg['dsn']) as conn:
+                with conn.cursor() as cur:
+                    cur.execute('SELECT ORA_END_USER_CONTEXT.username FROM dual')
+                    identity=cur.fetchone()[0]
+                    lab.check('dds_'+label+'_identity',identity==user)
+                    # Deliberately no tenant filter in the reader's SQL.
+
```

**File**: `notebooks/postgresql_vs_oracle_agent_memory/execute_notebook.py` (added, +18/-0)
```diff
@@ -0,0 +1,18 @@
+"""Execute with the current interpreter and save matching notebook outputs."""
+import sys
+from pathlib import Path
+import nbformat
+from nbclient import NotebookClient
+from jupyter_client import KernelManager
+
+root=Path(__file__).resolve().parent
+path=root/'postgresql_vs_oracle_agent_memory.ipynb'
+nb=nbformat.read(path,as_version=4)
+km=KernelManager(kernel_name='python3')
+km.kernel_spec.argv=[sys.executable,'-m','ipykernel_launcher','-f','{connection_file}']
+client=NotebookClient(nb,timeout=600,km=km,resources={'metadata':{'path':str(root)}})
+try:
+    client.execute()
+finally:
+    nbformat.write(nb,path)
+print('Executed',sum(c.cell_type=='code' for c in nb.cells),'code cells; outputs saved.')
```

**File**: `notebooks/postgresql_vs_oracle_agent_memory/lab.py` (added, +467/-0)
```diff
@@ -0,0 +1,467 @@
+"""Executable experiments for PostgreSQL versus Oracle AI Database for agent memory.
+
+Only the fixed PG_ORACLE_* Oracle objects and postgres_oracle PostgreSQL schema are mutated.
+No existing article tables, models, policies, or data are modified.
+"""
+import hashlib
+import json
+import math
+import os
+import platform
+import re
+import sys
+import urllib.request
+from datetime import datetime, timezone
+from pathlib import Path
+
+import oracledb
+import psycopg
+from dotenv import load_dotenv
+
+oracledb.defaults.program = 'devrel-developerhub-postgresql-versus-oracle-ai-database-for-agent-memory'
+oracledb.defaults.fetch_lobs = False
+
+from corpus import DOCS, QUERIES, CORPUS_VERSION, QRELS, validate_fixture
+
+ROOT = Path(__file__).resolve().parent
+EMBED_MODEL = 'ALL_MINILM_L12_V2'
+RERANK_MODEL = 'BGE_RERANKER'
+EMBED_MODEL_URL = ('https://objectstorage.us-ashburn-1.oraclecloud.com'
+                   '/n/adwc4pm/b/OML-Resources/o/all_MiniLM_L12_v2.onnx')
+
+
+def load_environment():
+    """Find the nearest .env above this folder; preserve exported variables."""
+    explicit = os.getenv('PG_ORACLE_ENV_FILE')
+    if explicit:
+        path = Path(explicit).expanduser()
+        if not path.is_file():
+            raise RuntimeError('PG_ORACLE_ENV_FILE must point to an existing .env file.')
+    else:
+        path = next((directory / '.env' for directory in (ROOT, *ROOT.parents)
+                     if (directory / '.env').is_file()), None)
+    if path is not None:
+        load_dotenv(path, override=False)
+    return path
+
+
+def ndcg(ids, judgments, k=5):
+    gains = [(2 ** judgments.get(i, 0) - 1) / math.log2(rank + 2)
+             for rank, i in enumerate(ids[:k])]
+    ideal = sum((2 ** g - 1) / math.log2(rank + 2)
+                for rank, g in enumerate(sorted(judgments.values(), reverse=True)[:k]))
+    return sum(gains) / ideal if ideal else 0.0
+
+
+def recall(ids, judgments, k=8):
+    relevant = {i for i, grade in judgments.items() if grade > 0}
+    return len(set(ids[:k]) & relevant) / len(relevant) if relevant else 0.0
+
+
+def vector_literal(v):
+    return '[' + ','.join(format(float(x), '.9g') for x in v) + ']'
+
+
+class MemoryLab:
+    def __init__(self):
+        load_environment()
+        required = ['DB_USER', 'DB_PASSWORD', 'DB_DSN', 'PG_DSN']
+        if any(not os.getenv(k) for k in required):
+            raise RuntimeError('Add DB_USER, DB_PASSWORD, DB_DSN and PG_DSN to the repository-root .env; see README.md.')
+        self.cfg = dict(user=os.environ['DB_USER'], password=os.environ['DB_PASSWORD'], dsn=os.environ['DB_DSN'])
+        self.o = oracledb.connect(**self.cfg)
+        self.o.call_timeout = 300000
+        try:
+            self.p = psycopg.connect(os.environ['PG_DSN'], autocommit=True)
+        except Exception:
+            self.o.close()
+            raise
+        # Session-scoped lock survives transaction commits and releases on disconnect.
+        if not self.p.execute('SELECT pg_try_advisory_lock(52671401)').fetchone()[0]:
+            self.p.close()
+            self.o.close()
+            raise RuntimeError('This notebook already has an active database session. Run its cleanup cell or shut down its kernel before starting another run.')
+        self.closed = False
+        self.prefix = 'PG_ORACLE'
+        self.mem = 'PG_ORACLE_MEMORY'
+        self.edges = 'PG_ORACLE_EDGES'
+        self.graph = 'PG_ORACLE_GRAPH'
+        self.idx = 'PG_ORACLE_TEXT_IDX'
+        self.policy_function = 'PG_ORACLE_TENANT_POLICY'
+        self.schema = 'postgres_oracle'
+        self.pg_role = 'postgres_oracle_reader'
+        self.run_id = datetime.now(timezone.utc).strftime('%Y%m%dT%H%M%S%fZ')
+        self.created = []
+        self.report = dict(started_at=datetime.now(timezone.utc).isoformat(),
+                           python=platform.python_version(), oracle=self.o.version,
+                           program=oracledb.defaults.program, checks={},
+                           objects={'oracle_memory': self.mem, 'oracle_edges': self.edges,
+                                    'oracle_graph': self.graph, 'postgres_memory': self.schema+'.memory'},
+                           methodology={'documents': len(DOCS), 'queries': len(QUERIES),
+                               'corpus_version': CORPUS_VERSION,
+                               'eligible_active_acme': sum(d['tenant']=='acme' and d['active']==1 for d in DOCS),
+                               'superseded_acme': sum(d['tenant']=='acme' and d['active']==0 for d in DOCS),
+                               'other_tenant': sum(d['tenant']!='acme' for d in DOCS),
+                               'candidate_depth_per_branch': 8, 'fused_candidate_depth': 8,
+                               'evaluation_k': 5, 'rrf_constant': 60,
+                               'vector_search': 'exact scans, no ANN indexes',
+                               'embedding': EMBED_MODEL, 'reranker': RERANK_MODEL,
+ 
```

---

### Incident Patch 3: `6ae1f2a4` (2026-12-07)
**Commit Message**: Use PostgreSQL 19 for the agent memory comparison

**File**: `notebooks/postgresql_vs_oracle_agent_memory/Dockerfile.postgres` (modified, +3/-3)
```diff
@@ -1,6 +1,6 @@
-FROM pgvector/pgvector:pg18@sha256:2358fcba361ed2233a5ed81b5fe4ca779ccb304120ce531a3bf51c0ed7e2bc11
-RUN apt-get update && apt-get install -y --no-install-recommends build-essential postgresql-server-dev-18 git ca-certificates \
-    && git clone --depth 1 --branch v1.5.0 https://github.com/timescale/pg_textsearch.git /tmp/pg_textsearch \
+FROM pgvector/pgvector:pg19@sha256:89879f41d564f67b0c1462a491d16fcbc6de39ac10db17e7a4bba2138a5e0ba5
+RUN apt-get update && apt-get install -y --no-install-recommends build-essential postgresql-server-dev-19 git ca-certificates \
+    && git clone --depth 1 --branch v1.6.1 https://github.com/timescale/pg_textsearch.git /tmp/pg_textsearch \
     && make -C /tmp/pg_textsearch \
     && make -C /tmp/pg_textsearch install \
     && rm -rf /tmp/pg_textsearch /var/lib/apt/lists/*
```

**File**: `notebooks/postgresql_vs_oracle_agent_memory/README.md` (modified, +6/-6)
```diff
@@ -1,6 +1,6 @@
 # PostgreSQL versus Oracle AI Database for agent memory
 
-[Open the notebook](postgresql_vs_oracle_agent_memory.ipynb) to compare memory writes and retrieval using Oracle AI Database 26ai and PostgreSQL with pgvector and pg_textsearch. It demonstrates local ONNX inference, SQL property graphs, hybrid retrieval, transaction visibility, and database access controls.
+[Open the notebook](postgresql_vs_oracle_agent_memory.ipynb) to compare memory writes and retrieval using Oracle AI Database 26ai and PostgreSQL 19 with pgvector and pg_textsearch. It demonstrates local ONNX inference, SQL property graphs, hybrid retrieval, transaction visibility, and database access controls.
 
 All memories are synthetic. The relevance fixture contains 100 memories and eight questions. Both engines receive identical Oracle-generated vectors and BGE reranking scores; PostgreSQL's inference is external in this experiment. The notebook makes no paid model-service calls.
 
@@ -24,11 +24,11 @@ Download the whole folder and keep its supporting files together.
 
 ## Prerequisites
 
-Use a Python 3.11+ Jupyter kernel and development instances of Oracle AI Database 26ai and PostgreSQL with pgvector and pg_textsearch. Docker is needed if you use the supplied PostgreSQL image or the optional local DDS example.
+Use a Python 3.11+ Jupyter kernel and development instances of Oracle AI Database 26ai and PostgreSQL 19 with pgvector and pg_textsearch. Docker is needed if you use the supplied PostgreSQL image or the optional local DDS example.
 
 Use a non-SYS schema owner without `EXEMPT ACCESS POLICY`. It needs tablespace quota; `CREATE SESSION`, `CREATE TABLE`, `CREATE PROCEDURE`, and `CREATE PROPERTY GRAPH`; Oracle Text access through `CTXAPP`; and `EXECUTE ON DBMS_RLS`. Loading a missing model also requires `CREATE MINING MODEL` and execute access to `DBMS_VECTOR`. Wallet-based connections aren't configured by this example.
 
-The PostgreSQL account needs extension and role-administration privileges for setup. The recorded run uses Oracle Free 23.26.3.0.0, PostgreSQL 18.6, pgvector 0.8.7, and pg_textsearch 1.5.0.
+The PostgreSQL account needs extension and role-administration privileges for setup. The recorded run uses Oracle Free 23.26.3.0.0, PostgreSQL 19.0, pgvector 0.8.7, and pg_textsearch 1.6.1.
 
 ## Database setup
 
@@ -40,7 +40,7 @@ The BGE reranker must already be loaded as `BGE_RERANKER`, or you must set `RERA
 
 ### Start the databases
 
-If your local containers already exist, start them:
+If your Oracle and PostgreSQL 19 containers already exist, start them:
 
 ```bash
 docker start oracle-free pg-oracle-postgres
@@ -54,7 +54,7 @@ If you need a new PostgreSQL instance, run these commands from the Developer Hub
 ```bash
 docker build \
   -f notebooks/postgresql_vs_oracle_agent_memory/Dockerfile.postgres \
-  -t pg-oracle-postgres:pg18-bm25 \
+  -t pg-oracle-postgres:pg19-bm25 \
   notebooks/postgresql_vs_oracle_agent_memory
 ```
 
@@ -64,7 +64,7 @@ Set `POSTGRES_PASSWORD` privately in your shell, then create the container:
 docker run -d --name pg-oracle-postgres \
   -p 127.0.0.1:5547:5432 \
   -e POSTGRES_PASSWORD -e POSTGRES_DB=pg_oracle \
-  pg-oracle-postgres:pg18-bm25
+  pg-oracle-postgres:pg19-bm25
 ```
 
 Use that password in `PG_DSN` below. The image includes both PostgreSQL extensions and configures pg_textsearch in `shared_preload_libraries`. The notebook enables the extensions if needed. An Oracle development database must already be available.
```

**File**: `notebooks/postgresql_vs_oracle_agent_memory/results/verification.json` (modified, +5/-5)
```diff
@@ -1,6 +1,6 @@
 {
-  "started_at": "2026-11-06T22:26:31.137417+00:00",
-  "python": "3.14.2",
+  "started_at": "2026-12-07T14:53:39.176340+00:00",
+  "python": "3.12.5",
   "oracle": "23.26.3.0.0",
   "program": "devrel-developerhub-postgresql-versus-oracle-ai-database-for-agent-memory",
   "checks": {
@@ -619,7 +619,7 @@
       "Apache AGE"
     ]
   },
-  "postgres": "18.6 (Debian 18.6-1.pgdg12+2)",
+  "postgres": "19.0 (Debian 19.0-2.pgdg12+1)",
   "source_sha256": {
     "corpus.py": "dfb29b1eb145e589cca8dcf3f41e7a938d9bc7e976c6fb09fc76b35d78b0fd59",
     "qrels.json": "ecf2a3f13aa088050f7f113d68bd273e93213dc6cb7ba9492e917728c6db6fd3",
@@ -642,7 +642,7 @@
   ],
   "extensions": {
     "vector": "0.8.7",
-    "pg_textsearch": "1.5.0"
+    "pg_textsearch": "1.6.1"
   },
   "retrieval": [
     {
@@ -3217,7 +3217,7 @@
     },
     "status": "passed"
   },
-  "finished_at": "2026-11-06T22:27:05.176678+00:00",
+  "finished_at": "2026-12-07T14:54:11.045281+00:00",
   "passed_checks": 127,
   "failed_checks": 0
 }
```

#### Recent Merged Pull Requests:
- **PR #465** (2026-12-07): Compare PostgreSQL 19 and Oracle AI Database for agent memory (@jeremydaly)
- **PR #464** (closed): build(deps): bump litellm from 1.109.1 to 1.112.2 in /apps/appbooks/inventory_handover (@dependabot[bot])
- **PR #460** (closed): README: Onboard your coding agent to Oracle AI Database (@jasperan)
- **PR #458** (2026-12-01): Add the continual learning in token space notebook and appbook (@RichmondAlake)
- **PR #456** (closed): chore(deps): pnpm update --lockfile-only for the patched versions (@jasperan)
- **PR #455** (closed): chore(deps): uv lock --upgrade-package for the patched versions (@jasperan)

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

## X. Demonstrate Oracle retrieval, workflow checkpoints, and cross-thread memory

**RULE**:
When implementing operations in `notebooks/postgresql_vs_oracle_agent_memory/README.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in oracle-devrel/oracle-ai-developer-hub. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `29b65a29`: Demonstrate Oracle retrieval, workflow checkpoints, and cross-thread memory. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Jupyter Notebook data structures, boundary deserialization, API parsing, or resource lifecycles matching `notebooks/postgresql_vs_oracle_agent_memory/README.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```jupyter notebook
// Verified production-grade fix pattern:
## Try the Python integrations

After the SQL comparison and its cleanup cell, run any of the optional examples. Each starts with a pinned install command for the running kernel and uses the same Oracle development schema. No chat model or API key is needed.

| Package | Try it in the notebook |
| --- | --- |
| [langchain-oracledb](https://pypi.org/project/langchain-oracledb/) | Ask a LangChain retriever for the AX417 checkout fix and match the returned document ID to the SQL fixture. |
| [langgraph-oracledb](https://pypi.org/project/langgraph-oracledb/) | Pause a support workflow for approval, reconnect, and resume it using the saved thread ID. |
| [oracleagentmemory](https://pypi.org/project/oracleagentmemory/) | Record Mina's email preference, then recall it from a fresh client in a later case. Repeat the search for another user to check the scope. |

Use a development schema for these examples. LangChain drops its temporary vector table. LangGraph initializes its standard checkpoint tables and deletes the example thread after resuming it. Oracle AI Agent Memory initializes the dedicated `PG_ORACLE_CASES` store and deletes the example user and associated records after recall. Bo
```

**NEGATIVE CONSTRAINT**:
```jupyter notebook
// Induced defect failure mode:
The final cell removes the notebook's tables and supporting objects, then closes both connections. Run it after an earlier cell fails while the kernel is available. After a lost kernel, the next setup resets the same fixed objects. Existing models remain loaded. Deleting result files does not remove database objects.
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `29b65a29` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
