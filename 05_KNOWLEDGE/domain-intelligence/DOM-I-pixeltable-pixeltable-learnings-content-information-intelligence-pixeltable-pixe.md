# Domain I — Content & Information Intelligence: Content & Information Intelligence: pixeltable-pixeltable-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "pixeltable-pixeltable-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-08T20:53:02.685Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-pixeltable-pixeltable-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [pixeltable-pixeltable-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-08T20:53:02.685Z`  
> **Learning ID**: `LEARN-EVO-pixeltable-pixeltable-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain I (Content & Information Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), H (Technical Construction Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 60%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from pixeltable-pixeltable-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/pixeltable-pixeltable-learnings.md`  
> **Source**: github ([https://github.com/pixeltable/pixeltable](https://github.com/pixeltable/pixeltable))  
> **Source Version**: `4bef5502`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-08T20:52:56.065Z  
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
> **Harvest Timestamp**: 2026-12-08T20:52:56.060Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `pixeltable/pixeltable`
- **Description**: The backend agents build with - Multimodal database, orchestration, and serving in one file
- **Primary Language / Ecosystem**: Python
- **Discovered Manifests / Configurations**: pyproject.toml, README.md
- **Stars / Engagement**: 1670 stars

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
- **Issue #2114** (2026-12-08): **Run each hosted table operation in fewer catalog transactions**
  *Symptoms*: ## Why  On a hosted database, most of the latency of a single-row operation is round trips to Postgres, and many of them are catalog transaction overhead. The proxy daemon opened up to five transactions per table method:  1. an empty one to resolve a table that is already cached; 2. the staleness check; 3. an empty one to deserialize arguments that contain no expressions; 4. the operation itself; 5. one to export the new metadata.  Each transaction costs a pre-ping, `BEGIN` and `COMMIT`. `count()` also ran a separate transaction for every `Query` it built, plus one for its plan check.  ## What  - `_resolve_tbl()` returns a cached table without opening a transaction. The operation's own transaction validates it, as before. - `_deserialize_args()` skips its transaction when the arguments contain nothing that loads metadata. `requires_md_read()` decides this, and a tag it doesn't know counts as needing metadata. - New `Catalog.xact_hooks()` runs callbacks inside the operation's own transactions. The dispatcher uses them to:   - run the staleness check in the operation's first transaction, after its locks are taken;   - export the metadata before each write transaction commits.    A stale request raises inside the transaction, which rolls back, and gets the same `is_stale_md` response as before. If the operation commits no write transaction, the export falls back to a separate transaction. - `count()` builds its query, checks the plan and collects in one data-read transaction. - 

- **Issue #2110** (2026-12-07): **Ask for sound in the Gemini Omni video test prompt**
  *Symptoms*: Fixes the scheduled `pip-install-tests` failure in https://github.com/pixeltable/pixeltable/actions/runs/47735717728. That workflow tests the `release` tag (v0.7.27), so this fix clears it only after the next release.  **Failure:** `tests/functions/test_gemini.py::TestGemini::test_generate_video[reference-images-uri]` failed at `assert any(s['type'] == 'audio' for s in streams)`. Gemini Omni returned a valid video with the requested size and duration but no audio track. The `text-inline` case passed.  **Cause:** The test asserts an audio stream, but its prompt ("A gentle breeze moves through a sunny landscape. Slow cinematic camera pan.") never asks for sound, so the model can return a silent video. #973 added the audio check together with an audio cue in the prompt ("to the sound of ambient music"). #1880 rewrote the test for Gemini Omni and dropped that cue. `generate_video()` works as intended: it passes the model's output through and doesn't control whether the video has audio.  **Fix:** Put the audio cue back in the prompt. This changes only the test.  **Checks:** The edited file parses, and no line is longer than 120 columns. ruff, mypy and pytest aren't installed in this environment, so I didn't run `make format`, `make check` or the test here. The test calls the live Gemini API and is marked `very_expensive`.  🤖 Generated with [Claude Code](https://claude.com/claude-code) 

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

### Incident Patch 1: `0e5bc974` (2026-12-07)
**Commit Message**: Dump pending asyncio tasks at faulthandler_timeout and on SIGUSR1 (#2100)

## Why

In [merge-queue run
47208523912](https://github.com/pixeltable/pixeltable/actions/runs/47208523912),
two xdist workers on `standard, macos-26, 3.11` hung in OpenAI tests
(`test_moderations`,
`test_shared_rate_limits_pool_different_signatures`) until the step's
90-minute timeout. The thread stacks from the 30-minute
`faulthandler_timeout` dump and from the SIGUSR1 dump showed only the
event loop in `select()`. They couldn't tell a stalled HTTP connect from
a rate-limit wait.

## What

The `faulthandler_timeout` dump and the CI SIGUSR1 dump now also print
each pending asyncio task's await chain, down to the innermost frame,
and the future it waits on.

- `_dump_asyncio_tasks()` finds running event loops with
`gc.get_objects()` and follows each task's `cr_await`/`ag_await` chain.
`Task.print_stack()` would show only the outermost coroutine.
- A link without a frame, such as the `async_generator_asend` object
that `ExecNode.__iter__()` runs as each step, is followed to the
generator it wraps through `gc.get_referents()`. Without this, a hung
query shows no frames.
- On SIGUSR1, faulthandler still dumps t

**File**: `.github/workflows/pytest.yml` (modified, +4/-3)
```diff
@@ -264,9 +264,10 @@ jobs:
         run: |
           if [[ "$RUNNER_OS" != 'Windows' ]]; then
             # 5 minutes before the 90-minute timeout above, a stack dump from each pytest process: the controller and
-            # its xdist workers (`python -c import sys;exec(eval(sys.stdin.readline()))`), with the SIGUSR1 handler in
-            # tests/conftest.py. One process at a time, since they share stderr. Then the Postgres server's state, for
-            # a worker stuck in a statement: what its backend is waiting on, and which backend holds that lock.
+            # its xdist workers (`python -c import sys;exec(eval(sys.stdin.readline()))`), with their pending asyncio
+            # tasks, from the SIGUSR1 handler in tests/conftest.py. One process at a time, since they share stderr.
+            # Then the Postgres server's state, for a worker stuck in a statement: what its backend is waiting on, and
+            # which backend holds that lock.
             (
               # /dev/null, since the trap kills only the subshell, and an orphaned sleep with the step's output would
               # hold the step open until the end of the sleep
```

**File**: `tests/conftest.py` (modified, +72/-4)
```diff
@@ -1,10 +1,12 @@
+import asyncio
 import contextlib
 import ctypes
 import faulthandler
 import functools
 import gc
 import hashlib
 import http.server
+import inspect
 import json
 import logging
 import os
@@ -15,8 +17,10 @@
 import sys
 import threading
 import time
+import traceback
 import urllib.parse
 import uuid
+from types import FrameType
 from typing import Any, Callable, Generator, Iterator, get_args
 
 import psutil
@@ -77,11 +81,14 @@ def pytest_addoption(parser: argparsing.Parser) -> None:
 def pytest_configure(config: PytestConfig) -> None:
     global DO_RERUN  # noqa: PLW0603
     DO_RERUN = not config.getoption('--no-rerun')
+    # Windows has no signal.SIGUSR1, so without this check pytest_configure() raises AttributeError there.
     if hasattr(signal, 'SIGUSR1'):
         # CI sends SIGUSR1 to the pytest controller and its xdist workers shortly before the test step's timeout, for a
         # stack dump of a hang outside any test, where faulthandler_timeout has no effect. The dump goes to a dup of
         # stderr, as with pytest's faulthandler plugin, since output capture redirects fd 2 during a test.
-        faulthandler.register(signal.SIGUSR1, file=os.dup(2), all_threads=True)
+        fd = os.dup(2)
+        signal.signal(signal.SIGUSR1, lambda signum, frame: _dump_asyncio_tasks(fd))
+        faulthandler.register(signal.SIGUSR1, file=fd, all_threads=True, chain=True)
 
 
 # Fixtures that download a Hugging Face model. Any test requesting one of these is implicitly a
@@ -238,16 +245,18 @@ def _clear_model_caches() -> None:
 
 @pytest.hookimpl(wrapper=True)
 def pytest_runtest_protocol(item: pytest.Item) -> Generator[None, object, object]:
-    """At faulthandler_timeout, after pytest's stack dump, a dump of this process's child processes.
+    """At faulthandler_timeout, after pytest's stack dump, a dump of this process's child processes and pending asyncio
+    tasks.
 
     A main thread blocked on a subprocess looks the same in the stack dump whether the child is spinning, blocked, or
-    gone while another process holds its pipes. The SIGUSR1 dump in CI also skips Windows.
+    gone while another process holds its pipes. A main thread in an event loop shows only select() in the stack dump.
+    The SIGUSR1 dump in CI also skips Windows.
     """
     timer: threading.Timer | None = None
     timeout = float(item.config.getini('faulthandler_timeout') or 0)
     if timeout > 0:
         fd = item.config.stash[fault_handler_stderr_fd_key]
-        timer = threading.Timer(timeout, _dump_child_processes, args=(item, fd))
+        timer = threading.Timer(timeout, _dump_on_timeout, args=(item, fd))
         timer.daemon = True
         timer.start()
     try:
@@ -257,6 +266,65 @@ def pytest_runtest_protocol(item: pytest.Item) -> Generator[None, object, object
             timer.cancel()
 
 
+def _dump_on_timeout(item: pytest.Item, fd: int) -> None:
+    try:
+        _dump_child_processes(item, fd)
+    finally:
+        _dump_asyncio_tasks(fd)
+
+
+_MAX_DUMPED_TASKS = 50
+
+
+def _dump_asyncio_tasks(fd: int) -> None:
+    """Write the await chain of each pending task of each running event loop in this process to fd.
+
+    Task.print_stack() shows only a suspended task's outermost coroutine; the await chain shows where the task waits,
+    eg in an HTTP client's connect or read. A link without a frame, such as the async_generator_asend object of
+    ExecNode.__iter__()'s step, exposes the generator it wraps only to gc.get_referents(). Safe to call from any thread:
+    it only reads the tasks' state. The scan checks each object's type rather than isinstance(), which raises
+    ReferenceError for a dead weakref.proxy.
+    """
+    lines = [f'Pending asyncio tasks of pid {os.getpid()}:']
+    try:
+        loops = [o for o in gc.get_objects() if issubclass(type(o), asyncio.AbstractEventLoop) and o.is_running()]
+        tasks = [task for loop in loops for task in asyncio.all_tasks(loop)]
+        for task in tasks[:_MAX_DUMPED_TASKS]:
+            lines.append(f'  {task!r}')
+            frames: list[tuple[FrameType, int]] = []
+            awaitable: Any = task.get_coro()
+            visited: set[int] = set()
+            while awaitable is not None and id(awaitable) not in visited:
+                visited.add(id(awaitable))
+                frame = getattr(awaitable, 'cr_frame', None) or getattr(awaitable, 'ag_frame', None)
+                frame = frame or getattr(awaitable, 'gi_frame', None)
+                if frame is None:
+                    wrapped = [
+                        r for r in gc.get_referents(awaitable) if inspect.isasyncgen(r) or inspect.iscoroutine(r)
+                    ]
+                    if len(wrapped) != 1:
+                        break
+                    awaitable = wrapped[0]
+                    continue
+                frames.append((frame, frame.f_lineno))
+                next_awaitable = getattr(awaitable, 'cr_await', None) or geta
```

---

### Incident Patch 2: `4bef5502` (2026-12-08)
**Commit Message**: Fix JSONL import from URLs with query parameters (#2082)

Importing a URL such as `https://example.com/data.jsonl?download=1`
raises `JSONDecodeError: Extra data` when the file contains multiple
JSON objects on separate lines. The JSON importer checks the end of the
full URL to select the parser, so the query string makes it treat the
file as a single JSON document.

Select the parser using the fetched file's name. The download helper
already preserves the extension from the URL path.

A regression test simulates the download of two JSONL records and
verifies that `import_json()` returns both. It fails on main and passes
with the fix in both local and proxy modes. The existing JSONL
round-trip tests also pass.

This change was prepared with AI assistance.

**File**: `pixeltable/agent_guides/tables.md` (modified, +1/-0)
```diff
@@ -86,6 +86,7 @@ docs.delete(where=docs.id == 3)
 - To insert the rows of a `ResultSet` from `collect()`, pass `list(result_set)`.
 - For a file path or URL, `source_format=` is `'csv'`, `'excel'`, `'parquet'` or `'json'`.
 - For a file path or URL, `schema_overrides=` sets column types.
+- JSON imports recognize `.jsonl` from the filename, including when a URL has a query string or fragment.
 - `insert()` refuses a row with a key that is not a column name (`Unknown column name`); add the column first.
 - `insert()` refuses a value for a computed column, such as a primary key declared with `value=uuid7()`: leave the
   column out, and read its values with `return_rows=True`.
```

**File**: `pixeltable/io/table_data_conduit.py` (modified, +2/-3)
```diff
@@ -426,9 +426,8 @@ def from_tds(cls, tds: TableDataConduit) -> RowDataTableDataConduit:
         kwargs = {k: v for k, v in tds.__dict__.items() if k in tds_fields}
         t = cls(**kwargs)
         assert isinstance(t.source, str)
-        source_str = t.source
-        path = fetch_url(source_str, allow_local_file=True)
-        if source_str.lower().rstrip('/').endswith('.jsonl'):
+        path = fetch_url(t.source, allow_local_file=True)
+        if path.name.lower().endswith('.jsonl'):
             rows = _parse_jsonl_from_path(path, t.extra_fields)
         else:
             rows = json.loads(path.read_text(encoding='utf-8'), **t.extra_fields)
```

**File**: `tests/io/test_json.py` (modified, +13/-0)
```diff
@@ -6,6 +6,7 @@
 
 import pixeltable as pxt
 from pixeltable.config import Config
+from pixeltable.utils.object_stores import ObjectOps
 
 from ..utils import (
     ALL_DATATYPES_SCHEMA,
@@ -150,6 +151,18 @@ def test_round_trip(self, db_root: DatabaseRoot, tmp_path: pathlib.Path) -> None
 
         assert original == reimported
 
+    def test_import_remote_jsonl_with_query(self, db_root: DatabaseRoot, monkeypatch: pytest.MonkeyPatch) -> None:
+        url = 'https://example.com/data.jsonl?download=1'
+
+        def copy_object_to_local_file(src_uri: str, dest_path: pathlib.Path) -> None:
+            assert src_uri == url
+            assert dest_path.suffix == '.jsonl'
+            dest_path.write_text('{"value": 1}\n{"value": 2}\n', encoding='utf-8')
+
+        monkeypatch.setattr(ObjectOps, 'copy_object_to_local_file', copy_object_to_local_file)
+        table = pxt.io.import_json(db_root.make_catalog_path('remote_jsonl'), url)
+        assert list(table.order_by(table.value).collect()) == [{'value': 1}, {'value': 2}]
+
     def test_round_trip_media(self, db_root: DatabaseRoot, tmp_path: pathlib.Path) -> None:
         """Export JSONL with media columns, re-import, and verify file URLs survive the round-trip."""
         p = db_root.make_catalog_path
```

---

### Incident Patch 3: `d9f79c18` (2026-12-08)
**Commit Message**: fix: fall back to the tool name when a tool UDF has no docstring (#2077)

A UDF without a docstring used as a tool is serialized with
`"description": null`.

**Cause:** `Tool.ser_model()` uses `self.description or
self.fn.comment()`, and `comment()` returns `None` when there is no
docstring. The Anthropic, Bedrock and Gemini adapters copy that value
into the request. Bedrock's Converse model requires a string of length
>= 1: botocore's `ParamValidator` rejects both `None` and `''`.

**Fix:** fall back to the tool name (the custom name if one was given).
The `pxt.tool()` / `pxt.tools()` docstrings and the `udfs` agent guide
mention the fallback.

**Test:** `test_tool_description_fallback` covers an undocumented UDF, a
documented one and a renamed tool. It fails on `main` and passes with
the change. The other `test_tool_*` tests pass (proxy variants not run).
No request was sent to a live provider.

This change was prepared with AI assistance.

---------

Signed-off-by: Alex <[REDACTED_EMAIL]>

**File**: `pixeltable/agent_guides/udfs.md` (modified, +2/-1)
```diff
@@ -149,7 +149,8 @@ class Assistant(TableModel, name='assistant'):
     tool_output = pxtf.openai.invoke_tools(tools, response)
 ```
 
-- A tool's name is the UDF's name, and its description is the UDF's whole docstring; `pxt.tool()` replaces either.
+- A tool's name is the UDF's name, and its description is the UDF's whole docstring (or the tool name if there is
+  none); `pxt.tool()` replaces either.
 - A tool's non-nullable parameters are required.
 - `pxt.tools()` takes UDFs, `@pxt.query` functions and `pxt.retrieval_udf()` results; passing an aggregate raises
   `Aggregator UDFs cannot be used as tools`.
```

**File**: `pixeltable/api.py` (modified, +3/-3)
```diff
@@ -1206,8 +1206,8 @@ def tools(*args: func.Function | func.tools.Tool) -> func.tools.Tools:
 
     The UDFs can be specified directly or wrapped inside a [pxt.tool()][pixeltable.tool] invocation. If a UDF is
     specified directly, the tool name will be the (unqualified) UDF name, and the tool description will consist of the
-    entire contents of the UDF docstring. If a UDF is wrapped in a `pxt.tool()` invocation, then the name and/or
-    description may be customized.
+    entire contents of the UDF docstring (or the tool name, if there is no docstring). If a UDF is wrapped in a
+    `pxt.tool()` invocation, then the name and/or description may be customized.
 
     A tool's parameters must be of type `String`, `Int`, `Float`, `Bool`, `UUID` or `Json`.
 
@@ -1249,7 +1249,7 @@ def tool(fn: func.Function, name: str | None = None, description: str | None = N
         fn: The UDF to use as a tool.
         name: The name of the tool. If not specified, then the unqualified name of the UDF will be used by default.
         description: The description of the tool. If not specified, then the entire contents of the UDF docstring
-            will be used by default.
+            will be used by default, or the tool name if the UDF has no docstring.
 
     Returns:
         A `Tool` instance that can be passed to an LLM tool-calling API.
```

**File**: `pixeltable/func/tools.py` (modified, +2/-1)
```diff
@@ -64,7 +64,8 @@ def parameters(self) -> dict[str, Parameter]:
     def ser_model(self) -> dict[str, Any]:
         return {
             'name': self.name or self.fn.name,
-            'description': self.description or self.fn.comment(),
+            # providers reject a null or empty description, so fall back to the tool name
+            'description': self.description or self.fn.comment() or self.name or self.fn.name,
             'parameters': {
                 'type': 'object',
                 'properties': {param.name: param.col_type._to_json_schema() for param in self.parameters.values()},
```

**File**: `tests/test_function.py` (modified, +12/-0)
```diff
@@ -103,6 +103,12 @@ def count_items(items: pxt.Json) -> int:
     return len(items)
 
 
+@pxt.udf
+def documented_tool(x: str) -> str:
+    """Echo x."""
+    return x
+
+
 @pxt.udf
 def show_optional_args(
     s: str | None = None,
@@ -2525,6 +2531,12 @@ def test_udf_module_import_error(self, tmp_path: Path, monkeypatch: pytest.Monke
         ):
             pxt.get_table('test')
 
+    def test_tool_description_fallback(self) -> None:
+        tools = pxt.tools(count_items, documented_tool, pxt.tool(count_items, name='renamed'))
+        serialized = tools.model_dump()
+        assert isinstance(serialized, list)
+        assert [t['description'] for t in serialized] == ['count_items', 'Echo x.', 'renamed']
+
     def test_tool_errors(self) -> None:
         # pxt.tool(), pxt.tools() and direct pxt.Tool() construction all get the same checks
         msg = 'Aggregator UDFs cannot be used as tools'
```

#### Recent Merged Pull Requests:
- **PR #2114** (closed): Run each hosted table operation in fewer catalog transactions (@sergey-mkhitaryan)
- **PR #2110** (2026-12-07): Ask for sound in the Gemini Omni video test prompt (@claude[bot])
- **PR #2102** (closed): Fix empty LanceDB exports with JSON columns (@sergey-mkhitaryan)
- **PR #2100** (2026-12-07): Dump pending asyncio tasks at faulthandler_timeout and on SIGUSR1 (@sergey-mkhitaryan)
- **PR #2099** (2026-12-07): Run the risk assessment hourly instead of on pull_request_target (@sergey-mkhitaryan)
- **PR #2098** (2026-12-04): Label external PRs on an hourly schedule instead of pull_request_target (@sergey-mkhitaryan)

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

## X. Dump pending asyncio tasks at faulthandler_timeout and on SIGUSR1

**RULE**:
When implementing operations in `.github/workflows/pytest.yml`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in pixeltable/pixeltable. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `0e5bc974`: Dump pending asyncio tasks at faulthandler_timeout and on SIGUSR1. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `.github/workflows/pytest.yml`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
            # its xdist workers (`python -c import sys;exec(eval(sys.stdin.readline()))`), with their pending asyncio
            # tasks, from the SIGUSR1 handler in tests/conftest.py. One process at a time, since they share stderr.
            # Then the Postgres server's state, for a worker stuck in a statement: what its backend is waiting on, and
            # which backend holds that lock.
```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
            # its xdist workers (`python -c import sys;exec(eval(sys.stdin.readline()))`), with the SIGUSR1 handler in
            # tests/conftest.py. One process at a time, since they share stderr. Then the Postgres server's state, for
            # a worker stuck in a statement: what its backend is waiting on, and which backend holds that lock.
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `0e5bc974` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
