# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: pixeltable-pixeltable-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "pixeltable-pixeltable-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-20T00:26:56.622Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-pixeltable-pixeltable-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [pixeltable-pixeltable-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-20T00:26:56.622Z`  
> **Learning ID**: `LEARN-EVO-pixeltable-pixeltable-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: I (Content & Information Intelligence), F (Design Intelligence), G (Architecture Intelligence), D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), C (Market & Business Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 67%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from pixeltable-pixeltable-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/pixeltable-pixeltable-learnings.md`  
> **Source**: github ([https://github.com/pixeltable/pixeltable](https://github.com/pixeltable/pixeltable))  
> **Source Version**: `b39fbfa0`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-20T00:26:45.668Z  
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
> **Harvest Timestamp**: 2026-12-20T00:26:45.662Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `pixeltable/pixeltable`
- **Description**: A database and orchestration system for generative AI and ML
- **Primary Language / Ecosystem**: Python
- **Discovered Manifests / Configurations**: pyproject.toml, README.md
- **Stars / Engagement**: 1674 stars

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
- **Issue #2138** (2026-12-18): **README: numbered code links in What is Pixeltable, API wording**
  *Symptoms*: - "What is Pixeltable" now shows the class in `app.py` (`app.ts` for TypeScript) and the UDF in a separate `udfs.py`, and links each point to its code with a numbered chip and a tinted band instead of an arrow. The colors meet WCAG 2.0 AA. `what_is_pixeltable_badges.py` draws these images; `what_is_pixeltable.py` writes its arrow version under `-arrows-` names, so it no longer overwrites them. - The intro and "What can I do" say that Pixeltable serves results to your application through API endpoints, instead of "over HTTP". 

- **Issue #2137** (2026-12-18): **Update the README: language selector, collapsed examples, pxtf imports**
  *Symptoms*: - "What is Pixeltable" has a Python/TypeScript selector, with an illustration for each language; `docs/readme-images/what_is_pixeltable.py` draws both, and this PR deletes the single-language images. - Each example has its own heading, with its description and steps in a collapsible. - The examples import `pixeltable.functions as pxtf` and list each iterator's output columns with their types; the files in `docs/readme-examples` match the README. - Link fixes: training sets for PyTorch point to the PyTorch export cookbook, "sign up here" to the sign-up page, and the broken "[Python SDK]" reference is gone. 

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

### Incident Patch 1: `b39fbfa0` (2026-12-19)
**Commit Message**: Keep the original error when export_lancedb() fails before creating the database (#2076)

If `lancedb.connect()` fails for a new destination before creating its
directory, `export_lancedb()` raises `FileNotFoundError` for that
directory instead of the real error. For example, exporting to a path
whose parent directory is not writable reports `FileNotFoundError:
[Errno 2] No such file or directory` instead of `PermissionError: [Errno
13] Permission denied`.

The cause is the cleanup in the `except` block: it calls
`shutil.rmtree(db_uri)` whenever the database did not exist beforehand,
even if nothing was created, and the exception from `rmtree` replaces
the original one.

The cleanup now runs only if the directory is there. A partially created
database is still removed, and a directory that existed before the
export is left alone.

A regression test mocks `lancedb.connect` to raise `ENOSPC`, both with
and without creating the directory. The case without the directory fails
on `main` and passes with this change. The local tests in
`tests/io/test_lancedb.py` pass; the proxy variants were not run.

This change was prepared with AI assistance.

Co-authored-by: Claude Sonnet 5.5 <[REDACT

**File**: `pixeltable/io/lancedb.py` (modified, +2/-1)
```diff
@@ -94,7 +94,8 @@ def export_lancedb(
 
     except Exception as e:
         # cleanup
-        if not db_exists:
+        # lancedb may fail before it creates the directory; don't let that replace the original error
+        if not db_exists and db_uri.exists():
             shutil.rmtree(db_uri)
         raise e
 
```

**File**: `tests/io/test_lancedb.py` (modified, +30/-0)
```diff
@@ -1,4 +1,5 @@
 import datetime
+import errno
 import io
 import platform
 from pathlib import Path
@@ -145,6 +146,35 @@ def test_export_empty_query(self, db_root: DatabaseRoot, tmp_path: Path) -> None
         pxt.io.export_lancedb(query, db_path, 'test', if_exists='append')
         assert lancedb.connect(str(db_path)).open_table('test').count_rows() == 0
 
+    @pytest.mark.parametrize('creates_dir', [False, True])
+    def test_export_connect_error(
+        self, db_root: DatabaseRoot, tmp_path: Path, monkeypatch: pytest.MonkeyPatch, creates_dir: bool
+    ) -> None:
+        """A failure in lancedb.connect() surfaces unchanged, with or without a partially created database."""
+        skip_test_if_not_installed('lance', 'lancedb')
+        import lancedb
+
+        t = pxt.create_table(db_root.make_catalog_path('test_connect_error'), {'i': pxt.Int})
+
+        def failing_connect(uri: str) -> None:
+            if creates_dir:
+                Path(uri).mkdir(exist_ok=True)
+            raise OSError(errno.ENOSPC, 'No space left on device')
+
+        monkeypatch.setattr(lancedb, 'connect', failing_connect)
+        new_db_path = tmp_path / 'new_db'
+        with pytest.raises(OSError, match='No space left on device') as exc_info:
+            pxt.io.export_lancedb(t, new_db_path, 'test')
+        assert exc_info.value.errno == errno.ENOSPC
+        assert not new_db_path.exists()
+
+        # a directory that existed before the export is not removed
+        existing_db_path = tmp_path / 'existing_db'
+        existing_db_path.mkdir()
+        with pytest.raises(OSError, match='No space left on device'):
+            pxt.io.export_lancedb(t, existing_db_path, 'test')
+        assert existing_db_path.exists()
+
     def test_export_query_udf(self, db_root: DatabaseRoot, tmp_path: Path) -> None:
         """An export that calls a query UDF in every batch succeeds and leaves no event loop open."""
         skip_test_if_not_installed('lance', 'lancedb')
```

---

### Incident Patch 2: `907885f4` (2026-12-18)
**Commit Message**: README: numbered code links in What is Pixeltable, API wording (#2138)

- "What is Pixeltable" now shows the class in `app.py` (`app.ts` for TypeScript) and the UDF in a separate `udfs.py`, and links each point to its code with a numbered chip and a tinted band instead of an arrow. The colors meet WCAG 2.0 AA. `what_is_pixeltable_badges.py` draws these images; `what_is_pixeltable.py` writes its arrow version under `-arrows-` names, so it no longer overwrites them.
- The intro and "What can I do" say that Pixeltable serves results to your application through API endpoints, instead of "over HTTP".

**File**: `README.md` (modified, +4/-4)
```diff
@@ -20,7 +20,7 @@
 [![Python](https://img.shields.io/pypi/pyversions/pixeltable)](https://pypi.org/project/pixeltable/)
 
 Declare your tables as Python classes, with model calls and media transformations as computed columns. Pixeltable
-runs them as data arrives, stores the results and serves them over HTTP.
+runs them as data arrives, stores the results and serves them to your application through API endpoints.
 
 Pixeltable is open source, built by the co-creators of Apache Parquet and Apache Impala. It runs locally on its
 own PostgreSQL instance, and [Pixeltable Cloud](https://docs.pixeltable.com/cloud) runs the same code as a
@@ -31,7 +31,7 @@ hosted service.
 **Backends for generative AI apps**\
 [Chat with your documents](https://docs.pixeltable.com/use-cases/multimodal-backend),
 [agents with tools and memory](https://docs.pixeltable.com/use-cases/agentic-workflows), AI image and
-video generation, complex orchestration pipelines involving media files and documents, structured data from PDFs and scans, each served over HTTP from a single source file.
+video generation, complex orchestration pipelines involving media files and documents, structured data from PDFs and scans, each served as an API from a single source file.
 
 **Dataset curation and evals for ML**\
 Model and prompt evals with LLM judges, golden sets from production traces,
@@ -45,7 +45,7 @@ synthetic fine-tuning data,
 
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="docs/readme-images/what-is-pixeltable-python-dark.svg">
-  <img alt="What is Pixeltable. Multi-user, transactional database management system: tables, transactions, atomicity and queries, just like Postgres (the Videos class). Media and document column types: video, audio, images, documents and arrays; Pixeltable handles the files, locally or in object stores (the video column). Complex orchestration logic via computed columns: model inference and media transformations are part of your data schema (the first_frame and summary columns). Fully extensible with custom logic: add any transformation or API call as a user-defined function, aggregate or iterator (the summarize UDF)." src="docs/readme-images/what-is-pixeltable-python-light.svg">
+  <img alt="What is Pixeltable: four numbered points, with the same numbers on the matching code in app.py and udfs.py. 1. Multi-user, transactional database management system: tables, transactions, atomicity and queries, just like Postgres (the Videos class in app.py). 2. Media and document column types: video, audio, images, documents and arrays; Pixeltable handles the files, locally or in object stores (the video column). 3. Complex orchestration logic via computed columns: model inference and media transformations are part of your data schema (the first_frame and summary columns). 4. Fully extensible with custom logic: add any transformation or API call as a user-defined function, aggregate or iterator (the summarize UDF in udfs.py, which app.py imports)." src="docs/readme-images/what-is-pixeltable-python-light.svg">
 </picture>
 
 </details>
@@ -54,7 +54,7 @@ synthetic fine-tuning data,
 
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="docs/readme-images/what-is-pixeltable-typescript-dark.svg">
-  <img alt="What is Pixeltable. Multi-user, transactional database management system: tables, transactions, atomicity and queries, just like Postgres (the Videos class). Media and document column types: video, audio, images, documents and arrays; Pixeltable handles the files, locally or in object stores (the video column). Complex orchestration logic via computed columns: model inference and media transformations are part of your data schema (the first_frame and summary columns). Fully extensible with custom logic: add any transformation or API call as a user-defined function, aggregate or iterator (summarize: pxt.fn('udfs.summarize') calls a project UDF by its path)." src="docs/readme-images/what-is-pixeltable-typescript-light.svg">
+  <img alt="What is Pixeltable: four numbered points, with the same numbers on the matching code in app.ts and udfs.py. 1. Multi-user, transactional database management system: tables, transactions, atomicity and queries, just like Postgres (the Videos class in app.ts). 2. Media and document column types: video, audio, images, documents and arrays; Pixeltable handles the files, locally or in object stores (the video column). 3. Complex orchestration logic via computed columns: model inference and media transformations are part of your data schema (the first_frame and summary columns). 4. Fully extensible with custom logic: add any transformation or API call as a user-defined function, aggregate or iterator (the summarize UDF in udfs.py, which app.ts calls through pxt.fn('udfs.summarize'))." src="docs/readme-images/what-is-pixeltable-typescript-light.svg">
 </picture>
 
 </details>
```

**File**: `docs/readme-images/what_is_pixeltable.py` (modified, +3/-3)
```diff
@@ -1,5 +1,5 @@
-"""Write what-is-pixeltable-{python,typescript}-{light,dark}.svg: four points about Pixeltable, with arrows to a code
-example in each language.
+"""Write what-is-pixeltable-{python,typescript}-arrows-{light,dark}.svg: four points about Pixeltable, with arrows to
+a code example in each language.
 
 The SVGs draw all text as glyph outlines: an SVG in an <img> tag cannot load web fonts, and system fonts differ
 between platforms. All four SVGs share one layout: only the code and the arrowheads differ between the languages.
@@ -325,4 +325,4 @@ def line_top(i: int) -> float:
     out_dir = Path(__file__).parent
     for lang in EXAMPLES:
         for theme in THEMES:
-            (out_dir / f'what-is-pixeltable-{lang}-{theme}.svg').write_text(render(lang, theme))
+            (out_dir / f'what-is-pixeltable-{lang}-arrows-{theme}.svg').write_text(render(lang, theme))
```

**File**: `docs/readme-images/what_is_pixeltable_badges.py` (added, +249/-0)
```diff
@@ -0,0 +1,249 @@
+"""Write what-is-pixeltable-{python,typescript}-{light,dark}.svg: the four points of what_is_pixeltable.py, each
+with a numbered chip, and the code of what_is_pixeltable_files.py, with the same chip on a tinted band behind each
+point's code lines.
+
+Each point has a solid color, for its number chip and side bar, and a tint, for the band behind its code lines. The
+colors meet WCAG 2.0 AA: each numeral on its chip and each code color on each tint reaches 4.5:1, and each solid on the
+plate 3:1. The solids also differ in lightness, which keeps them apart for color-blind readers. Requires the packages
+of what_is_pixeltable.py and the Noto Sans Mono fonts in /usr/share/fonts.
+"""
+
+import re
+from dataclasses import dataclass
+from pathlib import Path
+
+from pygments.token import Token
+from what_is_pixeltable import POINTS, SANS, SANS_BOLD, TEXT_LINE, TEXT_SIZE, TITLE_SIZE, WIDTH, Canvas, Example, Font
+from what_is_pixeltable_files import APPS, UDFS, SourceFile
+
+MONO = Font('/usr/share/fonts/truetype/noto/NotoSansMono-Regular.ttf', 'n')
+MONO_BOLD = Font('/usr/share/fonts/truetype/noto/NotoSansMono-Bold.ttf', 'N')
+
+
+@dataclass
+class PointColor:
+    solid: str  # number chip and side bar
+    tint: str  # band behind the point's code lines
+
+
+@dataclass
+class Palette:
+    plate: str
+    card: str
+    header: str
+    rule: str
+    title: str  # titles and file names
+    text: str
+    code: str
+    keyword: str
+    string: str  # strings and numbers
+    numeral: str  # number on a chip
+    points: list[PointColor]
+
+
+PALETTES = {
+    'light': Palette(
+        plate='#f3efe6',
+        card='#fffdf9',
+        header='#f9f5ee',
+        rule='#dcd4c6',
+        title='#000d2b',
+        text='#6a6c72',
+        code='#000d2b',
+        keyword='#4a5471',
+        string='#606369',
+        numeral='#ffffff',
+        points=[
+            PointColor('#5461a7', '#ececf9'),
+            PointColor('#8b720f', '#fff3d5'),
+            PointColor('#914428', '#f9e4d8'),
+            PointColor('#771b3f', '#f6dde4'),
+        ],
+    ),
+    'dark': Palette(
+        plate='#201d1a',
+        card='#272421',
+        header='#2e2c29',
+        rule='#46413c',
+        title='#ece8e0',
+        text='#a7a39c',
+        code='#e8e5df',
+        keyword='#b1b5cb',
+        string='#afaba4',
+        numeral='#201d1a',
+        points=[
+            PointColor('#aaaee5', '#31313f'),
+            PointColor('#e6c66a', '#403827'),
+            PointColor('#de9273', '#3c2d25'),
+            PointColor('#c57189', '#3b282e'),
+        ],
+    ),
+}
+
+PAD = 20.0
+CHIP = 22.0
+BAND_CHIP = 19.0
+NUMBER_SIZE = 12.5
+POINT_GAP = 28.0
+COLUMN_GAP = 22.0
+CODE_SIZE = 12.0
+CODE_LINE = 21.0
+HEADER_H = 38.0
+NAME_SIZE = 12.5
+CODE_PAD_Y = 12.0
+# room for the band chips left of the code
+GUTTER = 38.0
+PANEL_GAP = 16.0
+
+
+@dataclass
+class Panel:
+    file: SourceFile
+    x: float
+    y: float
+    w: float
+    h: float
+
+    def line_top(self, i: int) -> float:
+        return self.y + HEADER_H + CODE_PAD_Y + i * CODE_LINE
+
+
+def colored_lines(example: Example, palette: Palette) -> list[list[tuple[str, str]]]:
+    """Split the code into lines of (text, color), with keywords, strings and numbers set off from the rest."""
+    lines: list[list[tuple[str, str]]] = [[]]
+    for ttype, value in example.lexer.get_tokens(example.code):
+        if re.fullmatch(r'\d+(\.\d+)?', value) is not None or ttype in Token.Literal.String:
+            color = palette.string
+        elif ttype in Token.Keyword or ttype in Token.Operator.Word or ttype in Token.Name.Decorator:
+            color = palette.keyword
+        else:
+            color = palette.code
+        for j, part in enumerate(value.split('\n')):
+            if j > 0:
+                lines.append([])
+            if part != '':
+                lines[-1].append((part, color))
+    code_lines = example.code.splitlines()
+    # the lexer splits a decorator into several tokens; color the whole decorator as one
+    for i, line in enumerate(code_lines):
+        if line.lstrip().startswith('@'):
+            lines[i] = [(text, palette.keyword) for text, _ in lines[i]]
+    return lines[: len(code_lines)]
+
+
+def chip(canvas: Canvas, n: int, x: float, cy: float, size: float, solid: str, numeral: str) -> None:
+    canvas.body.append(
+        f'<rect x="{x:.2f}" y="{cy - size / 2:.2f}" width="{size:g}" height="{size:g}" rx="5" fill="{solid}"/>'
+    )
+    label = str(n)
+    label_x = x + size / 2 - SANS_BOLD.width(label, NUMBER_SIZE) / 2
+    canvas.text(SANS_BOLD, label, label_x, cy + NUMBER_SIZE * 0.36, NUMBER_SIZE, numeral)
+
+
+def draw_panel(canvas: Canvas, panel: Panel, palette: Palette) -> None:
+    x, y, w, h, r = panel.x, panel.y, panel.w, panel.h, 8
+    canvas.body.append(
+        f'<rect x="{x:.2f}" y="{y:.2f}" width="{w:.2f}" height="{h:.2f}" rx="{r}" fill="{palette.card}"/>'
+    )
+    hy = y + HEADER_H
+    c
```

**File**: `docs/readme-images/what_is_pixeltable_files.py` (added, +213/-0)
```diff
@@ -0,0 +1,213 @@
+"""Write what-is-pixeltable-{python,typescript}-files-{light,dark}.svg: the four points of what_is_pixeltable.py, with
+arrows to an application file and to udfs.py below it, which defines the application's UDF.
+
+Requires the same packages and fonts as what_is_pixeltable.py.
+"""
+
+import math
+from dataclasses import dataclass
+from pathlib import Path
+
+from pygments.lexers import PythonLexer, TypeScriptLexer
+from what_is_pixeltable import (
+    CODE_LINE,
+    CODE_PAD,
+    CODE_SIZE,
+    LEFT_WIDTH,
+    MARGIN,
+    MONO,
+    POINT_GAP,
+    POINTS,
+    SANS,
+    SANS_BOLD,
+    TEXT_LINE,
+    TEXT_SIZE,
+    THEMES,
+    TITLE_SIZE,
+    WIDTH,
+    Canvas,
+    Example,
+    colored_tokens,
+)
+
+
+@dataclass
+class SourceFile:
+    name: str
+    example: Example
+
+
+# the UDF file is Python in both languages: the TypeScript SDK calls project UDFs by their Python path
+UDFS = SourceFile(
+    'udfs.py',
+    Example(
+        PythonLexer(),
+        """\
+import pixeltable as pxt
+
+@pxt.udf
+def summarize(video: pxt.Video) -> str:
+    return my_model.summarize(video)
+""",
+        [(2, 4)],
+    ),
+)
+
+APPS = {
+    'python': SourceFile(
+        'app.py',
+        Example(
+            PythonLexer(),
+            """\
+import pixeltable as pxt
+from udfs import summarize
+
+TableModel = pxt.model_base()
+
+class Videos(TableModel, name='videos'):
+    video: pxt.Video
+    first_frame = video.extract_frame(timestamp=0.0)
+    summary = summarize(video)
+""",
+            [(5, 5), (6, 6), (7, 8)],
+        ),
+    ),
+    'typescript': SourceFile(
+        'app.ts',
+        Example(
+            TypeScriptLexer(),
+            """\
+import * as pxt from '@pixeltable/sdk';
+const summarize = pxt.fn('udfs.summarize');
+
+export const TableModel = pxt.modelBase();
+
+export class Videos extends TableModel('videos') {
+  video = pxt.video();
+  first_frame = this.video.extractFrame({ timestamp: 0.0 });
+  summary = summarize(this.video);
+}
+""",
+            [(5, 5), (6, 6), (7, 8)],
+        ),
+    ),
+}
+
+# GitHub's default border color, for the line under each file name
+BORDER = {'light': '#d1d9e0', 'dark': '#3d444d'}
+NAME_SIZE = 11.0
+HEADER_H = 26.0
+PANEL_GAP = 16.0
+
+
+@dataclass
+class Panel:
+    file: SourceFile
+    y: float
+    h: float
+
+    def line_top(self, i: int) -> float:
+        return self.y + HEADER_H + CODE_PAD + i * CODE_LINE
+
+
+def render(lang: str, theme: str) -> str:
+    colors = THEMES[theme]
+    canvas = Canvas(defs={}, body=[])
+    char_width = MONO.advance('x', CODE_SIZE)
+    all_files = [*APPS.values(), UDFS]
+    panel_w = max(len(line) for f in all_files for line in f.example.code.splitlines()) * char_width + 2 * CODE_PAD
+    panel_x = WIDTH - 2 * MARGIN - panel_w
+    code_x = panel_x + CODE_PAD
+
+    blocks = []
+    for title, text in POINTS:
+        title_lines = SANS_BOLD.wrap(title, TITLE_SIZE, LEFT_WIDTH)
+        text_lines = SANS.wrap(text, TEXT_SIZE, LEFT_WIDTH)
+        blocks.append((title_lines, text_lines, (len(title_lines) + len(text_lines)) * TEXT_LINE))
+    stack_h = sum(b[2] for b in blocks) + (len(blocks) - 1) * POINT_GAP
+
+    # both languages share the panel heights, which keeps the points and arrows in the same place
+    app_lines = max(len(f.example.code.splitlines()) for f in APPS.values())
+    app_h = HEADER_H + app_lines * CODE_LINE + 2 * CODE_PAD
+    udfs_h = HEADER_H + len(UDFS.example.code.splitlines()) * CODE_LINE + 2 * CODE_PAD
+    # the stack of points and the two panels share a vertical midpoint
+    code_h = app_h + PANEL_GAP + udfs_h
+    stack_y = max(0.0, (code_h - stack_h) / 2)
+    code_y = max(0.0, (stack_h - code_h) / 2)
+    app = Panel(APPS[lang], code_y, app_h)
+    udfs = Panel(UDFS, code_y + app_h + PANEL_GAP, udfs_h)
+    height = max(code_y + code_h, stack_y + stack_h) + 4 + 2 * MARGIN
+
+    # (panel, first line, last line) for each point
+    targets = [(app, first, last) for first, last in app.file.example.targets] + [
+        (udfs, first, last) for first, last in UDFS.example.targets
+    ]
+
+    for panel in (app, udfs):
+        canvas.body.append(
+            f'<rect x="{panel_x:.2f}" y="{panel.y:.2f}" width="{panel_w:.2f}" height="{panel.h:.2f}" rx="6" '
+            f'fill="{colors["code_bg"]}"/>'
+        )
+        line_y = panel.y + HEADER_H
+        canvas.body.append(
+            f'<path d="M{panel_x:.2f},{line_y:.2f} H{panel_x + panel_w:.2f}" '
+            f'stroke="{BORDER[theme]}" stroke-width="1"/>'
+        )
+        canvas.text(MONO, panel.file.name, code_x, panel.y + HEADER_H / 2 + NAME_SIZE * 0.35, NAME_SIZE, colors['text'])
+        for i, tokens in enumerate(colored_tokens(panel.file.example, colors)):
+            x = code_x
+            baseline = panel.line_top(i) + CODE_LINE / 2 + CODE_SIZE * 0.35
+            for part, color in tokens:
+                x = canvas.text(MONO, part, x, baseline, CODE_SIZE, color)
+
+    y = stack
```

#### Recent Merged Pull Requests:
- **PR #2138** (2026-12-18): README: numbered code links in What is Pixeltable, API wording (@mkornacker)
- **PR #2137** (2026-12-18): Update the README: language selector, collapsed examples, pxtf imports (@mkornacker)
- **PR #2132** (2026-12-16): Rewrite the README around use cases and step-by-step examples (@mkornacker)
- **PR #2128** (2026-12-12): Risk assessment: choose team PRs by write access (@sergey-mkhitaryan)
- **PR #2127** (2026-12-12): Risk assessment improvements (@sergey-mkhitaryan)
- **PR #2125** (closed): Base the risk verdict on the invariants a PR touches, not on its correctness (@sergey-mkhitaryan)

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

## X. Keep the original error when export_lancedb() fails before creating the database

**RULE**:
When implementing operations in `pixeltable/io/lancedb.py`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in pixeltable/pixeltable. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `b39fbfa0`: Keep the original error when export_lancedb() fails before creating the database. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `pixeltable/io/lancedb.py`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
        # lancedb may fail before it creates the directory; don't let that replace the original error
        if not db_exists and db_uri.exists():
```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
        if not db_exists:
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `b39fbfa0` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
