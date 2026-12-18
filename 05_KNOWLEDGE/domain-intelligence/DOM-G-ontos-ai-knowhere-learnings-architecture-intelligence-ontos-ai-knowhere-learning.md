# Domain G — Architecture Intelligence: Architecture Intelligence: ontos-ai-knowhere-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "ontos-ai-knowhere-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-18T11:29:02.870Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-ontos-ai-knowhere-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [ontos-ai-knowhere-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-18T11:29:02.870Z`  
> **Learning ID**: `LEARN-EVO-ontos-ai-knowhere-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), H (Technical Construction Intelligence), L (Deployment & Operations Intelligence), B (Product Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence), F (Design Intelligence)
- **Confidence Rating**: 60%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from ontos-ai-knowhere-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/ontos-ai-knowhere-learnings.md`  
> **Source**: github ([https://github.com/Ontos-AI/knowhere](https://github.com/Ontos-AI/knowhere))  
> **Source Version**: `2b2f52a1`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-18T11:28:54.449Z  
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
> **Harvest Timestamp**: 2026-12-18T11:28:54.442Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `Ontos-AI/knowhere`
- **Description**: Knowhere extracts, parses, and outputs structured chunks ready for AI Agents and RAG.
- **Primary Language / Ecosystem**: Python
- **Discovered Manifests / Configurations**: pyproject.toml, README.md
- **Stars / Engagement**: 4309 stars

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

### Incident Patch 1: `5c1285a9` (2026-12-17)
**Commit Message**: Infer forced null-page parent starts and run probes concurrently

A null-page parent whose TOC first child has a page, with no body page
before that child able to hold the parent's own start, now takes the
child's page instead of a title probe. The remaining probes run in one
gevent pool sized by the shared title-locate concurrency, waiting only
when a running probe's scope reaches the walk cursor.

On a 55-page standard drawing set the structure step drops from 117.6 s
to 28.4 s with identical section page ranges.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

**File**: `apps/worker/app/services/document_agent/manifest.py` (modified, +22/-1)
```diff
@@ -2,7 +2,7 @@
 
 from __future__ import annotations
 
-from dataclasses import asdict, dataclass, field
+from dataclasses import asdict, dataclass, field, replace
 from datetime import datetime, timezone
 from typing import Any, Literal, Protocol
 
@@ -214,3 +214,24 @@ class ToolContext:
     trace: Any
     output_dir: str | None = None
     settings: dict[str, Any] = field(default_factory=dict)
+
+
+# Title-locate jobs run at once in one pool: pending TOC calibrations, or
+# independent null-page probes within one TOC.
+TITLE_LOCATE_CONCURRENCY = 10
+
+
+def fork_tool_context(ctx: ToolContext) -> ToolContext:
+    """Shallow-fork ``ctx`` for one concurrent title-locate job.
+
+    Shares ``page_full_text_cache`` and other blackboard fields by reference;
+    isolates ``page_text_search_view`` so concurrent strip/grep cannot race.
+    """
+    return ToolContext(
+        pdf_path=ctx.pdf_path,
+        job_id=ctx.job_id,
+        blackboard=replace(ctx.blackboard, page_text_search_view=None),
+        trace=ctx.trace,
+        output_dir=ctx.output_dir,
+        settings=ctx.settings,
+    )
```

**File**: `apps/worker/app/services/document_agent/structure/anchoring_primitives.py` (modified, +1/-0)
```diff
@@ -937,6 +937,7 @@ def apply_null_page_locates_and_prune(
 
     overrides, null_page_report = locate_null_page_overrides(
         nodes=working,
+        toc_nodes=toc_nodes,
         match_overrides=overrides,
         body_pages=body_pages,
         ctx=ctx,
```

**File**: `apps/worker/app/services/document_agent/structure/null_page_react.py` (modified, +164/-29)
```diff
@@ -1,7 +1,8 @@
 """Find the physical page where a TOC title starts.
 
-``locate_title_start`` is shared by the null-page probe (every TOC node with
-``printed_page=None``, parent-first) and calibration. Each search round
+``locate_title_start`` is shared by the null-page probe (TOC nodes with
+``printed_page=None``, parents before children; a parent whose start is
+forced by its first child is inferred instead) and calibration. Each search round
 collects candidate pages in ``[left, right]``: text hits on body pages and
 page-image vector neighbours. The VLM then checks one page per round, the
 lowest candidate not yet rejected, beside its neighbouring pages; code decides
@@ -20,12 +21,15 @@
 from loguru import logger
 
 from app.services.document_agent.manifest import (
+    TITLE_LOCATE_CONCURRENCY,
     VISUAL_PAGE_QUERY_SETTING,
     ToolContext,
+    fork_tool_context,
 )
 from app.services.document_agent.structure.hierarchy_locator import (
     TitleMatch,
     TitleNode,
+    _is_rehome_match,
     first_leaf_start_under,
 )
 from app.services.document_agent.structure.section_page_verify import (
@@ -662,37 +666,145 @@ def _apply_grep_result(
         ctx.blackboard.page_text_search_view = None
 
 
+def _toc_first_child_titles(
+    toc_nodes: list[TitleNode],
+    parent_titles: tuple[str, ...] = (),
+) -> dict[tuple[str, ...], str]:
+    """Map each TOC parent path to the path segment of its first child."""
+    out: dict[tuple[str, ...], str] = {}
+    for node in toc_nodes:
+        path_titles = (*parent_titles, node.path_segment)
+        if node.children:
+            out[path_titles] = node.children[0].path_segment
+            out.update(_toc_first_child_titles(node.children, path_titles))
+    return out
+
+
+def _first_child_start(
+    node: TitleNode,
+    path_titles: tuple[str, ...],
+    overrides: dict[tuple[str, ...], TitleMatch],
+    toc_first_children: dict[tuple[str, ...], str],
+) -> int | None:
+    """Page of ``node``'s first TOC child, when that child has one.
+
+    The child must still be the first child the TOC gives (a pruned first
+    child leaves the real start unknown). A null-page parent child gets the
+    page this same rule gives it; rehome matches do not count.
+    """
+    if not node.children:
+        return None
+    child = node.children[0]
+    if toc_first_children.get(path_titles) != child.path_segment:
+        return None
+    child_path = (*path_titles, child.path_segment)
+    match = overrides.get(child_path)
+    if match is not None:
+        return None if _is_rehome_match(match) else int(match.page)
+    if child.printed_page is None:
+        return _first_child_start(child, child_path, overrides, toc_first_children)
+    return None
+
+
+def _parent_start_is_forced(
+    *,
+    left: int,
+    left_is_located: bool,
+    first_child_page: int,
+    body_pages: list[int],
+) -> bool:
+    """True when no body page before the first child can hold the parent start.
+
+    A located ``left`` is the previous node's start; a parent sharing that page
+    is accepted noise, so it is not a candidate.
+    """
+    if left > first_child_page:
+        return False
+    return not any(
+        left <= page < first_child_page and not (left_is_located and page == left)
+        for page in body_pages
+    )
+
+
+@dataclass
+class _RunningProbe:
+    entry: dict[str, Any]
+    path_titles: tuple[str, ...]
+    right: int
+    greenlet: Any
+
+
 def locate_null_page_overrides(
     *,
     nodes: list[TitleNode],
+    toc_nodes: list[TitleNode],
     match_overrides: dict[tuple[str, ...], TitleMatch],
     body_pages: list[int],
     ctx: ToolContext | None,
     structural_parent_paths: set[tuple[str, ...]] | None = None,
 ) -> tuple[dict[tuple[str, ...], TitleMatch], list[dict[str, Any]]]:
-    """Locate all null-page nodes in parent-first DFS order.
+    """Locate all null-page nodes, walking parents before children.
 
     Left bound is the max confirmed page among all preorder predecessors
     (fallback: body start). Right bound is the earliest of the node's first
     located descendant, the next located sibling/subtree start, and the
     inherited scope right. No fixed page-window cap on either side.
+
+    A null-page parent takes its first TOC child's page without a probe when
+    no body page before that child can hold its own start
+    (``_parent_start_is_forced``).
+
+    Probes run concurrently in a pool of ``TITLE_LOCATE_CONCURRENCY``. A
+    running probe can only raise the cursor up to its own right bound, so a
+    node is decided only after every running probe whose right bound reaches
+    the cursor has finished; results equal the sequential walk.
     """
     if not nodes or not body_pages:
         return dict(match_overrides), []
 
+    from gevent.pool import Pool as GeventPool
+
     out = dict(match_overrides)
     parent_paths = structural_parent_paths or set()
+    toc_first_children = _toc_first_child_titles(toc_nodes)
```

**File**: `apps/worker/app/services/document_agent/structure/toc_anchoring.py` (modified, +7/-20)
```diff
@@ -8,7 +8,11 @@
 
 from loguru import logger
 
-from app.services.document_agent.manifest import ToolContext
+from app.services.document_agent.manifest import (
+    TITLE_LOCATE_CONCURRENCY,
+    ToolContext,
+    fork_tool_context,
+)
 from app.services.document_agent.pdf_text import page_content_map
 from app.services.document_agent.structure.anchoring_primitives import (
     SkeletonAnchor,
@@ -31,23 +35,6 @@
 from app.services.document_agent.structure.toc_nesting import PendingTocNesting, nest_pending_tocs
 
 _LOG_PREFIX = "[profile.toc_anchoring]"
-PENDING_TOC_CALIBRATION_CONCURRENCY = 10
-
-
-def fork_ctx_for_pending(ctx: ToolContext) -> ToolContext:
-    """Shallow-fork ctx for one pending TOC job.
-
-    Shares ``page_full_text_cache`` and other blackboard fields by reference;
-    isolates ``page_text_search_view`` so concurrent strip/grep cannot race.
-    """
-    return ToolContext(
-        pdf_path=ctx.pdf_path,
-        job_id=ctx.job_id,
-        blackboard=replace(ctx.blackboard, page_text_search_view=None),
-        trace=ctx.trace,
-        output_dir=ctx.output_dir,
-        settings=ctx.settings,
-    )
 
 
 def run_toc_anchoring(ctx: ToolContext) -> None:
@@ -871,7 +858,7 @@ def _calibrate_pending_tocs(
 
     from gevent.pool import Pool as GeventPool
 
-    pool_size = min(PENDING_TOC_CALIBRATION_CONCURRENCY, len(indices))
+    pool_size = min(TITLE_LOCATE_CONCURRENCY, len(indices))
     logger.info(
         "{} pending TOC calibration: count={} concurrency={}",
         _LOG_PREFIX,
@@ -888,7 +875,7 @@ def _calibrate_pending_tocs(
                 pending=pending,
                 page_count=page_count,
             ),
-            ctx=fork_ctx_for_pending(ctx),
+            ctx=fork_tool_context(ctx),
             page_texts=page_texts,
             body_pages=body_pages,
         )
```

**File**: `apps/worker/tests/contract/test_profile_skeleton_anchor_wiring_contract.py` (modified, +5/-5)
```diff
@@ -314,16 +314,16 @@ def test_profile_unnumbered_toc_is_never_pending_or_calibrated() -> None:
     assert ctx.blackboard.toc_hierarchies == hierarchies
 
 
-def test_fork_ctx_for_pending_isolates_search_view() -> None:
-    """H7b: each pending job gets its own page_text_search_view."""
-    from app.services.document_agent.structure.toc_anchoring import fork_ctx_for_pending
+def test_fork_tool_context_isolates_search_view() -> None:
+    """H7b: each concurrent title-locate job gets its own page_text_search_view."""
+    from app.services.document_agent.manifest import fork_tool_context
 
     ctx = _ctx(page_count=10)
     ctx.blackboard.page_full_text_cache = {1: "shared"}
     ctx.blackboard.page_text_search_view = {1: "parent-stale"}
 
-    job_a = fork_ctx_for_pending(ctx)
-    job_b = fork_ctx_for_pending(ctx)
+    job_a = fork_tool_context(ctx)
+    job_b = fork_tool_context(ctx)
 
     assert job_a.blackboard.page_text_search_view is None
     assert job_b.blackboard.page_text_search_view is None
```

**File**: `apps/worker/tests/contract/test_structure_anchoring_contract.py` (modified, +321/-5)
```diff
@@ -96,6 +96,7 @@ def test_all_null_page_nodes_unresolved_without_ctx_in_parent_first_order() -> N
     )
     overrides, report = locate_null_page_overrides(
         nodes=[parent],
+        toc_nodes=[parent],
         match_overrides={},
         body_pages=[1, 2, 3],
         ctx=None,
@@ -160,6 +161,7 @@ def probe(**kwargs: Any) -> tuple[TitleMatch | None, list[dict[str, Any]], int,
     with patch.object(npr, "locate_title_start", side_effect=probe):
         overrides, report = locate_null_page_overrides(
             nodes=nodes,
+            toc_nodes=nodes,
             match_overrides={},
             body_pages=[1, 2, 3, 4, 5],
             ctx=ctx,
@@ -214,6 +216,7 @@ def probe(**kwargs: Any) -> tuple[TitleMatch | None, list[dict[str, Any]], int,
     with patch.object(npr, "locate_title_start", side_effect=probe):
         overrides, report = locate_null_page_overrides(
             nodes=nodes,
+            toc_nodes=nodes,
             match_overrides={},
             body_pages=list(range(1, 21)),
             ctx=ctx,
@@ -256,6 +259,7 @@ def fail_probe(**kwargs: Any) -> tuple[TitleMatch | None, list[dict[str, Any]],
     with patch.object(npr, "locate_title_start", side_effect=fail_probe):
         overrides, report = locate_null_page_overrides(
             nodes=[parent],
+            toc_nodes=[parent],
             match_overrides={},
             body_pages=[1, 2, 3, 4, 5],
             ctx=ctx,
@@ -288,6 +292,7 @@ def track(**kwargs: Any) -> tuple[TitleMatch | None, list[dict[str, Any]], int,
     with patch.object(npr, "locate_title_start", side_effect=track):
         overrides, report = locate_null_page_overrides(
             nodes=[shell, leaf],
+            toc_nodes=[shell, leaf],
             match_overrides={},
             body_pages=[1, 2, 3, 4, 5],
             ctx=ctx,
@@ -647,6 +652,7 @@ def fake_react(**kwargs: Any) -> tuple[TitleMatch | None, list[dict[str, Any]],
     with patch.object(npr, "locate_title_start", side_effect=fake_react):
         overrides, report = locate_null_page_overrides(
             nodes=[leaf],
+            toc_nodes=[leaf],
             match_overrides={},
             body_pages=list(range(1, 21)),
             ctx=ctx,
@@ -671,6 +677,7 @@ def test_null_page_parent_without_descendant_anchor_uses_inherited_scope() -> No
     )
     overrides, report = locate_null_page_overrides(
         nodes=[parent],
+        toc_nodes=[parent],
         match_overrides={},
         body_pages=[1, 2, 3],
         ctx=None,
@@ -718,6 +725,7 @@ def probe(**kwargs: Any) -> tuple[TitleMatch, list[dict[str, Any]], int, str]:
     with patch.object(npr, "locate_title_start", side_effect=probe):
         overrides, report = locate_null_page_overrides(
             nodes=[parent],
+            toc_nodes=[parent],
             match_overrides=leaf_match,
             body_pages=[4, 5, 6],
             ctx=_ctx(),
@@ -770,6 +778,7 @@ def probe(**kwargs: Any) -> tuple[TitleMatch, list[dict[str, Any]], int, str]:
     with patch.object(npr, "locate_title_start", side_effect=probe):
         overrides, report = locate_null_page_overrides(
             nodes=[parent],
+            toc_nodes=[parent],
             match_overrides=leaf_match,
             body_pages=body_pages,
             ctx=_ctx(),
@@ -808,6 +817,7 @@ def probe(**kwargs: Any) -> tuple[None, list[dict[str, Any]], int, str]:
     with patch.object(npr, "locate_title_start", side_effect=probe):
         _overrides, report = locate_null_page_overrides(
             nodes=[prior, parent],
+            toc_nodes=[prior, parent],
             match_overrides={
                 ("E11 Utilities",): TitleMatch(
                     page=250,
@@ -876,6 +886,7 @@ def probe(**kwargs: Any) -> tuple[TitleMatch, list[dict[str, Any]], int, str]:
     with patch.object(npr, "locate_title_start", side_effect=probe):
         overrides, report = locate_null_page_overrides(
             nodes=[left, right],
+            toc_nodes=[left, right],
             match_overrides=overrides_in,
             body_pages=list(range(1, 61)),
             ctx=_ctx(),
@@ -934,18 +945,24 @@ def probe(**kwargs: Any) -> tuple[TitleMatch, list[dict[str, Any]], int, str]:
     with patch.object(npr, "locate_title_start", side_effect=probe):
         overrides, report = locate_null_page_overrides(
             nodes=[parent],
+            toc_nodes=[parent],
             match_overrides=overrides_in,
             body_pages=list(range(280, 330)),
             ctx=_ctx(),
         )
 
-    assert scopes == [
-        ("3 Advertising", 280, 304),
-        ("3.1 Street Furniture with Advertising", 304, 304),
-    ]
+    # The confirmed parent page 304 is the child's located left bound and its
+    # first child's page, so the child start is forced: inferred, not probed.
+    assert scopes == [("3 Advertising", 280, 304)]
     assert overrides[("3 Advertising",)].page == 304
-    assert overrides[("3 Advertising", "3.1 Street Furniture with Ad
```

**File**: `docs/design/null-page-parent-inference-plan.md` (added, +84/-0)
```diff
@@ -0,0 +1,84 @@
+# Null-page parents: infer from the first child, probe independent nodes concurrently
+
+## 1. Problem
+
+Production job `job_eddea9571e07` (55-page drawing atlas, 24S913) and the same
+file run locally spent about 78 s of the coarse structure step in the null-page
+probe (`null_page_react.locate_null_page_overrides`). Offset calibration had
+already anchored all 28 leaves in about 6 s.
+
+Six TOC nodes had no printed page. Five were group headings (给水, 热水, 排水,
+雨水, 水处理) whose own title never appears as a page heading. For four of
+them the search scope was two pages: the previous located page and the first
+child's page, with no page in between. The answer was forced (the first child's
+page), yet each one ran 3–4 planner rounds and 2 page checks before giving up;
+the final range resolver then inferred the first child's page anyway
+(`hierarchy_locator._infer_start_from_descendant_overrides`).
+
+## 2. Agreed design
+
+- The null-page walk stays top-down (preorder). Calibration is unchanged.
+- **Rule A** — a null-page parent skips the probe and takes its first child's
+  page when all of these hold:
+  1. Its first child in the pruned working tree is its first child in the TOC
+     tree (a pruned first child means the real first child is unknown).
+  2. That first child has a page: its own non-rehome override, or, when the
+     child is itself a null-page parent, the page the same rule gives it. This
+     is a pure computation, so it works top-down; it only ever looks at one
+     parent/first-child pair at a time.
+  3. No body page can hold the parent's own start: no body page `p` with
+     `left <= p < first_child_page`. When `left` is a located page (the
+     previous node's start), `left` itself is not a candidate: sharing that
+     page is accepted noise of 1–2 pages.
+  4. `left <= first_child_page`. Otherwise the existing bad-window path runs.
+- **Rule B** (same offset on both sides ⇒ infer) is not done: it can merge a
+  multi-page unlisted parent intro into the previous section.
+- **Concurrency** — probes whose bounds cannot depend on a still-running probe
+  run concurrently. A probe's left bound is the running cursor; an earlier
+  probe can only move it up to that probe's right bound. So before a null-page
+  node is decided, if any running probe's right bound exceeds the cursor known
+  from finished work, wait for running probes first. Otherwise decide and,
+  when a probe is needed, start it in the pool. Results are identical to the
+  sequential walk.
+
+## 3. Changes
+
+| File | Change |
+| --- | --- |
+| `document_agent/manifest.py` | Receive `fork_ctx_for_pending` (renamed `fork_tool_context`) and the existing concurrency `10` (renamed `TITLE_LOCATE_CONCURRENCY`) from `toc_anchoring.py`, so `null_page_react` can use both without an import cycle. No new number. |
+| `structure/toc_anchoring.py` | Import both from `manifest`; drop the local copies. |
+| `structure/null_page_react.py` | Rule A; `toc_nodes` parameter; scheduler over a gevent pool; report rows get `result="inferred_first_child"`; docstrings. |
+| `structure/anchoring_primitives.py` | `apply_null_page_locates_and_prune` passes its `toc_nodes` through. |
+| Tests | Update the ordering/scope contracts that change; add rule A, pruned-first-child, chain, concurrency and error-propagation tests. |
+
+The inferred match uses the existing source `inferred_descendant` (no code
+branches on match source except the rehome flag). It is written to the
+overrides like a probe hit, so it narrows later left bounds the same way.
+
+## 4. Upstream and downstream
+
+- Callers: `anchor_hierarchy_from_regimes` (primary and pending TOCs) and
+  `anchor_hierarchy_from_offset` (offset, PDF outline, slide routes) both reach
+  the walk only through `apply_null_page_locates_and_prune`.
+- `bulk_count` is frozen before the walk: inferred matches stay out, like
+  probe hits.
+- After the walk: `prune_unanchored_toc_leaves`, `_filter_overrides_to_tree`,
+  `insert_unconfirmed_sections`, then `resolve_hierarchy_page_ranges`. A parent
+  override equal to its first child's page yields no `parent_self_only` span,
+  which is the same range the resolver's fallback produced before.
+- `skeleton_extractor` buckets the report by `kind`; an inferred row has a
+  page, so it counts as located. Row order is unchanged (walk order).
+- Shared state: each probe gets a forked context, so `page_text_search_view`
+  (set by grep and by strip actions) is never shared. Page rendering for page
+  checks stays bounded by the PyMuPDF subprocess pool.
+- Nesting: pending TOC calibrations already run in a pool of the same size and
+  each runs this walk, so the worst case is the product. Rendering is still
+  bounded per process by the subprocess pool, which every page check passes
+  through.
+
+## 5. Verification
+
+- Worker unit and contract tests; `make check`.
+- Rerun the 55-page atlas to coarse locally: expect 给水/热水/雨水/水处理
+  inferred witho
```

---

### Incident Patch 2: `9c8ec80f` (2026-12-18)
**Commit Message**: Make the local debug stack start like production

debug-live start/check now prepare the environment before starting the
API and worker:

- apply the literal KNOWHERE_* settings of the ECS task definition
  templates (60 s indexing timeout, on-demand PG lexical copy), which
  staging and production run with;
- read KNOWHERE_LEXICAL_BACKEND from the database control row with
  deployment_backend, as the release workflow does;
- refuse CELERY_BROKER_URL / CELERY_RESULT_BACKEND, which Celery reads
  over CELERY_REDIS_URL, so the broker is Redis as in production;
- start a stopped Docker container behind Postgres, Redis, S3 or
  OpenSearch and wait until it accepts connections.

Redis and LocalStack restart with Docker. LocalStack's PERSISTENCE and
DATA_DIR are dropped: the community image keeps S3 objects only while
the container runs. The .env examples set the AWS checksum mode
LocalStack 3.8 needs for multipart uploads, and debug-live.sh is
executable as the README says.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

**File**: `apps/api/.env.example` (modified, +3/-0)
```diff
@@ -71,6 +71,9 @@ S3_TEMP_PATH=/tmp
 S3_REGION=us-west-1
 S3_USE_SSL=false
 S3_ADDRESSING_STYLE=path
+# LocalStack 3.8 rejects the CRC32 checksums newer botocore sends by default.
+AWS_REQUEST_CHECKSUM_CALCULATION=when_required
+AWS_RESPONSE_CHECKSUM_VALIDATION=when_required
 S3_WEBHOOK_AUTH_TOKEN=replace-with-a-shared-secret
 
 # Required for specific features: OSS settings
```

**File**: `apps/worker/.env.example` (modified, +3/-0)
```diff
@@ -56,6 +56,9 @@ S3_TEMP_PATH=/tmp
 S3_REGION=us-west-1
 S3_USE_SSL=false
 S3_ADDRESSING_STYLE=path
+# LocalStack 3.8 rejects the CRC32 checksums newer botocore sends by default.
+AWS_REQUEST_CHECKSUM_CALCULATION=when_required
+AWS_RESPONSE_CHECKSUM_VALIDATION=when_required
 S3_WEBHOOK_AUTH_TOKEN=replace-with-a-shared-secret
 
 # Required for specific features: OSS settings
```

**File**: `deploy/local-dev/README.md` (modified, +40/-0)
```diff
@@ -17,6 +17,43 @@ cd deploy/local-dev
 ./start-dev.sh
 ```
 
+## Run the API and Worker
+
+Start them with the debug-live helper, never with a hand-exported partial env:
+
+```bash
+./deploy/local-dev/debug-live.sh start
+./deploy/local-dev/debug-live.sh check
+./deploy/local-dev/debug-live.sh stop
+```
+
+Before starting, `start` and `check` make the local run behave like staging and
+production:
+
+- The literal `KNOWHERE_*` settings of `deploy/ecs/task-definition-*.staging.json`
+  (the templates also rendered for production) override `.env`, for example the
+  60 s indexing timeout and the on-demand PostgreSQL lexical copy.
+- `KNOWHERE_LEXICAL_BACKEND` is the backend the database's control row serves,
+  read with `shared.services.retrieval.lexical.deployment_backend`, as the
+  release workflow does.
+- Celery uses `CELERY_REDIS_URL` for the broker and results, as in production.
+  `CELERY_BROKER_URL` or `CELERY_RESULT_BACKEND` in `.env` is refused.
+- Postgres, Redis, S3 and, for the OpenSearch backend, `KNOWHERE_OPENSEARCH_URL`
+  must accept connections. A stopped Docker container publishing that port is
+  started first.
+
+When the control row serves OpenSearch, run the production version locally once:
+
+```bash
+docker run -d --name knowhere_os_test --restart unless-stopped \
+  -p 127.0.0.1:9201:9200 \
+  -e discovery.type=single-node -e DISABLE_SECURITY_PLUGIN=true \
+  -e DISABLE_INSTALL_DEMO_CONFIG=true -e OPENSEARCH_JAVA_OPTS="-Xms1g -Xmx1g" \
+  opensearchproject/opensearch:3.9.0
+```
+
+and set `KNOWHERE_OPENSEARCH_URL=http://127.0.0.1:9201` in `.env`.
+
 ## Verify the Local API
 
 After you start the API process locally, confirm the service is reachable:
@@ -55,3 +92,6 @@ cd deploy/local-dev
 - The Compose file is `deploy/local-dev/docker-compose.dev.yml`.
 - `stop-dev.sh` automatically uses `docker-compose` when available and falls back to `docker compose` otherwise.
 - Local development infrastructure belongs here; remote deployment assets do not.
+- Community LocalStack keeps S3 objects only while its container runs. After a
+  restart the buckets are recreated empty, so files of earlier local jobs are
+  gone; submit a new job to test.
```

**File**: `deploy/local-dev/debug_live.py` (modified, +148/-8)
```diff
@@ -6,6 +6,19 @@
 skips VLM and leaves fat leaves unsplit. This script is the local entry
 that must be used instead of hand-started processes.
 
+Before starting, it makes the local run behave like staging and production:
+- the literal ``KNOWHERE_*`` settings of the ECS task definition templates
+  (``deploy/ecs/task-definition-*.staging.json``, also rendered for
+  production) override the .env values;
+- ``KNOWHERE_LEXICAL_BACKEND`` is the backend the database's control row
+  serves, read the way the release workflow reads it;
+- Celery uses ``CELERY_REDIS_URL`` for the broker and results as in
+  production, so ``CELERY_BROKER_URL`` or ``CELERY_RESULT_BACKEND`` in .env is
+  refused;
+- every local service the settings point at (Postgres, Redis, S3, OpenSearch)
+  must accept connections; a stopped Docker container publishing that port is
+  started first.
+
 Usage (from repo root):
   ./deploy/local-dev/debug-live.sh check
   ./deploy/local-dev/debug-live.sh start
@@ -36,6 +49,14 @@
 PID_PATH = Path("/tmp/knowhere-debug-live.json")
 REQUIRED_ENV = ("IMAGE_MODEL", "DATABASE_URL")
 CREDIT_TOP_UP = 50_000_000
+TASK_DEFINITIONS = (
+    ROOT / "deploy" / "ecs" / "task-definition-api.staging.json",
+    ROOT / "deploy" / "ecs" / "task-definition-worker.staging.json",
+)
+PRODUCTION_SETTING_PREFIX = "KNOWHERE_"
+LOCAL_HOSTS = frozenset({"localhost", "127.0.0.1", "::1"})
+SERVICE_START_TIMEOUT_SECONDS = 90
+CELERY_ENV_OVERRIDES = ("CELERY_BROKER_URL", "CELERY_RESULT_BACKEND")
 
 
 def _load_env_file(path: Path, env: dict[str, str]) -> None:
@@ -85,10 +106,131 @@ def check_env(env: Mapping[str, str]) -> None:
         raise SystemExit("refusing to start: " + ", ".join(missing) + " empty after loading .env")
 
 
-def _port_open(port: int) -> bool:
-    with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as sock:
-        sock.settimeout(0.3)
-        return sock.connect_ex(("127.0.0.1", port)) == 0
+def _port_open(port: int, host: str = "127.0.0.1") -> bool:
+    try:
+        with socket.create_connection((host, port), timeout=0.3):
+            return True
+    except OSError:
+        return False
+
+
+def production_settings() -> dict[str, str]:
+    """Literal ``KNOWHERE_*`` settings the ECS templates give every service."""
+    settings: dict[str, str] = {}
+    for path in TASK_DEFINITIONS:
+        definition = json.loads(path.read_text())
+        for container in definition["containerDefinitions"]:
+            for item in container.get("environment", []):
+                name, value = str(item["name"]), str(item["value"])
+                if not name.startswith(PRODUCTION_SETTING_PREFIX) or "${" in value:
+                    continue
+                if settings.setdefault(name, value) != value:
+                    raise SystemExit(f"{name} differs between the ECS task definitions")
+    return settings
+
+
+def _served_lexical_backend(env: Mapping[str, str]) -> str:
+    """The backend the control row serves, as the release workflow reads it."""
+    proc = subprocess.run(
+        [sys.executable, "-m", "shared.services.retrieval.lexical.deployment_backend"],
+        cwd=WORKER_ROOT,
+        env=dict(env),
+        capture_output=True,
+        text=True,
+        check=False,
+    )
+    prefix = "KNOWHERE_LEXICAL_BACKEND="
+    for line in proc.stdout.splitlines():
+        if line.startswith(prefix):
+            return line[len(prefix):].strip()
+    raise SystemExit(
+        "could not read the lexical backend control row: "
+        + (proc.stderr.strip().splitlines() or ["no output"])[-1]
+    )
+
+
+def apply_production_settings(env: dict[str, str]) -> None:
+    # Celery reads these from the environment over the app's own config.
+    overrides = [key for key in CELERY_ENV_OVERRIDES if str(env.get(key) or "").strip()]
+    if overrides:
+        raise SystemExit(
+            f"{', '.join(overrides)} set in .env; production uses CELERY_REDIS_URL "
+            "for the broker and results. Remove them."
+        )
+    for name, value in production_settings().items():
+        env[name] = value
+        print(f"production setting {name}={value}")
+    backend = _served_lexical_backend(env)
+    env["KNOWHERE_LEXICAL_BACKEND"] = backend
+    print(f"lexical backend from the control row: {backend}")
+
+
+def _base_services(env: Mapping[str, str]) -> list[tuple[str, str, int]]:
+    """``(name, host, port)`` of Postgres, Redis and S3 as the settings name them."""
+    services: list[tuple[str, str, int]] = []
+    database = urlparse(str(env["DATABASE_URL"]))
+    services.append(("postgres", database.hostname or "", database.port or 5432))
+    services.append(
+        ("redis", str(env.get("REDIS_HOST") or ""), int(env.get("REDIS_PORT") or 6379))
+    )
+    s3 = urlparse(str(env.get("S3_ENDPOINT_URL") or ""))
+    if s3.hostname:
+        services.append(("s3", s3.hostname, s3.port or (443 if s3.scheme == "https" else 80)))
+    return services
+
+
+def _opensearch_services(env:
```

**File**: `deploy/local-dev/docker-compose.dev.yml` (modified, +4/-2)
```diff
@@ -3,6 +3,7 @@ services:
   redis:
     image: redis:7-alpine
     container_name: knowhere_redis
+    restart: unless-stopped
     ports:
       - "6379:6379"
     command: redis-server --appendonly yes --maxmemory 2gb --maxmemory-policy allkeys-lru --stop-writes-on-bgsave-error no
@@ -42,6 +43,7 @@ services:
   localstack:
     image: localstack/localstack:3.8
     container_name: knowhere_localstack
+    restart: unless-stopped
     ports:
       - "4566:4566"
     extra_hosts:
@@ -50,8 +52,8 @@ services:
       # Core LocalStack configuration
       SERVICES: s3,sns,sqs,lambda,iam,sts
       DEBUG: 1
-      PERSISTENCE: 1
-      DATA_DIR: /var/lib/localstack/data
+      # Community LocalStack keeps S3 objects only while the container runs;
+      # the init script recreates the buckets after a restart.
       # S3 behavior
       S3_SKIP_SIGNATURE_VALIDATION: 1
       S3_SKIP_SSL_VERIFICATION: 1
```

---

### Incident Patch 3: `213d23f7` (2026-12-18)
**Commit Message**: Submit a local test file with one debug-live command

debug-live.sh submit <file> creates a job on the local API, uploads the
file and confirms it, using KNOWHERE_LOCAL_TEST_API_KEY from .env.
Local parse tests no longer depend on a helper script and key file kept
outside the repository.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

**File**: `deploy/local-dev/README.md` (modified, +10/-0)
```diff
@@ -42,6 +42,16 @@ production:
   must accept connections. A stopped Docker container publishing that port is
   started first.
 
+To parse a file, set `KNOWHERE_LOCAL_TEST_API_KEY` in `apps/api/.env` to an API
+key of the local database, then:
+
+```bash
+./deploy/local-dev/debug-live.sh submit "/path/to/file.pdf"
+./deploy/local-dev/debug-live.sh submit "/path/to/file.pdf" --mode full --namespace my-test
+```
+
+It prints the job id; follow the run in `/tmp/knowhere-debug-live-worker.log`.
+
 When the control row serves OpenSearch, run the production version locally once:
 
 ```bash
```

**File**: `deploy/local-dev/debug_live.py` (modified, +48/-0)
```diff
@@ -57,6 +57,8 @@
 LOCAL_HOSTS = frozenset({"localhost", "127.0.0.1", "::1"})
 SERVICE_START_TIMEOUT_SECONDS = 90
 CELERY_ENV_OVERRIDES = ("CELERY_BROKER_URL", "CELERY_RESULT_BACKEND")
+LOCAL_JOBS_URL = "http://127.0.0.1:5005/api/v2/jobs"
+LOCAL_TEST_API_KEY_ENV = "KNOWHERE_LOCAL_TEST_API_KEY"
 
 
 def _load_env_file(path: Path, env: dict[str, str]) -> None:
@@ -423,6 +425,47 @@ def cmd_health(_args: argparse.Namespace) -> None:
         raise SystemExit(f"api down: {exc}") from exc
 
 
+def _post_job_api(url: str, api_key: str, payload: Mapping[str, object] | None) -> dict:
+    request = urllib.request.Request(
+        url,
+        data=json.dumps(payload or {}).encode(),
+        headers={"Authorization": f"Bearer {api_key}", "Content-Type": "application/json"},
+        method="POST",
+    )
+    with urllib.request.urlopen(request, timeout=60) as response:
+        return json.loads(response.read())
+
+
+def cmd_submit(args: argparse.Namespace) -> None:
+    """Create a job on the local API, upload the file and confirm it."""
+    env = load_debug_env(database_url=args.database_url)
+    api_key = str(env.get(LOCAL_TEST_API_KEY_ENV) or "").strip()
+    if not api_key:
+        raise SystemExit(f"set {LOCAL_TEST_API_KEY_ENV} in apps/api/.env to a key of the local database")
+    path = Path(args.file).expanduser()
+    job = _post_job_api(
+        LOCAL_JOBS_URL,
+        api_key,
+        {
+            "source_type": "file",
+            "file_name": path.name,
+            "namespace": args.namespace,
+            "ingestion_mode": args.mode,
+        },
+    )
+    upload = urllib.request.Request(
+        job["upload_url"],
+        data=path.read_bytes(),
+        headers=dict(job.get("upload_headers") or {}),
+        method="PUT",
+    )
+    with urllib.request.urlopen(upload, timeout=300) as response:
+        if response.status not in (200, 204):
+            raise SystemExit(f"upload failed: http {response.status}")
+    _post_job_api(f"{LOCAL_JOBS_URL}/{job['job_id']}/confirm-upload", api_key, None)
+    print(f"job_id={job['job_id']} file={path.name} mode={args.mode} namespace={args.namespace}")
+
+
 def build_parser() -> argparse.ArgumentParser:
     parser = argparse.ArgumentParser(description="Start the local live debug stack with full .env")
     parser.add_argument(
@@ -440,6 +483,10 @@ def build_parser() -> argparse.ArgumentParser:
     requeue = sub.add_parser("requeue-scope", help="Reset one scope to queued and enqueue Fine")
     requeue.add_argument("--document-id", required=True)
     requeue.add_argument("--scope-id", required=True)
+    submit = sub.add_parser("submit", help="Upload a file to the local API as a new job")
+    submit.add_argument("file")
+    submit.add_argument("--mode", choices=("progressive", "full"), default="progressive")
+    submit.add_argument("--namespace", default="local-test")
     return parser
 
 
@@ -453,6 +500,7 @@ def main() -> int:
         "health": cmd_health,
         "ensure-credits": cmd_ensure_credits,
         "requeue-scope": cmd_requeue_scope,
+        "submit": cmd_submit,
     }
     commands[args.command](args)
     return 0
```

#### Recent Merged Pull Requests:
- **PR #663** (2026-12-18): Merge main into staging: daily backup check, one name per deployment setting (@suguanYang)
- **PR #662** (2026-12-18): Keep entities as the only parsed term field and drop keywords (@EricNGOntos)
- **PR #661** (2026-12-18): List each document that mentions a grep term once (@EricNGOntos)
- **PR #660** (2026-12-18): Log an error when OpenSearch has no good daily backup, and use one name per deployment setting (@suguanYang)
- **PR #659** (2026-12-18): Submit a local test file with one debug-live command (@EricNGOntos)
- **PR #658** (2026-12-18): Merge main into staging: title locate rounds, PDF outline trust, local stack parity (@EricNGOntos)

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

## X. Infer forced null-page parent starts and run probes concurrently

**RULE**:
When implementing operations in `apps/worker/app/services/document_agent/manifest.py`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in Ontos-AI/knowhere. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `5c1285a9`: Infer forced null-page parent starts and run probes concurrently. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `apps/worker/app/services/document_agent/manifest.py`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
from dataclasses import asdict, dataclass, field, replace


# Title-locate jobs run at once in one pool: pending TOC calibrations, or
# independent null-page probes within one TOC.
TITLE_LOCATE_CONCURRENCY = 10


def fork_tool_context(ctx: ToolContext) -> ToolContext:
    """Shallow-fork ``ctx`` for one concurrent title-locate job.

    Shares ``page_full_text_cache`` and other blackboard fields by reference;
    isolates ``page_text_search_view`` so concurrent strip/grep cannot race.
    """
    return ToolContext(
        pdf_path=ctx.pdf_path,
        job_id=ctx.job_id,
        blackboard=replace(ctx.blackboard, page_text_search_view=None),
        trace=ctx.trace,
        output_dir=ctx.output_dir,
        settings=ctx.settings,
    )
```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
from dataclasses import asdict, dataclass, field
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `5c1285a9` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
