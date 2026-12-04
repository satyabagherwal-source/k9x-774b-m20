# Domain I — Content & Information Intelligence: Content & Information Intelligence: pixeltable-pixeltable-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "pixeltable-pixeltable-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-04T11:17:54.520Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-pixeltable-pixeltable-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [pixeltable-pixeltable-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-04T11:17:54.520Z`  
> **Learning ID**: `LEARN-EVO-pixeltable-pixeltable-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain I (Content & Information Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), G (Architecture Intelligence), K (Quality & Verification Intelligence), F (Design Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), L (Deployment & Operations Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 57%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from pixeltable-pixeltable-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/pixeltable-pixeltable-learnings.md`  
> **Source**: github ([https://github.com/pixeltable/pixeltable](https://github.com/pixeltable/pixeltable))  
> **Source Version**: `04150041`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-04T11:12:51.097Z  
> **Learning ID**: `learn-github-pixeltable-pixeltable`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): pixeltable/pixeltable

> **Canonical Artifact**: `07_PROJECT_LEARNING/pixeltable-pixeltable-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/pixeltable/pixeltable](https://github.com/pixeltable/pixeltable))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-04T11:12:50.965Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `pixeltable/pixeltable`
- **Description**: The backend agents build with - Multimodal database, orchestration, and serving in one file
- **Primary Language / Ecosystem**: Python
- **Discovered Manifests / Configurations**: pyproject.toml, README.md
- **Stars / Engagement**: 1671 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: pyproject.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `dashboard/src/hooks/useDebounce.ts`
```
import { useState, useEffect } from 'react';

export function useDebounce<T>(value: T, delay: number): T {
  const [debouncedValue, setDebouncedValue] = useState(value);

  useEffect(() => {
    const handler = setTimeout(() => {
      setDebouncedValue(value);
    }, delay);

    return () => {
      clearTimeout(handler);
    };
  }, [value, delay]);

  return debouncedValue;
}

```

### Core Architecture Module: `dashboard/src/lib/utils.ts`
```
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}

// Encode catalog paths into a single URL segment so hosted `pxt://…` URIs survive react-router.
export function tableHref(path: string): string {
  return `/table/${encodeURIComponent(path)}`
}

export function dirHref(path: string): string {
  return `/dir/${encodeURIComponent(path)}`
}

export const LOCAL_CATALOG = 'local'

const CATALOGS_KEY = 'pxt-catalogs'
const ACTIVE_KEY = 'pxt-active-catalog'

export function loadExtraCatalogs(): string[] {
  try {
    const parsed: unknown = JSON.parse(localStorage.getItem(CATALOGS_KEY) ?? '[]')
    if (Array.isArray(parsed)) return parsed.filter((u): u is string => typeof u === 'string')
  } catch {
    // ignore malformed value
  }
  return []
}

export function saveExtraCatalogs(uris: string[]): void {
  localStorage.setItem(CATALOGS_KEY, JSON.stringify(uris))
}

export function loadActiveCatalog(): string {
  const saved = localStorage.getItem(ACTIVE_KEY)
  if (saved === null || saved === '' || saved === LOCAL_CATALOG) return LOCAL_CATALOG
  if (loadExtraCatalogs().includes(saved)) return saved
  return LOCAL_CATALOG
}

export function saveActiveCatalog(uri: string): void {
  localStorage.setItem(ACTIVE_KEY, uri)
}

export function catalogLabel(uri: string): string {
  if (uri === LOCAL_CATALOG) return 'Local'
  if (uri.startsWith('pxt://')) return uri.slice('pxt://'.length)
  return uri
}

/** Catalog root only: `pxt://org:db` or bare `org:db`. Rejects paths with `/…`. */
export function normalizeCloudCatalogUri(raw: string): string | null {
  const trimmed = raw.trim()
  if (trimmed === '' || trimmed === LOCAL_CATALOG) return null

  let uri = trimmed
  if (!uri.startsWith('pxt://')) {
    if (!/^[^:\s]+:[^:\s]+$/.test(uri)) return null
    uri = `pxt://${uri}`
  }

  const rest = uri.slice('pxt://'.length)
  // Root only — no nested path after org:db.
  if (!/^[^:\s/]+:[^:\s/]+$/.test(rest)) return null
  return uri
}

/** Hosted catalog root for a path (`pxt://org:db/t` → `pxt://org:db`), or null. */
export function catalogRootFromPath(path: string): string | null {
  if (!path.startsWith('pxt://')) return null
  const rest = path.slice('pxt://'.length)
  const slash = rest.indexOf('/')
  const root = slash === -1 ? rest : rest.slice(0, slash)
  return normalizeCloudCatalogUri(`pxt://${root}`)
}

```

### Core Architecture Module: `pixeltable/catalog/model/_code_frame_utils.py`
```
"""
Recovery of class-body annotations from bytecode, for the Python 3.14+ deferred-annotation path.

PEP 649 compiles class-body annotations into an `__annotate__` function instead of emitting namespace
operations as the body runs. That function's code object is a constant of the class body code object,
which is in turn a constant of the code object of the frame executing the `class ...:` statement, so the
annotations are reachable before the body runs, without reading source. It retains the annotation names
and their line numbers, and evaluating it yields real type objects.

This relies on CPython bytecode layout rather than a language guarantee, so these functions return
`None`/empty when the expected shape isn't found, leaving the caller to raise a usable error.
"""

from __future__ import annotations

import dis
import types
from typing import Any


def _line_map(code: types.CodeType) -> dict[int, int]:
    """Map bytecode offset -> source line for `code`."""
    result: dict[int, int] = {}
    for start, end, line in code.co_lines():
        if line is not None:
            for offset in range(start, end, 2):
                result[offset] = line
    return result


def find_class_body_code(caller: types.FrameType, cls_name: str) -> types.CodeType | None:
    """
    Locate the code object of the class body being executed for `cls_name`, among `caller`'s constants.

    When the name occurs more than once in the scope (a loop, or a redefinition), the last matching
    `LOAD_CONST` at or before the frame's current instruction is the one feeding the in-progress
    `__build_class__` call.
    """
    code = caller.f_code
    candidates = [const for const in code.co_consts if isinstance(const, types.CodeType) and const.co_name == cls_name]
    if len(candidates) == 1:
        return candidates[0]
    if len(candidates) == 0:
        return None
    result: types.CodeType | None = None
    for instr in dis.get_instructions(code):
        if instr.offset > caller.f_lasti:
            break
        if (
            instr.opname.startswith('LOAD_CONST')
            and isinstance(instr.argval, types.CodeType)
            and instr.argval.co_name == cls_name
        ):
            result = instr.argval
    return result


def _annotate_code(body_code: types.CodeType) -> types.CodeType | None:
    return next((c for c in body_code.co_consts if isinstance(c, types.CodeType) and c.co_name == '__annotate__'), None)


def annotation_lines(body_code: types.CodeType) -> list[tuple[str, int]]:
    """(name, line) for each annotation in `body_code`, in declaration order."""
    annotate = _annotate_code(body_code)
    if annotate is None:
        return []
    lines = _line_map(annotate)
    # The annotate function stores each evaluated annotation under its column name, the only string
    # constant it loads per annotation.
    return [
        (instr.argval, lines[instr.offset])
        for instr in dis.get_instructions(annotate)
        if instr.opname.startswith('LOAD_CONST') and isinstance(instr.argval, str) and instr.offset in lines
    ]


def assignment_lines(body_code: types.CodeType) -> list[tuple[str, int]]:
    """(name, line) for each top-level name assignment in `body_code`, in declaration order."""
    lines = _line_map(body_code)
    return [
        (instr.argval, lines[instr.offset])
        for instr in dis.get_instructions(body_code)
        if instr.opname == 'STORE_NAME' and not instr.argval.startswith('__') and instr.offset in lines
    ]


def evaluate_annotations(
    body_code: types.CodeType, namespace: dict[str, Any], eval_globals: dict[str, Any]
) -> dict[str, Any]:
    """
    Evaluate the annotations of `body_code` to real type objects.

    `__annotate__` consults a `__classdict__` closure cell before globals when resolving names, so passing
    the model namespace there resolves them as they would have resolved inside the class body.
    """
    annotate = _annotate_code(body_code)
    if annotate is None:
        return {}
    closure = tuple(types.CellType(namespace) for _ in annotate.co_freevars)
    fn = types.FunctionType(annotate, eval_globals, '__annotate__', None, closure)
    return fn(1)  # annotationlib.Format.VALUE

```

### Core Architecture Module: `pixeltable/catalog/utils.py`
```
from __future__ import annotations

import itertools
import time
from typing import TYPE_CHECKING, Any, Iterable
from uuid import UUID

import pixeltable.exceptions as excs
import pixeltable.exprs as exprs
import pixeltable.index as index
from pixeltable.env import Env
from pixeltable.metadata import schema

from .column import Column
from .globals import IndexSpec, MediaValidation
from .path import Path
from .types import TableVersionKey, TableVersionMd

if TYPE_CHECKING:
    from .table_metadata import TableMetadata
    from .table_version import TableVersion


def validate_idxs(
    tbl_id: UUID,
    idxs: Iterable[IndexSpec],
    has_default_idxs: bool,
    existing_idxs: Iterable[TableVersion.IndexInfo] = (),
) -> None:
    """Validate the indexes in idxs, which are about to be created on the table with id tbl_id.

    idxs: resolved specs, ie. every indexed_column identifies a column rather than naming one.
    existing_idxs: the table's live indexes; a new index must not collide with one of those.
    """
    existing_by_name = {info.name: info for info in existing_idxs}
    # names of the columns that already have a B-tree index; a view's base columns are excluded, because the
    # validation below rejects them as targets anyway
    btree_col_names = {
        info.col.name
        for info in existing_idxs
        if isinstance(info.idx, index.BtreeIndex) and info.col.tbl_handle.id == tbl_id
    }
    new_names: set[str] = set()
    new_btree_col_names: set[str] = set()

    for idx_col, idx_name, idx in idxs:
        assert not isinstance(idx_col, str), repr(idx_col)
        if isinstance(idx, index.BtreeIndex):
            assert idx_col.name is not None, repr(idx_col)
            if has_default_idxs:
                raise excs.RequestError(
                    excs.ErrorCode.UNSUPPORTED_OPERATION,
                    'Cannot create an explicit B-tree index on a table with has_default_idxs=True; '
                    'its eligible columns are indexed automatically.',
                )
            # a spec that carries metadata instead of a Column identifies a column that already exists, which
            # for the table being created is one of a base
            owner_tbl_id = idx_col.tbl_handle.id if isinstance(idx_col, Column) else idx_col.qcolid.tbl_id
            if owner_tbl_id != tbl_id:
                # PXT-1260 Allow views to create a b-tree index on a base column
                raise excs.RequestError(
                    excs.ErrorCode.UNSUPPORTED_OPERATION,
                    f'Cannot create a B-tree index on column {idx_col.name!r}: it belongs to a base table. '
                    'Add the index to the base table instead.',
                )
            assert isinstance(idx_col, Column), repr(idx_col)
            index.BtreeIndex.validate_column(idx_col.column_version_md())
            if idx_col.name in new_btree_col_names or idx_col.name in btree_col_names:
                raise excs.AlreadyExistsError(
                    excs.ErrorCode.INDEX_ALREADY_EXISTS, f'A B-tree index already exists on column {idx_col.name!r}.'
                )
            new_btree_col_names.add(idx_col.name)
        if idx_name is not None:
            assert idx_name not in new_names, idx_name
            existing_info = existing_by_name.get(idx_name)
            if existing_info is not None:
                raise excs.AlreadyExistsError(
                    excs.ErrorCode.INDEX_ALREADY_EXISTS,
                    f'Index {idx_name!r} already exists on column {existing_info.col.name!r}.',
                )
            new_names.add(idx_name)


def generate_idx_name(existing_names: set[str]) -> str:
    """Generates an index name that is not in existing_names."""
    i = 0
    while True:
        name = f'idx{i}'
        if name not in existing_names:
            return name
        i += 1


def create_table_version_md(
    tbl_id: UUID,
    name: str,
    cols: list[Column],
    comment: str | None,
    custom_metadata: Any,
    media_validation: MediaValidation,
    has_default_idxs: bool,
    view_md: schema.ViewMd | None,
    is_data_versioned: bool,
    additional_idxs: list[IndexSpec],
) -> TableVersionMd:
    # imported here rather than at module scope: table_version_handle imports TableVersion, whose module imports
    # this one
    from .table_version_handle import TableVersionHandle

    for col in cols:
        if col.is_pk and col.col_type.nullable:
            raise excs.RequestError(
                excs.ErrorCode.UNSUPPORTED_OPERATION,
                f'Primary key column {col.name!r} cannot be nullable. '
                f'Declare it as non-nullable instead: `pxt.{col.col_type._to_base_str()}`',
            )

    user = Env.get().user
    timestamp = time.time()

    tbl_id_str = str(tbl_id)
    tbl_handle = TableVersionHandle(TableVersionKey(tbl_id, None))
    column_ids = itertools.count()
    index_ids = itertools.count()

    # assign ids
    for col in cols:
        col.tbl_handle = tbl_handle
        col.id = next(column_ids)
        col.schema_version_add = 0
        # do this before column_version_md(), which requires a valid value expression
        if col.is_computed:
            col.check_value_expr()

    # resolve ColumnRefByName's to ColumnRefs in computed columns
    subst = exprs.ExprDict[exprs.Expr](
        (
            exprs.ColumnRefByName(col.name),
            exprs.ColumnRef(
                col.column_version_md(),
                perform_validation=(col._media_validation or media_validation) == MediaValidation.ON_READ,
            ),
        )
        for col in cols
        if col.name is not None
    )

    # create metadata
    column_md: dict[int, schema.ColumnMd] = {}
    schema_col_md: dict[int, schema.SchemaColumn] = {}
    for pos, col in enumerate(cols):
        value_expr = col.value_expr
        if value_expr is not None:
            col.set_value_expr(value_expr.substitute(subst))
        col_md, col_schema_md = col.to_md(pos)
        column_md[col.id] = col_md
        schema_col_md[col.id] = col_schema_md

    validate_idxs(tbl_id, additional_idxs, has_default_idxs)

    # Merge default indexes and additional indexes into a manifest of indexes to create.
    index_md: dict[int, schema.IndexMd] = {}
    idxs_to_create: list[IndexSpec] = []
    if has_default_idxs and (view_md is None or not view_md.is_snapshot):
        # TODO: on an operational table, the default B-tree on the leading primary key column adds a cost in exchange
        # for no benefit at all. We should be able to skip the default index on that one column (but none of
        # the others).
        idxs_to_create.extend(
            IndexSpec(col, None, index.BtreeIndex(uses_value_col=is_data_versioned))
            for col in cols
            if index.BtreeIndex.can_index(col)
        )

    # an index on a column of this table must reference the instance in cols, which is the one that got an id
    # above; an index on a column that already exists carries its metadata instead
    own_cols = {id(col) for col in cols}
    assert all(not isinstance(spec.indexed_column, str) for spec in additional_idxs)
    assert all(
        id(spec.indexed_column) in own_cols
        for spec in additional_idxs
        if isinstance(spec.indexed_column, Column) and spec.indexed_column.tbl_handle.id == tbl_id
    )
    idxs_to_create.extend(additional_idxs)

    taken_idx_names = {spec.idx_name for spec in idxs_to_create if spec.idx_name is not None}

    index_cols: list[Column] = []
    for idx_col, idx_name, idx in idxs_to_create:
        assert not isinstance(idx_col, str)
        # a column of this table was given its id above, so its metadata is only derivable now
        idx_col_md = idx_col.column_version_md() if isinstance(idx_col, Column) else idx_col
        val_col, undo_col = Column.create_index_columns(
            tbl_handle,
            idx_col_md,
            idx,
            schema_version=0,
            is_data_versioned=is_data_versioned,
            next_col_id=lambda: next(column_ids),
        )
        index_cols.extend(c for c in (val_col, undo_col) if c is not None)

        idx_id = next(index_ids)
        resolved_idx_name: str
        if idx_name is not None:
            resolved_idx_name = idx_name
        else:
            resolved_idx_name = generate_idx_name(taken_idx_names)
            taken_idx_names.add(resolved_idx_name)
        idx_cls = type(idx)
        md = schema.IndexMd(
            id=idx_id,
            name=resolved_idx_name,
            indexed_col_id=idx_col_md.id,
            indexed_col_tbl_id=str(idx_col_md.qcolid.tbl_id),
            index_val_col_id=None if val_col is None else val_col.id,
            index_val_undo_col_id=None if undo_col is None else undo_col.id,
            schema_version_add=0,
            schema_version_drop=None,
            class_fqn=idx_cls.__module__ + '.' + idx_cls.__name__,
            init_args=idx.as_dict(),
        )
        index_md[idx_id] = md

    for col in index_cols:
        col_md, col_schema_md = col.to_md(pos=None)
        column_md[col.id] = col_md
        schema_col_md[col.id] = col_schema_md

    assert all(column_md[col_id].id == col_id for col_id in column_md)
    assert all(index_md[idx_id].id == idx_id for idx_id in index_md)

    tbl_md = schema.TableMd(
        tbl_id=tbl_id_str,
        name=name,
        user=user,
        current_version=0,
        current_schema_version=0,
        next_col_id=next(column_ids),
        next_idx_id=next(index_ids),
        next_row_id=0,
        view_sn=0,
        column_md=column_md,
        index_md=index_md,
        view_md=view_md,
        additional_md={},
        is_data_versioned=is_data_versioned,
        has_default_idxs=has_default_idxs,
    )

    table_version_md = schema.VersionMd(
        tbl_id=tbl_id_str,
        created_at=timestamp,
        version=0,
        schema_version=0,
        user=user,
        update_status=None,
        additional_m
```

### Core Architecture Module: `pixeltable/functions/util.py`
```
from pixeltable.functions.media_metadata import (
    CodecContextMetadata,
    ContainerMetadata,
    ImageMetadata,
    StreamMetadata,
    get_metadata,
)
from pixeltable.functions.model_support import normalize_image_mode, resolve_torch_device

__all__ = [
    'CodecContextMetadata',
    'ContainerMetadata',
    'ImageMetadata',
    'StreamMetadata',
    'get_metadata',
    'normalize_image_mode',
    'resolve_torch_device',
]

```

### Core Architecture Module: `pixeltable/io/utils.py`
```
from pixeltable.io.export import replace_media_with_fileurl
from pixeltable.io.schema import normalize_primary_key_parameter, normalize_pxt_col_name, normalize_schema_names
from pixeltable.utils.file_io import atomic_write

__all__ = [
    'atomic_write',
    'normalize_primary_key_parameter',
    'normalize_pxt_col_name',
    'normalize_schema_names',
    'replace_media_with_fileurl',
]

```

### Core Architecture Module: `pixeltable/metadata/converters/util.py`
```
import copy
import logging
from typing import Any, Callable, TypeVar
from uuid import UUID

import sqlalchemy as sql
from sqlalchemy import Column, LargeBinary, MetaData
from sqlalchemy.dialects.postgresql import JSONB, UUID as SA_UUID

from pixeltable.metadata.schema import Table, TableSchemaVersion

__logger = logging.getLogger(__name__)

# The legacy 'functions' table stored pickled UDF bodies. It was removed from the live schema and
# dropped by the version 54->55 converter; converters that upgrade older databases still read and rewrite it, so
# it is defined here on a private MetaData instance (base_metadata.create_all() therefore never recreates it for a fresh
# database).
_legacy_metadata = MetaData()
legacy_functions = sql.Table(
    'functions',
    _legacy_metadata,
    Column('id', SA_UUID(as_uuid=True), primary_key=True),
    Column('md', JSONB),
    Column('binary_obj', LargeBinary),
)


def convert_table_md(
    conn: sql.Connection,
    table_md_updater: Callable[[dict, UUID], None] | None = None,
    column_md_updater: Callable[[dict], None] | None = None,
    external_store_md_updater: Callable[[dict], None] | None = None,
    substitution_fn: Callable[[str | None, Any], tuple[str | None, Any] | None] | None = None,
    table_modifier: Callable[[sql.Connection, UUID, dict, dict], None] | None = None,
) -> None:
    """
    Converts schema.TableMd dicts based on the specified conversion functions.

    Args:
        conn: The SQLAlchemy connection to run the conversion on.
        table_md_updater: A function that updates schema.TableMd dicts in place.
            It takes two arguments: the metadata dict (new values) and the table id.
        column_md_updater: A function that updates schema.ColumnMd dicts in place.
        external_store_md_updater: A function that updates the external store metadata in place.
        substitution_fn: A function that substitutes metadata values. If specified, all metadata will be traversed
            recursively, and `substitution_fn` will be called once for each metadata entry. If the entry appears in
            a dict as a `(k, v)` pair, then `substitution_fn(k, v)` will be called. If the entry appears in a list,
            then `substitution_fn(None, v)` will be called. If `substitution_fn` returns a tuple `(k', v')`, then
            the original entry will be replaced, and the traversal will continue with `v'`.
    """
    # avoid a SELECT * here, which breaks when we add new columns to Table
    for row in conn.execute(sql.select(Table.id, Table.md)):
        tbl_id = row[0]
        table_md = row[1]
        assert isinstance(table_md, dict)
        updated_table_md = copy.deepcopy(table_md)
        if table_md_updater is not None:
            table_md_updater(updated_table_md, tbl_id)
        if column_md_updater is not None:
            __update_column_md(updated_table_md, column_md_updater)
        if external_store_md_updater is not None:
            __update_external_store_md(updated_table_md, external_store_md_updater)
        if substitution_fn is not None:
            updated_table_md = __substitute_md_rec(updated_table_md, substitution_fn)
        if updated_table_md != table_md:
            __logger.info(f'Updating schema for table: {tbl_id}')
            conn.execute(sql.update(Table).where(Table.id == tbl_id).values(md=updated_table_md))
        if table_modifier is not None:
            table_modifier(conn, tbl_id, table_md, updated_table_md)

    # the legacy 'functions' table is dropped once a database reaches version 55, so it may be absent here
    if sql.inspect(conn).has_table('functions'):
        # select explicit columns (not SELECT *) so a future column addition/reorder can't shift md's position
        for row in conn.execute(sql.select(legacy_functions.c.id, legacy_functions.c.md)):
            fn_id = row[0]
            function_md = row[1]
            assert isinstance(function_md, dict)
            updated_function_md = copy.deepcopy(function_md)
            if substitution_fn is not None:
                updated_function_md = __substitute_md_rec(updated_function_md, substitution_fn)
            if updated_function_md != function_md:
                __logger.info(f'Updating function: {fn_id}')
                conn.execute(
                    sql.update(legacy_functions).where(legacy_functions.c.id == fn_id).values(md=updated_function_md)
                )


def __update_column_md(table_md: dict, column_md_updater: Callable[[dict], None]) -> None:
    columns_md = table_md['column_md']
    assert isinstance(columns_md, dict)
    for column_md in columns_md.values():
        column_md_updater(column_md)


def __update_external_store_md(table_md: dict, external_store_md_updater: Callable[[dict], None]) -> None:
    stores_md = table_md['external_stores']
    assert isinstance(stores_md, list)
    for store_md in stores_md:
        external_store_md_updater(store_md)


def __substitute_md_rec(md: Any, substitution_fn: Callable[[str | None, Any], tuple[str | None, Any] | None]) -> Any:
    if isinstance(md, dict):
        updated_dict: dict[str, Any] = {}
        for k, v in md.items():
            assert isinstance(k, str)
            substitute = substitution_fn(k, v)
            if substitute is not None:
                updated_k, updated_v = substitute
                updated_dict[updated_k] = __substitute_md_rec(updated_v, substitution_fn)
            else:
                updated_dict[k] = __substitute_md_rec(v, substitution_fn)
        return updated_dict
    elif isinstance(md, list):
        updated_list: list[Any] = []
        for v in md:
            substitute = substitution_fn(None, v)
            if substitute is not None:
                _, updated_v = substitute
                updated_list.append(__substitute_md_rec(updated_v, substitution_fn))
            else:
                updated_list.append(__substitute_md_rec(v, substitution_fn))
        return updated_list
    else:
        return md


def convert_table_schema_version_md(
    conn: sql.Connection,
    table_schema_version_md_updater: Callable[[dict], None] | None = None,
    schema_column_updater: Callable[[dict], None] | None = None,
) -> None:
    """
    Converts schema.TableSchemaVersionMd dicts based on the specified conversion functions.

    Args:
        conn: The SQLAlchemy connection to run the conversion on.
        table_schema_version_md_updater: A function that updates schema.TableSchemaVersionMd dicts in place.
        schema_column_updater: A function that updates schema.SchemaColumn dicts in place.
    """
    stmt = sql.select(TableSchemaVersion.tbl_id, TableSchemaVersion.schema_version, TableSchemaVersion.md)
    for row in conn.execute(stmt):
        tbl_id, schema_version, md = row[0], row[1], row[2]
        assert isinstance(md, dict)
        updated_md = copy.deepcopy(md)
        if table_schema_version_md_updater is not None:
            table_schema_version_md_updater(updated_md)
        if schema_column_updater is not None:
            __update_schema_column(updated_md, schema_column_updater)
        if updated_md != md:
            __logger.info(f'Updating TableSchemaVersion(tbl_id={tbl_id}, schema_version={schema_version})')
            update_stmt = (
                sql.update(TableSchemaVersion)
                .where(TableSchemaVersion.tbl_id == tbl_id)
                .where(TableSchemaVersion.schema_version == schema_version)
                .values(md=updated_md)
            )
            conn.execute(update_stmt)


def __update_schema_column(table_schema_version_md: dict, schema_column_updater: Callable[[dict], None]) -> None:
    cols = table_schema_version_md['columns']
    assert isinstance(cols, dict)
    for schema_col in cols.values():
        schema_column_updater(schema_col)


T = TypeVar('T')


def convert_sql_table_record(schema: type[T], conn: sql.Connection, record_updater: Callable[[T], None]) -> None:
    # Run the ORM updates within the caller's transaction: a savepoint-bound session flushes onto conn and
    # commit() releases the savepoint, leaving the enclosing transaction to commit the changes.
    with sql.orm.Session(bind=conn, join_transaction_mode='create_savepoint') as session:
        for record in session.query(schema).all():
            record_updater(record)
        session.commit()

```

### Core Architecture Module: `pixeltable/metadata/utils.py`
```
from __future__ import annotations

from dataclasses import fields

import pixeltable.type_system as ts
from pixeltable.metadata import schema


class MetadataUtils:
    @classmethod
    def _diff_md(
        cls, old_md: dict[int, schema.SchemaColumn] | None, new_md: dict[int, schema.SchemaColumn] | None
    ) -> str:
        """Return a string reporting the differences in a specific entry in two dictionaries

        Results are formatted as follows:
        - If `old_md` is `None`, returns 'Initial Version'.
        - If `old_md` and `new_md` are the same, returns an empty string.
        - If there are additions, changes, or deletions, returns a string summarizing the changes.
        """
        assert new_md is not None
        if old_md is None:
            return 'Initial Version'
        if old_md == new_md:
            return ''
        # added, altered, and dropped track diffs of user-visible columns only. That's what we want to report to users
        # in the end.
        added: list[str] = []
        dropped: list[str] = []
        altered: dict[str, str] = {}

        for col_id, new_col in new_md.items():
            if col_id not in old_md:
                if new_col.name is not None:
                    added.append(new_col.name)
                continue
            old_col = old_md[col_id]
            diff = cls._diff_col(old_col, new_col)
            if diff is not None:
                if old_col.name is not None:
                    assert new_col.name is not None, "A user-visible column can't become a system column"
                    altered[old_col.name] = diff
                else:
                    assert new_col.name is None, "A system column can't become user-visible"

        for col_id, old_col in old_md.items():
            if col_id not in new_md and old_col.name is not None:
                dropped.append(old_col.name)

        user_visible_changes = len(added) > 0 or len(altered) > 0 or len(dropped) > 0
        if not user_visible_changes:
            # TODO: adding/dropping an embedding index will not be displayed
            return ''

        # Format the result
        t = []
        if len(added) > 0:
            t.append('Added: ' + ', '.join(added))
        if len(altered) > 0:
            t.append('Altered: ' + ', '.join((f'{name} ({desc})' for name, desc in altered.items())))
        if len(dropped) > 0:
            t.append('Dropped: ' + ', '.join(dropped))
        return ', '.join(t)

    @classmethod
    def _diff_col(cls, old: schema.SchemaColumn, new: schema.SchemaColumn) -> str | None:
        """Compares two SchemaColumn objects and returns a string describing the differences, or None if they are
        the same.
        """
        assert len(fields(old)) == 8, 'This method needs to be updated whenever SchemaColumn changes'
        diff: list[str] = []
        # Note: we ignore pos because columns changing places are not very interesting to users, and because they are
        # usually a side effect of other changes such as drop column.
        if old.name != new.name:
            diff.append(f'renamed to {new.name}')
        assert old.is_pk == new.is_pk, 'Not implemented: describe a primary key change'
        if old.col_type != new.col_type:
            type_ = ts.ColumnType.from_dict(new.col_type)
            diff.append(f'type changed to {type_!r}')
        if old.value_expr != new.value_expr:
            diff.append('value expression changed')
        assert old.media_validation == new.media_validation, 'Not implemented: describe a media validation change'
        assert old.comment == new.comment, 'Not implemented: describe a comment change'
        assert old.custom_metadata == new.custom_metadata, 'Not implemented: describe a custom metadata change'

        if len(diff) > 0:
            return ', '.join(diff)
        return None

    @classmethod
    def create_md_change_dict(cls, md_list: list[tuple[int, dict[int, schema.SchemaColumn]]] | None) -> dict[int, str]:
        """Return a dictionary of schema changes by version
        Args:
            md_list: a list of tuples, each containing a version number and a metadata dictionary.
        """
        r: dict[int, str] = {}
        if md_list is None or len(md_list) == 0:
            return r

        # Sort the list in place by version number
        md_list.sort()

        first_retrieved_version = md_list[0][0]
        if first_retrieved_version == 0:
            prev_md = None
            prev_ver = -1
            start = 0
        else:
            prev_md = md_list[0][1]
            prev_ver = first_retrieved_version
            start = 1

        for ver, curr_md in md_list[start:]:
            if ver == prev_ver:
                continue
            assert ver > prev_ver
            tf = cls._diff_md(prev_md, curr_md)
            if tf != '':
                r[ver] = tf
            prev_md = curr_md
        return r

```

### Core Architecture Module: `pixeltable/utils/__init__.py`
```
import hashlib
import urllib.parse
import urllib.request
from pathlib import Path


def print_perf_counter_delta(delta: float) -> str:
    """Prints a performance counter delta in a human-readable format.

    Args:
        delta: delta in seconds

    Returns:
        Human-readable string
    """
    if delta < 1e-6:
        return f'{delta * 1e9:.2f} ns'
    elif delta < 1e-3:
        return f'{delta * 1e6:.2f} us'
    elif delta < 1:
        return f'{delta * 1e3:.2f} ms'
    else:
        return f'{delta:.2f} s'


def sha256sum(path: Path | str) -> str:
    """
    Compute the SHA256 hash of a file.
    """
    if isinstance(path, str):
        path = Path(path)

    h = hashlib.sha256()
    with open(path, 'rb') as file:
        while chunk := file.read(h.block_size):
            h.update(chunk)

    return h.hexdigest()


def parse_local_file_path(file_or_url: str) -> Path | None:
    """
    Parses a string that may be either a URL or a local file path.

    If the string is a local file path or a file-scheme URL (file://), then a Path object will be returned.
    Otherwise, None will be returned.
    """
    parsed = urllib.parse.urlparse(file_or_url)
    if len(parsed.scheme) <= 1:
        # We're using `urlparse` to help distinguish file paths from URLs. If there is no scheme, then it's a file path.
        # If there's a single-character scheme, we also interpret this as a file path; this insures that drive letters
        # on Windows pathnames are correctly handled.
        return Path(file_or_url).absolute()
    elif parsed.scheme == 'file':
        return Path(urllib.parse.unquote(urllib.request.url2pathname(parsed.path)))
    else:
        return None

```

### Core Architecture Module: `pixeltable/utils/app_module.py`
```
"""Utilities for app modules (those containing table models and FastAPIRouter instances)."""

from __future__ import annotations

import importlib
import keyword
import linecache
import re
import sys
import threading
import traceback
from collections.abc import Iterable
from pathlib import Path
from types import ModuleType
from typing import TYPE_CHECKING, Any

from pixeltable import exceptions as excs
from pixeltable.catalog import Catalog, ProhibitedWriteError, is_valid_identifier, model
from pixeltable.catalog.model import diff
from pixeltable.config import Config
from pixeltable.env import Env
from pixeltable.func import FunctionRegistry
from pixeltable.func.symbols import load_error
from pixeltable.utils.project import in_environment
from pixeltable_cli.types import CheckReport, RouteSpec, ServiceSpec

_lock = threading.RLock()

# the packages this process is running, which stay loaded even when the project holds a checkout of them:
# re-importing them would leave two of every class
_RUNNING_PACKAGES = ('pixeltable', 'pixeltable_cli')

# TODO: Catalog needs to discard cached TableVersion that references reloaded modules

if TYPE_CHECKING:
    import fastapi

    from pixeltable.serving import FastAPIRouter


def module_name(file: str, *, subject: str) -> str:
    """The dotted import path of 'file', relative to the project root."""
    path = Path(file).resolve()
    if not path.is_file():
        raise excs.RequestError(excs.ErrorCode.INVALID_ARGUMENT, f'{subject} not found: {file}')

    # Env.get() establishes the project root
    Env.get()
    root = Config.get().project_root
    if root is None or not path.is_relative_to(root):
        raise excs.RequestError(excs.ErrorCode.INVALID_ARGUMENT, _no_root_msg(path, subject, root))
    relative = path.relative_to(root).with_suffix('')
    for part in relative.parts:
        if not part.isidentifier() or keyword.iskeyword(part):
            raise excs.RequestError(
                excs.ErrorCode.INVALID_ARGUMENT,
                f'{path}: {part!r} is not a module name, so this {subject} cannot be imported; rename it, or '
                f'the directory holding it, to a Python identifier',
            )
    return '.'.join(relative.parts)


def load_app_module(file: str, *, subject: str) -> ModuleType:
    """Import file under the module path relative to the project root."""
    path = Path(file).resolve()
    name = module_name(file, subject=subject)

    try:
        registry = FunctionRegistry.get()
        with _lock, Catalog.freeze():
            root = Config.get().project_root
            assert root is not None  # module_name() refuses a file outside a project root
            # evict before importing: importlib returns a module in sys.modules without reading its file again
            evict_modules(root)
            return registry.import_module(name)
    except ProhibitedWriteError as e:
        raise excs.RequestError(
            excs.ErrorCode.UNSUPPORTED_OPERATION, _prohibited_write_msg(str(path), subject, e)
        ) from e
    except Exception as e:
        raise load_error(file, e) from e


def _no_root_msg(path: Path, subject: str, root: Path | None) -> str:
    """Report the project root, and what to do about a file outside it."""
    rule = (
        f'A UDF is recorded as a module path relative to the project root, which is the directory holding '
        f'the project configuration, so this {subject} has to sit under that root.'
    )
    if root is None:
        return (
            f'{path}: there is no project root. Searched {Path.cwd()} and every directory above it for '
            f'a project configuration: a pixeltable.toml, or a pyproject.toml with a [tool.pixeltable] '
            f'section.\n'
            f'{rule}\n'
            f"Run 'pxt init' in the directory that holds your project, then run this command again."
        )
    return (
        f'{path}: the project root is {root}, which the file does not sit under.\n'
        f'{rule}\n'
        "Run this command from the file's own project."
    )


def evict_modules(root: Path) -> None:
    """Remove the modules under root from sys.modules, and their udfs from the registry.

    Removing these modules allows us to have them re-imported, in response to changes to the source files. Also
    clear importlib's directory caches, so an import finds a newly created module file.

    The standard library and installed packages stay loaded, including when the environment sits inside root
    (eg, a .venv).
    """
    importlib.invalidate_caches()
    registry = FunctionRegistry.get()
    for name, module in list(sys.modules.items()):
        module_file = getattr(module, '__file__', None)
        if module_file is None or name == '__main__':
            continue
        if name.split('.', maxsplit=1)[0] in _RUNNING_PACKAGES:
            continue
        # the file path lets us distinguish between a project module and a standard library module
        resolved = Path(module_file).resolve()
        if in_environment(resolved):
            continue
        if resolved.is_relative_to(root):
            registry.deregister_module(name)
            sys.modules.pop(name, None)
    # the next import can bring code that differs from the version of the UDF servers' project
    Env.drop_udf_endpoints()


def _prohibited_write_msg(file: str, subject: str, exc: ProhibitedWriteError) -> str:
    """Report which statement in file modified the catalog, and what to write instead."""
    location = ''
    for frame, lineno in traceback.walk_tb(exc.__traceback__):
        if frame.f_code.co_filename == file:
            statement = (linecache.getline(file, lineno) or '').strip()
            location = f'line {lineno}: {statement}\n' if statement != '' else f'line {lineno}\n'
    return (
        f'{file}: this {subject} modifies the catalog while it is imported.\n'
        f'{location}'
        'Define a table with a model class, and insert rows from a route or a script; '
        "'pxt schema update' then creates and populates them."
    )


def get_model_bases(module: ModuleType) -> list[model.TableModelMeta]:
    """Returns the model bases found in module."""
    # a model base carries __registered_models__ as its own class attribute, whereas the models defined
    # on it merely inherit it
    bases = [
        v
        for v in vars(module).values()
        if isinstance(v, model.TableModelMeta) and '__registered_models__' in v.__dict__
    ]
    return bases


def visible_models(module: ModuleType) -> dict[str, model.TableModelMeta]:
    """Every model the module reaches by name, keyed by the table name each defines."""
    models: dict[str, model.TableModelMeta] = {}
    for value in vars(module).values():
        if not isinstance(value, model.TableModelMeta):
            continue
        # a model base carries __registered_models__ as its own class attribute
        if '__registered_models__' in value.__dict__:
            models.update({m.__table_spec__['name']: m for m in value.defined_models()})
        else:
            models[value.__table_spec__['name']] = value
    return models


def validate_models(models: dict[str, model.TableModelMeta], base_path: str) -> str | None:
    """Validates models against their corresponding tables in base_path, returns None if they match, otherwise an
    error string."""
    diffs = diff.validate_models(models, base_path)
    mismatched = {name: d for name, d in diffs.items() if d.resolution != 'up_to_date'}
    if len(mismatched) == 0:
        return None

    detail = '\n'.join(line for name, d in mismatched.items() for line in diff.format_diff(name, d))
    target = '' if base_path == '' else f' {base_path}'
    unsupported = sorted(name for name, d in mismatched.items() if d.resolution == 'unsupported')
    if len(unsupported) == 0:
        hint = f'Run `pxt schema update <app file>{target}` first.'
    else:
        hint = (
            f'No schema update can reconcile {", ".join(repr(name) for name in unsupported)}: adjust the '
            'existing table(s) manually, or adjust the models to be consistent with the catalog.'
        )
        if len(unsupported) < len(mismatched):
            hint += f'\nRun `pxt schema update <app file>{target}` for the rest.'
    names = ', '.join(repr(name) for name in sorted(mismatched))
    return f'Cannot serve {names}:\n{detail}\n{hint}'


def check_report(file: str, bases: list[model.TableModelMeta]) -> CheckReport:
    """What checking a file on its own reports: whether it is valid, and what to fix or to know about."""
    errors = check_udf_references(bases)
    warnings = [
        f'{cls.__name__}.{name} references no column, so every row computes it from the same inputs: {value!s}. '
        'Python code in a model body, such as str(), % or `is None`, runs once, at class definition. '
        'Use == None instead of `is None`, and + or pxtf.string.format() instead of str() or %.'
        for base in bases
        for cls in base.defined_models()
        for name, value in cls.constant_columns().items()
    ]
    warnings.extend(shadowed_project_modules())
    return CheckReport(file=file, valid=len(errors) == 0, errors=errors, warnings=warnings)


def check_udf_references(bases: list[model.TableModelMeta]) -> list[str]:
    """Returns error strings for udf references in 'bases' that cannot be resolved."""
    project_root = Config.get().project_root
    assert project_root is not None
    errors: list[str] = []
    fn_paths = {fn.self_path for base in bases for cls in base.defined_models() for fn in cls.referenced_functions()}
    for fn_path in sorted(p for p in fn_paths if p is not None):
        resolved = _resolved_module(fn_path)
        if resolved is None:
            errors.append(f'{fn_path}: cannot be resolved to a known module')
            continue
        file = getattr(resolved, '__file__', None)
        if file is None or not Path(file).resolve().is_relative_to(project_root):
   
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #2093** (2026-12-04): **Use only the matching MarkItDown converter for Office documents**
  *Symptoms*: ## Problem  `get_office_handle()` called `MarkItDown.convert()` with all built-in converters. MarkItDown asks magika to guess the file type from its content. When magika's guess conflicts with the extension, MarkItDown tries converters for both guesses. So when magika classifies a `.docx`, `.pptx` or `.xlsx` file as text, `PlainTextConverter` "converts" it and the invalid document is accepted. Any chunks produced from it are raw file bytes.  This made `test_insert_invalid_docs` flaky. That test writes a broken zip as `bad.docx`, and `ZipFile.writestr()` stamps the entry with the current time. For some timestamps magika labels the zip `txt`, and no error is raised. That is what kicked #2090 out of the merge queue: the zip written at 18:57:58 UTC converted successfully, while :56 and 18:58:00 raised as expected. Over 300 random timestamps, 2 converted.  ## Fix  Register only the converters for the document's format: `DocxConverter`, `PptxConverter`, or `XlsxConverter` plus `XlsConverter`. MarkItDown still guesses the stream type, but no other converter is available to accept a wrong guess. The error handling is unchanged: a failed or unsupported conversion still raises `MarkItDownException`, and a missing optional dependency is still reported as "Cannot read".  ## Test  `test_insert_invalid_docs` now also inserts a plain-text file named `text.docx`, `text.pptx` and `text.xlsx`. Magika reliably labels these `txt`, so they reproduce the bug deterministically. The test fails witho

- **Issue #2092** (2026-12-03): **Keep the element dtype of tensor columns in import_parquet()**
  *Symptoms*: A table with an `Array[..., np.float64]` column (or int32, uint8, ...) can be written with `export_parquet()` but not read back with `import_parquet()`:  ```python import numpy as np, pixeltable as pxt  t = pxt.create_table('t', {'a': pxt.Array[(2,), np.float64]}) t.insert([{'a': np.array([1.0000000001, 2.0])}]) pxt.io.export_parquet(t, 'out') pxt.io.import_parquet('u', parquet_path='out') # TypeError: Expected numpy.ndarray of dtype float32, got numpy.ndarray of dtype float64 ```  Cause: `to_pxt_type()` in `pixeltable/utils/arrow.py` converts a `fixed_shape_tensor` by first mapping its value type to a scalar pixeltable type, and `ArrayType` then maps `Float` to float32 and `Int` to int64, so the inferred column dtype no longer matches the values read from the file. Export has written the array's own dtype since #940; import still went through the scalar type. This affects every integer and floating-point tensor other than int64 and float32, including Parquet files not written by Pixeltable: int8-int32, uint8-uint64 and float64 fail with the TypeError above, and float16 failed earlier with "Could not infer pixeltable type".  Fix: for integer and floating-point value types, use the tensor's numpy dtype. Other value types go through the old mapping, so their behaviour is unchanged. Float32 and int64 tensors are inferred as before. Bool tensors still can't be imported (pyarrow can't convert them to numpy: `bool is not valid data type for a tensor`); that is unchanged. The Parque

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

### Incident Patch 1: `f044741f` (2026-12-03)
**Commit Message**: fix(gemini): count thinking tokens in the output token metric (#2065)

For Gemini models that think, `candidates_token_count` does not include
the thinking tokens; they are reported separately in
`thoughts_token_count` (`total_token_count` is the sum of prompt,
candidates, tool-use prompt and thoughts). `generate_content` passed
only the candidate count to `record_token_usage()`, so
`pixeltable.udf.output_tokens` and the `pixeltable.udf.tokens` span
event under-reported output for those calls.

The output count recorded for `generate_content` is now candidates plus
thoughts. The returned `usage_metadata` is unchanged, and responses
without `thoughts_token_count` are recorded as before.

A regression test in `TestGeminiLocal` uses a mocked response (no API
calls): `pytest tests/functions/test_gemini.py -k
test_token_usage_counts_thoughts` fails on main for the case with
thinking tokens and passes with the fix.

This change was prepared with the assistance of an AI coding tool.

Co-authored-by: Claude Sonnet 5.5 <[REDACTED_EMAIL]>

**File**: `pixeltable/functions/gemini.py` (modified, +6/-5)
```diff
@@ -233,12 +233,13 @@ async def generate_content(
                     img = PIL.Image.open(io.BytesIO(blob['data']))
                     img.load()
                     blob['data'] = img
+        usage = result.get('usage_metadata')
+        if usage is not None and usage.get('thoughts_token_count') is not None:
+            # Gemini counts thinking tokens apart from the candidate tokens, but they are output tokens too
+            n_out = (usage.get('candidates_token_count') or 0) + usage['thoughts_token_count']
+            usage = {**usage, 'candidates_token_count': n_out}
         telemetry_schemas.record_token_usage(
-            f'{__name__}.generate_content',
-            model,
-            result.get('usage_metadata'),
-            'prompt_token_count',
-            'candidates_token_count',
+            f'{__name__}.generate_content', model, usage, 'prompt_token_count', 'candidates_token_count'
         )
         return result
 
```

**File**: `tests/functions/test_gemini.py` (modified, +31/-0)
```diff
@@ -13,10 +13,12 @@
 
 import pixeltable as pxt
 import pixeltable.type_system as ts
+from pixeltable import telemetry_schemas
 from pixeltable.runtime import get_runtime, reset_runtime
 
 from ..utils import (
     DatabaseRoot,
+    RecordingSubscriber,
     ensure_s3_pytest_resources_access,
     get_audio_files,
     get_image_files,
@@ -83,6 +85,35 @@ def test_response_without_content(self, outcome: str, init_env: None, monkeypatc
         if outcome == 'blocked':
             assert result['prompt_feedback']['block_reason'] == types.BlockedReason.SAFETY
 
+    @pytest.mark.parametrize('thoughts', [None, 11])
+    def test_token_usage_counts_thoughts(
+        self,
+        thoughts: int | None,
+        init_env: None,
+        monkeypatch: pytest.MonkeyPatch,
+        telemetry_recorder: RecordingSubscriber,
+    ) -> None:
+        """Gemini reports thinking tokens apart from candidate tokens; both are output tokens."""
+        skip_test_if_not_installed('google.genai')
+        from google.genai import types
+
+        from pixeltable.functions import gemini
+
+        usage = types.GenerateContentResponseUsageMetadata(
+            prompt_token_count=5, candidates_token_count=3, thoughts_token_count=thoughts
+        )
+        response = types.GenerateContentResponse(usage_metadata=usage)
+        client = SimpleNamespace(
+            aio=SimpleNamespace(models=SimpleNamespace(generate_content=AsyncMock(return_value=response)))
+        )
+        monkeypatch.setattr(gemini, '_genai_client', lambda: client)
+        result = gemini.generate_content.exec(['Say something.'], {'model': 'gemini-test'})
+        # the returned usage metadata stays as the API sent it
+        assert result['usage_metadata'] == usage.model_dump()
+        counts = {c: v for c, v, _ in telemetry_recorder.counter_adds}
+        assert counts[telemetry_schemas.udf_input_tokens] == 5
+        assert counts[telemetry_schemas.udf_output_tokens] == 3 + (thoughts or 0)
+
     def test_speech_blocked(self, init_env: None, monkeypatch: pytest.MonkeyPatch) -> None:
         skip_test_if_not_installed('google.genai')
         from pixeltable.functions import gemini
```

---

### Incident Patch 2: `542fc12e` (2026-12-03)
**Commit Message**: fix: follow tools/list pagination in the MCP client (#2067)

MCP servers may return `tools/list` in pages, with a `next_cursor` that
points to the next one. The client in `pixeltable/func/mcp.py` called
`session.list_tools()` once and read only that response, so with a
paginating server:

- `pxt.mcp_udfs()` silently returned only the tools on the first page
- the check that `McpFunction.aexec()` runs on first evaluation would
report a tool on a later page as "no longer available"

Both places now use one helper, `_list_all_tools()`, which follows
`next_cursor` until the server stops sending one.

For the test, `tests/example_mcp_server.py` gets a `paged` variant that
serves one tool per page. `MCPServer` has no pagination option, so the
variant replaces its `tools/list` handler through the private
`_lowlevel_server` attribute. `test_mcp_paginated_tool_list` checks that
both tools are registered and that a computed column over the
second-page tool evaluates. It fails without the change and passes with
it. The other tests in `tests/test_mcp.py` still pass locally on the
`local` backend with mcp 2.3.0 (`test_mcp_as_tools`, which needs an
OpenAI key, was not run), and `ruff check`, `ru

**File**: `pixeltable/func/mcp.py` (modified, +15/-3)
```diff
@@ -42,9 +42,21 @@ def mcp_udfs(url: str) -> list['pxt.func.Function']:
 
 async def mcp_udfs_async(url: str) -> list['pxt.func.Function']:
     async with mcp_session(url) as session:
-        list_tools_result = await session.list_tools()
+        tools = await _list_all_tools(session)
 
-    return [mcp_tool_to_udf(url, tool) for tool in list_tools_result.tools]
+    return [mcp_tool_to_udf(url, tool) for tool in tools]
+
+
+async def _list_all_tools(session: 'mcp.ClientSession') -> list['mcp.types.Tool']:
+    """All of the server's tools: `tools/list` is paginated, so follow `next_cursor` until the last page."""
+    import mcp
+
+    result = await session.list_tools()
+    tools = list(result.tools)
+    while result.next_cursor is not None:
+        result = await session.list_tools(params=mcp.types.PaginatedRequestParams(cursor=result.next_cursor))
+        tools.extend(result.tools)
+    return tools
 
 
 def mcp_tool_to_udf(url: str, mcp_tool: 'mcp.types.Tool') -> 'pxt.func.Function':
@@ -125,7 +137,7 @@ async def aexec(self, *args: Any, **kwargs: Any) -> str:
         async with mcp_session(self.url) as session:
             if not self._is_verified:
                 current_tool = next(
-                    (tool for tool in (await session.list_tools()).tools if tool.name == self.tool_name), None
+                    (tool for tool in await _list_all_tools(session) if tool.name == self.tool_name), None
                 )
                 if current_tool is None:
                     error_msg = (
```

**File**: `tests/example_mcp_server.py` (modified, +15/-0)
```diff
@@ -1,11 +1,14 @@
 import os
 from typing import Any
 
+from mcp.server import ServerRequestContext
 from mcp.server.mcpserver import MCPServer
+from mcp.types import ListToolsResult, PaginatedRequestParams
 
 # Variant and port come from the environment so alternate servers can run:
 # - 'changed' changes 'pixelmultiple's signature
 # - 'gone' omits it entirely
+# - 'paged' lists one tool per tools/list page, with 'pixelmultiple' on the last one
 # - the port lets several run at once.
 _VARIANT = os.environ.get('PIXELTABLE_MCP_VARIANT', 'full')
 _PORT = int(os.environ.get('PIXELTABLE_MCP_PORT', '8000'))
@@ -39,5 +42,17 @@ def pixeldict(d: dict[str, Any] | None) -> dict[str, Any]:
     return d
 
 
+if _VARIANT == 'paged':
+
+    async def list_tools_page(ctx: ServerRequestContext, params: PaginatedRequestParams | None) -> ListToolsResult:
+        tools = sorted(await mcp.list_tools(), key=lambda tool: tool.name)
+        page = 0 if params is None or params.cursor is None else int(params.cursor)
+        next_cursor = str(page + 1) if page + 1 < len(tools) else None
+        return ListToolsResult(tools=tools[page : page + 1], next_cursor=next_cursor)
+
+    # MCPServer has no pagination option, so replace its tools/list handler
+    mcp._lowlevel_server.add_request_handler('tools/list', PaginatedRequestParams, list_tools_page)
+
+
 if __name__ == '__main__':
     mcp.run(transport='streamable-http', stateless_http=True, port=_PORT)
```

**File**: `tests/test_mcp.py` (modified, +14/-0)
```diff
@@ -86,6 +86,20 @@ def test_mcp_tool_changed(self, db_root: DatabaseRoot, worker_id: str) -> None:
             assert t.insert([{'a': 7, 'b': 8}], on_error='ignore').num_excs > 0
             assert 'no longer available' in t.where(t.a == 7).select(m=t.pixelmultiple.errormsg).collect()[0]['m']
 
+    def test_mcp_paginated_tool_list(self, db_root: DatabaseRoot, worker_id: str) -> None:
+        # a server may split tools/list into pages: tools past the first page are registered and can be evaluated
+        skip_test_if_not_installed('mcp')
+
+        port = _worker_base_port(worker_id) + 2
+        with _mcp_server_variant('paged', port):
+            udfs = pxt.mcp_udfs(f'http://localhost:{port}/mcp')
+            assert [udf.name for udf in udfs] == ['pixeldict', 'pixelmultiple']
+
+            t = pxt.create_table(db_root.make_catalog_path('test_mcp'), {'a': pxt.Int | None, 'b': pxt.Int | None})
+            t.add_computed_column(pixelmultiple=udfs[1](a=t.a, b=t.b))
+            t.insert([{'a': 3, 'b': 4}])
+            assert t.collect()[0]['pixelmultiple'] == str((3 + 22) * 4)
+
     def test_mcp_as_tools(self, db_root: DatabaseRoot, init_mcp_server: str) -> None:
         skip_test_if_not_installed('mcp', 'openai')
         skip_test_if_no_client('openai')
```

---

### Incident Patch 3: `6feec930` (2026-12-03)
**Commit Message**: fix: keep null tool arguments as None instead of converting them (#2064)

When a model sends an explicit `null` for an optional tool argument, the
tool does not receive `None`. `_extract_arg()` in
`pixeltable/func/tools.py` passes the value to the type's converter
whenever the key is present, so:

- a `String` parameter receives the string `'None'`
- a `Bool` parameter receives `False`
- `Int`, `Float` and `UUID` parameters raise on `int(None)`,
`float(None)` and `uuid.UUID(None)`

An omitted argument already becomes `None`. This change treats an
explicit `null` the same way.

The new test `test_tool_null_args` covers all five types through
`anthropic.invoke_tools()` with a hand-built response (no API call). It
fails without the change and passes with it. `pytest
tests/test_function.py -k tool`, `ruff check`, `ruff format --check` and
`mypy pixeltable/func/tools.py` pass.

This change was prepared with AI assistance (Claude Code).

Co-authored-by: Claude Sonnet 5.5 <[REDACTED_EMAIL]>

**File**: `pixeltable/func/tools.py` (modified, +3/-3)
```diff
@@ -192,6 +192,6 @@ def _extract_uuid_tool_arg(kwargs: dict[str, Any], param_name: str) -> uuid.UUID
 
 
 def _extract_arg(eval_fn: Callable[[Any], T], kwargs: dict[str, Any], param_name: str) -> T | None:
-    if param_name in kwargs:
-        return eval_fn(kwargs[param_name])
-    return None
+    val = kwargs.get(param_name)
+    # models can send an explicit null for an optional argument; converting it would yield e.g. the string 'None'
+    return None if val is None else eval_fn(val)
```

**File**: `tests/test_function.py` (modified, +23/-0)
```diff
@@ -8,6 +8,7 @@
 import threading
 import time
 import typing
+import uuid
 import warnings
 from datetime import datetime, timezone
 from pathlib import Path
@@ -102,6 +103,17 @@ def count_items(items: pxt.Json) -> int:
     return len(items)
 
 
+@pxt.udf
+def show_optional_args(
+    s: str | None = None,
+    i: int | None = None,
+    f: float | None = None,
+    b: bool | None = None,
+    u: uuid.UUID | None = None,
+) -> str:
+    return repr((s, i, f, b, u))
+
+
 @pxt.udf
 def failing_udf(x: int) -> int:
     raise ValueError(f'bad value: {x}')
@@ -2583,6 +2595,17 @@ def openai_resp(args: str) -> dict:
         assert res['anthropic_calls'] == [{'count_items': [3]}, {'count_items': [4]}]
         assert res['openai_calls'] == [{'count_items': [1]}, {'count_items': [1]}]
 
+    def test_tool_null_args(self, db_root: DatabaseRoot) -> None:
+        from pixeltable.functions import anthropic
+
+        tools = pxt.tools(show_optional_args)
+        t = pxt.create_table(db_root.make_catalog_path('tool_null'), {'resp': pxt.Json})
+        t.add_computed_column(calls=anthropic.invoke_tools(tools, t.resp))
+        args = {'s': None, 'i': None, 'f': None, 'b': None, 'u': None}
+        t.insert([{'resp': {'content': [{'type': 'tool_use', 'name': 'show_optional_args', 'input': args}]}}])
+        res = t.select(t.calls).collect()
+        assert res['calls'] == [{'show_optional_args': [repr((None, None, None, None, None))]}]
+
     # the table a retrieval UDF reads is not in the lock set of the operation that evaluates it
     @pytest.mark.filterwarnings('ignore:.*was not locked for read:pixeltable.exceptions.PixeltableWarning')
     @pytest.mark.db_roots('local', reason='builds a retrieval tool from a table')
```

#### Recent Merged Pull Requests:
- **PR #2093** (2026-12-04): Use only the matching MarkItDown converter for Office documents (@sergey-mkhitaryan)
- **PR #2092** (2026-12-03): Keep the element dtype of tensor columns in import_parquet() (@sohailshk)
- **PR #2091** (2026-12-02): automatically label external prs (@sergey-mkhitaryan)
- **PR #2090** (2026-12-02): remove the cascade parameter from update, recompute, alter computed column ops (@sergey-mkhitaryan)
- **PR #2088** (2026-12-02): Multi-threaded coordinator improvements (@sergey-mkhitaryan)
- **PR #2078** (2026-12-02): Validate num_frames in frame_iterator() (@sohailshk)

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

## X. gemini): count thinking tokens in the output token metric

**RULE**:
When implementing operations in `pixeltable/functions/gemini.py`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in pixeltable/pixeltable. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `f044741f`: gemini): count thinking tokens in the output token metric. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `pixeltable/functions/gemini.py`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
        usage = result.get('usage_metadata')
        if usage is not None and usage.get('thoughts_token_count') is not None:
            # Gemini counts thinking tokens apart from the candidate tokens, but they are output tokens too
            n_out = (usage.get('candidates_token_count') or 0) + usage['thoughts_token_count']
            usage = {**usage, 'candidates_token_count': n_out}
            f'{__name__}.generate_content', model, usage, 'prompt_token_count', 'candidates_token_count'
```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
            f'{__name__}.generate_content',
            model,
            result.get('usage_metadata'),
            'prompt_token_count',
            'candidates_token_count',
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `f044741f` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
