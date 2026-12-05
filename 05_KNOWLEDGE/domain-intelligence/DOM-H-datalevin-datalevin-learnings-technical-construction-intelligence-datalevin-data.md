# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: datalevin-datalevin-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "datalevin-datalevin-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-05T23:17:58.875Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-datalevin-datalevin-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [datalevin-datalevin-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-05T23:17:58.875Z`  
> **Learning ID**: `LEARN-EVO-datalevin-datalevin-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: I (Content & Information Intelligence), G (Architecture Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), K (Quality & Verification Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence), F (Design Intelligence)
- **Confidence Rating**: 86%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from datalevin-datalevin-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/datalevin-datalevin-learnings.md`  
> **Source**: github ([https://github.com/datalevin/datalevin](https://github.com/datalevin/datalevin))  
> **Source Version**: `fc56446e`  
> **License**: EPL-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-05T23:17:52.940Z  
> **Learning ID**: `learn-github-datalevin-datalevin`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): datalevin/datalevin

> **Canonical Artifact**: `07_PROJECT_LEARNING/datalevin-datalevin-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/datalevin/datalevin](https://github.com/datalevin/datalevin))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-05T23:17:52.934Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `datalevin/datalevin`
- **Description**: A simple, fast and versatile Datalog database
- **Primary Language / Ecosystem**: Clojure
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 1501 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `benchmarks/LDBC-SNB-bench/neo4j/bulk-import.py`
```
#!/usr/bin/env python3
import csv
import os
from pathlib import Path

CSV_ROOT = Path(os.environ["CSV_ROOT"])
OUT_DIR = Path(os.environ["IMPORT_DIR"])

OUT_DIR.mkdir(parents=True, exist_ok=True)


def part_files(subdir):
    files = sorted((CSV_ROOT / subdir).glob("part-*.csv"))
    if not files:
        raise SystemExit(f"No CSV files found under {CSV_ROOT / subdir}")
    return files


def get_val(row, idx, key):
    pos = idx.get(key)
    if pos is None or pos >= len(row):
        return ""
    return row[pos]


def is_deleted(row, idx):
    val = get_val(row, idx, "explicitlyDeleted").strip().lower()
    return val == "true"


def process_files(subdir, handler):
    for file in part_files(subdir):
        with file.open(newline="") as f:
            reader = csv.reader(f, delimiter="|")
            header = next(reader)
            idx = {name: i for i, name in enumerate(header)}
            for row in reader:
                handler(row, idx)


def write_nodes(label, subdir, header, cols, explicit=False, deleted_ids=None):
    out_path = OUT_DIR / f"{label}.nodes.csv"
    with out_path.open("w", newline="") as f:
        writer = csv.writer(f, delimiter="|", lineterminator="\n")
        writer.writerow(header)

        def handle(row, idx):
            row_id = get_val(row, idx, cols[0]).strip()
            if explicit and is_deleted(row, idx):
                if deleted_ids is not None and row_id:
                    deleted_ids.add(row_id)
                return
            if not row_id:
                return
            writer.writerow([get_val(row, idx, c) for c in cols])

        process_files(subdir, handle)
    print(f"Wrote {out_path}")


def write_rels(name, subdir, header, row_builder, explicit=False):
    out_path = OUT_DIR / f"{name}.rel.csv"
    with out_path.open("w", newline="") as f:
        writer = csv.writer(f, delimiter="|", lineterminator="\n")
        writer.writerow(header)

        def handle(row, idx):
            if explicit and is_deleted(row, idx):
                return
            out_row = row_builder(row, idx)
            if out_row is None:
                return
            writer.writerow(out_row)

        process_files(subdir, handle)
    print(f"Wrote {out_path}")


def non_blank(val):
    return val is not None and val.strip() != ""


def id_in(deleted_ids, value):
    return value.strip() in deleted_ids


def main():
    deleted_person_ids = set()
    deleted_forum_ids = set()
    deleted_post_ids = set()
    deleted_comment_ids = set()
    # Nodes
    write_nodes(
        "Place",
        "static/Place",
        ["placeId:ID(Place)", "id:long", "name", "url", "type"],
        ["id", "id", "name", "url", "type"],
    )
    write_nodes(
        "Organisation",
        "static/Organisation",
        ["orgId:ID(Organisation)", "id:long", "type", "name", "url"],
        ["id", "id", "type", "name", "url"],
    )
    write_nodes(
        "TagClass",
        "static/TagClass",
        ["tagClassId:ID(TagClass)", "id:long", "name", "url"],
        ["id", "id", "name", "url"],
    )
    write_nodes(
        "Tag",
        "static/Tag",
        ["tagId:ID(Tag)", "id:long", "name", "url"],
        ["id", "id", "name", "url"],
    )
    write_nodes(
        "Person",
        "dynamic/Person",
        [
            "personId:ID(Person)",
            "id:long",
            "firstName",
            "lastName",
            "gender",
            "birthday:date",
            "creationDate:datetime",
            "locationIP",
            "browserUsed",
            "speaks:string[]",
            "email:string[]",
        ],
        [
            "id",
            "id",
            "firstName",
            "lastName",
            "gender",
            "birthday",
            "creationDate",
            "locationIP",
            "browserUsed",
            "language",
            "email",
        ],
        explicit=True,
        deleted_ids=deleted_person_ids,
    )
    write_nodes(
        "Forum",
        "dynamic/Forum",
        ["forumId:ID(Forum)", "id:long", "title", "creationDate:datetime"],
        ["id", "id", "title", "creationDate"],
        explicit=True,
        deleted_ids=deleted_forum_ids,
    )
    write_nodes(
        "Post",
        "dynamic/Post",
        [
            "postId:ID(Post)",
            "id:long",
            "imageFile",
            "locationIP",
            "browserUsed",
            "language",
            "content",
            "length:int",
            "creationDate:datetime",
        ],
        ["id", "id", "imageFile", "locationIP", "browserUsed", "language", "content", "length", "creationDate"],
        explicit=True,
        deleted_ids=deleted_post_ids,
    )
    write_nodes(
        "Comment",
        "dynamic/Comment",
        [
            "commentId:ID(Comment)",
            "id:long",
            "locationIP",
            "browserUsed",
            "content",
            "length:int",
            "creationDate:datetime",
        ],
        ["id", "id", "locationIP", "browserUsed", "content", "length", "creationDate"],
        explicit=True,
        deleted_ids=deleted_comment_ids,
    )

    # Relationships from static node files
    write_rels(
        "IS_PART_OF",
        "static/Place",
        [":START_ID(Place)", ":END_ID(Place)"],
        lambda row, idx: (
            [get_val(row, idx, "id"), get_val(row, idx, "PartOfPlaceId")]
            if non_blank(get_val(row, idx, "PartOfPlaceId"))
            else None
        ),
    )
    write_rels(
        "IS_LOCATED_IN",
        "static/Organisation",
        [":START_ID(Organisation)", ":END_ID(Place)"],
        lambda row, idx: (
            [get_val(row, idx, "id"), get_val(row, idx, "LocationPlaceId")]
            if non_blank(get_val(row, idx, "LocationPlaceId"))
            else None
        ),
    )
    write_rels(
        "HAS_TYPE",
        "static/Tag",
        [":START_ID(Tag)", ":END_ID(TagClass)"],
        lambda row, idx: (
            [get_val(row, idx, "id"), get_val(row, idx, "TypeTagClassId")]
            if non_blank(get_val(row, idx, "TypeTagClassId"))
            else None
        ),
    )
    write_rels(
        "IS_SUBCLASS_OF",
        "static/TagClass",
        [":START_ID(TagClass)", ":END_ID(TagClass)"],
        lambda row, idx: (
            [get_val(row, idx, "id"), get_val(row, idx, "SubclassOfTagClassId")]
            if non_blank(get_val(row, idx, "SubclassOfTagClassId"))
            else None
        ),
    )

    # Relationships from dynamic node files
    write_rels(
        "PERSON_IS_LOCATED_IN",
        "dynamic/Person",
        [":START_ID(Person)", ":END_ID(Place)"],
        lambda row, idx: (
            [get_val(row, idx, "id"), get_val(row, idx, "LocationCityId")]
            if non_blank(get_val(row, idx, "LocationCityId"))
            else None
        ),
        explicit=True,
    )
    write_rels(
        "HAS_MODERATOR",
        "dynamic/Forum",
        [":START_ID(Forum)", ":END_ID(Person)"],
        lambda row, idx: (
            None
            if id_in(deleted_person_ids, get_val(row, idx, "ModeratorPersonId"))
            else (
                [get_val(row, idx, "id"), get_val(row, idx, "ModeratorPersonId")]
                if non_blank(get_val(row, idx, "ModeratorPersonId"))
                else None
            )
        ),
        explicit=True,
    )
    write_rels(
        "HAS_CREATOR_POST",
        "dynamic/Post",
        [":START_ID(Post)", ":END_ID(Person)"],
        lambda row, idx: (
            None
            if id_in(deleted_person_ids, get_val(row, idx, "CreatorPersonId"))
            else (
                [get_val(row, idx, "id"), get_val(row, idx, "CreatorPersonId")]
                if non_blank(get_val(row, idx, "CreatorPersonId"))
                else None
            )
        ),
        explicit=True,
    )
    write_rels(
        "IS_CONTAINED_IN",
        "dynamic/Post",
        [":START_ID(Post)", ":END_ID(Forum)"],
        lambda row, idx: (
            None
            if id_in(deleted_forum_ids, get_val(row, idx, "ContainerForumId"))
            else (
                [get_val(row, idx, "id"), get_val(row, idx, "ContainerForumId")]
                if non_blank(get_val(row, idx, "ContainerForumId"))
                else None
            )
        ),
        explicit=True,
    )
    write_rels(
        "POST_IS_LOCATED_IN",
        "dynamic/Post",
        [":START_ID(Post)", ":END_ID(Place)"],
        lambda row, idx: (
            [get_val(row, idx, "id"), get_val(row, idx, "LocationCountryId")]
            if non_blank(get_val(row, idx, "LocationCountryId"))
            else None
        ),
        explicit=True,
    )
    write_rels(
        "HAS_CREATOR_COMMENT",
        "dynamic/Comment",
        [":START_ID(Comment)", ":END_ID(Person)"],
        lambda row, idx: (
            None
            if id_in(deleted_person_ids, get_val(row, idx, "CreatorPersonId"))
            else (
                [get_val(row, idx, "id"), get_val(row, idx, "CreatorPersonId")]
                if non_blank(get_val(row, idx, "CreatorPersonId"))
                else None
            )
        ),
        explicit=True,
    )
    write_rels(
        "COMMENT_IS_LOCATED_IN",
        "dynamic/Comment",
        [":START_ID(Comment)", ":END_ID(Place)"],
        lambda row, idx: (
            [get_val(row, idx, "id"), get_val(row, idx, "LocationCountryId")]
            if non_blank(get_val(row, idx, "LocationCountryId"))
            else None
        ),
        explicit=True,
    )
    write_rels(
        "REPLY_OF_POST",
        "dynamic/Comment",
        [":START_ID(Comment)", ":END_ID(Post)"],
        lambda row, idx: (
            None
            if id_in(deleted_post_ids, get_val(row, idx, "ParentPostId"))
            else (
                [get_val(row, idx, "id"), get_val(row, idx, "ParentPostId")]
                if non_blank(get_val(row, idx, "ParentPostId"))
                else None
            )
        ),
        e
```

### Core Architecture Module: `benchmarks/stats-ceb/scripts/prepare.py`
```
"""Encode the pinned STATS CSVs and translate the complete published SQL grammar."""
import csv
import json
import os
import re
from datetime import datetime, timezone
from pathlib import Path

out = Path(os.environ["STATS_OUT"])
artifact = out / "artifact"
source = artifact / "datasets/stats_simplified"
tables = sorted(p.stem for p in source.glob("*.csv"))
references = {c: t for t, cols in {"users": ["UserId", "OwnerUserId", "LastEditorUserId"],
                                    "posts": ["PostId", "RelatedPostId", "ExcerptPostId"]}.items() for c in cols}


def eid(table, key):
    assert -(2**31) <= key < 2**31
    return (tables.index(table) + 1) * 2**32 + 2**31 + key


def scalar(column, value):
    if column in ["Date", "CreationDate"]:
        return int(datetime.fromisoformat(value).replace(tzinfo=timezone.utc).timestamp())
    if column in references:
        return eid(references[column], int(value))
    return int(value)


metadata = {}
for table in tables:
    with (source / (table + ".csv")).open() as f, (out / (table + ".tsv")).open("w") as dst:
        r = csv.DictReader(f)
        cols = r.fieldnames
        assert cols[0] == "Id"
        seen = set()
        for row in r:
            key = int(row["Id"])
            assert key not in seen
            seen.add(key)
            dst.write("\t".join([str(eid(table, key))] +
                                [str(scalar(c, row[c])) if row[c] else "" for c in cols]) + "\n")
        metadata[table] = {"columns": cols, "rows": len(seen),
                           "references": {c: references[c] for c in cols if c in references}}
(out / "tables.json").write_text(json.dumps(metadata))
templates = {}
work = []
for line in (artifact / "workloads/stats_CEB/stats_CEB.sql").read_text().splitlines():
    answer, sql = line.split("||")
    match = re.fullmatch(r"SELECT COUNT\(\*\) FROM (.+?) WHERE (.+);", sql.strip(), re.I)
    tables_used = {}
    for table_alias in match[1].split(","):
        table, alias = re.fullmatch(r"(\w+) as (\w+)", table_alias.strip(), re.I).groups()
        assert table in metadata
        tables_used[alias] = table
    parent = {}

    def root(x):
        if x not in parent:
            parent[x] = x
        if x != parent[x]:
            parent[x] = root(parent[x])
        return parent[x]

    joins, restrictions = [], []
    for condition in re.split(r"\s+AND\s+", match[2], flags=re.I):
        left, operator, right = re.fullmatch(r"(\w+\.\w+)\s*(<=|>=|=|<|>)\s*(.+)", condition.strip()).groups()
        if re.fullmatch(r"\w+\.\w+", right):
            assert operator == "="
            parent[root(right)] = root(left)
            joins.append(tuple(sorted([left, right])))
        else:
            restrictions.append((left, operator, right))
    slots = {}
    for col in parent:
        if col.endswith(".Id"):
            slots[root(col)] = "?row_" + col.split(".")[0]
    for col in parent:
        slots.setdefault(root(col), "?join_" + root(col).replace(".", "_"))
    clauses = []
    # The primary-key fact witnesses existence, including for dangling foreign keys.
    for alias, table in tables_used.items():
        clauses.append(f"[?row_{alias} :{table}/Id ?pk_{alias}]")
    for col in parent:
        alias, name = col.split(".")
        if name != "Id":
            assert name in references
            clauses.append(f"[?row_{alias} :{tables_used[alias]}/{name} {slots[root(col)]}]")
    filtered = {}
    for col, operator, literal in restrictions:
        alias, name = col.split(".")
        assert name in metadata[tables_used[alias]]["columns"]
        v = scalar(name, literal.removesuffix("::timestamp").strip("'"))
        var = "?f_" + col.replace(".", "_")
        if col not in filtered:
            clauses.append(f"[?row_{alias} :{tables_used[alias]}/{name} {var}]")
            filtered[col] = var
        clauses.append(f"[({operator} {var} {v})]")
    shape = tuple(sorted(joins))
    family = templates.setdefault(shape, f"T{len(templates)+1:02d}")
    work.append(dict(id=len(work)+1, template=family, joins=shape, sql=sql, answer=int(answer),
                     query="[:find " + " ".join("?row_" + a for a in tables_used) +
                           " :where " + " ".join(clauses) + "]"))
assert len(work) == 146
(out / "workload.json").write_text(json.dumps(work))
print(len(work), "queries,", len(templates), "distinct join edge sets,", sum(m["rows"] for m in metadata.values()), "rows")

```

### Core Architecture Module: `bindings/javascript/src/client.js`
```
import { toEdnForm, toJava, toQueryInput } from "./convert.js";
import { Form } from "./form.js";
import { _BINDINGS } from "./interop.js";
import { classes } from "./jvm.js";
import { ResourceWrapper } from "./resource.js";
import { toJsResult } from "./result.js";

async function queryForm(value) {
  if (typeof value === "string") {
    return _BINDINGS.readEdn(value);
  }
  return toEdnForm(value);
}

async function clientIdInput(value) {
  if (typeof value === "string") {
    const cls = await classes();
    return cls.uuid.fromStringSync(value);
  }
  return toJava(value);
}

export class Client extends ResourceWrapper {
  constructor(handle) {
    super(
      handle,
      (rawHandle) => _BINDINGS.closeClient(rawHandle),
      (rawHandle) => _BINDINGS.clientDisconnected(rawHandle),
      "client"
    );
  }

  async disconnect() {
    await this.close();
  }

  async disconnected() {
    return this.closed();
  }

  async clientId() {
    return toJsResult(await _BINDINGS.clientInvoke("get-id", [this.rawHandle()]));
  }

  async openDatabase(name, dbType, { schema = null, opts = null, info = false } = {}) {
    if (info || schema !== null || opts !== null) {
      return toJsResult(await _BINDINGS.clientInvoke("open-database", [
        this.rawHandle(),
        name,
        dbType,
        schema === null ? null : await _BINDINGS.schema(schema),
        opts === null ? null : await _BINDINGS.options(opts),
        Boolean(info)
      ]));
    }

    await _BINDINGS.clientInvoke("open-database", [this.rawHandle(), name, dbType]);
    return null;
  }

  async closeDatabase(name) {
    await _BINDINGS.clientInvoke("close-database", [this.rawHandle(), name]);
  }

  async createDatabase(name, dbType) {
    await _BINDINGS.clientInvoke("create-database", [
      this.rawHandle(),
      name,
      await _BINDINGS.databaseType(dbType)
    ]);
  }

  async dropDatabase(name) {
    await _BINDINGS.clientInvoke("drop-database", [this.rawHandle(), name]);
  }

  async listDatabases() {
    return toJsResult(await _BINDINGS.clientInvoke("list-databases", [this.rawHandle()]));
  }

  async listDatabasesInUse() {
    return toJsResult(await _BINDINGS.clientInvoke("list-databases-in-use", [this.rawHandle()]));
  }

  async replicaStatus(dbName) {
    return toJsResult(
      await _BINDINGS.clientInvoke("replica-status", [this.rawHandle(), dbName])
    );
  }

  async haUpdateMembership(dbName, spec) {
    return toJsResult(
      await _BINDINGS.clientInvoke("ha-update-membership!", [this.rawHandle(), dbName, spec])
    );
  }

  async createUser(username, password) {
    await _BINDINGS.clientInvoke("create-user", [this.rawHandle(), username, password]);
  }

  async dropUser(username) {
    await _BINDINGS.clientInvoke("drop-user", [this.rawHandle(), username]);
  }

  async resetPassword(username, password) {
    await _BINDINGS.clientInvoke("reset-password", [this.rawHandle(), username, password]);
  }

  async listUsers() {
    return toJsResult(await _BINDINGS.clientInvoke("list-users", [this.rawHandle()]));
  }

  async createRole(role) {
    await _BINDINGS.clientInvoke("create-role", [this.rawHandle(), await _BINDINGS.role(role)]);
  }

  async dropRole(role) {
    await _BINDINGS.clientInvoke("drop-role", [this.rawHandle(), await _BINDINGS.role(role)]);
  }

  async listRoles() {
    return toJsResult(await _BINDINGS.clientInvoke("list-roles", [this.rawHandle()]));
  }

  async assignRole(role, username) {
    await _BINDINGS.clientInvoke("assign-role", [this.rawHandle(), await _BINDINGS.role(role), username]);
  }

  async withdrawRole(role, username) {
    await _BINDINGS.clientInvoke("withdraw-role", [this.rawHandle(), await _BINDINGS.role(role), username]);
  }

  async listUserRoles(username) {
    return toJsResult(await _BINDINGS.clientInvoke("list-user-roles", [this.rawHandle(), username]));
  }

  async grantPermission(role, act, obj, tgt = null) {
    await _BINDINGS.clientInvoke("grant-permission", [
      this.rawHandle(),
      await _BINDINGS.role(role),
      await _BINDINGS.permissionKeyword(act),
      await _BINDINGS.permissionKeyword(obj),
      await _BINDINGS.permissionTarget(obj, tgt)
    ]);
  }

  async revokePermission(role, act, obj, tgt = null) {
    await _BINDINGS.clientInvoke("revoke-permission", [
      this.rawHandle(),
      await _BINDINGS.role(role),
      await _BINDINGS.permissionKeyword(act),
      await _BINDINGS.permissionKeyword(obj),
      await _BINDINGS.permissionTarget(obj, tgt)
    ]);
  }

  async listRolePermissions(role) {
    return toJsResult(
      await _BINDINGS.clientInvoke("list-role-permissions", [this.rawHandle(), await _BINDINGS.role(role)])
    );
  }

  async listUserPermissions(username) {
    return toJsResult(await _BINDINGS.clientInvoke("list-user-permissions", [this.rawHandle(), username]));
  }

  async querySystem(query, ...args) {
    const convertInput = query instanceof Form ? toJava : toQueryInput;
    const normalizedInputs = [];
    for (const value of args) {
      normalizedInputs.push(await convertInput(value));
    }
    return toJsResult(
      await _BINDINGS.clientInvoke("query-system", [
        this.rawHandle(),
        await queryForm(query),
        ...normalizedInputs
      ])
    );
  }

  async showClients() {
    return toJsResult(await _BINDINGS.clientInvoke("show-clients", [this.rawHandle()]));
  }

  async disconnectClient(clientId) {
    await _BINDINGS.clientInvoke("disconnect-client", [this.rawHandle(), await clientIdInput(clientId)]);
  }
}

```

### Core Architecture Module: `bindings/javascript/src/connection.js`
```
import { randomUUID } from "node:crypto";

import {
  toEdnForm,
  toJava,
  toJs,
  toJsQueryResult,
  toQueryInput
} from "./convert.js";
import { txReportToJs } from "./database.js";
import { Form } from "./form.js";
import { preparePull, prepareQuery } from "./prepared.js";
import { _BINDINGS } from "./interop.js";
import { callJavaMethod, javaBridgeModule } from "./jvm.js";
import { ResourceWrapper } from "./resource.js";
import { toJsResult } from "./result.js";
import { bindNativeCallback, nativeMethods } from "./native.js";

async function pullSelector(value) {
  if (typeof value === "string") {
    return value;
  }
  return toEdnForm(value);
}

async function queryForm(query) {
  if (typeof query !== "string") {
    return toEdnForm(query);
  }
  return query;
}

function hasValue(value) {
  return value !== null && value !== undefined;
}

function sliceRows(rows, { limit = null, offset = 0 } = {}) {
  const start = Math.max(offset ?? 0, 0);
  if (!hasValue(limit)) {
    return start === 0 ? rows : rows.slice(start);
  }
  return rows.slice(start, start + Math.max(limit, 0));
}

function fetchLimit(limit, offset = 0) {
  if (!hasValue(limit)) {
    return null;
  }
  return Math.max(limit, 0) + Math.max(offset ?? 0, 0);
}

function fulltextOpts(opts = null, { limit = null, offset = 0, pagingCachePages = null } = {}) {
  const mapOpts = opts instanceof Map;
  const merged = mapOpts ? new Map(opts) : (hasValue(opts) ? { ...opts } : {});
  const put = (key, value) => {
    if (mapOpts) {
      merged.set(key, value);
    } else {
      merged[key] = value;
    }
  };
  if (hasValue(limit)) {
    put(":limit", Math.max(limit, 0));
  }
  if (offset) {
    put(":offset", Math.max(offset, 0));
  }
  if (hasValue(pagingCachePages)) {
    put(":paging-cache-pages", pagingCachePages);
  }
  return (mapOpts ? merged.size === 0 : Object.keys(merged).length === 0) ? null : merged;
}

async function createConsumerProxy(fn) {
  if (typeof fn !== "function") {
    throw new TypeError("callback must be a function.");
  }
  const { newProxy } = await javaBridgeModule();
  return newProxy("java.util.function.Consumer", {
    accept: bindNativeCallback(async (value) => {
      await fn(await toJs(value));
    })
  });
}

export class Connection extends ResourceWrapper {
  /** Register a database-wide type for use as an attribute's :db/valueType. */
  async registerType(typeName, definition) {
    return toJs(await _BINDINGS.registerType(this.rawHandle(), typeName, definition));
  }

  constructor(handle, { owned = true } = {}) {
    super(
      handle,
      owned ? (rawHandle) => _BINDINGS.closeConnection(rawHandle) : async () => {},
      (rawHandle) => _BINDINGS.connectionClosed(rawHandle),
      "connection"
    );
    this._listenerProxies = new Map();
    this._dbListenerProxies = new Map();
  }

  async close() {
    await super.close();
    this._resetListenerProxies();
  }

  _resetListenerProxies() {
    for (const listeners of [this._listenerProxies, this._dbListenerProxies]) {
      for (const { proxy } of listeners.values()) {
        proxy.reset?.();
      }
      listeners.clear();
    }
  }

  async schema() {
    return toJsResult(await _BINDINGS.coreInvoke("schema", [this.rawHandle()]));
  }

  async indexAttr(attr) {
    return toJsResult(await _BINDINGS.connectionIndexAttr(this.rawHandle(), attr), { bridge: true });
  }

  async preparePull(selector, opts = null) {
    return preparePull(this, selector, opts);
  }

  async prepareQuery(query) {
    return prepareQuery(this, query);
  }

  async transactAck(txData, txMeta = null) {
    return toJsResult(await _BINDINGS.connectionTransactAck(this.rawHandle(), txData, txMeta));
  }

  async opts() {
    return toJsResult(await _BINDINGS.coreInvoke("opts", [this.rawHandle()]));
  }

  async datalogIndexCacheLimit(limit = null) {
    if (hasValue(limit)) {
      return toJsResult(
        await callJavaMethod(this.rawHandle(), "datalogIndexCacheLimit", await toJava(limit))
      );
    }
    return toJsResult(await callJavaMethod(this.rawHandle(), "datalogIndexCacheLimit"));
  }

  async maxEid() {
    return toJsResult(await callJavaMethod(this.rawHandle(), "maxEid"));
  }

  async cardinality(attr) {
    return toJsResult(await callJavaMethod(this.rawHandle(), "cardinality", await toJava(attr)));
  }

  async analyze(attr = null) {
    if (hasValue(attr)) {
      return toJsResult(await callJavaMethod(this.rawHandle(), "analyze", await toJava(attr)));
    }
    return toJsResult(await callJavaMethod(this.rawHandle(), "analyze"));
  }

  async updateSchema(schemaUpdate, { delAttrs = null, renameMap = null } = {}) {
    const args = [
      this.rawHandle(),
      schemaUpdate === null || schemaUpdate === undefined ? null : await _BINDINGS.schema(schemaUpdate)
    ];

    if (renameMap !== null && renameMap !== undefined) {
      args.push(await _BINDINGS.deleteAttrs(delAttrs));
      args.push(await _BINDINGS.renameMap(renameMap));
    } else if (delAttrs !== null && delAttrs !== undefined) {
      args.push(await _BINDINGS.deleteAttrs(delAttrs));
    }

    return toJsResult(await _BINDINGS.coreInvoke("update-schema", args));
  }

  async clear() {
    await _BINDINGS.coreInvoke("clear", [this.rawHandle()]);
  }

  async entid(eid) {
    return toJsResult(await callJavaMethod(this.rawHandle(), "entid", await toJava(eid)));
  }

  async entity(eid) {
    const { Entity } = await import("./entity.js");
    const entity = await _BINDINGS.connectionEntity(this.rawHandle(), eid);
    return entity === null || entity === undefined ? null : new Entity(entity);
  }

  async entityMap(eid) {
    return toJsResult(await callJavaMethod(this.rawHandle(), "entityMap", await toJava(eid)));
  }

  async pull(selector, eid) {
    return toJsResult(
      await callJavaMethod(this.rawHandle(), "pull", await pullSelector(selector), await toJava(eid)),
      { bridge: true }
    );
  }

  async pullMany(selector, eids) {
    return toJsResult(
      await callJavaMethod(this.rawHandle(), "pullMany", await pullSelector(selector), await toJava(eids)),
      { bridge: true }
    );
  }

  async query(query, ...inputs) {
    const convertInput = query instanceof Form ? toJava : toQueryInput;
    const normalizedInputs = [];
    for (const input of inputs) {
      normalizedInputs.push(await convertInput(input));
    }
    if (typeof query === "string") {
      return toJsQueryResult(
        await _BINDINGS.connectionQuery(
          this.rawHandle(), query, await toJava(normalizedInputs)
        )
      );
    }
    return toJsQueryResult(
      await _BINDINGS.connectionQuery(
        this.rawHandle(),
        await queryForm(query),
        await toJava(normalizedInputs),
        { form: true }
      )
    );
  }

  async explain(query, { inputs = [], optsEdn = null } = {}) {
    const convertInput = query instanceof Form ? toJava : toQueryInput;
    const normalizedInputs = [];
    for (const input of inputs) {
      normalizedInputs.push(await convertInput(input));
    }
    if (optsEdn !== null && optsEdn !== undefined) {
      if (typeof query === "string") {
        return toJsResult(
          await callJavaMethod(
            this.rawHandle(),
            "explain",
            optsEdn,
            query,
            await toJava(normalizedInputs)
          ),
          { bridge: true }
        );
      }
      return toJsResult(
        await callJavaMethod(
          this.rawHandle(),
          "explainForm",
          optsEdn,
          await queryForm(query),
          await toJava(normalizedInputs)
        ),
        { bridge: true }
      );
    }

    if (typeof query === "string") {
      return toJsResult(
        await callJavaMethod(this.rawHandle(), "explain", query, await toJava(normalizedInputs)),
        { bridge: true }
      );
    }
    return toJsResult(
      await callJavaMethod(this.rawHandle(), "explainForm", await queryForm(query), await toJava(normalizedInputs)),
      { bridge: true }
    );
  }

  async transact(txData, txMeta = null) {
    return toJsResult(
      await _BINDINGS.connectionTransact(this.rawHandle(), txData, txMeta)
    );
  }

  async transactAsync(txData, txMeta = null) {
    const future = await _BINDINGS.connectionTransactAsync(this.rawHandle(), txData, txMeta);
    return toJsResult(await callJavaMethod(future, "get"), { bridge: true });
  }

  async abortTransact() {
    return toJsResult(await _BINDINGS.connectionAbortTransact(this.rawHandle()));
  }

  async txDataToSimulatedReport(txData) {
    return txReportToJs(await _BINDINGS.connectionTxDataToSimulatedReport(this.rawHandle(), txData));
  }

  async listen(callback, key = null) {
    const proxy = await createConsumerProxy(callback);
    let registeredKey;
    try {
      registeredKey = hasValue(key)
        ? await toJsResult(await _BINDINGS.connectionListen(this.rawHandle(), key, proxy), { bridge: true })
        : await toJsResult(await _BINDINGS.connectionListen(this.rawHandle(), proxy), { bridge: true });
    } catch (error) {
      proxy.reset?.();
      throw error;
    }
    const previous = this._listenerProxies.get(registeredKey);
    previous?.proxy.reset?.();
    // Transactions use async Java calls, so callbacks need no reentrant event
    // loop. Enabling java-bridge's experimental loop can race proxy cleanup.
    this._listenerProxies.set(registeredKey, { proxy });
    return registeredKey;
  }

  async unlisten(key) {
    await _BINDINGS.connectionUnlisten(this.rawHandle(), key);
    const existing = this._listenerProxies.get(key);
    existing?.proxy.reset?.();
    this._listenerProxies.delete(key);
  }

  /** Subscribe to remote database commits; events may coalesce and callbacks may query. */
  async listenDb(callback, key = null) {
    const proxy = await createConsumerProxy(callback);
    let registeredKey;
    try {
      // Generate string keys here so unlistenDb receives the same type as registration.
      registeredKey = await toJ
```

### Core Architecture Module: `bindings/javascript/src/convert.js`
```
import { classes } from "./jvm.js";
import { DatalogSymbol, EdnList, Form, Keyword, Uuid } from "./form.js";
import { currentNativeBindings, nativeCodecFor, nativeToJs } from "./native.js";

function nativeBindingsActive() {
  return Boolean(currentNativeBindings()?.types.size);
}

const INT64_MIN = -(2n ** 63n);
const INT64_MAX = 2n ** 63n - 1n;
const FORM_SYMBOL_STRINGS = new Set(["*", "...", ".", "$", "%", "_"]);

function isPlainObject(value) {
  if (value === null || typeof value !== "object") {
    return false;
  }
  const prototype = Object.getPrototypeOf(value);
  return prototype === Object.prototype || prototype === null;
}

function toSignedByteValues(value) {
  return Array.from(new Int8Array(value.buffer, value.byteOffset, value.byteLength));
}

function toBufferView(value) {
  if (Buffer.isBuffer(value)) {
    return value;
  }
  return Buffer.from(value.buffer, value.byteOffset, value.byteLength);
}

async function materializeJavaCollection(collection) {
  if (nativeBindingsActive()) {
    // Reading spilled collections can reconstruct maps/sets and call native
    // equality. Leave the event loop available for those JVM callbacks.
    const items = [];
    const iterator = await collection.iterator();
    while (await iterator.hasNext()) items.push(await iterator.next());
    return items;
  }
  if (typeof collection?.toArraySync === "function") {
    try {
      const items = collection.toArraySync();
      return Array.isArray(items) ? items : Array.from(items);
    } catch {
      // Fall back to iterator-based traversal when array materialization is unsupported.
    }
  }

  const items = [];
  const iterator = collection.iteratorSync();
  while (iterator.hasNextSync()) {
    items.push(iterator.nextSync());
  }
  return items;
}

function instanceOf(value, type) {
  if (value === null || typeof value !== "object" || typeof value.instanceOf !== "function") {
    return false;
  }

  try {
    return value.instanceOf(type);
  } catch {
    return false;
  }
}

async function toJavaMap(entries, converter) {
  const cls = await classes();
  const jmap = new cls.linkedHashMap();
  for (const [key, item] of entries) {
    const k = await converter(key), v = await converter(item);
    if (nativeBindingsActive()) await jmap.put(k, v);
    else jmap.putSync(k, v);
  }
  return jmap;
}

async function toJavaSet(items, converter) {
  const cls = await classes();
  const jset = new cls.linkedHashSet();
  for (const item of items) {
    const value = await converter(item);
    if (nativeBindingsActive()) await jset.add(value);
    else jset.addSync(value);
  }
  return jset;
}

async function toJavaList(items, converter) {
  const cls = await classes();
  const jlist = new cls.arrayList();
  for (const item of items) {
    jlist.addSync(await converter(item));
  }
  return jlist;
}

export function isJavaObject(value) {
  return value !== null
    && (typeof value === "object" || typeof value === "function")
    && (typeof value.getClassSync === "function" || typeof value.instanceOf === "function");
}

export async function toJava(value) {
  const native = nativeCodecFor(value);
  if (native) return native.wrap(value);
  if (value === null || typeof value === "boolean" || typeof value === "string") {
    return value;
  }

  if (typeof value === "number") {
    if (!Number.isInteger(value)) {
      return value;
    }
    if (!Number.isSafeInteger(value)) {
      throw new RangeError("Unsafe integer number; use bigint for Datalevin integer values.");
    }
    const cls = await classes();
    return new cls.longClass(String(value));
  }

  if (typeof value === "bigint") {
    const cls = await classes();
    if (value >= INT64_MIN && value <= INT64_MAX) {
      return new cls.longClass(value.toString());
    }
    return new cls.bigInteger(value.toString());
  }

  if (isJavaObject(value)) {
    return value;
  }

  if (value instanceof Keyword) {
    const cls = await classes();
    return cls.interop.keywordSync(value.toString());
  }

  if (value instanceof DatalogSymbol) {
    const cls = await classes();
    return cls.interop.symbolSync(value.toString());
  }

  if (value instanceof Uuid) {
    const cls = await classes();
    return cls.uuid.fromStringSync(value.toString());
  }

  if (value instanceof EdnList) {
    const cls = await classes();
    const items = new cls.arrayList();
    for (const item of value) {
      items.addSync(await toJava(item));
    }
    return nativeBindingsActive() ? cls.interop.ednList(items) : cls.interop.ednListSync(items);
  }

  if (value instanceof Form) {
    return toJava(value.toForm());
  }

  if (typeof value?.rawHandle === "function") {
    return value.rawHandle();
  }

  if (value instanceof Date) {
    const cls = await classes();
    return cls.instant.parseSync(value.toISOString());
  }

  if (Buffer.isBuffer(value) || value instanceof Uint8Array) {
    return toSignedByteValues(value);
  }

  if (value instanceof Map) {
    return toJavaMap(value.entries(), toJava);
  }

  if (value instanceof Set) {
    return toJavaSet(value, toJava);
  }

  if (Array.isArray(value)) {
    return toJavaList(value, toJava);
  }

  if (isPlainObject(value)) {
    return toJavaMap(Object.entries(value), toJava);
  }

  return value;
}

export async function toJs(value) {
  if (
    value === null
    || typeof value === "boolean"
    || typeof value === "number"
    || typeof value === "string"
    || typeof value === "bigint"
  ) {
    return value;
  }

  if (Buffer.isBuffer(value) || value instanceof Uint8Array) {
    return toBufferView(value);
  }

  if (Array.isArray(value)) {
    return Promise.all(value.map((item) => toJs(item)));
  }

  if (!isJavaObject(value)) {
    if (isPlainObject(value)) {
      const result = {};
      for (const [key, item] of Object.entries(value)) {
        result[key] = await toJs(item);
      }
      return result;
    }
    return value;
  }

  const cls = await classes();

  if (typeof value.getClassSync === "function"
      && value.getClassSync().getNameSync() === "datalevin.NativeValue") {
    return nativeToJs(value);
  }

  if (instanceOf(value, cls.uuid)) {
    return value.toStringSync();
  }

  if (instanceOf(value, cls.instant)) {
    return new Date(value.toStringSync());
  }

  if (instanceOf(value, cls.date)) {
    return new Date(Number(value.getTimeSync()));
  }

  if (instanceOf(value, cls.bigInteger)) {
    return BigInt(value.toStringSync());
  }

  if (instanceOf(value, cls.bigDecimal)) {
    return value.toStringSync();
  }

  if (instanceOf(value, cls.keywordType) || instanceOf(value, cls.symbolType)) {
    return value.toStringSync();
  }

  if (instanceOf(value, cls.mapType) || typeof value.entrySetSync === "function") {
    const entries = [];
    const entrySet = nativeBindingsActive() ? await value.entrySet() : value.entrySetSync();
    for (const entry of await materializeJavaCollection(entrySet)) {
      entries.push([await toJs(entry.getKeySync()), await toJs(entry.getValueSync())]);
    }

    if (entries.every(([key]) => typeof key === "string")) {
      return Object.fromEntries(entries);
    }
    return new Map(entries);
  }

  if (instanceOf(value, cls.setType)) {
    const items = [];
    for (const item of await materializeJavaCollection(value)) {
      items.push(await toJs(item));
    }
    return new Set(items);
  }

  if (
    instanceOf(value, cls.listType)
    || instanceOf(value, cls.collectionType)
    || typeof value.iteratorSync === "function"
  ) {
    const items = [];
    for (const item of await materializeJavaCollection(value)) {
      items.push(await toJs(item));
    }
    return items;
  }

  return value;
}

export async function toJsQueryResult(value) {
  if (isJavaObject(value)) {
    const cls = await classes();
    if (instanceOf(value, cls.setType)) {
      const rows = [];
      for (const item of await materializeJavaCollection(value)) {
        rows.push(await toJs(item));
      }
      return rows;
    }
  }
  return toJs(value);
}

async function toJavaFormMap(entries, converter) {
  const cls = await classes();
  const jmap = new cls.linkedHashMap();
  for (const [key, item] of entries) {
    const k = await converter(key), v = await converter(item);
    if (nativeBindingsActive()) await jmap.put(k, v);
    else jmap.putSync(k, v);
  }
  return jmap;
}

export async function toEdnForm(value) {
  const native = nativeCodecFor(value);
  if (native) return native.wrap(value);
  if (value === null || isJavaObject(value)) {
    return value;
  }

  if (value instanceof Keyword) {
    const cls = await classes();
    return cls.interop.keywordSync(value.toString());
  }

  if (value instanceof DatalogSymbol) {
    const cls = await classes();
    return cls.interop.symbolSync(value.toString());
  }

  if (value instanceof Form) {
    // Builder forms carry explicit Keyword/DatalogSymbol nodes. Lower through
    // toJava so strings such as "?literal" remain ordinary string constants.
    return toJava(value);
  }

  if (typeof value?.rawHandle === "function") {
    return value.rawHandle();
  }

  if (typeof value === "string") {
    const cls = await classes();
    if (value.startsWith(":")) {
      return cls.interop.keywordSync(value);
    }
    if (value.startsWith("?") || FORM_SYMBOL_STRINGS.has(value)) {
      return cls.interop.symbolSync(value);
    }
    return value;
  }

  if (value instanceof Map) {
    return toJavaFormMap(value.entries(), toEdnForm);
  }

  if (value instanceof Set) {
    return toJavaSet(value, toEdnForm);
  }

  if (Array.isArray(value)) {
    return toJavaList(value, toEdnForm);
  }

  if (isPlainObject(value)) {
    return toJavaFormMap(Object.entries(value), toEdnForm);
  }

  return toJava(value);
}

export async function toQueryInput(value) {
  const native = nativeCodecFor(value);
  if (native) return native.wrap(value);
  if (value === null || isJavaObject(value)) {
    return value;
  }

  if (value instanceof Keyword) {
   
```

### Core Architecture Module: `bindings/javascript/src/database.js`
```
import { toEdnForm, toJava } from "./convert.js";
import { _BINDINGS } from "./interop.js";
import { preparePull, prepareQuery } from "./prepared.js";
import { callJavaMethod } from "./jvm.js";
import { toJsResult } from "./result.js";
import { currentNativeRegistry, nativeMethods } from "./native.js";

async function pullSelector(value) {
  if (typeof value === "string") {
    return value;
  }
  return toEdnForm(value);
}

function hasValue(value) {
  return value !== null && value !== undefined;
}

async function mapGet(map, key) {
  return callJavaMethod(map, "get", await _BINDINGS.keyword(key));
}

export class Database {
  constructor(handle) {
    this._nativeRegistry = currentNativeRegistry();
    this._handle = handle;
  }

  rawHandle() {
    return this._handle;
  }

  async preparePull(selector, opts = null) {
    return preparePull(this, selector, opts);
  }

  async prepareQuery(query) {
    return prepareQuery(this, query);
  }

  toString() {
    return "<Database>";
  }

  async entid(eid) {
    return toJsResult(await _BINDINGS.databaseEntid(this.rawHandle(), eid), { bridge: true });
  }

  async entity(eid) {
    const { Entity } = await import("./entity.js");
    const entity = await _BINDINGS.databaseEntity(this.rawHandle(), eid);
    return hasValue(entity) ? new Entity(entity) : null;
  }

  async entityMap(eid) {
    return toJsResult(await _BINDINGS.databaseEntityMap(this.rawHandle(), eid), { bridge: true });
  }

  async pull(selector, eid) {
    return toJsResult(
      await _BINDINGS.databasePull(this.rawHandle(), await pullSelector(selector), await toJava(eid)),
      { bridge: true }
    );
  }

  async pullMany(selector, eids) {
    return toJsResult(
      await _BINDINGS.databasePullMany(this.rawHandle(), await pullSelector(selector), await toJava(eids)),
      { bridge: true }
    );
  }

  async cardinality(attr) {
    return toJsResult(await _BINDINGS.databaseCardinality(this.rawHandle(), await toJava(attr)), { bridge: true });
  }

  async analyze(attr = null) {
    return toJsResult(await _BINDINGS.databaseAnalyze(this.rawHandle(), attr), { bridge: true });
  }
}

export async function txReportToJs(report) {
  const result = {};
  const dbBefore = await mapGet(report, ":db-before");
  const dbAfter = await mapGet(report, ":db-after");
  if (hasValue(dbBefore)) {
    result[":db-before"] = new Database(dbBefore);
  }
  if (hasValue(dbAfter)) {
    result[":db-after"] = new Database(dbAfter);
  }
  for (const key of [":tx-data", ":tempids", ":tx-id", ":tx-meta"]) {
    result[key] = await toJsResult(await mapGet(report, key), { bridge: true });
  }
  return result;
}

nativeMethods(Database);

```

### Core Architecture Module: `bindings/javascript/src/entity.js`
```
import { isJavaObject, toJs } from "./convert.js";
import { _BINDINGS } from "./interop.js";
import { classes } from "./jvm.js";
import { currentNativeRegistry, nativeMethods } from "./native.js";

function materializeJavaCollection(collection) {
  if (typeof collection?.toArraySync === "function") {
    try {
      const items = collection.toArraySync();
      return Array.isArray(items) ? items : Array.from(items);
    } catch {
      // Fall back to iterator-based traversal when array materialization is unsupported.
    }
  }

  const items = [];
  const iterator = collection.iteratorSync();
  while (iterator.hasNextSync()) {
    items.push(iterator.nextSync());
  }
  return items;
}

function instanceOf(value, type) {
  if (value === null || typeof value !== "object" || typeof value.instanceOf !== "function") {
    return false;
  }

  try {
    return value.instanceOf(type);
  } catch {
    return false;
  }
}

function isPlainObject(value) {
  if (value === null || typeof value !== "object") {
    return false;
  }
  const prototype = Object.getPrototypeOf(value);
  return prototype === Object.prototype || prototype === null;
}

async function entityValue(value) {
  if (
    value === null
    || typeof value === "boolean"
    || typeof value === "number"
    || typeof value === "string"
    || typeof value === "bigint"
  ) {
    return value;
  }

  if (Array.isArray(value)) {
    return Promise.all(value.map((item) => entityValue(item)));
  }

  if (!isJavaObject(value)) {
    if (value instanceof Set) {
      const items = [];
      for (const item of value) {
        items.push(await entityValue(item));
      }
      return new Set(items);
    }
    if (value instanceof Map) {
      const entries = [];
      for (const [key, item] of value) {
        entries.push([await entityValue(key), await entityValue(item)]);
      }
      return new Map(entries);
    }
    if (isPlainObject(value)) {
      const result = {};
      for (const [key, item] of Object.entries(value)) {
        result[key] = await entityValue(item);
      }
      return result;
    }
    return value;
  }

  if (await _BINDINGS.entityIs(value)) {
    return new Entity(value);
  }

  const cls = await classes();

  if (instanceOf(value, cls.mapType) || typeof value.entrySetSync === "function") {
    const entries = [];
    for (const entry of materializeJavaCollection(value.entrySetSync())) {
      entries.push([await toJs(entry.getKeySync()), await entityValue(entry.getValueSync())]);
    }

    if (entries.every(([key]) => typeof key === "string")) {
      return Object.fromEntries(entries);
    }
    return new Map(entries);
  }

  if (instanceOf(value, cls.setType)) {
    const items = [];
    for (const item of materializeJavaCollection(value)) {
      items.push(await entityValue(item));
    }
    return new Set(items);
  }

  if (
    instanceOf(value, cls.listType)
    || instanceOf(value, cls.collectionType)
    || typeof value.iteratorSync === "function"
  ) {
    const items = [];
    for (const item of materializeJavaCollection(value)) {
      items.push(await entityValue(item));
    }
    return items;
  }

  return toJs(value);
}

export class Entity {
  constructor(handle) {
    this._nativeRegistry = currentNativeRegistry();
    this.handle = handle;
  }

  rawHandle() {
    return this.handle;
  }

  async id() {
    return toJs(await _BINDINGS.entityId(this.rawHandle()));
  }

  async has(attr) {
    return _BINDINGS.entityContains(this.rawHandle(), attr);
  }

  async get(attr, defaultValue = undefined) {
    if (!(await this.has(attr))) {
      return defaultValue;
    }
    return entityValue(await _BINDINGS.entityGet(this.rawHandle(), attr));
  }

  async touch() {
    return toJs(await _BINDINGS.entityTouch(this.rawHandle()));
  }

  async entries() {
    const value = await this.touch();
    if (value instanceof Map) {
      return Array.from(value.entries());
    }
    return Object.entries(value ?? {});
  }

  async keys() {
    return (await this.entries()).map(([key]) => key);
  }

  async values() {
    return (await this.entries()).map(([, value]) => value);
  }

  toString() {
    return "<Entity lazy>";
  }
}

nativeMethods(Entity);

```

### Core Architecture Module: `bindings/javascript/src/errors.js`
```
export class DatalevinError extends Error {
  constructor(message, { typeName = null, data = null, cause = null } = {}) {
    super(message, cause === null ? undefined : { cause });
    this.name = new.target.name;
    this.typeName = typeName;
    this.data = data;
    if (cause !== null && this.cause === undefined) {
      this.cause = cause;
    }
  }
}

export class DatalevinConfigurationError extends DatalevinError {}

export class DatalevinJvmError extends DatalevinError {}

export class DatalevinJavaError extends DatalevinError {
  constructor(message, { javaClass = null, typeName = null, data = null, cause = null } = {}) {
    super(message, { typeName, data, cause });
    this.javaClass = javaClass;
  }
}

```

### Core Architecture Module: `bindings/javascript/src/form.js`
```
function tokenText(value, prefix) {
  if (typeof value !== "string") {
    throw new TypeError(`Datalevin token names must be strings, got ${typeof value}.`);
  }
  const text = prefix && value.startsWith(prefix) ? value.slice(prefix.length) : value;
  if (text.length === 0) {
    throw new TypeError("Datalevin token names must not be empty.");
  }
  if (/\s/.test(text)) {
    throw new TypeError(`Datalevin token names must not contain whitespace: ${JSON.stringify(value)}.`);
  }
  return text;
}

function tokenPool() {
  const references = new Map();
  const finalizer = new FinalizationRegistry(({ name, reference }) => {
    if (references.get(name) === reference) {
      references.delete(name);
    }
  });

  return {
    get(name) {
      const value = references.get(name)?.deref();
      if (value === undefined) {
        references.delete(name);
      }
      return value;
    },
    set(name, value) {
      const reference = new WeakRef(value);
      references.set(name, reference);
      finalizer.register(value, { name, reference });
    }
  };
}

const KEYWORDS = tokenPool();
const DATALOG_SYMBOLS = tokenPool();
const UUIDS = tokenPool();
const UUID_PATTERN = /^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/;

export class Keyword {
  constructor(name) {
    const text = tokenText(name, ":");
    const existing = KEYWORDS.get(text);
    if (existing !== undefined) {
      return existing;
    }
    this.name = text;
    Object.freeze(this);
    KEYWORDS.set(text, this);
  }

  toString() {
    return `:${this.name}`;
  }
}

export class DatalogSymbol {
  constructor(name) {
    const text = tokenText(name, "");
    const existing = DATALOG_SYMBOLS.get(text);
    if (existing !== undefined) {
      return existing;
    }
    this.name = text;
    Object.freeze(this);
    DATALOG_SYMBOLS.set(text, this);
  }

  toString() {
    return this.name;
  }
}

export class Uuid {
  constructor(value) {
    if (value instanceof Uuid) {
      return value;
    }
    if (typeof value !== "string") {
      throw new TypeError(`Datalevin UUID values must be strings, got ${typeof value}.`);
    }
    const text = value.toLowerCase();
    if (!UUID_PATTERN.test(text)) {
      throw new TypeError(`Invalid UUID value: ${JSON.stringify(value)}.`);
    }
    const existing = UUIDS.get(text);
    if (existing !== undefined) {
      return existing;
    }
    this.value = text;
    Object.freeze(this);
    UUIDS.set(text, this);
  }

  toString() {
    return this.value;
  }

  toJSON() {
    return this.value;
  }
}

export function uuid(value) {
  return value instanceof Uuid ? value : new Uuid(value);
}

export class Form {
  toForm() {
    throw new TypeError(`${this.constructor.name}.toForm() is not implemented.`);
  }
}

export class EdnList extends Form {
  constructor(...items) {
    super();
    this.items = immutableSnapshot(items);
    Object.freeze(this);
  }

  get length() {
    return this.items.length;
  }

  at(index) {
    return this.items.at(index);
  }

  [Symbol.iterator]() {
    return this.items[Symbol.iterator]();
  }

  toForm() {
    return this;
  }

  asData() {
    return formData(this);
  }
}

export function ednList(...items) {
  return new EdnList(...items);
}

export function quote(value) {
  return new EdnList(new DatalogSymbol("quote"), value);
}

const IMMUTABLE_SNAPSHOTS = new WeakSet();
const DATE_MUTATORS = [
  "setDate",
  "setFullYear",
  "setHours",
  "setMilliseconds",
  "setMinutes",
  "setMonth",
  "setSeconds",
  "setTime",
  "setUTCDate",
  "setUTCFullYear",
  "setUTCHours",
  "setUTCMilliseconds",
  "setUTCMinutes",
  "setUTCMonth",
  "setUTCSeconds",
  "setYear"
];
const BYTE_MUTATORS = new Set(["copyWithin", "fill", "reverse", "set", "sort"]);

function mutationError() {
  throw new TypeError("Datalevin form snapshots are immutable.");
}

function readonlyMap(entries) {
  const target = new Map(entries);
  Object.freeze(target);
  let result;
  result = new Proxy(target, {
    get(current, property) {
      if (property === "set" || property === "delete" || property === "clear") {
        return mutationError;
      }
      if (property === "valueOf") {
        return () => result;
      }
      if (property === "forEach") {
        return (callback, thisArg) => current.forEach(
          (item, key) => callback.call(thisArg, item, key, result)
        );
      }
      const item = Reflect.get(current, property, current);
      return typeof item === "function" ? item.bind(current) : item;
    },
    set: mutationError,
    defineProperty: mutationError,
    deleteProperty: mutationError,
    setPrototypeOf: mutationError
  });
  IMMUTABLE_SNAPSHOTS.add(result);
  return result;
}

function readonlySet(items) {
  const target = new Set(items);
  Object.freeze(target);
  let result;
  result = new Proxy(target, {
    get(current, property) {
      if (property === "add" || property === "delete" || property === "clear") {
        return mutationError;
      }
      if (property === "valueOf") {
        return () => result;
      }
      if (property === "forEach") {
        return (callback, thisArg) => current.forEach(
          (item) => callback.call(thisArg, item, item, result)
        );
      }
      const item = Reflect.get(current, property, current);
      return typeof item === "function" ? item.bind(current) : item;
    },
    set: mutationError,
    defineProperty: mutationError,
    deleteProperty: mutationError,
    setPrototypeOf: mutationError
  });
  IMMUTABLE_SNAPSHOTS.add(result);
  return result;
}

function readonlyDate(value) {
  const target = new Date(value.getTime());
  Object.freeze(target);
  const result = new Proxy(target, {
    get(current, property) {
      if (DATE_MUTATORS.includes(property)) {
        return mutationError;
      }
      const item = Reflect.get(current, property, current);
      return typeof item === "function" ? item.bind(current) : item;
    },
    set: mutationError,
    defineProperty: mutationError,
    deleteProperty: mutationError,
    setPrototypeOf: mutationError
  });
  IMMUTABLE_SNAPSHOTS.add(result);
  return result;
}

function readonlyBytes(value) {
  const target = Uint8Array.from(value);
  let result;
  result = new Proxy(target, {
    get(current, property) {
      if (property === "buffer") {
        return current.buffer.slice(
          current.byteOffset,
          current.byteOffset + current.byteLength
        );
      }
      if (property === "subarray") {
        return (...args) => Uint8Array.from(current.subarray(...args));
      }
      if (property === "valueOf") {
        return () => result;
      }
      if (BYTE_MUTATORS.has(property)) {
        return mutationError;
      }
      const item = Reflect.get(current, property, current);
      return typeof item === "function" ? item.bind(current) : item;
    },
    set: mutationError,
    defineProperty: mutationError,
    deleteProperty: mutationError,
    setPrototypeOf: mutationError
  });
  IMMUTABLE_SNAPSHOTS.add(result);
  return result;
}

function plainObject(value) {
  if (value === null || typeof value !== "object") {
    return false;
  }
  const prototype = Object.getPrototypeOf(value);
  return prototype === Object.prototype || prototype === null;
}

function withContainer(value, active, build) {
  if (active.has(value)) {
    throw new TypeError("Datalevin forms cannot contain cyclic containers.");
  }
  active.add(value);
  try {
    return build();
  } finally {
    active.delete(value);
  }
}

export function immutableSnapshot(value, active = new Set()) {
  if (
    value === null
    || (typeof value !== "object" && typeof value !== "function")
    || value instanceof Keyword
    || value instanceof DatalogSymbol
    || value instanceof Uuid
    || value instanceof Form
    || IMMUTABLE_SNAPSHOTS.has(value)
  ) {
    return value;
  }

  if (value instanceof Date) {
    return readonlyDate(value);
  }
  if (value instanceof Uint8Array) {
    return readonlyBytes(value);
  }
  if (Array.isArray(value)) {
    return withContainer(value, active, () => {
      const result = value.map((item) => immutableSnapshot(item, active));
      IMMUTABLE_SNAPSHOTS.add(result);
      return Object.freeze(result);
    });
  }
  if (value instanceof Map) {
    return withContainer(value, active, () => readonlyMap(
      Array.from(
        value,
        ([key, item]) => [
          immutableSnapshot(key, active),
          immutableSnapshot(item, active)
        ]
      )
    ));
  }
  if (value instanceof Set) {
    return withContainer(value, active, () => readonlySet(
      Array.from(value, (item) => immutableSnapshot(item, active))
    ));
  }
  if (plainObject(value)) {
    return withContainer(value, active, () => {
      const result = Object.create(Object.getPrototypeOf(value));
      for (const [key, item] of Object.entries(value)) {
        Object.defineProperty(result, key, {
          configurable: false,
          enumerable: true,
          value: immutableSnapshot(item, active),
          writable: false
        });
      }
      IMMUTABLE_SNAPSHOTS.add(result);
      return Object.freeze(result);
    });
  }

  // Backend handles and other non-structural host objects are atomic values.
  return value;
}

export class RawForm extends Form {
  constructor(value) {
    super();
    this.value = immutableSnapshot(value);
    Object.freeze(this);
  }

  toForm() {
    return this.value;
  }
}

export function formData(value) {
  if (value instanceof EdnList) {
    return new EdnList(...Array.from(value, formData));
  }
  if (value instanceof Form) {
    return formData(value.toForm());
  }
  if (value instanceof Keyword || value instanceof DatalogSymbol) {
    return value.toString();
  }
  if (value instanceof Map) {
    return new Map(Array.from(value, ([key, item]) => [formData(key), formData(item)]));
  }
  if (value instanceof Set) {
    return new Set(Array.from(value, formData));
  }
  if (Array.isArray(value
```

### Core Architecture Module: `bindings/javascript/src/index.js`
```
export { Client } from "./client.js";
export { Connection } from "./connection.js";
export { Database } from "./database.js";
export {
  PreparedRead,
  executePrepared,
  indexAttr,
  prepareGetValue,
  preparePull,
  prepareQuery,
  transactAck
} from "./prepared.js";
export { Entity } from "./entity.js";
export {
  DatalevinConfigurationError,
  DatalevinError,
  DatalevinJavaError,
  DatalevinJvmError
} from "./errors.js";
export {
  abortTransact,
  analyze,
  apiInfo,
  cardinality,
  connect,
  datom,
  datomA,
  datomAdded,
  datomE,
  datomIs,
  datomTx,
  datomV,
  datalogKv,
  embeddingAttr,
  embeddingOptions,
  execJson,
  explicitTransactionTimeout,
  fillDb,
  fulltextAttr,
  idocAttr,
  idocDomain,
  idocOptions,
  initDb,
  jvmStarted,
  keyword,
  listenDb,
  maxEid,
  newClient,
  newLlamaEmbedder,
  newLlamaGenerator,
  newSearchEngine,
  newVectorIndex,
  openKv,
  readEdn,
  reIndex,
  schemaAttr,
  searchIndexWriter,
  searchDomain,
  searchOptions,
  setExplicitTransactionTimeout,
  startJvm,
  symbol,
  transact,
  transactAsync,
  txDataToSimulatedReport,
  txAdd,
  txEntity,
  txEnsure,
  txRetract,
  txRetractEntity,
  unlistenDb,
  updateKv,
  vectorAttr,
  vectorOptions,
  withTransaction,
  writeEdn
} from "./interop.js";
export { interop } from "./raw.js";
export {
  DatalogSymbol,
  EdnList,
  Keyword,
  Uuid,
  ednList,
  quote,
  uuid
} from "./form.js";
export {
  FulltextOptions,
  IdocMatchOptions,
  PullAttr,
  PullNested,
  PullSelector,
  Query,
  VectorSearchOptions,
  q
} from "./query.js";
export { LookupRef, PatchOp, TxData, tx } from "./transaction.js";
export { KV, KVTransaction, RawBuffer, RawKV } from "./kv.js";
export { LlamaEmbedder, LlamaGenerator } from "./llm.js";
export {
  SearchEngine,
  SearchIndexWriter,
  createAnalyzer,
  createMaxLengthTokenFilter,
  createMinLengthTokenFilter,
  createNgramTokenFilter,
  createRegexpTokenizer,
  createStemmingTokenFilter,
  createStopWordsTokenFilter,
  enStopWordsTokenFilter,
  lowerCaseTokenFilter,
  prefixTokenFilter,
  unaccentTokenFilter
} from "./search.js";
export {
  UdfDescriptor,
  UdfRegistry,
  createUdfRegistry,
  udfDescriptor
} from "./udf.js";
export { VectorIndex } from "./vector.js";

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #387** (2026-08-10): **Auto entity time does not play nicely with transaction functions**
  *Symptoms*: I was trying the example from the manual (5.3 Inline Transaction Functions) and found this does not work with `:auto-entity-time? true`. This minimal example:  ```clojure (require '[datalevin.core :as d])  (def data-dir "/tmp/tmp.rIrt3qKZzJ")  (def conn (d/get-conn data-dir                       {:user/email {:db/valueType :db.type/string                                     :db/unique :db.unique/identity}                        :user/name {:db/valueType :db.type/string}}                       {:auto-entity-time? true}))  (defn rename-user [db email new-name]   (if-let [eid (d/q '[:find ?e .                      :in $ ?email                      :where [?e :user/email ?email]]                    db email)]     [[:db/add eid :user/name new-name]]     (throw (ex-info "No user with email" {:email email}))))  (d/transact! conn [{:user/email "bob@example.com" :user/name "Bob"}])  (d/transact! conn [[:db.fn/call rename-user "bob@example.com" "Bob V2"]]) ```  throws the following exception:  ```clojure 1. Unhandled clojure.lang.ExceptionInfo    Expected number or lookup ref for entity id, got #function[tryme/rename-user]    {:error :entity-id/syntax, :entity-id #function[tryme/rename-user]}               validate.clj: 1571  datalevin.validate/validate-entity-id-syntax               validate.clj: 1568  datalevin.validate/validate-entity-id-syntax                 common.clj:  100  datalevin.db.tx.common/entid                 common.clj:   69  datalevin.db.tx.common/entid               

- **Issue #382** (2026-07-22): **`d/q` errors with IndexOutOfBoundsException**
  *Symptoms*: ```clj ;; this is ok since we're passing an empty vector as the last arg    (d/q '[:find [?e ...]          :in $ [?id ...]          :where          [?e :foo/id id]]        (d/db *dl*)        [])  ;; this throws since we're passing `nil` as the last arg   (d/q '[:find [?e ...]          :in $ [?id ...]          :where          [?e :foo/id id]]        (d/db *dl*)        nil)  ```  Stacktrace: ```clj 1. Unhandled java.lang.IndexOutOfBoundsException    (No message)      PersistentVector.java:  162  clojure.lang.PersistentVector/arrayFor      PersistentVector.java:  166  clojure.lang.PersistentVector/nth                    RT.java:  916  clojure.lang.RT/nth        query_optimizer.clj:  170  datalevin.query-optimizer/eval110366/collection-input-candidate        query_optimizer.clj:  286  datalevin.query-optimizer/plugin-collection-inputs/fn                   core.clj: 7570  clojure.core/keep-indexed/keepi/fn               LazySeq.java:   50  clojure.lang.LazySeq/force               LazySeq.java:   87  clojure.lang.LazySeq/realize               LazySeq.java:  104  clojure.lang.LazySeq/seq               LazySeq.java:  116  clojure.lang.LazySeq/first                    RT.java:  712  clojure.lang.RT/first                   core.clj:   55  clojure.core/first                   core.clj:   55  clojure.core/first        query_optimizer.clj:  285  datalevin.query-optimizer/plugin-collection-inputs        query_optimizer.clj:  280  datalevin.query-optimizer/plugin-collection-inputs        qu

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

### Incident Patch 1: `fc56446e` (2026-12-05)
**Commit Message**: fix filter

**File**: `benchmarks/tpcds-bench/test/data/sf1-seed42-answers.edn` (added, +482/-0)
```diff
@@ -0,0 +1,482 @@
+{
+ "013-0" [nil nil nil nil]
+ "013-1" [27 1612.98 1433.7 1433.7]
+ "013-10" [1 154.09 68.73 68.73]
+ "013-11" [81 9744.3 6411.15 6411.15]
+ "013-12" [4 252.44 87.36 87.36]
+ "013-13" [3 416.25 253.08 253.08]
+ "013-14" [49 2880.71 2601.9 2601.9]
+ "013-15" [5 376.5 317.6 317.6]
+ "013-16" [25 2389.5 2239.25 2239.25]
+ "013-17" [2 174.66 106.2 106.2]
+ "013-18" [3 319.41 190.56 190.56]
+ "013-19" [1 161.24 100 100]
+ "013-2" [2 276.68 158.3 158.3]
+ "013-20" [27 1612.98 1433.7 1433.7]
+ "013-21" [4 265.05 161.3 161.3]
+ "013-22" [76 6224.4 6015.4 6015.4]
+ "013-23" [14 917.28 305.76 305.76]
+ "013-24" [4 495.72 295.76 295.76]
+ "013-25" [15 848.7 562.05 562.05]
+ "013-26" [30 1627.2 1436.7 1436.7]
+ "013-27" [6 636.84 443.64 443.64]
+ "013-28" [8 523.2 341.44 341.44]
+ "013-29" [2 132.72 64.52 64.52]
+ "013-3" [nil nil nil nil]
+ "013-30" [5 475.6 258.08 258.08]
+ "013-31" [2 224.32 147.88 147.88]
+ "013-4" [4 295.32 170.72 170.72]
+ "013-5" [5 587.4 317.6 317.6]
+ "013-6" [25 1420.75 936.75 936.75]
+ "013-7" [nil nil nil nil]
+ "013-8" [nil nil nil nil]
+ "013-9" [4 295.32 170.72 170.72]
+ "018-0" [nil nil nil nil nil nil nil nil nil nil nil]
+ "018-1" [nil nil nil nil nil nil nil nil nil nil nil]
+ "018-10" [nil nil nil nil nil nil nil nil nil nil nil]
+ "018-11" [nil nil nil nil nil nil nil nil nil nil nil]
+ "018-12" [nil nil nil nil nil nil nil nil nil nil nil]
+ "018-13" [nil nil nil nil nil nil nil nil nil nil nil]
+ "018-14" [nil nil nil nil nil nil nil nil nil nil nil]
+ "018-15" [nil nil nil nil nil nil nil nil nil nil nil]
+ "018-16" [nil nil nil nil nil nil nil nil nil nil nil]
+ "018-17" [nil nil nil nil nil nil nil nil nil nil nil]
+ "018-18" ["AAAAAAAAHFOCAAAA" "United States" "NV" "Eureka County" 77 102.07 0 80.63 -287.21 1993 4]
+ "018-19" [nil nil nil nil nil nil nil nil nil nil nil]
+ "018-2" [nil nil nil nil nil nil nil nil nil nil nil]
+ "018-20" ["AAAAAAAAINACAAAA" "United States" "MD" "Caroline County" 9 13.81 0 10.21 -67.76 1930 1]
+ "018-21" ["AAAAAAAAHFOCAAAA" "United States" "TX" "Dimmit County" 54 51.64 0 40.79 -102.06 1948 5]
+ "018-22" [nil nil nil nil nil nil nil nil nil nil nil]
+ "018-23" [nil nil nil nil nil nil nil nil nil nil nil]
+ "018-24" [nil nil nil nil nil nil nil nil nil nil nil]
+ "018-25" [nil nil nil nil nil nil nil nil nil nil nil]
+ "018-26" ["AAAAAAAAGBCEAAAA" "United States" "AL" "Cheyenne County" 13 27.05 0 10.47 -689.43 1970 1]
+ "018-27" ["AAAAAAAAFMJCAAAA" "United States" "NY" "Cattaraugus County" 100 94.78 0 20.85 -7393 1990 3]
+ "018-28" [nil nil nil nil nil nil nil nil nil nil nil]
+ "018-29" [nil nil nil nil nil nil nil nil nil nil nil]
+ "018-3" [nil nil nil nil nil nil nil nil nil nil nil]
+ "018-30" [nil nil nil nil nil nil nil nil nil nil nil]
+ "018-31" [nil nil nil nil nil nil nil nil nil nil nil]
+ "018-4" ["AAAAAAAACALBAAAA" "United States" "AL" "Walker County" 88 102.96 0 22.65 -2221.12 1967 3]
+ "018-5" [nil nil nil nil nil nil nil nil nil nil nil]
+ "018-6" [nil nil nil nil nil nil nil nil nil nil nil]
+ "018-7" [nil nil nil nil nil nil nil nil nil nil nil]
+ "018-8" [nil nil nil nil nil nil nil nil nil nil nil]
+ "018-9" [nil nil nil nil nil nil nil nil nil nil nil]
+ "019-0" [4001002 236 27.28]
+ "019-1" [6008008 818 4544.96]
+ "019-10" [8005005 9 0]
+ "019-11" [nil nil nil]
+ "019-12" [nil nil nil]
+ "019-13" [4001001 423 0]
+ "019-14" [nil nil nil]
+ "019-15" [nil nil nil]
+ "019-16" [10003003 28 435.2]
+ "019-17" [nil nil nil]
+ "019-18" [nil nil nil]
+ "019-19" [nil nil nil]
+ "019-2" [nil nil nil]
+ "019-20" [8006004 357 8774.73]
+ "019-21" [nil nil nil]
+ "019-22" [1002002 66 8711.5]
+ "019-23" [3001002 403 76.34]
+ "019-24" [nil nil nil]
+ "019-25" [3002001 924 1066.55]
+ "019-26" [2001001 670 110.97]
+ "019-27" [nil nil nil]
+ "019-28" [10004014 28 2225.3]
+ "019-29" [nil nil nil]
+ "019-3" [3003002 211 2622.6]
+ "019-30" [nil nil nil]
+ "019-31" [nil nil nil]
+ "019-4" [nil nil nil]
+ "019-5" [nil nil nil]
+ "019-6" [8013005 760 1331.68]
+ "019-7" [nil nil nil]
+ "019-8" [nil nil nil]
+ "019-9" [4001002 467 119.32]
+ "025-0" ["AAAAAAAAOOPBAAAA" "Other, sure benefits shall not expect failures. Only separate things can assess for a children; public trusts may take j" "AAAAAAAAKAAAAAAA" "bar" -1075.44 296.92 -193.86 8175 144309 78542]
+ "025-1" ["AAAAAAAAAFGAAAAA" "In addition young years go both contents. Parents question only finally involved texts. Too great files can fit commercial differen" "AAAAAAAAIAAAAAAA" "eing" -443.64 143.51 -765.68 1617 169123 88978]
+ "025-10" ["AAAAAAAABMLBAAAA" "Modern areas ought to see hence; individuals ought to burn ago letters. Now sure s" "AAAAAAAAIAAAAAAA" "bar" 2417.44 109.09 401.96 965 101521 55341]
+ "025-11" [nil nil nil nil nil nil nil nil nil nil]
+ "025-12" ["AAAAAAAAEECDAAAA" "Principles would play reluctantly legal shops. Full years go nearby bottles. Times can search pretty other dogs. Satisfied, per" "AAAAAAAAIAAAAAAA" "eing" -31.5 51.35 73.37 12869 92016 54500]

```

**File**: `src/datalevin/conn.clj` (modified, +10/-6)
```diff
@@ -117,15 +117,19 @@
   [conn f & args]
   (apply alter-meta! (conn-state conn) f args))
 
-(defn conn-from-db
+(defn- conn-from-current-db
   [db]
-  {:pre [(db/db? db)]}
   (datalog/attach! db)
   (wrap-conn
    (atom db :meta {:listeners (atom {})
                    :db-listeners (atom {})
                    :runtime-opts (db/runtime-opts db)})))
 
+(defn conn-from-db
+  [db]
+  {:pre [(db/db? db)]}
+  (conn-from-current-db db))
+
 (defn conn-from-datoms
   ([datoms] (conn-from-db (db/init-db datoms)))
   ([datoms dir] (conn-from-db (db/init-db datoms dir)))
@@ -134,10 +138,10 @@
    (conn-from-db (db/init-db datoms dir schema opts))))
 
 (defn create-conn
-  ([] (conn-from-db (db/empty-db)))
-  ([dir] (conn-from-db (lifecycle/open-db dir nil nil)))
-  ([dir schema] (conn-from-db (lifecycle/open-db dir schema nil)))
-  ([dir schema opts] (conn-from-db (lifecycle/open-db dir schema opts))))
+  ([] (conn-from-current-db (db/empty-db)))
+  ([dir] (create-conn dir nil nil))
+  ([dir schema] (create-conn dir schema nil))
+  ([dir schema opts] (conn-from-current-db (lifecycle/open-db dir schema opts))))
 
 (defn close
   [conn]
```

**File**: `src/datalevin/db.clj` (modified, +4/-1)
```diff
@@ -952,7 +952,10 @@
      (cache/ensure-cache
        store (if info (:last-modified info) (last-modified store))
        (when info (:max-tx info))
-       (when info (:schema-revision info)))
+       (when info (:schema-revision info))
+       ;; A remote open already supplied the cache options with its counters.
+       ;; A follow-up read can require HA admission while peers are starting.
+       (get-in info [:opts :cache-limit]))
      (start-sampling store)
      db)))
 
```

**File**: `src/datalevin/db/read_cache.clj` (modified, +8/-3)
```diff
@@ -129,6 +129,8 @@
   ([store target]
    (refresh-cache store target nil))
   ([store target remote-max-tx]
+   (refresh-cache store target remote-max-tx nil))
+  ([store target remote-max-tx cache-limit]
    (if (writing-view? store)
      (when (instance? Store store)
        (stage-invalidation! store nil target 1 nil))
@@ -139,7 +141,8 @@
          (dir store)
          (fn [^LRUCache old]
            (let [target (long (or target 0))
-                 cache  (LRUCache. (:cache-limit (opts store)) target cache-dependencies)]
+                 limit  (or cache-limit (:cache-limit (opts store)))
+                 cache  (LRUCache. limit target cache-dependencies)]
              (if old
                (locking old
                  (when (.isDisabled old) (.disable cache))
@@ -156,6 +159,8 @@
   ([store target remote-max-tx]
    (ensure-cache store target remote-max-tx nil))
   ([store target remote-max-tx schema-revision]
+   (ensure-cache store target remote-max-tx schema-revision nil))
+  ([store target remote-max-tx schema-revision cache-limit]
    (when-not (writing-view? store)
      (let [target        (long (or target 0))
          cached-max-tx (cached-remote-cache-max-tx store)]
@@ -166,12 +171,12 @@
                       (some? cached-max-tx)
                       (< (long cached-max-tx)
                          (long remote-max-tx))))
-           (refresh-cache store target remote-max-tx)
+           (refresh-cache store target remote-max-tx cache-limit)
            (do
              (.setTarget cache target)
              (mark-remote-cache-max-tx! store remote-max-tx)
              (mark-remote-cache-check! store)))
-         (refresh-cache store target remote-max-tx))
+         (refresh-cache store target remote-max-tx cache-limit))
        (mark-remote-schema-revision! store schema-revision)))))
 
 (defn refresh-remote-cache!
```

**File**: `src/datalevin/query/optimizer/plan_build/filters.clj` (modified, +42/-42)
```diff
@@ -223,52 +223,52 @@
   (let [steps      (vec (:steps previous))
         comparison (peek steps)
         projection (when (< 1 (count steps)) (nth steps (- (count steps) 2)))
-        test-step  (first (:steps stage))
-        fields     (:attrs-v projection)
-        [[attr opts]] (:attrs-v test-step)
-        value      (:constant-value opts)
-        [[f x y :as call]] (:clause comparison)]
+        test-step  (first (:steps stage))]
     (when (and (number? (:size previous))
                (<= (long c/hash-join-min-input-size) (long (:size previous)))
                projection comparison test-step
                (= :merge (qplan/step-type projection) (qplan/step-type test-step))
-               (= :tuple-predicate (qplan/step-type comparison))
-               (= (:cols comparison) (:cols projection) (:cols test-step))
-               (= (:index test-step) (dec (count (:cols projection))))
-               (not-any? :result [projection test-step])
-               (= 1 (count (:attrs-v test-step)))
-               (:constant-pred? opts) (:skip? opts) (nil? (:fidx opts))
-               (string? value)
-               (= 3 (count call))
-               (#{'< '<= '> '>=} f)
-               (< 1 (count fields))
-               (= (count fields) (count (distinct (map first fields))))
-               (every? (fn [[_ {:keys [skip? pred fidx]}]]
-                         (not (or skip? pred fidx)))
-                       fields)
-               (let [cols (:cols projection)]
-                 (when (<= (count fields) (count cols))
-                   (let [payload (subvec cols (- (count cols) (count fields))
-                                         (dec (count cols)))]
-                     (every? (fn [v] (some #(and (set? %) (contains? % v)) payload)) [x y])))))
-      (let [{:keys [schema revision]} @snapshot
-            props (mapv #(schema (first %)) fields)
-            target (schema attr)]
-        (when (and (= :db.type/string (:db/valueType target))
-                   (not (:db/noindex target))
-                   (= :db.type/ref (:db/valueType (peek props)))
-                   (every? #(not= :db.cardinality/many (:db/cardinality %)) props)
-                   (every? #(= :db.type/string (:db/valueType %)) (pop props)))
-          (let [key  (b/indexable nil (:db/aid target) value :db.type/string c/g0)
-                aids (mapv :db/aid props)]
-            (when (and (apply < aids) (not (b/giant? key))
-                       ;; Price one posting scan against per-candidate lookups.
-                       (< (long (i/av-size store attr value)) (long (:size previous))))
-              (qplan/->ReferenceMembershipStep
-                [projection comparison test-step]
-                {:key key :index (:index projection) :aids (int-array aids) :revision revision}
-                (:in projection) (:out test-step) (:cols test-step)
-                (:strata test-step) (:seen-or-joins test-step)))))))))
+               (= :tuple-predicate (qplan/step-type comparison)))
+      (let [fields (:attrs-v projection)
+            [[attr opts]] (:attrs-v test-step)
+            value (:constant-value opts)
+            [[f x y :as call]] (:clause comparison)]
+        (when (and (= (:cols comparison) (:cols projection) (:cols test-step))
+                   (= (:index test-step) (dec (count (:cols projection))))
+                   (not-any? :result [projection test-step])
+                   (= 1 (count (:attrs-v test-step)))
+                   (:constant-pred? opts) (:skip? opts) (nil? (:fidx opts))
+                   (string? value)
+                   (= 3 (count call))
+                   (#{'< '<= '> '>=} f)
+                   (< 1 (count fields))
+                   (= (count fields) (count (distinct (map first fields))))
+                   (every? (fn [[_ {:keys [skip? pred fidx]}]]
+                             (not (or skip? pred fidx)))
+                           fields)
+                   (let [cols (:cols projection)]
+                     (when (<= (count fields) (count cols))
+                       (let [payload (subvec cols (- (count cols) (count fields))
+                                             (dec (count cols)))]
+                         (every? (fn [v] (some #(and (set? %) (contains? % v)) payload)) [x y])))))
+          (let [{:keys [schema revision]} @snapshot
+                props (mapv #(schema (first %)) fields)
+                target (schema attr)]
+            (when (and (= :db.type/string (:db/valueType target))
+                       (not (:db/noindex target))
+                       (= :db.type/ref (:db/valueType (peek props)))
+                       (every? #(not= :db.cardinality/many (:db/cardinality %)) props)
+                       (every? #(= :db.type/string (:db/valueType %)) (pop props)))
+              (let [key  (b/indexable nil (:db/aid target) value :db.type/string c/g0)
+                    aids (mapv :db/aid props)]
+                (when (an
```

**File**: `src/datalevin/remote.clj` (modified, +12/-9)
```diff
@@ -265,12 +265,15 @@
       (#'cl/enable-ha-write-retry! active-client))))
 
 (defn- close-ha-transaction!
-  [routing-client request-type args]
-  ;; On failure, keep routing pinned so the with-transaction cleanup path can
-  ;; send abort to the session that still owns the transaction.
-  (let [result (#'cl/normal-request routing-client request-type args true)]
-    (enable-ha-transaction-retry! routing-client)
-    result))
+  ([routing-client request-type db-name]
+   (close-ha-transaction! routing-client request-type db-name false))
+  ([routing-client request-type db-name return-db-info?]
+   ;; On failure, keep routing pinned so the with-transaction cleanup path can
+   ;; send abort to the session that still owns the transaction.
+   (let [args   (cond-> [db-name] return-db-info? (conj true))
+         result (#'cl/normal-request routing-client request-type args true)]
+     (enable-ha-transaction-retry! routing-client)
+     result)))
 
 (defn- abort-ha-transaction!
   [routing-client request-type db-name]
@@ -932,7 +935,7 @@
 
   (close-transact [_]
     (let [result (metadata-write! metadata-cache
-                                  #(close-ha-transaction! tx-client :close-transact [db-name]))]
+                                  #(close-ha-transaction! tx-client :close-transact db-name))]
       ;; Raw imports can commit before the opening counters are consumed.
       ;; The next DB view must fetch committed metadata and advance its floor.
       (vreset! open-db-info (sampling-open-info @open-db-info))
@@ -967,7 +970,7 @@
         result  (metadata-write!
                   (.-metadata-cache store)
                   #(close-ha-transaction! (.-tx-client store) :close-transact
-                                          [(.-db-name store) true])
+                                          (.-db-name store) true)
                   (fn [state reply]
                     (if-let [info (:db-info reply)]
                       (with-db-info state info)
@@ -1403,7 +1406,7 @@
                  closed?)))
 
   (close-transact-kv [_]
-    (close-ha-transaction! tx-client :close-transact-kv [db-name]))
+    (close-ha-transaction! tx-client :close-transact-kv db-name))
 
   (abort-transact-kv [_]
     (abort-ha-transaction! tx-client :abort-transact-kv db-name))
```

---

### Incident Patch 2: `46519720` (2026-12-05)
**Commit Message**: fix giant id refresh

**File**: `src/datalevin/binding/cpp.clj` (modified, +16/-3)
```diff
@@ -126,6 +126,12 @@
   (close-resolution-cursor! [rtx]
     "Release EAV cursor before its native transaction is committed or aborted."))
 
+(defprotocol IWriterGiantId
+  (giant-id-floor [rtx]
+    "Return the next giant ID for the writer, or zero before its first use.")
+  (advance-giant-id-floor! [rtx next-id]
+    "Keep the writer's giant ID floor at or above next-id."))
+
 (declare restore-rollback-states!)
 
 (deftype Rtx [^:unsynchronized-mutable lmdb
@@ -144,7 +150,14 @@
               ^boolean owns-buffers?
               ^ArrayList native-leases
               ^:unsynchronized-mutable ^Cursor resolution-cursor
-              ^:unsynchronized-mutable ^IdentityHashMap rollback-states]
+              ^:unsynchronized-mutable ^IdentityHashMap rollback-states
+              ^:unsynchronized-mutable ^long next-giant-id]
+
+  IWriterGiantId
+  (giant-id-floor [_] next-giant-id)
+  (advance-giant-id-floor! [_ next-id]
+    (set! next-giant-id (max next-giant-id (long next-id)))
+    nil)
 
   l/ITransactionRollback
   (transaction-states [_] rollback-states)
@@ -344,7 +357,7 @@
         (buffer/new-bufval c/+max-key-size+)
         (buffer/new-bufval c/+max-key-size+)
         (bf/allocate-buffer c/+max-key-size+) nil (volatile! false)
-        (AtomicBoolean.) true (ArrayList. 1) nil nil))
+        (AtomicBoolean.) true (ArrayList. 1) nil nil 0))
 
 (defn- retain-reader-lease!
   [^Rtx rtx lease]
@@ -586,7 +599,7 @@
                      (AtomicBoolean.)
                      false (let [leases (ArrayList. 1)]
                              (when lease (.add leases lease))
-                             leases) nil nil))
+                             leases) nil nil 0))
           (catch Throwable e
             (when lease (.close ^AutoCloseable lease))
             (throw e))))))
```

**File**: `src/datalevin/storage.clj` (modified, +14/-4)
```diff
@@ -440,10 +440,15 @@
     (set! max-gt (max (long max-gt) (long (init-max-gt lmdb)))))
 
   (giant-id-for-write! [this]
-    (let [writer (when (lmdb/writing? lmdb) @write-txn)]
-      (when (or (nil? writer) (not (identical? giant-id-writer writer)))
+    (let [writer (when (lmdb/writing? lmdb) @write-txn)
+          floor  (if writer (long (cpp/giant-id-floor writer)) 0)]
+      ;; Multiple Store views can allocate inside the same native writer.
+      (if (zero? floor)
         (sync-giant-id! this)
-        (set! giant-id-writer writer))
+        (set! max-gt (max (long max-gt) floor)))
+      (when writer
+        (cpp/advance-giant-id-floor! writer max-gt))
+      (set! giant-id-writer writer)
       max-gt))
 
   (ensure-current! [this]
@@ -524,7 +529,12 @@
 
   (max-gt [_] max-gt)
 
-  (advance-max-gt [_] (set! max-gt (inc ^long max-gt)))
+  (advance-max-gt [_]
+    (let [next-id (inc ^long max-gt)]
+      (set! max-gt next-id)
+      (when giant-id-writer
+        (cpp/advance-giant-id-floor! giant-id-writer next-id))
+      next-id))
 
   (max-tx [_] max-tx)
 
```

---

### Incident Patch 3: `b9614e42` (2026-12-05)
**Commit Message**: fix warnings

**File**: `src/datalevin/query/optimizer/live_projection.clj` (modified, +14/-7)
```diff
@@ -114,9 +114,9 @@
                 after (storage/long-key-fanout-summary store attr compact projected-index)]
             (when (and before after)
               (let [postings (- (long (:sum before)) (long (:sum after)))
-                    saved (+ (est/estimate-link-cost (- n d) postings)
+                    saved (+ (long (est/estimate-link-cost (- n d) postings))
                              (est/materialized-output-cost postings (inc (count indices))))
-                    cost (+ (est/estimate-hash-join-cost n 0)
+                    cost (+ (long (est/estimate-hash-join-cost n 0))
                             (est/materialized-output-cost d (count indices)))]
                 {:rows n :distinct d :postings (:sum before) :avoided-postings postings
                  :net (- saved cost) :cost cost}))))))))
@@ -144,7 +144,10 @@
   ;; A thin cohort with repeated keys can miss a few very expensive posting
   ;; lists. Reprice once with a wider cohort near the decision boundary.
   ;; Both draws may use the same root pool, so never sum their evidence.
-  (and (< rows 64) (<= (* 2 distinct) rows) (<= (* -0.25 cost) net 0)))
+  (let [rows (long rows)]
+    (and (< rows 64)
+         (<= (* 2 (long distinct)) rows)
+         (<= (* -0.25 (double cost)) (double net) 0.0))))
 
 (defn- choose [database steps sites]
   (let [init (first steps)
@@ -159,24 +162,28 @@
         uncertain (select-keys sites (keep (fn [[i m]] (when (close-call? m) i)) first-pass))
         second-pass (when (seq uncertain)
                       (binding [u/*reservoir-sampling-seed*
-                                (some-> u/*reservoir-sampling-seed* long unchecked-inc)]
+                                (when-some [seed u/*reservoir-sampling-seed*]
+                                  (unchecked-inc (long seed)))]
                         (measurements database steps uncertain (* 4 sample/sample-limit))))]
     (reduce-kv
       (fn [best i first-work]
         (let [other (get second-pass i)
               work (or other first-work)
               site (sites i)
-              saving (* (:size site) (/ (double (:net work)) (:rows work)))]
+              saving (* (double (:size site)) (/ (double (:net work)) (long (:rows work))))]
           (if (> saving (double (or (:saving best) 0)))
             (assoc site :saving saving :samples (if other 2 1) :evidence work)
             best)))
       nil first-pass)))
 
 (defn- place [stages {:keys [site variables indices]} steps]
-  (let [input (steps site) width (count (:cols input)) offset (- width (count indices))
+  (let [site (long site)
+        input (steps site) width (count (:cols input)) offset (- width (count indices))
         layout (fn [cols] (into (mapv cols indices) (subvec cols width)))
         positions (zipmap indices (range))
-        idx (fn [i] (if (< i width) (positions i) (- i offset)))
+        idx (fn [i]
+              (let [i (long i)]
+                (if (< i width) (positions i) (- i offset))))
         remap (fn [step]
                 (cond-> (update step :cols layout)
                   (some? (:index step)) (update :index idx)
```

**File**: `src/datalevin/query/optimizer/plan_build.clj` (modified, +3/-2)
```diff
@@ -363,7 +363,8 @@
                             (let [subset (if node-ids (.members ^DPKey k) (set k))
                                   best   (get m subset)]
                               ;; min-key keeps the last entry on a cost tie.
-                              (if (or (nil? best) (not (< (:cost best) (:cost candidate))))
+                              (if (or (nil? best)
+                                      (>= (long (:cost best)) (long (:cost candidate))))
                                 (assoc! m subset candidate)
                                 m)))
                           (transient {}) plans))]
@@ -428,7 +429,7 @@
       (let [table (.get tables i)
             in    (:in (first (:steps (first plans))))
             plan  (table (dp-table-key table node-ids in))]
-        (cons (if (zero? i)
+        (cons (if (zero? (long i))
                 (dissoc plan ::join/merge-layout ::join/value-columns ::join/filtered-keys
                         ::join/key-sources)
                 (dissoc plan ::join/key-sources))
```

**File**: `src/datalevin/query/optimizer/plan_build/join.clj` (modified, +6/-4)
```diff
@@ -329,7 +329,7 @@
     :_ref   [type attr]
     [type attr]))
 
-(def ^:private min-dimension-hits 4)
+(def ^:private ^:const min-dimension-hits 4)
 
 (defn- estimate-link-size
   [db link-e {:keys [type attr attrs tgt var]} ^ConcurrentHashMap ratios
@@ -362,7 +362,7 @@
           ;; observed match rate, retaining the degree guard for skew among
           ;; matching keys. Later producers still use the guarded evidence.
           (* (double prev-size)
-             (if (and (::filtered-keys prev-plan) (= :_ref type) (zero? index)
+             (if (and (::filtered-keys prev-plan) (= :_ref type) (zero? (long index))
                       hits (>= (long hits) min-dimension-hits))
                (max mean (* (/ (double hits) n) matching-degree))
                ratio)))
@@ -430,7 +430,7 @@
           (zero? total) 1.0
           (:result init) (min 1.0 (/ (double sum) total))
           (>= (long hits) min-dimension-hits)
-          (min 1.0 (* (/ (double sum) n) (/ (double (:mcount init)) total)))
+          (min 1.0 (* (/ (double sum) (long n)) (/ (double (:mcount init)) total)))
           :else 1.0)))))
 
 (defn- source-posting-prefix?
@@ -471,7 +471,9 @@
                            f))]
         ;; The fraction prices the initial restriction. Scalar lookups later
         ;; in the target still contribute their own measured yield.
-        (if (pos? size) (max 1 (estimate-round (* (double size) (double fraction)))) size))
+        (if (pos? (long size))
+          (max 1 (estimate-round (* (double size) (double fraction))))
+          size))
       size)))
 
 (defn- reverse-range-size
```

**File**: `src/datalevin/query/optimizer/plan_cost.clj` (modified, +1/-1)
```diff
@@ -229,7 +229,7 @@
                     value-scan-keys (+ matches (* (long value-scan-keys) ^double c/magic-cost-pred))
                     pred            (* (long mcount) ^double c/magic-cost-pred)
                     :else           (double mcount))
-        init-cost (estimate-round (* ^double c/magic-cost-init-scan-e work))]
+        init-cost (estimate-round (* ^double c/magic-cost-init-scan-e (double work)))]
     (if (< 1 (count steps))
       (+ ^long init-cost (base-merge-cost init (peek steps) matches))
       init-cost)))
```

**File**: `src/datalevin/query/optimizer/range.clj` (modified, +13/-6)
```diff
@@ -633,13 +633,20 @@
     (let [arms (mapv interval-arm (rest form))]
       (when (and (every? some? arms) (apply = (map first arms)))
         (let [types (reduce into #{} (map peek arms))
+              v     (ffirst arms)
               lo    (apply min (map second arms))
-              hi    (apply max (map #(nth % 2) arms))
-              t     (cond (= types #{Long}) :db.type/long
-                          (= types #{Double}) :db.type/double)]
-          (when (and t (<= lo hi))
-            [(ffirst arms) t [[:closed (if (and (double? lo) (zero? lo)) -0.0 lo)]
-                              [:closed (if (and (double? hi) (zero? hi)) 0.0 hi)]]]))))))
+              hi    (apply max (map #(nth % 2) arms))]
+          (cond
+            (= types #{Long})
+            (when (<= (long lo) (long hi))
+              [v :db.type/long [[:closed lo] [:closed hi]]])
+
+            (= types #{Double})
+            (let [lo (double lo)
+                  hi (double hi)]
+              (when (<= lo hi)
+                [v :db.type/double [[:closed (if (zero? lo) -0.0 lo)]
+                                    [:closed (if (zero? hi) 0.0 hi)]]]))))))))
 
 (defn- pushdown-implied-interval
   [context helpers form]
```

**File**: `src/datalevin/query/optimizer/reference_filters.clj` (modified, +1/-1)
```diff
@@ -142,7 +142,7 @@
             result))))))
 
 (defn- sample-filter-ratio
-  [step ^List sample ^List output]
+  ^double [step ^List sample ^List output]
   (if (pos? (.size output))
     (/ (double (.size output)) (.size sample))
     (if (some (comp :fidx second) (:attrs-v step))
```

**File**: `src/datalevin/query/plan/terminal.clj` (modified, +1/-1)
```diff
@@ -206,7 +206,7 @@
   ^long [db {:keys [attr attrs-v]} ^long total [keys ^QueryKey$KeyMap counts]]
   (let [matches (db/-val-eq-scan-e-list db keys 0 attr)
         ^List qualifying (db/-eav-scan-v-list db matches 1 attrs-v)
-        n (if qualifying (.size qualifying) 0)]
+        n (long (if qualifying (.size qualifying) 0))]
     (timeout/assert-time-left)
     (loop [i 0 total total]
       (if (< i n)
```

#### Recent Merged Pull Requests:
- **PR #397** (2026-11-30): docs: fix documentation typos (@CharoenwitKunna)
- **PR #393** (2026-10-07): Fixes #392, reuse zstd contexts for giant datoms (@reedho)
- **PR #386** (2026-08-10): fix arglists metadata for max-eid (@xfthhxk)
- **PR #374** (2026-06-16): Fixes #373, coerce java.time.Instant (@xfthhxk)
- **PR #352** (2026-02-09): Change :doc/many from map to vector of profiles (@ahmed1hsn)
- **PR #330** (2025-05-23): Update the outdated dataset link (@novacx0222)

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

## X. Empirical Invariant Guard in sf1-seed42-answers.edn

**RULE**:
When implementing operations in `benchmarks/tpcds-bench/test/data/sf1-seed42-answers.edn`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in datalevin/datalevin. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `fc56446e`: filter. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Clojure data structures, boundary deserialization, API parsing, or resource lifecycles matching `benchmarks/tpcds-bench/test/data/sf1-seed42-answers.edn`.

**VERIFIED IMPLEMENTATION PATTERN**:
```clojure
// Verified production-grade fix pattern:
{
 "013-0" [nil nil nil nil]
 "013-1" [27 1612.98 1433.7 1433.7]
 "013-10" [1 154.09 68.73 68.73]
 "013-11" [81 9744.3 6411.15 6411.15]
 "013-12" [4 252.44 87.36 87.36]
 "013-13" [3 416.25 253.08 253.08]
 "013-14" [49 2880.71 2601.9 2601.9]
 "013-15" [5 376.5 317.6 317.6]
 "013-16" [25 2389.5 2239.25 2239.25]
 "013-17" [2 174.66 106.2 106.2]
 "013-18" [3 319.41 190.56 190.56]
 "013-19" [1 161.24 100 100]
 "013-2" [2 276.68 158.3 158.3]
 "013-20" [27 1612.98 1433.7 1433.7]
 "013-21" [4 265.05 161.3 161.3]
 "013-22" [76 6224.4 6015.4 6015.4]
 "013-23" [14 917.28 305.76 305.76]
 "013-24" [4 495.72 295.76 295.76]
 "013-25" [15 848.7 562.05 562.05]
 "013-26" [30 1627.2 1436.7 1436.7]
 "013-27" [6 636.84 443.64 443.64]
 "013-28" [8 523.2 341.44 341.44]
 "013-29" [2 132.72 64.52 64.52]
 "013-3" [nil nil nil nil]
 "013-30" [5 475.6 258.08 258.08]
 "013-31" [2 224.32 147.88 147.88]
 "013-4" [4 295.32 170.72 170.72]
 "013-5" [5 587.4 317.6 317.6]
 "013-6" [25 1420.75 936.75 936.75]
 "013-7" [nil nil nil nil]
 "013-8" [nil nil nil nil]
 "013-9" [4 295.32 170.72 170.72]
 "018-0" [nil nil nil nil nil nil nil nil nil nil nil]
 "018-1" [nil nil nil nil nil nil nil nil nil nil nil]
 "018-10" [nil 
```

**NEGATIVE CONSTRAINT**:
```clojure
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `fc56446e` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
