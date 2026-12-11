# Domain G — Architecture Intelligence: Architecture Intelligence: Ontos-AI/knowhere Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "Ontos-AI/knowhere",
  "source_url": "https://github.com/Ontos-AI/knowhere",
  "source_version": "fade7ecd",
  "license": "Apache-2.0",
  "timestamp": "2026-12-11T04:05:24.441Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-ontos-ai-knowhere",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [Ontos-AI/knowhere](https://github.com/Ontos-AI/knowhere) (Revision: `fade7ecd`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-11T04:05:24.441Z`  
> **Learning ID**: `learn-github-ontos-ai-knowhere`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: L (Deployment & Operations Intelligence), B (Product Intelligence), H (Technical Construction Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 65%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from Ontos-AI/knowhere:

# Forensic Learning Record (Deep Inspection): Ontos-AI/knowhere

> **Canonical Artifact**: `07_PROJECT_LEARNING/ontos-ai-knowhere-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/Ontos-AI/knowhere](https://github.com/Ontos-AI/knowhere))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-11T04:05:21.836Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `Ontos-AI/knowhere`
- **Description**: Knowhere extracts, parses, and outputs structured chunks ready for AI Agents and RAG.
- **Primary Language / Ecosystem**: Python
- **Discovered Manifests / Configurations**: pyproject.toml, README.md
- **Stars / Engagement**: 4311 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: pyproject.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `apps/api/alembic/versions/0b1c2d3e4f5a_add_demo_materialization_claim_state.py`
```
"""Add demo materialization claim state."""

from __future__ import annotations

from collections.abc import Sequence

from alembic import op
import sqlalchemy as sa


revision: str = "0b1c2d3e4f5a"
down_revision: str | Sequence[str] | None = "e4f5a6b7c8d9"
branch_labels: Sequence[str] | None = None
depends_on: Sequence[str] | None = None


def upgrade() -> None:
    op.add_column(
        "demo_materializations",
        sa.Column("status", sa.String(length=32), nullable=True),
    )
    op.add_column(
        "demo_materializations",
        sa.Column("claimed_at", sa.DateTime(), nullable=True),
    )
    op.execute(
        "UPDATE demo_materializations SET status = 'ready' WHERE status IS NULL"
    )
    op.alter_column(
        "demo_materializations",
        "status",
        existing_type=sa.String(length=32),
        nullable=False,
        server_default="ready",
    )
    op.alter_column(
        "demo_materializations",
        "document_id",
        existing_type=sa.String(length=36),
        nullable=True,
    )


def downgrade() -> None:
    op.alter_column(
        "demo_materializations",
        "document_id",
        existing_type=sa.String(length=36),
        nullable=False,
    )
    op.drop_column("demo_materializations", "claimed_at")
    op.drop_column("demo_materializations", "status")

```

### Core Architecture Module: `apps/api/alembic/versions/0d1e2f3a4b5c_add_webhook_milestone_identity.py`
```
"""Retain one outbox identity per logical job milestone or indexing attempt."""

from collections.abc import Sequence

from alembic import op
import sqlalchemy as sa

revision: str = "0d1e2f3a4b5c"
down_revision: str | None = "180b9b67f2a7"
branch_labels: Sequence[str] | None = None
depends_on: Sequence[str] | None = None


def upgrade() -> None:
    columns: set[str] = {column["name"] for column in sa.inspect(op.get_bind()).get_columns("webhook_events")}
    if "milestone_key" not in columns:
        op.add_column("webhook_events", sa.Column("milestone_key", sa.String(128), nullable=True))
    op.execute("CREATE UNIQUE INDEX IF NOT EXISTS uq_webhook_milestone_key ON webhook_events (milestone_key)")


def downgrade() -> None:
    raise RuntimeError("Retain stable milestone identity for compatible backend rollback")

```

### Core Architecture Module: `apps/api/app/api/v1/routes/webhook.py`
```
"""
Webhook API Routes

- GET /logs: Get webhook delivery history
- POST /trigger: Manually trigger webhook for a job
"""

from typing import Optional

from app.api.dependencies.auth import require_write_permission
from app.api.dependencies.current_user import with_current_user
from app.repositories.job_repository import JobRepository
from app.repositories.webhook_repository import WebhookRepository
from app.services.rate_limit.data_structures import CurrentUser
from fastapi import APIRouter, Depends, Query
from loguru import logger
from sqlalchemy.ext.asyncio import AsyncSession

from shared.core.database import get_db
from shared.core.exceptions.domain_exceptions import (
    NotFoundException,
    PermissionDeniedException,
    WebhookServiceException,
)
from shared.core.exceptions.knowhere_exception import KnowhereException
from shared.models.schemas.webhook import (
    WebhookLogList,
    WebhookLogResponse,
    WebhookTriggerRequest,
    WebhookTriggerResponse,
)
from shared.services.webhook import get_webhook_dispatcher

router = APIRouter(tags=["Webhook"])


@router.get("/logs", response_model=WebhookLogList, summary="Get Webhook Delivery Logs")
async def get_webhook_logs(
    job_id: Optional[str] = Query(None, description="Filter by Job ID"),
    page: int = Query(1, ge=1, description="Page number"),
    page_size: int = Query(20, ge=1, le=100, description="Page size"),
    current_user: CurrentUser = Depends(with_current_user),
    db: AsyncSession = Depends(get_db),
):
    """
    Get webhook delivery history logs.

    Returns a paginated list of webhook delivery attempts, optionally filtered by job_id.
    Each log entry includes the delivery status, duration, and response details.
    """
    try:
        repo = WebhookRepository()
        offset = (page - 1) * page_size
        logs, total = await repo.get_webhook_logs(
            db=db,
            user_id=current_user.user_id,
            job_id=job_id,
            limit=page_size,
            offset=offset,
        )

        return WebhookLogList(
            total=total,
            page=page,
            page_size=page_size,
            logs=[
                WebhookLogResponse(
                    id=log.id,
                    job_id=log.job_id,
                    webhook_url=log.webhook_url,
                    attempt_number=log.attempt_number,
                    request_payload=log.request_payload or {},
                    signature=log.signature,
                    idempotency_key=log.idempotency_key,
                    response_status_code=log.response_status_code,
                    response_body=log.response_body,
                    error_message=log.error_message,
                    duration_ms=log.duration_ms,
                    created_at=log.created_at,
                )
                for log in logs
            ],
        )
    except Exception as e:
        logger.error(f"Failed to get webhook logs: {e}")
        raise WebhookServiceException(
            internal_message=f"Failed to retrieve webhook logs: {str(e)}"
        )


@router.post(
    "/trigger",
    response_model=WebhookTriggerResponse,
    summary="Manually Trigger Webhook",
)
async def trigger_webhook(
    request: WebhookTriggerRequest,
    current_user: CurrentUser = Depends(with_current_user),
    _write_permission: None = Depends(require_write_permission),
    db: AsyncSession = Depends(get_db),
):
    """
    Manually trigger a webhook for a completed or failed job.

    This sends a webhook notification synchronously and returns the delivery result.
    Use this for testing or retrying failed webhook deliveries.
    """
    try:
        job_repo = JobRepository()

        # 1. Fetch Job
        job = await job_repo.get_job_by_id(db, request.job_id)
        if not job:
            raise NotFoundException(resource="Job", resource_id=request.job_id)

        # Verify ownership
        if str(job.user_id) != current_user.user_id:
            raise PermissionDeniedException(
                user_message="You don't have permission to trigger webhook for this job",
                required_permission="job:webhook:trigger",
            )

        # 2. Validation - client errors (400)
        if not job.is_terminal_state():
            from shared.core.exceptions.domain_exceptions import ValidationException

            raise ValidationException(
                user_message=f"Job must be in terminal state to trigger webhook. Current status: {job.status}",
                violations=[
                    {
                        "field": "job_id",
                        "description": f"Job status is '{job.status}', expected 'done' or 'failed'",
                    }
                ],
            )

        if not job.webhook_url:
            from shared.core.exceptions.webhook_exceptions import WebhookConfigException

            raise WebhookConfigException(
                internal_message=f"Job {request.job_id} does not have webhook_url configured",
                user_message="Job does not have a webhook URL configured. Configure webhook_url when creating the job.",
                details={"field": "webhook_url", "reason": "not_configured"},
            )

        # 3. Fetch existing WebhookEvent (Transactional Outbox)
        from sqlalchemy import select

        from shared.models.database.webhook import WebhookEvent

        result = await db.execute(
            select(WebhookEvent).where(WebhookEvent.job_id == request.job_id)
        )
        event = result.scalars().first()

        if not event:
            raise NotFoundException(
                resource="WebhookEvent",
                resource_id=request.job_id,
                internal_message=(
                    "No webhook event found for this job. Ensure the job has "
                    "completed and webhooks are configured."
                ),
            )

        dispatcher = get_webhook_dispatcher()
        delivery_result = await dispatcher.send_manual_webhook(db=db, event=event)

        # 5. Return response
        return WebhookTriggerResponse(
            success=delivery_result.success,
            status_code=delivery_result.status_code,
            response_body=None,  # Dispatcher doesn't return response body
            duration_ms=delivery_result.duration_ms,
            delivery_id=None,  # Manual trigger doesn't create delivery log
            error_message=delivery_result.error_message,
        )

    except KnowhereException:
        # Re-raise all known exceptions (NotFoundException, ValidationException, etc.)
        raise
    except Exception as e:
        raise WebhookServiceException(
            internal_message=f"Failed to trigger webhook: {str(e)}"
        )


# @router.post("/test-callback", summary="Test Webhook Callback Endpoint")
# async def test_webhook_callback(
#     request: Request,
#     payload: dict = Body(...),
# ):
#     """
#     Test endpoint to receive webhook callbacks.

#     Use this endpoint to verify webhook delivery. It logs receiving data
#     to the server console and returns the received payload.
#     """
#     # Log the event
#     logger.info("🔔 [Test Callback] Webhook Received!")
#     logger.info(f"Headers: {dict(request.headers)}")
#     logger.info(f"Payload: {payload}")

#     return {
#         "status": "received",
#         "timestamp": datetime.utcnow().isoformat(),
#         "payload": payload,
#         "received_headers": {k: v for k, v in request.headers.items() if k.lower().startswith("x-") or k.lower() == "user-agent"},
#     }

```

### Core Architecture Module: `apps/api/app/api/v1/routes/webhook_secrets.py`
```
"""
Webhook Secrets API Routes

Endpoints for managing user webhook signing secrets.
"""

from typing import List, Optional

from app.api.dependencies.auth import require_write_permission
from app.api.dependencies.current_user import with_current_user
from app.services.rate_limit.data_structures import CurrentUser
from fastapi import APIRouter, Depends
from pydantic import BaseModel, Field
from sqlalchemy.ext.asyncio import AsyncSession

from shared.core.database import get_db
from shared.core.exceptions.domain_exceptions import NotFoundException
from shared.repositories.webhook_secret_repository import WebhookSecretRepository

router = APIRouter(tags=["Webhook Secrets"])


# --- Request/Response Schemas ---


class SecretCreateRequest(BaseModel):
    """Request to create a new webhook secret."""

    endpoint: Optional[str] = Field(
        None,
        description="Optional endpoint URL. If omitted, creates a default account secret.",
    )


class SecretResponse(BaseModel):
    """Webhook secret response (masked)."""

    id: str = Field(..., description="Secret ID (ws_...)")
    endpoint: Optional[str] = Field(
        None, description="Endpoint URL or null for default"
    )
    secret_masked: str = Field(..., description="Masked secret (whsec_****...)")
    status: str = Field(..., description="'active' or 'revoked'")
    created_at: str = Field(..., description="Creation timestamp (ISO 8601)")


class SecretFullResponse(SecretResponse):
    """Webhook secret response with full value (creation only)."""

    secret: str = Field(..., description="Secret value")


class SecretListResponse(BaseModel):
    """List of webhook secrets."""

    secrets: List[SecretResponse]
    total: int


# --- Helper Functions ---


def mask_secret(secret: str) -> str:
    """Mask a secret, showing only prefix and last 4 chars."""
    if len(secret) <= 12:
        return secret[:6] + "****"
    return secret[:6] + "****" + secret[-4:]


def to_response(secret) -> SecretResponse:
    """Convert WebhookSecret to masked response model."""
    # For masked display, we rely on the ID if raw is not available to verify
    raw_secret = getattr(secret, "_raw_secret", None)
    masked = mask_secret(raw_secret) if raw_secret else f"whsec_****...{secret.id[-4:]}"

    return SecretResponse(
        id=secret.id,
        endpoint=secret.endpoint,
        secret_masked=masked,
        status=secret.status,
        created_at=secret.created_at.isoformat(),
    )


def to_full_response(secret) -> SecretFullResponse:
    """Convert WebhookSecret to full response model (creation only)."""
    raw_secret = getattr(secret, "_raw_secret", None)
    if not raw_secret:
        # Should not happen during creation, but as safeguard
        raise ValueError("Cannot create full response without raw secret")

    masked = mask_secret(raw_secret)

    return SecretFullResponse(
        id=secret.id,
        endpoint=secret.endpoint,
        secret=raw_secret,
        secret_masked=masked,
        status=secret.status,
        created_at=secret.created_at.isoformat(),
    )


# --- API Endpoints ---


@router.get("", response_model=SecretListResponse, summary="List Webhook Secrets")
async def list_secrets(
    current_user: CurrentUser = Depends(with_current_user),
    db: AsyncSession = Depends(get_db),
):
    """
    List all webhook secrets for the current user.

    Returns masked secrets by default. Use POST to create new secrets
    and see the full value (one-time display).
    """
    repo = WebhookSecretRepository()
    secrets = await repo.list_secrets(db, current_user.user_id)

    return SecretListResponse(
        secrets=[to_response(s) for s in secrets],
        total=len(secrets),
    )


@router.post(
    "",
    response_model=SecretResponse | SecretFullResponse,
    summary="Create Webhook Secret",
)
async def create_secret(
    request: SecretCreateRequest,
    current_user: CurrentUser = Depends(with_current_user),
    _write_permission: None = Depends(require_write_permission),
    db: AsyncSession = Depends(get_db),
):
    """
    Create a new webhook secret.

    If no endpoint is specified, creates a default account-level secret.
    The full secret value is returned ONLY in this response (one-time display).
    """
    repo = WebhookSecretRepository()

    # Check if secret already exists for this endpoint
    existing = await repo.get_active_secret(db, current_user.user_id, request.endpoint)
    if existing:
        # Return existing secret (masked, because we can't decrypt for display)
        # Type verification: This returns SecretResponse, which is valid for the union return type
        return to_response(existing)

    # Create new secret
    secret = await repo.create_secret(db, current_user.user_id, request.endpoint)

    # Return with raw secret visible (one-time)
    return to_full_response(secret)


@router.delete("/{secret_id}", summary="Revoke Webhook Secret")
async def revoke_secret(
    secret_id: str,
    current_user: CurrentUser = Depends(with_current_user),
    _write_permission: None = Depends(require_write_permission),
    db: AsyncSession = Depends(get_db),
):
    """
    Revoke a webhook secret immediately.

    Revoked secrets cannot be used for signing. This action is irreversible.
    """
    repo = WebhookSecretRepository()

    success = await repo.revoke_secret(db, secret_id, current_user.user_id)

    if not success:
        raise NotFoundException(
            resource="WebhookSecret",
            resource_id=secret_id,
        )

    return {"status": "revoked", "id": secret_id}

```

### Core Architecture Module: `apps/api/app/core/__init__.py`
```
"""Unified imports for API core modules.

Configuration, Redis management, and other shared functionality should be
imported from the shared package.
"""

# Import shared infrastructure from the shared package.
from shared.core.config import app_config, redis_config_manager, redis_pool_manager
from shared.core.constants import (
    APIConstants,
    BusinessConstants,
    ProcessingConstants,
    SystemConstants,
)
from shared.core.database import get_db
from shared.core.logging import setup_logging
from shared.core.security import get_password_hash, verify_password

# Response helpers remain API-specific.
from .response import ResponseCode

# Backward-compatible alias.
settings = app_config

__all__ = [
    # Configuration
    "app_config",
    "settings",  # Backward-compatible alias
    # Redis
    "redis_config_manager",
    "redis_pool_manager",
    # Database
    "get_db",
    # Security
    "get_password_hash",
    "verify_password",
    # Response handling
    "ResponseCode",
    # Constants
    "SystemConstants",
    "BusinessConstants",
    "APIConstants",
    "ProcessingConstants",
    # Logging
    "setup_logging",
]

```

### Core Architecture Module: `apps/api/app/core/exception_handlers.py`
```
"""
Global Exception Handlers for the Knowhere API.

=============================================================================
SECURITY: THE "4xx vs 5xx" MESSAGE PATTERN
=============================================================================

This module enforces the dual-message pattern for all exceptions:

    - `internal_message`: Technical details for LOGS ONLY. NEVER sent to client.
    - `user_message`:     Safe message for CLIENT. ALWAYS sent to user.

The `knowhere_exception_handler` is the central point that:
    1. Logs `internal_message` for debugging (server-side only)
    2. Returns `user_message` to the client (via to_dict)
    3. NEVER leaks internal_message to the response

=============================================================================

All exceptions are converted to KnowhereException and handled uniformly.
This ensures clients always receive a consistent, secure JSON response.

Architecture:
    1. Each handler converts its exception type to a KnowhereException subclass
    2. All handlers delegate to `knowhere_exception_handler` for actual response
    3. Internal details are logged but NEVER sent to client

Response Format:
    {
        "success": false,
        "error": {
            "code": "INVALID_ARGUMENT",
            "message": "<user_message>",  // NEVER internal_message
            "request_id": "req_abc123",
            "details": {...}  // Optional, schema varies by exception type
        }
    }

Exception Sources:
    - KnowhereException: Raised explicitly by our code (domain exceptions)
    - HTTPException: Raised by FastAPI/Starlette for HTTP-level errors
        - 401: Missing/invalid auth header
        - 403: Permission denied by middleware
        - 404: Route not found
        - 405: Method not allowed
    - RequestValidationError: Raised by Pydantic when request body/params invalid
    - Exception: Unexpected errors (bugs, syntax errors, external failures)
"""

import uuid
from collections.abc import Awaitable, Callable, Mapping
from typing import List, cast

from fastapi import FastAPI, HTTPException, Request
from fastapi.exceptions import RequestValidationError
from fastapi.responses import JSONResponse
from loguru import logger
from starlette.exceptions import HTTPException as StarletteHTTPException

from shared.core.exceptions import (
    KnowhereException,
    UnknownException,
    ValidationException,
)
from shared.core.exceptions.domain_exceptions import (
    LLMServiceException,
    RateLimitException,
    UnavailableException,
    Violation,
)
from shared.core.logging import LogEvent
from shared.core.response import ErrorCodeMapper
from shared.services.retrieval.required_query_embedding import RequiredQueryEmbeddingException


def _get_request_id(request: Request) -> str:
    """Extract request ID from state/header or generate one for tracing."""
    state_request_id = getattr(request.state, "request_id", None)
    if isinstance(state_request_id, str) and state_request_id:
        return state_request_id

    header_request_id = request.headers.get("X-Request-ID")
    if header_request_id:
        request.state.request_id = header_request_id
        return header_request_id

    generated_request_id = str(uuid.uuid4())
    request.state.request_id = generated_request_id
    logger.bind(
        event=LogEvent.CORRELATION_REQUEST_ID_MISSING.value,
        request_id=generated_request_id,
    ).info("Request ID generated (missing upstream ID)")
    return generated_request_id


async def knowhere_exception_handler(
    request: Request,
    exc: KnowhereException,
    *,
    response_headers: Mapping[str, str] | None = None,
) -> JSONResponse:
    """
    This handler enforces the separation between:
    - `internal_message`: Logged for debugging (NEVER in response)
    - `user_message`: Returned to client (via to_client)

    The response ONLY contains `user_message` via exc.to_client().
    The logs contain full exception details via exc.logging().

    ==========================================================================

    This is the ONLY place that builds the actual response.
    All other handlers convert their exceptions and delegate here.

    Logging:
        - Uses exc.logging() which automatically includes context (request_id, etc.)
        - 5xx: ERROR level with internal_message and stack trace
        - 4xx: WARNING level with user_message

    The `original_exception` field is used to:
        1. Log the underlying cause for debugging (e.g., Redis timeout)
        2. Include stack trace in logs without exposing to client
        3. Wrap unexpected exceptions while preserving debug info
    """
    request_id = _get_request_id(request)

    # Use canonical logging method and force request_id presence in logs
    exc.logging(request_id=request_id)

    # Always include request ID header for client-side correlation
    # Preserve framework-provided headers such as ``Allow: POST`` for 405
    # responses and ``WWW-Authenticate`` for authentication challenges.
    headers = dict(response_headers or {})
    headers["X-Request-ID"] = request_id
    retry_after = (exc.details or {}).get("retry_after")
    if retry_after:
        headers["Retry-After"] = str(retry_after)

    # Add rate limit headers when the exception is a RateLimitException
    if isinstance(exc, RateLimitException):
        details = exc.details or {}
        if "limit" in details:
            headers["X-RateLimit-Limit"] = str(details["limit"])
        if "remaining" in details:
            headers["X-RateLimit-Remaining"] = str(details["remaining"])
        if "reset" in details:
            headers["X-RateLimit-Reset"] = str(details["reset"])
        if "retry_after" in details:
            headers["Retry-After"] = str(details["retry_after"])
        if "period" in details:
            headers["X-RateLimit-Period"] = str(details["period"])

    # SECURITY: to_client() returns user_message, NEVER internal_message
    return JSONResponse(
        status_code=exc.http_status_code,
        content=exc.to_client(request_id),
        headers=headers,
    )


async def http_exception_handler(request: Request, exc: HTTPException) -> JSONResponse:
    """
    Convert FastAPI/Starlette HTTPException to KnowhereException.

    When does HTTPException occur?
        - 401: Auth middleware rejects request (missing/invalid token)
        - 403: Permission check fails
        - 404: No route matches the path
        - 405: HTTP method not allowed for this route
        - 422: Handled separately by validation_exception_handler

    Security: HTTPException.detail may contain sensitive info from middleware.
    We use a generic user_message and log the original detail internally.
    """
    # Convert HTTP status to ErrorCode using the canonical mapping
    code = ErrorCodeMapper.get_error_code_from_http_status(exc.status_code)

    # Check for specific FastAPI Users error codes in detail
    detail_str = str(exc.detail) if exc.detail else ""

    # Map FastAPI Users error codes to user-friendly messages
    fastapi_users_messages = {
        "REGISTER_USER_ALREADY_EXISTS": "This email is already registered. Please log in or use a different email.",
        "LOGIN_BAD_CREDENTIALS": "Invalid email or password.",
        "LOGIN_USER_NOT_VERIFIED": "Please verify your email before logging in.",
        "RESET_PASSWORD_BAD_TOKEN": "Password reset link is invalid or expired.",
        "VERIFY_USER_BAD_TOKEN": "Email verification link is invalid or expired.",
        "VERIFY_USER_ALREADY_VERIFIED": "Your email is already verified.",
    }

    # Try to match FastAPI Users error code
    user_message = None
    for error_code, message in fastapi_users_messages.items():
        if error_code in detail_str:
            user_message = message
            break

    # Generic safe messages for each status (fallback)
    if user_message is None:
        safe_messages = {
            400: "Bad request",
            401: "Authentication required",
            403: "Permission denied",
            404: "Resource not found",
            405: "Method not allowed",
            409: "Conflict",
            429: "Too many requests",
            500: "Internal server error",
            502: "Bad gateway",
            503: "Service unavailable",
            504: "Gateway timeout",
        }
        user_message = safe_messages.get(exc.status_code, "An error occurred")

    # Create KnowhereException with internal_message for logs, user_message for response
    knowhere_exc = KnowhereException(
        code=code,
        internal_message=f"HTTPException detail: {exc.detail}",  # For logs
        user_message=user_message,  # For client
    )

    # Delegate to central handler
    return await knowhere_exception_handler(
        request,
        knowhere_exc,
        response_headers=exc.headers,
    )


async def validation_exception_handler(
    request: Request, exc: RequestValidationError
) -> JSONResponse:
    """
    Convert Pydantic validation errors to ValidationException.

    When does RequestValidationError occur?
        - Request body doesn't match Pydantic model
        - Query/path parameters fail validation
        - Type coercion fails (e.g., string where int expected)

    The violations array IS safe to expose as it describes client input issues.
    This is a 4xx error, so user_message is passed directly to client.
    """
    # Transform Pydantic errors into violations format
    violations: List[Violation] = []
    for error in exc.errors():
        field = ".".join(str(loc) for loc in error.get("loc", []))
        violations.append(
            {
                "field": field,
                "description": error.get("msg", "Validation failed"),
            }
        )

    # Create ValidationException with user_message that client will see
    validation_exc = ValidationException(
        user_message="Request validation failed",
        violations=violations,
   
```

### Core Architecture Module: `apps/api/app/core/middleware/__init__.py`
```
"""Middleware exports."""

from .cors import setup_cors
from .logging import LoggingMiddleware

__all__ = ["setup_cors", "LoggingMiddleware"]

```

### Core Architecture Module: `apps/api/app/core/middleware/cors.py`
```
"""CORS middleware."""

from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware


def setup_cors(app: FastAPI) -> None:
    """Configure the CORS middleware."""

    app.add_middleware(
        CORSMiddleware,
        allow_origins=["*"],  # Production should scope this to explicit origins.
        allow_credentials=True,
        allow_methods=["*"],
        allow_headers=["*"],
    )

```

### Core Architecture Module: `apps/api/app/core/middleware/logging.py`
```
"""
Request logging middleware with structured logging support.
Pure ASGI implementation to avoid BaseHTTPMiddleware body buffering.
"""

import uuid

from starlette.types import ASGIApp, Message, Receive, Scope, Send

from shared.core.logging import log_context
from shared.services.retrieval.lexical.stage_observer import StageObserver

SKIP_PATHS = {"/health", "/api/health"}


class LoggingMiddleware:
    """Request logging middleware with structured context propagation."""

    def __init__(self, app: ASGIApp) -> None:
        self.app = app

    async def __call__(self, scope: Scope, receive: Receive, send: Send) -> None:
        if scope["type"] != "http":
            await self.app(scope, receive, send)
            return

        path = scope.get("path", "")
        if path in SKIP_PATHS:
            await self.app(scope, receive, send)
            return

        # Extract or generate request_id
        headers = dict(
            (k.decode("latin-1"), v.decode("latin-1"))
            for k, v in scope.get("headers", [])
        )
        request_id = headers.get("x-request-id", str(uuid.uuid4()))

        # Make request_id available via request.state.request_id
        # scope["state"] must be a plain dict — Starlette's Request.state
        # wraps it in a State object for attribute access.
        scope.setdefault("state", {})
        scope["state"]["request_id"] = request_id

        async def send_wrapper(message: Message) -> None:
            if message["type"] == "http.response.start":
                # Inject X-Request-ID header
                raw_headers = [
                    (k, v)
                    for k, v in message.get("headers", [])
                    if k.lower() != b"x-request-id"
                ]
                raw_headers.append((b"x-request-id", request_id.encode("latin-1")))
                message["headers"] = raw_headers
            await send(message)

        with log_context(request_id=request_id), StageObserver.bindRequest(
            request_id, isRetry=path.endswith("/indexing/retry")
        ):
            await self.app(scope, receive, send_wrapper)

```

### Core Architecture Module: `apps/api/app/core/middleware/telemetry.py`
```
"""Anonymous aggregate telemetry middleware."""

from __future__ import annotations

import time

from starlette.types import ASGIApp, Message, Receive, Scope, Send

from shared.services.telemetry.api_metrics import ApiRequestTelemetryMetrics


class ApiTelemetryMiddleware:
    """Record bounded API request metrics without request payloads or raw paths."""

    def __init__(self, app: ASGIApp, *, metrics: ApiRequestTelemetryMetrics) -> None:
        self.app = app
        self.metrics = metrics

    async def __call__(self, scope: Scope, receive: Receive, send: Send) -> None:
        if scope["type"] != "http":
            await self.app(scope, receive, send)
            return

        status_code = 500
        started_at = time.perf_counter()

        async def send_wrapper(message: Message) -> None:
            nonlocal status_code
            if message["type"] == "http.response.start":
                status_code = int(message.get("status", 500))
            await send(message)

        try:
            await self.app(scope, receive, send_wrapper)
        finally:
            elapsed_ms = (time.perf_counter() - started_at) * 1000
            self.metrics.record(status_code=status_code, latency_ms=elapsed_ms)

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #618** (2026-12-10): **[Bug]: PDF ingestion aborts when TOC extraction rejects the confirmed start page**
  *Symptoms*: ### Affected area  Worker, document parsing  ### What happened  A PDF processed with the Page Memory track failed during document profiling before indexing began. The TOC confirmation pass accepted page 2 as the start. The extraction pass scanned pages 2–6, classified page 2 as non-TOC, and returned 23 TOC entries from page 3. The boundary check stopped at page 2 and discarded all 23 entries. The job surfaced as an `UNKNOWN` parse failure.  ```text RuntimeError: VLM TOC extractor returned no entries for confirmed TOC pages ```  ### What I expected  When the two passes disagree on the start page, the worker should recover a verified TOC start or continue with the existing no-TOC behavior so the PDF can finish parsing and become searchable.  ### Reproduction steps  Use a PDF profiling fixture with stubbed VLM responses to reproduce the sequence observed in the worker logs.  1. Return page 2 as the confirmed TOC start. 2. For the extraction batch over pages 2–6, mark page 3 as TOC with entries and mark pages 2, 4, 5, and 6 as non-TOC. 3. Run Page Memory profiling. The boundary check keeps zero TOC entries, and the document-processing job fails before indexing.  ### Additional context  Observed on a hosted production retry on December 9, 2026. Related issue #321 records a JSON decoding error with the same final exception.

- **Issue #501** (2026-11-06): **[Bug]: V2 full ingestion omits page images for short scanned PDFs**
  *Symptoms*: ## Affected area  REST API, Worker, Document parsing  ## Summary  A one-page, image-only PDF without a table of contents completed a V2 full ingestion job with status `done`. Knowhere classified it as scanned, then used the whole-document path. The result contained one `page` chunk with an empty body, zero page images, and no page asset references. A downstream agent received no content from which to read the scanned fields.  Scanned PDFs should use page-based processing regardless of page count and expose readable page images with page references. A short, text-based PDF without a table of contents can continue to use the whole-document path.  ## Reproduction steps  1. Create a one-page PDF containing only a raster image with legible synthetic text. Use a PDF without a table of contents or a selectable text layer. 2. Submit it through `POST /v2/jobs` with `ingestion_mode: "full"` and complete the file upload. 3. Wait for `done`, then inspect the result archive and published document chunks. Check whether the page chunk contains a page image reference and whether the referenced image is readable.  ## Acceptance criteria  - A one-page scanned PDF produces a readable image for page 1, with its reference available in the published chunks and its image included in the result archive. - Scanned PDFs use page-based processing on both sides of the five-page threshold. - A short, text-based PDF without a table of contents still returns its original text through the whole-document pat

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

### Incident Patch 1: `fade7ecd` (2026-12-11)
**Commit Message**: Merge pull request #623 from Ontos-AI/fix/wangbinqi/bound-document-worker-batches

Bound document worker subprocesses and unblock publication

**File**: `apps/api/tests/contract/test_lexical_input_budget_contract.py` (modified, +45/-3)
```diff
@@ -30,7 +30,7 @@ def admit(*, scope: LexicalScope, native: object, updateWarmIndexRecency: bool =
     monkeypatch.setattr(getattr(worker, "coordination"), "ensureIndex", admit)
 
 
-@pytest.mark.parametrize("shape", ["content", "metadata", "legacy_search", "empty_rows"])
+@pytest.mark.parametrize("shape", ["content", "metadata", "empty_rows"])
 def test_native_raw_input_budget_rejects_before_any_canonical_orm_load(
     parsedRuntime: tuple[Engine, str], monkeypatch: pytest.MonkeyPatch, shape: str,
 ) -> None:
@@ -48,8 +48,6 @@ def test_native_raw_input_budget_rejects_before_any_canonical_orm_load(
             chunk.content = "A" * 40_000
         elif shape == "metadata":
             chunk.chunk_metadata = {"empty_values": [""] * 4_000}
-        elif shape == "legacy_search":
-            chunk.term_search_text = "legacy" * 16_384
         else:
             db.add_all([DocumentChunk(id=f"empty-{number}", chunk_id=f"empty-{number}",
                 user_id=chunk.user_id, namespace=chunk.namespace, document_id=chunk.document_id,
@@ -90,6 +88,50 @@ def rejectLaterStage(*arguments: object, **options: object) -> None:
         assert "hydration budget" in str(attempt.errorMessage)
 
 
+def test_native_source_reads_only_the_budgeted_compiler_fields(
+    parsedRuntime: tuple[Engine, str], monkeypatch: pytest.MonkeyPatch,
+) -> None:
+    from shared.core.config import settings
+    from shared.models.database.document import DocumentChunk
+    from shared.services.retrieval.lexical.opensearch import OpenSearchLexicalIndex
+    from shared.services.retrieval.lexical.worker import IndexingWorker, _Context
+
+    engine, jobId = parsedRuntime
+    unusedSearchText: str = "legacy " * 16_384
+    with Session(engine) as db:
+        chunk = db.scalars(select(DocumentChunk)).one()
+        chunk.content_search_text = unusedSearchText
+        chunk.path_search_text = unusedSearchText
+        chunk.term_search_text = unusedSearchText
+        expectedContent: str = chunk.content or ""
+        expectedMetadata: dict[str, object] = dict(chunk.chunk_metadata or {})
+        db.commit()
+    monkeypatch.setattr(settings, "KNOWHERE_INDEXING_INPUT_MAXIMUM_BYTES", 32_768)
+    worker: IndexingWorker = IndexingWorker(sessionFactory=sessionmaker(engine, expire_on_commit=False))
+    _admitNative(worker, engine, monkeypatch)
+    context = worker._readContext(jobId)
+    assert isinstance(context, _Context)
+    ownerToken = worker._startExecution(context)
+    assert ownerToken is not None
+    indexUuid, epoch = worker.coordination.ensureIndex(scope=context.scope, native=cast(OpenSearchLexicalIndex, None))
+    claim = worker._claim(context, ownerToken=ownerToken, indexUuid=indexUuid, epoch=epoch)
+    assert claim is not None
+
+    def rejectUnusedFields(connection: object, cursor: object, statement: str,
+                           parameters: object, executionContext: object, isMany: bool) -> None:
+        for field in ("content_search_text", "path_search_text", "term_search_text"):
+            assert field not in statement
+
+    event.listen(engine, "before_cursor_execute", rejectUnusedFields)
+    try:
+        source = worker._readInputSource(claim)
+    finally:
+        event.remove(engine, "before_cursor_execute", rejectUnusedFields)
+    assert len(source.chunks) == 1
+    assert source.chunks[0].content == expectedContent
+    assert source.chunks[0].metadata == expectedMetadata
+
+
 def test_assigned_native_source_reads_only_bounded_section_id_projection(
     parsedRuntime: tuple[Engine, str], monkeypatch: pytest.MonkeyPatch,
 ) -> None:
```

**File**: `apps/worker/app/services/document_agent/page_screen/contact_sheet.py` (modified, +34/-19)
```diff
@@ -10,6 +10,7 @@
 import base64
 import math
 import os
+import time
 from pathlib import Path
 from typing import Any
 
@@ -18,6 +19,9 @@
 from app.services.document_agent.page_screen.config import GridLayout
 from app.services.document_agent.visual import render_pages, visual_output_dir
 from app.services.document_parser.formats.pdf.pymupdf_subprocess import (
+    PDF_BATCH_PAGES,
+    PDF_BATCH_TIMEOUT_SECONDS,
+    PDF_STAGE_TIMEOUT_SECONDS,
     run_in_child_process,
     worker,
 )
@@ -55,31 +59,40 @@ def __init__(self, ctx: Any, *, folder_name: str) -> None:
 
     def grids(self, pages: list[int], layout: GridLayout, *, name: str) -> list[str]:
         """Tile ``pages`` into as many grids as needed; return base64 PNGs."""
-        self._render(pages, layout.thumb_width)
+        deadline: float = time.monotonic() + PDF_STAGE_TIMEOUT_SECONDS
+        self._render(pages, layout.thumb_width, deadline=deadline)
         sheets: list[GridCells] = [
             [
                 (page, self._paths[(layout.thumb_width, page)])
                 for page in pages[start : start + layout.cells]
             ]
             for start in range(0, len(pages), layout.cells)
         ]
-        if not sheets:
-            return []
-        result = run_in_child_process(
-            _tile_grids_worker,
-            sheets,
-            layout.cols,
-            layout.thumb_width,
-            self._out_dir,
-            name,
-            timeout=max(
-                _TILE_TIMEOUT_MIN_SECONDS,
-                _TILE_TIMEOUT_PER_GRID_SECONDS * len(sheets),
-            ),
-        )
-        return [_file_base64(path) for path in result["paths"]]
-
-    def _render(self, pages: list[int], width: int) -> None:
+        grids_per_batch: int = max(1, PDF_BATCH_PAGES // layout.cells)
+        images: list[str] = []
+        for offset in range(0, len(sheets), grids_per_batch):
+            batch: list[GridCells] = sheets[offset : offset + grids_per_batch]
+            timeout: int = min(
+                PDF_BATCH_TIMEOUT_SECONDS,
+                max(_TILE_TIMEOUT_MIN_SECONDS, _TILE_TIMEOUT_PER_GRID_SECONDS * len(batch)),
+            )
+            result: dict[str, Any] = run_in_child_process(
+                _tile_grids_worker,
+                batch,
+                layout.cols,
+                layout.thumb_width,
+                self._out_dir,
+                name,
+                offset + 1,
+                timeout=timeout,
+                deadline=deadline,
+            )
+            images.extend(_file_base64(path) for path in result["paths"])
+        if time.monotonic() >= deadline:
+            raise TimeoutError("PDF contact sheet rendering exceeded its total time budget")
+        return images
+
+    def _render(self, pages: list[int], width: int, *, deadline: float) -> None:
         missing = [page for page in pages if (width, page) not in self._paths]
         if not missing:
             return
@@ -91,6 +104,7 @@ def _render(self, pages: list[int], width: int) -> None:
             folder_name=self._folder_name,
             prefix=f"w{width}",
             dpi=dpi,
+            deadline=deadline,
         ):
             self._paths[(width, int(item["page"]))] = str(item["png_path"])
 
@@ -103,10 +117,11 @@ def _tile_grids_worker(
     width: int,
     out_dir: str,
     name: str,
+    first_grid: int,
 ) -> None:
     """Tile and save each grid once; the parent reads the saved PNG bytes."""
     paths: list[str] = []
-    for index, cells in enumerate(sheets, start=1):
+    for index, cells in enumerate(sheets, start=first_grid):
         path = os.path.join(out_dir, f"{name}_{index:02d}.png")
         _tile(cells, cols, width).save(path)
         paths.append(path)
```

**File**: `apps/worker/app/services/document_agent/pdf_text.py` (modified, +9/-8)
```diff
@@ -11,6 +11,7 @@
 
 from app.services.document_parser.formats.pdf.pymupdf_subprocess import (
     run_in_child_process,
+    run_pdf_page_batches,
     worker,
 )
 from app.services.document_parser.structure.body_boundary import (
@@ -323,12 +324,14 @@ def _read_page_texts_worker(queue, pdf_path: str, pages: list[int]) -> None:
     import pymupdf  # type: ignore[import]
 
     texts: dict[int, str] = {}
+    page_count: int = 0
     doc = None
     try:
         doc = pymupdf.open(pdf_path)
+        page_count = doc.page_count
         for page in pages:
             idx = page - 1
-            if 0 <= idx < doc.page_count:
+            if 0 <= idx < page_count:
                 texts[page] = str(doc[idx].get_text() or "")
     finally:
         if doc is not None:
@@ -337,7 +340,7 @@ def _read_page_texts_worker(queue, pdf_path: str, pages: list[int]) -> None:
             except Exception as exc:
                 print(f"Failed to close PDF document in _read_page_texts_worker: {exc}")
         gc.collect()
-    queue.put({"ok": True, "texts": texts})
+    queue.put({"ok": True, "page_count": page_count, "texts": texts})
 
 
 @worker
@@ -380,20 +383,18 @@ def coerce_page_text_cache(raw: Any) -> dict[int, str]:
 
 def read_page_texts(
     pdf_path: str,
-    pages: list[int],
+    pages: list[int] | None = None,
     *,
     timeout: int = 180,
 ) -> dict[int, str]:
-    """Plain ``get_text()`` map for call sites that need a one-shot full dump.
+    """Read plain page text in bounded batches, defaulting to the whole PDF.
 
     PROFILE text-scan uses :func:`read_page_text_bands` instead.
     """
-    if not pages:
-        return {}
-    result = run_in_child_process(
+    results = run_pdf_page_batches(
         _read_page_texts_worker, pdf_path, pages, timeout=timeout
     )
-    return {int(k): str(v) for k, v in (result.get("texts") or {}).items()}
+    return {int(page): str(text) for result in results for page, text in result["texts"].items()}
 
 
 def read_page_text_bands(
```

**File**: `apps/worker/app/services/document_agent/tools/extract_toc_with_boundaries.py` (modified, +7/-0)
```diff
@@ -23,6 +23,7 @@
     vlm_entries_to_toc_hierarchies,
 )
 from app.services.document_parser.formats.pdf.pymupdf_subprocess import (
+    PDF_STAGE_TIMEOUT_SECONDS,
     run_in_child_process,
     worker,
 )
@@ -301,6 +302,7 @@ def _render_toc_page_batch(
     anchor_page: int,
     batch_pages: list[int],
     render_lock: Any,
+    render_deadline: float,
     reuse_png_by_page: dict[int, str] | None = None,
 ) -> list[tuple[int, str]]:
     """Render one expand window under the Phase2 global render lock.
@@ -329,6 +331,7 @@ def _render_toc_page_batch(
                 dpi,
                 anchor_page,
                 timeout=120,
+                deadline=render_deadline,
             )
             for item in result.get("results") or []:
                 planned[int(item["page"])] = str(item["png_path"])
@@ -391,6 +394,7 @@ def _extract_region_for_anchor(
     dpi: int,
     model: str,
     render_lock: Any,
+    render_deadline: float,
 ) -> _TocRegionResult:
     """Expand + extract for one confirmed TOC start.
 
@@ -447,6 +451,7 @@ def _extract_region_for_anchor(
                 anchor_page=anchor_page,
                 batch_pages=batch_pages,
                 render_lock=render_lock,
+                render_deadline=render_deadline,
                 reuse_png_by_page=reuse_png_by_page,
             )
 
@@ -558,6 +563,7 @@ def _extract_regions_for_confirmed_anchors(
 
     pool_size = min(TOC_VLM_CONCURRENCY, len(confirmed))
     render_lock = Semaphore(1)
+    render_deadline: float = time.monotonic() + PDF_STAGE_TIMEOUT_SECONDS
     logger.info(
         "[extract.toc] Phase 2 extract: {} confirmed starts, "
         "vlm_concurrency={}, render=serial",
@@ -583,6 +589,7 @@ def _extract_regions_for_confirmed_anchors(
                 dpi=dpi,
                 model=model,
                 render_lock=render_lock,
+                render_deadline=render_deadline,
             )
         )
     pool.join()
```

**File**: `apps/worker/app/services/document_agent/tools/find_toc_anchor_pages.py` (modified, +10/-47)
```diff
@@ -3,11 +3,8 @@
 
 from __future__ import annotations
 
-import gc
-import os
 import time
 from collections import defaultdict
-from pathlib import Path
 from typing import Any, Literal
 
 from app.services.document_agent.manifest import TocAnchorPage, ToolContext, ToolResult
@@ -21,10 +18,8 @@
     ECONOMY_BUSINESS_FINANCE_CODE,
 )
 from app.services.document_parser.structure.body_boundary import normalize_match_text
-from app.services.document_parser.formats.pdf.pymupdf_subprocess import (
-    run_in_child_process,
-    worker,
-)
+from app.services.document_agent.visual import render_pages
+from gevent import sleep
 from loguru import logger
 
 # CJK and English TOC keywords used for first-pass anchor detection.
@@ -190,6 +185,7 @@ def _scan_toc_matches(
     keywords = _all_scan_keywords(prefix_keywords=prefix_keywords)
     matches: list[dict[str, Any]] = []
     for page in range(1, page_count + 1):
+        sleep(0)
         bands = bands_by_page.get(page)
         if bands is None:
             continue
@@ -342,34 +338,6 @@ def _anchor_source(
     return "text_scan"
 
 
-@worker
-def _render_pages_worker(
-    queue, pdf_path: str, pages: list[int], output_dir: str, dpi: int
-) -> None:
-    import pymupdf  # type: ignore[import]
-
-    results: list[dict[str, Any]] = []
-    try:
-        doc = pymupdf.open(pdf_path)
-        for page_num in pages:
-            idx = page_num - 1
-            if 0 <= idx < doc.page_count:
-                page = doc[idx]
-                mat = pymupdf.Matrix(dpi / 72.0, dpi / 72.0)
-                pix = page.get_pixmap(matrix=mat)
-                png_name = f"toc_anchor_page_{page_num}.png"
-                png_path = os.path.join(output_dir, png_name)
-                pix.save(png_path)
-                results.append({"page": page_num, "png_path": png_path})
-    finally:
-        try:
-            doc.close()
-        except Exception:
-            pass
-        gc.collect()
-    queue.put({"ok": True, "results": results})
-
-
 @register_tool(
     name="find.toc_anchor_pages",
     description=(
@@ -427,21 +395,16 @@ def find_toc_anchor_pages(ctx: ToolContext, _args: dict[str, Any]) -> ToolResult
             output_summary={"anchor_count": 0, "pages": [], "narrowing": narrowing},
         )
 
-    # Render candidate pages as PNGs for downstream VLM confirmation
-    sorted_pages = sorted(anchor_pages)
-    output_dir = str(
-        Path(ctx.output_dir or os.path.expanduser("~/.knowhere/_debug_profile"))
-        / "toc_pages"
-    )
-    os.makedirs(output_dir, exist_ok=True)
-
-    dpi = int(ctx.settings.get("toc_png_dpi", "144"))
-    result = run_in_child_process(
-        _render_pages_worker, ctx.pdf_path, sorted_pages, output_dir, dpi, timeout=120
+    rendered = render_pages(
+        ctx,
+        sorted(anchor_pages),
+        folder_name="toc_pages",
+        prefix="toc_anchor",
+        dpi=int(ctx.settings.get("toc_png_dpi", "144")),
     )
 
     anchors: list[TocAnchorPage] = []
-    for item in result.get("results") or []:
+    for item in rendered:
         page = int(item["page"])
         source = _anchor_source(
             page,
```

**File**: `apps/worker/app/services/document_agent/tools/probe_page_features.py` (modified, +16/-7)
```diff
@@ -15,7 +15,9 @@
 
 from app.services.document_agent.manifest import PageFeature, ToolContext, ToolResult
 from app.services.document_parser.formats.pdf.pymupdf_subprocess import (
+    PDF_STAGE_TIMEOUT_SECONDS,
     run_in_child_process,
+    run_pdf_page_batches,
     worker,
 )
 from loguru import logger
@@ -413,6 +415,7 @@ def _probe_text_worker(queue, pdf_path: str, first_page: int, last_page: int) ->
 def _probe_assets_worker(
     queue,
     pdf_path: str,
+    pages: list[int],
     header_y: float | None,
     footer_y: float | None,
 ) -> None:
@@ -421,13 +424,13 @@ def _probe_assets_worker(
     assets: list[dict[str, Any]] = []
     try:
         doc = pymupdf.open(pdf_path)
-        for idx in range(int(doc.page_count)):
-            page = doc[idx]
+        for page_number in pages:
+            page = doc[page_number - 1]
             area = max(_rect_area(page.rect), 1.0)
             visual = _probe_visual_assets(
                 page, area, header_y=header_y, footer_y=footer_y
             )
-            assets.append({"page": idx + 1, **visual})
+            assets.append({"page": page_number, **visual})
     finally:
         try:
             doc.close()
@@ -538,19 +541,25 @@ def probe_page_assets(ctx: ToolContext, _args: dict[str, Any]) -> ToolResult:
     header_y = getattr(profile, "header_y", None) if profile else None
     footer_y = getattr(profile, "footer_y", None) if profile else None
     try:
-        result = run_in_child_process(
+        pages: list[int] = [feature.page for feature in ctx.blackboard.page_features]
+        results = run_pdf_page_batches(
             _probe_assets_worker,
             ctx.pdf_path,
+            pages,
             header_y,
             footer_y,
-            timeout=300,
+            deadline=start + PDF_STAGE_TIMEOUT_SECONDS,
         )
         by_page = {
-            int(item["page"]): item for item in (result.get("assets") or [])
+            int(item["page"]): item
+            for result in results
+            for item in result["assets"]
         }
+        if set(by_page) != set(pages):
+            raise RuntimeError("PDF resource probe returned incomplete page results")
         updated: list[PageFeature] = []
         for feature in ctx.blackboard.page_features:
-            visual = by_page.get(feature.page) or {}
+            visual = by_page[feature.page]
             has_asset = bool(visual.get("has_asset"))
             updated.append(
                 PageFeature(
```

**File**: `apps/worker/app/services/document_agent/visual.py` (modified, +11/-6)
```diff
@@ -5,13 +5,17 @@
 import gc
 import os
 import shutil
+import time
 from pathlib import Path
 from typing import Any
 
 from loguru import logger
 
 from app.services.document_agent.manifest import ToolContext
 from app.services.document_parser.formats.pdf.pymupdf_subprocess import (
+    PDF_BATCH_PAGES,
+    PDF_BATCH_TIMEOUT_SECONDS,
+    PDF_STAGE_TIMEOUT_SECONDS,
     run_in_child_process,
     worker,
 )
@@ -35,7 +39,6 @@
     "calibration_inspect",
 }
 _PAGE_MEMORY_VISUAL_DIRS = {"pages", "asset_annotate"}
-_RENDER_BATCH_PAGES: int = 100
 
 
 def visual_debug_enabled() -> bool:
@@ -119,19 +122,21 @@ def render_pages(
     timeout: int = 120,
     deadline: float | None = None,
 ) -> list[dict[str, Any]]:
-    """Render sorted pages, batching work when given a shared monotonic deadline."""
+    """Render sorted pages in batches under a shared monotonic deadline."""
     if not pages:
         return []
     page_count = max(int(ctx.blackboard.page_count or 0), 0)
     bounded_pages = sorted({page for page in pages if 1 <= page <= page_count})
     if not bounded_pages:
         return []
+    if deadline is None:
+        deadline = time.monotonic() + PDF_STAGE_TIMEOUT_SECONDS
     output_dir = visual_output_dir(ctx, folder_name=folder_name)
     effective_dpi = dpi or int(ctx.settings.get("profile_png_dpi", "144"))
-    batch_size: int = _RENDER_BATCH_PAGES if deadline is not None else len(bounded_pages)
+    batch_timeout: int = min(timeout, PDF_BATCH_TIMEOUT_SECONDS)
     results: list[dict[str, Any]] = []
-    for offset in range(0, len(bounded_pages), batch_size):
-        batch_pages: list[int] = bounded_pages[offset : offset + batch_size]
+    for offset in range(0, len(bounded_pages), PDF_BATCH_PAGES):
+        batch_pages: list[int] = bounded_pages[offset : offset + PDF_BATCH_PAGES]
         with logger.contextualize(
             render_first_page=batch_pages[0],
             render_last_page=batch_pages[-1],
@@ -143,7 +148,7 @@ def render_pages(
                 output_dir,
                 effective_dpi,
                 prefix,
-                timeout=timeout,
+                timeout=batch_timeout,
                 deadline=deadline,
             )
         results.extend(result.get("results") or [])
```

**File**: `apps/worker/app/services/document_parser/formats/docx/baseline.py` (modified, +4/-34)
```diff
@@ -2,7 +2,6 @@
 
 from __future__ import annotations
 
-import gc
 import json
 import os
 import shutil
@@ -12,17 +11,16 @@
 import pandas as pd
 from pandas import Index
 
-from app.services.document_agent.pdf_text import coerce_page_text_cache
+from app.services.document_agent.pdf_text import (
+    coerce_page_text_cache,
+    read_page_texts as _read_rendered_page_texts,
+)
 from app.services.document_parser.conversion.legacy_converter import (
     _convert_with_libreoffice,
 )
 from app.services.document_parser.formats.docx.tracked_changes import (
     accept_tracked_changes,
 )
-from app.services.document_parser.formats.pdf.pymupdf_subprocess import (
-    run_in_child_process,
-    worker,
-)
 from app.services.document_parser.support.identifiers import gen_str_codes, get_str_time
 from app.services.document_parser.support.parser_rows import PARSER_DF_COLUMNS, ParsedRow
 from shared.services.chunks.path_segments import join_document_path
@@ -31,26 +29,6 @@
 PAGE_TEXT_CACHE_REL = "page_text_cache.json"
 
 
-@worker
-def _read_rendered_pdf_texts_worker(queue, pdf_path: str) -> None:
-    import pymupdf  # type: ignore[import]
-
-    texts: dict[int, str] = {}
-    document = None
-    try:
-        document = pymupdf.open(pdf_path)
-        for index in range(document.page_count):
-            texts[index + 1] = str(document[index].get_text() or "")
-    finally:
-        if document is not None:
-            try:
-                document.close()
-            except Exception as exc:
-                print(f"Failed to close rendered PDF in DOCX baseline: {exc}")
-        gc.collect()
-    queue.put({"ok": True, "texts": texts})
-
-
 def parse_docx_baseline(
     docx_path: str,
     output_dir: str,
@@ -101,14 +79,6 @@ def load_page_text_cache(output_dir: str) -> dict[int, str]:
     return coerce_page_text_cache(raw)
 
 
-def _read_rendered_page_texts(pdf_path: str) -> dict[int, str]:
-    result = run_in_child_process(_read_rendered_pdf_texts_worker, pdf_path)
-    return {
-        int(page): str(text or "")
-        for page, text in (result.get("texts") or {}).items()
-    }
-
-
 def _build_page_rows(*, filename: str, page_texts: dict[int, str]) -> pd.DataFrame:
     timestamp = get_str_time()
     pages = sorted(page_texts)
```

---

### Incident Patch 2: `085c2366` (2026-12-10)
**Commit Message**: Merge pull request #621 from Ontos-AI/fix/wangbinqi/pdf-text-probe-timeout

Batch PDF text probing under a shared deadline

**File**: `apps/worker/app/services/document_agent/tools/probe_page_features.py` (modified, +59/-8)
```diff
@@ -36,6 +36,9 @@
 _DENSE_IMAGE_LIMIT = 200
 # MuPDF ``page.get_texttrace()`` type matching PDF text rendering mode ``3 Tr``.
 _INVISIBLE_TEXT_TRACE_TYPE = 3
+_TEXT_PROBE_BATCH_PAGES: int = 100
+_TEXT_PROBE_BATCH_TIMEOUT_SECONDS: int = 300
+_TEXT_PROBE_TOTAL_TIMEOUT_SECONDS: int = 1800
 
 
 def _trace_ucs_char(value: object) -> str:
@@ -387,15 +390,15 @@ def _probe_text_one(page: Any, page_number: int) -> dict[str, Any]:
 
 
 @worker
-def _probe_text_worker(queue, pdf_path: str) -> None:
+def _probe_text_worker(queue, pdf_path: str, first_page: int, last_page: int) -> None:
     import pymupdf  # type: ignore[import]
 
     features: list[dict[str, Any]] = []
     page_count = 0
     try:
         doc = pymupdf.open(pdf_path)
         page_count = int(doc.page_count)
-        for idx in range(page_count):
+        for idx in range(first_page - 1, min(last_page, page_count)):
             features.append(_probe_text_one(doc[idx], idx + 1))
     finally:
         try:
@@ -434,12 +437,57 @@ def _probe_assets_worker(
     queue.put({"ok": True, "assets": assets})
 
 
+def _probe_text_in_batches(
+    ctx: ToolContext, deadline: float
+) -> tuple[int, list[dict[str, Any]]]:
+    page_count: int | None = None
+    first_page: int = 1
+    features: list[dict[str, Any]] = []
+    while page_count is None or first_page <= page_count:
+        last_page: int = first_page + _TEXT_PROBE_BATCH_PAGES - 1
+        if page_count is not None:
+            last_page = min(last_page, page_count)
+        with logger.contextualize(
+            job_id=ctx.job_id,
+            text_probe_first_page=first_page,
+            text_probe_last_page=last_page,
+        ):
+            try:
+                result: dict[str, Any] = run_in_child_process(
+                    _probe_text_worker,
+                    ctx.pdf_path,
+                    first_page,
+                    last_page,
+                    timeout=_TEXT_PROBE_BATCH_TIMEOUT_SECONDS,
+                    deadline=deadline,
+                )
+            except Exception as exc:
+                raise RuntimeError(
+                    f"PDF text probe failed on pages {first_page}-{last_page}: {exc}"
+                ) from exc
+
+        observed_page_count: int = int(result["page_count"])
+        if page_count is None:
+            page_count = observed_page_count
+        batch_features: list[dict[str, Any]] = result["features"]
+        expected_count: int = max(0, min(last_page, page_count) - first_page + 1)
+        if observed_page_count != page_count or len(batch_features) != expected_count:
+            raise RuntimeError(
+                f"PDF text probe returned inconsistent results for pages {first_page}-{last_page}"
+            )
+        features.extend(batch_features)
+        first_page = last_page + 1
+
+    return page_count or 0, features
+
+
 def probe_page_features(ctx: ToolContext, _args: dict[str, Any]) -> ToolResult:
     """Text and image-coverage page probe used before coarse VLM classification."""
-    start = time.monotonic()
+    start: float = time.monotonic()
+    deadline: float = start + _TEXT_PROBE_TOTAL_TIMEOUT_SECONDS
     try:
-        result = run_in_child_process(_probe_text_worker, ctx.pdf_path, timeout=300)
-        features = [
+        page_count, text_features = _probe_text_in_batches(ctx, deadline)
+        features: list[PageFeature] = [
             PageFeature(
                 page=int(item["page"]),
                 raw_text_length=int(item.get("raw_text_length") or 0),
@@ -455,10 +503,13 @@ def probe_page_features(ctx: ToolContext, _args: dict[str, Any]) -> ToolResult:
                 is_blank_like=bool(item.get("is_blank_like")),
                 invisible_text_length=int(item.get("invisible_text_length") or 0),
             )
-            for item in (result.get("features") or [])
+            for item in text_features
         ]
-        ctx.blackboard.page_features = sorted(features, key=lambda f: f.page)
-        ctx.blackboard.page_count = int(result.get("page_count") or len(features))
+        features.sort(key=lambda feature: feature.page)
+        if time.monotonic() >= deadline:
+            raise TimeoutError("PDF text probe exceeded its total time budget")
+        ctx.blackboard.page_features = features
+        ctx.blackboard.page_count = page_count
         ctx.blackboard.global_signals["assets_probed"] = False
         logger.info("[document_agent] probed text on {} pages", ctx.blackboard.page_count)
         return ToolResult(
```

**File**: `apps/worker/app/services/document_parser/formats/pdf/pymupdf_subprocess.py` (modified, +65/-11)
```diff
@@ -5,7 +5,7 @@
 This module provides a single entry point that:
   1. Schedules work through a shared gevent ThreadPool capped per pod
   2. Each scheduled job still gets its own multiprocessing("spawn") child
-  3. Queued time is outside the child timeout budget
+  3. An optional deadline includes pool wait and bounds all child attempts
 
 Worker contract:
   - Must be a top-level function (picklable by spawn)
@@ -78,9 +78,12 @@ def _wait_for_child_result(
     proc: BaseProcess,
     result_queue: MultiprocessingQueue,
     timeout: int,
+    *,
+    deadline: float | None = None,
 ) -> _ChildWaitResult:
     """Read the child queue before join() so large payloads cannot self-timeout."""
-    deadline = time.monotonic() + timeout
+    if deadline is None:
+        deadline = time.monotonic() + timeout
 
     while True:
         remaining = deadline - time.monotonic()
@@ -177,13 +180,19 @@ def _run_worker_in_spawned_process(
     worker_fn,
     args: tuple,
     timeout: int,
+    *,
+    deadline: float | None = None,
 ) -> dict:
     """Spawn an isolated child, retrying once if the result queue is dropped."""
+    if deadline is not None:
+        deadline = min(deadline, time.monotonic() + timeout)
     last_empty_exit: PDFParsingException | None = None
     attempts = 1 + EMPTY_QUEUE_EXIT_RETRIES
     for attempt in range(1, attempts + 1):
         try:
-            return _run_worker_in_spawned_process_once(worker_fn, args, timeout)
+            return _run_worker_in_spawned_process_once(
+                worker_fn, args, timeout, deadline=deadline
+            )
         except PDFParsingException as exc:
             if attempt < attempts and _is_empty_queue_exit(exc):
                 logger.warning(
@@ -202,24 +211,33 @@ def _run_worker_in_spawned_process_once(
     worker_fn,
     args: tuple,
     timeout: int,
+    *,
+    deadline: float | None = None,
 ) -> dict:
     """Spawn one isolated child process, but only after a pooled slot is available."""
+    if deadline is not None and time.monotonic() >= deadline:
+        raise _make_deadline_error(worker_fn.__name__)
+
     ctx = PROCESS_POOL_CONTEXT
     result_queue = ctx.Queue()
     proc = ctx.Process(target=worker_fn, args=(result_queue, *args))
 
-    t0 = time.monotonic()
+    t0: float = time.monotonic()
+    if deadline is not None and t0 >= deadline:
+        _close_result_queue(result_queue)
+        raise _make_deadline_error(worker_fn.__name__)
     proc.start()
     child_pid = proc.pid
+    timeout_seconds: float = timeout if deadline is None else deadline - t0
     child_log = logger.bind(
         pymupdf_function=worker_fn.__name__,
         child_pid=child_pid,
-        child_timeout_seconds=timeout,
+        child_timeout_seconds=timeout_seconds,
         child_spawn_ms=round((time.monotonic() - t0) * 1_000),
     )
     child_log.info(f"[pymupdf-subprocess] started pid={child_pid} fn={worker_fn.__name__}")
 
-    wait_result = _wait_for_child_result(proc, result_queue, timeout)
+    wait_result = _wait_for_child_result(proc, result_queue, timeout, deadline=deadline)
 
     if wait_result.status == "timeout" and not proc.is_alive():
         wait_result = _ChildWaitResult(status="crash")
@@ -237,11 +255,11 @@ def _run_worker_in_spawned_process_once(
             **child_observation,
         ).error(
             f"[pymupdf-subprocess] TIMEOUT pid={child_pid} fn={worker_fn.__name__} "
-            f"after {timeout}s elapsed={elapsed:.1f}s — child killed"
+            f"after {timeout_seconds:g}s elapsed={elapsed:.1f}s — child killed"
         )
         raise TimeoutException(
             internal_message=(
-                f"pymupdf child timed out after {timeout}s: "
+                f"pymupdf child timed out after {timeout_seconds:g}s: "
                 f"fn={worker_fn.__name__}, pid={child_pid}"
             ),
             retry_after=30,
@@ -338,6 +356,7 @@ def _run_worker_in_spawned_process_safe(
     args: tuple,
     timeout: int,
     queued_at: float,
+    deadline: float | None,
 ) -> _ThreadPoolTaskResult:
     """Return exceptions to the caller greenlet so gevent does not log them as thread failures."""
     with logger.contextualize(
@@ -347,7 +366,9 @@ def _run_worker_in_spawned_process_safe(
     ):
         try:
             return _ThreadPoolTaskResult(
-                result=_run_worker_in_spawned_process(worker_fn, args, timeout)
+                result=_run_worker_in_spawned_process(
+                    worker_fn, args, timeout, deadline=deadline
+                )
             )
         except Exception as exc:
             return _ThreadPoolTaskResult(error=exc)
@@ -417,17 +438,27 @@ def put(self, payload: object) -> None:
         self._queue.put(payload)  # type: ignore[attr-defined]
 
 
+def _make_deadline_error(worker_name: str) -> TimeoutException:
+    return TimeoutException(
+        internal_message=f"PyMuPDF deadline exceeded: fn={worker_name}",
+        retry_after=30,
+    )
+
+
 
```

**File**: `apps/worker/tests/unit/test_probe_visible_text.py` (modified, +62/-0)
```diff
@@ -3,9 +3,14 @@
 from __future__ import annotations
 
 from pathlib import Path
+from types import SimpleNamespace
 
 import fitz
+import pytest
 
+from app.services.document_agent.manifest import ToolContext, ToolResult
+from app.services.document_agent.state import ProfileBlackboard
+from app.services.document_agent.tools import probe_page_features as page_feature_probe
 from app.services.document_agent.tools.probe_page_features import (
     _probe_text_lengths,
     _probe_text_one,
@@ -15,6 +20,63 @@
 _INVISIBLE_SAMPLE = "InvisibleOCRLayer"
 
 
+@pytest.mark.parametrize("has_failed_batch", [False, True])
+def test_probe_page_features_scans_batches_with_one_deadline(
+    monkeypatch: pytest.MonkeyPatch, tmp_path: Path, has_failed_batch: bool
+) -> None:
+    blackboard: ProfileBlackboard = ProfileBlackboard()
+    context: ToolContext = ToolContext(
+        pdf_path=str(tmp_path / "long.pdf"),
+        job_id="long-text-probe",
+        blackboard=blackboard,
+        trace=None,
+    )
+
+    calls: list[tuple[int, int, int, float]] = []
+
+    def complete_text_probe(
+        _worker: object,
+        _pdf_path: str,
+        first_page: int,
+        last_page: int,
+        *,
+        timeout: int,
+        deadline: float,
+    ) -> dict[str, object]:
+        calls.append((first_page, last_page, timeout, deadline))
+        if has_failed_batch and first_page == 3:
+            raise TimeoutError("Simulated batch timeout")
+        return {
+            "page_count": 5,
+            "features": [{"page": page} for page in range(first_page, last_page + 1)],
+        }
+
+    monkeypatch.setattr(
+        page_feature_probe, "run_in_child_process", complete_text_probe
+    )
+    monkeypatch.setattr(page_feature_probe, "_TEXT_PROBE_BATCH_PAGES", 2)
+    monkeypatch.setattr(
+        page_feature_probe, "time", SimpleNamespace(monotonic=lambda: 10.0)
+    )
+
+    result: ToolResult = page_feature_probe.probe_page_features(context, {})
+
+    if has_failed_batch:
+        assert result.status == "error"
+        assert result.error == (
+            "PDF text probe failed on pages 3-4: Simulated batch timeout"
+        )
+        assert calls == [(1, 2, 300, 1810.0), (3, 4, 300, 1810.0)]
+        assert blackboard.page_features == []
+        assert blackboard.page_count == 0
+        return
+
+    assert result.status == "ok", result.error
+    assert calls == [(1, 2, 300, 1810.0), (3, 4, 300, 1810.0), (5, 5, 300, 1810.0)]
+    assert [feature.page for feature in blackboard.page_features] == [1, 2, 3, 4, 5]
+    assert blackboard.page_count == 5
+
+
 def _write_mixed_visibility_pdf(path: Path) -> None:
     doc = fitz.open()
     page = doc.new_page(width=600, height=300)
```

**File**: `apps/worker/tests/unit/test_pymupdf_subprocess_queue.py` (modified, +56/-9)
```diff
@@ -2,8 +2,14 @@
 
 from __future__ import annotations
 
+from threading import Event
+from types import SimpleNamespace
+
+import pytest
+from gevent.threadpool import ThreadPool
+
 import app.services.document_parser.formats.pdf.pymupdf_subprocess as subprocess_mod
-from shared.core.exceptions.domain_exceptions import PDFParsingException
+from shared.core.exceptions.domain_exceptions import PDFParsingException, TimeoutException
 
 
 class _FakeQueue:
@@ -76,8 +82,16 @@ def test_nonzero_crash_is_not_retryable() -> None:
     assert subprocess_mod._is_empty_queue_exit(exc) is False
 
 
-def test_empty_queue_exit_retries_once(monkeypatch: object) -> None:
-    calls = {"n": 0}
+@pytest.mark.parametrize(
+    ("overall_deadline", "expected_batch_deadline"),
+    [(None, None), (1900.0, 1300.0), (1120.0, 1120.0)],
+)
+def test_empty_queue_exit_retries_once_with_same_batch_budget(
+    monkeypatch: pytest.MonkeyPatch,
+    overall_deadline: float | None,
+    expected_batch_deadline: float | None,
+) -> None:
+    attempt_deadlines: list[float | None] = []
     crash = PDFParsingException(
         user_message="Failed to process your document. Please try again.",
         reason="SUBPROCESS_CRASH",
@@ -87,16 +101,49 @@ def test_empty_queue_exit_retries_once(monkeypatch: object) -> None:
         ),
     )
 
-    def _once(_worker_fn: object, _args: tuple, _timeout: int) -> dict:
-        calls["n"] += 1
-        if calls["n"] == 1:
+    def run_attempt(
+        _worker_fn: object, _args: tuple, _timeout: int, *, deadline: float | None
+    ) -> dict[str, object]:
+        attempt_deadlines.append(deadline)
+        if len(attempt_deadlines) == 1:
             raise crash
         return {"ok": True, "assets": []}
 
-    monkeypatch.setattr(subprocess_mod, "_run_worker_in_spawned_process_once", _once)
-    result = subprocess_mod._run_worker_in_spawned_process(lambda: None, (), 10)
+    monkeypatch.setattr(subprocess_mod, "time", SimpleNamespace(monotonic=lambda: 1000.0))
+    monkeypatch.setattr(subprocess_mod, "_run_worker_in_spawned_process_once", run_attempt)
+    result: dict[str, object] = subprocess_mod._run_worker_in_spawned_process(
+        lambda: None, (), 300, deadline=overall_deadline
+    )
     assert result == {"ok": True, "assets": []}
-    assert calls["n"] == 2
+    assert attempt_deadlines == [expected_batch_deadline, expected_batch_deadline]
+
+
+def test_deadline_expires_while_waiting_for_process_pool(
+    monkeypatch: pytest.MonkeyPatch,
+) -> None:
+    executor: ThreadPool = ThreadPool(maxsize=1)
+    release_slot: Event = Event()
+    late_starts: list[bool] = []
+    executor.spawn(release_slot.wait)
+    monkeypatch.setattr(subprocess_mod, "_get_process_pool_executor", lambda: executor)
+    # Model the hub timer waking before the next monotonic clock tick.
+    monkeypatch.setattr(subprocess_mod, "time", SimpleNamespace(monotonic=lambda: 1000.0))
+
+    def reject_late_process(*_args: object, **_kwargs: object) -> None:
+        late_starts.append(True)
+        raise AssertionError("An expired batch must not start a child process")
+
+    monkeypatch.setattr(subprocess_mod.PROCESS_POOL_CONTEXT, "Process", reject_late_process)
+    try:
+        with pytest.raises(TimeoutException, match="PyMuPDF deadline"):
+            subprocess_mod.run_in_child_process(
+                reject_late_process, timeout=300, deadline=1000.05
+            )
+    finally:
+        release_slot.set()
+        executor.join()
+        executor.kill()
+    assert late_starts == []
 
 
 def test_worker_called_in_process_keeps_the_caller_priority() -> None:
```

---

### Incident Patch 3: `ce017342` (2026-12-10)
**Commit Message**: Merge pull request #622 from Ontos-AI/fix/wangbinqi/pdf-text-scan-batches

Batch PDF body text scanning under a shared deadline

**File**: `apps/worker/app/services/document_agent/pdf_text.py` (modified, +30/-14)
```diff
@@ -4,6 +4,7 @@
 
 import gc
 import re
+import time
 from collections.abc import Iterable
 from dataclasses import asdict, dataclass
 from typing import Any, Literal
@@ -15,6 +16,7 @@
 from app.services.document_parser.structure.body_boundary import (
     normalize_match_text,
 )
+from loguru import logger
 
 LineRegion = Literal["header", "footer", "body"]
 
@@ -25,6 +27,8 @@
 # Height / font size are stored at this precision so float jitter from the same
 # PDF style yields equal values, and fingerprints can compare them directly.
 _GEOMETRY_DECIMALS = 2
+_TEXT_SCAN_BATCH_PAGES: int = 100
+_TEXT_SCAN_TOTAL_TIMEOUT_SECONDS: int = 1800
 
 
 def sanitize_line_text(text: str) -> str:
@@ -400,19 +404,31 @@ def read_page_text_bands(
     footer_y: float | None = None,
     timeout: int = 180,
 ) -> dict[int, PageTextBands]:
-    """Ordered line records for PROFILE text scan."""
+    """Scan sequential page batches under a deadline that includes pool waits."""
     if not pages:
         return {}
-    result = run_in_child_process(
-        _read_page_text_bands_worker,
-        pdf_path,
-        pages,
-        header_y,
-        footer_y,
-        timeout=timeout,
-    )
-    raw_bands = result.get("bands") or {}
-    return {
-        int(page): PageTextBands.from_any(value)
-        for page, value in raw_bands.items()
-    }
+    deadline: float = time.monotonic() + _TEXT_SCAN_TOTAL_TIMEOUT_SECONDS
+    bands: dict[int, PageTextBands] = {}
+    for offset in range(0, len(pages), _TEXT_SCAN_BATCH_PAGES):
+        batch_pages: list[int] = pages[offset : offset + _TEXT_SCAN_BATCH_PAGES]
+        with logger.contextualize(
+            text_scan_first_page=batch_pages[0],
+            text_scan_last_page=batch_pages[-1],
+        ):
+            result: dict[str, Any] = run_in_child_process(
+                _read_page_text_bands_worker,
+                pdf_path,
+                batch_pages,
+                header_y,
+                footer_y,
+                timeout=timeout,
+                deadline=deadline,
+            )
+        raw_bands: dict[int, Any] = result.get("bands") or {}
+        bands.update(
+            (int(page), PageTextBands.from_any(value))
+            for page, value in raw_bands.items()
+        )
+    if time.monotonic() >= deadline:
+        raise TimeoutError("PDF text scan exceeded its total time budget")
+    return bands
```

**File**: `apps/worker/app/services/document_agent/visual.py` (modified, +25/-10)
```diff
@@ -8,6 +8,8 @@
 from pathlib import Path
 from typing import Any
 
+from loguru import logger
+
 from app.services.document_agent.manifest import ToolContext
 from app.services.document_parser.formats.pdf.pymupdf_subprocess import (
     run_in_child_process,
@@ -33,6 +35,7 @@
     "calibration_inspect",
 }
 _PAGE_MEMORY_VISUAL_DIRS = {"pages", "asset_annotate"}
+_RENDER_BATCH_PAGES: int = 100
 
 
 def visual_debug_enabled() -> bool:
@@ -114,7 +117,9 @@ def render_pages(
     prefix: str = "visual",
     dpi: int | None = None,
     timeout: int = 120,
+    deadline: float | None = None,
 ) -> list[dict[str, Any]]:
+    """Render sorted pages, batching work when given a shared monotonic deadline."""
     if not pages:
         return []
     page_count = max(int(ctx.blackboard.page_count or 0), 0)
@@ -123,13 +128,23 @@ def render_pages(
         return []
     output_dir = visual_output_dir(ctx, folder_name=folder_name)
     effective_dpi = dpi or int(ctx.settings.get("profile_png_dpi", "144"))
-    result = run_in_child_process(
-        _render_pages_worker,
-        ctx.pdf_path,
-        bounded_pages,
-        output_dir,
-        effective_dpi,
-        prefix,
-        timeout=timeout,
-    )
-    return list(result.get("results") or [])
+    batch_size: int = _RENDER_BATCH_PAGES if deadline is not None else len(bounded_pages)
+    results: list[dict[str, Any]] = []
+    for offset in range(0, len(bounded_pages), batch_size):
+        batch_pages: list[int] = bounded_pages[offset : offset + batch_size]
+        with logger.contextualize(
+            render_first_page=batch_pages[0],
+            render_last_page=batch_pages[-1],
+        ):
+            result: dict[str, Any] = run_in_child_process(
+                _render_pages_worker,
+                ctx.pdf_path,
+                batch_pages,
+                output_dir,
+                effective_dpi,
+                prefix,
+                timeout=timeout,
+                deadline=deadline,
+            )
+        results.extend(result.get("results") or [])
+    return results
```

**File**: `apps/worker/app/services/page_memory/page_renderer.py` (modified, +22/-23)
```diff
@@ -7,6 +7,7 @@
 
 from __future__ import annotations
 
+import time
 from dataclasses import dataclass
 
 from loguru import logger
@@ -16,6 +17,10 @@
 from shared.core.constants.processing import ProcessingConstants
 
 
+_RENDER_BATCH_TIMEOUT_SECONDS: int = 300
+_RENDER_TOTAL_TIMEOUT_SECONDS: int = 1800
+
+
 @dataclass(frozen=True)
 class PageRenderResult:
     """Output of rendering a single page."""
@@ -50,7 +55,7 @@ def render_document_pages(
     page_texts: dict[int, str] | None = None,
     ctx: ToolContext | None = None,
     dpi: int = ProcessingConstants.PAGE_RENDER_DPI,
-    timeout: int = 300,
+    timeout: int = _RENDER_BATCH_TIMEOUT_SECONDS,
 ) -> list[PageRenderResult]:
     """Render every page in *pdf_path* as PNG + raw text.
 
@@ -80,7 +85,8 @@ def render_document_pages(
     dpi:
         Full-resolution DPI (default 144).
     timeout:
-        PyMuPDF subprocess timeout in seconds.
+        PyMuPDF timeout per batch, capped at 300 seconds. All batches and
+        their pool waits share one 30-minute budget.
 
     Returns
     -------
@@ -99,41 +105,32 @@ def render_document_pages(
     if not requested_pages:
         return []
 
+    deadline: float = time.monotonic() + _RENDER_TOTAL_TIMEOUT_SECONDS
     texts = page_texts or {}
     folder_name = f"pages/{resolved_scope}"
 
-    # ── full-resolution PNGs ──────────────────────────────────────────
-    # Empty prefix → ``page-{n}.png`` (see visual._render_pages_worker).
-    if ctx is not None:
-        pngs = render_pages(
-            ctx,
-            requested_pages,
-            folder_name=folder_name,
-            prefix="",
-            dpi=dpi,
-            timeout=timeout,
-        )
-    else:
+    if ctx is None:
         from app.services.document_agent.state import ProfileBlackboard
 
         blackboard = ProfileBlackboard()
         blackboard.page_count = page_count
-        tmp_ctx = ToolContext(
+        ctx = ToolContext(
             pdf_path=pdf_path,
             job_id="page_renderer",
             blackboard=blackboard,
             trace=None,
             output_dir=output_dir,
             settings={"profile_png_dpi": str(dpi)},
         )
-        pngs = render_pages(
-            tmp_ctx,
-            requested_pages,
-            folder_name=folder_name,
-            prefix="",
-            dpi=dpi,
-            timeout=timeout,
-        )
+    pngs = render_pages(
+        ctx,
+        requested_pages,
+        folder_name=folder_name,
+        prefix="",
+        dpi=dpi,
+        timeout=min(timeout, _RENDER_BATCH_TIMEOUT_SECONDS),
+        deadline=deadline,
+    )
 
     png_map: dict[int, str] = {
         item["page"]: item["png_path"] for item in pngs if item.get("png_path")
@@ -162,6 +159,8 @@ def render_document_pages(
             )
         )
 
+    if time.monotonic() >= deadline:
+        raise TimeoutError("PDF page rendering exceeded its total time budget")
     logger.info(
         "[page_renderer] rendered {} pages ({} PNGs)",
         len(results),
```

**File**: `apps/worker/tests/contract/test_doc_profile_anatomy_contract.py` (modified, +57/-0)
```diff
@@ -15,6 +15,7 @@
 os.environ.setdefault("S3_TEMP_PATH", "/tmp")
 
 from app.services.document_agent import coordinator as coordinator_module
+from app.services.document_agent import pdf_text
 from app.services.document_agent.coordinator import ProfileCoordinator
 from app.services.document_agent.trace import ParseRunRecorder
 from app.services.document_agent.manifest import (
@@ -508,6 +509,62 @@ def fake_route() -> None:
     assert calls == (["page_screen", "route"] if screened else ["route"])
 
 
+@pytest.mark.parametrize("fails_on_second_batch", [False, True])
+def test_read_page_text_bands_scans_sequential_batches_under_one_deadline(
+    monkeypatch: pytest.MonkeyPatch, fails_on_second_batch: bool
+) -> None:
+    calls: list[tuple[list[int], float | None, float | None, int, float]] = []
+    timeout_error = TimeoutError("text scan timed out")
+
+    def read_batch(
+        worker_fn: object,
+        pdf_path: str,
+        pages: list[int],
+        header_y: float | None,
+        footer_y: float | None,
+        *,
+        timeout: int,
+        deadline: float,
+    ) -> dict[str, object]:
+        assert worker_fn is pdf_text._read_page_text_bands_worker
+        assert pdf_path == "report.pdf"
+        calls.append((pages, header_y, footer_y, timeout, deadline))
+        if fails_on_second_batch and pages[0] == 3:
+            raise timeout_error
+        return {
+            "bands": {
+                page: pdf_text.PageTextBands.from_text(f"Body {page}").to_dict()
+                for page in pages
+            }
+        }
+
+    monkeypatch.setattr(pdf_text, "_TEXT_SCAN_BATCH_PAGES", 2)
+    monkeypatch.setattr(pdf_text, "time", SimpleNamespace(monotonic=lambda: 10.0))
+    monkeypatch.setattr(pdf_text, "run_in_child_process", read_batch)
+
+    expected = [
+        ([1, 2], 0.06, 0.95, 300, 1810.0),
+        ([3, 4], 0.06, 0.95, 300, 1810.0),
+        ([5], 0.06, 0.95, 300, 1810.0),
+    ]
+    if fails_on_second_batch:
+        with pytest.raises(TimeoutError) as error:
+            pdf_text.read_page_text_bands(
+                "report.pdf", [1, 2, 3, 4, 5], header_y=0.06, footer_y=0.95, timeout=300
+            )
+        assert error.value is timeout_error
+        assert calls == expected[:2]
+        return
+
+    bands = pdf_text.read_page_text_bands(
+        "report.pdf", [1, 2, 3, 4, 5], header_y=0.06, footer_y=0.95, timeout=300
+    )
+    assert calls == expected
+    assert {page: record.content for page, record in bands.items()} == {
+        page: f"Body {page}" for page in range(1, 6)
+    }
+
+
 def test_run_text_scan_native_uses_read_page_text_bands(
     monkeypatch,
     tmp_path: Path,
```

**File**: `apps/worker/tests/contract/test_page_memory_page_renderer_scope_path_contract.py` (modified, +80/-1)
```diff
@@ -12,9 +12,11 @@
 os.environ.setdefault("S3_TEMP_PATH", "/tmp")
 
 from pathlib import Path
+from types import SimpleNamespace
 
 import pytest
 
+import app.services.document_agent.visual as visual
 import app.services.page_memory.page_renderer as page_renderer
 
 
@@ -60,5 +62,82 @@ def _fake_render_pages(ctx, pages, **kwargs):
     assert captured["folder_name"] == "pages/p58-60"
     assert captured["prefix"] == ""
     assert len(results) == 1
-    assert results[0].image_path.endswith("/pages/p58-60/page-60.png")
+    assert Path(results[0].image_path) == tmp_path / "pages" / "p58-60" / "page-60.png"
     assert Path(results[0].image_path).is_file()
+
+
+def test_render_document_pages_batches_pages_under_one_deadline(
+    tmp_path: Path, monkeypatch: pytest.MonkeyPatch
+) -> None:
+    calls: list[tuple[list[int], int, float | None]] = []
+
+    def render_batch(
+        worker,
+        pdf_path: str,
+        pages: list[int],
+        output_dir: str,
+        dpi: int,
+        prefix: str,
+        *,
+        timeout: int,
+        deadline: float | None = None,
+    ) -> dict[str, list[dict[str, int | str]]]:
+        assert worker is visual._render_pages_worker
+        assert pdf_path == str(tmp_path / "doc.pdf")
+        assert Path(output_dir) == tmp_path / "pages" / "m0"
+        assert dpi == 144
+        assert prefix == ""
+        assert len(pages) <= 100
+        calls.append((pages, timeout, deadline))
+        return {
+            "results": [
+                {"page": page, "png_path": f"{output_dir}/page-{page}.png"}
+                for page in pages
+            ]
+        }
+
+    monkeypatch.setattr(visual, "run_in_child_process", render_batch)
+    monkeypatch.setattr(page_renderer, "time", SimpleNamespace(monotonic=lambda: 50.0))
+    results = page_renderer.render_document_pages(
+        pdf_path=str(tmp_path / "doc.pdf"),
+        page_count=201,
+        output_dir=str(tmp_path),
+        scope_id="m0",
+        pages=[*range(201, 0, -1), 0, 201, 202],
+        page_texts={101: "body text"},
+        dpi=144,
+        timeout=900,
+    )
+
+    assert calls == [
+        (list(range(1, 101)), 300, 1850.0),
+        (list(range(101, 201)), 300, 1850.0),
+        ([201], 300, 1850.0),
+    ]
+    assert [page.page_index for page in results] == list(range(1, 202))
+    assert results[100].raw_text == "body text"
+    assert Path(results[-1].image_path).name == "page-201.png"
+
+
+def test_render_document_pages_aborts_after_a_batch_timeout(
+    tmp_path: Path, monkeypatch: pytest.MonkeyPatch
+) -> None:
+    attempted: list[int] = []
+
+    def render_batch(worker, pdf_path, pages, output_dir, dpi, prefix, **kwargs):
+        attempted.append(pages[0])
+        if pages[0] >= 101:
+            raise TimeoutError("render batch timed out")
+        return {"results": []}
+
+    monkeypatch.setattr(visual, "run_in_child_process", render_batch)
+
+    with pytest.raises(TimeoutError, match="render batch timed out"):
+        page_renderer.render_document_pages(
+            pdf_path=str(tmp_path / "doc.pdf"),
+            page_count=201,
+            output_dir=str(tmp_path),
+            scope_id="m0",
+        )
+
+    assert attempted == [1, 101]
```

#### Recent Merged Pull Requests:
- **PR #623** (2026-12-11): Bound document worker subprocesses and unblock publication (@suguanYang)
- **PR #622** (2026-12-10): Batch PDF body text scanning under a shared deadline (@suguanYang)
- **PR #621** (2026-12-10): Batch PDF text probing under a shared deadline (@suguanYang)
- **PR #619** (2026-12-10): Recover PDF TOC when extraction rejects the confirmed start (@suguanYang)
- **PR #617** (2026-12-09): chore: promote main to staging (retrieval without image bytes, DOCX asset filenames, pool cancellation) (@EricNGOntos)
- **PR #616** (2026-12-09): Let retrieval callers skip downloading image bytes (@EricNGOntos)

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

## X. Empirical Invariant Guard in test_lexical_input_budget_contract.py

**RULE**:
When implementing operations in `apps/api/tests/contract/test_lexical_input_budget_contract.py`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in Ontos-AI/knowhere. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `fade7ecd`: . Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `apps/api/tests/contract/test_lexical_input_budget_contract.py`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
@pytest.mark.parametrize("shape", ["content", "metadata", "empty_rows"])
def test_native_source_reads_only_the_budgeted_compiler_fields(
    parsedRuntime: tuple[Engine, str], monkeypatch: pytest.MonkeyPatch,
) -> None:
    from shared.core.config import settings
    from shared.models.database.document import DocumentChunk
    from shared.services.retrieval.lexical.opensearch import OpenSearchLexicalIndex
    from shared.services.retrieval.lexical.worker import IndexingWorker, _Context

    engine, jobId = parsedRuntime
    unusedSearchText: str = "legacy " * 16_384
    with Session(engine) as db:
        chunk = db.scalars(select(DocumentChunk)).one()
        chunk.content_search_text = unusedSearchText
        chunk.path_search_text = unusedSearchText
        chunk.term_search_text = unusedSearchText
        expectedContent: str = chunk.content or ""
        expectedMetadata: dict[str, object] = dict(chunk.chunk_metadata or {})
        db.commit()
    monkeypatch.setattr(settings, "KNOWHERE_INDEXING_INPUT_MAXIMUM_BYTES", 32_768)
    worker: IndexingWorker = IndexingWorker(sessionFactory=sessionmaker(engine, expire_on_commit=False))
    _admitNative(worker, engine, monkeypatch)
 
```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
@pytest.mark.parametrize("shape", ["content", "metadata", "legacy_search", "empty_rows"])
        elif shape == "legacy_search":
            chunk.term_search_text = "legacy" * 16_384
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `fade7ecd` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
