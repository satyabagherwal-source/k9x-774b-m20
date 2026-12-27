# Domain D — Research & Knowledge Intelligence: Research & Knowledge Intelligence: datalevin-datalevin-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "datalevin-datalevin-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-27T22:45:12.465Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-datalevin-datalevin-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [datalevin-datalevin-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-27T22:45:12.465Z`  
> **Learning ID**: `LEARN-EVO-datalevin-datalevin-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain D (Research & Knowledge Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), G (Architecture Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), F (Design Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence), A (Human & Need Intelligence), B (Product Intelligence), C (Market & Business Intelligence)
- **Confidence Rating**: 66%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from datalevin-datalevin-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/datalevin-datalevin-learnings.md`  
> **Source**: github ([https://github.com/datalevin/datalevin](https://github.com/datalevin/datalevin))  
> **Source Version**: `f22d0824`  
> **License**: EPL-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-27T22:41:29.271Z  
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
> **Harvest Timestamp**: 2026-12-27T22:41:29.266Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `datalevin/datalevin`
- **Description**: A simple, fast and versatile Datalog database
- **Primary Language / Ecosystem**: Clojure
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 1507 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `src/rust/src/roaring/bitmap/util.rs`
```
use core::ops::{Bound, RangeBounds, RangeInclusive};

/// Returns the container key and the index
/// in this container for a given integer.
#[inline]
pub fn split(value: u32) -> (u16, u16) {
    ((value >> 16) as u16, value as u16)
}

/// Returns the original integer from the container
/// key and the index of it in the container.
#[inline]
pub fn join(high: u16, low: u16) -> u32 {
    (u32::from(high) << 16) + u32::from(low)
}

#[derive(Debug, Copy, Clone, PartialEq, Eq)]
pub enum ConvertRangeError {
    Empty,
    StartGreaterThanEnd,
    StartAndEndEqualExcluded,
}

/// Convert a `RangeBounds<u32>` object to `RangeInclusive<u32>`,
pub fn convert_range_to_inclusive<R>(range: R) -> Result<RangeInclusive<u32>, ConvertRangeError>
where
    R: RangeBounds<u32>,
{
    let start_bound = range.start_bound().cloned();
    let end_bound = range.end_bound().cloned();
    match (start_bound, end_bound) {
        (Bound::Excluded(s), Bound::Excluded(e)) if s == e => {
            Err(ConvertRangeError::StartAndEndEqualExcluded)
        }
        (Bound::Included(s) | Bound::Excluded(s), Bound::Included(e) | Bound::Excluded(e))
            if s > e =>
        {
            Err(ConvertRangeError::StartGreaterThanEnd)
        }
        _ => {
            let start = match start_bound {
                Bound::Included(s) => s,
                Bound::Excluded(s) => s.checked_add(1).ok_or(ConvertRangeError::Empty)?,
                Bound::Unbounded => 0,
            };

            let end = match end_bound {
                Bound::Included(e) => e,
                Bound::Excluded(e) => e.checked_sub(1).ok_or(ConvertRangeError::Empty)?,
                Bound::Unbounded => u32::MAX,
            };

            if start > end {
                // This handles e.g. `x..x`: we've ruled out `start > end` overall, so a value must
                // have been changed via exclusion.
                Err(ConvertRangeError::Empty)
            } else {
                Ok(start..=end)
            }
        }
    }
}

```

### Core Architecture Module: `src/rust/src/roaring/treemap/util.rs`
```
use core::ops::{Bound, RangeBounds, RangeInclusive};

#[inline]
pub fn split(value: u64) -> (u32, u32) {
    ((value >> 32) as u32, value as u32)
}

#[inline]
pub fn join(high: u32, low: u32) -> u64 {
    (u64::from(high) << 32) | u64::from(low)
}

/// Convert a `RangeBounds<u64>` object to `RangeInclusive<u64>`,
pub fn convert_range_to_inclusive<R>(range: R) -> Option<RangeInclusive<u64>>
where
    R: RangeBounds<u64>,
{
    let start: u64 = match range.start_bound() {
        Bound::Included(&i) => i,
        Bound::Excluded(&u64::MAX) => return None,
        Bound::Excluded(&i) => i + 1,
        Bound::Unbounded => 0,
    };
    let end: u64 = match range.end_bound() {
        Bound::Included(&i) => i,
        Bound::Excluded(&0) => return None,
        Bound::Excluded(&i) => i - 1,
        Bound::Unbounded => u64::MAX,
    };
    if end < start {
        return None;
    }
    Some(start..=end)
}

```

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

### Core Architecture Module: `benchmarks/LDBC-SNB-bench/scripts/bi-sf1-oracle.py`
```
"""Evaluate the published Umbra SQL on the fixed SF1 graph with DuckDB."""
import argparse
import csv
import datetime
import itertools
import json
from pathlib import Path
import re
import runpy

import duckdb

VARIANTS = ("2a", "2b", "3", "5", "7", "8a", "8b", "9", "11", "14a", "14b",
            "16a", "16b", "17", "18")


def values(path):
    with path.open() as file:
        rows = csv.reader(file, delimiter="|")
        fields = [tuple(column.split(":")) for column in next(rows)]
        for row in itertools.islice(rows, 5):
            yield dict(zip((field for field, _ in fields), row)), dict(fields)


def sql_value(value, type_name):
    if type_name == "DATE":
        return datetime.date.fromisoformat(value)
    if type_name == "DATETIME":
        return datetime.datetime.fromisoformat(value)
    if type_name.startswith("INT") or type_name == "ID":
        return int(value)
    return value


def execute(db, sql, params, types):
    sql = re.sub(r"/\*.*?\*/", "", sql, flags=re.S)
    sql = re.sub(r"--[^\n]*", "", sql)
    if "delta" in params:
        sql = sql.replace(":delta hour", f"{int(params['delta'])} hour")
    args = []

    def substitute(match):
        key = match.group(1)
        args.append(sql_value(params[key], types[key]))
        return "?"

    statement = re.sub(r"(?<!:):([a-zA-Z]\w*)", substitute, sql)
    return db.execute(statement, args).fetchall()


def json_value(value):
    if isinstance(value, datetime.datetime):
        return value.isoformat(timespec="milliseconds")
    return value


def main():
    parser = argparse.ArgumentParser(description=__doc__)
    parser.add_argument("snapshot", type=Path)
    parser.add_argument("reference", type=Path)
    parser.add_argument("parameters", type=Path)
    parser.add_argument("output", type=Path)
    args = parser.parse_args()
    db = duckdb.connect(str(args.snapshot), read_only=True)
    db.execute("SET TimeZone='UTC'; SET memory_limit='5GB'; SET threads=4")
    mapping = runpy.run_path(str(args.reference / "common/result_mapping.py"))
    with args.output.open("w") as out:
        for variant in VARIANTS:
            number = int(variant.rstrip("ab"))
            source = args.reference / "umbra/queries" / f"bi-{number}.sql"
            sql = source.read_text()
            fields = mapping["result_mapping"][number]
            columns = [entry["name"] for entry in fields]
            for params, types in values(args.parameters / f"bi-{variant}.csv"):
                result = execute(db, sql, params, types)
                rows = [dict(zip(columns, map(json_value, row), strict=True))
                        for row in result]
                inputs = json.dumps(params)
                answers = json.dumps(rows)
                out.write(f"1|{variant}|{inputs}|{answers}\n")
            print(variant, flush=True)


if __name__ == "__main__":
    main()

```

### Core Architecture Module: `benchmarks/LDBC-SNB-bench/scripts/prepare-bi.py`
```
"""Prepare the LDBC BI validation-day graph for the Datalevin loader."""
import argparse
from pathlib import Path

import duckdb

DAY = "2012-11-29"
STATIC = ("Organisation", "Place", "Tag", "TagClass")
DYNAMIC = (
    "Comment", "Forum", "Forum_hasMember_Person", "Forum_hasTag_Tag",
    "Person", "Person_hasInterest_Tag", "Person_knows_Person",
    "Person_studyAt_University",
    "Person_workAt_Company",
)
DELETES = (
    "Comment", "Post", "Forum", "Person", "Forum_hasMember_Person",
    "Person_knows_Person", "Person_likes_Comment", "Person_likes_Post",
)
EXPORTS = {
    "place": "SELECT id, name, type, PartOfPlaceId FROM Place",
    "organization": "SELECT id, name, type, LocationPlaceId FROM Organisation",
    "tagclass": "SELECT id, name, SubclassOfTagClassId FROM TagClass",
    "tag": "SELECT id, name, TypeTagClassId FROM Tag",
    "person": """SELECT id, firstName, lastName, gender,
                        epoch_ms(creationDate), LocationCityId
                 FROM Person""",
    "interest": "SELECT PersonId, TagId FROM Person_hasInterest_Tag",
    "knows": """SELECT Person1Id, Person2Id, epoch_ms(creationDate)
                FROM Person_knows_Person""",
    "work": "SELECT PersonId, CompanyId, workFrom FROM Person_workAt_Company",
    "study": """SELECT PersonId, UniversityId, classYear
                FROM Person_studyAt_University""",
    "forum": """SELECT id, title, epoch_ms(creationDate), ModeratorPersonId
                FROM Forum""",
    "member": """SELECT ForumId, PersonId, epoch_ms(creationDate)
                 FROM Forum_hasMember_Person""",
    "forum-tag": "SELECT ForumId, TagId FROM Forum_hasTag_Tag",
    "message": """SELECT MessageId, epoch_ms(creationDate), CreatorPersonId,
                         ContainerForumId, RootPostId, ParentMessageId,
                         LocationCountryId, RootPostLanguage, length,
                         content IS NOT NULL
                  FROM Message""",
    "message-tag": """SELECT t.MessageId, t.TagId
                      FROM Message_hasTag_Tag t
                      JOIN Message m USING (MessageId)
                      ORDER BY t.MessageId, t.TagId""",
    "likes": """SELECT PersonId, MessageId FROM Person_likes_Message
                ORDER BY MessageId, PersonId""",
}


def quote(value):
    return "'" + str(value).replace("'", "''") + "'"


def copy_into(db, files, target):
    for path in files:
        db.execute(f"COPY {target} FROM {quote(path)} "
                   "(DELIMITER '|', HEADER, QUOTE '', NULL '')")


def run_script(db, path):
    sql = path.read_text().replace(" WITH (storage = paged)", "")
    db.execute(sql)


def load_group(db, root, area, entities, batch=None):
    def files(entity):
        path = root / area / entity
        if batch:
            path /= f"batch_id={batch}"
        return sorted(path.glob("part-*.csv.gz"))

    for entity in entities:
        print(f"{area}/{entity}", flush=True)
        copy_into(db, files(entity), entity)
        if entity == "Person_knows_Person":
            reverse = f"{entity} (creationDate, Person2Id, Person1Id)"
            copy_into(db, files(entity), reverse)

    for entity in ("Comment_hasTag_Tag", "Post_hasTag_Tag"):
        copy_into(db, files(entity), "Message_hasTag_Tag")
    for entity in ("Person_likes_Comment", "Person_likes_Post"):
        copy_into(db, files(entity), "Person_likes_Message")
    paths = files("Post")
    if paths:
        copy_into(db, paths, "Post")
        db.execute("""
            INSERT INTO Message
            SELECT creationDate, id, id, language, content, imageFile,
                   locationIP, browserUsed, length, CreatorPersonId,
                   ContainerForumId, LocationCountryId, NULL
            FROM Post
        """)
        db.execute("DELETE FROM Post")


def main():
    parser = argparse.ArgumentParser(description=__doc__)
    parser.add_argument("data", type=Path, help="BI composite-merged-fk input")
    parser.add_argument("umbra", type=Path, help="Umbra reference directory")
    parser.add_argument("out", type=Path, help="New snapshot directory")
    args = parser.parse_args()
    args.out.mkdir()
    db = duckdb.connect(str(args.out / "snapshot.duckdb"))
    db.execute("SET TimeZone='UTC'; SET memory_limit='10GB'; SET threads=6")
    db.execute("CREATE MACRO FORCEORDER(expr) AS expr")
    for script in ("schema-composite-merged-fk", "schema-delete-candidates"):
        run_script(db, args.umbra / f"ddl/{script}.sql")

    for entity in STATIC:
        copy_into(db, sorted((args.data / "initial_snapshot/static" / entity)
                             .glob("part-*.csv.gz")), entity)
    run_script(db, args.umbra / "dml/create-static-materialized-views.sql")
    load_group(db, args.data, "initial_snapshot/dynamic", DYNAMIC)
    run_script(db, args.umbra / "dml/maintain-views.sql")

    load_group(db, args.data, "inserts/dynamic", DYNAMIC, DAY)
    for entity in DELETES:
        path = args.data / "deletes/dynamic" / entity / f"batch_id={DAY}"
        copy_into(db, sorted(path.glob("part-*.csv.gz")),
                  f"{entity}_Delete_candidates")
    run_script(db, args.umbra / "dml/maintain-views.sql")
    run_script(db, args.umbra / "dml/apply-deletes.sql")
    db.execute("CHECKPOINT")

    for name, select in EXPORTS.items():
        out = quote(args.out / f"{name}.csv")
        db.execute(f"COPY ({select}) TO {out} (DELIMITER '|', HEADER FALSE)")
        count = db.execute(f"SELECT count(*) FROM ({select})").fetchone()[0]
        print(name, count, flush=True)
    (args.out / "ready").touch()


if __name__ == "__main__":
    main()

```

### Core Architecture Module: `benchmarks/Pokec-bench/pokec.py`
```
"""Prepare and verify the read queries in Cozo v0.7.6's Pokec benchmark."""

import argparse
from collections import Counter
import csv
import hashlib
from itertools import islice
import json
import os
from pathlib import Path
import random
import re
import statistics
import tempfile
import time
from urllib.request import urlopen


VERTEX = re.compile(
    r'CREATE \(:User \{id: (\d+), completion_percentage: (\d+)'
    r'(?:, gender: "(\w+)", age: (\d+))?\}\);'
)
EDGE = re.compile(
    r'MATCH \(n:User \{id: (\d+)\}\), \(m:User \{id: (\d+)\}\) '
    r'CREATE \(n\)-\[e: Friend\]->\(m\);'
)
AGGREGATES = (
    "aggregation_group", "aggregation_count", "aggregation_filter",
    "aggregation_min_max",
)
POINT = (
    "single_vertex_read",
    *(f"expansion_{depth}_{kind}" for depth in range(1, 5)
      for kind in ("plain", "filter")),
    "neighbours_2_plain", "neighbours_2_filter_only",
    "neighbours_2_data_only", "neighbours_2_filter_data",
    "pattern_cycle", "pattern_long", "pattern_short",
)
LIMITED = {"pattern_long", "pattern_short"}
SMALL_URL = ("https://s3.eu-west-1.amazonaws.com/deps.memgraph.io/"
             "dataset/pokec/benchmark/pokec_small_import.cypher")
SMALL_SHA256 = ("3e64bffd118c18a23342233f30fc710b"
                "753f4ea173a2d166351a28b44976c308")


def source_queries(source):
    text = source.read_text()
    strings = {}
    for name in (*AGGREGATES, *POINT):
        body = text.split(f"fn {name}()", 1)[1].split("\n}", 1)[0]
        raw = re.search(r'\.run_script\(\s*(?:r#"(.*?)"#|"([^"\n]*)")',
                        body, re.DOTALL)
        if not raw:
            raise ValueError(f"Could not extract upstream query {name}")
        strings[name] = (raw[1] or raw[2]).strip()
    return strings


def parse_graph(source, output):
    users = {}
    friends = {}
    with source.open() as raw, (output / "users.tsv").open("w") as profiles, \
            (output / "friends.tsv").open("w") as edges:
        vertex_out = csv.writer(profiles, delimiter="\t", lineterminator="\n")
        edge_out = csv.writer(edges, delimiter="\t", lineterminator="\n")
        seen = 0
        for number, text in enumerate(raw, 1):
            line = text.strip()
            if match := VERTEX.fullmatch(line):
                uid, percent = map(int, match.group(1, 2))
                gender, age = match.group(3, 4)
                if uid in users or uid < 1:
                    raise ValueError(f"Invalid vertex on line {number}")
                profile = (percent, gender, None if age is None else int(age))
                users[uid] = profile
                vertex_out.writerow((uid, *profile))
            elif match := EDGE.fullmatch(line):
                start, end = map(int, match.groups())
                friends.setdefault(start, set()).add(end)
                edge_out.writerow((start, end))
                seen += 1
            elif line and line != ";":
                raise ValueError(f"Unexpected Pokec input on line {number}")
    if seen != sum(map(len, friends.values())):
        raise ValueError("Repeated directed edge in the snapshot")
    if set(friends).difference(users) or any(
        peer not in users for peers in friends.values() for peer in peers
    ):
        raise ValueError("An edge endpoint is missing from the profiles")
    return users, friends, seen


def digest(rows, name):
    if name == "aggregation_min_max":
        rows = [(low, high, f"{mean:.8f}") for low, high, mean in rows]
    encoded = sorted(json.dumps(row, separators=(",", ":"), ensure_ascii=False)
                     for row in rows)
    return hashlib.sha256("\n".join(encoded).encode()).hexdigest()


def expected_reads(users, friends, uid):
    frontiers = [{uid}]
    for _ in range(4):
        frontiers.append({v for u in frontiers[-1] for v in friends.get(u, ())})
    one, two, three, four = frontiers[1:]
    def adult(vertex):
        return (users[vertex][2] or 0) >= 18

    def ids(vertices):
        return [(vertex,) for vertex in vertices]

    neighbors = one | two
    predecessors = {u for u, peers in friends.items() if peers & three}
    return {
        "single_vertex_read": [users[uid]],
        **{f"expansion_{depth}_plain": ids(level)
           for depth, level in enumerate((one, two, three, four), 1)},
        **{f"expansion_{depth}_filter": ids(
            level if depth == 4 else filter(adult, level))
           for depth, level in enumerate((one, two, three, four), 1)},
        "neighbours_2_plain": ids(neighbors),
        "neighbours_2_filter_only": ids(filter(adult, neighbors)),
        "neighbours_2_data_only": [
            (v, users[v][2], users[v][0], users[v][1]) for v in neighbors
        ],
        "neighbours_2_filter_data": ids(filter(adult, neighbors)),
        "pattern_cycle": [(uid, peer) for peer in one
                          if uid in friends.get(peer, ())],
        "pattern_short": ids(one),
        "pattern_long": ids(predecessors),
    }


def check_spec(name, rows):
    if name in LIMITED:
        return {"count": min(1, len(rows)), "allowed": sorted(x[0] for x in rows)}
    return {"count": len(rows), "digest": digest(rows, name)}


def pagerank(users, friends, updates):
    """Power iteration over the snapshot, independent of both engines."""
    n = len(users)
    scores = dict.fromkeys(users, 1.0 / n)
    for _ in range(updates):
        dangling = sum(scores[v] for v in users if not friends.get(v))
        result = dict.fromkeys(users, (0.15 + 0.85 * dangling) / n)
        for v, peers in friends.items():
            if peers:
                share = 0.85 * scores[v] / len(peers)
                for w in peers:
                    result[w] += share
        scores = result
    return sorted(scores.items())


def prepare_data(source, output, seed_count, cozo_source=None):
    output.mkdir(parents=True, exist_ok=False)
    users, friends, edges = parse_graph(source, output)
    age_counts = Counter(age for _, _, age in users.values())
    aggregates = {
        "aggregation_group": list(age_counts.items()),
        "aggregation_count": [(len(users), len(users))],
        "aggregation_filter": [(age, n) for age, n in age_counts.items()
                               if (age or 0) >= 18],
        "aggregation_min_max": [(min(users), max(users), sum(users) / len(users))],
    }
    cases = [{"name": name, **check_spec(name, rows)}
             for name, rows in aggregates.items()]
    seeds = random.Random(396).sample(sorted(users), seed_count)
    for uid in seeds:
        for name, rows in expected_reads(users, friends, uid).items():
            cases.append({"name": name, "id": uid, **check_spec(name, rows)})
    order = []
    for seed in (396, 397, 398):
        indices = list(range(len(cases)))
        random.Random(seed).shuffle(indices)
        order.append(indices)
    manifest = {"vertices": len(users), "edges": edges, "cases": cases,
                "order": order}
    if cozo_source:
        manifest["queries"] = source_queries(cozo_source)
    else:
        manifest["pagerank"] = pagerank(users, friends, 5)
    (output / "cases.json").write_text(json.dumps(manifest))
    print(f"Prepared {len(users)} vertices, {edges} edges, {len(cases)} cases.")


def fixture(args):
    """Prepare the same 10k graph for oracle tests and both release JVMs."""
    with tempfile.TemporaryDirectory() as tmp:
        path = os.environ.get("POKEC_SMALL_CYPHER")
        if path:
            source = Path(path)
        else:
            source = Path(tmp) / "pokec_small_import.cypher"
            with urlopen(SMALL_URL, timeout=120) as response:
                source.write_bytes(response.read())
        if hashlib.sha256(source.read_bytes()).hexdigest() != SMALL_SHA256:
            raise ValueError("Unexpected Pokec small snapshot checksum")
        prepare_data(source, args.output, 12)


def prepare(args):
    prepare_data(args.input, args.output, args.seeds, args.source)


def import_tsv(db, dataset):
    db.run_script(
        """{:create user {uid: Int => cmpl_pct: Int, gender: String?, age: Int?}}
           {:create friends {fr: Int, to: Int}}
           {:create friends.rev {to: Int, fr: Int}}""", {}, False)
    for name in ("users", "friends"):
        with (dataset / f"{name}.tsv").open() as file:
            rows = csv.reader(file, delimiter="\t")
            while batch := list(islice(rows, 8192)):
                if name == "users":
                    headers = ["uid", "cmpl_pct", "gender", "age"]
                    values = [[int(uid), int(percent), gender or None,
                               int(age) if age else None]
                              for uid, percent, gender, age in batch]
                    db.import_relations({"user": {"headers": headers, "rows": values}})
                else:
                    data = {"headers": ["fr", "to"],
                            "rows": [list(map(int, row)) for row in batch]}
                    db.import_relations({"friends": data, "friends.rev": data})


def matches(case, rows):
    if len(rows) != case["count"]:
        return False
    if "allowed" in case:
        return all(row[0] in case["allowed"] for row in rows)
    return digest(rows, case["name"]) == case["digest"]


def cozo(args):
    from cozo_embedded import CozoDbPy

    manifest = json.loads((args.dataset / "cases.json").read_text())
    if not args.store.exists():
        db = CozoDbPy("rocksdb", str(args.store), "")
        try:
            import_tsv(db, args.dataset)
        finally:
            db.close()
    db = CozoDbPy("rocksdb", str(args.store), "")
    failures = 0
    try:
        for pass_id, indices in enumerate(manifest["order"]):
            for index in indices:
                case = manifest["cases"][index]
                query = manifest["queries"][case["name"]] + "\n:timeout 30"
                params = {"id": case["id"]} if "id" in case else {}
                start = time.perf_counter_ns()
                try:
              
```

### Core Architecture Module: `benchmarks/rdf-bench/prepare.py`
```
"""Prepare the two upstream basic graph pattern workloads, without timing."""
import argparse
import hashlib
import json
import re
import subprocess
import tarfile
import tempfile
from collections import Counter, defaultdict
from pathlib import Path

WAT = "https://dsg.uwaterloo.ca/watdiv/"
WD_REV = "6767ee2612ad0cde510c3e2791f4ad7acf7794ab"
WD = f"https://raw.githubusercontent.com/MillenniumDB/WDBench/{WD_REV}/Queries/"
SOURCES = {
    "wat.tar": (WAT + "watdiv_v06.tar",
        "fb8d930b74b3fbc8f948101bfaf658a90d2f74002f1fefda465c45ffd33a71d2"),
    "wat.bz2": (WAT + "watdiv.10M.tar.bz2",
        "1d0a8a4725c98974eb7347ce3e6d9cab44f9f40389589809674254151b745af6"),
    "single_bgps.txt": (WD + "single_bgps.txt",
        "9cc37e9fab345adde151f04c3596c26cd716c049f1141cfb232f6cdfee53aa24"),
    "multiple_bgps.txt": (WD + "multiple_bgps.txt",
        "eda026a5b75018ce0c425d555bf357ddc3af361311ca7d84d9c8fb5ca583d348"),
}


def digest(path):
    h = hashlib.sha256()
    with path.open("rb") as src:
        for chunk in iter(lambda: src.read(1024 * 1024), b""):
            h.update(chunk)
    return h.hexdigest()


def source(cache, name):
    url, checksum = SOURCES[name]
    path = cache / name
    if not path.exists():
        cache.mkdir(parents=True, exist_ok=True)
        part = path.with_suffix(path.suffix + ".part")
        subprocess.run(["curl", "-fLsS", "--retry", "2", url, "-o", part],
                       check=True)
        if digest(part) != checksum:
            raise ValueError(f"Unexpected download from {url}")
        part.replace(path)
    if digest(path) != checksum:
        raise ValueError(f"Checksum mismatch for {path}")
    return path


def triples(body):
    tokens = body.split()
    if len(tokens) % 4 or set(tokens[3::4]) != {"."}:
        raise ValueError(body)
    return [tokens[i:i + 3] for i in range(0, len(tokens), 4)]


def watdiv(cache):
    with tarfile.open(source(cache, "wat.tar")) as archive:
        def read(name):
            return archive.extractfile("watdiv/" + name).read().decode()

        model = read("model/wsdbm-data-model.txt")
        ns = dict(re.findall(r"#namespace\s+(\w+)=(\S+)", model))

        def expand(term):
            if ":" not in term:
                return term
            prefix, local = term.split(":")
            return f"<{ns[prefix]}{local}>"

        for family, n in [("C", 3), ("S", 7), ("F", 5), ("L", 5)]:
            for i in range(1, n + 1):
                key = f"{family}{i}"
                query = read(f"testsuite/{key}.txt")
                head, body = query.split("WHERE")
                rows = triples(body.strip()[1:-1])
                case = dict(id=key, select=head.split("SELECT")[1].split(),
                            where=[list(map(expand, row)) for row in rows])
                if "#mapping" in head:
                    _, param, kind, _ = head.splitlines()[0].split()
                    case.update(param=f"%{param}%", prefix=expand(kind)[:-1])
                split = {"C1", "F1", "L1", "S1"}
                reserved = {"C2", "F3", "L5", "S4"}
                case["split"] = ("calibration" if key in split else
                                 "reserved" if key in reserved else "dev")
                yield case


def shape(rows):
    # Coarsen the structure deliberately. Neither renaming variables nor
    # permuting clauses nor changing a constant can change the split.
    use = defaultdict(list)
    for row in rows:
        for pos, term in enumerate(row):
            if term.startswith("?"):
                use[term].append(str(pos))
    roles = {v: "".join(sorted(pos)) for v, pos in use.items()}
    return " ".join(sorted("/".join(roles.get(t, "-") for t in row)
                           for row in rows))


def wdbench(cache):
    for family, count in [("single", 280), ("multiple", 681)]:
        path = source(cache, f"{family}_bgps.txt")
        lines = path.read_text().splitlines()
        if len(lines) != count:
            raise ValueError(f"Incomplete {family} inventory")
        for i, line in enumerate(lines, 1):
            number, body = line.split(",", 1)
            if int(number) != i:
                raise ValueError(f"Unexpected query ID {number}")
            rows = triples(body)
            group = shape(rows)
            bucket = int(hashlib.sha256(group.encode()).hexdigest(), 16) % 5
            split = {0: "reserved", 1: "calibration"}.get(bucket, "dev")
            cols = sorted({t for row in rows for t in row if t[0] == "?"})
            yield dict(id=f"{family}/{i}", select=cols, where=rows,
                       group=group, split=split)


def wat_data(cache, path, full):
    with tarfile.open(source(cache, "wat.bz2"), "r|bz2") as archive:
        with path.open("wb") as out:
            for member in archive:
                if member.isfile() and member.name.endswith(".nt"):
                    for line in archive.extractfile(member):
                        # Keep all facts for the first 1000 IDs of each type.
                        subject = line.split(b"\t", 1)[0]
                        if full or re.search(rb"[^0-9]\d{1,3}>$", subject):
                            out.write(line)
    if not path.stat().st_size:
        raise ValueError("Missing WatDiv N-Triples")


def normalize(src, graph):
    """Deduplicate parsed statements globally, including across load batches."""
    if src.resolve() == graph.resolve():
        raise ValueError("Use a separate output directory for the prepared graph")
    with tempfile.TemporaryDirectory(dir=graph.parent.resolve()) as tmp:
        subprocess.run(["clojure", "-M:prepare", "normalize",
                        str(src.resolve()), tmp],
                       cwd=Path(__file__).resolve().parent, check=True)
        (Path(tmp) / "graph.nt").replace(graph)


def matching_values(cases, graph):
    with tempfile.TemporaryDirectory(dir=graph.parent.resolve()) as tmp:
        root = Path(tmp)
        (root / "cases.json").write_text(json.dumps(cases))
        subprocess.run(["clojure", "-M:prepare", "matches",
                        str(graph.resolve()), tmp],
                       cwd=Path(__file__).resolve().parent, check=True)
        return json.loads((root / "matches.json").read_text())


def bind(cases, path, matches=None):
    # Count postings for the parameterized position in each template.
    counts = defaultdict(Counter)
    by_pred = defaultdict(list)
    for case in cases:
        if "param" in case:
            for row in case["where"]:
                if case["param"] in row:
                    by_pred[row[1]].append((row.index(case["param"]),
                                            case["prefix"], case["id"]))
    with path.open() as src:
        for line in src:
            row = line.split(None, 3)
            if len(row) < 3:
                continue
            for pos, prefix, name in by_pred.get(row[1], ()):
                if row[pos].startswith(prefix):
                    counts[name][row[pos]] += 1
    for case in cases:
        if "param" not in case:
            yield case
            continue
        name = case["id"]
        freq = counts[name]
        if len(freq) < 2:
            raise ValueError(f"Need two bindings for {name}")
        ordered = sorted(freq, key=lambda x: (freq[x], x))
        low, high = ordered[0], ordered[-1]
        for label, value in [("a", low), ("b", high), ("a2", low)]:
            yield dict(case, id=f"{name}/{label}", value=value,
                       degree=freq[value])
        if matches is None:
            continue
        valid = set(matches[name])
        viable = [v for v in ordered if v in valid]
        if not viable:
            print(name, "no nonempty bindings")
            continue
        if freq[viable[0]] == freq[viable[-1]]:
            print(name, "one nonempty degree", freq[viable[0]])
        if [low, high] == [viable[0], viable[-1]]:
            continue
        if len(viable) == 1:
            if viable[0] not in (low, high):
                yield dict(case, id=f"{name}/match", value=viable[0],
                           degree=freq[viable[0]], nonempty=True)
            continue
        for label, value in [("a", viable[0]), ("b", viable[-1]),
                             ("a2", viable[0])]:
            yield dict(case, id=f"{name}/match/{label}", value=value,
                       degree=freq[value], nonempty=True)


def witnesses(cases, path):
    # A deterministic execution fixture, never a substitute for Wikidata.
    lines = set()
    for i, case in enumerate(cases):
        for k in range(1 + i % 4):
            def term(t):
                return f"<urn:wd:{i}:{k}:{t[1:]}>" if t[0] == "?" else t

            for row in case["where"]:
                lines.add(" ".join(map(term, row)) + " .\n")
    path.write_text("".join(sorted(lines)))


def prepare(args):
    wd = args.suite == "wdbench"
    all_cases = list((wdbench if wd else watdiv)(args.cache))
    cases = [c for c in all_cases if c["split"] == args.split]
    out = args.out
    out.mkdir(parents=True, exist_ok=True)
    graph = out / "graph.nt"
    if not args.profile:
        args.profile = "release" if wd else "study"
    if wd and args.profile == "study":
        raise ValueError("Use release or full for WDBench")
    if args.profile == "release" and args.split != "dev":
        raise ValueError("Release comparisons use development queries only")
    if wd and args.profile == "release":
        # Include a representative of each development shape.
        cases = list({c["group"]: c for c in cases}.values())
    if args.data:
        normalize(args.data, graph)
    else:
        if wd:
            if args.profile != "release":
                raise ValueError("Supply the WDBench snapshot via --data")
            witnesses(cases, graph)
        else:
            wat_data(args.cache, graph, args.profile == "full")
    if not wd:
        viable = (None if args.profile == "release" else
             
```

### Core Architecture Module: `benchmarks/rdf-bench/report.py`
```
"""Summarize a complete comparison, retaining the sign of every gap."""
import argparse
import csv
import json
import math
import sys
from pathlib import Path
from statistics import median

from prepare import digest


def compare(directory, report, fresh=False, sequence=False):
    path = directory / "manifest.json"
    cases = json.loads(path.read_text())["cases"]
    ids = [case["id"] for case in cases]
    rows = report["results"]
    if (not ids or len(ids) != len(set(ids))
            or report["manifest"] != digest(path)
            or ids != [r["id"] for r in rows]):
        raise ValueError("Wrong manifest or incomplete comparison")
    if any("failure" in r for r in rows):
        raise ValueError("Report includes failed queries")
    first = rows[0].get("samples-ms")
    if not first or len(first) != report["rounds"]:
        raise ValueError("Expected all timed rounds")
    remote = "virtuoso" in first[0]
    if remote and (fresh or sequence):
        raise ValueError("Plan cache modes require an embedded comparison")
    peer = "virtuoso" if remote else "jena"
    engine = "remote" if remote else "fresh" if fresh else "datalevin"
    if sequence:
        engine = "sequence"

    def latency(samples, key):
        values = [s[key] for s in samples]
        if len(values) != len(first) or not all(
                math.isfinite(v) and v > 0 for v in values):
            raise ValueError("Invalid or missing timings")
        return median(values)

    results = []
    for case, row in zip(cases, rows):
        if sequence and "param" not in case:
            continue
        if any(engine not in s for s in row["samples-ms"]):
            raise ValueError(f"Missing {engine} timings for {row['id']}")
        dl = latency(row["samples-ms"], engine)
        other = latency(row["samples-ms"], peer)
        results.append((row["id"], row["rows"], dl, other, dl / other,
                        dl - other))
    if not results:
        raise ValueError("No measurements for the selected mode")
    return engine, peer, results


if __name__ == "__main__":
    parser = argparse.ArgumentParser(description=__doc__)
    parser.add_argument("directory", type=Path)
    parser.add_argument("report", type=Path)
    mode = parser.add_mutually_exclusive_group()
    mode.add_argument("--fresh", action="store_true")
    mode.add_argument("--sequence", action="store_true")
    parser.add_argument("--ratio", action="store_true")
    args = parser.parse_args()
    data = json.loads(args.report.read_text())
    engine, peer, rows = compare(args.directory, data, args.fresh, args.sequence)
    wins = sum(row[-1] < 0 for row in rows)
    ties = sum(row[-1] == 0 for row in rows)
    print(data["suite"], data["split"], "synthetic" if data["synthetic"]
          else data["profile"], len(rows), "cases,", wins, "wins,", ties,
          "ties,", len(rows) - wins - ties, "losses", file=sys.stderr)
    for label, col in [(engine, 2), (peer, 3)]:
        total = sum(row[col] for row in rows)
        print(f"{label} sum of medians {total:.3f} ms", file=sys.stderr)
    ratio = median(row[4] for row in rows)
    print(f"median per-case latency ratio {ratio:.3f}x", file=sys.stderr)
    writer = csv.writer(sys.stdout)
    writer.writerow(["id", "rows", f"{engine}_ms", f"{peer}_ms",
                     "latency_ratio", "extra_ms"])
    writer.writerows(sorted(rows, key=lambda r: r[4 if args.ratio else 5],
                            reverse=True))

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

### Core Architecture Module: `benchmarks/temporel-bench/souffle/harness.cpp`
```
#define __EMBEDDED_SOUFFLE__ 1
#include "task.cpp"
#include <chrono>
#include <iomanip>
#include <iostream>
#include <memory>
#include <vector>

using namespace souffle;
using Clock = std::chrono::steady_clock;

static_assert(sizeof(RamFloat) == 8, "Use a 64-bit build of Souffle");

template <typename T>
void run(SouffleProgram& program, Relation& result) {
    const auto start = Clock::now();
    program.runAll("", "", false, true);
    std::vector<std::pair<RamSigned, T>> rows;
    rows.reserve(result.size());
    for (auto& tuple : result) {
        RamSigned i;
        T value;
        tuple >> i >> value;
        rows.emplace_back(i, value);
    }
    const std::chrono::duration<double, std::milli> ms = Clock::now() - start;
    std::cout << std::setprecision(17) << ms.count() << '\n';
    for (const auto& [i, value] : rows) {
        std::cout << i << '\t' << value << '\n';
    }
}

int main(int argc, char** argv) {
    if (argc != 2) return 2;
    std::unique_ptr<SouffleProgram> program(
        ProgramFactory::newInstance("task"));
    if (!program) return 2;
    program->setNumThreads(1);
    program->loadAll(argv[1]);
    auto* result = program->getRelation("result");
    if (!result) return 2;
    if (*result->getAttrType(1) == 'i') {
        run<RamSigned>(*program, *result);
    } else {
        run<RamFloat>(*program, *result);
    }
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #409** (2026-12-27): **`:db.type/bigint` attributes: integer literals and `BigInt` in queries throw ClassCastException**
  *Symptoms*: **Versions.** 1.2.12 and 1.2.13 (older versions not tested). Linux x86-64, OpenJDK 21. The data in the script is synthetic.  Transacting a plain integer into a `:db.type/bigint` attribute works, but querying the attribute with a plain integer throws. So does Clojure's own big integer literal, `2N`. Only a `java.math.BigInteger` works, and that cannot be written in an EDN query.  **Reproduction** (runs as written)  ```clojure (require '[datalevin.core :as d]) (def conn (d/create-conn (str (System/getProperty "java.io.tmpdir") "/bigint-" (System/nanoTime))                          {:n {:db/valueType :db.type/bigint}})) (d/transact! conn [{:n 1} {:n 5}]) (def db (d/db conn)) (println "version" @(resolve 'datalevin.constants/version)) (doseq [w '[[[?e :n ?v]] [[?e :n 5]] [[?e :n ?v] [(> ?v 2)]] [[?e :n ?v] [(> ?v 2N)]]             [[?e :n ?v] [(in ?v [5 6])]] [[?e :n ?v] [(+ ?v 0) ?w] [(> ?w 2)]]]]   (println (pr-str w) "=>" (try (d/q (into '[:find ?e :where] w) db)                                 (catch Exception e (str "THREW " (.getSimpleName (class e)) ": " (subs (ex-message e) 0 70)))))) (println "BigInteger input =>" (d/q '[:find ?e :in $ ?min :where [?e :n ?v] [(> ?v ?min)]] db (biginteger 2))) (d/close conn) (shutdown-agents) ```  **Expected:** integer constants compared with a `bigint` attribute are coerced to `BigInteger`, as they are on write.  **Actual** (same on both versions; messages cut by the script)  ``` version 1.2.13 [[?e :n ?v]] => #{[1] [2]} [[?e :n 5]] => T

- **Issue #408** (2026-12-27): **Rule call with a constant throws "Cannot parse binding" when the rule body binds that argument with a function**
  *Symptoms*: **Versions.** 1.2.12 and 1.2.13 (older versions not tested). Linux x86-64, OpenJDK 21. The data in the script is synthetic.  If a rule binds a head variable with a function clause such as `[(ground "A") ?k]`, calling the rule with a constant or a scalar input in that position throws. The same call with a variable works. A rule with a single branch throws as well.  **Reproduction** (runs as written)  ```clojure (require '[datalevin.core :as d]) (def conn (d/create-conn (str (System/getProperty "java.io.tmpdir") "/rule-const-" (System/nanoTime)) {})) (d/transact! conn [{:db/id 1 :a 1} {:db/id 2 :b 1}]) (def db (d/db conn)) (def rules '[[(kind ?e ?k) [?e :a _] [(ground "A") ?k]]              [(kind ?e ?k) [?e :b _] [(ground "B") ?k]]]) (defn run [label q & in]   (println label "=>" (try (apply d/q q db rules in) (catch Exception e (str "THREW " (ex-message e)))))) (println "version" @(resolve 'datalevin.constants/version)) (run "variable       " '[:find ?e ?k :in $ % :where (kind ?e ?k)]) (run "constant       " '[:find ?e :in $ % :where (kind ?e "A")]) (run "scalar input   " '[:find ?e :in $ % ?k :where (kind ?e ?k)] "A") (run "variable plus =" '[:find ?e :in $ % :where (kind ?e ?k) [(= ?k "A")]]) (d/close conn) (shutdown-agents) ```  **Expected:** `#{[1]}` for the last three queries.  **Actual** (same on both versions)  ``` version 1.2.13 variable        => #{[1 A] [2 B]} constant        => THREW Cannot parse binding, expected (bind-scalar | bind-tuple | bind-coll | bind-rel) s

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

### Incident Patch 1: `3d84b443` (2026-12-27)
**Commit Message**: fix a close race crash

**File**: `src/datalevin/binding/cpp.clj` (modified, +13/-7)
```diff
@@ -493,7 +493,10 @@
                 (if (and (seq? method)
                          (guarded (first method)))
                   (let [[method args & body] method]
-                    `(~method ~args (native-call ~'info ~@body)))
+                    ;; Preserve the public closed-handle error after teardown.
+                    `(~method ~args
+                       (i/check-ready ~(first args))
+                       (native-call ~'info ~@body)))
                   method)) methods))))
 
 (defn- assert-write-view-valid!
@@ -557,7 +560,7 @@
   (dissoc @info :compression :dbis :custom-dbis :types :custom-types-revision
           :custom-value-id
           :custom-type-cache :custom-payload-dbi-open? :runtime-opts
-          :write-groups :catalog-lock :native-lifetime :close-independent!
+          :write-groups :catalog-lock :native-lifetime
           :independent-control :local-handle-key
           :compat-open-lease :wal-writer-lock :manual-writer-lock
           :unpublished-reader-lsn :await-native-publication!))
@@ -974,8 +977,11 @@
         (assert-native-write-owner! old)
         (vreset! write-txn nil)
         (.close ^AutoCloseable old))
+      ;; The teardown owner may persist vector indexes after draining users.
+      ;; It already has exclusive use until the native environment closes.
       (let [lease (when-let [guard (:native-lifetime @info)]
-                    (lifetime/enter! guard))]
+                    (when-not (lifetime/teardown-owner? guard)
+                      (lifetime/enter! guard)))]
         (try
           (.clear kp-w)
           (.clear vp-w)
@@ -1021,10 +1027,10 @@
     (let [guard (:native-lifetime @info)]
       (if (and guard
                (not (lifetime/teardown-owner? guard)))
-        (if-let [close! (:close-independent! @info)]
-          (close!)
-          (lifetime/close! guard (or (:wal-close-timeout-ms @info) 30000)
-                           #(.close-kv this)))
+        ;; The KV wrapper drains its collector before closing the raw
+        ;; environment. Calling the collector here would re-enter this close.
+        (lifetime/close! guard (or (:wal-close-timeout-ms @info) 30000)
+                         #(.close-kv this))
         (let [dir         (env-dir this)
               dir-key     (:local-handle-key @info)
               close-error (volatile! nil)]
```

**File**: `src/datalevin/binding/cpp/open.clj` (modified, +5/-1)
```diff
@@ -24,6 +24,7 @@
    [datalevin.migrate :as m]
    [datalevin.tx-group.phase :as phase]
    [datalevin.tx-group.batch.charge :as charge]
+   [datalevin.tx-state.lifetime :as lifetime]
    [datalevin.tx-state.protocol :as protocol]
    [datalevin.txlog.writer-lock :as writer]
    [datalevin.util :as u :refer [raise]]
@@ -483,7 +484,10 @@
                                                 :temp? temp?})
                              key-compress (assoc :key-compress key-compress)
                              val-compress (assoc :val-compress val-compress))
-            runtime        {:compat-open-lease compat-open-lease
+            ;; Every view and the shutdown hook must drain the same native
+            ;; borrowers, including on environments opened without a WAL.
+            runtime        {:native-lifetime (lifetime/create)
+                            :compat-open-lease compat-open-lease
                             :local-handle-key local-handle-key}
             info-ref       (volatile! (merge info runtime))
             scheduled-sync (volatile! nil)
```

**File**: `src/datalevin/tx_group/batch/embedded.clj` (modified, +1/-1)
```diff
@@ -445,7 +445,7 @@
         close!    #(close-collector! raw state scratch closing runtime c)
         control   (embedded-control raw state c runtime metadata hooks
                                     check! close!)]
-    (vswap! info assoc :independent-control control :close-independent! close!)
+    (vswap! info assoc :independent-control control)
     (lifecycle/register-shutdown-close! raw #(i/close-kv db))))
 
 (defn attach!
```

**File**: `test-src/datalevin/tx_group/batch/private.clj` (modified, +1/-3)
```diff
@@ -214,9 +214,7 @@
                     db       (l/open-kv dir (recovery/native-options opts))
                     raw      (kv/raw-lmdb db)
                     native-lifetime
-                    (lifetime/create)
-                    _        (vswap! (i/kv-info raw) assoc :native-lifetime
-                                     native-lifetime)]
+                    (:native-lifetime @(i/kv-info raw))]
                 (try
                   (doseq [[name dbi-opts] (recovery/dbis opts)]
                     (i/open-dbi raw name dbi-opts))
```

**File**: `test/datalevin/binding/cpp/lifecycle_test.clj` (added, +46/-0)
```diff
@@ -0,0 +1,46 @@
+(ns datalevin.binding.cpp.lifecycle-test
+  (:require
+   [clojure.test :refer [deftest is testing use-fixtures]]
+   [datalevin.binding.cpp.lifecycle :as lifecycle]
+   [datalevin.core :as d]
+   [datalevin.interface :as i]
+   [datalevin.kv :as kv]
+   [datalevin.storage.access :as access]
+   [datalevin.test.core :refer [await-condition! await-result! db-fixture]]
+   [datalevin.tx-state.lifetime :as lifetime]
+   [datalevin.util :as u]))
+
+(use-fixtures :each db-fixture)
+
+(defn- check-shutdown! [raw guard]
+  (let [reader (i/get-rtx raw)
+        closer (future
+                 (lifecycle/run-shutdown-close! (i/env-dir raw) raw))]
+    (try
+      (await-condition! "Shutdown did not fence the environment"
+                        #(not= :open (:phase (lifetime/state guard))))
+      (is (= :fenced (:phase (lifetime/state guard))))
+      (is (pos? (:native-users (lifetime/state guard))))
+      (is (not (i/closed-kv? raw)))
+      (is (not (realized? closer)))
+      (finally
+        (i/return-rtx raw reader)))
+    (await-result! 5000 "Shutdown did not finish after reader release" closer)
+    (is (i/closed-kv? raw))
+    (is (= {:phase :closed :native-users 0} (lifetime/state guard)))))
+
+(deftest shutdown-waits-for-embedded-readers
+  (doseq [wal? [false true]]
+    (testing (str "wal? " wal?)
+      (let [dir  (u/tmp-dir (str "shutdown-reader-" (random-uuid)))
+            conn (d/create-conn dir {} {:wal? wal? :cache-limit 0})]
+        (try
+          (d/transact! conn [{:db/id 1 :x 1}])
+          (let [raw   (kv/raw-lmdb (access/store-lmdb (:store @conn)))
+                guard (:native-lifetime @(i/kv-info raw))]
+            (is (some? guard))
+            (is (not (contains? (i/env-opts raw) :native-lifetime)))
+            (when guard (check-shutdown! raw guard)))
+          (finally
+            (d/close conn)
+            (u/delete-files dir)))))))
```

---

### Incident Patch 2: `4e66884b` (2026-12-25)
**Commit Message**: add test reference evaluator for catching query regressions

**File**: `CHANGELOG.md` (modified, +6/-6)
```diff
@@ -4,29 +4,29 @@
 
 ### Added
 - [Storage] `d/with-read-transaction` to ensure all reads are against a
-  consistent snapshot.
+  consistent snapshot, used across read calls.
 
 ### Fixed
 - [CLI] broken dtlv binary.
 - [Datalog] `or-join` missing constraints
 [#400](https://github.com/datalevin/datalevin/issues/400).
 - [Datalog] a number of query correctness issues
 [#402](https://github.com/datalevin/datalevin/issues/402).
-- [Datalog] Preserve the scope of variables in `not` when reordering clauses,
+- [Datalog] preserve the scope of variables in `not` when reordering clauses,
   including inside `or` and `or-join`
   [#403](https://github.com/datalevin/datalevin/issues/403).
-- [Datalog] Exclude rows equal to a strict lower bound when splitting a
+- [Datalog] exclude rows equal to a strict lower bound when splitting a
   parallel index scan [#404](https://github.com/datalevin/datalevin/issues/404).
-- [Datalog] Join relations through a ready function binding before evaluating
+- [Datalog] join relations through a ready function binding before evaluating
   a predicate over their Cartesian product
   [#406](https://github.com/datalevin/datalevin/issues/406).
 
 ### Changed
+- [Datalog] developed Demand-Evidence Optimization (DEO), a decision-theoretical
+  optimizer framework that considers the cost of evidence acquisition.
 - [Datalog] removed background sampler, collecting during txn instead.
 
 ### Improved
-- [Datalog] developed Demand-Evidence Optimization (DEO), a decision-theoretical
-  optimizer framework that considers the cost of evidence acquisition.
 - [Datalog] avoid slow down when transacting values containing
 `clojure.core/Inst` [#398](https://github.com/datalevin/datalevin/issues/398).
 - [Datalog] Port applicable fixes from Datascript up to 1.8.1.
```

**File**: `src/datalevin/core.clj` (modified, +6/-0)
```diff
@@ -734,6 +734,12 @@ Only usable for debug output.
       * `:intermediate-counts?` controls collection of intermediate result sizes
         when the query is run. Default is `true`. Set it to `false` when timing
         execution without per-tuple counting overhead.
+      * `:cardinality-estimates` replans a native query in a private cache.
+        Supply a nonnegative integer for all scan and unexecuted star row
+        estimates, or an attribute map such as `{:age 1 :name 20000}` for
+        individual scan estimates. Omitted attributes use native estimates.
+        The estimates affect costs only. Combine with `:run? true` to check
+        the answer and `:evidence? true` to see the estimates used.
       * `:evidence?` replans a native query with a private plan cache and
         returns optimizer observations under `:evidence` and initial scan
         and materialization decisions under `:producer-search`. Each
```

**File**: `src/datalevin/query.clj` (modified, +17/-4)
```diff
@@ -120,12 +120,10 @@
                       #(population/describe (merge (req/result root) %)))
         (not run?) (dissoc :actual-result-size :execution-time)))))
 
-(defn- explain*
+(defn- explain-native
   [opts & args]
   (if (:evidence? opts)
-    ;; Trace fresh observations without evicting a cached application plan.
-    (binding [pc/*plan-cache*     (LRUCache. 16)
-              allowance/*account* (allowance/account true)
+    (binding [allowance/*account* (allowance/account true)
               producers/*trace*   (producers/new-trace)
               producers/*trial*   nil
               evidence/*trace*    (atom {:observations [] :omitted 0 :work {}})]
@@ -134,6 +132,21 @@
              :producer-search @producers/*trace*))
     (apply explain-plan opts args)))
 
+(defn- explain*
+  [opts query & inputs]
+  (let [estimates (:cardinality-estimates opts)]
+    (if (or (:evidence? opts) (some? estimates))
+      ;; Never read or publish an application plan during an experiment.
+      (binding [pc/*plan-cache* (LRUCache. 16)]
+        (if (some? estimates)
+          (let [predict (evidence/cardinality-estimator estimates)
+                view    #(if (db/-searchable? %)
+                           (evidence/with-estimator % :explain predict)
+                           %)]
+            (apply explain-native opts query (mapv view inputs)))
+          (apply explain-native opts query inputs)))
+      (apply explain-plan opts query inputs))))
+
 (defn- only-remote-db
   "Return [remote-db [updated-inputs]] if the inputs contain only one db
   and its backing store is a remote one, where the remote-db in the inputs is
```

**File**: `src/datalevin/query/execute/point_lookup.clj` (modified, +52/-17)
```diff
@@ -13,6 +13,7 @@
   (:require
    [datalevin.built-ins :as built-ins]
    [datalevin.db :as db]
+   [datalevin.db.tx.common :as tx]
    [datalevin.inline :refer [assoc]]
    [datalevin.query.execute.bound-projection :as bound]
    [datalevin.query.execute.result
@@ -24,10 +25,12 @@
    [datalevin.read-encode :as enc]
    [datalevin.spill :as sp]
    [datalevin.storage :as storage]
+   [datalevin.storage.scan :as scan]
    [datalevin.timeout :as timeout])
   (:import
    [clojure.lang IPersistentCollection]
    [datalevin.db DB]
+   [datalevin.storage Store]
    [java.util List]
    [java.util.concurrent.atomic AtomicReference]
    [org.eclipse.collections.impl.list.mutable FastList]))
@@ -141,14 +144,35 @@
     (explain-projection! shape memo false 0)))
 
 (deftype ^:no-doc ProjectionLayout
-  [schema attrs-v ^ints result-indexes scan encode memo])
+  [schema attrs-v ^ints result-indexes scan read-tuple encode memo])
+
+(defn- identity-eid [database shape value]
+  ;; Layout binding proved uniqueness. The query already owns the reader.
+  (when (some? value)
+    (tx/lookup-ref-eid database (:identity shape) value)))
+
+(defn- tuple-reader [schema shape fields ^ints indexes]
+  (when (and (:identity shape)
+             (= :tuple (:find-type shape))
+             (nil? (:comparison shape)))
+    (when-let [read-row (scan/prepare-scalar-row schema (mapv :attr fields))]
+      ;; The batch layout reserves slot zero for the entity id.
+      (let [order (when-not (= fields (:projections shape))
+                    (int-array (map #(dec (long %)) indexes)))]
+        (fn [^DB database value]
+          (when-some [eid (identity-eid database shape value)]
+            (let [lmdb (.-lmdb ^Store (.-store database))]
+              (when-let [row (read-row lmdb eid)]
+                (if order
+                  (point-projection-row row order)
+                  (tuple->persistent-vector row))))))))))
 
 (defn- bind-projection [schema original memo encoded?]
   (case (:lookup original)
     :bound
     (let [[scan indexes] (bound/prepare schema original (direct/layout memo))]
-      (ProjectionLayout. schema [] indexes scan nil memo))
-    :value (ProjectionLayout. schema [] (int-array [0]) nil nil memo)
+      (ProjectionLayout. schema [] indexes scan nil nil memo))
+    :value (ProjectionLayout. schema [] (int-array [0]) nil nil nil memo)
     (let [shape            (merge original (direct/layout memo))
           scan-projections (vec
                              (sort-by #(get-in schema [(:attr %) :db/aid])
@@ -166,10 +190,15 @@
           pred             (when-let [f compare-fn]
                              (let [bound (:bound shape)] #(f % bound)))
           opts             (cond-> {:skip? false} pred (assoc :pred pred))
-          attrs-v          (mapv #(vector (:attr %) opts) scan-projections)]
+          attrs-v          (mapv #(vector (:attr %) opts) scan-projections)
+          read-tuple       (when-not encoded?
+                             (tuple-reader schema shape scan-projections
+                                           result-indexes))]
       (ProjectionLayout.
         schema attrs-v result-indexes
-        (storage/prepare-eav-scan-v-list schema attrs-v)
+        (when-not read-tuple
+          (storage/prepare-eav-scan-v-list schema attrs-v))
+        read-tuple
         (when encoded?
           (storage/prepare-tuple-writer schema
                                         (mapv :attr (:projections shape))))
@@ -189,14 +218,13 @@
                       (if (vector? lookup-value)
                         (db/entid database lookup-value)
                         lookup-value)
-                      (db/entid database [(:identity shape) lookup-value]))]
+                      (identity-eid database shape lookup-value))]
       (let [input (doto (FastList.) (.add (object-array [eid])))]
         (db/-eav-scan-v-list
           database input 0 (.-attrs-v layout) (.-scan layout))))))
 
-(defn- finish-projection [parsed-q shape tuples ^ProjectionLayout layout]
-  (let [rows   (point-projection-result shape tuples (.-result-indexes layout))
-        result (if-let [m (:qreturn-map parsed-q)]
+(defn- finish-projection [parsed-q shape rows ^ProjectionLayout layout]
+  (let [result (if-let [m (:qreturn-map parsed-q)]
                  (tuples->return-map m rows)
                  rows)]
     (timeout/assert-time-left)
@@ -212,13 +240,19 @@
   [parsed-q shape database lookup-value ^ProjectionLayout layout]
   (timeout/assert-time-left)
   (begin-point-lookup-projection-explain!)
-  (let [rows (project-tuples database shape lookup-value layout)]
-    (if (and (nil? rows)
-             (or (= :bound (:lookup shape))
-                 (and (= :entity (:lookup shape))
-                      (vector? lookup-value))))
-      unsupported
-      (finish-projection parsed-q shape (or rows (FastList.)) layout))))
+  (if-let [read-tuple (.-read-tuple layout)]
+    (finish-projection parsed-q shape (read
```

**File**: `src/datalevin/query/optimizer/count_anchor.clj` (modified, +11/-9)
```diff
@@ -256,21 +256,23 @@
   "Keep overlapping scans and dependent probes until the work limit and
   critical path are both known. A bridge applies its limits to the pair."
   [anchor-cost size methods original]
-  (let [needs-key? (and original
+  (let [branches   (:branches original)
+        needs-key? (and original
                         (> (* 2.0 (double size)) (double (:size original))))
         row-limit  (if original (* 8.0 (double size)) Double/MAX_VALUE)
         initial    {:work anchor-cost :elapsed anchor-cost :branches []
                     :needs-key? needs-key?}]
-    ;; A dense suffix already scans every target. Allow the anchor to
-    ;; overlap those scans within the existing 20% switching margin.
-    ;; Indexed branches can avoid that work on sparse inputs.
+    ;; A mixed suffix pays for a dense scan and dependent indexed probes.
+    ;; Consider overlapping independent scans for up to twice the prefix
+    ;; size. Keep the tighter switching margin for all-dense suffixes.
     (when (or (not needs-key?)
-              (and (< 1 (count (:branches original)))
+              (and (< 1 (count branches))
                    (or (<= (double size) (double (:size original)))
-                       (and (<= (* 0.8 (double size))
-                                (double (:size original)))
-                            (every? #(= :dense (:access %))
-                                    (:branches original))))))
+                       (and (<= (* 0.8 (double size)) (double (:size original)))
+                            (every? #(= :dense (:access %)) branches))
+                       (and (<= (* 0.5 (double size)) (double (:size original)))
+                            (some #(= :dense (:access %)) branches)
+                            (some #(= :indexed (:access %)) branches)))))
       (reduce
         (fn [frontier choices]
           (reduce (partial memo/retain dominates?) []
```

**File**: `src/datalevin/query/optimizer/evidence.clj` (modified, +15/-0)
```diff
@@ -38,6 +38,21 @@
   [database id predict]
   (acq/install database ::estimator id predict))
 
+(defn cardinality-estimator
+  "Compile explain estimates once for all native sources in this invocation."
+  [estimates]
+  (if (map? estimates)
+    (do
+      (doseq [[attr n] estimates]
+        (when-not (keyword? attr)
+          (throw (ex-info "Expected an attribute keyword" {:attr attr})))
+        (cardinality n))
+      (fn [{:keys [quantity attr]}]
+        (when (= quantity :scan-entries) (get estimates attr))))
+    (let [n (cardinality estimates)]
+      (fn [{:keys [quantity]}]
+        (when (#{:scan-entries :star-rows} quantity) n)))))
+
 (defn with-provider
   "Supply a count or bound map for :scan-entries or :distinct-values,
   a nonnegative finite :fanout-ratio, AVE ranks for :star-sample or a
```

**File**: `src/datalevin/query/optimizer/hash_probe.clj` (modified, +8/-2)
```diff
@@ -22,8 +22,14 @@
 
 (defn input-limit
   "Bound how long a secondary lookup can hold back a piped target scan."
-  [target]
-  (when (:lookup target) 4096))
+  [{:keys [lookup bitmap? initial-rows]}]
+  (when lookup
+    ;; A bitmap can avoid decoding a large point union. Allow one buffered
+    ;; row per 64 scan entries, bounded by the existing probe key budget.
+    (if bitmap?
+      (max 4096 (min (long c/hash-join-max-probe-keys)
+                     (quot (long initial-rows) 64)))
+      4096)))
 
 (defn- above-sip-threshold?
   "Compare nonnegative row estimates without overflowing the cutoff."
```

**File**: `src/datalevin/query/optimizer/join_columns.clj` (modified, +25/-19)
```diff
@@ -97,22 +97,22 @@
     {:eav eav :reuse (+ (* 0.5 eav) 400.0 (* 12.0 (count attrs)))}))
 
 (defn- reuse?
-  [pool attrs rows]
-  (let [sample (get-in @pool [:demand attrs])
-        prices (lookup-prices attrs rows sample)]
+  [attrs rows sample]
+  (let [prices (lookup-prices attrs rows sample)]
     (= :reuse (:kind (cost/choose :column-lookup
                                   {:kind :eav :cost (:eav prices)}
                                   {:kind :reuse :cost (:reuse prices)})))))
 
-(defn- savings
+(defn- forecast
   "Forecast eight revisits. Credit longer observed runs up to a bounded
   scan volume, so a sparse, wide interval cannot accrue unlimited credit."
-  ^double [attrs {:keys [rows visits] :as sample}]
+  [attrs {:keys [rows visits] :as sample}]
   (let [visits   (long visits)
         volume   (* history-size (long workers/*scan-rows-per-worker*))
         forecast (max 8 (min visits (quot volume (span sample))))
         prices   (lookup-prices attrs (quot (long rows) visits) sample)]
-    (* forecast (- (double (:eav prices)) (double (:reuse prices))))))
+    {:eav   (* forecast (double (:eav prices)))
+     :reuse (* forecast (double (:reuse prices)))}))
 
 (defn- cost
   "Estimated dense scan and packing time in ns, calibrated on SF1 with
@@ -129,31 +129,37 @@
 (defn- candidate [[attrs sample]]
   (when (and (zero? (long (:age sample)))
              (repeated? sample))
-    ;; Compare incremental work. Both plans pay for reading the output.
-    (let [saved (savings attrs sample)
-          build (cost attrs sample)
+    (let [{:keys [eav reuse]} (forecast attrs sample)
+          build (+ (double reuse) (cost attrs sample))
           best  (cost/choose :column-build
-                             {:kind :eav :cost (max 0.0 saved)}
+                             {:kind :eav :cost eav}
                              {:kind :build :cost build})]
       (when (= :build (:kind best))
-        {:attrs attrs :bounds sample :gain (- saved build) :groups [attrs]}))))
+        {:attrs attrs :bounds sample :gain (- (double eav) build)
+         :groups [attrs]}))))
 
 (defn- share
-  "Combine overlapping requests only if their incremental savings cover
-  the extra columns. A selective group can ride a profitable wider scan."
-  [{:keys [attrs bounds] :as plan} demand]
+  "Price adding a second group against building the first alone. Compare
+  the gains of winning pairs since their baseline populations differ."
+  [{:keys [attrs bounds gain] :as plan} demand]
   (reduce-kv
     (fn [best fields sample]
       (if (and (not= attrs fields)
                (<= (long (:age sample)) 1)
                (repeated? sample)
-               (some (set attrs) fields))
+               (some (set attrs) fields)
+               (<= (span (combine bounds sample))
+                   (* 1.01 (min (span bounds) (span sample)))))
         (let [both (combine bounds sample)
               cols (vec (distinct (into attrs fields)))
-              net  (- (+ (savings attrs bounds) (savings fields sample))
-                      (cost cols both))]
-          (if (and (<= (span both)
-                       (* 1.01 (min (span bounds) (span sample))))
+              {:keys [eav reuse]} (forecast fields sample)
+              base (+ (cost attrs bounds) (double eav))
+              wide (+ (cost cols both) (double reuse))
+              pick (cost/choose :column-sharing
+                                {:kind :separate :cost base}
+                                {:kind :shared :cost wide})
+              net  (+ (double gain) (- base wide))]
+          (if (and (= :shared (:kind pick))
                    (> net (double (:gain best))))
             {:attrs cols :bounds both :gain net :groups [attrs fields]}
             best))
```

---

### Incident Patch 3: `42254d48` (2026-12-27)
**Commit Message**: more DEO planning price fixes

**File**: `CHANGELOG.md` (modified, +3/-0)
```diff
@@ -7,6 +7,9 @@
   consistent snapshot, used across read calls.
 - [Datalog] developed Demand-Evidence Optimization (DEO), a decision-theoretical
   optimizer framework that considers the cost of evidence acquisition.
+- [Test] invariant based query testing infrastructure.
+- [Test] reproducible failures and replay.
+- [Test] systematic fault injection and resource leak detection.
 
 ### Fixed
 - [CLI] broken dtlv binary.
```

**File**: `README.md` (modified, +16/-21)
```diff
@@ -70,11 +70,11 @@ databases: when data are deleted, they are gone. Datalevin also follows the
 widely accepted principles of ACID, instead of introducing [unusual
 semantics](https://jepsen.io/analyses/datomic-pro-1.0.7075).
 
-In addition to support Datomic® flavor of Datalog query language, Datalevin has
-a [novel cost-based query optimizer](doc/query.md) with a much better query
-performance, which is competitive with SQL RDBMS such as
-[PostgreSQL and SQLite](benchmarks/JOB-bench) and graph databases such as
-[Neo4j](benchmarks/LDBC-SNB-bench).
+Datalevin supports [Datomic®-style Datalog queries](doc/query.md) and
+chooses indexes and join order automatically. For performance comparisons,
+see the [Join Order Benchmark](benchmarks/JOB-bench) with PostgreSQL and
+SQLite and the [LDBC Social Network Benchmark](benchmarks/LDBC-SNB-bench)
+with Neo4j.
 
 Datalevin provides robust ACID transaction features on the basis of [our
 fork](https://github.com/huahaiy/dlmdb) of
@@ -385,22 +385,17 @@ issue](https://github.com/datalevin/datalevin/issues/383).
 The goal of Datalevin is to simplify data storage and access. We aim to support
 diverse workloads and use cases.
 
-* 1.2.x Rule-head aggregation, federation, and query performance. Keep
-  upgrades in place. Client/server TLS and opt-in views can ship independently
-  when compatible.
-* This 1.2.x cycle includes [benchmark phases 1–3](doc/benchmark-plan.md)
-  for graph queries, web analytics and time series. Each suite will compare
-  Datalevin with a competing engine on the same inputs.
-* 1.2.x candidate — Opt-in local sharding
-  for new databases. Existing databases keep their layout.
-* 1.2.x experiment — Route independent tenants
-  across existing HA databases with different leaders.
-* 1.3 is reserved for a justified storage transition. Candidates include
-  native encryption at rest and the DLMDB page layout.
-* 2.0.0 Compression and KV TTL
-* 2.1.0 Entity-level security
-* 2.2.0 Provenance annotations
-* 3.1.0 Distributed snapshots, rebalancing and cross-database operations
+* 1.2.x Rule-head aggregation, federation, and query performance.
+* 1.2.x Additional benchmarks for graph queries, web analytics and time series.
+* 1.2.x Vastly expanded testing infrastructure.
+* 1.2.x Materialized views.
+* 1.2.x Client/server TLS.
+* 1.2.x candidate — Opt-in local sharding.
+* 1.3.0 Native encryption at rest (TDE) and DLMDB page layout change.
+* 2.0.0 Compression and KV TTL.
+* 2.1.0 Entity-level security.
+* 2.2.0 Provenance annotations.
+* 3.0.0 Distributed data, query, snapshots, rebalancing and cross-database operations.
 
 Completed milestones:
 
```

**File**: `doc/query.md` (modified, +67/-123)
```diff
@@ -2,8 +2,8 @@
 
 Use `d/q` to ask a question about a database. A query is Clojure data.
 Its `:where` clauses describe which facts must match, `:find` selects the
-values to return, and `:in` names the inputs. Datalevin chooses the indexes
-and join order for you.
+values to return, and `:in` names the inputs. You can run the examples in
+order in a Clojure REPL.
 
 - [Run a query](#run-a-query)
 - [Pass inputs and choose a result shape](#inputs-and-result-shapes)
@@ -15,7 +15,7 @@ and join order for you.
 - [Combine queries](#nested-queries-and-derived-relations)
 - [Repeat a query](#repeating-a-query)
 - [Inspect a slow query](#reading-a-query-plan)
-- [Trace the optimizer's estimates](#tracing-estimates)
+- [Set a deadline](#setting-a-deadline)
 - [Call a registered function](#runtime-udfs-in-queries)
 
 ## Run a query
@@ -69,12 +69,12 @@ The quote keeps Clojure from evaluating the query. Pass the database value
 database, use your own connection and skip the setup above.
 
 When you query one database, all data patterns in a single `d/q` call read
-the same snapshot. If another client transfers money between two accounts
-while the query runs, you see both balances before the transfer or both
-after it. A single `d/pull` or `d/pull-many` also keeps one snapshot across
-lookup references, nested entities and all requested IDs. Separate calls can
-see different commits. Use a [read transaction](transact.md#read-transactions)
-to share a snapshot across calls in an embedded database.
+the same snapshot. If another client changes an order's customer and total
+in one transaction, the query sees either both old values or both new ones.
+A single `d/pull` or `d/pull-many` also keeps one snapshot across lookup
+references, nested entities and all requested IDs. Separate calls can see
+different commits. Use a [read transaction](transact.md#read-transactions)
+to share a snapshot across calls.
 
 ## Inputs and result shapes
 
@@ -263,9 +263,16 @@ sort by a pulled attribute, also include the attribute variable in `:find`
 and order by that variable.
 
 Both `:limit` and `:offset` accept constants or scalar inputs. If the data
-changes between requests, rows can move from one page to another. In an
-embedded database, use a [read transaction](transact.md#read-transactions)
-to read several pages from the same snapshot.
+changes between requests, rows can move from one page to another. To keep
+the pages consistent, read them in one
+[read transaction](transact.md#read-transactions). This works with embedded
+and [remote connections](transact.md#remote-read-transactions).
+
+```clojure
+(d/with-read-transaction [db conn]
+  (into (d/q order-page db 2 0) (d/q order-page db 2 2)))
+;; => [[103 50] [101 30] [102 30]]
+```
 
 The choice of distinct rows affects pagination. To list one total per
 order, keep the order ID in `:with` even though only the total is shown.
@@ -364,19 +371,15 @@ returns two and `(count-distinct ?x)` returns one.
 | `[##Inf ##-Inf]` | NaN | NaN | −∞ | +∞ |
 | `[-0.0 0.0]` | +0.0 | +0.0 | −0.0 | −0.0 |
 
-For a given input order, the same numeric rules apply to queries, rule
-heads and external sources. Compare exact results by value and type.
-For floating results, the signs of zero and infinity matter. All NaN
-payloads are equivalent. A query uses these results directly in joins
-and `:having` comparisons without a rounding tolerance.
+Joins and `:having` compare aggregate results without a rounding tolerance.
+Use exact numeric types when rounding would change a decision. For example,
+store prices in cents as longs if the totals fit in 64 bits. With extreme
+floating-point values, a grouped sum can produce infinity even when adding
+the values one at a time gives a finite answer.
 
-The JVM's parallel grouped aggregation can combine rounded subtotals.
-With extreme floating-point values, this can produce infinity even when
-a sequential sum stays finite. Use exact numeric types when rounding
-would change a decision. Queries over external sources report arithmetic
-errors as `:query-source/arithmetic`. See the
-[numeric test cases](../test/data/numeric-aggregates.edn) and
-[storage limits](limits.md) for more detail.
+The same numeric rules apply to rule heads and external sources. Queries
+over external sources report arithmetic errors as `:query-source/arithmetic`.
+See [storage limits](limits.md) for the values you can store.
 
 ## Nested queries and derived relations
 
@@ -439,123 +442,71 @@ its result before reduction.
 
 ## Reading a query plan
 
-Pass an options map to `d/explain`, followed by the same query and inputs
-you would pass to `d/q`. Start with `{}` to inspect the plan without
-requesting the answer. Planning itself can read indexes and sample rows.
+If a query is slow or returns more rows than you expected, use `d/explain`
+with the same query and inputs you passed to `d/q`. The first argument is
+an options map. Pass `{}` to see the plan without requesting the result
```

**File**: `src/datalevin/query/optimizer/memo/cost.clj` (modified, +4/-5)
```diff
@@ -36,11 +36,10 @@
 
 (def ^:dynamic *planning-per-pattern*
   "Planning work per pattern. Bind only for replay with a fresh plan cache."
-  ;; A search threshold in physical work units. Reuse prices the join
-  ;; again including its root. The JOB and RDF sweep found no
-  ;; single optimum across fresh and repeated calls. See the 2026-12-27
-  ;; pattern price experiment in doc/measurements/vldb2027/planning-cost.
-  400.0)
+  ;; Provisional threshold from the JOB and RDF cache reuse sweeps.
+  ;; Higher prices can skip useful join searches on skewed inputs.
+  ;; See reuse-2026-12-27/price-grid in doc/measurements/vldb2027/planning-cost.
+  5600.0)
 
 (defn planning-cost ^double [^long patterns]
   (* (double *planning-per-pattern*) patterns))
```

**File**: `src/datalevin/query/optimizer/plan_build.clj` (modified, +26/-20)
```diff
@@ -49,6 +49,7 @@
   (:import
    [java.util IdentityHashMap List]
    [java.util.concurrent ConcurrentHashMap]
+   [java.util.concurrent.atomic AtomicLong]
    [datalevin.db DB]
    [datalevin.storage Store]
    [datalevin.utl DPKey LRUCache]
@@ -1225,17 +1226,19 @@
            :decision   (:decision choice)
            :deferred   (:deferred choice)
            :attribute-group-planning (:attribute-group-planning choice)}
-    replan (assoc :replan (assoc replan :ticket (atom false)))))
+    replan (assoc :replan (assoc replan :ticket (atom false)
+                                        :hits (AtomicLong.)))))
 
 (defn- replan-action
-  "A changed reader needs fresh estimates before deciding whether to buy
-  the other root. On the same reader, pricing needs no new evidence."
-  [db {:keys [revision work acquisition patterns]}]
-  (cond
-    (or (nil? revision)
-        (not= revision (evidence/revision db))) :refresh
-    (search/explore? :replan-search (double work) (double acquisition)
-                     (long patterns)) :explore))
+  "Only stable readers refresh estimates or accumulate hits toward a search.
+  A writer can reuse the plan even though it has no revision to compare."
+  [db {:keys [revision work acquisition patterns hits]}]
+  (when-some [current (evidence/revision db)]
+    (cond
+      (not= revision current) :refresh
+      (search/explore? :replan-search
+                       (* (double work) (.incrementAndGet ^AtomicLong hits))
+                       (double acquisition) (long patterns)) :explore)))
 
 (defn- claim-replan [db {:keys [ticket] :as replan}]
   (when-not @ticket
@@ -1244,13 +1247,17 @@
         action))))
 
 (defn- publish-plan!
-  [^LRUCache cache k cached bindings state sources choice]
-  (when (and (not (allowance/constrained?))
-             (placement/cacheable-decision? (:decision choice)))
-    ;; A concurrent miss must not overwrite a promoted entry.
-    (pc/put! cache k (plan-entry bindings state choice)
-             #(and (identical? cached (.get cache k))
-                   (current-plan-sources? state sources)))))
+  [^LRUCache cache k cached refresh bindings state sources choice]
+  (let [entry (if (and (not (allowance/constrained?))
+                       (placement/cacheable-decision? (:decision choice)))
+                (plan-entry bindings state choice)
+                ;; Retire the paid quote even if we cannot keep the new plan.
+                (when refresh (dissoc cached :replan)))]
+    (when entry
+      ;; A concurrent miss must not overwrite a promoted entry.
+      (pc/put! cache k entry
+               #(and (identical? cached (.get cache k))
+                     (current-plan-sources? state sources))))))
 
 (defn build-plan
   "Generate a query plan that looks like this:
@@ -1322,8 +1329,7 @@
                   ;; Other readers can run the stripped plan while one
                   ;; caller refreshes the estimates or explores both orders.
                   replan         (when hit? (:replan cached))
-                  refresh        (when replan (claim-replan db replan))
-                  c              (assoc c ::pc/reused? (boolean hit?))]
+                  refresh        (when replan (claim-replan db replan))]
               (allowance/record! :plan-cache
                                  (cond refresh :replan
                                        hit? :hit
@@ -1376,15 +1382,15 @@
                         (if (some #(some nil? %) plans)
                           (reduced (resolve-original-clauses context))
                           (do (when cacheable?
-                                (publish-plan! cache k cached bindings
+                                (publish-plan! cache k cached refresh bindings
                                                source-state sources choice))
                               (assoc-source-plan
                                 c src plans deferred
                                 attribute-group-planning
                                 (some-> decision
                                         (assoc :cache-hit? false))))))))
                   (finally
-                    ;; Retry if planning failed or publication was declined.
+                    ;; Only an unfinished attempt can reuse the old ticket.
                     (when (and refresh
                                (identical? cached (.get ^LRUCache cache k)))
                       (reset! (:ticket replan) false)))))))
```

**File**: `src/datalevin/query/optimizer/selective.clj` (modified, +4/-8)
```diff
@@ -17,7 +17,6 @@
    [datalevin.query.optimizer.acquisition :as acq]
    [datalevin.query.optimizer.evidence :as evidence]
    [datalevin.parser :as dp]
-   [datalevin.query.plan-cache :as pc]
    [datalevin.query.shape :as shape]
    [datalevin.query-util :as qu]
    [datalevin.query.optimizer.domains :as domains]
@@ -655,8 +654,7 @@
 (defn- trial-pricing
   "Only a single complete native component prices the entire continuation.
   A cached plan has no executed root and must pay for it again."
-  [{:keys [plan sources rels late-clauses access-plans graph]
-    reused? ::pc/reused?} rules]
+  [{:keys [plan sources rels late-clauses access-plans graph]} rules]
   (when (and (empty? rules)
              (empty? rels)
              (empty? late-clauses)
@@ -678,11 +676,9 @@
               work (if paid (plan-entry-cost root) 0.0)]
           {:remaining (max 0.0 (- (final-plan-cost stages) work))
            :paid-root paid
-           ;; Amortize residual planning on reuse. The seed itself must
-           ;; still pay for fresh rows on every invocation.
-           :patterns (if reused?
-                       0
-                       (cost/pattern-count (vals (get graph src))))})))))
+           ;; A cached baseline still needs a fresh producer decision.
+           ;; Residual plan reuse is unknown until the seed is built.
+           :patterns (cost/pattern-count (vals (get graph src)))})))))
 
 (defn- price-trial
   "A failed trial leaves the same incumbent. Quote the next seed and its
```

**File**: `test-src/datalevin/test_adapter/runner.clj` (modified, +3/-1)
```diff
@@ -169,7 +169,9 @@
               (recur))))
         (.formatHex (HexFormat/of) (.digest digest))))))
 
-(defn- revision [directory]
+(defn revision
+  "Record a checkout's HEAD and whether tracked files have local edits."
+  [directory]
   (let [{:keys [exit out err]}
         (shell/sh "git" "-C" directory "rev-parse"
                   "HEAD")
```

**File**: `test/datalevin/query/corpus.clj` (modified, +9/-3)
```diff
@@ -198,8 +198,14 @@
         {:pair-limit n :probe-query (conj probe '[(?keep ?p ?q)])}]])))
 
 (defn planning-cases [^long n]
-  (let [pair {:planning {0.0    {:join-search :explore}
-                         1.0e12 {:join-search :execute}}}]
+  (let [pair {:planning-retract [1 :a 1]
+              :planning {0.0    {:join-search :explore}
+                         1.0e12 {:join-search   :execute
+                                 :replan-search :execute}}}
+        ;; Price the forward search between the remaining lookup work
+        ;; and the cost of running both stages on the next invocation.
+        paid (assoc-in pair [:planning (* 16.0 n)]
+                       {:join-search :execute :replan-search :explore})]
     (concat
       ;; Two more edges than flags make the starting side unambiguous.
       (examples
@@ -208,7 +214,7 @@
           (cond-> {:edge (if (odd? i) 1 2) :v i}
             (<= i n) (assoc :a 1)))
         [["planning/forward"
-          '[:find ?e ?v :where [?e :a 1] [?e :edge ?f] [?f :v ?v]] [] pair]
+          '[:find ?e ?v :where [?e :a 1] [?e :edge ?f] [?f :v ?v]] [] paid]
          ["planning/reverse"
           '[:find ?e ?v :where [?f :a 1] [?e :edge ?f] [?e :v ?v]] [] pair]])
       ;; A single star isolates the trial from join order. The middle
```

#### Recent Merged Pull Requests:
- **PR #413** (2026-12-27): Fixes #407, check the number of arguments in rule calls (@AnshulDesai)
- **PR #412** (2026-12-27): docs: fix the F_FULLFSYNC name in wal.md (@ZadhidPowell)
- **PR #397** (2026-11-30): docs: fix documentation typos (@CharoenwitKunna)
- **PR #393** (2026-10-07): Fixes #392, reuse zstd contexts for giant datoms (@reedho)
- **PR #386** (2026-08-10): fix arglists metadata for max-eid (@xfthhxk)
- **PR #374** (2026-06-16): Fixes #373, coerce java.time.Instant (@xfthhxk)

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

## X. a close race crash

**RULE**:
When implementing operations in `src/datalevin/binding/cpp.clj`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in datalevin/datalevin. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `3d84b443`: a close race crash. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Clojure data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/datalevin/binding/cpp.clj`.

**VERIFIED IMPLEMENTATION PATTERN**:
```clojure
// Verified production-grade fix pattern:
                    ;; Preserve the public closed-handle error after teardown.
                    `(~method ~args
                       (i/check-ready ~(first args))
                       (native-call ~'info ~@body)))
          :write-groups :catalog-lock :native-lifetime
      ;; The teardown owner may persist vector indexes after draining users.
      ;; It already has exclusive use until the native environment closes.
                    (when-not (lifetime/teardown-owner? guard)
                      (lifetime/enter! guard)))]
        ;; The KV wrapper drains its collector before closing the raw
        ;; environment. Calling the collector here would re-enter this close.
        (lifetime/close! guard (or (:wal-close-timeout-ms @info) 30000)
                         #(.close-kv this))
```

**NEGATIVE CONSTRAINT**:
```clojure
// Induced defect failure mode:
                    `(~method ~args (native-call ~'info ~@body)))
          :write-groups :catalog-lock :native-lifetime :close-independent!
                    (lifetime/enter! guard))]
        (if-let [close! (:close-independent! @info)]
          (close!)
          (lifetime/close! guard (or (:wal-close-timeout-ms @info) 30000)
                           #(.close-kv this)))
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `3d84b443` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
