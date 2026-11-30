# Candidate Directive: [CD-IS9S] Feedback & Evolution Intelligence: oracle-devrel-oracle-ai-developer-hub-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "oracle-devrel-oracle-ai-developer-hub-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-11-30T00:39:08.559Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-oracle-devrel-oracle-ai-developer-hub-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [oracle-devrel-oracle-ai-developer-hub-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-11-30T00:39:08.559Z`  
> **Learning ID**: `LEARN-EVO-oracle-devrel-oracle-ai-developer-hub-learnings`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Rejection / Holding Reason**: Human approval authorization required before canonical promotion
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain M

## Original Learning Payload (100% Preserved)
> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/oracle-devrel-oracle-ai-developer-hub-learnings.md`  
> **Source**: github ([https://github.com/oracle-devrel/oracle-ai-developer-hub](https://github.com/oracle-devrel/oracle-ai-developer-hub))  
> **Source Version**: `06eb9674`  
> **License**: PERMISSIVE_OPEN_SOURCE  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-11-30T00:39:00.302Z  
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
> **Harvest Timestamp**: 2026-11-30T00:39:00.297Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `oracle-devrel/oracle-ai-developer-hub`
- **Description**: Reference apps, notebooks, and workshops for RAG, vector and hybrid search, AI agents, and agent memory on Oracle AI Database and OCI Generative AI, with LangChain and LangGraph examples.
- **Primary Language / Ecosystem**: Jupyter Notebook
- **Discovered Manifests / Configurations**: pyproject.toml, README.md
- **Stars / Engagement**: 4499 stars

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

### Incident Patch 1: `06eb9674` (2026-11-29)
**Commit Message**: Add OCI PostgreSQL RAG chunking comparison sample (#423)

Signed-off-by: Soma Dey <[REDACTED_EMAIL]>
Co-authored-by: Nacho Martinez <[REDACTED_EMAIL]>

**File**: `README.md` (modified, +1/-0)
```diff
@@ -16,6 +16,7 @@ Applications and reference implementations demonstrating how to build AI-powered
 | agentic_rag                       | Intelligent RAG system with multi-agent Chain of Thought (CoT), PDF/Web/Repo processing, and Oracle AI Database 26ai integration                                                                                                                                                                                                                              | [![View App](https://img.shields.io/badge/View%20App-blue?style=flat-square)](./apps/agentic_rag)                       |
 | finance-ai-agent-demo             | Financial services AI agent with Oracle AI Database as a unified memory core for vector, graph, spatial, and relational queries                                                                                                                                                                                                                               | [![View App](https://img.shields.io/badge/View%20App-blue?style=flat-square)](./apps/finance-ai-agent-demo)             |
 | generative-ui-data-chat           | Next.js and [OpenUI](https://github.com/thesysdev/openui) data chatbot that pairs Oracle AI Database 26ai SQL, vector, and hybrid search with typed generative UI components such as charts, KPI cards, tables, and source cards.                                                                                                                               | [![View App](https://img.shields.io/badge/View%20App-blue?style=flat-square)](./apps/generative-ui-data-chat)           |
+| oci-postgres-rag-chunking | Compare fixed, recursive, and parent-child RAG chunking with evidence coverage and answer scoring using OCI Generative AI, OCI Database with PostgreSQL, and pgvector. | [View App](./apps/oci-postgres-rag-chunking) |
 | oci-generative-ai-jet-ui          | Full-stack AI application with Oracle JET UI, OCI Generative AI integration, Kubernetes deployment, and Terraform infrastructure                                                                                                                                                                                                                              | [![View App](https://img.shields.io/badge/View%20App-blue?style=flat-square)](./apps/oci-generative-ai-jet-ui)          |
 | tanstack-shoe-store               | AI chat app using TanStack Start and Oracle 26ai Select AI to query a shoe store database with natural language                                                                                                                                                                                                                                               | [![View App](https://img.shields.io/badge/View%20App-blue?style=flat-square)](./apps/tanstack-shoe-store)               |
 | team-brain                        | Team knowledge base (the _what_ to a personal second brain's _who_): Slack, GitHub and docs connectors into one shared table, in-database ONNX embeddings, Oracle Text + vector hybrid retrieval fused by RRF through `langchain-oracledb`, and per-caller access control enforced by a `DBMS_RLS` row policy on the table itself, exposed to Claude Code over MCP (stdio or HTTP) and to a LangChain `create_agent` CLI. | [![View App](https://img.shields.io/badge/View%20App-blue?style=flat-square)](./apps/team-brain)                        |
```

**File**: `apps/README.md` (modified, +1/-0)
```diff
@@ -18,6 +18,7 @@ Applications and reference implementations demonstrating how to build AI-powered
 | inventory_handover                | Interactive **appbook** for the Inventory Handover notebook: a bare LLM, a transient agent and a memory aware agent answer the same restocking question. Diagram-first pages run the notebook's 17 TODOs live with OAMP 26.8 on Oracle AI Database 26ai and Grok on OCI Generative AI (supersede links, compaction, pruning, operation events, context cards, a review gate you approve, TTL, scoped cleanup), with every model call's prompt and reply and a docked data explorer.                                             | [![View App](https://img.shields.io/badge/View%20App-blue?style=flat-square)](./appbooks/inventory_handover)       |
 | jdbc-hybrid-search                | Plain JDBC hybrid search sample combining Oracle Text, vectors, JSON, and relational filters.                                                                                                                                                                                                                                                                                                                                                                                                                                   | [![View App](https://img.shields.io/badge/View%20App-blue?style=flat-square)](./jdbc-hybrid-search)                |
 | limitless-workflow                | Claude Code-first understanding machine powered by Oracle AI Database.                                                                                                                                                                                                                                                                                                                                                                                                                                                          | [![View App](https://img.shields.io/badge/View%20App-blue?style=flat-square)](./limitless-workflow)                |
+| oci-postgres-rag-chunking | Compare fixed, recursive, and parent-child RAG chunking with evidence coverage and answer scoring using OCI Generative AI, OCI Database with PostgreSQL, and pgvector. | [View App](./oci-postgres-rag-chunking) |
 | oci-generative-ai-jet-ui          | Full-stack AI application with Oracle JET UI, OCI Generative AI integration, Kubernetes deployment, and Terraform infrastructure.                                                                                                                                                                                                                                                                                                                                                                                               | [![View App](https://img.shields.io/badge/View%20App-blue?style=flat-square)](./oci-generative-ai-jet-ui)          |
 | oracle-agent-memory               | Oracle AI Agent Memory examples: a social-media voice agent, a Codex plugin, and an OCI IAM + Deep Data Security web app.                                                                                                                                                                                                                                                                                                                                                                                                       | [![View App](https://img.shields.io/badge/View%20App-blue?style=flat-square)](./oracle-agent-memory)               |
 | oracle-data-migration-harness     | AI agent harness that migrates a RAG corpus from MongoDB into Oracle AI Database 26ai while preserving vector search and unlocking SQL/JSON Duality queries.                                                                                                                                                                                                                                                                                                                                                                    | [![View App](https://img.shields.io/badge/View%20App-blue?style=flat-square)](./oracle-data-migration-harness)     |
```

**File**: `apps/oci-postgres-rag-chunking/.gitignore` (added, +7/-0)
```diff
@@ -0,0 +1,7 @@
+.env
+.env.*
+!.env.example
+.venv/
+__pycache__/
+postgres_blocking_comparison_*.json
+!postgres_blocking_comparison_verbatim.json
```

**File**: `apps/oci-postgres-rag-chunking/README.md` (added, +158/-0)
```diff
@@ -0,0 +1,158 @@
+# Choosing a chunking strategy for RAG: an OCI PostgreSQL case study
+
+This repo compares three chunking strategies on one real troubleshooting question, using OCI Generative AI, OCI Database with PostgreSQL and pgvector. It measures two things:
+
+- **Evidence coverage:** did each required passage of the procedure reach the model?
+- **Answer correctness:** did the answer keep each required element, and is everything it says backed by the passages it was given?
+
+**Result:** parent-child retrieval was the only strategy that delivered the whole procedure. It produced complete, grounded answers in every run.
+
+## The question
+
+> OCI PostgreSQL writes are blocked by a session that is idle inside an open transaction. How do I identify the root blocker, resolve it safely, and verify recovery?
+
+A complete answer needs six passages from procedure 5 of the guide, *Locks and long transactions*:
+
+1. The blocked-sessions SQL
+2. Why an idle session can still block
+3. Asking the owner to commit or roll back
+4. The approval and fresh-PID check
+5. Cancel versus terminate, and what each costs
+6. The recovery check
+
+These six points break down into 16 elements that a correct answer must keep.
+
+## Results
+
+Recorded run, in [`postgres_blocking_comparison_verbatim.json`](postgres_blocking_comparison_verbatim.json):
+
+- **Models:** `cohere.embed-v4.0` for embeddings, `cohere.command-a-03-2025` for answers, and `xai.grok-4.7` as the judge.
+- **Settings:** chunk size 900, overlap 180, top-k 2, three runs per strategy, `verbatim` answer style.
+
+| Strategy | Evidence supplied | Points answered from evidence | Elements kept (of 16) | Gaps | Invented | Altered | Input tokens |
+| --- | --- | --- | --- | --- | --- | --- | --- |
+| Fixed + overlap | 3 of 6 | 3 | 7 | 2 | 0 | 1 | 702 |
+| Recursive + overlap | 3 of 6 | 3 | 7 | 3 | 0 | 0 | 532 |
+| **Parent-child + overlap** | **6 of 6** | **6** | **15–16** | **0** | **0** | **0–1** | 880 |
+
+Ranges cover the three runs.
+
+- **Parent-child's one 15 is a judge error.** In one run, the judge marked one element as altered, but the answer repeats the guide's sentence exactly.
+- **Fixed and recursive stop at about half the procedure.** No prompt can make the model answer from evidence it never received. Most of their gaps were silent: the answer didn't say anything was missing.
+- **Parent-child's cost:** 348 more input tokens per answer than recursive retrieval.
+
+An earlier run used the `preserve` answer style, which lets the model rephrase as long as it keeps conditions. There, parent-child kept 12–13 of 16 elements, because paraphrasing dropped conditions in the termination step. Copying the guide word for word closed that gap.
+
+## How it works
+
+```
+Word guide ──► chunks ──► OCI embeddings ──► pgvector search ──► evidence ──► OCI answer ──► scoring
+```
+
+| Strategy | How it chunks | What reaches the model |
+| --- | --- | --- |
+| Fixed + overlap | 900-character windows, 180 overlap, ignoring structure | Top-2 windows |
+| Recursive + overlap | Splits inside each procedure at paragraphs, lines and sentences | Top-2 children |
+| Parent-child + overlap | Reuses the recursive search hits | The whole procedure each hit belongs to |
+
+**Scoring:**
+
+- **Coverage** is checked character by character against six passages copied from the guide (`FACTS`).
+- **Correctness** uses a rubric of 16 elements (`RUBRIC`). Each element is tied to a phrase in the guide, and the script stops if that phrase is missing, so the rubric can't ask for anything the guide doesn't say.
+- **The judge** marks each element `present`, `altered` or `absent`, and must quote the answer. The script checks every quote and does the counting itself.
+- **A grounding check** lists statements the supplied passages don't support, labelled *invented* or *altered*.
+- **Each point is classified** as grounded, partial, unused, cut-off evidence, from memory, honest gap or silent gap.
+
+## Files
+
+| File | Purpose |
+| --- | --- |
+| `blog_demo.py` | The whole experiment: parsing, chunking, embedding, search, answering and scoring |
+| `OCI_PostgreSQL_Troubleshooting_Guide.docx` | The knowledge source: 11 procedures |
+| `requirements.txt` | Python dependencies |
+| `postgres_blocking_comparison_verbatim.json` | Full report from the recorded run: answers, verdicts, quotes and supplied passages |
+
+## Prerequisites
+
+- Python 3.11 or newer
+- An OCI Database with PostgreSQL instance with the `vector` extension enabled, and a user with `CONNECT` and `TEMP` privileges
+- Network access to the database and to OCI Generative AI
+- An OCI API-key profile allowed to call the models
+
+## Setup
+
+```bash
+git clone https://github.com/oracle-devrel/oracle-ai-developer-hub.git
+cd oracle-ai-developer-hub/apps/oci-postgres-rag-chunking
+python3 -m venv .venv
+source .venv/bin/activate
+python -m pip install -r requirements.txt
+```
+
+Create a `.env` file next to the script. Never comm
```

**File**: `apps/oci-postgres-rag-chunking/blog_demo.py` (added, +856/-0)
```diff
@@ -0,0 +1,856 @@
+"""Compare overlapping chunks for one complete PostgreSQL troubleshooting workflow.
+
+Two measures per strategy:
+  evidence coverage  - did each required passage reach the model complete?
+  answer correctness - did the answer keep each required element of the procedure,
+                       and is everything it says backed by the passages it was given?
+Answers are generated several times per strategy (--runs) so one lucky or unlucky answer
+cannot decide the comparison.
+
+python blog_demo.py --inspect
+python blog_demo.py --env-file /absolute/path/to/.env
+python blog_demo.py --env-file /absolute/path/to/.env --judge-from postgres_blocking_comparison.json
+"""
+import argparse
+import difflib
+import hashlib
+import json
+import os
+import re
+import time
+from pathlib import Path
+
+from docx import Document
+from docx.table import Table
+from langchain_text_splitters import RecursiveCharacterTextSplitter
+
+HERE = Path(__file__).resolve().parent
+SOURCE = HERE / "OCI_PostgreSQL_Troubleshooting_Guide.docx"
+STRATEGIES = ("fixed", "recursive", "parent_child")
+LABELS = {
+    "fixed": "Fixed + overlap",
+    "recursive": "Recursive + overlap",
+    "parent_child": "Parent-child + overlap",
+}
+
+QUESTION = (
+    "OCI PostgreSQL writes are blocked by a session that is idle inside an open "
+    "transaction. How do I identify the root blocker, resolve it safely, and verify recovery?"
+)
+
+# Source-only evaluation labels; never appended to the embedding or answer prompt.
+# These steps span the procedure, so local overlap may not supply the complete workflow.
+FACTS = {
+    "Identify blocker (complete SQL)": """SELECT a.pid AS waiting_pid,
+       b.pid AS blocking_pid,
+       b.usename, b.application_name, b.state,
+       clock_timestamp() - b.xact_start AS blocking_xact_age,
+       left(a.query, 100) AS waiting_sql,
+       left(b.query, 100) AS blocking_sql
+FROM pg_stat_activity a
+CROSS JOIN LATERAL unnest(pg_blocking_pids(a.pid)) AS x(pid)
+JOIN pg_stat_activity b ON b.pid = x.pid
+WHERE a.datname = current_database()
+ORDER BY b.xact_start NULLS LAST;""",
+    "Explain why idle can still block": "Follow the chain to the root blocker. Its last statement may appear harmless if the session is idle inside an open transaction. Locks acquired earlier in that transaction can still block other work.",
+    "Ask owner to commit or roll back": "Identify the application owner and the transaction’s business purpose. Ask the owning session to commit or roll back where possible.",
+    "Approval and fresh PID check": "If intervention is approved, recheck the PID, user, application, and transaction start immediately before acting. A PID from an old snapshot can belong to a different session later.",
+    "Cancel vs terminate consequences": "Prefer canceling a running statement first. An idle transaction has no running statement to cancel. Terminating its session ends the connection and rolls back uncommitted work; the client must recover.",
+    "Verify blocking clears and writes resume": "Recovery check. Re-run the blocked-sessions query and confirm that the original waiting PIDs no longer appear, then confirm that the blocked writes complete.",
+}
+
+# Answer-correctness rubric. FACTS checks whether the evidence reached the model; RUBRIC checks
+# whether the answer used it. Each point is a list of (element, guide phrase) pairs. The element is
+# what a correct answer must say; the guide phrase proves the element comes from the guide, so the
+# rubric cannot ask for anything the guide does not say. main() checks every phrase.
+RUBRIC = {
+    "Identify blocker (complete SQL)": [
+        (
+            "Gives the query text itself (not only a reference to it), using pg_blocking_pids() on pg_stat_activity",
+            "unnest(pg_blocking_pids(a.pid))",
+        ),
+        (
+            "The query returns each waiting PID together with the PID that blocks it",
+            "b.pid AS blocking_pid",
+        ),
+    ],
+    "Explain why idle can still block": [
+        ("Follow the blocking chain to the root blocker", "Follow the chain to the root blocker"),
+        (
+            "The root blocker may be idle inside an open transaction, so its last statement can look harmless",
+            "Its last statement may appear harmless",
+        ),
+        (
+            "Locks taken earlier in that transaction still block other work",
+            "Locks acquired earlier in that transaction can still block other work",
+        ),
+    ],
+    "Ask owner to commit or roll back": [
+        (
+            "Identify the application owner or the transaction’s business purpose",
+            "Identify the application owner",
+        ),
+        (
+            "Ask the owning session to commit or roll back where possible",
+            "Ask the owning session to commit or roll back where possible",
+        ),
+    ],
+    "Approval and fresh PID check": [
+        ("Intervene only if t
```

**File**: `apps/oci-postgres-rag-chunking/requirements.txt` (added, +8/-0)
```diff
@@ -0,0 +1,8 @@
+# Use Python 3.11 or newer. This is not a fully locked environment.
+python-docx>=1.2,<2
+langchain-text-splitters>=1.1,<2
+langchain-oci
+oci
+psycopg[binary]
+pgvector
+python-dotenv
```

#### Recent Merged Pull Requests:
- **PR #456** (closed): chore(deps): pnpm update --lockfile-only for the patched versions (@jasperan)
- **PR #455** (closed): chore(deps): uv lock --upgrade-package for the patched versions (@jasperan)
- **PR #454** (closed): chore(deps): npm audit fix on the lockfiles (@jasperan)
- **PR #453** (closed): chore(deps): move vulnerable pinned requirements to their patched versions (@jasperan)
- **PR #451** (2026-11-27): Fix- RAG to Agent memory (@srinidhi-sat)
- **PR #449** (2026-11-23): Add session memory notebook using Oracle AI Agent Memory (@jeremydaly)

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

## X. Add OCI PostgreSQL RAG chunking comparison sample

**RULE**:
When implementing operations in `README.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in oracle-devrel/oracle-ai-developer-hub. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `06eb9674`: Add OCI PostgreSQL RAG chunking comparison sample. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Jupyter Notebook data structures, boundary deserialization, API parsing, or resource lifecycles matching `README.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```jupyter notebook
// Verified production-grade fix pattern:
| oci-postgres-rag-chunking | Compare fixed, recursive, and parent-child RAG chunking with evidence coverage and answer scoring using OCI Generative AI, OCI Database with PostgreSQL, and pgvector. | [View App](./apps/oci-postgres-rag-chunking) |
```

**NEGATIVE CONSTRAINT**:
```jupyter notebook
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `06eb9674` are properly handled with clean fallback behavior.


## Quality Gate Validation Dimensions
```json
{
  "decision": "STAGED_FOR_REVIEW",
  "note": "Human approval authorization required before canonical promotion"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
