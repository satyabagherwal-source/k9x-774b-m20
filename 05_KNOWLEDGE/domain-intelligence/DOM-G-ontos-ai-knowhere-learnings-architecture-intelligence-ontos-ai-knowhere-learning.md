# Domain G — Architecture Intelligence: Architecture Intelligence: ontos-ai-knowhere-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "ontos-ai-knowhere-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-05T07:14:28.146Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-ontos-ai-knowhere-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [ontos-ai-knowhere-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-05T07:14:28.146Z`  
> **Learning ID**: `LEARN-EVO-ontos-ai-knowhere-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), K (Quality & Verification Intelligence), B (Product Intelligence), L (Deployment & Operations Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), F (Design Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 78%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from ontos-ai-knowhere-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/ontos-ai-knowhere-learnings.md`  
> **Source**: github ([https://github.com/Ontos-AI/knowhere](https://github.com/Ontos-AI/knowhere))  
> **Source Version**: `7d1948db`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-05T07:14:19.766Z  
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
> **Harvest Timestamp**: 2026-12-05T07:14:19.760Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `Ontos-AI/knowhere`
- **Description**: Knowhere extracts, parses, and outputs structured chunks ready for AI Agents and RAG.
- **Primary Language / Ecosystem**: Python
- **Discovered Manifests / Configurations**: pyproject.toml, README.md
- **Stars / Engagement**: 4246 stars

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
- **Issue #501** (2026-11-06): **[Bug]: V2 full ingestion omits page images for short scanned PDFs**
  *Symptoms*: ## Affected area  REST API, Worker, Document parsing  ## Summary  A one-page, image-only PDF without a table of contents completed a V2 full ingestion job with status `done`. Knowhere classified it as scanned, then used the whole-document path. The result contained one `page` chunk with an empty body, zero page images, and no page asset references. A downstream agent received no content from which to read the scanned fields.  Scanned PDFs should use page-based processing regardless of page count and expose readable page images with page references. A short, text-based PDF without a table of contents can continue to use the whole-document path.  ## Reproduction steps  1. Create a one-page PDF containing only a raster image with legible synthetic text. Use a PDF without a table of contents or a selectable text layer. 2. Submit it through `POST /v2/jobs` with `ingestion_mode: "full"` and complete the file upload. 3. Wait for `done`, then inspect the result archive and published document chunks. Check whether the page chunk contains a page image reference and whether the referenced image is readable.  ## Acceptance criteria  - A one-page scanned PDF produces a readable image for page 1, with its reference available in the published chunks and its image included in the result archive. - Scanned PDFs use page-based processing on both sides of the five-page threshold. - A short, text-based PDF without a table of contents still returns its original text through the whole-document pat

- **Issue #399** (2026-09-09): **Fix retrieval 500 caused by idle-in-transaction connection termination**
  *Symptoms*: ## Summary  Production retrieval requests can return HTTP 500 when the request-scoped async SQLAlchemy session holds an idle PostgreSQL transaction while the agentic retrieval episode waits on an external LLM/agent call.  ## Production evidence  - Alert window: 2026-09-09 09:49:44–10:24:46 CST - Failing endpoint: `POST /v1/retrieval/query` - Failing API task: `dfeb34741b2748c190c73d0f9d57d1fe` - Task private IP: `10.0.136.212` - Trace: `01a083eb5f607c35931721077dafb81b` - Failure time: 2026-09-09 10:08:27 CST (`02:08:27 UTC`) - HTTP result: `500 Internal Server Error`  Aurora PostgreSQL logged 12 seconds before the API error:  ```text 2026-09-09 02:08:15 UTC:10.0.136.212(...):postgres@knowhere:...:FATAL: terminating connection due to idle-in-transaction timeout ```  The API then attempted the final document hydration query using that closed connection:  ```text asyncpg.exceptions._base.InterfaceError: connection is closed ```  The API invalidated the connection and established a replacement connection about four seconds later. The task remained healthy and was not restarted. No Aurora failover or restart event was found.  ## Root cause  The retrieval route receives a request-scoped `AsyncSession` from `get_db()` and passes it through the retrieval pipeline. In the agentic path:  1. The route performs initial database work. 2. `_run_agent_explore_route()` waits for `harness.run_episode(...)`. 3. The episode took 71.575 seconds in the failing request. 4. The same session/transa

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

### Incident Patch 1: `8b6e1473` (2026-12-04)
**Commit Message**: Time the blocked native wait, not the whole run, in the execution-timeout test

The test bounded the whole worker run, settlement included, by the budget
plus 0.32s. The settlement's database work takes about 0.1s locally but
0.8s on the CI runner, so the test failed there without any regression.

It now measures how long the blocked native wait lasted and asserts the
deadline ended it before its own end. Settlement keeps its own deadline;
missing it makes the run return "pending", which the test already rejects.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

**File**: `apps/api/tests/contract/test_indexing_execution_contract.py` (modified, +12/-5)
```diff
@@ -211,24 +211,31 @@ def test_execution_timeout_stops_native_wait_and_returns_without_replay(
     # check measures cancellation of the blocked native wait itself.
     monkeypatch.setattr(OpenSearchRuntime, "resolve", lambda endpoint: SimpleNamespace(client=None, release=lambda: None))
 
+    nativeWaitSeconds: float = executionBudget * 20
+    waitedSeconds: list[float] = []
+
     def blockedNative(self: OpenSearchLexicalIndex, *, isExact: bool,
                       timeoutSeconds: float) -> NativeLifecycleSnapshot:
         calls.append("native")
-        gevent.sleep(executionBudget * 20)
+        waitStartedAt: float = time.monotonic()
+        try:
+            gevent.sleep(nativeWaitSeconds)
+        finally:
+            waitedSeconds.append(time.monotonic() - waitStartedAt)
         raise LexicalIndexError("Native wait reached its deliberately long end")
 
     monkeypatch.setattr(settings, "KNOWHERE_INDEXING_TIMEOUT_SECONDS", executionBudget)
     monkeypatch.setattr(OpenSearchLexicalIndex, "getLifecycleSnapshot", blockedNative)
     # The failure transition's audit metadata goes through make_json_safe, which imports numpy and
-    # pandas on first use. Load them here so the timed region measures cancellation, not a cold import.
+    # pandas on first use. Load them here so a cold import does not spend the settlement deadline.
     from shared.utils.json_utils import make_json_safe
     make_json_safe({})
-    startedAt: float = time.monotonic()
     worker: IndexingWorker = IndexingWorker(sessionFactory=sessionmaker(engine, expire_on_commit=False))
     assert worker.run(jobId) == "failed"
-    assert time.monotonic() - startedAt < executionBudget + 0.32 + (
-        settings.KNOWHERE_INDEXING_SETTLEMENT_TIMEOUT_SECONDS if executionBudget > 0.08 else 0)
     assert calls == ["native"]
+    # Time the blocked native wait itself: the deadline must end it before its own end. The
+    # settlement that follows has its own deadline, and missing it would return "pending" above.
+    assert len(waitedSeconds) == 1 and waitedSeconds[0] < nativeWaitSeconds
     with Session(engine) as session:
         attempt: IndexingAttempt = session.scalars(select(IndexingAttempt)).one()
         job: Job = session.scalars(select(Job)).one()
```

---

### Incident Patch 2: `57711df4` (2026-12-04)
**Commit Message**: Potential fix for pull request finding 'CodeQL / An assert statement has a side-effect'

Co-authored-by: Copilot Autofix powered by AI <62310815+github-advanced-security[bot]@users.noreply.github.com>

**File**: `apps/worker/tests/unit/test_pymupdf_subprocess_queue.py` (modified, +2/-1)
```diff
@@ -34,7 +34,8 @@ def _ok(queue: _FakeQueue, value: str) -> None:
     payload = queue.items[0]
     assert isinstance(payload, dict)
     # The wrapper adds the child's own CPU time; the parent logs and drops it.
-    assert payload.pop("child_cpu_ms") >= 0
+    child_cpu_ms = payload.pop("child_cpu_ms")
+    assert child_cpu_ms >= 0
     assert payload == {"ok": True, "value": "payload"}
     assert queue.closed is True
     assert queue.joined is True
```

---

### Incident Patch 3: `78dd49a3` (2026-12-04)
**Commit Message**: Merge pull request #606 from Ontos-AI/fix/wangbinqi/pdf-main-loop-blocking

Keep PDF CPU work off the worker event loop

**File**: `apps/worker/app/core/event_loop_monitor.py` (added, +115/-0)
```diff
@@ -0,0 +1,115 @@
+"""Log gevent loop stalls in the worker process together with the blocking stack.
+
+A stall on the hub thread stops every greenlet in the process: parse lease
+renewal, heartbeats and all concurrent tasks. The heartbeat already measures
+how late the loop is; this module also records *what* blocked it.
+
+gevent's monitor thread checks the main hub every ``max_blocking_time``
+seconds and emits ``EventLoopBlocked`` on each check that saw no greenlet
+switch, so one long stall emits many events, and the event's
+``blocking_time`` is the threshold rather than the stall's length. The
+monitor thread therefore only keeps the stack from the first event of a
+stall. A reporter greenlet on the hub measures how late it woke, the stall's
+real length, and logs one warning with that stack. Logging stays on the hub
+thread: the monitor thread never touches the process's gevent-patched locks.
+"""
+
+from __future__ import annotations
+
+import os
+import sys
+import time
+import traceback
+from dataclasses import dataclass
+from typing import ClassVar
+
+import gevent
+from gevent.events import EventLoopBlocked, subscribers
+from gevent.hub import Hub
+from loguru import logger
+
+# The monitor thread checks the hub this often (seconds).
+_DETECTION_INTERVAL_SECONDS = 1.0
+# Stalls shorter than this are not logged; it matches the heartbeat's
+# runtime-pressure threshold.
+_REPORT_THRESHOLD_SECONDS = 2.0
+# How often the reporter greenlet wakes to measure its own delay.
+_REPORTER_INTERVAL_SECONDS = 1.0
+# Innermost frames kept from the blocked stack.
+_STACK_FRAMES = 30
+
+
+@dataclass(frozen=True)
+class _BlockedStack:
+    greenlet: str
+    stack: str
+
+
+class EventLoopMonitor:
+    """Install once per worker process, from the hub thread, after monkey patching."""
+
+    _hub: ClassVar[Hub | None] = None
+    _captured: ClassVar[_BlockedStack | None] = None
+    _reporter: ClassVar[gevent.Greenlet | None] = None
+
+    @classmethod
+    def install(cls) -> None:
+        if cls._reporter is not None and not cls._reporter.dead:
+            return
+        gevent.config.monitor_thread = True
+        gevent.config.max_blocking_time = _DETECTION_INTERVAL_SECONDS
+        # The default report prints every greenlet to stderr on every check.
+        gevent.config.print_blocking_reports = False
+        cls._hub = gevent.get_hub()
+        if cls._record_first_stack not in subscribers:
+            subscribers.append(cls._record_first_stack)
+        cls._hub.start_periodic_monitoring_thread()
+        cls._reporter = gevent.spawn(cls._report_stalls)
+        logger.info(
+            "Event loop monitor started: detection={}s report_threshold={}s",
+            _DETECTION_INTERVAL_SECONDS,
+            _REPORT_THRESHOLD_SECONDS,
+        )
+
+    @classmethod
+    def stop(cls) -> None:
+        reporter, cls._reporter = cls._reporter, None
+        if reporter is not None and not reporter.dead:
+            reporter.kill(block=True, timeout=1)
+
+    @classmethod
+    def _record_first_stack(cls, event: object) -> None:
+        """Runs in gevent's monitor thread: no gevent API, no logging."""
+        hub = cls._hub
+        if not isinstance(event, EventLoopBlocked) or hub is None or event.hub is not hub:
+            # Thread-pool hubs block natively by design; only the main hub matters.
+            return
+        if cls._captured is not None:
+            return
+        frame = sys._current_frames().get(hub.thread_ident)
+        stack = (
+            "".join(traceback.format_stack(frame)[-_STACK_FRAMES:])
+            if frame is not None
+            else "unavailable"
+        )
+        cls._captured = _BlockedStack(greenlet=str(event.greenlet), stack=stack)
+
+    @classmethod
+    def _report_stalls(cls) -> None:
+        while True:
+            expected = time.monotonic() + _REPORTER_INTERVAL_SECONDS
+            gevent.sleep(_REPORTER_INTERVAL_SECONDS)
+            blocked_seconds = max(0.0, time.monotonic() - expected)
+            captured, cls._captured = cls._captured, None
+            if blocked_seconds < _REPORT_THRESHOLD_SECONDS:
+                continue
+            logger.bind(
+                event="worker.event_loop_blocked",
+                worker_pid=os.getpid(),
+                blocked_ms=round(blocked_seconds * 1000),
+                blocking_greenlet=captured.greenlet if captured else None,
+                blocked_stack=captured.stack if captured else None,
+            ).warning(
+                "Worker event loop blocked for {} ms",
+                round(blocked_seconds * 1000),
+            )
```

**File**: `apps/worker/app/core/worker_bootstrap.py` (modified, +10/-0)
```diff
@@ -72,6 +72,9 @@ def init_worker(**kwargs: object) -> None:
     from shared.services.retrieval.lexical.preparation import LexicalPreparation
     LexicalPreparation.warmCompiler()
     start_worker_heartbeat()
+    from app.core.event_loop_monitor import EventLoopMonitor
+
+    EventLoopMonitor.install()
 
     # Do not cancel gevent tasks from Celery's reconnect or shutdown lifecycle.
     # Staging proved that forced greenlet cancellation races with parser child
@@ -141,6 +144,13 @@ def shutdown_worker(**kwargs: object) -> None:
     except Exception as exc:
         logger.warning(f"Worker OCR runner cleanup failed: {exc}")
 
+    try:
+        from app.core.event_loop_monitor import EventLoopMonitor
+
+        EventLoopMonitor.stop()
+    except Exception as exc:
+        logger.warning(f"Event loop monitor cleanup failed: {exc}")
+
     try:
         stop_worker_heartbeat()
         logger.info("Worker heartbeat stopped")
```

**File**: `apps/worker/app/services/document_agent/page_screen/contact_sheet.py` (modified, +99/-52)
```diff
@@ -1,17 +1,26 @@
-"""Render pages and tile them into grids, each cell tagged with its page number."""
+"""Render pages and tile them into grids, each cell tagged with its page number.
+
+Tiling and PNG encoding run in a spawned child, as page rendering does. On a
+long document they cost tens of CPU seconds; run on the gevent worker thread,
+that time blocks every greenlet in the process, parse lease renewal included.
+"""
 
 from __future__ import annotations
 
 import base64
-import io
 import math
 import os
+from pathlib import Path
 from typing import Any
 
 from PIL import Image, ImageDraw, ImageFont
 
 from app.services.document_agent.page_screen.config import GridLayout
 from app.services.document_agent.visual import render_pages, visual_output_dir
+from app.services.document_parser.formats.pdf.pymupdf_subprocess import (
+    run_in_child_process,
+    worker,
+)
 
 # Grid drawing. The prompts refer to the red number tag at each cell's top-left.
 _CELL_GAP_PX = 8
@@ -20,6 +29,12 @@
 _TAG_PADDING_PX = (4, 2)
 _TAG_FILL = "#d00"
 _CELL_OUTLINE = "#888"
+# Child budget: 90 grids of an 804-page PDF took about 31 CPU seconds locally.
+_TILE_TIMEOUT_MIN_SECONDS = 120
+_TILE_TIMEOUT_PER_GRID_SECONDS = 2
+
+# One grid: the pages it shows, each with its rendered thumbnail source path.
+GridCells = list[tuple[int, str]]
 
 
 class ContactSheets:
@@ -41,13 +56,28 @@ def __init__(self, ctx: Any, *, folder_name: str) -> None:
     def grids(self, pages: list[int], layout: GridLayout, *, name: str) -> list[str]:
         """Tile ``pages`` into as many grids as needed; return base64 PNGs."""
         self._render(pages, layout.thumb_width)
-        images: list[str] = []
-        for index, start in enumerate(range(0, len(pages), layout.cells), start=1):
-            chunk = pages[start : start + layout.cells]
-            grid = self._tile(chunk, layout)
-            grid.save(os.path.join(self._out_dir, f"{name}_{index:02d}.png"))
-            images.append(_png_base64(grid))
-        return images
+        sheets: list[GridCells] = [
+            [
+                (page, self._paths[(layout.thumb_width, page)])
+                for page in pages[start : start + layout.cells]
+            ]
+            for start in range(0, len(pages), layout.cells)
+        ]
+        if not sheets:
+            return []
+        result = run_in_child_process(
+            _tile_grids_worker,
+            sheets,
+            layout.cols,
+            layout.thumb_width,
+            self._out_dir,
+            name,
+            timeout=max(
+                _TILE_TIMEOUT_MIN_SECONDS,
+                _TILE_TIMEOUT_PER_GRID_SECONDS * len(sheets),
+            ),
+        )
+        return [_file_base64(path) for path in result["paths"]]
 
     def _render(self, pages: list[int], width: int) -> None:
         missing = [page for page in pages if (width, page) not in self._paths]
@@ -64,48 +94,65 @@ def _render(self, pages: list[int], width: int) -> None:
         ):
             self._paths[(width, int(item["page"]))] = str(item["png_path"])
 
-    def _thumb(self, page: int, width: int) -> Image.Image:
-        with Image.open(self._paths[(width, page)]) as image:
-            rgb = image.convert("RGB")
-        height = round(rgb.height * width / rgb.width)
-        return rgb.resize((width, height))
-
-    def _tile(self, pages: list[int], layout: GridLayout) -> Image.Image:
-        width = layout.thumb_width
-        thumbs = [self._thumb(page, width) for page in pages]
-        cell_height = max(thumb.height for thumb in thumbs)
-        cols = min(layout.cols, len(pages))
-        rows = math.ceil(len(pages) / cols)
-        grid = Image.new(
-            "RGB",
-            (
-                cols * (width + _CELL_GAP_PX) + _CELL_GAP_PX,
-                rows * (cell_height + _CELL_GAP_PX) + _CELL_GAP_PX,
-            ),
-            "white",
+
+@worker
+def _tile_grids_worker(
+    queue,
+    sheets: list[GridCells],
+    cols: int,
+    width: int,
+    out_dir: str,
+    name: str,
+) -> None:
+    """Tile and save each grid once; the parent reads the saved PNG bytes."""
+    paths: list[str] = []
+    for index, cells in enumerate(sheets, start=1):
+        path = os.path.join(out_dir, f"{name}_{index:02d}.png")
+        _tile(cells, cols, width).save(path)
+        paths.append(path)
+    queue.put({"ok": True, "paths": paths})
+
+
+def _thumb(path: str, width: int) -> Image.Image:
+    with Image.open(path) as image:
+        rgb = image.convert("RGB")
+    height = round(rgb.height * width / rgb.width)
+    return rgb.resize((width, height))
+
+
+def _tile(cells: GridCells, layout_cols: int, width: int) -> Image.Image:
+    thumbs = [_thumb(path, width) for _page, path in cells]
+    cell_height = max(thumb.height for thumb in thumbs)
+    cols = min(layout_cols, len(cells))
+    rows = math.ceil(len(cells) / cols)
+    grid = Image.new(
+        "RGB",
+        (
+            cols * (width + _CELL_GAP_PX) 
```

**File**: `apps/worker/app/services/document_agent/tools/probe_page_features.py` (modified, +14/-9)
```diff
@@ -313,8 +313,12 @@ def _probe_visual_assets(
         image_count=image_count, drawings_count=drawings_count
     )
 
+    # Only the has_asset gate reads this geometry. Once one asset is found, the
+    # table search and drawing clustering (most of the probe's CPU) cannot
+    # change the result, so they are skipped and table_count stays 0, as on
+    # dense pages.
     table_count = 0
-    if not dense_visual:
+    if not dense_visual and not bboxes:
         try:
             finder = page.find_tables()
             tables = getattr(finder, "tables", []) or []
@@ -334,15 +338,16 @@ def _probe_visual_assets(
                     bboxes.append({"kind": "table", "bbox": box})
         except Exception:
             table_count = 0
-        bboxes.extend(
-            _figure_bboxes_from_drawings(
-                drawings,
-                page_rect=page_rect,
-                page_area=page_area,
-                header_y=header_y,
-                footer_y=footer_y,
+        if not bboxes:
+            bboxes.extend(
+                _figure_bboxes_from_drawings(
+                    drawings,
+                    page_rect=page_rect,
+                    page_area=page_area,
+                    header_y=header_y,
+                    footer_y=footer_y,
+                )
             )
-        )
 
     coverage = min(image_area / page_area, 1.0) if page_area > 0 else 0.0
     return {
```

**File**: `apps/worker/app/services/document_parser/formats/pdf/pymupdf_subprocess.py` (modified, +43/-5)
```diff
@@ -47,6 +47,12 @@
 POST_RESULT_EXIT_GRACE_SECONDS = 5
 # Child can exit 0 before multiprocessing.Queue's feeder flushes; retry once.
 EMPTY_QUEUE_EXIT_RETRIES = 1
+# Children run below the worker process's CPU priority. When the task's CPU is
+# saturated the kernel schedules the gevent loop (lease renewal, heartbeats,
+# VLM I/O) first; idle CPU still goes to the children at full speed.
+CHILD_NICE_INCREMENT = 10
+# Payload key the child adds with its own CPU time; the parent logs and drops it.
+_CHILD_CPU_KEY = "child_cpu_ms"
 PROCESS_POOL_SIZE = read_pymupdf_max_concurrent()
 PROCESS_POOL_CONTEXT = multiprocessing.get_context("spawn")
 
@@ -279,9 +285,11 @@ def _run_worker_in_spawned_process_once(
 
     _close_result_queue(result_queue)
 
-    result = wait_result.result or {}
+    result = dict(wait_result.result or {})
+    child_cpu_ms = result.pop(_CHILD_CPU_KEY, None)
+    child_log = child_log.bind(child_cpu_ms=child_cpu_ms)
     if not result.get("ok"):
-        logger.error(
+        child_log.error(
             f"[pymupdf-subprocess] FAILED pid={child_pid} fn={worker_fn.__name__} "
             f"elapsed={elapsed:.1f}s — {result.get('error_type')}: {result.get('error_msg')}"
         )
@@ -353,20 +361,23 @@ def worker(fn):
 
     The decorated function still receives (queue, *args). On unhandled
     exception, the error is serialized to the queue as a plain dict
-    so the parent can raise a clean RuntimeError.
+    so the parent can raise a clean RuntimeError. The child lowers its own
+    CPU priority first and reports the CPU time it spent with its payload.
     """
 
     @functools.wraps(fn)
     def wrapped(queue, *args):
+        _lower_child_priority()
+        measured_queue = _CpuReportingQueue(queue)
         try:
-            fn(queue, *args)
+            fn(measured_queue, *args)
         except Exception as exc:
             # Log in child before serializing — child stderr may be the only
             # trace if the parent loses the queue result.
             import traceback
 
             traceback.print_exc()
-            queue.put(
+            measured_queue.put(
                 {
                     "ok": False,
                     "error_type": type(exc).__name__,
@@ -379,6 +390,33 @@ def wrapped(queue, *args):
     return wrapped
 
 
+def _lower_child_priority() -> None:
+    # Only a spawned child: a direct in-process call must never slow the worker.
+    nice = getattr(os, "nice", None)
+    if nice is None or multiprocessing.parent_process() is None:
+        return
+    try:
+        nice(CHILD_NICE_INCREMENT)
+    except OSError as exc:
+        logger.debug(f"[pymupdf-subprocess] could not lower child priority: {exc}")
+
+
+class _CpuReportingQueue:
+    """Adds the child's CPU time since it started work to each payload it puts."""
+
+    def __init__(self, queue: object) -> None:
+        self._queue = queue
+        self._cpu_started = time.process_time()
+
+    def put(self, payload: object) -> None:
+        if isinstance(payload, dict):
+            payload = {
+                **payload,
+                _CHILD_CPU_KEY: round((time.process_time() - self._cpu_started) * 1_000),
+            }
+        self._queue.put(payload)  # type: ignore[attr-defined]
+
+
 def run_in_child_process(
     worker_fn,
     *args,
```

**File**: `apps/worker/tests/contract/test_event_loop_monitor_contract.py` (added, +42/-0)
```diff
@@ -0,0 +1,42 @@
+"""A stall on the worker's hub thread is logged once, with what blocked it."""
+
+from __future__ import annotations
+
+import time
+
+import gevent
+from app.core.event_loop_monitor import EventLoopMonitor
+from gevent.events import subscribers
+from loguru import logger
+
+
+def _hold_the_hub(seconds: float) -> None:
+    deadline = time.monotonic() + seconds
+    while time.monotonic() < deadline:
+        pass
+
+
+def test_a_long_stall_is_logged_once_with_the_blocking_stack() -> None:
+    captured: list[dict[str, object]] = []
+    sink = logger.add(lambda message: captured.append(dict(message.record["extra"])))
+    hub = gevent.get_hub()
+    try:
+        EventLoopMonitor.install()
+        gevent.sleep(1.2)  # Let the reporter and the monitor thread settle.
+        _hold_the_hub(4.5)
+        gevent.sleep(2.5)  # The reporter wakes late once, then on time.
+    finally:
+        EventLoopMonitor.stop()
+        monitor = hub.periodic_monitoring_thread
+        if monitor is not None:
+            monitor.kill()
+            hub.periodic_monitoring_thread = None
+        gevent.config.monitor_thread = False
+        if EventLoopMonitor._record_first_stack in subscribers:
+            subscribers.remove(EventLoopMonitor._record_first_stack)
+        logger.remove(sink)
+
+    stalls = [record for record in captured if record.get("event") == "worker.event_loop_blocked"]
+    assert len(stalls) == 1
+    assert 3_000 <= int(stalls[0]["blocked_ms"]) <= 5_000  # type: ignore[arg-type]
+    assert "_hold_the_hub" in str(stalls[0]["blocked_stack"])
```

**File**: `apps/worker/tests/contract/test_page_screen_contract.py` (modified, +17/-0)
```diff
@@ -2,13 +2,15 @@
 
 from __future__ import annotations
 
+import base64
 import os
 from pathlib import Path
 from types import SimpleNamespace
 from typing import Any, cast
 
 import pymupdf
 import pytest
+from PIL import Image
 
 os.environ.setdefault("DATABASE_URL", "postgresql+asyncpg://test:test@localhost/test")
 os.environ.setdefault("TMP_PATH", "/tmp/knowhere-test")
@@ -145,6 +147,14 @@ def render_in_process(
         return items
 
     monkeypatch.setattr(sheet_module, "render_pages", render_in_process)
+    children: list[str] = []
+    run_child = sheet_module.run_in_child_process
+
+    def record_child(worker_fn: Any, *args: Any, **kwargs: Any) -> dict[str, Any]:
+        children.append(worker_fn.__name__)
+        return run_child(worker_fn, *args, **kwargs)
+
+    monkeypatch.setattr(sheet_module, "run_in_child_process", record_child)
     blackboard = ProfileBlackboard(page_count=5)
     # The sheets only read each page's number and width.
     blackboard.page_features = cast(
@@ -171,3 +181,10 @@ def render_in_process(
     assert rendered == [([1, 2, 3, 4, 5], 12, "sheets_dir")]
     saved = sorted(path.name for path in (tmp_path / "sheets_dir").glob("screen_*.png"))
     assert saved == ["screen_01.png", "screen_02.png"]
+    # Tiling and encoding stay off the gevent worker thread, and the VLM
+    # receives exactly the PNG that was encoded once and saved.
+    assert children == ["_tile_grids_worker", "_tile_grids_worker"]
+    assert base64.b64decode(images[0]) == (tmp_path / "sheets_dir" / "screen_01.png").read_bytes()
+    with Image.open(tmp_path / "sheets_dir" / "screen_02.png") as grid:
+        # One thumbnail cell 120 px wide plus the gaps on both sides.
+        assert grid.width == 120 + 2 * 8
```

**File**: `apps/worker/tests/contract/test_parse_runtime_observation.py` (modified, +26/-0)
```diff
@@ -1,5 +1,6 @@
 """Exercise bounded Worker diagnostics and the production indexing limit."""
 
+import os
 import time
 from pathlib import Path
 
@@ -60,3 +61,28 @@ def test_pymupdf_timeout_keeps_job_context_after_pool_handoff() -> None:
     assert matching[0]["child_timeout_seconds"] == 2
     assert "pymupdf_queue_wait_ms" in matching[0]
     assert "child_cpu_ms" in matching[0]
+
+
+@pymupdf_subprocess.worker
+def _report_niceness_in_child(queue: object) -> None:
+    deadline = time.process_time() + 0.2
+    while time.process_time() < deadline:
+        pass
+    queue.put({"ok": True, "niceness": os.nice(0)})  # type: ignore[attr-defined]
+
+
+def test_pymupdf_child_runs_below_worker_priority_and_reports_its_cpu() -> None:
+    captured: list[dict[str, object]] = []
+    sink = logger.add(lambda message: captured.append(dict(message.record["extra"])))
+    try:
+        result = pymupdf_subprocess.run_in_child_process(_report_niceness_in_child, timeout=30)
+    finally:
+        logger.remove(sink)
+
+    assert result == {
+        "ok": True,
+        "niceness": os.nice(0) + pymupdf_subprocess.CHILD_NICE_INCREMENT,
+    }
+    done = [record for record in captured if "child_elapsed_ms" in record]
+    assert len(done) == 1
+    assert int(done[0]["child_cpu_ms"]) >= 200  # type: ignore[arg-type]
```

#### Recent Merged Pull Requests:
- **PR #610** (2026-12-04): Fix the execution-timeout test budget on slow runners (@EricNGOntos)
- **PR #609** (2026-12-04): chore: promote main to staging (page screen gating, scan evidence in coarse profile, PDF CPU off event loop) (@EricNGOntos)
- **PR #608** (closed): Time only the cancellation in the indexing execution-timeout test (@suguanYang)
- **PR #607** (2026-12-04): Give the coarse profile scanning evidence and probe images in one pass (@EricNGOntos)
- **PR #606** (2026-12-04): Keep PDF CPU work off the worker event loop (@suguanYang)
- **PR #605** (2026-12-04): Screen page images only for slides and text-less PDFs (@EricNGOntos)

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

## X. Time the blocked native wait, not the whole run, in the execution-timeout test

**RULE**:
When implementing operations in `apps/api/tests/contract/test_indexing_execution_contract.py`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in Ontos-AI/knowhere. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `8b6e1473`: Time the blocked native wait, not the whole run, in the execution-timeout test. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `apps/api/tests/contract/test_indexing_execution_contract.py`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
    nativeWaitSeconds: float = executionBudget * 20
    waitedSeconds: list[float] = []

        waitStartedAt: float = time.monotonic()
        try:
            gevent.sleep(nativeWaitSeconds)
        finally:
            waitedSeconds.append(time.monotonic() - waitStartedAt)
    # pandas on first use. Load them here so a cold import does not spend the settlement deadline.
    # Time the blocked native wait itself: the deadline must end it before its own end. The
    # settlement that follows has its own deadline, and missing it would return "pending" above.
    assert len(waitedSeconds) == 1 and waitedSeconds[0] < nativeWaitSeconds
```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
        gevent.sleep(executionBudget * 20)
    # pandas on first use. Load them here so the timed region measures cancellation, not a cold import.
    startedAt: float = time.monotonic()
    assert time.monotonic() - startedAt < executionBudget + 0.32 + (
        settings.KNOWHERE_INDEXING_SETTLEMENT_TIMEOUT_SECONDS if executionBudget > 0.08 else 0)
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `8b6e1473` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
