# Domain L — Deployment & Operations Intelligence: Deployment & Operations Intelligence: ontos-ai-knowhere-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "ontos-ai-knowhere-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-25T07:46:50.984Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-ontos-ai-knowhere-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [ontos-ai-knowhere-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-25T07:46:50.984Z`  
> **Learning ID**: `LEARN-EVO-ontos-ai-knowhere-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain L (Deployment & Operations Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), H (Technical Construction Intelligence), J (Search & Distribution Intelligence), B (Product Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence)
- **Confidence Rating**: 53%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from ontos-ai-knowhere-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/ontos-ai-knowhere-learnings.md`  
> **Source**: github ([https://github.com/Ontos-AI/knowhere](https://github.com/Ontos-AI/knowhere))  
> **Source Version**: `8c9889aa`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-25T07:46:41.080Z  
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
> **Harvest Timestamp**: 2026-12-25T07:46:41.073Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `Ontos-AI/knowhere`
- **Description**: Knowhere extracts, parses, and outputs structured chunks ready for AI Agents and RAG.
- **Primary Language / Ecosystem**: Python
- **Discovered Manifests / Configurations**: pyproject.toml, README.md
- **Stars / Engagement**: 4364 stars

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

### Incident Patch 1: `7106d2b2` (2026-12-25)
**Commit Message**: Merge pull request #688 from Ontos-AI/fix/wangbinqi/lock-credit-expiry

Lock the balance row while credits change

**File**: `apps/api/tests/contract/test_billing_contract.py` (modified, +76/-0)
```diff
@@ -12,6 +12,7 @@
 import pytest
 from httpx import AsyncClient
 from pytest import MonkeyPatch
+from sqlalchemy import text
 
 from shared.core.billing import BillingCalculator
 from shared.core.config.billing import BillingConfig
@@ -202,6 +203,81 @@ async def test_should_initialize_missing_user_balance_once_for_concurrent_reques
     assert payment_count_row == {"count": 1}
 
 
+async def _wait_until_blocked(backend_pid: int) -> None:
+    for _ in range(300):
+        activity = await ContractDatabase.fetch_one(
+            "SELECT wait_event_type FROM pg_stat_activity WHERE pid = :pid",
+            {"pid": backend_pid},
+        )
+        if activity is not None and activity["wait_event_type"] == "Lock":
+            return
+        await asyncio.sleep(0.05)
+    raise AssertionError("The second credit change never waited for the first one")
+
+
+@pytest.mark.asyncio
+async def test_should_expire_an_old_grant_once_for_concurrent_credit_changes(
+    api_client_factory: Callable[[], AbstractAsyncContextManager[AsyncClient]],
+) -> None:
+    user_id = f"contract-credit-expiry-{uuid4().hex[:12]}"
+    expired_grant = 10_000_000
+    refund = 1_000_000
+
+    async with api_client_factory():
+        from shared.core.database import get_db_context
+        from shared.services.billing import CreditsService
+
+        # The grant has no recent payment record, so it is past its valid period.
+        await ContractDatabase.insert_user(user_id=user_id)
+        await ContractDatabase.insert_user_balance(
+            user_id=user_id, credits_balance=expired_grant
+        )
+        await ContractDatabase.insert_credits_transaction(
+            transaction_id=str(uuid4()),
+            user_id=user_id,
+            credits_amount=expired_grant,
+            transaction_type="purchase",
+            created_at=_utc_now() - timedelta(days=400),
+        )
+
+        credits = CreditsService()
+        async with get_db_context() as first, get_db_context() as second:
+            await credits.add_credits(
+                first, user_id, refund, "first", transaction_type="refund"
+            )
+            backend_pid = await second.scalar(text("SELECT pg_backend_pid()"))
+            assert isinstance(backend_pid, int)
+            second_change = asyncio.create_task(
+                credits.add_credits(
+                    second, user_id, refund, "second", transaction_type="refund"
+                )
+            )
+            try:
+                await _wait_until_blocked(backend_pid)
+            finally:
+                await first.commit()
+            await second_change
+            await second.commit()
+
+        ledger_row = await ContractDatabase.fetch_one(
+            """
+            SELECT
+                CAST(SUM(credits_amount) AS BIGINT) AS balance,
+                COUNT(*) FILTER (WHERE transaction_type = 'expiration') AS expirations
+            FROM credits_transactions
+            WHERE user_id = :user_id
+            """,
+            {"user_id": user_id},
+        )
+        balance_row = await ContractDatabase.fetch_one(
+            "SELECT credits_balance FROM user_balances WHERE user_id = :user_id",
+            {"user_id": user_id},
+        )
+
+    assert ledger_row == {"balance": 2 * refund, "expirations": 1}
+    assert balance_row == {"credits_balance": 2 * refund}
+
+
 @pytest.mark.asyncio
 async def test_should_not_register_billing_routes_when_billing_is_disabled(
     monkeypatch: MonkeyPatch,
```

**File**: `apps/worker/tests/contract/test_credit_concurrency_contract.py` (added, +138/-0)
```diff
@@ -0,0 +1,138 @@
+"""Concurrent credit changes for one user must behave as if they ran in turn."""
+
+from __future__ import annotations
+
+from concurrent.futures import Future, ThreadPoolExecutor
+from datetime import datetime, timedelta, timezone
+from time import monotonic, sleep
+from uuid import uuid4
+
+import pytest
+from sqlalchemy import text
+from sqlalchemy.engine import Engine
+
+from support.contract_database import insert_contract_user
+
+_EXPIRED_GRANT: int = 10_000_000
+_VALID_GRANT: int = 5_000_000
+_CHARGE: int = 1_000_000
+
+
+def _insert_balance(engine: Engine, *, user_id: str, expired: int, valid: int) -> None:
+    now = datetime.now(timezone.utc).replace(tzinfo=None)
+    with engine.begin() as connection:
+        insert_contract_user(connection, user_id=user_id)
+        connection.execute(
+            text(
+                "INSERT INTO user_balances (user_id, credits_balance, user_tier, created_at, updated_at) "
+                "VALUES (:user_id, :balance, 'free', :now, :now)"
+            ),
+            {"user_id": user_id, "balance": expired + valid, "now": now},
+        )
+        for amount, created_at in ((expired, now - timedelta(days=400)), (valid, now)):
+            if amount == 0:
+                continue
+            parameters = {
+                "id": str(uuid4()), "user_id": user_id, "amount": amount, "created_at": created_at,
+            }
+            connection.execute(
+                text(
+                    "INSERT INTO credits_transactions (id, user_id, credits_amount, transaction_type, created_at) "
+                    "VALUES (:id, :user_id, :amount, 'purchase', :created_at)"
+                ),
+                parameters,
+            )
+            connection.execute(
+                text(
+                    "INSERT INTO payment_records (id, user_id, payment_type, amount_cents, currency, status, "
+                    "credits_amount, created_at, updated_at) "
+                    "VALUES (:id, :user_id, 'credits_package', 0, 'USD', 'succeeded', :amount, :created_at, :created_at)"
+                ),
+                parameters,
+            )
+
+
+def _wait_until_blocked(engine: Engine, backend_pid: int, charge: Future[int]) -> None:
+    """Wait until the second charge waits for a lock held by the first one."""
+    deadline = monotonic() + 30
+    while monotonic() < deadline:
+        with engine.connect() as connection:
+            wait_type = connection.scalar(
+                text("SELECT wait_event_type FROM pg_stat_activity WHERE pid = :pid"), {"pid": backend_pid}
+            )
+        if wait_type == "Lock":
+            return
+        if charge.done():
+            charge.result()
+            raise AssertionError("The second charge did not wait for the first one")
+        sleep(0.05)
+    raise AssertionError("The second charge never waited for a lock")
+
+
+def _charge_twice_at_once(engine: Engine, user_id: str) -> Future[int]:
+    """Start a second charge while the first one is uncommitted, then commit the first."""
+    from shared.core.database_sync import get_sync_session_factory
+    from shared.services.billing.credits_sync_service import SyncCreditsService
+
+    sessions = get_sync_session_factory()
+    credits = SyncCreditsService()
+    with ThreadPoolExecutor(max_workers=1) as executor, sessions() as first, sessions() as second:
+        credits.deduct_credits(first, user_id, _CHARGE, "first charge")
+        backend_pid = second.scalar(text("SELECT pg_backend_pid()"))
+        assert isinstance(backend_pid, int)
+
+        def charge_second() -> int:
+            balance = credits.deduct_credits(second, user_id, _CHARGE, "second charge")
+            second.commit()
+            return balance
+
+        charge = executor.submit(charge_second)
+        try:
+            _wait_until_blocked(engine, backend_pid, charge)
+        finally:
+            first.commit()
+        charge.exception(timeout=30)
+    return charge
+
+
+def _read_balances(engine: Engine, user_id: str) -> tuple[int, int, int]:
+    """Return the stored balance, the ledger total and the number of expirations."""
+    with engine.connect() as connection:
+        row = connection.execute(
+            text(
+                "SELECT (SELECT credits_balance FROM user_balances WHERE user_id = :user_id), "
+                "CAST(SUM(credits_amount) AS BIGINT), COUNT(*) FILTER (WHERE transaction_type = 'expiration') "
+                "FROM credits_transactions WHERE user_id = :user_id"
+            ),
+            {"user_id": user_id},
+        ).one()
+    return row[0], row[1], row[2]
+
+
+def test_concurrent_charges_expire_an_old_grant_once(worker_contract_environment: None) -> None:
+    from shared.core.database_sync import get_sync_engine
+
+    engine = get_sync_engine()
+    user_id = f"credit-expiry-{uuid4().hex[:12]}"
+    _insert_balance(engine, user_id=user_id, expired=_EXPIRED_GRANT, valid=_VALID_GRANT)
+
+    charge = _charge_twi
```

**File**: `packages/shared-python/shared/repositories/credits_repository.py` (modified, +18/-0)
```diff
@@ -78,6 +78,24 @@ async def get_user_balance(
         )
         return result.scalar_one_or_none()
 
+    async def lock_balance(self, session: AsyncSession, user_id: str) -> None:
+        """
+        Lock the user's balance row until the caller's transaction ends.
+
+        Credit changes read the ledger and then write to it, so changes for one
+        user must run one at a time. Reads made after this call see every
+        change committed by the previous lock holder (READ COMMITTED).
+
+        Args:
+            session: Database session
+            user_id: User ID
+        """
+        await session.execute(
+            select(UserBalance.user_id)
+            .where(UserBalance.user_id == user_id)
+            .with_for_update()
+        )
+
     async def update_balance(
         self, session: AsyncSession, user_id: str, new_balance: int
     ) -> None:
```

**File**: `packages/shared-python/shared/repositories/credits_sync_repository.py` (modified, +13/-0)
```diff
@@ -48,6 +48,19 @@ def get_user_balance(
         )
         return result.scalar_one_or_none()
 
+    def lock_balance(self, session: Session, user_id: str) -> None:
+        """Lock the user's balance row until the caller's transaction ends.
+
+        Credit changes read the ledger and then write to it, so changes for one
+        user must run one at a time. Reads made after this call see every
+        change committed by the previous lock holder (READ COMMITTED).
+        """
+        session.execute(
+            select(UserBalance.user_id)
+            .where(UserBalance.user_id == user_id)
+            .with_for_update()
+        )
+
     def update_balance(
         self,
         session: Session,
```

**File**: `packages/shared-python/shared/services/billing/credits_service.py` (modified, +3/-0)
```diff
@@ -206,6 +206,7 @@ async def _check_and_expire_credits(
         """
         Check and expire old credits before balance operations.
         This is called during credit modifications, not on reads.
+        The caller must hold the balance lock.
 
         Logic:
         - Get current balance from materialized view
@@ -280,6 +281,7 @@ async def add_credits(
             New balance after addition
         """
         await self.ensure_user_initialized(session, user_id)
+        await self.repository.lock_balance(session, user_id)
 
         # Check and expire old credits before adding new ones
         await self._check_and_expire_credits(session, user_id)
@@ -327,6 +329,7 @@ async def deduct_credits(
             InsufficientCreditsException: If insufficient credits
         """
         await self.ensure_user_initialized(session, user_id)
+        await self.repository.lock_balance(session, user_id)
 
         # Check and expire old credits before deducting
         await self._check_and_expire_credits(session, user_id)
```

**File**: `packages/shared-python/shared/services/billing/credits_sync_service.py` (modified, +3/-1)
```diff
@@ -116,7 +116,7 @@ def _check_and_expire_credits(
         session: Session,
         user_id: str,
     ) -> int:
-        """Expire old credits before mutating the balance."""
+        """Expire old credits; the caller must hold the balance lock."""
         valid_days = getattr(settings, "CREDITS_VALID_DAYS", 365)
         current_balance = self.repository.get_balance(session, user_id)
         recent_credits = self.repository.get_recent_payment_credits(
@@ -161,6 +161,7 @@ def add_credits(
     ) -> int:
         """Add credits using the sync ledger flow."""
         self.ensure_user_initialized(session, user_id)
+        self.repository.lock_balance(session, user_id)
         self._check_and_expire_credits(session, user_id)
 
         new_balance = self._apply_transaction_and_update_balance(
@@ -189,6 +190,7 @@ def deduct_credits(
     ) -> int:
         """Deduct credits or raise ``InsufficientCreditsException``."""
         self.ensure_user_initialized(session, user_id)
+        self.repository.lock_balance(session, user_id)
         self._check_and_expire_credits(session, user_id)
 
         current_balance = self.get_balance(session, user_id)
```

---

### Incident Patch 2: `a035275f` (2026-12-24)
**Commit Message**: Merge pull request #689 from Ontos-AI/fix/wangbinqi/structure-build-timeout

Keep long title searches inside the task limit and retry failed structure builds

**File**: `apps/worker/app/services/document_agent/manifest.py` (modified, +5/-0)
```diff
@@ -6,6 +6,8 @@
 from datetime import datetime, timezone
 from typing import Any, Literal, Protocol
 
+from app.services.document_agent.title_search_session import TitleSearchSession
+
 
 PageKind = Literal["portrait", "landscape"]
 TocFailureKind = Literal["none", "confirm_failed", "rejected_all", "degraded"]
@@ -234,6 +236,7 @@ class ToolContext:
     trace: Any
     output_dir: str | None = None
     settings: dict[str, Any] = field(default_factory=dict)
+    title_search: TitleSearchSession = field(default_factory=TitleSearchSession)
 
 
 # Title-locate jobs run at once in one pool: pending TOC calibrations, or
@@ -246,6 +249,7 @@ def fork_tool_context(ctx: ToolContext) -> ToolContext:
 
     Shares ``page_full_text_cache`` and other blackboard fields by reference;
     isolates ``page_text_search_view`` so concurrent strip/grep cannot race.
+    ``title_search`` is shared: its budget and page images belong to the document.
     """
     return ToolContext(
         pdf_path=ctx.pdf_path,
@@ -254,4 +258,5 @@ def fork_tool_context(ctx: ToolContext) -> ToolContext:
         trace=ctx.trace,
         output_dir=ctx.output_dir,
         settings=ctx.settings,
+        title_search=ctx.title_search,
     )
```

**File**: `apps/worker/app/services/document_agent/structure/anchoring_primitives.py` (modified, +12/-1)
```diff
@@ -587,7 +587,9 @@ def _anchor_segments(
     """Anchor leaves segment by segment, handling every breakpoint.
 
     Each pass either anchors all remaining leaves under ``offset`` or drops at
-    least the first leaf after the breakpoint, so the loop always ends.
+    least the first leaf after the breakpoint, so the loop always ends. Once the
+    document's search time is spent, the leaves after the breakpoint stay
+    unlocated.
     """
     while leaves:
         if _verify_offset_tail(
@@ -628,6 +630,15 @@ def _anchor_segments(
         )
         leaves = remaining[1:]
         if recalibrated is None:
+            if ctx.title_search.is_out_of_time():
+                # No later entry gets a search either. Going on would check the
+                # tail and bisect again for every one of them, past the budget.
+                logger.warning(
+                    "[structure_anchoring] title search time spent: {} leaves left "
+                    "unlocated",
+                    len(remaining),
+                )
+                return
             # This entry stays unlocated; the next entry gets its own search.
             scan_floor = next_scan_floor
             continue
```

**File**: `apps/worker/app/services/document_agent/structure/null_page_react.py` (modified, +65/-24)
```diff
@@ -3,13 +3,14 @@
 ``locate_title_start`` is shared by the null-page probe (TOC nodes with
 ``printed_page=None``, parents before children; a parent whose start is
 forced by its first child is inferred instead) and calibration. Each search
-round in ``[left, right]`` asks the VLM about pages one by one, beside their
-neighbouring pages, and stops at the first confirmed one: first up to K text
-hits on body pages, then, when they are all rejected, the K page-image vector
-neighbours together with the next K pages of the search range. Code decides
+round in ``[left, right]`` asks the VLM about a batch of pages at once, each
+beside its neighbouring pages, and takes the first confirmed one: first up to K
+text hits on body pages, then, when they are all rejected, the K page-image
+vector neighbours together with the next K pages of the search range. Code decides
 from the VLM's yes/no answers; no page becomes the start without that visual
 confirmation. When a round finds nothing the planner may rewrite the query or
-strip running margins and search again.
+strip running margins and search again. All searches of a document share one
+time budget (``TitleSearchSession``); titles not found by then stay unlocated.
 """
 
 from __future__ import annotations
@@ -35,8 +36,10 @@
 )
 from app.services.document_agent.structure.section_page_verify import (
     check_title_start_page,
+    load_title_start_images,
     title_start_context_pages,
 )
+from app.services.document_agent.title_search_session import TIME_BUDGET_SPENT
 from app.services.document_parser.structure.body_boundary import (
     normalize_match_text,
 )
@@ -408,8 +411,9 @@ def locate_title_start(
     """Find the page in ``[left, right]`` where the section ``title`` starts.
 
     Every round (the full title, then each planner turn) asks the VLM about
-    pages one at a time, each shown with the page before it and the pages after
-    it (``title_start_context_pages``), and stops at the first confirmed page:
+    pages, each shown with the page before it and the pages after it
+    (``title_start_context_pages``), in two batches. The pages of a batch are
+    asked at once and the first confirmed one in check order is the start:
 
     1. up to K text hits for the round's query, on body pages;
     2. when none is confirmed, the K page-image vector neighbours of the query
@@ -425,7 +429,8 @@ def locate_title_start(
     the same order picks the next K range pages. A rejected page is never asked
     again for this title. When a round finds nothing the planner may rewrite the
     query (``TITLE_LOCATE_QUERY_REWRITE``) or strip running margins, within the
-    planner turn budget.
+    planner turn budget. Once the document's search time is spent no further
+    batch is asked and the result is ``TIME_BUDGET_SPENT``.
 
     Returns ``(match, attempts, visual_calls, result)``.
     """
@@ -459,23 +464,36 @@ def _in_check_order(pages: Iterable[int]) -> list[int]:
     def _check_pages(
         pages: list[int], checks: list[dict[str, Any]]
     ) -> int | None:
-        """Ask about ``pages`` in order; return the first confirmed page."""
+        """Ask about ``pages`` at once; return the first confirmed one in order."""
         nonlocal visual_calls
 
-        for page in pages:
-            visual_calls += 1
-            check = confirm_title_start_page(
+        if not pages or ctx.title_search.is_out_of_time():
+            return None
+        context_pages = {
+            page: title_start_context_pages(page=page, right=right) for page in pages
+        }
+        # One render process for the whole batch instead of one per page.
+        load_title_start_images(
+            ctx,
+            sorted({*pages, *(page for shown in context_pages.values() for page in shown)}),
+        )
+        visual_calls += len(pages)
+        results = ctx.title_search.run_page_checks(
+            lambda page: confirm_title_start_page(
                 ctx=ctx,
                 title=title,
                 page=page,
-                context_pages=title_start_context_pages(page=page, right=right),
-            )
-            checks.append(check.to_dict())
+                context_pages=context_pages[page],
+            ),
+            pages,
+        )
+        checks.extend(check.to_dict() for check in results)
+        for check in results:
             if check.inspect_error:
                 continue
             if check.confirmed:
-                return page
-            rejected_pages.add(page)
+                return check.page
+            rejected_pages.add(check.page)
         return None
 
     def _apply_grep_result(
@@ -539,7 +557,7 @@ def _apply_grep_result(
         attempt["text_checked_pages"] = text_pages
         selected_page = _check_pages(text_pages, checks)
 
-        if selected_page is None:
+        if selected_page is None and not ctx.title_search.is_out_of_time():
             visual_pages = _visual_candidate_pages(
          
```

**File**: `apps/worker/app/services/document_agent/structure/section_page_verify.py` (modified, +17/-2)
```diff
@@ -34,6 +34,22 @@ def title_start_context_pages(*, page: int, right: int) -> list[int]:
     return [*before, *after]
 
 
+def load_title_start_images(ctx: ToolContext, pages: list[int]) -> list[dict[str, Any]]:
+    """Page images for the start checks; a document renders each page once."""
+    from app.services.document_agent.visual import render_pages
+
+    return ctx.title_search.load_page_images(
+        pages,
+        lambda missing: render_pages(
+            ctx,
+            missing,
+            folder_name="calibration_verify",
+            prefix="verify",
+            timeout=120,
+        ),
+    )
+
+
 def check_title_start_page(
     *,
     ctx: ToolContext,
@@ -64,8 +80,7 @@ def check_title_start_page(
                 calibration_skill_rules(ctx),
             ),
             "answer_keys": answer_keys,
-            "folder_name": "calibration_verify",
-            "prefix": "verify",
+            "rendered_pages": load_title_start_images(ctx, shown),
             "usage_task": "calibration.verify_section_page",
         },
     )
```

**File**: `apps/worker/app/services/document_agent/structure/toc_on_request.py` (modified, +22/-4)
```diff
@@ -61,6 +61,7 @@
     nest_pending_tocs,
 )
 from app.services.document_agent.structure.toc_page_order import out_of_page_order
+from app.services.document_agent.title_search_session import TIME_BUDGET_SPENT
 
 _LOG_PREFIX = "[profile.toc_on_request]"
 
@@ -280,6 +281,10 @@ def locate_toc_nodes(
     over it. After a pass over every node
     (``paths`` None) the ones still without a page are given up
     (``SkeletonAnchor.every_title_searched``).
+
+    When the search time runs out (``TitleSearchSession``), the pages found so
+    far are kept and the titles whose own search did not finish stay as they
+    were: they count no search, and a pass over every node gives none up.
     """
     anchor_raw, nodes_raw = ctx.blackboard.skeleton_anchor, ctx.blackboard.skeleton_nodes
     if not isinstance(anchor_raw, dict) or not isinstance(nodes_raw, list):
@@ -330,11 +335,17 @@ def locate_toc_nodes(
     found: dict[TitlePath, tuple[TitleMatch, int, int]] = {}
     null_page_report: list[dict[str, Any]] = []
     unfound_probes: set[TitlePath] = set()
-    for job in jobs:
+    finished_searches: set[TitlePath] = set()
+    for index, job in zip(wanted_of, jobs, strict=True):
         part_found, part_report, part_unfound_probes = job.get()
         found.update(part_found)
         null_page_report.extend(part_report)
         unfound_probes |= part_unfound_probes
+        finished_searches |= {
+            parts[index].tree_path(tuple(entry["path_titles"]))
+            for entry in part_report
+            if entry["result"] != TIME_BUDGET_SPENT
+        }
 
     # Page of the nearest located title after each one; located pages only rise.
     following: dict[TitlePath, int] = {}
@@ -358,7 +369,12 @@ def locate_toc_nodes(
     gained = {
         path: found[path][0] for index, path in enumerate(fitting) if index not in misplaced
     }
-    searched = {*wanted, *unfound_probes}
+    was_cut_short = ctx.title_search.was_cut_short
+    searched = (
+        finished_searches.intersection(wanted)
+        if was_cut_short
+        else {*wanted, *unfound_probes}
+    )
     failed_searches = {
         **anchor.failed_searches,
         **{
@@ -372,19 +388,21 @@ def locate_toc_nodes(
             anchor,
             match_overrides={**known, **gained},
             null_page_report=[*anchor.null_page_report, *null_page_report],
-            every_title_searched=anchor.every_title_searched or paths is None,
+            every_title_searched=anchor.every_title_searched
+            or (paths is None and not was_cut_short),
             failed_searches={
                 path: count for path, count in failed_searches.items() if path not in gained
             },
         )
     )
     logger.info(
-        "{} located on request: wanted={} gained={} searched_out={} tocs={}",
+        "{} located on request: wanted={} gained={} searched_out={} tocs={} cut_short={}",
         _LOG_PREFIX,
         len(wanted),
         len(gained),
         sum(count >= TITLE_SEARCH_ATTEMPTS for count in failed_searches.values()),
         len(wanted_of),
+        was_cut_short,
     )
     return set(gained)
 
```

**File**: `apps/worker/app/services/document_agent/title_search_session.py` (added, +116/-0)
```diff
@@ -0,0 +1,116 @@
+"""State every title search of one document shares.
+
+The searches of a document run in many greenlets, each with its own forked
+``ToolContext``. They share one time budget, one set of rendered pages and one
+limit on concurrent page checks.
+"""
+
+from __future__ import annotations
+
+import time
+from collections.abc import Callable
+from typing import TYPE_CHECKING, Any, TypeVar
+
+if TYPE_CHECKING:
+    from gevent import Greenlet
+    from gevent.event import Event
+    from gevent.pool import Pool
+
+# Longest time one task spends searching for title starts. A task is killed at
+# ``TASK_TIME_LIMIT_SECONDS`` (one hour) and loses all of its work, so searching
+# must end early enough to store the pages found. Titles not found by then stay
+# unlocated and can be searched in a later task.
+TITLE_SEARCH_BUDGET_SECONDS = 30 * 60
+
+# Page checks (one VLM request each) running at once for one document.
+TITLE_CHECK_CONCURRENCY = 10
+
+# Result of a title search that ended because the budget was spent.
+TIME_BUDGET_SPENT = "time_budget_spent"
+
+PageRenderer = Callable[[list[int]], list[dict[str, Any]]]
+CheckResult = TypeVar("CheckResult")
+
+
+class TitleSearchSession:
+    def __init__(self, *, budget_seconds: float = TITLE_SEARCH_BUDGET_SECONDS) -> None:
+        self._budget_seconds = budget_seconds
+        self._deadline: float | None = None
+        self._was_cut_short = False
+        self._png_paths: dict[int, str] = {}
+        self._rendering: dict[int, Event] = {}
+        self._check_pool: Pool | None = None
+
+    def is_out_of_time(self) -> bool:
+        """Whether the search budget is spent; ask only before starting more search work.
+
+        The first call starts the clock. A True answer refuses that work, so it
+        is recorded for ``was_cut_short``.
+        """
+        now = time.monotonic()
+        if self._deadline is None:
+            self._deadline = now + self._budget_seconds
+        if now >= self._deadline:
+            self._was_cut_short = True
+        return self._was_cut_short
+
+    @property
+    def was_cut_short(self) -> bool:
+        """Whether a search was refused, or ended early, because the budget was spent."""
+        return self._was_cut_short
+
+    def load_page_images(
+        self, pages: list[int], render: PageRenderer
+    ) -> list[dict[str, Any]]:
+        """Return ``{"page", "png_path"}`` for ``pages``, rendering each page once.
+
+        A page another greenlet is rendering is waited for, not rendered again.
+        Pages ``render`` returns no image for are left out.
+        """
+        from gevent.event import Event
+
+        unavailable: set[int] = set()
+        while missing := [
+            page
+            for page in pages
+            if page not in self._png_paths and page not in unavailable
+        ]:
+            claimed = [page for page in missing if page not in self._rendering]
+            if not claimed:
+                self._rendering[missing[0]].wait()
+                continue
+            finished = Event()
+            self._rendering.update(dict.fromkeys(claimed, finished))
+            try:
+                for item in render(claimed):
+                    self._png_paths[int(item["page"])] = str(item["png_path"])
+            finally:
+                for page in claimed:
+                    del self._rendering[page]
+                finished.set()
+            unavailable.update(claimed)
+        return [
+            {"page": page, "png_path": self._png_paths[page]}
+            for page in pages
+            if page in self._png_paths
+        ]
+
+    def run_page_checks(
+        self, check: Callable[[int], CheckResult], pages: list[int]
+    ) -> list[CheckResult]:
+        """Run ``check`` on every page at once and return the results in order."""
+        if len(pages) == 1:
+            return [check(pages[0])]
+
+        import gevent
+        from gevent.pool import Pool as GeventPool
+
+        if self._check_pool is None:
+            self._check_pool = GeventPool(size=TITLE_CHECK_CONCURRENCY)
+        jobs: list[Greenlet] = []
+        try:
+            for page in pages:
+                jobs.append(self._check_pool.spawn(check, page))
+            return [job.get() for job in jobs]
+        finally:
+            gevent.killall(jobs)
```

**File**: `apps/worker/app/services/page_memory/scope_enrichment_service.py` (modified, +25/-7)
```diff
@@ -13,6 +13,7 @@
 from typing import Any, Callable, cast
 
 import pandas as pd
+from gevent import Timeout as GeventTimeout
 from loguru import logger
 from sqlalchemy import select
 from sqlalchemy.orm import Session, noload
@@ -84,6 +85,7 @@
     SectionSkeleton,
     collapse_single_child_chains,
 )
+from shared.core.config import settings
 from shared.core.database_sync import get_sync_db_context
 from shared.models.database.document import (
     Document,
@@ -116,6 +118,7 @@
 from shared.services.chunks.dataframe_chunk_converter import dataframe_to_chunks
 from shared.services.jobs.lifecycle.scope_enrichments import (
     WHOLE_FILE_FINAL_PARSE_TRACKS,
+    enqueue_page_memory_structure_after_commit,
     held_page_scopes,
     mark_scope_enrichment_failed,
     write_page_scopes,
@@ -174,7 +177,9 @@ def execute_structure_enrichment(
 
     The page rows stay as they are. No title is searched for: the tree's
     pages are located on request (``execute_directory_locate``), and a
-    chapter is refined when it is read.
+    chapter is refined when it is read. A build that fails or reaches the task
+    time limit is queued again until the stage has used its attempts; no
+    periodic task does that.
     """
     claim_status, target = _load_and_validate_structure_target(
         job_result_id=job_result_id,
@@ -214,18 +219,35 @@ def execute_structure_enrichment(
             "scope_count": len(build.scopes),
             "unlocated_titles": build.unlocated_titles,
         }
-    except Exception:
+    except (Exception, GeventTimeout) as error:
+        # Celery's gevent pool raises the hard time limit as ``gevent.Timeout``,
+        # a BaseException, and acknowledges the task, so the broker does not
+        # deliver it again.
         _release_structure_claim(
             job_id=target.job_id,
             job_result_id=job_result_id,
             claim_generation=target.claim_generation,
         )
-        finish_progressive_stage(
+        is_failure_recorded = finish_progressive_stage(
             job_result_id=job_result_id,
             stage_name="structure",
             claim_generation=str(target.claim_generation),
             error="Structure enhancement failed",
         )
+        if is_failure_recorded:
+            # The next claim stops the retries once the attempts are used up.
+            is_queued = enqueue_page_memory_structure_after_commit(
+                job_result_id,
+                countdown_seconds=settings.DOCUMENT_INGESTION_TASK_RETRY_COUNTDOWN,
+            )
+            logger.warning(
+                "Structure build failed: job_id={} job_result_id={} error={} "
+                "retry_queued={}",
+                target.job_id,
+                job_result_id,
+                type(error).__name__,
+                is_queued,
+            )
         raise
     finally:
         flush_scope_token_usage(target.job_id)
@@ -1947,10 +1969,6 @@ def execute_progressive_recovery(
         return {"status": "recovered", "job_result_id": job_result_id}
     structure_complete: bool = stages.get("structure", {}).get("status") == "complete"
     if not structure_complete:
-        from shared.services.jobs.lifecycle.scope_enrichments import (
-            enqueue_page_memory_structure_after_commit,
-        )
-
         enqueue_page_memory_structure_after_commit(job_result_id)
     workspace: str = tempfile.mkdtemp(prefix="pm_recovery_")
     storage = result_storage_factory()
```

**File**: `apps/worker/tests/contract/test_page_memory_scope_enrichment_task_contract.py` (modified, +135/-0)
```diff
@@ -2,6 +2,7 @@
 
 from __future__ import annotations
 
+import os
 from pathlib import Path
 from typing import Any
 
@@ -2447,6 +2448,140 @@ def test_structure_publication_rejects_an_exhausted_stage_generation(
         engine.dispose()
 
 
+@pytest.mark.parametrize("failure", ["time_limit", "error"])
+def test_failed_structure_build_is_queued_again_until_its_attempts_are_used(
+    worker_contract_environment: None,
+    monkeypatch: pytest.MonkeyPatch,
+    failure: str,
+) -> None:
+    import gevent
+    from celery.concurrency.gevent import apply_timeout
+
+    from app.services.page_memory import scope_enrichment_service as service
+    from shared.core import celery_app as celery_app_mod
+    from shared.models.schemas.progressive_ingestion import StoredSnapshot
+    from shared.services.jobs.lifecycle.scope_enrichments import (
+        BUILD_STRUCTURE_TASK_NAME,
+    )
+    from shared.services.jobs.progressive_ingestion import (
+        initialize_baseline_state,
+        read_progressive_state,
+        write_progressive_state,
+    )
+
+    del worker_contract_environment
+    sent: list[tuple[str, list[object], object]] = []
+
+    class _FakeCelery:
+        def send_task(self, name: str, args: list[object], **options: object) -> None:
+            sent.append((name, args, options.get("countdown")))
+
+    class _TaskTimeLimit(gevent.Timeout):
+        """Celery's timer for the running task, fired by the build below."""
+
+        def __init__(self, seconds: float) -> None:
+            super().__init__(seconds)
+            time_limits.append(self)
+
+    def fail_build(**_kwargs: object) -> None:
+        if failure == "error":
+            raise RuntimeError("model unavailable")
+        raise time_limits[-1]
+
+    monkeypatch.setattr(celery_app_mod, "get_celery_app", _FakeCelery)
+    monkeypatch.setattr(service, "_download_phase_b_inputs", fail_build)
+    engine = create_engine(
+        make_url(get_contract_database_url()).set(drivername="postgresql+psycopg2")
+    )
+    revision = ""
+    time_limits: list[gevent.Timeout] = []
+    timeouts: list[float] = []
+    outcomes: list[object] = []
+
+    def run_task() -> None:
+        """Run the build the way Celery's gevent pool runs a task."""
+
+        def execute(target: Any, args: Any, kwargs: Any, *_rest: Any, **_options: Any) -> None:
+            try:
+                outcomes.append(target(*args, **kwargs))
+            except RuntimeError as error:
+                outcomes.append(str(error))
+
+        apply_timeout(
+            service.execute_structure_enrichment,
+            kwargs={
+                "job_result_id": revision,
+                "result_storage_factory": lambda: _InMemoryResultStorage({}),
+            },
+            getpid=os.getpid,
+            timeout=3600.0,
+            timeout_callback=lambda _soft, timeout: timeouts.append(timeout),
+            Timeout=_TaskTimeLimit,
+            apply_target=execute,
+        )
+
+    try:
+        with Session(engine) as db:
+            doc_id, job_id, revision = _seed_published_coarse_doc(
+                db,
+                suffix=f"structure-{failure}",
+                scope_states=[("p1-2", 1, 2, "coarse")],
+            )
+            state = initialize_baseline_state(
+                snapshot=StoredSnapshot(
+                    snapshot_id="baseline",
+                    stage="baseline",
+                    job_id=job_id,
+                    job_result_id=revision,
+                    document_id=doc_id,
+                    checksum="a" * 64,
+                    archive_key="baseline.zip",
+                ),
+                missing_pages=[],
+            )
+            result = db.get(JobResult, revision)
+            assert result is not None
+            result.document_metadata = write_progressive_state(
+                {"enrichment_status": "text"}, state
+            )
+            job = db.get(Job, job_id)
+            assert job is not None
+            job.job_metadata = {
+                **(job.job_metadata or {}),
+                "enrichment_status": "text",
+            }
+            db.commit()
+
+        for attempt in (1, 2, 3):
+            run_task()
+            with Session(engine) as db:
+                result = db.get(JobResult, revision)
+                assert result is not None
+                metadata = dict(result.document_metadata or {})
+                state = read_progressive_state(metadata)
+            assert state is not None
+            assert "structure_claimed_at" not in metadata
+            assert state.stages["structure"]["status"] == "failed"
+            assert state.stages["structure"]["attempts"] == attempt
+            assert state.enhancement.status == ("failed" if attempt == 3 else "running")
+            assert state.enhancement.can_retry is (attempt == 3)
+            assert sent == [(BUILD_STRUCTURE_TASK_NAME, [revision], 120)] * attempt
+
+        if failure == "time_limit":
+     
```

---

### Incident Patch 3: `a6ca8207` (2026-12-24)
**Commit Message**: perf: rank page vectors by an in-row prefix

Page-image searches read every full page vector in scope and parsed every
page chunk's metadata, so a cold search over 41,194 pages took 37.5 seconds
on production and hit the 30 second limit.

Store the first 768 dimensions of each vector in the row, rank by them, and
read full vectors only for the best candidates. Check chunk visibility only
for the documents of the nearest pages unless a section filter needs it.
A trigger derives the prefix, so writers do not change. Drop the unused
approximate index on the full vectors.

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>
(cherry picked from commit 90418bdfcd6283f975a04840989716ef471ffac8)

**File**: `apps/api/alembic/versions/c4d8e2f6a1b3_add_page_embedding_prefix.py` (added, +129/-0)
```diff
@@ -0,0 +1,129 @@
+"""Rank page vectors by a short prefix stored in the table row.
+
+A 3072-dimension vector takes about 6 KB and is stored out of line, so ranking
+a scope read one TOAST value per page. ``embedding_prefix`` keeps the first 768
+dimensions in the row itself. A trigger derives it from ``embedding``, so every
+writer, including the version that runs during a rolling release, stays correct
+without knowing about the column.
+
+The approximate index on the full vector is dropped: scope filters keep the
+planner from using it, and it made every vector write expensive.
+
+The migration can be interrupted and run again: only rows without a prefix are
+filled, and searches fall back to the full vector for them.
+"""
+
+from __future__ import annotations
+
+from collections.abc import Sequence
+
+import sqlalchemy as sa
+from alembic import op
+
+revision: str = "c4d8e2f6a1b3"
+down_revision: str | None = "fd9e1c3f6324"
+branch_labels: Sequence[str] | None = None
+depends_on: Sequence[str] | None = None
+
+_TABLES: tuple[str, ...] = (
+    "document_page_embeddings",
+    "demo_document_page_embeddings",
+)
+_FUNCTION: str = "set_page_embedding_prefix"
+_TRIGGER: str = "derive_page_embedding_prefix"
+_BACKFILL_BATCH_ROWS: int = 500
+
+
+def _uses_external_transaction() -> bool:
+    return bool(op.get_context().opts.get("knowhere_external_transaction", False))
+
+
+def _add_derived_column() -> None:
+    op.execute(
+        f"CREATE OR REPLACE FUNCTION {_FUNCTION}() RETURNS trigger LANGUAGE plpgsql AS $$ "
+        "BEGIN "
+        "NEW.embedding_prefix := CAST(subvector(NEW.embedding, 1, 768) AS halfvec(768)); "
+        "RETURN NEW; "
+        "END $$"
+    )
+    for table in _TABLES:
+        op.execute(
+            f"ALTER TABLE {table} ADD COLUMN IF NOT EXISTS embedding_prefix halfvec(768)"
+        )
+        # PLAIN keeps the prefix in the row. The default would allow it to move
+        # out of line, which is the read cost this column removes.
+        op.execute(
+            f"ALTER TABLE {table} ALTER COLUMN embedding_prefix SET STORAGE PLAIN"
+        )
+        op.execute(f"DROP TRIGGER IF EXISTS {_TRIGGER} ON {table}")
+        op.execute(
+            f"CREATE TRIGGER {_TRIGGER} BEFORE INSERT OR UPDATE OF embedding ON {table} "
+            f"FOR EACH ROW EXECUTE FUNCTION {_FUNCTION}()"
+        )
+
+
+def _drop_vector_indexes(*, concurrently: bool) -> None:
+    concurrent_clause: str = "CONCURRENTLY " if concurrently else ""
+    for table in _TABLES:
+        op.execute(f"DROP INDEX {concurrent_clause}IF EXISTS idx_{table}_hnsw_cosine")
+
+
+def _set_demo_maintainer(value: str, *, is_local: bool) -> None:
+    # Shared demo tables force row-level security to maintainer writes.
+    op.get_bind().execute(
+        sa.text("SELECT set_config('knowhere.demo_maintainer', :value, :is_local)"),
+        {"value": value, "is_local": is_local},
+    )
+
+
+def _backfill_prefixes(table: str) -> None:
+    connection = op.get_bind()
+    # Written in scope order so that the rows one search reads sit together.
+    row_ids: list[str] = list(
+        connection.execute(
+            sa.text(
+                f"SELECT id FROM {table} WHERE embedding_prefix IS NULL "
+                "ORDER BY user_id, namespace, document_id, job_result_id, page_num"
+            )
+        ).scalars()
+    )
+    for start in range(0, len(row_ids), _BACKFILL_BATCH_ROWS):
+        connection.execute(
+            sa.text(
+                f"UPDATE {table} "
+                "SET embedding_prefix = CAST(subvector(embedding, 1, 768) AS halfvec(768)) "
+                "WHERE id = ANY(:row_ids) AND embedding_prefix IS NULL"
+            ),
+            {"row_ids": row_ids[start : start + _BACKFILL_BATCH_ROWS]},
+        )
+
+
+def _backfill_all_prefixes(*, is_local: bool) -> None:
+    _set_demo_maintainer("migration", is_local=is_local)
+    for table in _TABLES:
+        _backfill_prefixes(table)
+    _set_demo_maintainer("", is_local=is_local)
+
+
+def upgrade() -> None:
+    _add_derived_column()
+    if _uses_external_transaction():
+        _drop_vector_indexes(concurrently=False)
+        _backfill_all_prefixes(is_local=True)
+        return
+    # Each statement commits by itself, so the backfill never holds locks on
+    # more than one batch.
+    with op.get_context().autocommit_block():
+        _drop_vector_indexes(concurrently=True)
+        _backfill_all_prefixes(is_local=False)
+
+
+def downgrade() -> None:
+    for table in _TABLES:
+        op.execute(f"DROP TRIGGER IF EXISTS {_TRIGGER} ON {table}")
+        op.execute(f"ALTER TABLE {table} DROP COLUMN IF EXISTS embedding_prefix")
+        op.execute(
+            f"CREATE INDEX IF NOT EXISTS idx_{table}_hnsw_cosine "
+            f"ON {table} USING hnsw (embedding halfvec_cosine_ops)"
+        )
+    op.execute(f"DROP FUNCTION IF EXISTS {_FUNCTION}()")
```

**File**: `apps/api/tests/contract/test_visual_page_ranking_contract.py` (added, +264/-0)
```diff
@@ -0,0 +1,264 @@
+"""Nearest-page search ranks by the in-row prefix and answers by the full vector."""
+
+from __future__ import annotations
+
+import asyncio
+import math
+from collections.abc import Iterator, Mapping, Sequence
+
+import pytest
+from sqlalchemy import create_engine, text
+from sqlalchemy.engine import Engine, make_url
+from sqlalchemy.orm import Session
+
+from shared.testing.contract_runtime import (
+    PostgreSQLProcess,
+    configure_contract_environment,
+    get_contract_database_url,
+    prepare_contract_storage,
+)
+from tests.support.publication_benchmark_support import ensure_benchmark_import_path
+
+ensure_benchmark_import_path()
+
+from scripts.publication_benchmark.publication_execution import (  # noqa: E402
+    PublicationScope,
+    seed_publication_fixture,
+)
+
+_DIMENSIONS: int = 3072
+_PREFIX_DIMENSIONS: int = 768
+_DOCUMENT_ID: str = "doc_page_ranking"
+_SCOPE: PublicationScope = PublicationScope(
+    user_ref="page-ranking-user",
+    namespace_ref="page-ranking",
+    source_file_name="scan.pdf",
+    job_ref="page-ranking-job",
+    revision_ref="page-ranking-result",
+)
+_QUERY_VECTOR: list[float] = [1.0] + [0.0] * (_DIMENSIONS - 1)
+
+
+def _vector(values: Mapping[int, float]) -> list[float]:
+    vector: list[float] = [0.0] * _DIMENSIONS
+    for index, value in values.items():
+        vector[index] = value
+    return vector
+
+
+def _vector_with_similarity(similarity: float) -> list[float]:
+    """A unit vector whose prefix and full vector agree on the similarity."""
+    return _vector({0: similarity, 1: math.sqrt(1.0 - similarity**2)})
+
+
+@pytest.fixture(params=["postgresql", "opensearch"])
+def engine(
+    request: pytest.FixtureRequest,
+    monkeypatch: pytest.MonkeyPatch,
+    postgresql_proc: PostgreSQLProcess,
+) -> Iterator[Engine]:
+    configure_contract_environment(monkeypatch, postgresql_proc)
+    asyncio.run(prepare_contract_storage())
+    from shared.core.config import settings
+
+    monkeypatch.setattr(settings, "KNOWHERE_LEXICAL_BACKEND", request.param)
+    monkeypatch.setattr(settings, "VISUAL_RETRIEVAL_ENABLED", True)
+    database_url = make_url(get_contract_database_url()).set(
+        drivername="postgresql+psycopg2"
+    )
+    engine: Engine = create_engine(database_url)
+    try:
+        yield engine
+    finally:
+        engine.dispose()
+
+
+def _seed_document(
+    engine: Engine,
+    *,
+    vectors_by_page: Mapping[int, list[float]],
+    hidden_pages: Sequence[int] = (),
+    second_section_pages: Sequence[int] = (),
+) -> None:
+    from shared.models.database.document import (
+        Document,
+        DocumentChunk,
+        DocumentPageEmbedding,
+        DocumentSection,
+    )
+
+    identity: dict[str, str] = {
+        "user_id": _SCOPE.user_ref,
+        "namespace": _SCOPE.namespace_ref,
+        "document_id": _DOCUMENT_ID,
+        "job_result_id": _SCOPE.revision_ref,
+    }
+    with Session(engine) as session:
+        seed_publication_fixture(session, scope=_SCOPE)
+        session.add(
+            Document(
+                document_id=_DOCUMENT_ID,
+                user_id=_SCOPE.user_ref,
+                namespace=_SCOPE.namespace_ref,
+                status="active",
+                source_file_name=_SCOPE.source_file_name,
+                current_job_result_id=_SCOPE.revision_ref,
+            )
+        )
+        session.flush()
+        for name in ("First", "Second"):
+            session.add(
+                DocumentSection(
+                    section_id=f"section-{name}",
+                    section_path=f"{_SCOPE.source_file_name} / {name}",
+                    section_title=name,
+                    **identity,
+                )
+            )
+        session.flush()
+        for page, vector in vectors_by_page.items():
+            session.add(
+                DocumentPageEmbedding(
+                    id=f"vector-{page}",
+                    chunk_id=f"page-{page}",
+                    page_num=page,
+                    embedding=vector,
+                    **identity,
+                )
+            )
+            if page in hidden_pages:
+                continue
+            section: str = "Second" if page in second_section_pages else "First"
+            session.add(
+                DocumentChunk(
+                    id=f"row-{page}",
+                    chunk_id=f"page-{page}",
+                    section_id=f"section-{section}",
+                    chunk_type="page",
+                    content="",
+                    chunk_metadata={"page_nums": [page]},
+                    sort_order=page,
+                    **identity,
+                )
+            )
+        session.commit()
+
+
+def _search_pages(
+    *, top_k: int, section_targets: list[tuple[str, str | None]] | None = None
+) -> list[int]:
+    from shared.core.database import get_db_context
+    from shared.services.retrieval.search.visual_discovery import (
+        VisualQueryEmbedd
```

**File**: `apps/api/tests/migrations/test_page_embedding_prefix_backfill_contract.py` (added, +108/-0)
```diff
@@ -0,0 +1,108 @@
+"""Real PostgreSQL contract for filling page-vector prefixes."""
+
+from __future__ import annotations
+
+from pathlib import Path
+
+from alembic import command
+from alembic.config import Config
+from sqlalchemy import inspect, text
+from sqlalchemy.engine import Connection, Engine
+
+_ROOT: Path = Path(__file__).resolve().parents[4]
+_PARENT_REVISION: str = "fd9e1c3f6324"
+_REVISION: str = "c4d8e2f6a1b3"
+_TABLE: str = "document_page_embeddings"
+_VECTOR_INDEX: str = "idx_document_page_embeddings_hnsw_cosine"
+
+
+def _build_config() -> Config:
+    config: Config = Config(str(_ROOT / "apps/api/alembic.ini"))
+    config.set_main_option("script_location", str(_ROOT / "apps/api/alembic"))
+    return config
+
+
+def _seed_page_vectors(connection: Connection, *, pages: int) -> None:
+    connection.execute(
+        text("INSERT INTO \"user\" (id, name, email) VALUES ('owner', 'o', 'o@test.invalid')")
+    )
+    connection.execute(
+        text(
+            "INSERT INTO jobs (job_id, user_id, job_type, status, source_type, "
+            "webhook_enabled, job_metadata, version, created_at, updated_at, "
+            "credits_charged, billing_status) VALUES ('job', 'owner', "
+            "'document_ingestion', 'done', 'file', false, '{}', 0, now(), now(), 0, 'skipped')"
+        )
+    )
+    connection.execute(
+        text(
+            "INSERT INTO job_results (id, job_id, delivery_mode, document_metadata, "
+            "created_at, updated_at) VALUES ('result', 'job', 'inline', '{}', now(), now())"
+        )
+    )
+    connection.execute(
+        text(
+            "INSERT INTO documents (document_id, user_id, namespace, status, "
+            "current_job_result_id, parse_track, created_at, updated_at) "
+            "VALUES ('doc', 'owner', 'scans', 'active', 'result', 'page_memory', now(), now())"
+        )
+    )
+    connection.execute(
+        text(
+            f"INSERT INTO {_TABLE} (id, user_id, namespace, document_id, job_result_id, "
+            "chunk_id, page_num, modality, model, dims, embedding, created_at) "
+            "SELECT 'vector-' || page, 'owner', 'scans', 'doc', 'result', 'chunk', page, "
+            "'visual', 'test', 3072, "
+            "CAST((SELECT array_agg(sin(page * position)) "
+            "FROM generate_series(1, 3072) AS position) AS halfvec(3072)), now() "
+            "FROM generate_series(1, :pages) AS page"
+        ),
+        {"pages": pages},
+    )
+
+
+def _count_wrong_prefixes(engine: Engine) -> int:
+    with engine.connect() as connection:
+        return int(
+            connection.scalar(
+                text(
+                    f"SELECT count(*) FROM {_TABLE} WHERE embedding_prefix "
+                    "IS DISTINCT FROM CAST(subvector(embedding, 1, 768) AS halfvec(768))"
+                )
+            )
+            or 0
+        )
+
+
+def _index_names(engine: Engine) -> set[str | None]:
+    return {index["name"] for index in inspect(engine).get_indexes(_TABLE)}
+
+
+def test_should_fill_prefixes_and_resume_after_an_interruption(
+    alembic_engine: Engine,
+) -> None:
+    config: Config = _build_config()
+    command.upgrade(config, _PARENT_REVISION)
+    with alembic_engine.begin() as connection:
+        # More than one backfill batch.
+        _seed_page_vectors(connection, pages=520)
+    assert _VECTOR_INDEX in _index_names(alembic_engine)
+
+    command.upgrade(config, _REVISION)
+    assert _count_wrong_prefixes(alembic_engine) == 0
+    assert _VECTOR_INDEX not in _index_names(alembic_engine)
+
+    with alembic_engine.begin() as connection:
+        connection.execute(
+            text(f"UPDATE {_TABLE} SET embedding_prefix = NULL WHERE page_num > 500")
+        )
+    command.stamp(config, _PARENT_REVISION)
+    command.upgrade(config, _REVISION)
+    assert _count_wrong_prefixes(alembic_engine) == 0
+
+    command.downgrade(config, _PARENT_REVISION)
+    columns: set[str] = {
+        column["name"] for column in inspect(alembic_engine).get_columns(_TABLE)
+    }
+    assert "embedding_prefix" not in columns
+    assert _VECTOR_INDEX in _index_names(alembic_engine)
```

**File**: `docs/adr/0034-rank-page-vectors-by-an-in-row-prefix.md` (added, +72/-0)
```diff
@@ -0,0 +1,72 @@
+# Rank page vectors by an in-row prefix
+
+## Status
+
+Accepted on 2026-12-24.
+
+## Context
+
+The visual channel compared a query with every page vector in its scope. A
+3072-dimension half vector takes about 6 KB, so PostgreSQL stores it out of
+line and reads it separately for each page. On production, a search over 103
+documents and 41,194 page vectors took 37.5 seconds when the database cache was
+cold and 1.4 seconds when it was warm. The statement limit is 30 seconds, and a
+failed visual search fails the whole request.
+
+The same query also parsed the metadata of every page chunk in scope to learn
+which pages were visible. That took 5.4 seconds of the cold run.
+
+The approximate (HNSW) index did not help. PostgreSQL never chose it, because
+every search is limited to one owner, namespace and set of documents. Forced to
+use it with iterative scans, two trial searches took 18 and 33 seconds and
+returned none of the exact top five pages.
+
+## Decision
+
+- Each page vector row also stores the first 768 dimensions, in the row itself
+  (`embedding_prefix`, storage `PLAIN`). The embedding model is trained so that
+  leading dimensions work alone, and 768 is one of its
+  [recommended sizes](https://ai.google.dev/gemini-api/docs/embeddings).
+- A search ranks its scope by the prefix, then re-ranks the nearest
+  `max(200, 20 × top_k)` pages by their full vectors. This is the re-ranking
+  pattern in the [pgvector documentation](https://github.com/pgvector/pgvector#indexing-subvectors).
+- Without section filters, chunk visibility is checked only for the documents of
+  the nearest pages. If hidden pages leave too few results, the search runs again
+  over visible pages only. Section filters still read the page list first,
+  because only chunks know their section.
+- A database trigger derives the prefix from the full vector. Writers do not set
+  it, so no writer can leave the two out of step.
+- The approximate index on the full vector is removed.
+
+## Alternatives
+
+- **One bit per dimension.** Smaller, but on production vectors an exact top-5
+  page could rank as low as 20,539th, so re-ranking would have to read most of
+  the scope.
+- **The first 256 or 512 dimensions.** Smaller, but 100 candidates kept only
+  61–97% and 89–100% of the exact top five.
+- **Vector search in OpenSearch.** It adds a second store of page vectors to keep
+  consistent with publication, and self-hosted deployments may run without
+  OpenSearch.
+
+## Consequences
+
+- Less is read per search. On a synthetic database of production size (103,200
+  vectors, 41,200 in scope, 2 CPU cores), old and new code returned the same
+  pages for 12 queries. "Cold" means the database restarted with its files
+  evicted from the operating system cache.
+
+  | Top 10 pages | Before | After |
+  | --- | ---: | ---: |
+  | Cold search | 20.2–21.8 s | 2.0–2.9 s |
+  | Blocks read by a cold search | 58,000 | 15,100 |
+  | Warm search, median | 1.4 s | 0.35 s |
+
+- Results are no longer guaranteed exact. On copies of production vectors, over
+  five scopes of 1,720 to 39,843 pages and 30 queries each, 200 candidates kept
+  every exact top-5 page and at least 99.8% of the top 20. The queries were built
+  from stored page vectors, not from recorded user questions.
+- Work still grows with the number of pages in scope, at about a quarter of the
+  bytes per page.
+- Changing the embedding model needs a new check that its leading dimensions work
+  alone.
```

**File**: `packages/shared-python/shared/models/database/demo_corpus.py` (modified, +8/-6)
```diff
@@ -26,6 +26,7 @@
 from sqlalchemy.orm import Mapped, mapped_column
 
 from shared.core.database import Base
+from shared.models.database.document import PAGE_EMBEDDING_PREFIX_DIMENSIONS
 from shared.utils.utc_now import utc_now_naive
 
 
@@ -471,6 +472,13 @@ class DemoDocumentPageEmbedding(Base):
     )
     dims: Mapped[int] = mapped_column(Integer, nullable=False, default=3072)
     embedding: Mapped[Any] = mapped_column(HALFVEC(3072), nullable=False)
+    # Leading dimensions of ``embedding``, kept in the row so that ranking a
+    # scope does not read the full vectors. The database trigger
+    # ``derive_page_embedding_prefix`` sets it; writers must not. NULL only until
+    # the migration's backfill reaches the row.
+    embedding_prefix: Mapped[Any | None] = mapped_column(
+        HALFVEC(PAGE_EMBEDDING_PREFIX_DIMENSIONS), nullable=True, deferred=True
+    )
     created_at: Mapped[datetime] = mapped_column(
         DateTime, default=utc_now_naive, nullable=False
     )
@@ -500,12 +508,6 @@ class DemoDocumentPageEmbedding(Base):
             "job_result_id",
             "page_num",
         ),
-        Index(
-            "idx_demo_document_page_embeddings_hnsw_cosine",
-            "embedding",
-            postgresql_using="hnsw",
-            postgresql_ops={"embedding": "halfvec_cosine_ops"},
-        ),
     )
 
 
```

**File**: `packages/shared-python/shared/models/database/document.py` (modified, +11/-6)
```diff
@@ -28,6 +28,10 @@
 from shared.core.database import Base
 from shared.utils.utc_now import utc_now_naive
 
+# Length of the in-row prefix of a page vector. The embedding model is trained
+# so that leading dimensions work alone, and 768 is its smallest recommended size.
+PAGE_EMBEDDING_PREFIX_DIMENSIONS: int = 768
+
 
 class Document(Base):
     """Durable user document in a retrieval namespace."""
@@ -508,6 +512,13 @@ class DocumentPageEmbedding(Base):
     )
     dims: Mapped[int] = mapped_column(Integer, nullable=False, default=3072)
     embedding: Mapped[Any] = mapped_column(HALFVEC(3072), nullable=False)
+    # Leading dimensions of ``embedding``, kept in the row so that ranking a
+    # scope does not read the full vectors. The database trigger
+    # ``derive_page_embedding_prefix`` sets it; writers must not. NULL only until
+    # the migration's backfill reaches the row.
+    embedding_prefix: Mapped[Any | None] = mapped_column(
+        HALFVEC(PAGE_EMBEDDING_PREFIX_DIMENSIONS), nullable=True, deferred=True
+    )
     created_at: Mapped[datetime] = mapped_column(
         DateTime, default=utc_now_naive, nullable=False
     )
@@ -531,12 +542,6 @@ class DocumentPageEmbedding(Base):
             "job_result_id",
             "page_num",
         ),
-        Index(
-            "idx_document_page_embeddings_hnsw_cosine",
-            "embedding",
-            postgresql_using="hnsw",
-            postgresql_ops={"embedding": "halfvec_cosine_ops"},
-        ),
     )
 
 
```

**File**: `packages/shared-python/shared/services/retrieval/search/visual_discovery.py` (modified, +117/-119)
```diff
@@ -15,6 +15,7 @@
 from sqlalchemy.ext.asyncio import AsyncConnection, AsyncSession
 
 from shared.core.config import settings
+from shared.models.database.document import PAGE_EMBEDDING_PREFIX_DIMENSIONS
 from shared.services.ai.embedding import embed_query
 from shared.services.retrieval.corpus_storage import CorpusStorage
 from shared.services.retrieval.document_scope import DocumentScope
@@ -36,6 +37,12 @@
     map_unit_discovery,
 )
 from shared.services.retrieval.search.scoring import normalize_row_scores
+from shared.services.retrieval.search.visual_page_ranking import (
+    VisualPageFilters,
+    build_visual_page_search_sql,
+    count_candidate_pages,
+    count_nearest_pages,
+)
 from shared.services.retrieval.settings import ASSET_CHUNK_TYPES, DEFAULT_TOP_K
 from shared.services.retrieval.required_query_embedding import RequiredQueryEmbeddingException
 
@@ -134,6 +141,7 @@ def _aggregate_visual_page_hits(raw_rows: Sequence[Any]) -> list[dict[str, Any]]
     for raw_row in raw_rows:
         row = dict(raw_row._mapping)
         similarity = max(0.0, float(row.pop("similarity", 0.0) or 0.0))
+        row.pop("nearest_page_count", None)
         page_nums = coerce_page_nums([row.pop("page_num", None)])
         key = _stored_chunk_key(row)
         existing = groups.get(key)
@@ -317,6 +325,100 @@ async def has_visual_query_embeddings(
     )
 
 
+def _build_visual_page_filters(
+    scope: _VisualDocumentScope,
+    *,
+    additive: bool,
+    uses_current_revision: bool,
+    section_clauses: str,
+) -> VisualPageFilters:
+    def restrict_revision(table: str) -> str:
+        current: str = (
+            f"AND d.current_job_result_id = {table}.job_result_id"
+            if uses_current_revision
+            else ""
+        )
+        return f"{current} {scope.revision_clause.replace('dpe.', f'{table}.')}"
+
+    return VisualPageFilters(
+        document_clause=scope.document_clause,
+        chunk_revision_clause=restrict_revision("dc"),
+        vector_revision_clause=restrict_revision("dpe"),
+        section_clauses=section_clauses,
+        attempt_join=(
+            "LEFT JOIN document_enrichment_publications ep ON ep.id = dc.enrichment_attempt_id"
+            if additive
+            else ""
+        ),
+        attempt_clause=(
+            "AND (dc.enrichment_attempt_id IS NULL OR ep.state IN ('writing', 'published'))"
+            if additive
+            else ""
+        ),
+        attempt_columns=(
+            "dc.id AS source_row_id, dc.enrichment_attempt_id," if additive else ""
+        ),
+        visual_build=(
+            "COALESCE(dc.enrichment_attempt_id, d.current_indexing_build_id)"
+            if additive
+            else "d.current_indexing_build_id"
+        ),
+    )
+
+
+def _has_hidden_shortfall(rows: Sequence[Any], top_k: int) -> bool:
+    """Whether hidden pages took result places while further pages were left unread."""
+    if not rows:
+        return True
+    pages: set[tuple[str, str, int]] = {
+        (row.document_id, row.job_result_id, row.page_num) for row in rows
+    }
+    return len(pages) < top_k and rows[0].nearest_page_count >= count_nearest_pages(
+        top_k
+    )
+
+
+async def _search_nearest_pages(
+    db: AsyncSession,
+    *,
+    scope: _VisualDocumentScope,
+    filters: VisualPageFilters,
+    filter_params: Mapping[str, Any],
+    query_vector: list[float],
+    top_k: int,
+    visible_pages_first: bool,
+) -> Sequence[Any]:
+    """Run the nearest-page search, repeating it over visible pages only when needed."""
+    params: dict[str, Any] = {
+        **scope.parameters,
+        **filter_params,
+        "query_embedding": HalfVector(query_vector).to_text(),
+        "query_embedding_prefix": HalfVector(
+            query_vector[:PAGE_EMBEDDING_PREFIX_DIMENSIONS]
+        ).to_text(),
+        "candidate_pages": count_candidate_pages(top_k),
+        "nearest_pages": count_nearest_pages(top_k),
+        "top_k": top_k,
+    }
+
+    async def run(*, visible_first: bool) -> Sequence[Any]:
+        statement: str = build_visual_page_search_sql(
+            filters, visible_pages_first=visible_first
+        )
+        result = await db.execute(text(scope.storage.compile_sql(statement)), params)
+        return result.all()
+
+    rows: Sequence[Any] = await run(visible_first=visible_pages_first)
+    if visible_pages_first or not _has_hidden_shortfall(rows, top_k):
+        return rows
+    logger.info(
+        "search.visual_page_discovery: {} rows left by hidden pages, "
+        "ranking visible pages only",
+        len(rows),
+    )
+    return await run(visible_first=True)
+
+
 async def visual_page_discovery(
     db: AsyncSession | None,
     *,
@@ -334,7 +436,7 @@ async def visual_page_discovery(
     section_targets: list[tuple[str, str | None]] | None = None,
     query_embedding: VisualQueryEmbedding | None = None,
 ) -> DiscoveryResult:
-    """Rank persisted page embeddings via pgvector cosine simil
```

**File**: `packages/shared-python/shared/services/retrieval/search/visual_page_ranking.py` (added, +238/-0)
```diff
@@ -0,0 +1,238 @@
+"""Nearest-page SQL for the visual channel.
+
+Full page vectors are large and stored out of line, so a search ranks its scope
+by the short in-row prefix and reads full vectors only for the best candidates.
+The final order always comes from the full vectors.
+"""
+
+from __future__ import annotations
+
+from dataclasses import dataclass
+
+from shared.models.database.document import PAGE_EMBEDDING_PREFIX_DIMENSIONS
+
+__all__ = [
+    "VisualPageFilters",
+    "build_visual_page_search_sql",
+    "count_candidate_pages",
+    "count_nearest_pages",
+]
+
+# On production vectors (scopes of 1,720 to 39,843 pages) the 200 nearest
+# prefixes held every exact top-5 page and at least 99.8% of the top 20; the
+# deepest top-20 page ranked 399th.
+_MIN_CANDIDATE_PAGES: int = 200
+_CANDIDATE_PAGES_PER_RESULT: int = 20
+# Spare pages for the few whose chunk is not visible to this read.
+_NEAREST_PAGES_PER_RESULT: int = 2
+
+
+def count_candidate_pages(top_k: int) -> int:
+    """Pages kept by the prefix ranking and re-ranked by their full vectors."""
+    return max(_MIN_CANDIDATE_PAGES, top_k * _CANDIDATE_PAGES_PER_RESULT)
+
+
+def count_nearest_pages(top_k: int) -> int:
+    """Re-ranked pages whose chunks are checked for visibility."""
+    return top_k * _NEAREST_PAGES_PER_RESULT
+
+
+@dataclass(frozen=True)
+class VisualPageFilters:
+    """SQL fragments of one search. Chunk filters use ``dc``, vector filters ``dpe``."""
+
+    document_clause: str
+    chunk_revision_clause: str
+    vector_revision_clause: str
+    section_clauses: str
+    attempt_join: str
+    attempt_clause: str
+    attempt_columns: str
+    visual_build: str
+
+
+def _build_scoped_chunk_pages(filters: VisualPageFilters, *, only_nearest: bool) -> str:
+    """Visible (chunk, page) pairs.
+
+    ``chunk_metadata`` is large json, so ``page_nums`` is extracted once per
+    chunk behind an OFFSET 0 fence; otherwise the planner inlines it and parses
+    the document twice.
+    """
+    nearest_clause: str = (
+        "AND dc.document_id IN (SELECT np.document_id FROM nearest_pages np)"
+        if only_nearest
+        else ""
+    )
+    return f"""
+        scoped_chunk_pages AS MATERIALIZED (
+            SELECT
+                dc.id AS row_id,
+                dc.document_id,
+                dc.job_result_id,
+                CAST(p.val AS integer) AS page_num
+            FROM documents d
+            JOIN document_chunks dc
+                ON dc.document_id = d.document_id
+                AND dc.chunk_type = 'page'
+            {filters.attempt_join}
+            LEFT JOIN document_sections ds
+                ON ds.section_id = dc.section_id
+            CROSS JOIN LATERAL (
+                SELECT dc.chunk_metadata -> 'page_nums' AS page_nums
+                OFFSET 0
+            ) pn
+            CROSS JOIN LATERAL json_array_elements_text(
+                CASE
+                    WHEN json_typeof(pn.page_nums) = 'array'
+                    THEN pn.page_nums
+                    ELSE '[]'::json
+                END
+            ) AS p(val)
+            WHERE d.user_id = :user_id
+                AND d.namespace = :namespace
+                AND d.status = 'active'
+                {nearest_clause}
+                {filters.chunk_revision_clause}
+                {filters.attempt_clause}
+                {filters.document_clause}
+                {filters.section_clauses}
+                AND p.val ~ '^[0-9]+$'
+        )"""
+
+
+def _build_candidate_pages(
+    filters: VisualPageFilters, *, visible_pages_only: bool
+) -> str:
+    visible_clause: str = (
+        """AND EXISTS (
+                    SELECT 1
+                    FROM scoped_chunk_pages scp
+                    WHERE scp.document_id = dpe.document_id
+                        AND scp.job_result_id = dpe.job_result_id
+                        AND scp.page_num = dpe.page_num
+                )"""
+        if visible_pages_only
+        else ""
+    )
+    dimensions: int = PAGE_EMBEDDING_PREFIX_DIMENSIONS
+    return f"""
+        candidate_pages AS MATERIALIZED (
+            SELECT dpe.id
+            FROM documents d
+            JOIN document_page_embeddings dpe
+                ON dpe.document_id = d.document_id
+            WHERE d.user_id = :user_id
+                AND d.namespace = :namespace
+                AND d.status = 'active'
+                {filters.vector_revision_clause}
+                {filters.document_clause}
+                {visible_clause}
+            ORDER BY
+                COALESCE(
+                    dpe.embedding_prefix,
+                    CAST(subvector(dpe.embedding, 1, {dimensions}) AS halfvec({dimensions}))
+                ) <=> CAST(:query_embedding_prefix AS halfvec({dimensions})) ASC,
+                dpe.page_num ASC
+            LIMIT :candidate_pages
+        )"""
+
+
+_NEAREST_PAGES: str = """
+        nearest_pages AS MATERIALIZED (
+            SELECT
+                dpe.document_id,
+
```

#### Recent Merged Pull Requests:
- **PR #720** (2026-12-25): Promote main to staging (#688, #714, #719) (@EricNGOntos)
- **PR #719** (2026-12-25): Keep title page vectors for the next run; end local parse stages cleanly (@EricNGOntos)
- **PR #718** (2026-12-25): Promote main (#716, #717) to staging (@EricNGOntos)
- **PR #717** (2026-12-25): ci: run the PR tests in parallel jobs (@EricNGOntos)
- **PR #716** (2026-12-25): Let the page tag decide which pages are searched for tables and figures (@EricNGOntos)
- **PR #715** (closed): Stop oversized PDF drawings from hanging the asset probe (@EricNGOntos)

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

## X. Empirical Invariant Guard in test_billing_contract.py

**RULE**:
When implementing operations in `apps/api/tests/contract/test_billing_contract.py`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in Ontos-AI/knowhere. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `7106d2b2`: . Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `apps/api/tests/contract/test_billing_contract.py`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
from sqlalchemy import text
async def _wait_until_blocked(backend_pid: int) -> None:
    for _ in range(300):
        activity = await ContractDatabase.fetch_one(
            "SELECT wait_event_type FROM pg_stat_activity WHERE pid = :pid",
            {"pid": backend_pid},
        )
        if activity is not None and activity["wait_event_type"] == "Lock":
            return
        await asyncio.sleep(0.05)
    raise AssertionError("The second credit change never waited for the first one")


@pytest.mark.asyncio
async def test_should_expire_an_old_grant_once_for_concurrent_credit_changes(
    api_client_factory: Callable[[], AbstractAsyncContextManager[AsyncClient]],
) -> None:
    user_id = f"contract-credit-expiry-{uuid4().hex[:12]}"
    expired_grant = 10_000_000
    refund = 1_000_000

    async with api_client_factory():
        from shared.core.database import get_db_context
        from shared.services.billing import CreditsService

        # The grant has no recent payment record, so it is past its valid period.
        await ContractDatabase.insert_user(user_id=user_id)
        await ContractDatabase.insert_user_balance(
            user_id=user_id, credits_balance=expire
```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `7106d2b2` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
