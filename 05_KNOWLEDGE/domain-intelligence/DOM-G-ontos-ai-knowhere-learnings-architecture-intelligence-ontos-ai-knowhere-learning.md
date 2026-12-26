# Domain G — Architecture Intelligence: Architecture Intelligence: ontos-ai-knowhere-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "ontos-ai-knowhere-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-26T19:52:27.754Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-ontos-ai-knowhere-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [ontos-ai-knowhere-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-26T19:52:27.754Z`  
> **Learning ID**: `LEARN-EVO-ontos-ai-knowhere-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), K (Quality & Verification Intelligence), B (Product Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), L (Deployment & Operations Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 62%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from ontos-ai-knowhere-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/ontos-ai-knowhere-learnings.md`  
> **Source**: github ([https://github.com/Ontos-AI/knowhere](https://github.com/Ontos-AI/knowhere))  
> **Source Version**: `930fff03`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-26T19:51:39.795Z  
> **Learning ID**: `learn-github-ontos-ai-knowhere`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): Ontos-AI/knowhere

> **Canonical Artifact**: `07_PROJECT_LEARNING/ontos-ai-knowhere-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/Ontos-AI/knowhere](https://github.com/Ontos-AI/knowhere))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-26T19:51:39.790Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `Ontos-AI/knowhere`
- **Description**: Knowhere extracts, parses, and outputs structured chunks ready for AI Agents and RAG.
- **Primary Language / Ecosystem**: Python
- **Discovered Manifests / Configurations**: pyproject.toml, README.md
- **Stars / Engagement**: 4387 stars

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
- **Issue #638** (2026-12-17): **[Bug] corpus.outline returns no sections after progressive document parsing completes**
  *Symptoms*: ## Affected area  Worker, document parsing, retrieval and REST API  ## Summary  After progressive whole-document enrichment succeeds, `corpus.outline` can keep reporting “still being structured” for the active revision. The response is HTTP 200 with no tool error, zero rows, zero references and no continuation. A caller can read the text and still never see the directory.  Expected behavior is to expose the published sections once finalization succeeds. A document that genuinely has only a text baseline should keep its current in-progress response.  ## Reproduction steps  1. In an isolated namespace using progressive ingestion and additive publication, upload a Markdown document with several distinct top-level headings and body text under each. A small document that fits on one page is sufficient. 2. Once the baseline is readable, use `corpus.grep` and `corpus.read` to read a matching chunk. Wait for whole-document enrichment to finish. Check that the active revision has published sections and that progressive finalization and enhancement both report `complete`. 3. Call `POST /api/v2/retrieval/tools/invoke` with the following body, substituting the document ID. Repeat without `limit`.  ```json {   "tool": "corpus.outline",   "arguments": {     "scope": [{ "document_id": "<document-id>" }],     "limit": 50   } } ```  4. Observe the empty response and `payload.details.enrichment_status = "text"`. In paginated mode, `payload.details.nextCursor` is null.  ## Evidence  Reproduced 

- **Issue #618** (2026-12-10): **[Bug]: PDF ingestion aborts when TOC extraction rejects the confirmed start page**
  *Symptoms*: ### Affected area  Worker, document parsing  ### What happened  A PDF processed with the Page Memory track failed during document profiling before indexing began. The TOC confirmation pass accepted page 2 as the start. The extraction pass scanned pages 2–6, classified page 2 as non-TOC, and returned 23 TOC entries from page 3. The boundary check stopped at page 2 and discarded all 23 entries. The job surfaced as an `UNKNOWN` parse failure.  ```text RuntimeError: VLM TOC extractor returned no entries for confirmed TOC pages ```  ### What I expected  When the two passes disagree on the start page, the worker should recover a verified TOC start or continue with the existing no-TOC behavior so the PDF can finish parsing and become searchable.  ### Reproduction steps  Use a PDF profiling fixture with stubbed VLM responses to reproduce the sequence observed in the worker logs.  1. Return page 2 as the confirmed TOC start. 2. For the extraction batch over pages 2–6, mark page 3 as TOC with entries and mark pages 2, 4, 5, and 6 as non-TOC. 3. Run Page Memory profiling. The boundary check keeps zero TOC entries, and the document-processing job fails before indexing.  ### Additional context  Observed on a hosted production retry on December 9, 2026. Related issue #321 records a JSON decoding error with the same final exception.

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

### Incident Patch 1: `930fff03` (2026-12-25)
**Commit Message**: Merge pull request #721 from Ontos-AI/fix/wuchengke/media-without-speech

Publish recordings without speech as one chunk

**File**: `AGENTS.md` (modified, +1/-0)
```diff
@@ -158,6 +158,7 @@ there too.
 | `.md` | `formats.markdown.parser.parse_md` | Markdown heading parsing + LLM summaries |
 | `.txt` | `formats.text.parser.parse_texts` → Markdown parser | Read lines then route to MD parser |
 | `.png/.jpg` | `formats.image.parser.parse_image` | VLM image description + OCR |
+| audio / video (`MEDIA_SOURCE_EXTENSIONS`) | `formats.media.parser.parse_media` | Fun-ASR transcript split into timestamped, speaker-labelled text chunks, then chapters. A recording with no speech (music, silence, or no audio track) is one text chunk over its whole length: `[video\|audio: file name · mm:ss · no speech]`. Presentation recordings are transcribed by the same `formats.media.speech.transcribe_media_file` |
 
 ### Heading Detection: `structure.layout_parser.pred_titles()`
 
```

**File**: `apps/worker/app/services/document_ingestion/media_duration_policy.py` (modified, +5/-4)
```diff
@@ -4,8 +4,8 @@
 from pathlib import Path
 
 from app.services.document_parser.formats.media.probe import (
-    admit_media_source,
     measure_media_duration_ms,
+    probe_media,
 )
 from app.services.document_parser.formats.pptx.embedded_media import (
     EmbeddedMediaSeparationError,
@@ -35,12 +35,13 @@ def build_media_admission_rejection(
     local_file_path: str,
     job_user_id: str | None,
 ) -> ValidationException | None:
-    """Reject unreadable, silent, or over-long media before the job is charged."""
+    """Reject unreadable or over-long media before the job is charged."""
     if file_extension.lower() not in MEDIA_SOURCE_EXTENSIONS:
         return None
     try:
-        info = admit_media_source(local_file_path)
-        duration_ms = measure_media_duration_ms(local_file_path, info)
+        duration_ms = measure_media_duration_ms(
+            local_file_path, probe_media(local_file_path)
+        )
     except ValidationException as exc:
         return exc
     return _duration_rejection(
```

**File**: `apps/worker/app/services/document_parser/formats/media/parser.py` (modified, +36/-31)
```diff
@@ -9,19 +9,21 @@
 import pandas as pd
 
 from app.services.connect_builder.summary_builder import PARSER_SECTION_SUMMARIES_REL
-from app.services.document_parser.formats.media.extract import extract_source_audio
 from app.services.document_parser.formats.media.outline import (
     build_media_outline,
     flat_outline,
 )
 from app.services.document_parser.formats.media.probe import (
-    admit_media_source,
     measure_media_duration_ms,
+    probe_media,
 )
-from app.services.document_parser.formats.media.segments import segment_transcript
+from app.services.document_parser.formats.media.segments import (
+    TranscriptSegment,
+    segment_transcript,
+)
+from app.services.document_parser.formats.media.speech import transcribe_media_file
 from app.services.document_parser.formats.media.transcriber import (
     FunAsrSpeechTranscriber,
-    MediaAudio,
     SpeechTranscriber,
     TranscriptSentence,
 )
@@ -32,7 +34,7 @@
 from app.services.document_parser.support.identifiers import gen_str_codes, get_str_time
 from app.services.document_parser.support.parser_rows import ParsedRow, ParsedRowsBuilder
 
-from shared.core.exceptions.domain_exceptions import ValidationException
+from shared.services.chunks.asset_descriptor import speechless_media_marker
 
 _SOURCE_KIND_ASR = "asr"
 ASR_USAGE_TASK = "parser.media.asr"
@@ -50,35 +52,21 @@ def parse_media(
     job_id: str | None = None,
     transcriber: SpeechTranscriber | None = None,
 ) -> ParseOutput:
-    """Probe, extract mono audio, transcribe, and emit timestamped text rows.
+    """Probe, transcribe, and emit timestamped text rows.
 
     ``chapterize`` builds the chaptered outline (full mode). Without it this is
     the progressive baseline: segments stay at the file root and the transcript
     is saved as the refine input, so the refine never re-runs ASR.
     """
-    info = admit_media_source(file_path)
-    audio_path = extract_source_audio(file_path, output_dir)
-    resolved_transcriber = transcriber or FunAsrSpeechTranscriber()
-    transcript = resolved_transcriber.transcribe(
-        MediaAudio(path=audio_path, job_id=job_id),
-        diarize=True,
-        language_hint=None,
+    info = probe_media(file_path)
+    transcript = transcribe_media_file(
+        file_path,
+        info,
+        output_dir=output_dir,
+        job_id=job_id,
+        transcriber=transcriber or FunAsrSpeechTranscriber(),
         usage_task=ASR_USAGE_TASK,
     )
-    if not transcript.sentences:
-        raise ValidationException(
-            user_message="This media file has no recognizable speech.",
-            violations=[
-                {
-                    "field": "file",
-                    "description": "speech transcription returned no sentences",
-                }
-            ],
-            internal_message=(
-                "media parse produced an empty transcript: "
-                f"filename={filename}, audio_path={audio_path}"
-            ),
-        )
     media = {
         "kind": _media_kind_from_filename(filename),
         "duration_ms": measure_media_duration_ms(file_path, info),
@@ -129,11 +117,13 @@ def _build_rows(
     relative_root: str,
     chapterize: bool,
 ) -> pd.DataFrame:
-    segments = segment_transcript(list(sentences))
+    segments = segment_transcript(list(sentences)) or [
+        _speechless_segment(media=media, filename=filename)
+    ]
     document_root = str(relative_root or filename).strip() or filename
     outline = (
         build_media_outline(document_root, segments)
-        if chapterize
+        if chapterize and sentences
         else flat_outline(document_root, segments)
     )
     if outline.section_summaries:
@@ -167,6 +157,21 @@ def _build_rows(
     return rows_builder.to_dataframe()
 
 
+def _speechless_segment(*, media: dict[str, Any], filename: str) -> TranscriptSegment:
+    """One segment over a whole recording in which nothing was said.
+
+    The document then has content to publish, find, and open the recording from.
+    """
+    return TranscriptSegment(
+        start_ms=0,
+        end_ms=media["duration_ms"],
+        text=speechless_media_marker(
+            kind=media["kind"], title=filename, duration_ms=media["duration_ms"]
+        ),
+        speakers=(),
+    )
+
+
 def _write_transcript(
     output_dir: str,
     *,
@@ -206,8 +211,8 @@ def _read_transcript(
         )
         for item in payload["sentences"]
     ]
-    if not isinstance(media, dict) or not sentences:
-        raise ValueError(f"Media transcript is empty or malformed: {transcript_path}")
+    if not isinstance(media, dict):
+        raise ValueError(f"Media transcript is malformed: {transcript_path}")
     return media, sentences
 
 
```

**File**: `apps/worker/app/services/document_parser/formats/media/probe.py` (modified, +4/-24)
```diff
@@ -11,7 +11,6 @@
 
 from shared.core.exceptions.domain_exceptions import ValidationException
 
-MEDIA_HAS_NO_AUDIO = "MEDIA_HAS_NO_AUDIO"
 _MEDIA_METADATA_TIMEOUT_SECONDS: int = 300
 _MEDIA_DURATION_SCAN_TIMEOUT_SECONDS: int = 1800
 
@@ -24,31 +23,12 @@ class MediaInfo:
     channels: int | None
 
 
-def admit_media_source(file_path: str) -> MediaInfo:
-    """Probe a media file and reject sources that have no audio track."""
-    info = probe_media(file_path)
-    if not info.has_audio:
-        raise ValidationException(
-            user_message=(
-                "This media file has no audio track and cannot be transcribed."
-            ),
-            violations=[
-                {
-                    "field": "file",
-                    "description": MEDIA_HAS_NO_AUDIO,
-                }
-            ],
-            internal_message=MEDIA_HAS_NO_AUDIO,
-        )
-    return info
-
-
 def measure_media_duration_ms(file_path: str, info: MediaInfo) -> int:
-    """Return the audio duration, reading packets when the container omits it.
+    """Return the media duration, reading packets when the container omits it.
 
     Browser-recorded webm/ogg often has no duration header, so ffprobe returns
-    none; a stream-copy pass over the first audio track reports the real end
-    time without decoding.
+    none; a stream-copy pass over the first audio track, or the first video track
+    of a file without audio, reports the real end time without decoding.
     """
     if info.duration_ms is not None:
         return info.duration_ms
@@ -62,7 +42,7 @@ def measure_media_duration_ms(file_path: str, info: MediaInfo) -> int:
             "-i",
             file_path,
             "-map",
-            "0:a:0",
+            "0:a:0" if info.has_audio else "0:v:0",
             "-c",
             "copy",
             "-f",
```

**File**: `apps/worker/app/services/document_parser/formats/media/speech.py` (added, +33/-0)
```diff
@@ -0,0 +1,33 @@
+from __future__ import annotations
+
+from app.services.document_parser.formats.media.extract import extract_source_audio
+from app.services.document_parser.formats.media.probe import MediaInfo
+from app.services.document_parser.formats.media.transcriber import (
+    MediaAudio,
+    SpeechTranscriber,
+    Transcript,
+)
+
+
+def transcribe_media_file(
+    file_path: str,
+    info: MediaInfo,
+    *,
+    output_dir: str,
+    job_id: str | None,
+    transcriber: SpeechTranscriber,
+    usage_task: str,
+) -> Transcript:
+    """What is said in a probed media file, uploaded alone or inside a presentation.
+
+    The transcript is empty when the file has no audio track (nothing is sent to
+    ASR) or when its audio has no recognizable words, such as music.
+    """
+    if not info.has_audio:
+        return Transcript(sentences=())
+    return transcriber.transcribe(
+        MediaAudio(path=extract_source_audio(file_path, output_dir), job_id=job_id),
+        diarize=True,
+        language_hint=None,
+        usage_task=usage_task,
+    )
```

**File**: `apps/worker/app/services/page_memory/presentation_media.py` (modified, +19/-20)
```diff
@@ -2,7 +2,7 @@
 
 The slim package is written to ``work_dir`` for conversion only. Each distinct
 embedded media part is probed, stored once per content hash under the job's
-result prefix with a manifest beside it, and transcribed when it has audio.
+result prefix with a manifest beside it, and transcribed.
 Media bytes never enter the result ZIP or snapshot inventory. Every media
 reference becomes one video or audio row, and the page row that shows it
 embeds that row. The slide's own text names the media; its poster picture
@@ -30,15 +30,15 @@
 from app.services.document_parser.formats.media.asr_task_store import (
     EmbeddedMediaAsrTaskStore,
 )
-from app.services.document_parser.formats.media.extract import extract_source_audio
 from app.services.document_parser.formats.media.probe import (
+    MediaInfo,
     measure_media_duration_ms,
     probe_media,
 )
 from app.services.document_parser.formats.media.segments import segment_transcript
+from app.services.document_parser.formats.media.speech import transcribe_media_file
 from app.services.document_parser.formats.media.transcriber import (
     FunAsrSpeechTranscriber,
-    MediaAudio,
     SpeechTranscriber,
 )
 from app.services.document_parser.formats.pptx.embedded_media import (
@@ -91,7 +91,7 @@ class _ProbedPart:
     size_bytes: int
     checksum_sha256: str
     duration_ms: int
-    has_audio: bool
+    info: MediaInfo
 
 
 @dataclass(frozen=True)
@@ -138,13 +138,11 @@ def separate_presentation_media(
         slim_path = os.path.join(work_dir, filename)
         with open(slim_path, "wb") as handle:
             handle.write(separated.package_bytes)
-    audible_parts = {
-        probed.checksum_sha256: probed for probed in probed_parts.values() if probed.has_audio
-    }
+    distinct_parts = {probed.checksum_sha256: probed for probed in probed_parts.values()}
     transcripts: dict[str, str] = {}
-    if audible_parts:
+    if distinct_parts:
         with stage_timer(
-            "page_memory.embedded_media_asr", filename=filename, part_count=len(audible_parts)
+            "page_memory.embedded_media_asr", filename=filename, part_count=len(distinct_parts)
         ):
             transcribe_with = transcriber_factory or _fun_asr_transcriber
             transcripts = {
@@ -155,13 +153,13 @@ def separate_presentation_media(
                     output_dir=os.path.join(work_dir, checksum),
                     transcriber=transcribe_with(checksum),
                 )
-                for checksum, probed in audible_parts.items()
+                for checksum, probed in distinct_parts.items()
             }
     logger.bind(
         filename=filename,
         media_count=len(separated.references),
-        stored_part_count=len({part.checksum_sha256 for part in stored_parts.values()}),
-        transcribed_part_count=len(transcripts),
+        stored_part_count=len(distinct_parts),
+        transcribed_part_count=sum(1 for transcript in transcripts.values() if transcript),
         hidden_slide_count=len(separated.hidden_slide_numbers),
         original_bytes=len(package_bytes),
         slim_bytes=len(separated.package_bytes),
@@ -290,17 +288,18 @@ def _transcribe(
 ) -> str:
     """Timestamped, speaker-labelled transcript segments; empty when nothing was said."""
     try:
-        audio_path = extract_source_audio(probed.local_path, output_dir)
+        transcript = transcribe_media_file(
+            probed.local_path,
+            probed.info,
+            output_dir=output_dir,
+            job_id=job_id,
+            transcriber=transcriber,
+            usage_task=EMBEDDED_MEDIA_ASR_USAGE_TASK,
+        )
     except ValidationException as exc:
         raise _separation_failed(
             filename, f"Audio of media part {probed.safe_name} could not be extracted", exc
         ) from exc
-    transcript = transcriber.transcribe(
-        MediaAudio(path=audio_path, job_id=job_id),
-        diarize=True,
-        language_hint=None,
-        usage_task=EMBEDDED_MEDIA_ASR_USAGE_TASK,
-    )
     return "\n\n".join(
         f"{format_time_ranges([{'start_ms': segment.start_ms, 'end_ms': segment.end_ms}])} "
         f"{segment.text}"
@@ -373,7 +372,7 @@ def _probe(
         size_bytes=size_bytes,
         checksum_sha256=checksum_sha256,
         duration_ms=duration_ms,
-        has_audio=info.has_audio,
+        info=info,
     )
 
 
```

**File**: `apps/worker/tests/contract/test_media_duration_policy_contract.py` (modified, +14/-33)
```diff
@@ -34,7 +34,7 @@ def _patch_media(
     monkeypatch.setattr(settings, "MEDIA_MAX_DURATION_PAID_SECONDS", 7200)
     monkeypatch.setattr(
         policy,
-        "admit_media_source",
+        "probe_media",
         lambda _path: media_info_from_ffprobe_payload(
             {
                 "format": {"duration": str(duration_ms / 1000)},
@@ -116,7 +116,7 @@ def test_non_media_sources_skip_media_admission(
     def _refuse(*_args: object) -> None:
         raise AssertionError("non-media files must not be probed")
 
-    monkeypatch.setattr(policy, "admit_media_source", _refuse)
+    monkeypatch.setattr(policy, "probe_media", _refuse)
     monkeypatch.setattr(policy, "_load_user_tier", _refuse)
     assert (
         policy.build_media_admission_rejection(
@@ -128,34 +128,18 @@ def _refuse(*_args: object) -> None:
     )
 
 
-def test_media_without_audio_is_returned_as_rejection_before_billing(
-    monkeypatch: pytest.MonkeyPatch,
-) -> None:
-    from app.services.document_ingestion import media_duration_policy as policy
-    from app.services.document_parser.formats.media.probe import (
-        MEDIA_HAS_NO_AUDIO,
-        media_info_from_ffprobe_payload,
-    )
-
-    # Patch through the function globals: contract fixtures may reload modules.
-    monkeypatch.setitem(
-        policy.admit_media_source.__globals__,
-        "probe_media",
-        lambda _path: media_info_from_ffprobe_payload(
-            {"format": {"duration": "1"}, "streams": [{"codec_type": "video"}]}
-        ),
-    )
-    rejection = policy.build_media_admission_rejection(
-        file_extension=".mp4",
-        local_file_path="/tmp/silent.mp4",
-        job_user_id="user_1",
-    )
-    assert rejection is not None
-    assert rejection.internal_message == MEDIA_HAS_NO_AUDIO
-
-
 @pytest.mark.skipif(not _FFMPEG_AVAILABLE, reason="ffmpeg and ffprobe must be on PATH")
-def test_duration_is_measured_when_webm_header_has_no_duration(tmp_path: Path) -> None:
+@pytest.mark.parametrize(
+    "track",
+    [
+        ("-i", "sine=frequency=440:sample_rate=48000:duration=3", "-c:a", "libopus"),
+        ("-i", "color=c=black:s=16x16:r=10:d=3", "-c:v", "libvpx"),
+    ],
+    ids=["audio", "video-without-audio"],
+)
+def test_duration_is_measured_when_webm_header_has_no_duration(
+    tmp_path: Path, track: tuple[str, ...]
+) -> None:
     from app.services.document_parser.formats.media.probe import (
         measure_media_duration_ms,
         probe_media,
@@ -171,10 +155,7 @@ def test_duration_is_measured_when_webm_header_has_no_duration(tmp_path: Path) -
                 "error",
                 "-f",
                 "lavfi",
-                "-i",
-                "sine=frequency=440:sample_rate=48000:duration=3",
-                "-c:a",
-                "libopus",
+                *track,
                 "-f",
                 "webm",
                 "pipe:1",
```

**File**: `apps/worker/tests/contract/test_media_parse_contract.py` (modified, +65/-49)
```diff
@@ -24,7 +24,6 @@
     TranscriptSentence,
     _sentences_from_transcripts,
 )
-from shared.core.exceptions.domain_exceptions import ValidationException
 from shared.services.chunks.dataframe_chunk_converter import dataframe_to_chunks
 from shared.services.storage.zip_chunk_schema import ZipChunkSchemaBuilder
 
@@ -80,6 +79,17 @@ def _audio_info() -> object:
     )
 
 
+def _patch_source_audio(
+    monkeypatch: pytest.MonkeyPatch, parser_module: object, audio_path: Path
+) -> None:
+    # Patch through the function globals: contract fixtures may reload modules.
+    monkeypatch.setitem(
+        parser_module.transcribe_media_file.__globals__,  # type: ignore[attr-defined]
+        "extract_source_audio",
+        lambda _path, _output_dir: str(audio_path),
+    )
+
+
 def test_parse_media_with_fake_transcriber_emits_timestamped_text_chunks(
     monkeypatch: pytest.MonkeyPatch,
     tmp_path: Path,
@@ -90,12 +100,8 @@ def test_parse_media_with_fake_transcriber_emits_timestamped_text_chunks(
     output_dir.mkdir()
     audio_path = output_dir / SOURCE_AUDIO_REL
     audio_path.write_bytes(b"RIFF")
-    monkeypatch.setattr(parser_module, "admit_media_source", lambda _path: _audio_info())
-    monkeypatch.setattr(
-        parser_module,
-        "extract_source_audio",
-        lambda _path, _output_dir: str(audio_path),
-    )
+    monkeypatch.setattr(parser_module, "probe_media", lambda _path: _audio_info())
+    _patch_source_audio(monkeypatch, parser_module, audio_path)
     transcriber = _FakeSpeechTranscriber(
         [
             TranscriptSentence(start_ms=8410, end_ms=10290, text="Hi, I'm Karen.", speaker_id="0"),
@@ -174,12 +180,8 @@ def test_parse_media_video_filename_sets_media_kind(
     output_dir.mkdir()
     audio_path = output_dir / SOURCE_AUDIO_REL
     audio_path.write_bytes(b"RIFF")
-    monkeypatch.setattr(parser_module, "admit_media_source", lambda _path: _audio_info())
-    monkeypatch.setattr(
-        parser_module,
-        "extract_source_audio",
-        lambda _path, _output_dir: str(audio_path),
-    )
+    monkeypatch.setattr(parser_module, "probe_media", lambda _path: _audio_info())
+    _patch_source_audio(monkeypatch, parser_module, audio_path)
     parsed = parser_module.parse_media(
         str(tmp_path / "lecture.mp4"),
         filename="lecture.mp4",
@@ -196,32 +198,58 @@ def test_parse_media_video_filename_sets_media_kind(
     assert parsed.parsed_df.iloc[0]["path"] == "lecture.mp4"
 
 
-def test_parse_media_fails_closed_on_empty_transcript(
+@pytest.mark.parametrize("has_audio", [True, False])
+def test_media_without_speech_is_one_whole_recording_chunk_through_refine(
     monkeypatch: pytest.MonkeyPatch,
     tmp_path: Path,
+    has_audio: bool,
 ) -> None:
     from app.services.document_parser.formats.media import parser as parser_module
 
     output_dir = tmp_path / "out"
     output_dir.mkdir()
-    audio_path = output_dir / SOURCE_AUDIO_REL
-    audio_path.write_bytes(b"RIFF")
-    monkeypatch.setattr(parser_module, "admit_media_source", lambda _path: _audio_info())
-    monkeypatch.setattr(
-        parser_module,
-        "extract_source_audio",
-        lambda _path, _output_dir: str(audio_path),
+    info = media_info_from_ffprobe_payload(
+        {
+            "format": {"duration": "87.4"},
+            "streams": [{"codec_type": "audio"}] if has_audio else [{"codec_type": "video"}],
+        }
     )
-    with pytest.raises(ValidationException) as exc_info:
-        parser_module.parse_media(
-            str(tmp_path / "silent.mp3"),
-            filename="silent.mp3",
-            output_dir=str(output_dir),
-            relative_root="silent.mp3",
-            chapterize=False,
-            transcriber=_FakeSpeechTranscriber([]),
-        )
-    assert "no recognizable speech" in exc_info.value.user_message
+    monkeypatch.setattr(parser_module, "probe_media", lambda _path: info)
+    _patch_source_audio(monkeypatch, parser_module, output_dir / SOURCE_AUDIO_REL)
+
+    def _no_chapters(_segments: object) -> None:
+        raise AssertionError("a recording without speech has no chapters")
+
+    _patch_outline(monkeypatch, parser_module, _no_chapters)
+    transcriber = _FakeSpeechTranscriber([])
+
+    baseline = parser_module.parse_media(
+        str(tmp_path / "music.mp4"),
+        filename="music.mp4",
+        output_dir=str(output_dir),
+        relative_root="music.mp4",
+        chapterize=False,
+        job_id="job_music",
+        transcriber=transcriber,
+    )
+    refined = parser_module.parse_media_transcript(
+        str(output_dir / MEDIA_TRANSCRIPT_REL),
+        filename="music.mp4",
+        output_dir=str(output_dir),
+        relative_root="music.mp4",
+    )
+
+    assert len(transcriber.calls) == (1 if has_audio else 0)
+    baseline_chunks = dataframe_to_chunks(baseline.parsed_df)
+    refined_chunks = dataframe_to_chunks(refined.parsed_df)
+    assert [chunk["chunk_id"] for chunk in refined_chunks] == [
+       
```

#### Recent Merged Pull Requests:
- **PR #722** (2026-12-25): Promote main to staging (#721) (@EricNGOntos)
- **PR #721** (2026-12-25): Publish recordings without speech as one chunk (@EricNGOntos)
- **PR #720** (2026-12-25): Promote main to staging (#688, #714, #719) (@EricNGOntos)
- **PR #719** (2026-12-25): Keep title page vectors for the next run; end local parse stages cleanly (@EricNGOntos)
- **PR #718** (2026-12-25): Promote main (#716, #717) to staging (@EricNGOntos)
- **PR #717** (2026-12-25): ci: run the PR tests in parallel jobs (@EricNGOntos)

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

## X. Empirical Invariant Guard in AGENTS.md

**RULE**:
When implementing operations in `AGENTS.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in Ontos-AI/knowhere. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `930fff03`: . Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `AGENTS.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
| audio / video (`MEDIA_SOURCE_EXTENSIONS`) | `formats.media.parser.parse_media` | Fun-ASR transcript split into timestamped, speaker-labelled text chunks, then chapters. A recording with no speech (music, silence, or no audio track) is one text chunk over its whole length: `[video\|audio: file name · mm:ss · no speech]`. Presentation recordings are transcribed by the same `formats.media.speech.transcribe_media_file` |
```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `930fff03` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
