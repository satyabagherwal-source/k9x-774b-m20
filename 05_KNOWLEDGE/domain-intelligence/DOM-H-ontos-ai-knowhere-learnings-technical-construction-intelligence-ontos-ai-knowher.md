# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: ontos-ai-knowhere-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "ontos-ai-knowhere-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-12T20:09:58.049Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-ontos-ai-knowhere-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [ontos-ai-knowhere-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-12T20:09:58.049Z`  
> **Learning ID**: `LEARN-EVO-ontos-ai-knowhere-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), B (Product Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), L (Deployment & Operations Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 51%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from ontos-ai-knowhere-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/ontos-ai-knowhere-learnings.md`  
> **Source**: github ([https://github.com/Ontos-AI/knowhere](https://github.com/Ontos-AI/knowhere))  
> **Source Version**: `0cce2091`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-12T20:09:09.270Z  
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
> **Harvest Timestamp**: 2026-12-12T20:09:09.265Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `Ontos-AI/knowhere`
- **Description**: Knowhere extracts, parses, and outputs structured chunks ready for AI Agents and RAG.
- **Primary Language / Ecosystem**: Python
- **Discovered Manifests / Configurations**: pyproject.toml, README.md
- **Stars / Engagement**: 4317 stars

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

### Incident Patch 1: `2d86e1b2` (2026-12-12)
**Commit Message**: Potential fix for pull request finding 'CodeQL / Unused import'

Co-authored-by: Copilot Autofix powered by AI <62310815+github-advanced-security[bot]@users.noreply.github.com>

**File**: `packages/shared-python/shared/services/ai/openai_compatible_client_sync.py` (modified, +0/-1)
```diff
@@ -22,7 +22,6 @@
 from shared.core.exceptions.domain_exceptions import (
     InvalidByokConfigException,
     LLMServiceException,
-    UnavailableException,
 )
 from shared.core.exceptions.knowhere_exception import KnowhereException
 from shared.services.ai.byok_provider_error import classify_byok_provider_error
```

---

### Incident Patch 2: `0cce2091` (2026-12-12)
**Commit Message**: Merge pull request #624 from Ontos-AI/fix/wangbinqi/byok-provider-validation

Validate BYOK endpoints and retry only transient failures

**File**: `apps/api/app/services/document_ingestion/service.py` (modified, +6/-1)
```diff
@@ -1,5 +1,6 @@
 from __future__ import annotations
 
+import asyncio
 import os
 import uuid
 from collections.abc import Callable
@@ -35,6 +36,7 @@
 from app.services.document_ingestion.demo_scope import resolve_demo_scope
 from shared.core.exceptions.domain_exceptions import (
     ConflictException,
+    InvalidByokConfigException,
     JobOperationException,
     NotFoundException,
     PermissionDeniedException,
@@ -45,6 +47,7 @@
 from shared.core.exceptions.webhook_exceptions import WebhookConfigException
 from shared.models.schemas.job import ConfirmUploadRequest, JobCreateBase, JobCreateV2, JobResponse
 from shared.models.schemas.job_metadata import JobMetadataHelper
+from shared.services.ai.byok_validation import validate_byok_config
 from shared.services.http.url_file_type import resolve_file_extension_async
 from shared.services.http.url_security import validate_http_url_and_resolve_ip_async
 
@@ -170,7 +173,7 @@ async def _create_job_with_command_factory(
             raise
         except NotFoundException:
             raise
-        except ValidationException:
+        except (InvalidByokConfigException, ValidationException):
             raise
         except ConflictException:
             raise
@@ -225,6 +228,8 @@ async def _validate_create_payload(
         api_version: ApiVersion,
     ) -> str:
         _validate_public_mode_selector_fields(payload, api_version=api_version)
+        if isinstance(payload, JobCreateV2) and payload.llm_config is not None:
+            await asyncio.to_thread(validate_byok_config, payload.llm_config)
 
         if (
             isinstance(payload, JobCreateV2)
```

**File**: `apps/api/tests/contract/test_exception_handlers_contract.py` (modified, +42/-0)
```diff
@@ -3,6 +3,9 @@
 import sys
 from pathlib import Path
 from typing import cast
+from unittest.mock import AsyncMock
+
+import pytest
 
 from fastapi import FastAPI
 from httpx import ASGITransport, AsyncClient
@@ -89,3 +92,42 @@ async def test_get_to_post_only_route_returns_method_not_allowed() -> None:
     assert response_json["success"] is False
     assert error["code"] == "METHOD_NOT_ALLOWED"
     assert error["message"] == "Method not allowed"
+
+
+@pytest.mark.parametrize(
+    "base_url",
+    ["https://localhost/v1", "https://user:example@localhost/v1", "http://provider.example.test/v1"],
+)
+async def test_create_job_rejects_unsafe_byok_before_creating_job(
+    monkeypatch: pytest.MonkeyPatch,
+    base_url: str,
+) -> None:
+    _prepare_api_app_imports()
+    from app.api.v2.routes import jobs
+    from app.core.exception_handlers import setup_exception_handlers
+    from app.services.rate_limit.data_structures import CurrentUser
+
+    app: FastAPI = FastAPI()
+    app.include_router(jobs.router, prefix="/v2/jobs")
+    setup_exception_handlers(app)
+    app.dependency_overrides[jobs.get_db] = lambda: None
+    app.dependency_overrides[jobs.require_billing_limits] = lambda: CurrentUser("test-user", "guest")
+    app.dependency_overrides[jobs.require_write_permission] = lambda: None
+    create_job: AsyncMock = AsyncMock()
+    monkeypatch.setattr(jobs._document_ingestion_service._creation_service, "create_job", create_job)
+
+    async with AsyncClient(transport=ASGITransport(app=app), base_url="http://test") as client:
+        response = await client.post("/v2/jobs", json={
+            "source_type": "file",
+            "file_name": "example.png",
+            "llm_config": {
+                "vision": {"api_key": "test-key", "model": "test-model", "base_url": base_url},
+            },
+        })
+
+    assert response.status_code == 422
+    error = response.json()["error"]
+    assert error["code"] == "INVALID_ARGUMENT"
+    assert error["details"]["reason"] == "INVALID_BYOK_CONFIG"
+    assert error["details"]["field"] == "llm_config.vision.base_url"
+    create_job.assert_not_awaited()
```

**File**: `apps/worker/app/core/tasks/base_task.py` (modified, +5/-1)
```diff
@@ -8,7 +8,10 @@
 from celery import Task
 from loguru import logger
 
-from shared.core.exceptions.domain_exceptions import UnknownException
+from shared.core.exceptions.domain_exceptions import (
+    InvalidByokConfigException,
+    UnknownException,
+)
 from shared.core.exceptions.knowhere_exception import KnowhereException
 from shared.core.logging import LogEvent
 
@@ -17,6 +20,7 @@ class DocumentIngestionBaseTask(Task):
     """Base task class for worker-side Document Ingestion error handling."""
 
     finalize_job_on_failure: bool = True
+    throws: tuple[type[Exception], ...] = (InvalidByokConfigException,)
 
     def on_success(self, retval, task_id, args, kwargs):
         """Task success callback."""
```

**File**: `apps/worker/app/services/document_ingestion/processing_run.py` (modified, +12/-1)
```diff
@@ -41,10 +41,15 @@
     cleanup_stage_tracker,
     init_stage_tracker,
 )
+from pydantic import ValidationError
+
 from shared.core.exceptions.domain_exceptions import (
+    InvalidByokConfigException,
     UnavailableException,
 )
 from shared.models.schemas.job_metadata import JobMetadataHelper
+from shared.models.schemas.llm_config import LLMConfig
+from shared.services.ai.byok_validation import validate_byok_config
 from shared.services.ai.llm_overrides import cleanup_llm_overrides, init_llm_overrides
 from shared.services.ai.token_tracking import cleanup_token_tracker, init_token_tracker
 from shared.services.jobs.lifecycle.service import get_sync_job_lifecycle_service
@@ -143,10 +148,16 @@ def _run_parse_job(
 ) -> dict[str, object]:
     if job_context.parsingOwnerToken is not None:
         ParsingOwnership().assertOwned(job_id, job_context.parsingOwnerToken)
+    try:
+        llm_config: LLMConfig | None = JobMetadataHelper.get_llm_config(job_context.job_metadata)
+    except ValidationError:
+        raise InvalidByokConfigException("The job has an invalid BYOK configuration.") from None
+    if llm_config is not None:
+        validate_byok_config(llm_config)
     lifecycle_service.update_progress(job_id, progress=10, message="Parsing document...")
     token_usage_dict = init_token_tracker()
     stage_timing_dict = init_stage_tracker()
-    init_llm_overrides(JobMetadataHelper.get_llm_config(job_context.job_metadata))
+    init_llm_overrides(llm_config)
 
     try:
         prepared_source = prepare_source_file(
```

**File**: `apps/worker/app/services/document_parser/formats/image/parser.py` (modified, +2/-0)
```diff
@@ -173,6 +173,8 @@ def ask_image(
                 if isinstance(resp, str) and resp.strip().lower() in ("null", "none"):
                     resp = None
             return resp
+        except KnowhereException:
+            raise
         except Exception as e:
             logger.error(f"Failed to understand image content: {e}\nResponse: {resp}")
             raise LLMServiceException(
```

**File**: `apps/worker/tests/contract/test_image_parse_contract.py` (modified, +32/-1)
```diff
@@ -2,7 +2,9 @@
 
 import os
 from pathlib import Path
+from types import SimpleNamespace
 from typing import Any
+from unittest.mock import Mock
 
 os.environ.setdefault("DATABASE_URL", "postgresql+asyncpg://test:test@localhost/test")
 os.environ.setdefault("TMP_PATH", "/tmp/knowhere-test")
@@ -18,7 +20,10 @@
 from app.services.document_parser.formats.image.parser import parse_image
 from app.services.document_parser.formats.image.vlm_input import MAX_VLM_FRAMES
 from app.services.document_parser.orchestration.postprocess import apply_parse_postprocess
-from shared.core.exceptions.domain_exceptions import ImageParsingException
+from shared.core.exceptions.domain_exceptions import (
+    ImageParsingException,
+    InvalidByokConfigException,
+)
 from shared.services.ai.summary.model import AssetSummary
 from shared.services.chunks.dataframe_chunk_converter import dataframe_to_chunks
 
@@ -299,3 +304,29 @@ def test_image_parse_rejects_undecodable_source(tmp_path: Path) -> None:
         assert exc.details["reason"] == "IMAGE_DECODE_FAILED"
     else:
         raise AssertionError("expected ImageParsingException")
+
+
+def test_image_parse_preserves_invalid_byok_error(
+    tmp_path: Path, monkeypatch: MonkeyPatch,
+) -> None:
+    from app.services.document_parser.formats.image import parser
+
+    source: Path = tmp_path / "example.png"
+    _write_image(source, kind="png")
+    provider_failure: InvalidByokConfigException = InvalidByokConfigException(
+        "The BYOK provider rejected the API key or access to the model."
+    )
+    chat_completion: Mock = Mock(side_effect=provider_failure)
+    client: SimpleNamespace = SimpleNamespace(chat_completion=chat_completion)
+    monkeypatch.setattr(parser, "get_vision_client", lambda **kwargs: (client, "test-model"))
+
+    with pytest.raises(InvalidByokConfigException) as caught:
+        parser.parse_image(
+            str(source),
+            filename=source.name,
+            output_dir=str(tmp_path / "output"),
+            base_llm_paras={"summary_image": True, "frag_desc": ""},
+        )
+
+    assert caught.value is provider_failure
+    chat_completion.assert_called_once()
```

**File**: `packages/shared-python/shared/core/exceptions/domain_exceptions.py` (modified, +19/-0)
```diff
@@ -99,6 +99,25 @@ def __init__(
         self.violations = violations
 
 
+class InvalidByokConfigException(KnowhereException):
+    """The job supplied an unusable OpenAI-compatible provider configuration."""
+
+    def __init__(
+        self,
+        user_message: str,
+        *,
+        field: str = "llm_config",
+        internal_message: str | None = None,
+    ) -> None:
+        super().__init__(
+            code=ErrorCode.INVALID_ARGUMENT,
+            internal_message=internal_message or user_message,
+            user_message=user_message,
+            http_status_code=422,
+            details={"reason": "INVALID_BYOK_CONFIG", "field": field},
+        )
+
+
 class AuthException(KnowhereException):
     """
     Authentication failed. HTTP 401.
```

**File**: `packages/shared-python/shared/services/ai/byok_provider_error.py` (added, +77/-0)
```diff
@@ -0,0 +1,77 @@
+"""Classify failures from a caller-configured OpenAI-compatible provider."""
+
+from json import JSONDecodeError
+from ssl import SSLCertVerificationError
+
+import httpx
+import openai
+
+from shared.core.exceptions.domain_exceptions import (
+    InvalidByokConfigException,
+    TimeoutException,
+    UnavailableException,
+    UnknownException,
+)
+from shared.core.exceptions.knowhere_exception import KnowhereException
+
+_TRANSIENT_STATUSES: frozenset[int] = frozenset({408, 429, 500, 502, 503, 504})
+_QUOTA_EXHAUSTED_CODES: frozenset[str] = frozenset({
+    "insufficient_quota", "billing_hard_limit_reached",
+})
+
+
+def classify_byok_provider_error(error: Exception) -> KnowhereException:
+    """Preserve URL policy failures and retry only recognized transient errors."""
+    if isinstance(error, UnicodeEncodeError) or (
+        isinstance(error, openai.APIConnectionError)
+        and isinstance(error.__cause__, httpx.LocalProtocolError)
+    ):
+        return InvalidByokConfigException("The BYOK request could not be encoded for HTTP.")
+    if isinstance(error, openai.APITimeoutError):
+        return TimeoutException(
+            internal_message="The BYOK provider request timed out.",
+            user_message="The BYOK provider timed out. Try again later.",
+            retry_after=1,
+        )
+    if isinstance(error, openai.APIConnectionError):
+        cause: BaseException | None = error.__cause__
+        if isinstance(cause, KnowhereException):
+            return cause
+        while cause is not None:
+            if isinstance(cause, SSLCertVerificationError):
+                return InvalidByokConfigException(
+                    "The BYOK endpoint must have a valid HTTPS certificate."
+                )
+            cause = cause.__cause__
+        if isinstance(error.__cause__, (httpx.NetworkError, httpx.RemoteProtocolError)):
+            return _build_provider_unavailable("The BYOK provider connection failed.")
+    if isinstance(error, openai.APIStatusError):
+        return _classify_provider_status(error)
+    if isinstance(error, (JSONDecodeError, openai.APIResponseValidationError, httpx.DecodingError)):
+        return InvalidByokConfigException(
+            "The BYOK endpoint did not return a valid OpenAI-compatible response."
+        )
+    return UnknownException(
+        original_exception=RuntimeError(f"Unexpected BYOK request failure ({type(error).__name__})."),
+    )
+
+
+def _classify_provider_status(error: openai.APIStatusError) -> KnowhereException:
+    status: int = error.status_code
+    if status == 402 or (isinstance(error.code, str) and error.code in _QUOTA_EXHAUSTED_CODES):
+        return InvalidByokConfigException("The BYOK provider account has insufficient quota.")
+    if status in _TRANSIENT_STATUSES:
+        return _build_provider_unavailable(f"The BYOK provider returned HTTP {status}.")
+    if status in {401, 403}:
+        return InvalidByokConfigException("The BYOK provider rejected the API key or access to the model.")
+    return InvalidByokConfigException(
+        f"The BYOK provider returned HTTP {status}. Check the base URL and model."
+    )
+
+
+def _build_provider_unavailable(internal_message: str) -> UnavailableException:
+    return UnavailableException(
+        internal_message=internal_message,
+        user_message="The BYOK provider is temporarily unavailable. Try again later.",
+        retry_after=1,
+    )
```

#### Recent Merged Pull Requests:
- **PR #624** (2026-12-12): Validate BYOK endpoints and retry only transient failures (@suguanYang)
- **PR #623** (2026-12-11): Bound document worker subprocesses and unblock publication (@suguanYang)
- **PR #622** (2026-12-10): Batch PDF body text scanning under a shared deadline (@suguanYang)
- **PR #621** (2026-12-10): Batch PDF text probing under a shared deadline (@suguanYang)
- **PR #619** (2026-12-10): Recover PDF TOC when extraction rejects the confirmed start (@suguanYang)
- **PR #617** (2026-12-09): chore: promote main to staging (retrieval without image bytes, DOCX asset filenames, pool cancellation) (@EricNGOntos)

---

## 3. Empirical Evidence & Compliance Certification
- **Evidence Provenance**: Fetched directly from verified official GitHub REST API.
- **Zero Disk Footprint**: 0 bytes of unnecessary repository bloat stored locally.
- **TOS & Free-Tier Adherence**: Request pace complied with public API guidelines without fee, penalty, or unauthorized scraping.

---

## 4. Promotion & Integration Status
- **Status**: HARVESTED_DEEP_FORENSIC
- **Master Brain Sync**: Auto-committed to local/remote Master Brain repository.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
