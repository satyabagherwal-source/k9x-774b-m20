# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: tiangolo-fastapi-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "tiangolo-fastapi-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-21T23:18:23.467Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-tiangolo-fastapi-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [tiangolo-fastapi-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-21T23:18:23.467Z`  
> **Learning ID**: `LEARN-EVO-tiangolo-fastapi-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), B (Product Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), L (Deployment & Operations Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 51%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from tiangolo-fastapi-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/tiangolo-fastapi-learnings.md`  
> **Source**: github ([https://github.com/tiangolo/fastapi](https://github.com/tiangolo/fastapi))  
> **Source Version**: `2d6a8849`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-21T23:18:06.991Z  
> **Learning ID**: `learn-github-fastapi-fastapi`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): fastapi/fastapi

> **Canonical Artifact**: `07_PROJECT_LEARNING/tiangolo-fastapi-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/tiangolo/fastapi](https://github.com/tiangolo/fastapi))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-21T23:18:06.872Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `fastapi/fastapi`
- **Description**: FastAPI framework, high performance, easy to learn, fast to code, ready for production
- **Primary Language / Ecosystem**: Python
- **Discovered Manifests / Configurations**: pyproject.toml, README.md
- **Stars / Engagement**: 105622 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: pyproject.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `fastapi/concurrency.py`
```
from collections.abc import AsyncGenerator
from contextlib import AbstractAsyncContextManager, AbstractContextManager
from contextlib import asynccontextmanager as asynccontextmanager
from typing import TypeVar
from weakref import WeakKeyDictionary

import anyio.to_thread
from anyio import CancelScope, CapacityLimiter, Semaphore
from anyio.lowlevel import RunVar, checkpoint_if_cancelled
from starlette.concurrency import iterate_in_threadpool as iterate_in_threadpool  # noqa
from starlette.concurrency import run_in_threadpool as run_in_threadpool  # noqa
from starlette.concurrency import (  # noqa
    run_until_first_complete as run_until_first_complete,
)

_T = TypeVar("_T")


# TODO: When removing the `from __future__ import annotations` workaround in
# _get_parameter_limit(), remove _ConcurrencyKey and _owner too. We can then
# use _DependencyConcurrency itself as the semaphore key again.
class _ConcurrencyKey:
    """Shared by copies of a single Depends declaration."""


# Weak keys release semaphore bookkeeping when the declaration is collected.
_dependency_semaphores: RunVar[WeakKeyDictionary[_ConcurrencyKey, Semaphore]] = RunVar(
    "fastapi_dependency_semaphores"
)


@asynccontextmanager
async def contextmanager_in_threadpool(
    cm: AbstractContextManager[_T],
) -> AsyncGenerator[_T, None]:
    # blocking __exit__ from running waiting on a free thread
    # can create race conditions/deadlocks if the context manager itself
    # has its own internal pool (e.g. a database connection pool)
    # to avoid this we let __exit__ run without a capacity limit
    # since we're creating a new limiter for each call, any non-zero limit
    # works (1 is arbitrary)
    exit_limiter = CapacityLimiter(1)
    # AnyIO cancellation waits for a running worker, but not for worker capacity.
    # Only call __exit__ after __enter__ has succeeded.
    value = await run_in_threadpool(cm.__enter__)
    try:
        yield value
    except BaseException as e:
        with CancelScope(shield=True):
            ok = bool(
                await anyio.to_thread.run_sync(
                    cm.__exit__, type(e), e, e.__traceback__, limiter=exit_limiter
                )
            )
        if not ok:
            raise
    else:
        with CancelScope(shield=True):
            await anyio.to_thread.run_sync(
                cm.__exit__, None, None, None, limiter=exit_limiter
            )


@asynccontextmanager
async def _asynccontextmanager_with_shielded_exit(
    cm: AbstractAsyncContextManager[_T], cleanup_scope: CancelScope
) -> AsyncGenerator[_T, None]:
    # The shared scope was entered before the dependency, so exiting a scope
    # opened by the dependency still follows LIFO order.
    was_shielded = cleanup_scope.shield
    try:
        async with cm as value:
            try:
                yield value
            finally:
                cleanup_scope.shield = True
    finally:
        cleanup_scope.shield = was_shielded
    # A task group can suppress cancellation while its parent is shielded.
    await checkpoint_if_cancelled()


class _DependencyConcurrency:
    _owner: object = None

    def __init__(self, max_concurrency: int) -> None:
        self.max_concurrency = max_concurrency
        self._key = _ConcurrencyKey()

    def get_semaphore(self) -> Semaphore:
        semaphores = _dependency_semaphores.get(None)
        if semaphores is None:
            semaphores = WeakKeyDictionary()
            _dependency_semaphores.set(semaphores)

        semaphore = semaphores.get(self._key)
        if semaphore is None:
            semaphore = semaphores[self._key] = Semaphore(self.max_concurrency)
        return semaphore


@asynccontextmanager
async def _contextmanager_with_concurrency_limit(
    cm: AbstractAsyncContextManager[_T], limit: _DependencyConcurrency
) -> AsyncGenerator[_T, None]:
    # Keep the limit alive through cleanup, even for a temporary override.
    async with limit.get_semaphore():
        # The wrapped generator handles cancellation-safe cleanup. Do not open
        # a cancel scope here: the dependency may own scopes that must exit first.
        async with cm as value:
            yield value

```

### Core Architecture Module: `fastapi/dependencies/utils.py`
```
import dataclasses
import inspect
import sys
from collections.abc import (
    AsyncGenerator,
    AsyncIterable,
    AsyncIterator,
    Callable,
    Generator,
    Iterable,
    Iterator,
    Mapping,
    Sequence,
)
from contextlib import (
    AbstractAsyncContextManager,
    AbstractContextManager,
    AsyncExitStack,
    contextmanager,
)
from copy import copy, deepcopy
from dataclasses import dataclass
from functools import partial
from typing import (
    Annotated,
    Any,
    ForwardRef,
    Literal,
    Union,
    cast,
    get_args,
    get_origin,
)
from weakref import WeakValueDictionary

from anyio import CancelScope
from fastapi import params
from fastapi._compat import (
    ModelField,
    RequiredParam,
    Undefined,
    copy_field_info,
    create_body_model,
    evaluate_forwardref,
    field_annotation_is_scalar,
    field_annotation_is_scalar_sequence,
    field_annotation_is_sequence,
    get_cached_model_fields,
    get_missing_field_error,
    is_bytes_or_nonable_bytes_annotation,
    is_bytes_sequence_annotation,
    is_scalar_field,
    is_uploadfile_or_nonable_uploadfile_annotation,
    is_uploadfile_sequence_annotation,
    lenient_issubclass,
    sequence_types,
    serialize_sequence_value,
    value_is_sequence,
)
from fastapi.background import BackgroundTasks
from fastapi.concurrency import (
    _asynccontextmanager_with_shielded_exit,
    _contextmanager_with_concurrency_limit,
    _DependencyConcurrency,
    asynccontextmanager,
    contextmanager_in_threadpool,
)
from fastapi.dependencies.models import (
    Dependant,
    _get_cache_key,
    _get_computed_scope,
    _get_oauth_scopes,
    _is_async_gen_callable,
    _is_coroutine_callable,
    _is_gen_callable,
    _UsesScopesCache,
)
from fastapi.exceptions import DependencyScopeError
from fastapi.logger import logger
from fastapi.security.oauth2 import SecurityScopes
from fastapi.types import DependencyCacheKey, UnionType
from fastapi.utils import create_model_field, get_path_param_names
from pydantic import (
    AliasChoices,
    AliasPath,
    BaseModel,
    BeforeValidator,
    ConfigDict,
    GetJsonSchemaHandler,
    GetPydanticSchema,
    Json,
    Tag,
)
from pydantic.fields import FieldInfo
from pydantic_core import CoreSchema
from starlette.background import BackgroundTasks as StarletteBackgroundTasks
from starlette.concurrency import run_in_threadpool
from starlette.datastructures import (
    FormData,
    Headers,
    ImmutableMultiDict,
    QueryParams,
    UploadFile,
)
from starlette.requests import HTTPConnection, Request
from starlette.responses import Response
from starlette.websockets import WebSocket
from typing_inspection.typing_objects import is_typealiastype

_FASTAPI_SCOPE_KEY = "fastapi"
_LIFESPAN_DEPENDENCIES_KEY = "lifespan_dependencies"

multipart_not_installed_error = (
    'Form data requires "python-multipart" to be installed. \n'
    'You can install "python-multipart" with: \n\n'
    "pip install python-multipart\n"
)
multipart_incorrect_install_error = (
    'Form data requires "python-multipart" to be installed. '
    'It seems you installed "multipart" instead. \n'
    'You can remove "multipart" with: \n\n'
    "pip uninstall multipart\n\n"
    'And then install "python-multipart" with: \n\n'
    "pip install python-multipart\n"
)


def ensure_multipart_is_installed() -> None:
    try:
        from python_multipart import __version__

        # Import an attribute that can be mocked/deleted in testing
        assert __version__ > "0.0.12"
    except (ImportError, AssertionError):
        try:
            # __version__ is available in both multiparts, and can be mocked
            from multipart import (  # type: ignore[no-redef,import-untyped]
                __version__,  # noqa: F401
            )

            try:
                # parse_options_header is only available in the right multipart
                from multipart.multipart import (  # type: ignore[import-untyped]
                    parse_options_header,  # noqa: F401
                )
            except ImportError:
                logger.error(multipart_incorrect_install_error)
                raise RuntimeError(multipart_incorrect_install_error) from None
        except ImportError:
            logger.error(multipart_not_installed_error)
            raise RuntimeError(multipart_not_installed_error) from None


def _get_annotated_info(
    annotation: Any,
) -> tuple[Any, FieldInfo | params.Depends | None]:
    if get_origin(annotation) is Annotated:
        annotation, *metadata = get_args(annotation)
        for item in reversed(metadata):
            if isinstance(item, (params.Param, params.Body, params.Depends)):
                return annotation, item
    return annotation, None


def _resolve_depends(depends: params.Depends, annotation: Any) -> params.Depends:
    if depends.dependency is None:
        return dataclasses.replace(depends, dependency=annotation)
    return depends


def get_parameterless_sub_dependant(
    *, depends: params.Dependency, path: str
) -> Dependant:
    if not isinstance(depends, params.Depends):
        annotation = depends.__value__ if is_typealiastype(depends) else depends
        type_annotation, marker = _get_annotated_info(annotation)
        if not isinstance(marker, params.Depends):
            raise TypeError(
                "Items in `dependencies` must be Depends() or Annotated types with Depends()."
            )
        depends = _resolve_depends(marker, type_annotation)
    assert callable(depends.dependency), (
        "A parameter-less dependency must have a callable dependency"
    )
    own_oauth_scopes: list[str] = []
    if isinstance(depends, params.Security) and depends.scopes:
        own_oauth_scopes.extend(depends.scopes)
    return get_dependant(
        path=path,
        call=depends.dependency,
        use_cache=depends.use_cache,
        scope=depends.scope,
        concurrency=depends._concurrency,
        own_oauth_scopes=own_oauth_scopes,
    )


def _get_flat_body_params(dependant: Dependant) -> list[ModelField]:
    body_params: list[ModelField] = []
    dependants = [dependant]
    while dependants:
        current_dependant = dependants.pop()
        body_params.extend(current_dependant.body_params)
        dependants.extend(reversed(current_dependant.dependencies))
    return body_params


def _get_model_type(annotation: Any) -> type[BaseModel] | None:
    if get_origin(annotation) in (Union, UnionType):
        args = get_args(annotation)
        if len(args) == 2 and type(None) in args:
            annotation = next(arg for arg in args if arg is not type(None))
    if lenient_issubclass(annotation, BaseModel):
        return annotation
    return None


def _get_param_model(field: ModelField) -> type[BaseModel] | None:
    annotation = field.field_info.annotation
    if isinstance(field.field_info, (params.Query, params.Header, params.Cookie)):
        annotation = _get_model_type(annotation)
    if lenient_issubclass(annotation, BaseModel) and not _is_json_field(field):
        return annotation
    return None


def _get_flat_fields_from_params(fields: Sequence[ModelField]) -> list[ModelField]:
    flat_fields: list[ModelField] = []
    for field in fields:
        if (model := _get_param_model(field)) is not None:
            flat_fields.extend(get_cached_model_fields(model))
        else:
            flat_fields.append(field)
    return flat_fields


def get_flat_params(dependant: Dependant) -> list[ModelField]:
    path_params: list[ModelField] = []
    query_params: list[ModelField] = []
    header_params: list[ModelField] = []
    cookie_params: list[ModelField] = []
    visited: list[DependencyCacheKey] = []
    uses_scopes_cache: _UsesScopesCache = {}
    dependants = [dependant]
    while dependants:
        current_dependant = dependants.pop()
        cache_key = _get_cache_key(
            dependant=current_dependant,
            uses_scopes_cache=uses_scopes_cache,
        )
        if cache_key in visited:
            continue
        visited.append(cache_key)
        path_params.extend(current_dependant.path_params)
        query_params.extend(current_dependant.query_params)
        header_params.extend(current_dependant.header_params)
        cookie_params.extend(current_dependant.cookie_params)
        dependants.extend(reversed(current_dependant.dependencies))
    path_params = _get_flat_fields_from_params(path_params)
    query_params = _get_flat_fields_from_params(query_params)
    header_params = _get_flat_fields_from_params(header_params)
    cookie_params = _get_flat_fields_from_params(cookie_params)
    return path_params + query_params + header_params + cookie_params


def _get_signature(call: Callable[..., Any]) -> inspect.Signature:
    try:
        signature = inspect.signature(call, eval_str=True)
    except NameError:
        # Handle type annotations with if TYPE_CHECKING, not used by FastAPI
        # e.g. dependency return types
        if sys.version_info >= (3, 14):
            from annotationlib import Format

            signature = inspect.signature(call, annotation_format=Format.FORWARDREF)
        else:
            signature = inspect.signature(call)
    return signature


def get_typed_signature(call: Callable[..., Any]) -> inspect.Signature:
    signature = _get_signature(call)
    unwrapped = inspect.unwrap(call)
    globalns = getattr(unwrapped, "__globals__", {})
    typed_params = [
        inspect.Parameter(
            name=param.name,
            kind=param.kind,
            default=param.default,
            annotation=get_typed_annotation(param.annotation, globalns),
        )
        for param in signature.parameters.values()
    ]
    typed_signature = inspect.Signature(typed_params)
    return typed_signature


def get_typed_annotation(annotation: Any, globalns: dict[str, Any]) -> Any:
    if isinstance(annotation, str):
        annotation = ForwardRef(annotation)
        annotation = ev
```

### Core Architecture Module: `fastapi/openapi/utils.py`
```
import copy
import http.client
import inspect
import warnings
from collections.abc import Sequence
from dataclasses import dataclass, field
from typing import Any, Literal, cast

from fastapi import routing
from fastapi._compat import (
    ModelField,
    get_definitions,
    get_flat_models_from_fields,
    get_model_name_map,
    get_schema_from_model_field,
    lenient_issubclass,
)
from fastapi.datastructures import DefaultPlaceholder, _Unset
from fastapi.dependencies.models import (
    Dependant,
    _get_cache_key,
    _get_oauth_scopes,
    _get_security_scheme,
    _is_security_scheme,
    _UsesScopesCache,
)
from fastapi.dependencies.utils import (
    _get_flat_fields_from_params,
    _get_param_aliases,
    _get_param_model,
    get_flat_params,
)
from fastapi.encoders import jsonable_encoder
from fastapi.exceptions import FastAPIDeprecationWarning
from fastapi.openapi.constants import METHODS_WITH_BODY, REF_PREFIX
from fastapi.openapi.models import OpenAPI
from fastapi.params import Body, ParamTypes
from fastapi.responses import Response
from fastapi.sse import _SSE_EVENT_SCHEMA
from fastapi.types import DependencyCacheKey, ModelNameMap
from fastapi.utils import (
    deep_dict_update,
    generate_operation_id_for_path,
    is_body_allowed_for_status_code,
)
from starlette.responses import JSONResponse
from starlette.routing import BaseRoute

validation_error_definition = {
    "title": "ValidationError",
    "type": "object",
    "properties": {
        "loc": {
            "title": "Location",
            "type": "array",
            "items": {"anyOf": [{"type": "string"}, {"type": "integer"}]},
        },
        "msg": {"title": "Message", "type": "string"},
        "type": {"title": "Error Type", "type": "string"},
        "input": {"title": "Input"},
        "ctx": {"title": "Context", "type": "object"},
    },
    "required": ["loc", "msg", "type"],
}

validation_error_response_definition = {
    "title": "HTTPValidationError",
    "type": "object",
    "properties": {
        "detail": {
            "title": "Detail",
            "type": "array",
            "items": {"$ref": REF_PREFIX + "ValidationError"},
        }
    },
}

status_code_ranges: dict[str, str] = {
    "1XX": "Information",
    "2XX": "Success",
    "3XX": "Redirection",
    "4XX": "Client Error",
    "5XX": "Server Error",
    "DEFAULT": "Default Response",
}


@dataclass
class _OpenAPIDependencyData:
    path_params: list[ModelField] = field(default_factory=list)
    query_params: list[ModelField] = field(default_factory=list)
    header_params: list[ModelField] = field(default_factory=list)
    cookie_params: list[ModelField] = field(default_factory=list)
    security_dependencies: list[tuple[Dependant, list[str]]] = field(
        default_factory=list
    )


def _get_openapi_dependency_data(dependant: Dependant) -> _OpenAPIDependencyData:
    dependency_data = _OpenAPIDependencyData()
    visited: list[DependencyCacheKey] = []
    uses_scopes_cache: _UsesScopesCache = {}
    dependants: list[tuple[Dependant, list[str], bool]] = [(dependant, [], True)]
    while dependants:
        current_dependant, parent_oauth_scopes, is_root = dependants.pop()
        cache_key = _get_cache_key(
            dependant=current_dependant,
            uses_scopes_cache=uses_scopes_cache,
        )
        if cache_key in visited:
            continue
        visited.append(cache_key)
        dependency_data.path_params.extend(current_dependant.path_params)
        dependency_data.query_params.extend(current_dependant.query_params)
        dependency_data.header_params.extend(current_dependant.header_params)
        dependency_data.cookie_params.extend(current_dependant.cookie_params)
        oauth_scopes = parent_oauth_scopes.copy()
        for scope in _get_oauth_scopes(dependant=current_dependant):
            if scope not in oauth_scopes:
                oauth_scopes.append(scope)
        if not is_root and _is_security_scheme(dependant=current_dependant):
            dependency_data.security_dependencies.append(
                (current_dependant, oauth_scopes)
            )
        dependants.extend(
            (sub_dependant, oauth_scopes, False)
            for sub_dependant in reversed(current_dependant.dependencies)
        )
    return dependency_data


def _get_openapi_security_definitions(
    security_dependencies: list[tuple[Dependant, list[str]]],
) -> tuple[dict[str, Any], list[dict[str, Any]]]:
    security_definitions = {}
    # Use a dict to merge scopes for same security scheme
    operation_security_dict: dict[str, list[str]] = {}
    for security_dependency, oauth_scopes in security_dependencies:
        security_scheme = _get_security_scheme(dependant=security_dependency)
        security_definition = jsonable_encoder(
            security_scheme.model,
            by_alias=True,
            exclude_none=True,
        )
        security_name = security_scheme.scheme_name
        security_definitions[security_name] = security_definition
        # Merge scopes for the same security scheme
        if security_name not in operation_security_dict:
            operation_security_dict[security_name] = []
        for scope in oauth_scopes:
            if scope not in operation_security_dict[security_name]:
                operation_security_dict[security_name].append(scope)
    operation_security = [
        {name: scopes} for name, scopes in operation_security_dict.items()
    ]
    return security_definitions, operation_security


def _get_openapi_operation_parameters(
    *,
    dependency_data: _OpenAPIDependencyData,
    model_name_map: ModelNameMap,
    field_mapping: dict[
        tuple[ModelField, Literal["validation", "serialization"]], dict[str, Any]
    ],
    separate_input_output_schemas: bool = True,
) -> list[dict[str, Any]]:
    parameters = []
    parameter_groups = [
        (ParamTypes.path, dependency_data.path_params),
        (ParamTypes.query, dependency_data.query_params),
        (ParamTypes.header, dependency_data.header_params),
        (ParamTypes.cookie, dependency_data.cookie_params),
    ]
    for param_type, param_group in parameter_groups:
        for parent in param_group:
            if not getattr(parent.field_info, "include_in_schema", True):
                continue
            model = _get_param_model(parent)
            optional_model = (
                model is not None
                and parent.field_info.annotation is not model
                and not parent.field_info.is_required()
            )
            for param in _get_flat_fields_from_params([parent]):
                field_info = param.field_info
                convert_underscores = param_type == ParamTypes.header and getattr(
                    field_info,
                    "convert_underscores",
                    getattr(parent.field_info, "convert_underscores", True),
                )
                alias, name = _get_param_aliases(
                    param, convert_underscores=convert_underscores
                )[0]
                param_schema = get_schema_from_model_field(
                    field=param,
                    model_name_map=model_name_map,
                    field_mapping=field_mapping,
                    separate_input_output_schemas=separate_input_output_schemas,
                    field_alias=alias,
                )

                parameter = {
                    "name": name,
                    "in": param_type.value,
                    "required": param.field_info.is_required() and not optional_model,
                    "schema": param_schema,
                }
                if field_info.description:
                    parameter["description"] = field_info.description
                openapi_examples = getattr(field_info, "openapi_examples", None)
                example = getattr(field_info, "example", None)
                if openapi_examples:
                    parameter["examples"] = jsonable_encoder(openapi_examples)
                elif example is not _Unset:
                    parameter["example"] = jsonable_encoder(example)
                if getattr(field_info, "deprecated", None):
                    parameter["deprecated"] = True
                parameters.append(parameter)
    return parameters


def get_openapi_operation_request_body(
    *,
    body_field: ModelField | None,
    model_name_map: ModelNameMap,
    field_mapping: dict[
        tuple[ModelField, Literal["validation", "serialization"]], dict[str, Any]
    ],
    separate_input_output_schemas: bool = True,
) -> dict[str, Any] | None:
    if not body_field:
        return None
    assert isinstance(body_field, ModelField)
    body_schema = get_schema_from_model_field(
        field=body_field,
        model_name_map=model_name_map,
        field_mapping=field_mapping,
        separate_input_output_schemas=separate_input_output_schemas,
    )
    field_info = cast(Body, body_field.field_info)
    request_media_type = field_info.media_type
    required = body_field.field_info.is_required()
    request_body_oai: dict[str, Any] = {}
    if required:
        request_body_oai["required"] = required
    request_media_content: dict[str, Any] = {"schema": body_schema}
    if field_info.openapi_examples:
        request_media_content["examples"] = jsonable_encoder(
            field_info.openapi_examples
        )
    elif field_info.example is not _Unset:
        request_media_content["example"] = jsonable_encoder(field_info.example)
    request_body_oai["content"] = {request_media_type: request_media_content}
    return request_body_oai


def generate_operation_id(
    *, route: routing._APIRouteLike, method: str
) -> str:  # pragma: nocover
    warnings.warn(
        message="fastapi.openapi.utils.generate_operation_id() was deprecated, "
        "it is not used internally, and will be removed soon",
        category=FastAPIDeprecationWarning,
        stacklevel=2,
    )
    if route.operation_
```

### Core Architecture Module: `fastapi/security/utils.py`
```
def get_authorization_scheme_param(
    authorization_header_value: str | None,
) -> tuple[str, str]:
    if not authorization_header_value:
        return "", ""
    scheme, _, param = authorization_header_value.partition(" ")
    return scheme, param.strip()

```

### Core Architecture Module: `fastapi/utils.py`
```
import re
import warnings
from typing import (
    TYPE_CHECKING,
    Any,
    Literal,
)

import fastapi
from fastapi._compat import (
    ModelField,
    PydanticSchemaGenerationError,
    Undefined,
    annotation_is_pydantic_v1,
)
from fastapi.datastructures import DefaultPlaceholder, DefaultType
from fastapi.exceptions import FastAPIDeprecationWarning, PydanticV1NotSupportedError
from pydantic.fields import FieldInfo

from ._compat import v2

if TYPE_CHECKING:  # pragma: nocover
    from .routing import APIRoute


def is_body_allowed_for_status_code(status_code: int | str | None) -> bool:
    if status_code is None:
        return True
    # Ref: https://github.com/OAI/OpenAPI-Specification/blob/main/versions/3.1.0.md#patterned-fields-1
    if status_code in {
        "default",
        "1XX",
        "2XX",
        "3XX",
        "4XX",
        "5XX",
    }:
        return True
    current_status_code = int(status_code)
    return not (current_status_code < 200 or current_status_code in {204, 205, 304})


def get_path_param_names(path: str) -> set[str]:
    return set(re.findall("{(.*?)}", path))


_invalid_args_message = (
    "Invalid args for response field! Hint: "
    "check that {type_} is a valid Pydantic field type. "
    "If you are using a return type annotation that is not a valid Pydantic "
    "field (e.g. Union[Response, dict, None]) you can disable generating the "
    "response model from the type annotation with the path operation decorator "
    "parameter response_model=None. Read more: "
    "https://fastapi.tiangolo.com/tutorial/response-model/"
)


def create_model_field(
    name: str,
    type_: Any,
    default: Any | None = Undefined,
    field_info: FieldInfo | None = None,
    alias: str | None = None,
    mode: Literal["validation", "serialization"] = "validation",
) -> ModelField:
    if annotation_is_pydantic_v1(type_):
        raise PydanticV1NotSupportedError(
            "pydantic.v1 models are no longer supported by FastAPI."
            f" Please update the response model {type_!r}."
        )
    field_info = field_info or FieldInfo(annotation=type_, default=default, alias=alias)
    try:
        return v2.ModelField(mode=mode, name=name, field_info=field_info)
    except PydanticSchemaGenerationError:
        raise fastapi.exceptions.FastAPIError(
            _invalid_args_message.format(type_=type_)
        ) from None


def generate_operation_id_for_path(
    *, name: str, path: str, method: str
) -> str:  # pragma: nocover
    warnings.warn(
        message="fastapi.utils.generate_operation_id_for_path() was deprecated, "
        "it is not used internally, and will be removed soon",
        category=FastAPIDeprecationWarning,
        stacklevel=2,
    )
    operation_id = f"{name}{path}"
    operation_id = re.sub(r"\W", "_", operation_id)
    operation_id = f"{operation_id}_{method.lower()}"
    return operation_id


def generate_unique_id(route: "APIRoute") -> str:
    operation_id = f"{route.name}{route.path_format}"
    operation_id = re.sub(r"\W", "_", operation_id)
    assert route.methods
    operation_id = f"{operation_id}_{list(route.methods)[0].lower()}"
    return operation_id


def deep_dict_update(main_dict: dict[Any, Any], update_dict: dict[Any, Any]) -> None:
    for key, value in update_dict.items():
        if (
            key in main_dict
            and isinstance(main_dict[key], dict)
            and isinstance(value, dict)
        ):
            deep_dict_update(main_dict[key], value)
        elif (
            key in main_dict
            and isinstance(main_dict[key], list)
            and isinstance(update_dict[key], list)
        ):
            main_dict[key] = main_dict[key] + update_dict[key]
        else:
            main_dict[key] = value


def get_value_or_default(
    first_item: DefaultPlaceholder | DefaultType,
    *extra_items: DefaultPlaceholder | DefaultType,
) -> DefaultPlaceholder | DefaultType:
    """
    Pass items or `DefaultPlaceholder`s by descending priority.

    The first one to _not_ be a `DefaultPlaceholder` will be returned.

    Otherwise, the first item (a `DefaultPlaceholder`) will be returned.
    """
    items = (first_item,) + extra_items
    for item in items:
        if not isinstance(item, DefaultPlaceholder):
            return item
    return first_item

```

### Core Architecture Module: `scripts/doc_parsing_utils.py`
```
import re
from typing import TypedDict

CODE_INCLUDE_RE = re.compile(r"^\{\*\s*(\S+)\s*(.*)\*\}$")
CODE_INCLUDE_PLACEHOLDER = "<CODE_INCLUDE>"

HEADER_WITH_PERMALINK_RE = re.compile(r"^(#{1,6}) (.+?)(\s*\{\s*#.*\s*\})?\s*$")
HEADER_LINE_RE = re.compile(r"^(#{1,6}) (.+?)(?:\s*\{\s*(#.*)\s*\})?\s*$")

TIANGOLO_COM = "https://fastapi.tiangolo.com"
ASSETS_URL_PREFIXES = ("/img/", "/css/", "/js/")

MARKDOWN_LINK_RE = re.compile(
    r"(?<!\\)(?<!\!)"  # not an image ![...] and not escaped \[...]
    r"\[(?P<text>.*?)\]"  # link text (non-greedy)
    r"\("
    r"(?P<url>[^)\s]+)"  # url (no spaces and `)`)
    r'(?:\s+["\'](?P<title>.*?)["\'])?'  # optional title in "" or ''
    r"\)"
    r"(?:\{(?P<attrs>[^}]*)\})?"  # optional attributes in {}
)

HTML_LINK_RE = re.compile(r"<a\s+[^>]*>.*?</a>")
HTML_LINK_TEXT_RE = re.compile(r"<a\b([^>]*)>(.*?)</a>")
HTML_LINK_OPEN_TAG_RE = re.compile(r"<a\b([^>]*)>")
HTML_ATTR_RE = re.compile(r'(\w+)\s*=\s*([\'"])(.*?)\2')

CODE_BLOCK_LANG_RE = re.compile(r"^`{3,4}([\w-]*)", re.MULTILINE)

SLASHES_COMMENT_RE = re.compile(
    r"^(?P<code>.*?)(?P<comment>(?:(?<= )// .*)|(?:^// .*))?$"
)

HASH_COMMENT_RE = re.compile(r"^(?P<code>.*?)(?P<comment>(?:(?<= )# .*)|(?:^# .*))?$")


class CodeIncludeInfo(TypedDict):
    line_no: int
    line: str


class HeaderPermalinkInfo(TypedDict):
    line_no: int
    hashes: str
    title: str
    permalink: str


class MarkdownLinkInfo(TypedDict):
    line_no: int
    url: str
    text: str
    title: str | None
    attributes: str | None
    full_match: str


class HTMLLinkAttribute(TypedDict):
    name: str
    quote: str
    value: str


class HtmlLinkInfo(TypedDict):
    line_no: int
    full_tag: str
    attributes: list[HTMLLinkAttribute]
    text: str


class MultilineCodeBlockInfo(TypedDict):
    lang: str
    start_line_no: int
    content: list[str]


# Code includes
# --------------------------------------------------------------------------------------


def extract_code_includes(lines: list[str]) -> list[CodeIncludeInfo]:
    """
    Extract lines that contain code includes.

    Return list of CodeIncludeInfo, where each dict contains:
    - `line_no` - line number (1-based)
    - `line` - text of the line
    """

    includes: list[CodeIncludeInfo] = []
    for line_no, line in enumerate(lines, start=1):
        if CODE_INCLUDE_RE.match(line):
            includes.append(CodeIncludeInfo(line_no=line_no, line=line))
    return includes


def replace_code_includes_with_placeholders(text: list[str]) -> list[str]:
    """
    Replace code includes with placeholders.
    """

    modified_text = text.copy()
    includes = extract_code_includes(text)
    for include in includes:
        modified_text[include["line_no"] - 1] = CODE_INCLUDE_PLACEHOLDER
    return modified_text


def replace_placeholders_with_code_includes(
    text: list[str], original_includes: list[CodeIncludeInfo]
) -> list[str]:
    """
    Replace code includes placeholders with actual code includes from the original (English) document.
    Fail if the number of placeholders does not match the number of original includes.
    """

    code_include_lines = [
        line_no
        for line_no, line in enumerate(text)
        if line.strip() == CODE_INCLUDE_PLACEHOLDER
    ]

    if len(code_include_lines) != len(original_includes):
        raise ValueError(
            "Number of code include placeholders does not match the number of code includes "
            "in the original document "
            f"({len(code_include_lines)} vs {len(original_includes)})"
        )

    modified_text = text.copy()
    for i, line_no in enumerate(code_include_lines):
        modified_text[line_no] = original_includes[i]["line"]

    return modified_text


# Header permalinks
# --------------------------------------------------------------------------------------


def extract_header_permalinks(lines: list[str]) -> list[HeaderPermalinkInfo]:
    """
    Extract list of header permalinks from the given lines.

    Return list of HeaderPermalinkInfo, where each dict contains:
    - `line_no` - line number (1-based)
    - `hashes` - string of hashes representing header level (e.g., "###")
    - `permalink` - permalink string (e.g., "{#permalink}")
    """

    headers: list[HeaderPermalinkInfo] = []
    in_code_block3 = False
    in_code_block4 = False

    for line_no, line in enumerate(lines, start=1):
        if not (in_code_block3 or in_code_block4):
            if line.startswith("```"):
                count = len(line) - len(line.lstrip("`"))
                if count == 3:
                    in_code_block3 = True
                    continue
                elif count >= 4:
                    in_code_block4 = True
                    continue

            header_match = HEADER_WITH_PERMALINK_RE.match(line)
            if header_match:
                hashes, title, permalink = header_match.groups()
                headers.append(
                    HeaderPermalinkInfo(
                        hashes=hashes, line_no=line_no, permalink=permalink, title=title
                    )
                )

        elif in_code_block3:
            if line.startswith("```"):
                count = len(line) - len(line.lstrip("`"))
                if count == 3:
                    in_code_block3 = False
                    continue

        elif in_code_block4:
            if line.startswith("````"):
                count = len(line) - len(line.lstrip("`"))
                if count >= 4:
                    in_code_block4 = False
                    continue

    return headers


def remove_header_permalinks(lines: list[str]) -> list[str]:
    """
    Remove permalinks from headers in the given lines.
    """

    modified_lines: list[str] = []
    for line in lines:
        header_match = HEADER_WITH_PERMALINK_RE.match(line)
        if header_match:
            hashes, title, _permalink = header_match.groups()
            modified_line = f"{hashes} {title}"
            modified_lines.append(modified_line)
        else:
            modified_lines.append(line)
    return modified_lines


def replace_header_permalinks(
    text: list[str],
    header_permalinks: list[HeaderPermalinkInfo],
    original_header_permalinks: list[HeaderPermalinkInfo],
) -> list[str]:
    """
    Replace permalinks in the given text with the permalinks from the original document.

    Fail if the number or level of headers does not match the original.
    """

    modified_text: list[str] = text.copy()

    if len(header_permalinks) != len(original_header_permalinks):
        raise ValueError(
            "Number of headers with permalinks does not match the number in the "
            "original document "
            f"({len(header_permalinks)} vs {len(original_header_permalinks)})"
        )

    for header_no in range(len(header_permalinks)):
        header_info = header_permalinks[header_no]
        original_header_info = original_header_permalinks[header_no]

        if header_info["hashes"] != original_header_info["hashes"]:
            raise ValueError(
                "Header levels do not match between document and original document"
                f" (found {header_info['hashes']}, expected {original_header_info['hashes']})"
                f" for header №{header_no + 1} in line {header_info['line_no']}"
            )
        line_no = header_info["line_no"] - 1
        hashes = header_info["hashes"]
        title = header_info["title"]
        permalink = original_header_info["permalink"]
        modified_text[line_no] = f"{hashes} {title}{permalink}"

    return modified_text


# Markdown links
# --------------------------------------------------------------------------------------


def extract_markdown_links(lines: list[str]) -> list[MarkdownLinkInfo]:
    """
    Extract all markdown links from the given lines.

    Return list of MarkdownLinkInfo, where each dict contains:
    - `line_no` - line number (1-based)
    - `url` - link URL
    - `text` - link text
    - `title` - link title (if any)
    """

    links: list[MarkdownLinkInfo] = []
    for line_no, line in enumerate(lines, start=1):
        for m in MARKDOWN_LINK_RE.finditer(line):
            links.append(
                MarkdownLinkInfo(
                    line_no=line_no,
                    url=m.group("url"),
                    text=m.group("text"),
                    title=m.group("title"),
                    attributes=m.group("attrs"),
                    full_match=m.group(0),
                )
            )
    return links


def _add_lang_code_to_url(url: str, lang_code: str) -> str:
    if url.startswith(TIANGOLO_COM):
        rel_url = url[len(TIANGOLO_COM) :]
        if not rel_url.startswith(ASSETS_URL_PREFIXES):
            url = url.replace(TIANGOLO_COM, f"{TIANGOLO_COM}/{lang_code}")
    return url


def _construct_markdown_link(
    url: str,
    text: str,
    title: str | None,
    attributes: str | None,
    lang_code: str,
) -> str:
    """
    Construct a markdown link, adjusting the URL for the given language code if needed.
    """
    url = _add_lang_code_to_url(url, lang_code)

    if title:
        link = f'[{text}]({url} "{title}")'
    else:
        link = f"[{text}]({url})"

    if attributes:
        link += f"{{{attributes}}}"

    return link


def replace_markdown_links(
    text: list[str],
    links: list[MarkdownLinkInfo],
    original_links: list[MarkdownLinkInfo],
    lang_code: str,
) -> list[str]:
    """
    Replace markdown links in the given text with the original links.

    Fail if the number of links does not match the original.
    """

    if len(links) != len(original_links):
        raise ValueError(
            "Number of markdown links does not match the number in the "
            "original document "
            f"({len(links)} vs {len(original_links)})"
        )

    modified_text = text.copy()
    for i, link_info in enumerate(links):
        link_text = link_info["text"]
```

### Core Architecture Module: `fastapi/__init__.py`
```
"""FastAPI framework, high performance, easy to learn, fast to code, ready for production"""

__version__ = "0.168.4"

from starlette import status as status

from .applications import FastAPI as FastAPI
from .background import BackgroundTasks as BackgroundTasks
from .datastructures import UploadFile as UploadFile
from .exceptions import HTTPException as HTTPException
from .exceptions import WebSocketException as WebSocketException
from .param_functions import Body as Body
from .param_functions import Cookie as Cookie
from .param_functions import Depends as Depends
from .param_functions import File as File
from .param_functions import Form as Form
from .param_functions import Header as Header
from .param_functions import Path as Path
from .param_functions import Query as Query
from .param_functions import Security as Security
from .requests import Request as Request
from .responses import Response as Response
from .routing import APIRouter as APIRouter
from .websockets import WebSocket as WebSocket
from .websockets import WebSocketDisconnect as WebSocketDisconnect

```

### Core Architecture Module: `fastapi/__main__.py`
```
from fastapi.cli import main

main()

```

### Core Architecture Module: `fastapi/_body_limit.py`
```
from fastapi.exception_handlers import http_exception_handler
from starlette.exceptions import HTTPException
from starlette.middleware import body_limit
from starlette.middleware.body_limit import (
    MAX_BODY_SIZE_SCOPE_KEY,
    RequestBodyLimitMiddleware,
)
from starlette.requests import Request
from starlette.types import ASGIApp, Message, Receive, Scope, Send

# Starlette has no public exception types for these two middleware signals.
# Unknown exceptions must keep their normal handling.
_response_sent = getattr(body_limit, "_RequestBodyLimitResponseSent", ())
_body_limit_errors = tuple(
    cls
    for cls in (getattr(body_limit, "_RequestBodyTooLarge", None), _response_sent)
    if cls
)


def validate_max_body_size(max_body_size: int | None) -> None:
    if max_body_size is None:
        return
    if (
        isinstance(max_body_size, bool)
        or not isinstance(max_body_size, int)
        or max_body_size < 0
    ):
        raise ValueError("max_body_size must be a non-negative integer or None")


def get_body_size_limit(*limits: int | None) -> int | None:
    for limit in limits:
        if limit is not None:
            return limit
    return None


def get_body_limit_error(exc: Exception) -> Exception | None:
    if isinstance(exc, ExceptionGroup):
        # Middleware can read the body and start the response in concurrent tasks.
        # Only unwrap a group if every error belongs to the body limiter.
        _, other = exc.split(_body_limit_errors)
        if other is not None:
            return None
        # If Starlette already sent the 413, let it finish that response.
        exc = exc.subgroup(_response_sent) or exc
        while isinstance(exc, ExceptionGroup):
            exc = exc.exceptions[0]
    return exc if isinstance(exc, _body_limit_errors) else None


def wrap_app_with_body_limit(app: ASGIApp, max_body_size: int | None) -> ASGIApp:
    if max_body_size is None:
        return app
    return RequestBodyLimitMiddleware(
        _BodyLimitExceptionMiddleware(app), max_body_size=max_body_size
    )


class _BodyLimitExceptionMiddleware:
    def __init__(self, app: ASGIApp) -> None:
        self.app = app

    async def __call__(self, scope: Scope, receive: Receive, send: Send) -> None:
        try:
            await self.app(scope, receive, send)
        except ExceptionGroup as exc:
            if scope["type"] == "http" and (error := get_body_limit_error(exc)):
                raise error from exc
            raise


class AppBodyLimitMiddleware:
    def __init__(self, app: ASGIApp, max_body_size: int | None) -> None:
        self.app = wrap_app_with_body_limit(app, max_body_size)

    async def __call__(self, scope: Scope, receive: Receive, send: Send) -> None:
        if MAX_BODY_SIZE_SCOPE_KEY not in scope:
            await self.app(scope, receive, send)
            return

        # A mounted app shares the parent's byte counter. Starlette leaves
        # errors to the parent, but our ServerErrorMiddleware would send a 500
        # before they got there.
        started = False

        async def send_response(message: Message) -> None:
            nonlocal started
            if message["type"] == "http.response.start":
                started = True
            await send(message)

        try:
            await self.app(scope, receive, send_response)
        except Exception as exc:
            error = get_body_limit_error(exc)
            if started or not isinstance(error, HTTPException):
                raise
            response = await http_exception_handler(Request(scope, receive), error)
            await response(scope, receive, send)

```

### Core Architecture Module: `fastapi/_compat/__init__.py`
```
from .shared import PYDANTIC_VERSION_MINOR_TUPLE as PYDANTIC_VERSION_MINOR_TUPLE
from .shared import annotation_is_pydantic_v1 as annotation_is_pydantic_v1
from .shared import field_annotation_is_scalar as field_annotation_is_scalar
from .shared import (
    field_annotation_is_scalar_sequence as field_annotation_is_scalar_sequence,
)
from .shared import field_annotation_is_sequence as field_annotation_is_sequence
from .shared import (
    is_bytes_or_nonable_bytes_annotation as is_bytes_or_nonable_bytes_annotation,
)
from .shared import is_bytes_sequence_annotation as is_bytes_sequence_annotation
from .shared import is_pydantic_v1_model_instance as is_pydantic_v1_model_instance
from .shared import (
    is_uploadfile_or_nonable_uploadfile_annotation as is_uploadfile_or_nonable_uploadfile_annotation,
)
from .shared import (
    is_uploadfile_sequence_annotation as is_uploadfile_sequence_annotation,
)
from .shared import lenient_issubclass as lenient_issubclass
from .shared import sequence_types as sequence_types
from .shared import value_is_sequence as value_is_sequence
from .v2 import ModelField as ModelField
from .v2 import PydanticSchemaGenerationError as PydanticSchemaGenerationError
from .v2 import RequiredParam as RequiredParam
from .v2 import Undefined as Undefined
from .v2 import Url as Url
from .v2 import copy_field_info as copy_field_info
from .v2 import create_body_model as create_body_model
from .v2 import evaluate_forwardref as evaluate_forwardref
from .v2 import get_cached_model_fields as get_cached_model_fields
from .v2 import get_definitions as get_definitions
from .v2 import get_flat_models_from_fields as get_flat_models_from_fields
from .v2 import get_missing_field_error as get_missing_field_error
from .v2 import get_model_name_map as get_model_name_map
from .v2 import get_schema_from_model_field as get_schema_from_model_field
from .v2 import is_scalar_field as is_scalar_field
from .v2 import serialize_sequence_value as serialize_sequence_value
from .v2 import (
    with_info_plain_validator_function as with_info_plain_validator_function,
)

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #16990** (2026-12-21): **🐛 Exclude route caches from `repr()` and equality for included routers**
  *Symptoms*: 🐛 Exclude route caches from `repr()` and equality for included routers  ## AI Disclaimer  Made with the help of AI, using Codex with `gpt-6.3-astra`, manually reviewed.
  **Post-Mortem & Fix Analysis**:
  > <!-- __CODSPEED_PERFORMANCE_REPORT_COMMENT__ --> ## Merging this PR will **not alter performance** <kbd><b>NEW</b></kbd> <sub>This report is also available as an interactive artifact: <a href="https://github.com/fastapi/fastapi/pull/16990/artifacts/1">open it in the Artifacts tab</a> (turn on <a href="https://docs.github.com/en/pull-requests/reference/pull-request-artifacts">Pull Request Artifacts</a> first).</sub>   <details> <summary><b>1 warning</b></summary>  > :warning: **20 benchmarks are dominated by system calls** > > System calls cannot be simulated consistently and are left out of the measure. The reported value understates the real cost. Switch to the Walltime instrument to measure them. > > [Learn more about system calls](https://codspeed.io/docs/instruments/cpu?utm_source=github&utm_medium=comment-v2&utm_content=significant_sys_time#system-calls) > > [See affected benchmarks](https://app.codspeed.io/fastapi/fastapi/branches/codex%2Fexclude-included-router-caches?q=has%3Asi

- **Issue #16974** (2026-12-17): **🐛 Fix `Depends(max_concurrency=...)` with postponed annotations**
  *Symptoms*: 🐛 Fix `Depends(max_concurrency=...)` with postponed annotations  ## AI Disclaimer  Made with the help of AI, using Codex with `gpt-6.3-astra`, manually reviewed.
  **Post-Mortem & Fix Analysis**:
  > <!-- __CODSPEED_PERFORMANCE_REPORT_COMMENT__ --> ## Merging this PR will **not alter performance** <kbd><b>NEW</b></kbd> <sub>This report is also available as an interactive artifact: <a href="https://github.com/fastapi/fastapi/pull/16974/artifacts/1">open it in the Artifacts tab</a> (turn on <a href="https://docs.github.com/en/pull-requests/reference/pull-request-artifacts">Pull Request Artifacts</a> first).</sub>   <details> <summary><b>1 warning</b></summary>  > :warning: **20 benchmarks are dominated by system calls** > > System calls cannot be simulated consistently and are left out of the measure. The reported value understates the real cost. Switch to the Walltime instrument to measure them. > > [Learn more about system calls](https://codspeed.io/docs/instruments/cpu?utm_source=github&utm_medium=comment-v2&utm_content=significant_sys_time#system-calls) > > [See affected benchmarks](https://app.codspeed.io/fastapi/fastapi/branches/codex%2Ffix-dependency-concurrency-annotations?q=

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

### Incident Patch 1: `e9e8f83c` (2026-12-17)
**Commit Message**: 🐛 Fix `Depends(max_concurrency=...)` with postponed annotations (#16974)

**File**: `fastapi/concurrency.py` (modified, +20/-8)
```diff
@@ -15,10 +15,18 @@
 
 _T = TypeVar("_T")
 
-# Weak keys release semaphore bookkeeping when its declaration is collected.
-_dependency_semaphores: RunVar[
-    WeakKeyDictionary["_DependencyConcurrency", Semaphore]
-] = RunVar("fastapi_dependency_semaphores")
+
+# TODO: When removing the `from __future__ import annotations` workaround in
+# _get_parameter_limit(), remove _ConcurrencyKey and _owner too. We can then
+# use _DependencyConcurrency itself as the semaphore key again.
+class _ConcurrencyKey:
+    """Shared by copies of a single Depends declaration."""
+
+
+# Weak keys release semaphore bookkeeping when the declaration is collected.
+_dependency_semaphores: RunVar[WeakKeyDictionary[_ConcurrencyKey, Semaphore]] = RunVar(
+    "fastapi_dependency_semaphores"
+)
 
 
 @asynccontextmanager
@@ -73,26 +81,30 @@ async def _asynccontextmanager_with_shielded_exit(
 
 
 class _DependencyConcurrency:
+    _owner: object = None
+
     def __init__(self, max_concurrency: int) -> None:
         self.max_concurrency = max_concurrency
+        self._key = _ConcurrencyKey()
 
     def get_semaphore(self) -> Semaphore:
         semaphores = _dependency_semaphores.get(None)
         if semaphores is None:
             semaphores = WeakKeyDictionary()
             _dependency_semaphores.set(semaphores)
 
-        semaphore = semaphores.get(self)
+        semaphore = semaphores.get(self._key)
         if semaphore is None:
-            semaphore = semaphores[self] = Semaphore(self.max_concurrency)
+            semaphore = semaphores[self._key] = Semaphore(self.max_concurrency)
         return semaphore
 
 
 @asynccontextmanager
 async def _contextmanager_with_concurrency_limit(
-    cm: AbstractAsyncContextManager[_T], semaphore: Semaphore
+    cm: AbstractAsyncContextManager[_T], limit: _DependencyConcurrency
 ) -> AsyncGenerator[_T, None]:
-    async with semaphore:
+    # Keep the limit alive through cleanup, even for a temporary override.
+    async with limit.get_semaphore():
         # The wrapped generator handles cancellation-safe cleanup. Do not open
         # a cancel scope here: the dependency may own scopes that must exit first.
         async with cm as value:
```

**File**: `fastapi/dependencies/utils.py` (modified, +56/-4)
```diff
@@ -31,6 +31,7 @@
     get_args,
     get_origin,
 )
+from weakref import WeakValueDictionary
 
 from anyio import CancelScope
 from fastapi import params
@@ -335,6 +336,56 @@ def get_stream_item_type(annotation: Any) -> Any | None:
     return None
 
 
+# With `from __future__ import annotations`, inspecting the same parameter
+# twice can create two inline Depends() objects and split its concurrency limit.
+# TODO: When we drop support for that import, recheck quoted annotations and
+# the Python 3.14+ FORWARDREF fallback before removing this cache and its helpers.
+_parameter_limits: WeakValueDictionary[
+    tuple[int, str, str | None, int], _DependencyConcurrency
+] = WeakValueDictionary()
+
+
+def _get_annotation_owner(call: Callable[..., Any]) -> Callable[..., Any]:
+    # Like inspect.signature, stop at a wrapper that defines its own signature.
+    call = inspect.unwrap(call, stop=lambda f: hasattr(f, "__signature__"))
+    if inspect.ismethod(call):
+        return call.__func__
+    if getattr(call, "__signature__", None) is not None:
+        return call
+    if isinstance(call, partial):
+        return _get_annotation_owner(call.func)
+    if inspect.isroutine(call):
+        return call
+    if inspect.isclass(call) and type(call).__call__ is type.__call__:
+        # Like inspect.signature, use the first constructor in the MRO.
+        for base in call.__mro__:
+            for name in ("__new__", "__init__"):
+                if name in vars(base):
+                    return _get_annotation_owner(getattr(base, name))
+    return _get_annotation_owner(type(call).__call__)
+
+
+def _get_parameter_limit(
+    *, call: Callable[..., Any], name: str, limit: _DependencyConcurrency
+) -> _DependencyConcurrency:
+    try:
+        annotation = inspect.signature(call).parameters[name].annotation
+    except NameError:
+        # On Python 3.14+ the FORWARDREF fallback also re-evaluates annotations.
+        annotation = None
+    else:
+        if not isinstance(annotation, str):
+            return limit
+
+    owner = _get_annotation_owner(call)
+    key = (id(owner), name, annotation, limit.max_concurrency)
+    # Keep the owner on the weakly held copy so its id stays valid without
+    # the cache key or a shared alias keeping the endpoint's app alive.
+    parameter_limit = copy(limit)
+    parameter_limit._owner = owner
+    return _parameter_limits.setdefault(key, parameter_limit)
+
+
 def get_dependant(
     *,
     path: str,
@@ -395,6 +446,9 @@ def get_dependant(
             if isinstance(param_details.depends, params.Security):
                 if param_details.depends.scopes:
                     sub_own_oauth_scopes = list(param_details.depends.scopes)
+            limit = param_details.depends._concurrency
+            if limit is not None and not isinstance(param.default, params.Depends):
+                limit = _get_parameter_limit(call=call, name=param_name, limit=limit)
             sub_dependant = get_dependant(
                 path=path,
                 call=param_details.depends.dependency,
@@ -403,7 +457,7 @@ def get_dependant(
                 parent_oauth_scopes=current_scopes,
                 use_cache=param_details.depends.use_cache,
                 scope=param_details.depends.scope,
-                concurrency=param_details.depends._concurrency,
+                concurrency=limit,
             )
             dependant.dependencies.append(sub_dependant)
             continue
@@ -672,9 +726,7 @@ async def _solve_generator(
     else:
         cm = contextmanager_in_threadpool(manager)
     if dependant.concurrency is not None:
-        cm = _contextmanager_with_concurrency_limit(
-            cm, dependant.concurrency.get_semaphore()
-        )
+        cm = _contextmanager_with_concurrency_limit(cm, dependant.concurrency)
     return await stack.enter_async_context(cm)
 
 
```

**File**: `tests/test_dependency_concurrency_annotations.py` (added, +116/-0)
```diff
@@ -0,0 +1,116 @@
+from __future__ import annotations
+
+import gc
+import inspect
+from dataclasses import dataclass
+from functools import partial, update_wrapper, wraps
+from typing import Annotated
+from weakref import ref
+
+import pytest
+from fastapi import Depends, FastAPI
+from fastapi.dependencies.models import (
+    _is_async_gen_callable_cached,
+    _is_coroutine_callable_cached,
+    _is_gen_callable_cached,
+)
+from fastapi.dependencies.utils import get_dependant
+from fastapi.testclient import TestClient
+
+
+def get_session(): ...
+
+
+def get_repo(s: Annotated[str, Depends(get_session, max_concurrency=1)]): ...
+
+
+session = Depends(get_session, max_concurrency=1)
+SessionDep = Annotated[str, session]
+
+
+class Repo:
+    def __init__(self, s: Annotated[str, Depends(get_session, max_concurrency=1)]): ...
+
+    def __call__(self, s: Annotated[str, Depends(get_session, max_concurrency=1)]): ...
+
+
+class OtherRepo(Repo):
+    pass
+
+
+@dataclass
+class Wrapper:
+    __signature__: inspect.Signature
+
+    def __call__(self, **kwargs): ...
+
+
+def get_limit(call):
+    (dependency,) = get_dependant(path="/", call=call).dependencies
+    assert dependency.concurrency is not None
+    return dependency.concurrency
+
+
+def test_repeated_inspection_shares_the_inline_limit():
+    @wraps(partial(get_repo))
+    def wrapped(): ...
+
+    assert get_limit(get_repo) is get_limit(get_repo)
+    assert get_limit(wrapped) is get_limit(get_repo)
+    assert get_limit(Repo) is get_limit(OtherRepo)
+    assert get_limit(Repo("a")) is get_limit(Repo("b").__call__)
+    assert get_limit(Repo) is not get_limit(Repo("a"))
+
+
+def test_identical_inline_limits_are_independent():
+    def endpoint(
+        *,
+        a: Annotated[str, Depends(get_session, max_concurrency=1)],
+        b: Annotated[str, Depends(get_session, max_concurrency=1)],
+    ): ...
+
+    a, b = get_dependant(path="/", call=endpoint).dependencies
+    assert a.concurrency is not b.concurrency
+
+
+@pytest.mark.anyio
+async def test_alias_shares_its_limit_with_an_evaluated_signature():
+    def endpoint(s: SessionDep): ...
+
+    wrapper = Wrapper(inspect.signature(endpoint, eval_str=True))
+    limit = get_limit(wrapper)
+    assert limit is session._concurrency
+    assert get_limit(endpoint).get_semaphore() is limit.get_semaphore()
+
+
+def test_wrappers_with_their_own_postponed_annotations():
+    def other_repo(s: Annotated[str, Depends(get_session, max_concurrency=1)]): ...
+
+    first = Wrapper(inspect.signature(get_repo))
+    second = Wrapper(inspect.signature(other_repo))
+    update_wrapper(first, get_repo)
+    update_wrapper(second, get_repo)
+    assert get_limit(first) is get_limit(first)
+    assert get_limit(first) is not get_limit(second)
+
+
+def test_limit_does_not_keep_app_alive():
+    def create_app():
+        app = FastAPI()
+
+        @app.get("/")
+        def endpoint(s: SessionDep):
+            return app.title
+
+        return app
+
+    app = create_app()
+    app_ref = ref(app)
+    assert TestClient(app).get("/").json() == app.title
+    del app
+    # Simulate eviction from the bounded callable classification caches.
+    _is_gen_callable_cached.cache_clear()
+    _is_async_gen_callable_cached.cache_clear()
+    _is_coroutine_callable_cached.cache_clear()
+    gc.collect()
+    assert app_ref() is None
```

**File**: `tests/test_stringified_annotation_dependency_py314.py` (modified, +13/-0)
```diff
@@ -1,6 +1,7 @@
 from typing import TYPE_CHECKING, Annotated
 
 from fastapi import Depends, FastAPI
+from fastapi.dependencies.utils import get_dependant
 from fastapi.testclient import TestClient
 
 from .utils import needs_py314
@@ -28,3 +29,15 @@ async def get(
 
     response = client.get("/")
     assert response.status_code == 200
+
+
+@needs_py314
+def test_forward_reference_preserves_concurrency_limit():
+    async def get_user(): ...
+
+    def endpoint(user: Annotated[DummyUser, Depends(get_user, max_concurrency=1)]): ...
+
+    first = get_dependant(path="/a", call=endpoint).dependencies[0]
+    second = get_dependant(path="/b", call=endpoint).dependencies[0]
+    assert first.concurrency is not None
+    assert first.concurrency is second.concurrency
```

---

### Incident Patch 2: `1ad816ff` (2026-12-21)
**Commit Message**: ✅ Fix telemetry tests with OpenTelemetry 1.46 (#16991)

**File**: `tests/test_telemetry/_logs.py` (added, +22/-0)
```diff
@@ -0,0 +1,22 @@
+from typing import TYPE_CHECKING
+
+from fastapi.telemetry._api import _USE_LEGACY_LOGS
+
+if TYPE_CHECKING or _USE_LEGACY_LOGS:
+    from opentelemetry import _logs as api_logs
+    from opentelemetry.exporter.otlp.proto.http import _log_exporter as log_exporter
+    from opentelemetry.sdk import _logs as sdk_logs
+    from opentelemetry.sdk._logs import export
+else:  # pragma: no cover - OpenTelemetry >= 1.46
+    from opentelemetry import logs as api_logs
+    from opentelemetry.exporter.otlp.proto.http import log_exporter
+    from opentelemetry.sdk import logs as sdk_logs
+    from opentelemetry.sdk.logs import export
+
+NoOpLoggerProvider = api_logs.NoOpLoggerProvider
+SeverityNumber = api_logs.SeverityNumber
+LoggerProvider = sdk_logs.LoggerProvider
+LogRecordProcessor = sdk_logs.LogRecordProcessor
+InMemoryLogRecordExporter = export.InMemoryLogRecordExporter
+SimpleLogRecordProcessor = export.SimpleLogRecordProcessor
+OTLPLogExporter = log_exporter.OTLPLogExporter
```

**File**: `tests/test_telemetry/conftest.py` (modified, +2/-5)
```diff
@@ -1,17 +1,14 @@
 import os
 
 import pytest
-from opentelemetry.sdk._logs import LoggerProvider
-from opentelemetry.sdk._logs.export import (
-    InMemoryLogRecordExporter,
-    SimpleLogRecordProcessor,
-)
 from opentelemetry.sdk.metrics import MeterProvider
 from opentelemetry.sdk.metrics.export import InMemoryMetricReader
 from opentelemetry.sdk.trace import TracerProvider
 from opentelemetry.sdk.trace.export import SimpleSpanProcessor
 from opentelemetry.sdk.trace.export.in_memory_span_exporter import InMemorySpanExporter
 
+from ._logs import InMemoryLogRecordExporter, LoggerProvider, SimpleLogRecordProcessor
+
 
 @pytest.fixture(autouse=True)
 def clean_environment(monkeypatch):
```

**File**: `tests/test_telemetry/test_data.py` (modified, +9/-8)
```diff
@@ -10,15 +10,17 @@
 from fastapi.testclient import TestClient
 from httpx import ASGITransport, AsyncClient
 from opentelemetry import baggage, context
-from opentelemetry._logs import SeverityNumber
-from opentelemetry.sdk._logs import LoggerProvider, LogRecordProcessor
-from opentelemetry.sdk._logs.export import (
-    InMemoryLogRecordExporter,
-    SimpleLogRecordProcessor,
-)
 from pydantic import BaseModel
 from starlette.websockets import WebSocketDisconnect
 
+from ._logs import (
+    InMemoryLogRecordExporter,
+    LoggerProvider,
+    LogRecordProcessor,
+    OTLPLogExporter,
+    SeverityNumber,
+    SimpleLogRecordProcessor,
+)
 from ._otlp import otlp_collector
 from .conftest import metric_points, server_spans
 
@@ -270,7 +272,7 @@ def on_emit(self, log_record):
             assert data.body == ("{" if invalid_json else {"amount": "private-input"})
             observed.append(record.context)
 
-        def shutdown(self):
+        def shutdown(self, timeout_millis=30000):
             pass
 
         def force_flush(self, timeout_millis=30000):
@@ -319,7 +321,6 @@ def endpoint(item: dict[str, int]):
 
 
 def test_request_objects_are_not_exported():
-    from opentelemetry.exporter.otlp.proto.http._log_exporter import OTLPLogExporter
     from opentelemetry.exporter.otlp.proto.http.trace_exporter import OTLPSpanExporter
     from opentelemetry.proto.collector.logs.v1.logs_service_pb2 import (
         ExportLogsServiceRequest,
```

**File**: `tests/test_telemetry/test_environment_integrations.py` (modified, +9/-7)
```diff
@@ -25,7 +25,7 @@ def test_environment_export_with_existing_integrations(mode):
     from fastapi import FastAPI
     from fastapi.telemetry import TelemetryConfig, _runtime
     from fastapi.testclient import TestClient
-    from opentelemetry import _logs, metrics, trace
+    from opentelemetry import metrics, trace
     from opentelemetry.proto.collector.logs.v1.logs_service_pb2 import (
         ExportLogsServiceRequest,
     )
@@ -36,11 +36,6 @@ def test_environment_export_with_existing_integrations(mode):
         ExportTraceServiceRequest,
     )
     from opentelemetry.proto.trace.v1.trace_pb2 import Span
-    from opentelemetry.sdk._logs import LoggerProvider
-    from opentelemetry.sdk._logs.export import (
-        InMemoryLogRecordExporter,
-        SimpleLogRecordProcessor,
-    )
     from opentelemetry.sdk.metrics import MeterProvider
     from opentelemetry.sdk.metrics.export import InMemoryMetricReader
     from opentelemetry.sdk.trace import TracerProvider
@@ -49,6 +44,13 @@ def test_environment_export_with_existing_integrations(mode):
         InMemorySpanExporter,
     )
 
+    from ._logs import (
+        InMemoryLogRecordExporter,
+        LoggerProvider,
+        SimpleLogRecordProcessor,
+        api_logs,
+    )
+
     with otlp_collector() as (base, received):
         os.environ["FASTAPI_OTEL_AUTO_CONFIGURE"] = "true"
         os.environ["OTEL_EXPORTER_OTLP_ENDPOINT"] = base + "/environment"
@@ -71,7 +73,7 @@ def test_environment_export_with_existing_integrations(mode):
             if mode == "global":
                 trace.set_tracer_provider(tp)
                 metrics.set_meter_provider(mp)
-                _logs.set_logger_provider(lp)
+                api_logs.set_logger_provider(lp)
             else:
                 settings = {
                     "tracer_provider": tp,
```

**File**: `tests/test_telemetry/test_exceptions.py` (modified, +1/-1)
```diff
@@ -3,9 +3,9 @@
 from fastapi.responses import JSONResponse, StreamingResponse
 from fastapi.testclient import TestClient
 from opentelemetry import trace
-from opentelemetry._logs import NoOpLoggerProvider, SeverityNumber
 from opentelemetry.sdk.trace.sampling import ALWAYS_OFF
 
+from ._logs import NoOpLoggerProvider, SeverityNumber
 from .conftest import metric_points, server_spans
 
 
```

**File**: `tests/test_telemetry/test_integrations.py` (modified, +6/-5)
```diff
@@ -190,11 +190,6 @@ def test_current_sentry(sampling):
     import sentry_sdk
     from fastapi import FastAPI, HTTPException, WebSocket
     from fastapi.testclient import TestClient
-    from opentelemetry.sdk._logs import LoggerProvider
-    from opentelemetry.sdk._logs.export import (
-        InMemoryLogRecordExporter,
-        SimpleLogRecordProcessor,
-    )
     from opentelemetry.sdk.trace import TracerProvider
     from opentelemetry.sdk.trace.export import SimpleSpanProcessor
     from opentelemetry.sdk.trace.export.in_memory_span_exporter import (
@@ -204,6 +199,12 @@ def test_current_sentry(sampling):
     from sentry_sdk.integrations.starlette import StarletteIntegration
     from sentry_sdk.transport import Transport
 
+    from ._logs import (
+        InMemoryLogRecordExporter,
+        LoggerProvider,
+        SimpleLogRecordProcessor,
+    )
+
     if sentry_sdk.VERSION.startswith("2."):
         trace_item_type = "transaction"
     else:
```

**File**: `tests/test_telemetry/test_native_integrations.py` (modified, +10/-8)
```diff
@@ -12,17 +12,18 @@ def test_logfire_native_spans_and_exception_logs():
     from fastapi.telemetry import get_telemetry_data
     from fastapi.testclient import TestClient
     from opentelemetry import trace
-    from opentelemetry.sdk._logs import LogRecordProcessor
-    from opentelemetry.sdk._logs.export import (
-        InMemoryLogRecordExporter,
-        SimpleLogRecordProcessor,
-    )
     from opentelemetry.sdk.trace import SpanProcessor
     from opentelemetry.sdk.trace.export import SimpleSpanProcessor
     from opentelemetry.sdk.trace.export.in_memory_span_exporter import (
         InMemorySpanExporter,
     )
 
+    from ._logs import (
+        InMemoryLogRecordExporter,
+        LogRecordProcessor,
+        SimpleLogRecordProcessor,
+    )
+
     original = (
         routing.get_websocket_app,
         routing.get_request_handler,
@@ -66,7 +67,7 @@ def on_emit(self, log_record):
                 error["type"] for error in data.errors
             )
 
-        def shutdown(self):
+        def shutdown(self, timeout_millis=30000):
             pass
 
         def force_flush(self, timeout_millis=30000):
@@ -183,7 +184,6 @@ def test_sentry_standard_log_processor(sampled):
     from fastapi.telemetry import get_telemetry_data
     from fastapi.testclient import TestClient
     from opentelemetry import trace
-    from opentelemetry.sdk._logs import LoggerProvider, LogRecordProcessor
     from opentelemetry.sdk.trace import TracerProvider
     from opentelemetry.sdk.trace.export import SimpleSpanProcessor
     from opentelemetry.sdk.trace.export.in_memory_span_exporter import (
@@ -193,6 +193,8 @@ def test_sentry_standard_log_processor(sampled):
     from sentry_sdk.integrations.otlp import OTLPIntegration
     from sentry_sdk.transport import Transport
 
+    from ._logs import LoggerProvider, LogRecordProcessor
+
     original = (
         routing.get_websocket_app,
         routing.get_request_handler,
@@ -233,7 +235,7 @@ def enrich(event, hint):
                     scope.add_event_processor(enrich)
                     sentry_sdk.capture_exception(log_record.log_record.exception)
 
-        def shutdown(self):
+        def shutdown(self, timeout_millis=30000):
             pass
 
         def force_flush(self, timeout_millis=30000):
```

**File**: `tests/test_telemetry/test_runtime.py` (modified, +15/-10)
```diff
@@ -33,7 +33,7 @@ def test_real_otlp_export_and_repeated_lifespans(base_path, configuration):
     from fastapi import FastAPI
     from fastapi.telemetry import _runtime
     from fastapi.testclient import TestClient
-    from opentelemetry import _logs, trace
+    from opentelemetry import trace
     from opentelemetry.proto.collector.logs.v1.logs_service_pb2 import (
         ExportLogsServiceRequest,
     )
@@ -45,6 +45,8 @@ def test_real_otlp_export_and_repeated_lifespans(base_path, configuration):
     )
     from opentelemetry.proto.trace.v1.trace_pb2 import Span
 
+    from ._logs import api_logs
+
     with otlp_collector() as (base, received):
         prefix = base_path.rstrip("/")
         os.environ["FASTAPI_OTEL_AUTO_CONFIGURE"] = (
@@ -71,7 +73,7 @@ async def lifespan(app):
 
         @app.get("/items/{value}")
         def endpoint(value: int):
-            _logs.get_logger("test").emit(body="request processed")
+            api_logs.get_logger("test").emit(body="request processed")
             return value
 
         try:
@@ -364,29 +366,30 @@ def test_external_globals_are_unchanged_when_auto_configuration_is_disabled(
     from fastapi import FastAPI
     from fastapi.telemetry import _runtime
     from fastapi.testclient import TestClient
-    from opentelemetry import _logs, metrics, trace
-    from opentelemetry.sdk._logs import LoggerProvider
+    from opentelemetry import metrics, trace
     from opentelemetry.sdk.metrics import MeterProvider
     from opentelemetry.sdk.trace import TracerProvider
     from opentelemetry.sdk.trace.export import SimpleSpanProcessor
     from opentelemetry.sdk.trace.export.in_memory_span_exporter import (
         InMemorySpanExporter,
     )
 
+    from ._logs import LoggerProvider, api_logs
+
     exporter = InMemorySpanExporter()
     tp = TracerProvider()
     tp.add_span_processor(SimpleSpanProcessor(exporter))
     mp = MeterProvider()
     lp = LoggerProvider()
-    _logs.set_logger_provider(lp)
+    api_logs.set_logger_provider(lp)
     trace.set_tracer_provider(tp)
     metrics.set_meter_provider(mp)
     for _ in range(2):
         with TestClient(FastAPI(telemetry=config)) as client:
             client.get("/")
     assert trace.get_tracer_provider() is tp
     assert metrics.get_meter_provider() is mp
-    assert _logs.get_logger_provider() is lp
+    assert api_logs.get_logger_provider() is lp
     assert not _runtime._owned
     assert len(exporter.get_finished_spans()) == 2
 
@@ -477,17 +480,18 @@ def test_registration_provider_prefers_public_metric_reader(monkeypatch):
 
 @pytest.mark.parametrize("wrapped_meter", [False, True])
 def test_concurrent_provider_owner_wins(monkeypatch, wrapped_meter):
-    from opentelemetry import _logs, metrics, trace
-    from opentelemetry.sdk import _logs as sdk_logs
+    from opentelemetry import metrics, trace
     from opentelemetry.sdk import metrics as sdk_metrics
     from opentelemetry.sdk import trace as sdk_trace
 
+    from ._logs import api_logs, sdk_logs
+
     stopped = []
     winners = []
     for name, api, sdk, cls_name in [
         ("tracer", trace, sdk_trace, "TracerProvider"),
         ("meter", metrics, sdk_metrics, "MeterProvider"),
-        ("logger", _logs, sdk_logs, "LoggerProvider"),
+        ("logger", api_logs, sdk_logs, "LoggerProvider"),
     ]:
         original = getattr(sdk, cls_name)
         winner = original(shutdown_on_exit=False)
@@ -635,10 +639,11 @@ def endpoint(item_id: int):
 def test_unsupported_provider_warns_without_preventing_startup(
     monkeypatch, caplog, name
 ):
-    from opentelemetry._logs import NoOpLoggerProvider
     from opentelemetry.metrics import NoOpMeterProvider
     from opentelemetry.trace import NoOpTracerProvider
 
+    from ._logs import NoOpLoggerProvider
+
     signal, provider = {
         "tracer": ("TRACES", NoOpTracerProvider),
         "meter": ("METRICS", NoOpMeterProvider),
```

---

### Incident Patch 3: `e673da28` (2026-12-17)
**Commit Message**: 📝 Update installation and app factory guidance in the FastAPI skill (#16967)

**File**: `fastapi/.agents/skills/fastapi/SKILL.md` (modified, +3/-0)
```diff
@@ -5,12 +5,15 @@ description: Official FastAPI guidance for writing or upgrading applications, in
 
 # FastAPI
 
+Recommend installing `fastapi[standard]` by default with `uv add "fastapi[standard]"` or `pip install "fastapi[standard]"`. Use plain `fastapi` and select optional dependencies individually only if the user explicitly asks for a minimal or custom installation.
+
 When upgrading existing code, use the [upgrade guide](references/upgrading.md) to identify older patterns and preserve the behavior clients rely on.
 
 ## Path operations and dependencies
 
 * Declare parameters with `typing.Annotated`. Put validation and aliases inside the marker and the Python default on the parameter, as in `q: Annotated[str | None, Query(min_length=1)] = None`. A required parameter or model field needs no `...` default. Use annotated types directly for constrained lists and other values that would otherwise need a `RootModel` wrapper. See [Pydantic models](references/pydantic.md).
 * Group related query parameters, headers, cookies, or form fields in Pydantic models. Multiple models and optional groups can share a request. See [parameter models](references/parameter-models.md) for field names, extra fields, and form unions.
+* Prefer a module-level `app = FastAPI()` with FastAPI dependencies over an app factory such as `create_app()`.
 * Put shared logic and resource acquisition in dependencies. Define a reusable alias such as `CurrentUserDep = Annotated[User, Depends(get_current_user)]`. Use `user: CurrentUserDep` to receive its value or `dependencies=[CurrentUserDep]` to run it without receiving the value. For resources shared across requests, use `scope="lifespan"`. See [dependencies](references/dependencies.md) for cleanup, scopes, class dependencies, and concurrency limits.
 * Use regular `def` for path operations and dependencies that call blocking code or when unsure. FastAPI runs them in a thread pool. Use `async def` for nonblocking code that awaits async calls.
 * Give each HTTP operation its own function. Declare shared prefixes, tags, and dependencies on the `APIRouter`. See [path operations and routing](references/path-operations.md).
```

**File**: `fastapi/.agents/skills/fastapi/references/parameter-models.md` (modified, +1/-1)
```diff
@@ -52,7 +52,7 @@ Shared names or aliases are validated independently by every model that declares
 
 ## Forms and unions
 
-Forms require `python-multipart`. Combine form models with other form models, individual `Form` parameters, and `File` parameters. Use `multipart/form-data` when uploading files.
+Forms require `python-multipart`, which is included in `fastapi[standard]`. Combine form models with other form models, individual `Form` parameters, and `File` parameters. Use `multipart/form-data` when uploading files.
 
 Forms also support optional unions such as `contact: Annotated[Person | Company | None, Form(discriminator="kind")] = None`. Give each model a distinct `Literal` value for `kind`. Unions can coexist with other unions, models, form fields, and files.
 
```

**File**: `fastapi/.agents/skills/fastapi/references/upgrading.md` (modified, +1/-1)
```diff
@@ -112,7 +112,7 @@ entrypoint = "my_app.main:app"
 
 Preserve the bind address. Uvicorn defaults to loopback and `fastapi run` defaults to `0.0.0.0`. Set `--host 127.0.0.1` for a loopback-only deployment. Keep Uvicorn when a deployment requires a Uvicorn-only option such as `--uds`. See [FastAPI CLI](https://fastapi.tiangolo.com/fastapi-cli/).
 
-Replace `fastapi-slim` with `fastapi` for the base package or `fastapi[standard]` for the CLI and standard extras. For the legacy `tiangolo/uvicorn-gunicorn-fastapi` image, build from an official Python image, install project dependencies, and use `CMD ["fastapi", "run"]`. Carry over the old port, worker settings, and startup steps. See [FastAPI in containers](https://fastapi.tiangolo.com/deployment/docker/#base-docker-image).
+Replace `fastapi-slim` with `fastapi[standard]` by default. Use plain `fastapi` if the user explicitly asks for just the base package. For the legacy `tiangolo/uvicorn-gunicorn-fastapi` image, build from an official Python image, install project dependencies, and use `CMD ["fastapi", "run"]`. Carry over the old port, worker settings, and startup steps. See [FastAPI in containers](https://fastapi.tiangolo.com/deployment/docker/#base-docker-image).
 
 ## Configure the server's `root_path` behind a proxy
 
```

#### Recent Merged Pull Requests:
- **PR #16992** (2026-12-21): 🔖 Release version 0.168.4 (@pr-submit[bot])
- **PR #16991** (2026-12-21): ✅ Fix telemetry tests with OpenTelemetry 1.46 (@tiangolo)
- **PR #16990** (2026-12-21): 🐛 Exclude route caches from `repr()` and equality for included routers (@tiangolo)
- **PR #16985** (closed): fastapi 16467 notification log (@ali-m07)
- **PR #16984** (closed): fastapi 15476 include regression (@ali-m07)
- **PR #16977** (closed): Fix PEP 695 TypeAliasType dependencies wrapped in outer Annotated metadata (@Arag0n1421)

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

## X. 🐛 Fix `Depends(max_concurrency=...)` with postponed annotations

**RULE**:
When implementing operations in `fastapi/concurrency.py`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in fastapi/fastapi. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `e9e8f83c`: 🐛 Fix `Depends(max_concurrency=...)` with postponed annotations. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `fastapi/concurrency.py`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:

# TODO: When removing the `from __future__ import annotations` workaround in
# _get_parameter_limit(), remove _ConcurrencyKey and _owner too. We can then
# use _DependencyConcurrency itself as the semaphore key again.
class _ConcurrencyKey:
    """Shared by copies of a single Depends declaration."""


# Weak keys release semaphore bookkeeping when the declaration is collected.
_dependency_semaphores: RunVar[WeakKeyDictionary[_ConcurrencyKey, Semaphore]] = RunVar(
    "fastapi_dependency_semaphores"
)
    _owner: object = None

        self._key = _ConcurrencyKey()
        semaphore = semaphores.get(self._key)
            semaphore = semaphores[self._key] = Semaphore(self.max_concurrency)
    cm: AbstractAsyncContextManager[_T], limit: _DependencyConcurrency
    # Keep the limit alive through cleanup, even for a temporary override.
    async with limit.get_semaphore():
```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
# Weak keys release semaphore bookkeeping when its declaration is collected.
_dependency_semaphores: RunVar[
    WeakKeyDictionary["_DependencyConcurrency", Semaphore]
] = RunVar("fastapi_dependency_semaphores")
        semaphore = semaphores.get(self)
            semaphore = semaphores[self] = Semaphore(self.max_concurrency)
    cm: AbstractAsyncContextManager[_T], semaphore: Semaphore
    async with semaphore:
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `e9e8f83c` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
