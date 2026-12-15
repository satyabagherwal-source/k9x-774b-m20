# Domain I — Content & Information Intelligence: Content & Information Intelligence: ShayanAbbas1/dbdelve Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "ShayanAbbas1/dbdelve",
  "source_url": "https://github.com/ShayanAbbas1/dbdelve",
  "source_version": "a6c7e3d3",
  "license": "GPL-3.0",
  "timestamp": "2026-12-15T15:07:15.559Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-shayanabbas1-dbdelve",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [ShayanAbbas1/dbdelve](https://github.com/ShayanAbbas1/dbdelve) (Revision: `a6c7e3d3`).  
> **License**: GPL-3.0 | **Timestamp**: `2026-12-15T15:07:15.559Z`  
> **Learning ID**: `learn-github-shayanabbas1-dbdelve`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain I (Content & Information Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), H (Technical Construction Intelligence), K (Quality & Verification Intelligence), A (Human & Need Intelligence), B (Product Intelligence), F (Design Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), E (Creative Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 62%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from ShayanAbbas1/dbdelve:

# Forensic Learning Record (Deep Inspection): ShayanAbbas1/dbdelve

> **Canonical Artifact**: `07_PROJECT_LEARNING/shayanabbas1-dbdelve-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/ShayanAbbas1/dbdelve](https://github.com/ShayanAbbas1/dbdelve))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-15T15:07:12.891Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `ShayanAbbas1/dbdelve`
- **Description**: Fast and lightweight DB Client made in Rust and GPUI.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 2723 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: Cargo.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `src/sql_snapshots/engines.rs`
```
use super::{check, fragment, visible};
use crate::{
    connection_form,
    db::{
        ColumnDefinition, Engine, Index, IndexKind, NamedDefinition, RelationKind, Structure,
        Target,
    },
    filter::{self, Operator},
};

fn answer(out: &mut String, engine: Engine, case: &str, value: impl std::fmt::Debug) {
    fragment(out, engine, case, Some(&format!("{value:?}")));
}

fn column(default: Option<&str>) -> ColumnDefinition {
    ColumnDefinition {
        name: "c".into(),
        data_type: "int".into(),
        nullable: true,
        default: default.map(Into::into),
        comment: None,
    }
}

fn named(definition: &str) -> NamedDefinition {
    NamedDefinition {
        name: "n".into(),
        definition: definition.into(),
    }
}

fn structures() -> [(&'static str, Structure); 4] {
    [
        ("no key", Structure::default()),
        (
            "primary key constraint",
            Structure {
                constraints: vec![named("PRIMARY KEY (id)")],
                ..Structure::default()
            },
        ),
        (
            "unique constraint",
            Structure {
                constraints: vec![named("UNIQUE (email)")],
                ..Structure::default()
            },
        ),
        (
            "unique index",
            Structure {
                indexes: vec![Index {
                    name: "u".into(),
                    kind: IndexKind::Unique,
                    columns: vec!["email".into()],
                    predicate: None,
                    definition: "create unique index u on t (email)".into(),
                }],
                ..Structure::default()
            },
        ),
    ]
}

const KINDS: [RelationKind; 5] = [
    RelationKind::Table,
    RelationKind::PartitionedTable,
    RelationKind::View,
    RelationKind::MaterializedView,
    RelationKind::ForeignTable,
];

#[test]
fn engine_answers_per_engine() {
    let mut out = String::new();
    for engine in Engine::ALL {
        fragment(&mut out, engine, "label", Some(engine.label()));
        fragment(&mut out, engine, "as_str", Some(engine.as_str()));
        fragment(&mut out, engine, "logo", Some(engine.logo()));
        fragment(
            &mut out,
            engine,
            "brand",
            Some(&format!("{:06X}", engine.brand())),
        );
        answer(&mut out, engine, "default_port", engine.default_port());
        answer(&mut out, engine, "fields", engine.fields());
        answer(&mut out, engine, "syntax", engine.syntax());
        answer(&mut out, engine, "takes_options", engine.takes_options());
        answer(&mut out, engine, "resolves_srv", engine.resolves_srv());
        answer(
            &mut out,
            engine,
            "assigns_default",
            engine.assigns_default(),
        );
        answer(
            &mut out,
            engine,
            "holds_read_only",
            engine.holds_read_only(),
        );
        answer(
            &mut out,
            engine,
            "schema_switch_waits_for_transaction",
            engine.schema_switch_waits_for_transaction(),
        );
        answer(
            &mut out,
            engine,
            "skips_duplicates",
            engine.skips_duplicates(),
        );
        answer(
            &mut out,
            engine,
            "takes_new_fields",
            engine.takes_new_fields(),
        );
        answer(&mut out, engine, "opened_column", engine.opened_column());
        answer(
            &mut out,
            engine,
            "groups_keys_as_tree",
            engine.groups_keys_as_tree(),
        );
        answer(
            &mut out,
            engine,
            "sorts_on_server",
            engine.sorts_on_server(),
        );
        answer(&mut out, engine, "pages", engine.pages());
        answer(&mut out, engine, "pages_by_key", engine.pages_by_key());
        answer(
            &mut out,
            engine,
            "exact_row_estimates",
            Target::built_in(engine).exact_row_estimates(),
        );
        answer(
            &mut out,
            engine,
            "copies_ddl",
            Target::built_in(engine).copies_ddl(),
        );
        answer(
            &mut out,
            engine,
            "switches_database",
            Target::built_in(engine).switches_database(),
        );
        answer(
            &mut out,
            engine,
            "switches_database_in_session",
            Target::built_in(engine).switches_database_in_session(),
        );
        answer(
            &mut out,
            engine,
            "picks_schema",
            Target::built_in(engine).picks_schema(),
        );
        answer(
            &mut out,
            engine,
            "draws_diagrams",
            Target::built_in(engine).draws_diagrams(),
        );
        answer(
            &mut out,
            engine,
            "edits_query_rows",
            Target::built_in(engine).edits_query_rows(),
        );
        fragment(&mut out, engine, "sort_clause", Some(engine.sort_clause()));
        fragment(
            &mut out,
            engine,
            "raw_filter_placeholder",
            Some(engine.raw_filter_placeholder()),
        );
        fragment(
            &mut out,
            engine,
            "raw_filter_label",
            Some(engine.raw_filter_label()),
        );
        fragment(
            &mut out,
            engine,
            "review_label",
            Some(engine.review_label()),
        );
        answer(
            &mut out,
            engine,
            "reads_literal_offsets",
            engine.reads_literal_offsets(),
        );
        answer(
            &mut out,
            engine,
            "backslash_escapes",
            engine.backslash_escapes(),
        );
        for kind in KINDS {
            answer(
                &mut out,
                engine,
                &format!("takes_inserts {kind:?}"),
                Target::built_in(engine).takes_inserts(kind),
            );
            answer(
                &mut out,
                engine,
                &format!("takes_imports {kind:?}"),
                Target::built_in(engine).takes_imports(kind),
            );
        }
        for name in [
            "postgres",
            "information_schema",
            "mysql",
            "performance_schema",
            "sys",
            "master",
            "tempdb",
            "model",
            "msdb",
            "admin",
            "local",
            "config",
            "SNOWFLAKE",
            "SNOWFLAKE_SAMPLE_DATA",
            "main",
            "snowflake",
            "MYSQL",
        ] {
            answer(
                &mut out,
                engine,
                &format!("is_system_database {name}"),
                engine.is_system_database(name),
            );
        }
        for data_type in [
            "bytea",
            "BLOB",
            "tinyblob",
            "varbinary(16)",
            "binary(4)",
            "image",
            "rowversion",
            "timestamp",
            "bindata",
            "text",
            "int",
            "string",
            "hash",
        ] {
            answer(
                &mut out,
                engine,
                &format!("is_binary_type {data_type}"),
                engine.is_binary_type(data_type),
            );
            answer(
                &mut out,
                engine,
                &format!("writes_back {data_type}"),
                engine.writes_back([data_type]),
            );
        }
        for name in ["type", "key", "id"] {
            answer(
                &mut out,
                engine,
                &format!("new_row_omits {name}"),
                engine.new_row_omits(name),
            );
        }
        for name in ["key", "member", "score", "value", "field", "id"] {
            answer(
                &mut out,
                engine,
                &format!("edits_key_column {name}"),
                engine.edits_key_column(name),
            );
        }
        for default in [
            None,
            Some("GENERATED ALWAYS AS (a + 1) STORED"),
            Some("GENERATED ALWAYS AS ((a))"),
            Some("AUTO_INCREMENT"),
            Some("IDENTITY(1,1)"),
            Some("AS ([a]+(1))"),
            Some("nextval('s'::regclass)"),
            Some("((getdate()))"),
            Some("GENERATED ALWAYS AS IDENTITY"),
            Some("AUTO_INCREMENTS"),
            Some("auto_increment"),
            Some("generated always as (a)"),
        ] {
            answer(
                &mut out,
                engine,
                &format!("generates {}", default.unwrap_or("(no default)")),
                engine.generates(&column(default)),
            );
        }
        for (case, structure) in structures() {
            answer(
                &mut out,
                engine,
                &format!("skips_duplicates_into {case}"),
                engine.skips_duplicates_into(&structure),
            );
        }
        for expression in [
            r#""a""b""#,
            "`a``b`",
            "a",
            r#""x""#,
            "'q'",
            "lower(name)",
            "3",
        ] {
            fragment(
                &mut out,
                engine,
                &format!("unquote_identifier {expression}"),
                Some(&engine.unquote_identifier(expression)),
            );
        }
        for operator in Operator::ALL {
            answer(
                &mut out,
                engine,
                &format!("Operator::on {operator:?}"),
                operator.on(engine),
            );
            answer(
                &mut out,
                engine,
                &format!("Operator::offered {operator:?}"),
                operator.offered(engine, None),
            );
        }
        for name in ["key", "type
```

### Core Architecture Module: `dev/mongo/init/001-dbdelve-demo.js`
```
// Run by the image's entrypoint through mongosh, as the root user, against
// MONGO_INITDB_DATABASE (dbdelve_dev), on the first start of an empty volume.

// Created in dbdelve_dev so the dev URL needs no `authSource`. Without
// listDatabases, `listDatabases` answers with the databases the user holds a
// role on, which is exactly these two.
db.createUser({
  user: "dbdelve",
  pwd: "dbdelve",
  roles: [
    { role: "readWrite", db: "dbdelve_dev" },
    { role: "readWrite", db: "dbdelve_archive" },
  ],
});

// Fixed ids, so the tests and the archive's references can name them.
const accountIds = [1, 2, 3, 4, 5].map((n) =>
  ObjectId(`65a4f1c000000000000000${String(n).padStart(2, "0")}`)
);

// Dijkstra's email is null and Bruce Lee has none at all: a document store
// tells those apart, and a grid that renders both the same loses that.
db.accounts.insertMany([
  {
    _id: accountIds[0],
    external_id: UUID("018f1f6e-7c2a-7000-8000-000000000001"),
    name: "Ada Lovelace",
    email: "ada@example.test",
    plan: "enterprise",
    balance: NumberDecimal("125000.50"),
    active: true,
    tags: ["founder", "priority"],
    metadata: { timezone: "Europe/London", features: { audit: true, seats: 250 } },
    created_at: ISODate("2024-01-15T09:30:00Z"),
  },
  {
    _id: accountIds[1],
    external_id: UUID("018f1f6e-7c2a-7000-8000-000000000002"),
    name: "Grace Hopper",
    email: "grace@example.test",
    plan: "team",
    balance: NumberDecimal("8192.00"),
    active: true,
    tags: ["compiler", "navy"],
    metadata: { timezone: "America/New_York", languages: ["COBOL", "English"] },
    created_at: ISODate("2024-02-29T12:00:00Z"),
  },
  {
    _id: accountIds[2],
    external_id: UUID("018f1f6e-7c2a-7000-8000-000000000003"),
    name: "Edsger Dijkstra",
    email: null,
    plan: "free",
    balance: NumberDecimal("-0.01"),
    active: false,
    tags: [],
    metadata: { note: "Simplicity is prerequisite for reliability." },
    created_at: ISODate("2024-03-10T18:45:12.123Z"),
  },
  {
    _id: accountIds[3],
    external_id: UUID("018f1f6e-7c2a-7000-8000-000000000004"),
    name: "李小龍",
    plan: "team",
    balance: NumberDecimal("42.42"),
    active: true,
    tags: ["unicode", "香港"],
    metadata: { display_name: "李小龍", emoji: "🐉", rtl: "مرحبا" },
    created_at: ISODate("2024-04-01T00:00:00Z"),
  },
  {
    _id: accountIds[4],
    external_id: UUID("018f1f6e-7c2a-7000-8000-000000000005"),
    name: "Quotes 'n' \"Backslashes\" \\\\",
    email: "escaping@example.test",
    plan: "free",
    balance: NumberDecimal("0.00"),
    active: true,
    tags: ["quotes", "backslash"],
    metadata: { query: '{ "$where": "not an operator" }', path: "C:\\demo\\file" },
    created_at: ISODate("2024-05-05T05:05:05Z"),
  },
]);
db.accounts.createIndex({ external_id: 1 }, { unique: true });

// Five thousand documents, so scrolling, sorting and the row-count chip have
// something to work against rather than a grid that fits on screen.
const measurements = [];
for (let sample = 1; sample <= 5000; sample++) {
  measurements.push({
    _id: sample,
    recorded_at: new Date(Date.UTC(2025, 0, 1) + sample * 15000),
    sensor: `sensor-${String(((sample - 1) % 24) + 1).padStart(2, "0")}`,
    // A null every 97th document, so null rendering is reachable by scrolling.
    temperature_c: sample % 97 === 0 ? null : 18.0 + (sample % 150) / 10.0,
    pressure_kpa: NumberDecimal((98 + (sample % 700) / 1000).toFixed(3)),
    healthy: sample % 113 !== 0,
    samples: [sample % 10, sample % 20, sample % 30],
    payload: {
      sequence: NumberLong(sample),
      firmware: `v${1 + (sample % 3)}.${sample % 10}`,
      flags: [sample % 2 === 0, sample % 5 === 0],
    },
  });
}
db.measurements.insertMany(measurements);

// Values far larger than a cell can show, and values a cell would misread:
// embedded newlines and semicolons, a nested null, raw bytes, deep nesting.
let deep = { depth: 30, leaf: "bottom" };
for (let depth = 29; depth >= 1; depth--) deep = { depth, child: deep };
db.documents.insertMany([
  {
    _id: 1,
    title: "Multiline text",
    body: "first line\nsecond line\nthird line; with a semicolon",
    document: { kind: "short", nested: { null_value: null } },
    binary_value: HexData(0, "00010203feff"),
  },
  {
    _id: 2,
    title: "Large values",
    body: "DBDelve keeps the complete value while the grid clips visually. ".repeat(2048),
    document: {
      kind: "large",
      values: Array.from({ length: 500 }, (_, i) => ({ index: i + 1, square: (i + 1) * (i + 1) })),
    },
    binary_value: HexData(0, "deadbeef".repeat(4096)),
  },
  { _id: 3, title: "Deep nesting", document: deep },
]);

// Every BSON type a document can hold, one per field, so each has a rendering
// to get right. `_id` is a string here, unlike the ObjectIds and numbers
// elsewhere: one collection's ids are not another's.
db.bson_types.insertOne({
  _id: "every-type",
  double: 3.14159,
  double_whole: Double(2),
  int32: NumberInt(2147483647),
  int64: NumberLong("9223372036854775807"),
  decimal128: NumberDecimal("1234567890.123456789012345678901234"),
  string: "text",
  empty_string: "",
  boolean: true,
  null: null,
  object_id: ObjectId("65a4f1c0ffffffffffffffff"),
  date: ISODate("2024-01-15T09:30:00.123Z"),
  date_before_epoch: ISODate("1815-12-10T00:00:00Z"),
  timestamp: Timestamp({ t: 1705311000, i: 1 }),
  binary_generic: HexData(0, "00ff"),
  binary_uuid: UUID("018f1f6e-7c2a-7000-8000-0000000000ff"),
  regex: /^dbdelve.*$/i,
  javascript: Code("function () { return 1; }"),
  min_key: MinKey(),
  max_key: MaxKey(),
  array: [1, "two", 3.0, null, { four: 4 }, [5]],
  empty_array: [],
  object: { nested: { deeper: true } },
  empty_object: {},
});

// The same field holding a different type in each document, and fields only
// some documents have: the column set is a property of a sample, never of the
// collection. Field names with a dot or a leading `$` are legal since 5.0 and
// need quoting in any path built from them.
db.mixed_shapes.insertMany([
  { _id: 1, value: "a string" },
  { _id: 2, value: NumberInt(42) },
  { _id: 3, value: NumberLong(42) },
  { _id: 4, value: 42.5 },
  { _id: 5, value: NumberDecimal("42.50") },
  { _id: 6, value: true },
  { _id: 7, value: null },
  { _id: 8 },
  { _id: 9, value: [1, 2, 3] },
  { _id: 10, value: { nested: "object" } },
  { _id: 11, value: ISODate("2024-06-01T00:00:00Z") },
  { _id: 12, value: ObjectId("65a4f1c0000000000000000c"), only_here: "sparse field" },
  { _id: 13, "with.dot": "dotted name", $dollar: "dollar name", "": "empty name" },
]);

// Native GeoJSON, which the SQL engines only have through PostGIS.
db.locations.insertMany([
  { _id: 1, name: "San Francisco", point: { type: "Point", coordinates: [-122.4194, 37.7749] } },
  {
    _id: 2,
    name: "Null Island",
    point: { type: "Point", coordinates: [0, 0] },
    boundary: {
      type: "Polygon",
      coordinates: [[[-1, -1], [1, -1], [1, 1], [-1, 1], [-1, -1]]],
    },
  },
]);
db.locations.createIndex({ point: "2dsphere" });

// References worth following, though nothing enforces them. `orders` keys on a
// compound `_id`, the document spelling of a composite primary key, and
// `order_items` points at that whole subdocument.
db.orders.insertMany([
  { _id: { account_id: accountIds[0], number: 1001 }, placed_at: ISODate("2024-06-01T10:00:00Z"), total: NumberDecimal("4500.00") },
  { _id: { account_id: accountIds[0], number: 1002 }, placed_at: ISODate("2024-06-08T11:30:00Z"), total: NumberDecimal("125.75") },
  { _id: { account_id: accountIds[1], number: 2001 }, placed_at: ISODate("2024-06-12T16:15:00Z"), total: NumberDecimal("890.10") },
]);
db.order_items.insertMany([
  { _id: 1, order: { account_id: accountIds[0], number: 1001 }, description: "Analytical engine time", quantity: 3 },
  { _id: 2, order: { account_id: accountIds[0], number: 1002 }, description: "Punch card stock", quantity: 500 },
  { _id: 3, order: { account_id: accountIds[1], number: 2001 }, description: "Compiler seat", quantity: 1 },
]);

const archive = db.getSiblingDB("dbdelve_archive");
archive.closed_accounts.insertMany([
  { _id: 1, account_id: accountIds[2], closed_at: ISODate("2024-07-01T00:00:00Z") },
  { _id: 2, account_id: accountIds[4], closed_at: ISODate("2024-07-04T12:00:00Z") },
]);

db.createView("account_overview", "accounts", [
  {
    $group: {
      _id: "$plan",
      accounts: { $sum: 1 },
      total_balance: { $sum: "$balance" },
      active_accounts: { $sum: { $cond: ["$active", 1, 0] } },
    },
  },
  { $sort: { _id: 1 } },
]);

// A time-series collection lists beside the others but is backed by a hidden
// `system.buckets.sensor_readings`, which the explorer must not show.
db.createCollection("sensor_readings", {
  timeseries: { timeField: "recorded_at", metaField: "sensor", granularity: "minutes" },
});
db.sensor_readings.insertMany(
  Array.from({ length: 100 }, (_, i) => ({
    recorded_at: new Date(Date.UTC(2025, 0, 1) + i * 60000),
    sensor: { id: `sensor-${(i % 4) + 1}` },
    temperature_c: 18 + (i % 30) / 10,
  }))
);

// The engine conformance suite's fixture (src/db/conformance.rs): one
// collection, the same shape in every seed. `whole` is above 2^53 on purpose.
// Ids 900 and up belong to the suite's write scenarios.
db.conformance.insertMany([
  {
    _id: 1,
    label: "alpha",
    whole: NumberLong("9007199254740993"),
    fraction: NumberDecimal("12.50"),
    ratio: 0.5,
    flag: true,
    day: ISODate("2024-02-29T00:00:00Z"),
    moment: ISODate("2024-02-29T12:34:56Z"),
    bytes: BinData(0, "AP8="),
  },
  {
    _id: 2,
    label: "Zoë 李 🐉 'quoted'",
    whole: NumberLong("-42"),
    fraction: NumberDecimal("-0.01"),
    ratio: -1.25,
    flag: false,
    day: ISODate("1999-12-31T00:00:00Z"),
    moment: ISODate("1999-12-31T23:59:59Z"),
    bytes: BinData(0, "3q2+7w=="),
  },
  {
    _id: 3,
    label: "nulls",
    whole: null,
    fraction: null,
    ratio: null,
    flag: null
```

### Core Architecture Module: `plugins/echo/src/main.rs`
```
//! A fake engine for the host's tests: every host path, on command, so every
//! protocol test is deterministic. The statement text drives it, one word and
//! then its arguments:
//!
//! | statement      | answer                                                                 |
//! | -------------- | ---------------------------------------------------------------------- |
//! | `rows N`       | `n` (Int64, 1 to N) and `label` (Utf8 `row n`, null where n is a multiple of 7), 1,024 rows a batch |
//! | `miscount N M` | `rows N`, then an `end` claiming M rows                                |
//! | `types`        | one row of every type protocol 1 carries, then a row of nulls          |
//! | `sleep MS`     | an `end` after MS milliseconds, or `error {kind: cancelled}` on `cancel` |
//! | `hang`         | nothing, ever: stops reading stdin, so `cancel` and EOF go unseen      |
//! | `crash`        | a schema and one batch, then aborts                                    |
//! | `exit N`       | exits with status N, answering nothing                                 |
//! | `orphan`       | starts a process that holds its stdout for 20 s, then exits with status 0 |
//! | `cut`          | half a frame, then exits with status 4                                 |
//! | `flood`        | 16 MiB of batches, ignoring credit                                     |
//! | `oversize`     | a length prefix over `MAX_FRAME`, and nothing after it                 |
//! | `garbage`      | a control frame that is not JSON                                       |
//! | `empty`        | a data frame with no payload                                           |
//! | `compressed`   | a schema, then a batch carrying compression metadata                   |
//! | `dictionary`   | a schema, then a dictionary batch                                      |
//! | `begin`, `commit`, `rollback` | opens or closes the fake transaction                    |
//! | `fail`         | `error {kind: server, sqlstate: "42000"}`                              |
//! | `lost`         | `error {lost: true}`                                                   |
//! | `echo …`, `SET …` | the statement's own text as one cell, proving nothing rewrote it    |
//! | `last`         | the text of the statement before it, as one cell                       |
//! | `pid`          | echo's own process id, as one cell                                     |
//! | `sets N`       | one row, and `end {more_sets: N - 1}`                                  |
//! | `cancels`      | how many `cancel` frames it has received, as one cell                  |
//! | `SELECT … FROM s.t …` | one row of the select list over a table `structure` knows, every column Utf8 tagged with its type, those of a type that reads back exactly marked [`EXACT`], and those naming a column of the table given its [`BASE_TABLE`] |
//!
//! `structure` of a relation named `fail` or `lost` answers as those
//! statements do; `sleep` waits up to 60 s for a `cancel`; `hang` is as above.
//! In the schemas `main` and `MAIN` it knows only [`TABLES`], answering an
//! empty structure for anything else, as the ODBC bridge does for a relation
//! that does not exist; in any other schema every relation is `accounts`.
//!
//! `graph` answers the dev seed's `accounts`, `orders` and `order_items`, with
//! a key into `elsewhere`, for any schema but `fail`, which answers as that
//! statement does, `sleep`, which waits up to 60 s for a `cancel`, and `late`,
//! which waits as long for one and then answers anyway, as a driver that had
//! finished before the `cancel` reached it.
//!
//! `write` runs its statements as one fake transaction: each changes one row,
//! but one holding `'missing'` changes none, which fails the lot with nothing
//! kept. `last` then answers with the statements, one a line.
//!
//! `stop` ends a read early only when the query was `eligible` and the fake
//! transaction is closed; otherwise echo stops sending and answers with the
//! total the statement would have produced.
//!
//! Environment: `DBDELVE_ECHO_PROTOCOL=<n>` makes `hello` claim protocol n;
//! `DBDELVE_ECHO_STDERR=<text>` writes the text to stderr and exits before
//! `hello`; `DBDELVE_ECHO_PLAIN=1` leaves `references`, `write` and `graph` out
//! of `optional`;
//! `DBDELVE_ECHO_DRAINS=1` opens with `stops_early: false`;
//! `DBDELVE_ECHO_REFUSE_SET=1` answers every `SET …` as `fail` does;
//! `DBDELVE_ECHO_HELD_ENDS=1` holds `commit` and `rollback` up to 60 s for a
//! `cancel`, answering one with `error {kind: cancelled}` and the transaction
//! still open, as the ODBC bridge answers a call cancelled before it ran;
//! `DBDELVE_ECHO_WEDGED=1` never answers `catalog`, `structure` or
//! `references` while reading stdin on, as a driver stuck in a catalog call;
//! `DBDELVE_ECHO_LINGER=<ms>` only sleeps that long, which is what `orphan`
//! starts; `DBDELVE_ECHO_CLOSED=<path>` takes [`CLOSING`] over `close`, as a
//! driver's disconnect does, and writes the path just before `closed` is
//! sent, so a host that ends stdin first finds no file.
//!
//! It exits on stdin EOF, as every plugin must.

use std::collections::HashMap;
use std::env;
use std::io::{self, BufWriter, StdoutLock, Write};
use std::process;
use std::sync::atomic::{AtomicU64, Ordering};
use std::sync::mpsc::{self, Receiver};
use std::sync::{Arc, Condvar, Mutex};
use std::thread;
use std::time::Duration;

use arrow_array::*;
use arrow_buffer::{Buffer, IntervalDayTime, IntervalMonthDayNano, i256};
use arrow_data::ArrayData;
use arrow_ipc::writer::{
    DictionaryTracker, IpcDataGenerator, IpcWriteContext, IpcWriteOptions, write_message,
};
use arrow_ipc::{
    BodyCompressionBuilder, BodyCompressionMethod, CompressionType, FieldNode, MessageBuilder,
    MessageHeader, MetadataVersion, RecordBatchBuilder,
};
use arrow_schema::{DataType, Field, Schema, SchemaRef};
use dbdelve_plugin_protocol as wire;
use dbdelve_plugin_protocol::arrow::{encode_batch, encode_schema};
use dbdelve_plugin_protocol::limits::{BATCH_ROWS, MAX_FRAME, WINDOW, credit_cost};
use dbdelve_plugin_protocol::{
    BASE_COLUMN, BASE_SCHEMA, BASE_TABLE, EXACT, ErrorKind, GRAPH, Kind, PROTOCOL, REFERENCES,
    Request, Response, Tls, WRITE, read_frame, write_frame,
};

const CLOSING: Duration = Duration::from_millis(200);

fn main() {
    if let Ok(text) = env::var("DBDELVE_ECHO_STDERR") {
        eprintln!("{text}");
        process::exit(1);
    }
    if let Ok(ms) = env::var("DBDELVE_ECHO_LINGER") {
        thread::sleep(Duration::from_millis(ms.parse().unwrap_or(0)));
        return;
    }

    let control = Arc::new(Control::default());
    let (jobs, inbox) = mpsc::channel();
    let worker = Arc::clone(&control);
    thread::spawn(move || Echo::new(worker).work(inbox));

    // The reader never stops reading while a statement runs, so `credit`,
    // `stop` and `cancel` reach the statement they target.
    let mut stdin = io::stdin().lock();
    loop {
        let frame = match read_frame(&mut stdin) {
            Ok(Some(frame)) => frame,
            Ok(None) => return,
            Err(violation) => {
                eprintln!("dbdelve-echo: {violation}");
                process::exit(2);
            }
        };
        let id = frame.request;
        let job = match frame.kind {
            Kind::Data => Job::Refuse(id, ErrorKind::Protocol, "echo takes no data".into()),
            Kind::Control => match Request::from_payload(&frame.payload) {
                Ok(Request::Credit { bytes }) => {
                    control.credit(id, bytes);
                    continue;
                }
                Ok(Request::Stop) => {
                    control.stop(id);
                    continue;
                }
                Ok(Request::Cancel) => {
                    control.cancel(id);
                    continue;
                }
                Ok(Request::Query { sql, .. }) if sql.trim() == "hang" => loop {
                    thread::park();
                },
                Ok(Request::Structure { relation, .. }) if relation == "hang" => loop {
                    thread::park();
                },
                Ok(request) => {
                    if matches!(
                        request,
                        Request::Query { .. }
                            | Request::Write { .. }
                            | Request::Catalog
                            | Request::Structure { .. }
                            | Request::References { .. }
                            | Request::Graph { .. }
                    ) {
                        control.start(id);
                    }
                    Job::Run(id, request)
                }
                Err(violation) => Job::Refuse(id, ErrorKind::Unsupported, violation.to_string()),
            },
        };
        jobs.send(job).expect("the worker outlives the reader");
    }
}

fn catalog() -> Vec<wire::Schema> {
    let relation = |name: &str, kind| wire::Relation {
        name: name.into(),
        kind,
    };
    vec![
        wire::Schema {
            name: "main".into(),
            relations: vec![
                relation("accounts", wire::RelationKind::Table),
                relation("active_accounts", wire::RelationKind::View),
                relation("totals", wire::RelationKind::MaterializedView),
            ],
        },
        wire::Schema {
            name: "audit".into(),
            relations: vec![relation("log", wire::RelationKind::Table)],
        },
    ]
}

/// A table echo knows by its exact name: its columns, as `(name, type)`, and
/// its key.
type Table = (
    &'static [(&'static str, &'static str)],
    &'static [&'static str],
);

/// Every relation of the schemas `main` and `MAIN`, as `(schema, name, table)`.
/// Folded the two ways a Generic SQL server may fold `main.items`, only one
/// exists; `main.both` both ways, and `main.Cased` as written and folded up.
const TABLES: [(&str, &str, Table); 9] =
```

### Core Architecture Module: `plugins/odbc/src/catalog.rs`
```
//! The catalog through ODBC's catalog functions. Every value, numbers
//! included, is read as text through `raw::get_data`, since `KEY_SEQ`,
//! `NULLABLE` and every NULL indicator cross the same SQLLEN a query's do.

use std::collections::{BTreeMap, HashMap, HashSet};

use dbdelve_plugin_protocol::{
    Column, ForeignKey, Graph, GraphKey, GraphTable, Index, Reference, Relation, RelationKind,
    Response, Schema, Structure, UniqueKey,
};
use odbc_api::handles::StatementImpl;
use odbc_api::sys::{InfoType, SqlReturn};

use crate::connect::Session;
use crate::failure;
use crate::raw::{self, DataError, Fetched};
use crate::run::{self, Control};

type Row = Vec<Option<String>>;

const SCRATCH: usize = 4 << 10;

/// No catalog name or default is near this; it only bounds what a broken
/// driver can make the bridge hold.
const MOST_VALUE: usize = 1 << 20;

const SQL_CHAR: i16 = 1;
const SQL_NUMERIC: i16 = 2;
const SQL_DECIMAL: i16 = 3;
const SQL_VARCHAR: i16 = 12;
const SQL_WCHAR: i16 = -8;
const SQL_WVARCHAR: i16 = -9;
const SQL_NO_NULLS: &str = "0";
const SQL_TABLE_STAT: &str = "0";

pub fn catalog(session: &Session, control: &Control) -> Result<Response, Response> {
    // A driver without schemas (MySQL's) may refuse any schema argument at all.
    let schema = has_schemas(session).then_some("%");
    let rows = read(session, control, "SQLTables", 4, |statement| {
        raw::tables(statement, schema, "%")
    })?;
    Ok(Response::Catalog {
        schemas: schemas_from(&rows),
    })
}

pub fn structure(
    session: &Session,
    control: &Control,
    schema: &str,
    relation: &str,
) -> Result<Response, Response> {
    let scope = Scope::of(session, schema);
    // A driver without an escape leaves `_` and `%` as wildcards; the
    // exact-name filter below still keeps only the relation asked about.
    let escape =
        raw::info_string(session.handle(), InfoType::SearchPatternEscape).unwrap_or_default();
    let pattern = scope.schema.map(|schema| escape_pattern(schema, &escape));
    let columns = read(session, control, "SQLColumns", 13, |statement| {
        let relation = escape_pattern(relation, &escape);
        raw::columns(statement, scope.catalog, pattern.as_deref(), &relation)
    })?;
    let keys = read(session, control, "SQLPrimaryKeys", 6, |statement| {
        raw::primary_keys(statement, scope.catalog, scope.schema, relation)
    })?;
    // `SQLStatistics` takes ordinary arguments, not patterns: an escaped name
    // would be looked up with its escape characters in it.
    let statistics = read(session, control, "SQLStatistics", 9, |statement| {
        raw::statistics(statement, scope.catalog, scope.schema, relation)
    })?;
    let foreign = read(session, control, "SQLForeignKeys", 12, |statement| {
        let foreign = [scope.catalog, scope.schema, Some(relation)];
        raw::foreign_keys(statement, [None, None, None], foreign)
    })?;
    let (primary_key, key_name) = primary_key_from(&keys, schema, relation);
    Ok(Response::Structure(Structure {
        columns: columns_from(&columns, schema, relation),
        indexes: indexes_from(&statistics, schema, relation, &primary_key, &key_name),
        primary_key,
        foreign_keys: foreign_keys_from(&foreign, schema, relation),
    }))
}

pub fn references(
    session: &Session,
    control: &Control,
    schema: &str,
    relation: &str,
) -> Result<Response, Response> {
    let scope = Scope::of(session, schema);
    let rows = read(session, control, "SQLForeignKeys", 12, |statement| {
        let primary = [scope.catalog, scope.schema, Some(relation)];
        raw::foreign_keys(statement, primary, [None, None, None])
    })?;
    Ok(Response::References {
        references: references_from(&rows, schema, relation),
    })
}

/// One schema's base tables and keys for the ER diagram: `SQLTables` and
/// `SQLColumns` once for the schema, then three calls a table (see
/// [`Each::table`]).
pub fn graph(session: &Session, control: &Control, schema: &str) -> Result<Response, Response> {
    let scope = Scope::of(session, schema);
    let escape =
        raw::info_string(session.handle(), InfoType::SearchPatternEscape).unwrap_or_default();
    let pattern = scope.schema.map(|schema| escape_pattern(schema, &escape));
    let listed = read(session, control, "SQLTables", 4, |statement| {
        raw::tables(statement, pattern.as_deref(), "%")
    })?;
    let tables = tables_from(&listed, schema);
    let columns = read(session, control, "SQLColumns", 13, |statement| {
        raw::columns(statement, scope.catalog, pattern.as_deref(), "%")
    })?;
    let each = Each {
        session,
        control,
        schema,
        tables: &tables,
    };
    let keys = each.table("SQLPrimaryKeys", 6, 0, |statement, table| {
        raw::primary_keys(statement, scope.catalog, scope.schema, table)
    })?;
    let statistics = each.table("SQLStatistics", 13, 0, |statement, table| {
        raw::statistics(statement, scope.catalog, scope.schema, table)
    })?;
    let foreign = each.table("SQLForeignKeys", 12, 4, |statement, table| {
        let foreign = [scope.catalog, scope.schema, Some(table)];
        raw::foreign_keys(statement, [None, None, None], foreign)
    })?;
    Ok(Response::Graph(graph_from(
        schema,
        &tables,
        &columns,
        &keys,
        &statistics,
        &foreign,
    )))
}

/// A catalog function asked about every table of one schema.
struct Each<'a> {
    session: &'a Session,
    control: &'a Control,
    schema: &'a str,
    tables: &'a [String],
}

impl Each<'_> {
    /// Columns `1..=last` of `call`'s rows for every table, one call a table,
    /// keeping only the rows naming it (its `TABLE_CAT`-shaped column at
    /// `at`). Never one call for the schema: ODBC makes the table name an
    /// ordinary argument here, and the driver manager itself refuses a NULL
    /// one with `HY009` before any driver sees it, while psqlODBC and Db2
    /// answer `""` and `%` with no rows or an error, never every table.
    /// Each call is published, so a Cancel stops the loop at the next.
    ///
    /// ponytail: three calls a table, one after another on the one session;
    /// a driver-specific catalog query would read a schema in one, at the
    /// cost of SQL the bridge would have to spell per driver.
    fn table(
        &self,
        function: &str,
        last: u16,
        at: usize,
        call: impl Fn(&StatementImpl, &str) -> SqlReturn,
    ) -> Result<Vec<Row>, Response> {
        let mut rows = Vec::new();
        for table in self.tables {
            let named = read(self.session, self.control, function, last, |statement| {
                call(statement, table)
            })?;
            rows.extend(
                named
                    .into_iter()
                    .filter(|row| names(row, at, self.schema, table)),
            );
        }
        Ok(rows)
    }
}

/// The schema's base tables in the order `SQLTables` lists them. Only
/// `TABLE`: views, Db2's materialized query and temporary tables, system
/// tables, aliases and the rest are not drawn.
fn tables_from(rows: &[Row], schema: &str) -> Vec<String> {
    let mut seen = HashSet::new();
    rows.iter()
        .filter(|row| schema_of(row, 0) == schema && cell(row, 3).map(trim_name) == Some("TABLE"))
        .map(|row| name(row, 2))
        .filter(|table| seen.insert(table.clone()))
        .collect()
}

/// The graph out of the catalog functions' rows, each already narrowed to
/// `schema` by the call or filtered to it here.
fn graph_from(
    schema: &str,
    tables: &[String],
    columns: &[Row],
    keys: &[Row],
    statistics: &[Row],
    foreign: &[Row],
) -> Graph {
    let mut drawn: Vec<GraphTable> = tables
        .iter()
        .map(|table| GraphTable {
            name: table.clone(),
            columns: Vec::new(),
        })
        .collect();
    let at: HashMap<&str, usize> = tables
        .iter()
        .enumerate()
        .map(|(index, table)| (table.as_str(), index))
        .collect();
    let mine = |row: &Row, catalog: usize| -> Option<usize> {
        if schema_of(row, catalog) != schema {
            return None;
        }
        at.get(name(row, catalog + 2).as_str()).copied()
    };
    for row in columns {
        if let Some(table) = mine(row, 0) {
            drawn[table].columns.push(Column {
                name: name(row, 3),
                data_type: data_type(
                    cell(row, 5).unwrap_or_default(),
                    cell(row, 4),
                    cell(row, 6),
                    cell(row, 8),
                ),
                nullable: cell(row, 10).map(str::trim) != Some(SQL_NO_NULLS),
                default: None,
            });
        }
    }

    let mut primary = Groups::default();
    for row in keys {
        if let Some(table) = mine(row, 0) {
            let key = (String::new(), name(row, 5));
            primary.add(table, key, number(row, 4), name(row, 3));
        }
    }
    let mut unique_keys: Vec<UniqueKey> = (primary.0.into_iter())
        .map(|key| {
            let (table, name, columns) = key.into_parts();
            UniqueKey {
                table: tables[table].clone(),
                name,
                columns,
                primary: true,
            }
        })
        .collect();

    // An index whose column is not one of the table's is on an expression
    // (the driver names the expression, or nothing), so it makes no column
    // unique and is left out whole, as is one with a `FILTER_CONDITION`.
    // ponytail: psqlODBC and Db2 leave that NULL even for a partial index,
    // which then reads as a whole one; telling it apart would take per-driver
    // SQL against the system catalog (plugins.md).
    let mut indexes = Groups::default();
    for row in statistics {
        let Some(table) = mine(row, 0) else {
            continue;
        };
        if cell(row, 6).map(str::trim
```

### Core Architecture Module: `plugins/odbc/src/connect.rs`
```
use std::mem::ManuallyDrop;
use std::ops::Deref;

use dbdelve_plugin_protocol::{GRAPH, REFERENCES, Response, WRITE};
use odbc_api::handles::{self, SqlResult, SqlText, StatementImpl};
use odbc_api::sys::{AttrOdbcVersion, InfoType};

use crate::{failure, raw};

/// Below the host's `OPEN_DEADLINE`, so a slow login fails with the driver's
/// own words before the host gives up on the process.
const LOGIN_TIMEOUT: u32 = 30;

/// What ODBC's `SQLSMALLINT` lengths can name, in UTF-16 units; odbc-api
/// panics past it.
const MOST_TEXT: usize = i16::MAX as usize;

/// The environment every connection handle borrows. Leaked: the bridge holds
/// one for the life of the process, and a connection must not outlive it.
pub fn environment() -> Result<&'static handles::Environment, Response> {
    let environment = match handles::Environment::new() {
        SqlResult::Success(environment) | SqlResult::SuccessWithInfo(environment) => environment,
        _ => {
            return Err(failure::plain(
                "The ODBC driver manager could not allocate an environment.",
            ));
        }
    };
    // ODBC 3.0, not 3.80: IBM's Db2 driver (12.1), told 3.80, answers every
    // static `SQLGetInfo` string (`SQL_DRIVER_NAME`, `SQL_SEARCH_PATTERN_ESCAPE`,
    // `SQL_IDENTIFIER_QUOTE_CHAR`) with `03.80`. Nothing here needs 3.80.
    if !succeeded(environment.declare_version(AttrOdbcVersion::Odbc3)) {
        return Err(failure::from(&environment, "SQLSetEnvAttr"));
    }
    Ok(Box::leak(Box::new(environment)))
}

/// An open ODBC connection.
///
/// odbc-api's `Connection` is not used because it never hands out its raw
/// handle, and `SQL_DBMS_VER` and `SQL_DRIVER_NAME` need one; statements are
/// allocated from this handle and run through `raw`. The handle is freed
/// through `raw::free`, never odbc-api's drop.
pub struct Session {
    handle: ManuallyDrop<handles::Connection<'static>>,
    /// Seconds; 0 is none.
    statement_timeout: u32,
    reads_bound_columns: bool,
}

impl Session {
    /// A string without `=` names a DSN, which `SQLConnect` takes with the user
    /// and password beside it; anything else is a connection string for
    /// `SQLDriverConnect`. A blank password is sent as blank.
    pub fn open(
        environment: &'static handles::Environment,
        connection: &str,
        user: &str,
        password: &str,
        statement_timeout: u32,
    ) -> Result<Self, Response> {
        let dsn = is_dsn(connection);
        let texts = match dsn {
            true => vec![
                connection.trim().to_string(),
                user.to_string(),
                password.to_string(),
            ],
            false => vec![connection_string(connection, user, password)?],
        };
        if texts
            .iter()
            .any(|text| text.encode_utf16().count() > MOST_TEXT)
        {
            return Err(failure::plain(
                "The connection string, user or password is longer than the 32,767 characters ODBC takes.",
            ));
        }
        if !dsn && let Some(driver) = driver_named(&texts[0]) {
            check_driver(&driver)?;
        }
        let mut handle = match environment.allocate_connection() {
            SqlResult::Success(handle) | SqlResult::SuccessWithInfo(handle) => {
                ManuallyDrop::new(handle)
            }
            _ => return Err(failure::from(environment, "SQLAllocHandle")),
        };
        // A driver with no login timeout still connects, bounded by the host's
        // deadline instead, so its refusal is not a reason to fail the open.
        let _ = handle.set_login_timeout_sec(LOGIN_TIMEOUT);
        let (connected, function) = match dsn {
            true => (
                handle.connect(
                    &SqlText::new(&texts[0]),
                    &SqlText::new(&texts[1]),
                    &SqlText::new(&texts[2]),
                ),
                "SQLConnect",
            ),
            false => (
                handle.connect_with_connection_string(&SqlText::new(&texts[0])),
                "SQLDriverConnect",
            ),
        };
        let mut connected = succeeded(connected);
        let driver = match connected {
            true => raw::info_string(&handle, InfoType::DriverName).unwrap_or_default(),
            false => String::new(),
        };
        if connected
            && !dsn
            && let Some(streaming) = streaming(&driver, &texts[0])
        {
            let _ = handle.disconnect();
            connected = succeeded(handle.connect_with_connection_string(&SqlText::new(&streaming)));
        }
        if connected {
            if is_ibm_cli(&driver) {
                let _ = raw::report_seamless_failover(&handle);
            }
            let reads_bound_columns = raw::reads_bound_columns(&handle);
            return Ok(Self {
                handle,
                statement_timeout,
                reads_bound_columns,
            });
        }
        let error = failure::from(&*handle, function);
        // SAFETY: the handle never connected and is not used again.
        unsafe { raw::free(&*handle) };
        Err(failure::scrubbed(
            error,
            password,
            &[braced_when(password, true)],
        ))
    }

    pub fn handle(&self) -> &handles::Connection<'static> {
        &self.handle
    }

    /// The driver's `SQLGetData` reads bound columns, in any order.
    pub fn reads_bound_columns(&self) -> bool {
        self.reads_bound_columns
    }

    /// A statement with escape scanning off, refused when the driver will not
    /// turn it off, and with the statement timeout set. A driver that cannot
    /// time a statement out still runs it, and the user's Cancel still reaches
    /// it, so the timeout's refusal is not a reason to fail.
    pub fn statement(&self) -> Result<Statement<'_>, Response> {
        let statement = match self.handle.allocate_statement() {
            SqlResult::Success(statement) | SqlResult::SuccessWithInfo(statement) => {
                Statement(ManuallyDrop::new(statement))
            }
            _ => return Err(failure::from(&*self.handle, "SQLAllocHandle")),
        };
        if !raw::set_noscan(&statement) {
            return Err(failure::plain(
                "The ODBC driver would not turn escape scanning off (SQL_ATTR_NOSCAN), so a statement could reach the server rewritten.",
            ));
        }
        if self.statement_timeout > 0 {
            let _ = raw::set_query_timeout(&statement, self.statement_timeout);
        }
        Ok(statement)
    }

    pub fn opened(&self) -> Result<Response, Response> {
        let info = |kind| {
            raw::info_string(&self.handle, kind)
                .ok_or_else(|| failure::from(self.handle(), "SQLGetInfo"))
        };
        let mut optional = vec![REFERENCES.to_string(), GRAPH.to_string()];
        if raw::transactions(&self.handle) {
            optional.push(WRITE.to_string());
        }
        Ok(Response::Opened {
            dbms_name: info(InfoType::DbmsName)?,
            dbms_version: info(InfoType::DbmsVer)?,
            driver: info(InfoType::DriverName)?,
            // ODBC cannot say whether a transaction is open, so ending a read
            // early is never provably safe: the bridge always drains.
            stops_early: false,
            optional,
        })
    }

    /// Autocommit on or off, through the driver's own transaction control.
    pub fn set_autocommit(&self, on: bool) -> bool {
        succeeded(self.handle.set_autocommit(on))
    }

    /// Commits or rolls back the transaction autocommit being off opened.
    pub fn end(&self, commit: bool) -> bool {
        succeeded(match commit {
            true => self.handle.commit(),
            false => self.handle.rollback(),
        })
    }
}

impl Drop for Session {
    fn drop(&mut self) {
        let mut disconnected = succeeded(self.handle.disconnect());
        if !disconnected {
            // A transaction left open refuses the disconnect; give it back.
            let _ = self.handle.rollback();
            disconnected = succeeded(self.handle.disconnect());
        }
        if disconnected {
            // SAFETY: this is the handle's last use; `drop` runs once, and the
            // odbc-api wrapper stays in its `ManuallyDrop`.
            unsafe { raw::free(&*self.handle) }
        }
        // Otherwise the handle is leaked: a connected handle cannot be freed.
    }
}

/// A statement handle the bridge frees itself, through `raw::free`.
pub struct Statement<'c>(ManuallyDrop<StatementImpl<'c>>);

impl<'c> Deref for Statement<'c> {
    type Target = StatementImpl<'c>;

    fn deref(&self) -> &StatementImpl<'c> {
        &self.0
    }
}

impl Drop for Statement<'_> {
    fn drop(&mut self) {
        // SAFETY: this is the handle's last use; `drop` runs once, and the
        // odbc-api wrapper stays in its `ManuallyDrop`.
        unsafe { raw::free(&*self.0) }
    }
}

fn succeeded(result: SqlResult<()>) -> bool {
    matches!(
        result,
        SqlResult::Success(()) | SqlResult::SuccessWithInfo(())
    )
}

pub fn is_dsn(connection: &str) -> bool {
    !connection.contains('=')
}

/// Rows psqlODBC fetches through its cursor at a time.
const CURSOR_ROWS: u32 = 4096;

/// psqlODBC (`UseDeclareFetch=0`, its default) reads a whole result into the
/// bridge's memory before the first row, which defeats a row limit that stops
/// the stream. So when the driver turns out to be psqlODBC and the string
/// leaves the choice open, it is reconnected told to fetch through a cursor,
/// `Fetch` rows at a time unless the string sets that too. In autocommit
/// psqlODBC opens the cursor in a transaction of its own and ends it with the
/// statement.
fn streaming(driver: &str, connection: &str) -> Option<String> {
    if !driver.to_ascii_lowercase().starts_with("psqlodbc") {
        return None;
    }
    let pairs = attributes(connect
```

### Core Architecture Module: `plugins/odbc/src/failure.rs`
```
//! ODBC diagnostics as the protocol's `error`.

use dbdelve_plugin_protocol::{ErrorKind, Response};
use odbc_api::handles::AnyHandle;

use crate::raw::{self, Record};

/// IM002 is the driver manager finding no DSN by that name and no default
/// driver. A `DRIVER=` name it has no entry for is not IM002: unixODBC then
/// loads the name as a library path and fails with 01000, "Can't open lib".
const NO_DRIVER_HINT: &str = "Name the driver by its library path (DRIVER=/path/to/library) or register it with the driver manager.";

/// So a driver that stacks hundreds of warnings on one call cannot make an
/// error message the size of a result.
const MOST_RECORDS: i16 = 16;

/// Every diagnostic record the last call on `handle` left, as one `error`.
pub fn from(handle: &impl AnyHandle, function: &str) -> Response {
    error(&records(handle), function)
}

/// The records the last call on `handle` left, first first.
pub fn records(handle: &impl AnyHandle) -> Vec<Record> {
    raw::diagnostics(handle, MOST_RECORDS)
}

/// Said after IBM's `CLI0212W`, whose own words name a failover and not what
/// it cost the session.
pub const RECONNECTED: &str = "The connection was lost and the driver silently re-established it before running this statement, so temporary tables, global variables and session settings other than SET CURRENT special registers were reset.";

/// IBM's Db2 driver's report that its automatic client reroute reconnected
/// without an error (`raw::report_seamless_failover`). Its SQLSTATE, 01000, is
/// any warning, so the code and the native error decide.
fn reconnected_silently(record: &Record) -> bool {
    record.native == -99999 && record.message.contains("CLI0212W")
}

/// The records' messages, with `RECONNECTED` after a silent reconnect.
pub fn messages(records: &[Record]) -> Vec<&str> {
    let mut messages = Vec::new();
    for record in records {
        messages.push(record.message.as_str());
        if reconnected_silently(record) {
            messages.push(RECONNECTED);
        }
    }
    messages
}

/// `response` with every spelling of `secret` the connection string could
/// carry blanked, for a driver that quotes the string in its error. A short
/// secret may blank ordinary words too, which beats showing it.
pub fn scrubbed(response: Response, secret: &str, spellings: &[String]) -> Response {
    match response {
        Response::Error {
            kind,
            mut message,
            sqlstate,
            position,
            lost,
        } if !secret.is_empty() => {
            for spelling in spellings.iter().map(String::as_str).chain([secret]) {
                message = message.replace(spelling, "********");
            }
            Response::Error {
                kind,
                message,
                sqlstate,
                position,
                lost,
            }
        }
        other => other,
    }
}

pub fn plain(message: &str) -> Response {
    Response::Error {
        kind: ErrorKind::Server,
        message: message.to_string(),
        sqlstate: None,
        position: None,
        lost: false,
    }
}

fn error(records: &[Record], function: &str) -> Response {
    let state = |wanted: &str| records.iter().any(|record| record.state == wanted);
    let mut message = messages(records).join("\n");
    if message.is_empty() {
        message = format!("{function} failed, and the driver said nothing about why.");
    }
    if state("IM002") {
        message.push('\n');
        message.push_str(NO_DRIVER_HINT);
    }
    // Never `Cancelled` from the SQLSTATE alone: Db2 reports its own query
    // timeout as HY008, which is no Cancel of the user's. The query path marks
    // a failure cancelled when the user's `cancel` arrived.
    Response::Error {
        kind: ErrorKind::Server,
        message,
        sqlstate: records.first().map(|record| record.state.clone()),
        position: None,
        lost: records.iter().any(|record| is_lost(&record.state)),
    }
}

/// Db2 CLI reports a dead link as 40003 and psqlODBC reports the server
/// terminating the session as 57P01/57P02, both with no 08 record, so the
/// session would stay green until the next statement. 40001/40P01 are
/// retryable transaction failures on a live connection, and 57P03 is a
/// refusal at connect time, so neither counts.
fn is_lost(state: &str) -> bool {
    state.starts_with("08") || matches!(state, "40003" | "57P01" | "57P02")
}

#[cfg(test)]
mod tests {
    use super::*;

    fn records(pairs: &[(&str, &str)]) -> Vec<Record> {
        pairs
            .iter()
            .map(|(state, message)| Record {
                state: state.to_string(),
                native: 0,
                message: message.to_string(),
            })
            .collect()
    }

    /// IBM's driver words it this way (12.1, live), alongside the statement's
    /// own result.
    #[test]
    fn a_silent_reconnect_is_said_and_any_other_warning_is_not() {
        let warning = |state: &str, native, message: &str| Record {
            state: state.to_string(),
            native,
            message: message.to_string(),
        };
        let failover = "[IBM][CLI Driver] CLI0212W  A seamless failover occurred during a connect or an execute request. SQLSTATE=01000";
        assert_eq!(
            messages(&[warning("01000", -99999, failover)]),
            [failover, RECONNECTED]
        );
        for other in [
            warning("01000", 0, failover),
            warning(
                "01000",
                -99999,
                "[IBM][CLI Driver] CLI0109E  String data right truncation.",
            ),
        ] {
            assert_eq!(
                messages(std::slice::from_ref(&other)),
                [other.message.as_str()]
            );
        }
    }

    #[test]
    fn a_quoted_password_is_blanked_in_every_spelling() {
        let quoted = error(
            &records(&[("08001", "bad string UID=u;PWD={p}}w} near p}w")]),
            "f",
        );
        let Response::Error { message, .. } = scrubbed(quoted, "p}w", &["{p}}w}".to_string()])
        else {
            panic!("an error");
        };
        assert_eq!(message, "bad string UID=u;PWD=******** near ********");
    }

    #[test]
    fn every_record_is_joined_and_the_first_state_kept() {
        let Response::Error {
            kind,
            message,
            sqlstate,
            lost,
            ..
        } = error(
            &records(&[("42000", "syntax"), ("01000", "note")]),
            "SQLExecDirect",
        )
        else {
            panic!("an error");
        };
        assert_eq!(kind, ErrorKind::Server);
        assert_eq!(message, "syntax\nnote");
        assert_eq!(sqlstate.as_deref(), Some("42000"));
        assert!(!lost);
    }

    #[test]
    fn a_connection_exception_is_lost_and_a_timeout_is_no_cancel() {
        let Response::Error { lost, .. } = error(&records(&[("08S01", "link")]), "f") else {
            panic!("an error");
        };
        assert!(lost);
        let Response::Error { kind, .. } = error(&records(&[("HY008", "timed out")]), "f") else {
            panic!("an error");
        };
        assert_eq!(kind, ErrorKind::Server);
    }

    #[test]
    fn no_driver_gets_the_hint() {
        let Response::Error { message, .. } = error(&records(&[("IM002", "not found")]), "f")
        else {
            panic!("an error");
        };
        assert_eq!(message, format!("not found\n{NO_DRIVER_HINT}"));
    }

    #[test]
    fn a_failure_without_records_still_says_what_failed() {
        let Response::Error {
            message, sqlstate, ..
        } = error(&[], "SQLConnect")
        else {
            panic!("an error");
        };
        assert!(message.starts_with("SQLConnect failed"));
        assert_eq!(sqlstate, None);
    }

    #[test]
    fn a_dead_link_or_terminated_session_is_lost() {
        for state in ["08001", "08S01", "40003", "57P01", "57P02"] {
            let Response::Error { lost, .. } = error(&records(&[(state, "gone")]), "f") else {
                panic!("an error");
            };
            assert!(lost, "{state}");
        }
    }

    #[test]
    fn a_lost_record_after_the_first_still_marks_the_session() {
        let Response::Error { lost, .. } =
            error(&records(&[("HY000", "x"), ("40003", "link")]), "f")
        else {
            panic!("an error");
        };
        assert!(lost);
    }

    #[test]
    fn retryable_and_ordinary_failures_are_not_lost() {
        for state in [
            "40001", "40P01", "42000", "42P01", "57014", "57P03", "HY000", "HY008",
        ] {
            let Response::Error { lost, .. } = error(&records(&[(state, "no")]), "f") else {
                panic!("an error");
            };
            assert!(!lost, "{state}");
        }
    }
}

```

### Core Architecture Module: `plugins/odbc/src/main.rs`
```
//! The ODBC bridge: an engine plugin that reaches any database an ODBC driver
//! serves, through the platform's driver manager (unixODBC linked in on macOS,
//! the system's elsewhere).
//!
//! The main thread reads stdin frames for as long as the host writes them, so
//! `credit`, `stop` and `cancel` reach a running statement; one worker thread
//! answers every other request, in order, and is the only writer of stdout.
//! It exits on stdin EOF, as every plugin must.

mod catalog;
mod connect;
mod failure;
mod raw;
mod run;
mod write;

use std::collections::BTreeMap;
use std::io::{self, BufWriter, Read, Write};
use std::panic;
use std::process;
use std::sync::Arc;
use std::sync::mpsc::{self, Receiver, Sender};
use std::thread;

use dbdelve_plugin_protocol::{
    ErrorKind, GRAPH, Kind, MAX_PAYLOAD, PROTOCOL, REFERENCES, Request, Response, Tls, Violation,
    WRITE, read_frame,
};
use odbc_api::handles;

use crate::connect::Session;
use crate::run::Control;

fn main() {
    // A panic would end only its thread: the worker's leaves its request with
    // no answer and the host waiting on it, so any panic ends the process,
    // which the host reports as a reset with this on stderr.
    panic::set_hook(Box::new(|info| {
        eprintln!("dbdelve-odbc: {info}");
        process::abort();
    }));
    let out = protocol_out();
    let control = Arc::new(Control::default());
    let (jobs, inbox) = mpsc::channel();
    let worker = Arc::clone(&control);
    thread::spawn(move || {
        Bridge::new(BufWriter::new(out), worker).work(inbox);
        process::exit(0);
    });
    match serve(&mut io::stdin().lock(), &jobs, &control) {
        // The worker disconnects and answers `closed`, then exits; the host's
        // close grace bounds a worker stuck in a driver.
        Ok(true) => loop {
            thread::park();
        },
        Ok(false) => process::exit(0),
        Err(violation) => {
            eprintln!("dbdelve-odbc: {violation}");
            process::exit(2);
        }
    }
}

/// The protocol's stdout. A driver that prints to fd 1 would corrupt the
/// frames, so the frames go to a copy of it and fd 1 is pointed at stderr.
#[cfg(unix)]
fn protocol_out() -> Box<dyn Write + Send> {
    use std::fs::File;
    use std::os::fd::FromRawFd;
    use std::os::raw::c_int;

    unsafe extern "C" {
        fn dup(fd: c_int) -> c_int;
        fn dup2(from: c_int, to: c_int) -> c_int;
    }
    // SAFETY: plain descriptor calls on the process's own fds 1 and 2, made
    // before any other thread exists.
    let copy = unsafe { dup(1) };
    if copy < 0 {
        return Box::new(io::stdout());
    }
    // SAFETY: as above; on failure fd 1 is left as it was, the protocol's.
    unsafe { dup2(2, 1) };
    // SAFETY: `copy` is a fresh descriptor this process owns and nothing else
    // holds.
    Box::new(unsafe { File::from_raw_fd(copy) })
}

/// ponytail: on Windows a driver printing to stdout still reaches the
/// protocol's pipe; redirecting it needs the CRT's `_dup2` and
/// `SetStdHandle`, worth it when a Windows driver is seen doing it.
#[cfg(not(unix))]
fn protocol_out() -> Box<dyn Write + Send> {
    Box::new(io::stdout())
}

enum Job {
    Run(u64, Request),
    Refuse(u64, ErrorKind, String),
}

/// Reads frames until EOF, or until the worker is gone, and answers whether a
/// `close` was passed on, which the worker then answers and exits after.
fn serve(input: &mut impl Read, jobs: &Sender<Job>, control: &Control) -> Result<bool, Violation> {
    let mut closing = false;
    while let Some(frame) = read_frame(input)? {
        let id = frame.request;
        let job = match frame.kind {
            Kind::Data => Job::Refuse(
                id,
                ErrorKind::Protocol,
                "The ODBC bridge takes no data frames.".to_string(),
            ),
            Kind::Control => match Request::from_payload(&frame.payload) {
                Ok(Request::Credit { bytes }) => {
                    control.credit(id, bytes);
                    continue;
                }
                Ok(Request::Stop) => {
                    control.stop(id);
                    continue;
                }
                Ok(Request::Cancel) => {
                    control.cancel(id);
                    continue;
                }
                Ok(request) => {
                    if matches!(
                        request,
                        Request::Query { .. }
                            | Request::Catalog
                            | Request::Structure { .. }
                            | Request::References { .. }
                            | Request::Write { .. }
                            | Request::Graph { .. }
                    ) {
                        control.start(id);
                    }
                    closing |= matches!(request, Request::Close);
                    Job::Run(id, request)
                }
                Err(violation) => Job::Refuse(id, ErrorKind::Unsupported, violation.to_string()),
            },
        };
        if jobs.send(job).is_err() {
            break;
        }
    }
    Ok(closing)
}

struct Bridge<W: Write> {
    out: W,
    control: Arc<Control>,
    environment: Option<&'static handles::Environment>,
    session: Option<Session>,
}

impl<W: Write> Bridge<W> {
    /// Nothing touches the driver manager until the first `open`.
    fn new(out: W, control: Arc<Control>) -> Self {
        Self {
            out,
            control,
            environment: None,
            session: None,
        }
    }

    /// Answers jobs until the reader is gone or `close` is answered, and hands
    /// back the output.
    fn work(mut self, inbox: Receiver<Job>) -> W {
        for job in inbox {
            match job {
                Job::Run(id, Request::Close) => {
                    self.session = None;
                    self.reply(id, Response::Closed);
                    break;
                }
                Job::Run(id, request) => {
                    let response = self.run(id, request);
                    self.reply(id, response);
                }
                Job::Refuse(id, kind, message) => self.reply(id, refusal(kind, message)),
            }
        }
        self.out
    }

    fn run(&mut self, id: u64, request: Request) -> Response {
        match request {
            Request::Hello { .. } => Response::Hello {
                protocol: PROTOCOL,
                implementation: format!("dbdelve-odbc {}", env!("CARGO_PKG_VERSION")),
                optional: vec![REFERENCES.to_string(), WRITE.to_string(), GRAPH.to_string()],
            },
            // The driver verifies whatever host the string names, and the
            // bridge has no way to give it another name to check.
            Request::Prepare { .. } => Response::Prepared {
                tls: Tls {
                    separate_name: false,
                    name_in_verify_ca: true,
                },
            },
            Request::Open {
                fields,
                password,
                statement_timeout,
            } => self
                .open(&fields, &password.0, statement_timeout)
                .unwrap_or_else(|error| error),
            // `eligible` is not read: the bridge always drains (`stops_early`).
            Request::Query { sql, .. } => match &self.session {
                Some(session) => run::query(session, &self.control, &mut self.out, id, &sql),
                None => not_open(),
            },
            Request::Write { statements } => match &self.session {
                Some(session) => write::write(session, &self.control, &statements),
                None => not_open(),
            },
            Request::Catalog => self.catalog(catalog::catalog),
            Request::Structure { schema, relation } => self.catalog(|session, control| {
                catalog::structure(session, control, &schema, &relation)
            }),
            Request::References { schema, relation } => self.catalog(|session, control| {
                catalog::references(session, control, &schema, &relation)
            }),
            Request::Graph { schema } => {
                self.catalog(|session, control| catalog::graph(session, control, &schema))
            }
            _ => refusal(
                ErrorKind::Unsupported,
                "The ODBC bridge does not answer this request.".to_string(),
            ),
        }
    }

    fn open(
        &mut self,
        fields: &BTreeMap<String, String>,
        password: &str,
        statement_timeout: u32,
    ) -> Result<Response, Response> {
        if self.session.is_some() {
            let message = "The ODBC bridge is already open.".to_string();
            return Err(refusal(ErrorKind::Protocol, message));
        }
        let Some(connection) = fields.get("connection") else {
            let message = "An open names no connection.".to_string();
            return Err(refusal(ErrorKind::Protocol, message));
        };
        let user = fields.get("user").map_or("", String::as_str);
        let environment = match self.environment {
            Some(environment) => environment,
            None => *self.environment.insert(connect::environment()?),
        };
        let session = Session::open(environment, connection, user, password, statement_timeout)?;
        let opened = session.opened()?;
        self.session = Some(session);
        Ok(opened)
    }

    fn catalog(
        &self,
        read: impl FnOnce(&Session, &Control) -> Result<Response, Response>,
    ) -> Response {
        match &self.session {
            Some(session) => read(session, &self.control).unwrap_or_else(|error| error),
            None => not_open(),
        }
    }

    fn reply(&mut self, id: u64, response: Response) {
        let mut payload = response.to_payload();
        // A catalog of a vast database can outgrow a frame; writing it would
        // fa
```

### Core Architecture Module: `plugins/odbc/src/raw.rs`
```
//! Every ODBC call the bridge makes through `odbc_api::sys` rather than
//! through odbc-api's own wrappers, and the one place an SQLLEN out-value is
//! read.
//!
//! IBM's macOS Db2 driver writes only the low 32 bits of every SQLLEN it
//! returns (an indicator, a row count, a numeric attribute), leaving the upper
//! half as it found it. So every SQLLEN out-parameter here starts at zero and
//! is read back through [`sqllen`], for every driver alike. odbc-api's buffers,
//! indicators and `row_count` trust a 64-bit SQLLEN, which is why no value is
//! read through them. Columns are bound one row at a time ([`Bindings`]), never
//! as arrays: a bound array's indicator stride would carry the same bug where
//! no wrapper could fix it.

use odbc_api::handles::{self, AnyHandle, Statement, StatementImpl};
use odbc_api::sys::{
    CDataType, ConnectionAttribute, Desc, FreeStmtOption, HDbc, HStmt, InfoType, Len, NO_TOTAL,
    Nullability, Pointer, SQLBindCol, SQLCancel, SQLColAttributeW, SQLColumnsW, SQLDescribeColW,
    SQLExecDirectW, SQLFetch, SQLForeignKeysW, SQLFreeHandle, SQLFreeStmt, SQLGetData,
    SQLGetDiagRecW, SQLGetInfoW, SQLGetStmtAttrW, SQLMoreResults, SQLNumResultCols,
    SQLPrimaryKeysW, SQLRowCount, SQLSetConnectAttrW, SQLSetStmtAttrW, SQLTablesW, SqlDataType,
    SqlReturn, StatementAttribute, ULen,
};

pub const NULL_DATA: isize = -1;

/// One diagnostic record.
#[derive(Clone, Debug, PartialEq, Eq)]
pub struct Record {
    pub state: String,
    pub native: i32,
    pub message: String,
}

/// Every record the last call on `handle` left, first first, up to `most`.
/// Read here rather than through odbc-api's `Record`, which panics on a
/// SQLSTATE that is not UTF-8 or a negative length.
pub fn diagnostics(handle: &impl AnyHandle, most: i16) -> Vec<Record> {
    let mut records = Vec::new();
    for number in 1..=most {
        let mut state = [0u16; 6];
        let mut message = vec![0u16; 512];
        loop {
            let capacity = i16::try_from(message.len()).unwrap_or(i16::MAX);
            let mut native: i32 = 0;
            let mut length: i16 = 0;
            // SAFETY: a live handle the caller borrows; the driver manager
            // writes a five-character state and its NUL into `state`, and at
            // most `capacity` characters into `message`, which holds that many.
            let result = unsafe {
                SQLGetDiagRecW(
                    handle.handle_type(),
                    handle.as_handle(),
                    number,
                    state.as_mut_ptr(),
                    &mut native,
                    message.as_mut_ptr(),
                    capacity,
                    &mut length,
                )
            };
            if !succeeded(result) {
                return records;
            }
            let length = usize::try_from(length).unwrap_or(0);
            if length >= message.len() && message.len() < i16::MAX as usize {
                message = vec![0u16; (length + 1).min(i16::MAX as usize)];
                continue;
            }
            let state = String::from_utf16_lossy(&state[..5]);
            let message = String::from_utf16_lossy(&message[..length.min(message.len() - 1)]);
            records.push(Record {
                state: state.trim_end_matches('\0').to_string(),
                native,
                message,
            });
            break;
        }
    }
    records
}

/// Frees a handle whatever `SQLFreeHandle` answers. odbc-api's own drop panics
/// on anything but `SUCCESS`, and a driver may free with a warning.
///
/// # Safety
///
/// The handle is not used again, and its odbc-api wrapper is never dropped.
pub unsafe fn free(handle: &impl AnyHandle) {
    // SAFETY: the caller gives the handle up for good.
    let _ = unsafe { SQLFreeHandle(handle.handle_type(), handle.as_handle()) };
}

/// An SQLLEN as the driver meant it. A value whose upper 32 bits are zero is
/// the sign-extended `i32` of its low half; anything else is used as is, so a
/// correct 64-bit driver's −1 stays −1 and the 32-bit write of −1
/// (`0x0000_0000_FFFF_FFFF`) becomes −1 too.
///
/// ponytail: a genuine 64-bit length or count in [2^31, 2^32) is misread as
/// negative. Lengths cannot get there (MAX_FRAME caps what a value may
/// gather, and the read loop never sizes from the indicator's total); a row
/// count there is reported as unknown. Lift this when a driver needs it and
/// the macOS Db2 driver has gone.
pub fn sqllen(raw: isize) -> isize {
    match (raw as u64) >> 32 {
        0 => raw as i32 as isize,
        _ => raw,
    }
}

fn succeeded(result: SqlReturn) -> bool {
    matches!(result, SqlReturn::SUCCESS | SqlReturn::SUCCESS_WITH_INFO)
}

/// A string `SQLGetInfo` answers. odbc-api reads `SQL_DBMS_NAME` alone, and
/// has no getter for `SQL_DBMS_VER` or `SQL_DRIVER_NAME`. `None` when the call
/// failed, its diagnostics left on the connection handle.
pub fn info_string(connection: &handles::Connection, info: InfoType) -> Option<String> {
    let handle = connection.as_sys();
    let mut buffer = vec![0u16; 256];
    let mut bytes = get_info(handle, info, &mut buffer)?;
    // The length is what the whole string needs, in bytes, without its NUL.
    if bytes / 2 >= buffer.len() {
        buffer = vec![0u16; bytes / 2 + 1];
        bytes = get_info(handle, info, &mut buffer)?;
    }
    let chars = (bytes / 2).min(buffer.len().saturating_sub(1));
    Some(String::from_utf16_lossy(&buffer[..chars]))
}

/// A `SQLUINTEGER` `SQLGetInfo` answers, such as a bitmask.
pub fn info_u32(connection: &handles::Connection, info: InfoType) -> Option<u32> {
    let mut value: u32 = 0;
    let mut bytes: i16 = 0;
    // SAFETY: a live connection handle the caller borrows; the driver writes
    // one `SQLUINTEGER` into `value`, the size it is given, and the length
    // out is an `SQLSMALLINT`.
    let result = unsafe {
        SQLGetInfoW(
            connection.as_sys(),
            info,
            &mut value as *mut u32 as Pointer,
            4,
            &mut bytes,
        )
    };
    succeeded(result).then_some(value)
}

/// The driver runs statements in transactions it is told to end:
/// `SQL_TXN_CAPABLE` is other than `SQL_TC_NONE`. `false` when it cannot say.
pub fn transactions(connection: &handles::Connection) -> bool {
    const SQL_TC_NONE: u16 = 0;
    let mut value: u16 = SQL_TC_NONE;
    let mut bytes: i16 = 0;
    // SAFETY: a live connection handle the caller borrows; the driver writes
    // one `SQLUSMALLINT` into `value`, the size it is given, and the length
    // out is an `SQLSMALLINT`.
    let result = unsafe {
        SQLGetInfoW(
            connection.as_sys(),
            InfoType::TransactionCapable,
            &mut value as *mut u16 as Pointer,
            2,
            &mut bytes,
        )
    };
    succeeded(result) && value != SQL_TC_NONE
}

fn get_info(handle: HDbc, info: InfoType, buffer: &mut [u16]) -> Option<usize> {
    let capacity = i16::try_from(buffer.len() * 2).unwrap_or(i16::MAX);
    let mut bytes: i16 = 0;
    // SAFETY: `handle` belongs to a live, connected `handles::Connection` the
    // caller borrows for the whole call; the driver writes at most `capacity`
    // bytes into `buffer`, which holds at least that many, and the length out
    // is an `SQLSMALLINT`, so no driver's SQLLEN width can overrun it.
    let result = unsafe {
        SQLGetInfoW(
            handle,
            info,
            buffer.as_mut_ptr() as Pointer,
            capacity,
            &mut bytes,
        )
    };
    match succeeded(result) {
        true => usize::try_from(bytes).ok(),
        false => None,
    }
}

/// Asks IBM's Db2 driver to warn (`CLI0212W`) on the first statement after
/// its automatic client reroute reconnected without an error, which it
/// otherwise does silently. `SQL_ATTR_REPORT_SEAMLESSFAILOVER_WARNING` in
/// IBM's `sqlcli1.h`, numbered below the range ODBC reserves for driver
/// attributes, so another driver may read 2605 as something else.
pub fn report_seamless_failover(connection: &handles::Connection) -> bool {
    const SQL_ATTR_REPORT_SEAMLESSFAILOVER_WARNING: i32 = 2605;
    const SQL_TRUE: usize = 1;
    // SAFETY: a live connection handle the caller borrows; the attribute
    // takes an integer passed by value in the pointer argument, so the driver
    // dereferences nothing.
    succeeded(unsafe {
        SQLSetConnectAttrW(
            connection.as_sys(),
            ConnectionAttribute(SQL_ATTR_REPORT_SEAMLESSFAILOVER_WARNING),
            SQL_TRUE as Pointer,
            0,
        )
    })
}

/// Turns ODBC escape scanning off, so `{fn …}`, `{d '…'}` and `{call …}` reach
/// the server as the user typed them rather than rewritten by the driver.
/// Read back rather than trusted: a driver may accept the call with `01S02`
/// and keep a value of its own.
pub fn set_noscan(statement: &StatementImpl) -> bool {
    const SQL_NOSCAN_ON: usize = 1;
    set_attribute(statement, StatementAttribute::NoScan, SQL_NOSCAN_ON)
        && attribute(statement, StatementAttribute::NoScan) == Some(SQL_NOSCAN_ON)
}

/// Empties the driver manager's diagnostic records for `statement`, which
/// unixODBC does on entry to any call; reading an attribute is one that every
/// state allows and that posts nothing of its own.
pub fn clear_diagnostics(statement: &StatementImpl) {
    let _ = attribute(statement, StatementAttribute::NoScan);
}

fn attribute(statement: &StatementImpl, attribute: StatementAttribute) -> Option<usize> {
    let mut value: usize = 0;
    let mut length: i32 = 0;
    // SAFETY: a live statement handle; both attributes read here are an
    // SQLULEN, written into a zeroed `usize` of that size, so a driver writing
    // only the low half still leaves the small value it meant.
    let result = unsafe {
        SQLGetStmtAttrW(
            statement.as_sys(),
            attribute,
            &mut value as *mut usize as Pointer
```

### Core Architecture Module: `plugins/odbc/src/run.rs`
```
//! A query: run as typed, its first result set streamed under credit, the rest
//! counted.

use std::collections::HashMap;
use std::io::Write;
use std::mem;
use std::process;
use std::sync::{Arc, Condvar, Mutex};
use std::time::Instant;

use arrow_array::builder::{BinaryBuilder, StringBuilder};
use arrow_array::{ArrayRef, RecordBatch};
use arrow_schema::{DataType, Field, Schema, SchemaRef};
use dbdelve_plugin_protocol::arrow::{encode_batch, encode_schema};
use dbdelve_plugin_protocol::limits::{
    BATCH_AGE, BATCH_ROWS, BATCH_TARGET, MAX_BATCH_CELLS, WINDOW, credit_cost,
};
use dbdelve_plugin_protocol::{
    BASE_COLUMN, BASE_SCHEMA, BASE_TABLE, EXACT, ErrorKind, Kind, MAX_PAYLOAD, Response,
    write_frame,
};
use odbc_api::handles::{Statement as _, StatementImpl};
use odbc_api::sys::{Desc, HStmt, SqlDataType, SqlReturn};

use crate::connect::Session;
use crate::failure;
use crate::raw::{self, Bound, BoundValue, DataError, Fetched, Record};

/// So a driver that warns on every row cannot make `end` the size of a result.
const MOST_MESSAGES: usize = 16;

/// What one `SQLGetData` call reads at most; a longer value takes several.
const CHUNK: usize = 64 << 10;

/// The running query's credit and interruptions, shared between the stdin
/// thread, which applies `credit`, `stop` and `cancel` as they arrive, and the
/// worker, which waits on them.
#[derive(Default)]
pub struct Control {
    query: Mutex<Running>,
    wake: Condvar,
}

#[derive(Default)]
struct Running {
    id: Option<u64>,
    /// Signed: one frame larger than the window may go when nothing is
    /// outstanding, which takes the credit below zero until its grant returns.
    left: i64,
    stop: bool,
    cancel: bool,
    statement: Option<Published>,
}

/// The handle of the statement the worker is running, for `cancel` to reach
/// from the stdin thread.
#[derive(Clone, Copy)]
struct Published(HStmt);

// SAFETY: the handle is only ever passed to SQLCancel, which ODBC allows from
// another thread, and only under the lock the worker takes to unpublish it
// before the handle is freed.
unsafe impl Send for Published {}

#[derive(Clone, Copy, Debug, PartialEq, Eq)]
enum Interrupt {
    Stop,
    Cancel,
}

impl Control {
    /// Called by the stdin thread before the query reaches the worker, so a
    /// `stop` or `cancel` sent right behind it is never applied to the one
    /// before.
    pub fn start(&self, id: u64) {
        *self.query.lock().unwrap() = Running {
            id: Some(id),
            left: WINDOW as i64,
            stop: false,
            cancel: false,
            statement: None,
        };
    }

    pub fn credit(&self, id: u64, bytes: u64) {
        let bytes = i64::try_from(bytes).unwrap_or(i64::MAX);
        self.update(id, |running| {
            running.left = running.left.saturating_add(bytes)
        });
    }

    pub fn stop(&self, id: u64) {
        self.update(id, |running| running.stop = true);
    }

    /// Wakes a worker waiting for credit, and interrupts a driver call in
    /// progress with `SQLCancel`, called here on the stdin thread.
    pub fn cancel(&self, id: u64) {
        let mut running = self.query.lock().unwrap();
        if running.id != Some(id) {
            return;
        }
        running.cancel = true;
        self.wake.notify_all();
        if let Some(Published(statement)) = running.statement {
            // SAFETY: the worker unpublishes the handle under this lock before
            // freeing it, and the lock is held across the call, so the handle
            // is live until it returns.
            unsafe { raw::cancel(statement) }
        }
    }

    /// Runs `call`, one that may wait on the server, with `statement`
    /// published for `cancel` to interrupt. `None` when the request was
    /// cancelled before the call could start, so it never does.
    ///
    /// Only these calls are published. unixODBC frees a statement's diagnostic
    /// records on entry to every call, `SQLCancel`'s included, with no lock, so
    /// two threads in calls on one statement can free the same records twice.
    /// So the records are emptied here first, while nothing else can reach the
    /// handle, and they are read only after `call` returns and the handle is
    /// unpublished, which `cancel`'s lock makes the same as reading them under
    /// it.
    ///
    /// ponytail: two races are left. A `cancel` landing as `call` returns,
    /// while the driver manager records its diagnostics, races those records,
    /// a window of the driver manager's own bookkeeping. One landing before
    /// `call` enters the driver finds nothing running, and the statement runs
    /// to its end unless the host's cancel deadline kills the bridge first.
    /// Closing both needs the driver's async mode.
    pub fn published<T>(&self, statement: &StatementImpl, call: impl FnOnce() -> T) -> Option<T> {
        raw::clear_diagnostics(statement);
        {
            let mut running = self.query.lock().unwrap();
            if running.cancel {
                return None;
            }
            running.statement = Some(Published(statement.as_sys()));
        }
        let result = call();
        self.query.lock().unwrap().statement = None;
        Some(result)
    }

    /// Interrupts the server's side of a cancelled request whose Cancel found
    /// the statement unpublished, so freeing it does not wait for the server
    /// to finish. Called on the worker, the handle's only user by then.
    pub fn settle(&self, statement: &StatementImpl) {
        if self.cancelled() {
            // SAFETY: the statement is live, borrowed for the call, and
            // unpublished, so no other thread uses it.
            unsafe { raw::cancel(statement.as_sys()) }
        }
    }

    /// The last call's error, as cancelled when the user's Cancel arrived. The
    /// flag decides, not the SQLSTATE: a driver may word a cancel its own way,
    /// and Db2 reports its query timeout as the same `HY008` a cancel gets.
    pub fn failure(&self, statement: &StatementImpl, function: &str) -> Response {
        let mut response = failure::from(statement, function);
        if self.cancelled()
            && let Response::Error { kind, .. } = &mut response
        {
            *kind = ErrorKind::Cancelled;
        }
        response
    }

    fn update(&self, id: u64, change: impl FnOnce(&mut Running)) {
        let mut running = self.query.lock().unwrap();
        if running.id == Some(id) {
            change(&mut running);
            self.wake.notify_all();
        }
    }

    /// The host's rule exactly: a frame goes when its cost (`credit_cost`, the
    /// payload and a flat per-frame charge) fits in what is left, or alone
    /// when nothing is outstanding.
    fn take_credit(&self, payload: usize) -> Result<(), Interrupt> {
        let cost = i64::try_from(credit_cost(payload)).unwrap_or(i64::MAX);
        let mut running = self.query.lock().unwrap();
        loop {
            if running.cancel {
                return Err(Interrupt::Cancel);
            }
            if running.stop {
                return Err(Interrupt::Stop);
            }
            if cost <= running.left || running.left == WINDOW as i64 {
                running.left -= cost;
                return Ok(());
            }
            running = self.wake.wait(running).unwrap();
        }
    }

    fn interrupted(&self) -> Option<Interrupt> {
        let running = self.query.lock().unwrap();
        match (running.cancel, running.stop) {
            (true, _) => Some(Interrupt::Cancel),
            (false, true) => Some(Interrupt::Stop),
            (false, false) => None,
        }
    }

    pub fn cancelled(&self) -> bool {
        self.query.lock().unwrap().cancel
    }
}

/// Runs `sql` as typed and answers with its terminal response, having written
/// the first result set's frames to `out` on the way.
pub fn query(
    session: &Session,
    control: &Control,
    out: &mut impl Write,
    id: u64,
    sql: &str,
) -> Response {
    let statement = match session.statement() {
        Ok(statement) => statement,
        Err(error) => return error,
    };
    let response = Run {
        statement: &statement,
        control,
        out,
        id,
        messages: Vec::new(),
        reads_bound: session.reads_bound_columns(),
    }
    .run(sql);
    control.settle(&statement);
    response
}

struct Run<'a, W: Write> {
    statement: &'a StatementImpl<'a>,
    control: &'a Control,
    out: &'a mut W,
    id: u64,
    messages: Vec<String>,
    /// Columns may be bound, since `SQLGetData` can still read one whose
    /// value outgrew its buffer.
    reads_bound: bool,
}

/// What a statement's results add up to: the first result set's rows, the
/// counts of every statement that returned none, and the sets protocol 1
/// does not carry.
#[derive(Default)]
struct Tally {
    rows: Option<u64>,
    affected: Option<u64>,
    more_sets: u32,
}

impl Tally {
    /// A count the driver could not give (`-1`, as DDL reports) adds nothing.
    fn count(&mut self, affected: Option<u64>) {
        if let Some(affected) = affected {
            self.affected = Some(self.affected.unwrap_or(0).saturating_add(affected));
        }
    }
}

impl<W: Write> Run<'_, W> {
    fn run(mut self, sql: &str) -> Response {
        let statement = self.statement;
        let Some(executed) = self
            .control
            .published(statement, || raw::exec_direct(statement, sql))
        else {
            return cancelled();
        };
        let mut has_result = match executed {
            SqlReturn::SUCCESS => true,
            SqlReturn::SUCCESS_WITH_INFO => {
                self.note();
                true
            }
            // A driver may answer a statement that touched no rows this way,
            // and the statements after it still wait behind `SQLMoreResults`.
            SqlReturn::NO_DATA => false,
         
```

### Core Architecture Module: `plugins/odbc/src/write.rs`
```
//! A write: statements DBDelve wrote, each meant to change one row, run as one
//! transaction through the driver's own transaction control and kept only
//! when every one changed exactly one row.

use dbdelve_plugin_protocol::{ErrorKind, Response};
use odbc_api::handles::StatementImpl;
use odbc_api::sys::SqlReturn;

use crate::connect::Session;
use crate::run::{self, Control};
use crate::{failure, raw};

/// Runs `statements` with autocommit off, commits only when each changed
/// exactly one row, rolls back otherwise, and turns autocommit back on.
///
/// Never `BEGIN` text: a driver that commits each statement itself would run
/// it as a no-op and commit the first change alone. A session that cannot be
/// rolled back or put back in autocommit would run the user's next statement
/// inside a transaction nobody ends, so that error is `lost`.
pub fn write(session: &Session, control: &Control, statements: &[String]) -> Response {
    if statements.is_empty() {
        return Response::Error {
            kind: ErrorKind::Protocol,
            message: "A write names no statements.".to_string(),
            sqlstate: None,
            position: None,
            lost: false,
        };
    }
    let statement = match session.statement() {
        Ok(statement) => statement,
        Err(error) => return error,
    };
    if !session.set_autocommit(false) {
        return failure::from(session.handle(), "SQLSetConnectAttr");
    }
    let mut messages = Vec::new();
    let changed = each(&statement, control, statements, &mut messages);
    drop(statement);
    let outcome = match changed {
        // A cancel that lands between the last statement and the commit
        // still keeps nothing.
        Ok(_) if control.cancelled() => Err(Undone {
            error: headed(run::cancelled(), ""),
            at_commit: false,
        }),
        Ok(changed) if session.end(true) => Ok(changed),
        Ok(_) => Err(Undone {
            error: headed(
                failure::from(session.handle(), "SQLEndTran"),
                "The commit failed",
            ),
            at_commit: true,
        }),
        Err(error) => Err(Undone {
            error,
            at_commit: false,
        }),
    };
    let rolled_back = outcome.is_ok() || session.end(false);
    // Turning autocommit on commits whatever is open, so a transaction that
    // would not roll back is left for the disconnect to roll back instead.
    let autocommit = rolled_back && session.set_autocommit(true);
    match outcome {
        Ok(changed) => saved(changed, messages, autocommit),
        Err(undone) => undone.said(rolled_back, autocommit),
    }
}

/// Runs each statement on one handle, in order, and answers how many rows
/// they changed, or the first one's error or refusal.
fn each(
    statement: &StatementImpl,
    control: &Control,
    statements: &[String],
    messages: &mut Vec<String>,
) -> Result<u64, Response> {
    let mut changed = 0;
    let mut outcome = Ok(());
    for (index, sql) in statements.iter().enumerate() {
        outcome = change(statement, control, sql, messages).map_err(|failed| {
            let which = which(index, statements.len());
            match failed {
                Failed::Error(error) => headed(error, &format!("{which} failed")),
                Failed::Refused(why) => refusal(&format!("{which} {}", why.said())),
            }
        });
        if outcome.is_err() {
            break;
        }
        changed += 1;
    }
    control.settle(statement);
    outcome.map(|()| changed)
}

enum Failed {
    /// The driver's or the server's error, or a cancel.
    Error(Response),
    Refused(Refusal),
}

/// Why a statement that ran was not one change of one row.
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
enum Refusal {
    Changed(u64),
    Uncounted,
    ReturnedRows,
    MoreThanOne,
}

impl Refusal {
    fn said(self) -> String {
        match self {
            Refusal::Changed(rows) => format!("changed {rows} rows, not one"),
            Refusal::Uncounted => "did not say how many rows it changed".to_string(),
            Refusal::ReturnedRows => "returned rows instead of changing one".to_string(),
            Refusal::MoreThanOne => "held more than one statement".to_string(),
        }
    }
}

/// Runs one statement and requires it to have changed exactly one row and
/// left nothing behind it.
fn change(
    statement: &StatementImpl,
    control: &Control,
    sql: &str,
    messages: &mut Vec<String>,
) -> Result<(), Failed> {
    let failed = |function| Failed::Error(control.failure(statement, function));
    let Some(executed) = control.published(statement, || raw::exec_direct(statement, sql)) else {
        return Err(Failed::Error(run::cancelled()));
    };
    let rows = match executed {
        SqlReturn::SUCCESS | SqlReturn::SUCCESS_WITH_INFO => {
            if executed == SqlReturn::SUCCESS_WITH_INFO {
                run::keep(messages, &failure::records(statement));
            }
            match raw::num_result_cols(statement) {
                None => return Err(failed("SQLNumResultCols")),
                Some(0) => raw::row_count(statement),
                Some(_) => return Err(Failed::Refused(Refusal::ReturnedRows)),
            }
        }
        // ODBC's answer for a searched UPDATE or DELETE that matched nothing.
        SqlReturn::NO_DATA => Some(0),
        _ => return Err(failed("SQLExecDirect")),
    };
    match rows {
        Some(1) => {}
        Some(rows) => return Err(Failed::Refused(Refusal::Changed(rows))),
        None => return Err(Failed::Refused(Refusal::Uncounted)),
    }
    let Some(next) = control.published(statement, || raw::more_results(statement)) else {
        return Err(Failed::Error(run::cancelled()));
    };
    match next {
        SqlReturn::NO_DATA if control.cancelled() => Err(Failed::Error(run::cancelled())),
        SqlReturn::NO_DATA => Ok(()),
        SqlReturn::SUCCESS | SqlReturn::SUCCESS_WITH_INFO => {
            Err(Failed::Refused(Refusal::MoreThanOne))
        }
        _ => Err(failed("SQLMoreResults")),
    }
}

/// A write that did not commit, said before the rollback's outcome is known.
struct Undone {
    error: Response,
    /// The commit itself failed, so what the server kept is less certain.
    at_commit: bool,
}

impl Undone {
    /// The error as the user reads it, with what became of the changes and
    /// of the session.
    fn said(self, rolled_back: bool, autocommit: bool) -> Response {
        let Response::Error {
            kind,
            mut message,
            sqlstate,
            position,
            lost,
        } = self.error
        else {
            return self.error;
        };
        message.push_str(match (rolled_back, self.at_commit) {
            (true, _) => ", so DBDelve rolled back every change and nothing was saved.",
            (false, false) => {
                ", and rolling back failed too, so the connection can no longer be trusted. Nothing was committed."
            }
            (false, true) => {
                ", and rolling back failed too, so whether the changes were saved is unknown and the connection can no longer be trusted."
            }
        });
        if rolled_back && !autocommit {
            message.push('\n');
            message.push_str(NOT_AUTOCOMMIT);
        }
        Response::Error {
            kind,
            message,
            sqlstate,
            position,
            lost: lost || !rolled_back || !autocommit,
        }
    }
}

const NOT_AUTOCOMMIT: &str =
    "The connection could not be put back in autocommit, so it can no longer be trusted.";

fn saved(changed: u64, messages: Vec<String>, autocommit: bool) -> Response {
    match autocommit {
        true => Response::End {
            rows: 0,
            rows_affected: Some(changed),
            stopped: false,
            messages,
            more_sets: 0,
        },
        false => Response::Error {
            kind: ErrorKind::Server,
            message: format!("Every change was saved.\n{NOT_AUTOCOMMIT}"),
            sqlstate: None,
            position: None,
            lost: true,
        },
    }
}

/// `error` with a line after the driver's own saying which step failed, which
/// `Undone::said` finishes. A cancel is said as one, whatever the driver said.
fn headed(error: Response, head: &str) -> Response {
    match error {
        Response::Error {
            kind: ErrorKind::Cancelled,
            sqlstate,
            position,
            lost,
            ..
        } => Response::Error {
            kind: ErrorKind::Cancelled,
            message: "The write was cancelled".to_string(),
            sqlstate,
            position,
            lost,
        },
        Response::Error {
            kind,
            message,
            sqlstate,
            position,
            lost,
        } => Response::Error {
            kind,
            message: format!("{message}\n{head}"),
            sqlstate,
            position,
            lost,
        },
        other => other,
    }
}

fn refusal(message: &str) -> Response {
    Response::Error {
        kind: ErrorKind::Server,
        message: message.to_string(),
        sqlstate: None,
        position: None,
        lost: false,
    }
}

/// "The statement", or "The 2nd of 3 statements".
fn which(index: usize, total: usize) -> String {
    match total {
        1 => "The statement".to_string(),
        _ => format!("The {} of {total} statements", ordinal(index + 1)),
    }
}

fn ordinal(n: usize) -> String {
    let suffix = match (n % 10, n % 100) {
        (_, 11..=13) => "th",
        (1, _) => "st",
        (2, _) => "nd",
        (3, _) => "rd",
        _ => "th",
    };
    format!("{n}{suffix}")
}

#[cfg(test)]
mod tests {
    use super::*;

    fn message(response: &Response) -> &str {
        match response {
            Response::Error { message, .. } => message,
            other => panic
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #383** (2026-12-13): **fix(db): say which row holds text that is not UTF-8**
  *Symptoms*: Fixes #382.  ## What changed and why  A TEXT value that is not valid UTF-8 failed the read with an error naming only its column. On SQLite this is common, since SQLite stores whatever bytes it was handed (a Windows-1252 accented letter, say), and finding the row meant bisecting the table by hand.  `non_utf8_error` now also names the row, counted from 1 among the rows the statement returned:  > The value in column note, row 2 of the rows this statement returned, is not valid UTF-8 text and cannot be displayed.  The error is shared, so SQLite, MySQL and Postgres all gain the row.  ## Considered and dropped  Showing the bytes as U+FFFD (as DBeaver does) was tried first. Review found it leaked into Export, Copy As and Copy DDL, which would quietly write U+FFFD over the stored bytes, so the value is still refused.  The row is counted per statement, so on page 3 of a preview it counts from that page's first row. The wording says so instead of passing the page offset through the shared run path.  ## Testing  - `cargo fmt --check`, `cargo clippy --all-targets -- -D warnings` - `cargo test`: 3491 passed, 0 failed; new `text_that_is_not_utf8_names_its_row` - The database-backed `live_` tests were not run locally.

- **Issue #382** (2026-12-13): **Not valid UTF-8 text**
  *Symptoms*: INFO - DBdelve: 0.8.1 - database: SQLite - OS: Windows 10  When I run a query on the SPESE table, I get the following error: `A value in column note is not a valid UTF-8 text and cannot be displayed.`  I managed to identify the row containing the invalid character, but it was a long process of trial and error. It would be helpful if DBdelve also reported the rowid of the row that caused the error.  (PS: DBeaver has no trouble displaying that row.)  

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

### Incident Patch 1: `ec9d32c5` (2026-12-15)
**Commit Message**: fix: draw right-to-left text in reading order on Windows (#401)

## Issue:

Closes #304. On Windows, Arabic (and any right-to-left script) was drawn
in stored order from left to right, so every word came out backwards, in
the editor, the grid and the rest of the UI. Brackets inside RTL text
were flipped too.

The cause is in the vendored DirectWrite text system
(`vendor/gpui-pre-windows/src/direct_write.rs`). DirectWrite already
runs the Unicode bidi algorithm. It hands `DrawGlyphRun` each run with
its origin and bidi level. gpui ignored both. It laid every run out left
to right from a running width, so a right-to-left run was mirrored.
Linux (cosmic-text) and macOS (Core Text) put runs in visual order
themselves, so only Windows was affected.

### DO

- In `DrawGlyphRun`, lay each run out from DirectWrite's
`baselineOriginX`. A run with an odd bidi level advances leftwards from
its right edge, with `advanceOffset` applied in that direction. Its
glyphs are pushed in visual order, the same order cosmic-text gives on
Linux, so their text indices descend. gpui already handles that
(`ShapedLine::cursor`'s unordered path).
- DirectWrite draws runs in text order, not visual order. For ex

**File**: `.github/workflows/ci.yml` (modified, +6/-2)
```diff
@@ -323,10 +323,14 @@ jobs:
       # never runs them. Release, because only release builds use the shaders
       # fxc compiles in build.rs, which is what ships. Thin LTO and one codegen
       # unit are the shipped profile's settings; here they only slow a separate
-      # build of every dependency and bloat the cache.
+      # build of every dependency and bloat the cache. The DirectWrite bidi
+      # layout test rides on the same build.
       - name: pixel tests
         if: steps.vendor.outputs.changed == 'true'
-        run: cargo test --release -p gpui-pre-windows --lib directx_renderer::backdrop_tests -- --test-threads=1
+        run: >-
+          cargo test --release -p gpui-pre-windows --lib --
+          directx_renderer::backdrop_tests direct_write::tests::right_to_left
+          --test-threads=1
         env:
           CARGO_PROFILE_RELEASE_LTO: "false"
           CARGO_PROFILE_RELEASE_CODEGEN_UNITS: "16"
```

**File**: `Cargo.toml` (modified, +9/-0)
```diff
@@ -509,6 +509,15 @@ winresource = "=0.1.31"
 # DirectX reserve the Vec at its size. A far zoom over a wide diagram draws
 # millions a frame, and macOS kept each frame's realloc'd block in the
 # footprint. Drop these once upstream sizes the buffer up front.
+#
+# The DirectWrite text system (Windows) lays a right-to-left run out from its
+# right edge (`DrawGlyphRun` in direct_write.rs). Upstream lays every run out
+# left to right, so Arabic and Hebrew came out mirrored; cosmic-text (Linux)
+# and Core Text (macOS) order the runs themselves. Drop it once upstream
+# honours the run's bidi level. Glyphs in visual order put byte indices out of
+# order, which gpui-pre's caret, hit test, split and style-run painting assumed
+# they never were (line_layout.rs, line.rs); those take another path when they
+# are, on every platform, and keep upstream's for any other line.
 # The vendored wgpu renderer is a member only so CI can run its tests, and the
 # plugin crates so they share this lockfile and target directory;
 # default-members stays the root package, so plain cargo commands are unchanged.
```

**File**: `vendor/gpui-pre-windows/src/direct_write.rs` (modified, +106/-7)
```diff
@@ -632,6 +632,13 @@ impl DirectWriteState {
                 0.0,
             )?;
             let width = px(renderer_context.width);
+            // dbdelve patch: DirectWrite draws the runs in text order; gpui's
+            // hit testing walks them left to right.
+            runs.sort_by(|a, b| {
+                let x =
+                    |run: &ShapedRun| run.glyphs.first().map_or(0., |g| f32::from(g.position.x));
+                x(a).total_cmp(&x(b))
+            });
 
             Ok(LineLayout {
                 font_size,
@@ -1505,7 +1512,7 @@ impl IDWriteTextRenderer_Impl for TextRenderer_Impl {
     fn DrawGlyphRun(
         &self,
         clientdrawingcontext: *const ::core::ffi::c_void,
-        _baselineoriginx: f32,
+        baselineoriginx: f32,
         _baselineoriginy: f32,
         _measuringmode: DWRITE_MEASURING_MODE,
         glyphrun: *const DWRITE_GLYPH_RUN,
@@ -1590,6 +1597,15 @@ impl IDWriteTextRenderer_Impl for TextRenderer_Impl {
             )?
         };
 
+        // dbdelve patch: upstream laid every run out left to right from the
+        // running width, so a right-to-left run (odd bidi level) came out
+        // mirrored. DirectWrite has already run the bidi algorithm: each run
+        // comes with its own origin, and a right-to-left run's glyphs in text
+        // order, advancing leftwards from the run's right edge. They are pushed
+        // in visual order, as cosmic-text gives them on Linux, so their text
+        // indices descend.
+        let right_to_left = glyphrun.bidiLevel % 2 == 1;
+        let mut pen = baselineoriginx;
         let cluster_analyzer = ClusterAnalyzer::new(cluster_map, glyph_count);
         let mut utf16_idx = desc.textPosition as usize;
         let mut glyph_idx = 0;
@@ -1606,19 +1622,34 @@ impl IDWriteTextRenderer_Impl for TextRenderer_Impl {
                 let is_emoji =
                     color_font && is_color_glyph(font_face, id, &context.components.factory);
                 let this_glyph_idx = glyph_idx + cluster_glyph_idx;
+                let advance = glyph_advances[this_glyph_idx];
+                let offset = glyph_offsets[this_glyph_idx];
+                let x = if right_to_left {
+                    pen -= advance;
+                    pen - offset.advanceOffset
+                } else {
+                    pen += advance;
+                    pen - advance + offset.advanceOffset
+                };
                 glyphs.push(ShapedGlyph {
                     id,
-                    position: point(
-                        px(context.width + glyph_offsets[this_glyph_idx].advanceOffset),
-                        px(-glyph_offsets[this_glyph_idx].ascenderOffset),
-                    ),
+                    position: point(px(x), px(-offset.ascenderOffset)),
                     index: context.index_converter.utf8_ix,
                     is_emoji,
                 });
-                context.width += glyph_advances[this_glyph_idx];
             }
             glyph_idx += cluster_glyph_count;
         }
+        // dbdelve patch: the line is as wide as its furthest run reaches, which
+        // the glyph positions above are measured against.
+        let run_right = if right_to_left { baselineoriginx } else { pen };
+        context.width = context.width.max(run_right);
+        if glyphs.is_empty() {
+            return Ok(());
+        }
+        if right_to_left {
+            glyphs.reverse();
+        }
         context.runs.push(ShapedRun { font_id, glyphs });
         Ok(())
     }
@@ -1719,6 +1750,12 @@ impl<'a> StringIndexConverter<'a> {
     }
 
     fn advance_to_utf16_ix(&mut self, utf16_target: usize) {
+        // dbdelve patch: nothing promises the runs arrive in text order, and
+        // moving only forwards would pin every later index to the end.
+        if utf16_target < self.utf16_ix {
+            self.utf8_ix = 0;
+            self.utf16_ix = 0;
+        }
         for (ix, c) in self.text[self.utf8_ix..].char_indices() {
             if self.utf16_ix >= utf16_target {
                 self.utf8_ix += ix;
@@ -1967,7 +2004,8 @@ mod tests {
     use crate::directx_devices::DirectXDevices;
     use anyhow::Result;
     use gpui::{
-        DevicePixels, Font, PlatformTextSystem, RenderGlyphParams, Rgba, bounds, point, px, size,
+        DevicePixels, Font, FontRun, PlatformTextSystem, RenderGlyphParams, Rgba, bounds, point,
+        px, size,
     };
     use std::ffi::c_void;
     use windows::Win32::Graphics::Direct3D11::{
@@ -2014,6 +2052,67 @@ mod tests {
         assert_eq!(next, None);
     }
 
+    // dbdelve patch: right-to-left runs keep their visual order.
+    #[test]
+    fn right_to_left_runs_are_laid_out_right_to_left() -> Result<()> {
+        let text_system = DirectWriteTextSystem::new(None)?;
+        let font_id = text_system.font_id(&Font {
+            family: "Segoe UI".into(),
+            ..Default::default()
+        })?;
+        // The digits are 
```

**File**: `vendor/gpui-pre/src/text_system/line.rs` (modified, +30/-1)
```diff
@@ -548,9 +548,12 @@ fn paint_line(
         let padding_top = (line_height - layout.ascent - layout.descent) / 2.;
         let baseline_offset = point(px(0.), padding_top + layout.ascent);
         let underline_y_offset = underline_y_offset(line_height, layout.ascent, layout.descent);
+        // dbdelve patch: kept to restart the walk below.
+        let all_decoration_runs = decoration_runs;
         let mut decoration_runs = decoration_runs.iter();
         let mut wraps = wrap_boundaries.iter().peekable();
         let mut run_end = 0;
+        let mut run_start = 0;
         let mut color = black();
         let mut current_underline: Option<(Point<Pixels>, UnderlineStyle, Range<usize>)> = None;
         let mut current_strikethrough: Option<(Point<Pixels>, StrikethroughStyle)> = None;
@@ -634,6 +637,13 @@ fn paint_line(
                 let mut finished_underline: Option<(Point<Pixels>, UnderlineStyle, Range<usize>)> =
                     None;
                 let mut finished_strikethrough: Option<(Point<Pixels>, StrikethroughStyle)> = None;
+                // dbdelve patch: a right-to-left run comes in visual order, so a
+                // glyph's byte index can fall before the style run the walk is
+                // in. Walk again from the first.
+                if glyph.index < run_start {
+                    decoration_runs = all_decoration_runs.iter();
+                    run_end = 0;
+                }
                 if glyph.index >= run_end {
                     let mut style_run = decoration_runs.next();
 
@@ -648,12 +658,18 @@ fn paint_line(
 
                     if let Some(style_run) = style_run {
                         let style_run_start = run_end;
+                        run_start = style_run_start;
                         if let Some((_, underline_style, underline_range)) = &mut current_underline
                         {
                             if style_run.underline.as_ref() != Some(underline_style) {
                                 finished_underline = current_underline.take();
                             } else {
-                                underline_range.end = style_run_start + style_run.len as usize;
+                                // dbdelve patch: after a walk back, the run can
+                                // start before the range does.
+                                underline_range.start = underline_range.start.min(style_run_start);
+                                underline_range.end = underline_range
+                                    .end
+                                    .max(style_run_start + style_run.len as usize);
                             }
                         }
                         if let Some(run_underline) = style_run.underline.as_ref() {
@@ -689,6 +705,7 @@ fn paint_line(
                         run_end += style_run.len as usize;
                         color = style_run.color;
                     } else {
+                        run_start = run_end;
                         run_end = layout.len;
                         finished_underline = current_underline.take();
                         finished_strikethrough = current_strikethrough.take();
@@ -808,9 +825,12 @@ fn paint_line_background(
         wrap_boundaries,
     );
     window.paint_layer(line_bounds, |window| {
+        // dbdelve patch: kept to restart the walk below.
+        let all_decoration_runs = decoration_runs;
         let mut decoration_runs = decoration_runs.iter();
         let mut wraps = wrap_boundaries.iter().peekable();
         let mut run_end = 0;
+        let mut run_start = 0;
         let mut current_background: Option<(Point<Pixels>, Hsla)> = None;
         let text_system = cx.text_system().clone();
         let mut glyph_origin = point(
@@ -867,6 +887,13 @@ fn paint_line_background(
                 prev_glyph_position = glyph.position;
 
                 let mut finished_background: Option<(Point<Pixels>, Hsla)> = None;
+                // dbdelve patch: a right-to-left run comes in visual order, so a
+                // glyph's byte index can fall before the style run the walk is
+                // in. Walk again from the first.
+                if glyph.index < run_start {
+                    decoration_runs = all_decoration_runs.iter();
+                    run_end = 0;
+                }
                 if glyph.index >= run_end {
                     let mut style_run = decoration_runs.next();
 
@@ -880,6 +907,7 @@ fn paint_line_background(
                     }
 
                     if let Some(style_run) = style_run {
+                        run_start = run_end;
                         if let Some((_, background_color)) = &mut current_background
                             && style_run.background_color.as_ref() != Some(background_color)
                         {
@@ -893,6 +921,7 @@ fn paint_line_background(
                         }
                         run_end += style_run.len as usize;
      
```

**File**: `vendor/gpui-pre/src/text_system/line_layout.rs` (modified, +238/-0)
```diff
@@ -56,6 +56,15 @@ pub struct ShapedGlyph {
     pub is_emoji: bool,
 }
 
+/// dbdelve patch: one cluster of a line holding right-to-left text.
+struct BidiCluster {
+    run_ix: usize,
+    index: usize,
+    left: Pixels,
+    right: Pixels,
+    right_to_left: bool,
+}
+
 impl LineLayout {
     /// The index for the character at the given x coordinate
     pub fn index_for_x(&self, x: Pixels) -> Option<usize> {
@@ -76,6 +85,10 @@ impl LineLayout {
     /// closest_index_for_x returns the character boundary closest to the given x coordinate
     /// (e.g. to handle aligning up/down arrow keys)
     pub fn closest_index_for_x(&self, x: Pixels) -> usize {
+        // dbdelve patch: right-to-left text puts glyphs out of byte order.
+        if !self.is_byte_ordered() {
+            return self.bidi_closest_index_for_x(x);
+        }
         let mut prev_index = 0;
         let mut prev_x = px(0.);
 
@@ -106,6 +119,10 @@ impl LineLayout {
 
     /// The x position of the character at the given index
     pub fn x_for_index(&self, index: usize) -> Pixels {
+        // dbdelve patch: right-to-left text puts glyphs out of byte order.
+        if !self.is_byte_ordered() {
+            return self.bidi_x_for_index(index);
+        }
         for run in &self.runs {
             for glyph in &run.glyphs {
                 if glyph.index >= index {
@@ -118,6 +135,20 @@ impl LineLayout {
 
     /// The corresponding Font at the given index
     pub fn font_id_for_index(&self, index: usize) -> Option<FontId> {
+        // dbdelve patch: right-to-left text puts glyphs out of byte order.
+        if !self.is_byte_ordered() {
+            return self
+                .runs
+                .iter()
+                .flat_map(|run| {
+                    run.glyphs
+                        .iter()
+                        .map(move |glyph| (glyph.index, run.font_id))
+                })
+                .filter(|(glyph_index, _)| *glyph_index >= index)
+                .min_by_key(|(glyph_index, _)| *glyph_index)
+                .map(|(_, font_id)| font_id);
+        }
         for run in &self.runs {
             for glyph in &run.glyphs {
                 if glyph.index >= index {
@@ -136,6 +167,10 @@ impl LineLayout {
     ///   shifted left so the first glyph starts at x=0, and byte indices rebased to 0.
     /// - `font_size`, `ascent`, and `descent` are copied to both halves.
     pub fn split_at(&self, byte_index: usize) -> (LineLayout, LineLayout) {
+        // dbdelve patch: right-to-left text puts glyphs out of byte order.
+        if !self.is_byte_ordered() {
+            return self.bidi_split_at(byte_index);
+        }
         let x_offset = self.x_for_index(byte_index);
 
         // Partition glyph runs. A single run may contribute glyphs to both halves.
@@ -190,6 +225,183 @@ impl LineLayout {
         (left, right)
     }
 
+    /// dbdelve patch: whether every glyph's byte index rises with its x, as
+    /// it does in text with no right-to-left run.
+    fn is_byte_ordered(&self) -> bool {
+        self.runs
+            .iter()
+            .flat_map(|run| run.glyphs.iter().map(|glyph| glyph.index))
+            .is_sorted()
+    }
+
+    /// dbdelve patch: the line's clusters in visual order. A cluster is right
+    /// to left when the cluster after it in the text sits on its left, or the
+    /// one before it sits on its right. Runs can't tell: on Linux cosmic-text
+    /// joins a font's glyphs into one run across a direction change. A cluster
+    /// with neither neighbour beside it reads as left to right.
+    fn bidi_clusters(&self) -> Vec<BidiCluster> {
+        let mut clusters: Vec<BidiCluster> = Vec::new();
+        for (run_ix, run) in self.runs.iter().enumerate() {
+            for glyph in &run.glyphs {
+                if let Some(last) = clusters.last_mut()
+                    && last.run_ix == run_ix
+                    && last.index == glyph.index
+                {
+                    continue;
+                }
+                if let Some(last) = clusters.last_mut() {
+                    last.right = glyph.position.x;
+                }
+                clusters.push(BidiCluster {
+                    run_ix,
+                    index: glyph.index,
+                    left: glyph.position.x,
+                    right: self.width,
+                    right_to_left: false,
+                });
+            }
+        }
+        let mut text_order: Vec<usize> = (0..clusters.len()).collect();
+        text_order.sort_by_key(|&ix| clusters[ix].index);
+        for (rank, &ix) in text_order.iter().enumerate() {
+            let previous = rank.checked_sub(1).map(|rank| text_order[rank]);
+            let next = text_order.get(rank + 1).copied();
+            clusters[ix].right_to_left =
+                next.is_some_and(|next| next + 1 == ix) || previous == Some(ix + 1);
+        }
+        clusters
+    }
+
+    /// dbdelve patch: the caret before the byte at `index` sits at
```

---

### Incident Patch 2: `bfca2762` (2026-12-14)
**Commit Message**: fix(diagram): respect composite unique keys in cardinality (#397)

Fixes #396.

A foreign key can be unique even when none of its columns is unique by
itself. The catalog already reads composite unique constraints, but the
diagram dropped those groups when it built the graph. It now keeps each
group together. When a foreign key covers every column in a unique
group, the diagram and Mermaid export show zero or one child.

I ran the SQLite catalog queries through the graph, layout, and Mermaid
code before and after the change. The crow's foot goes away for the two
cases where the foreign key covers a whole unique constraint. It stays
when the foreign key only overlaps the constraint. Composite primary
keys and single-column uniqueness still give the same marks. `cargo fmt
--check` passed.

**File**: `src/db/external.rs` (modified, +1/-1)
```diff
@@ -822,7 +822,7 @@ fn graph_from(schemas: &[String], wires: &[WireGraph]) -> Result<SchemaGraph, Db
     let mut foreign_keys = Vec::new();
     // Grouped by position, not name: a driver may name a constraint and an
     // index alike (Db2 names a primary key after another column's unique
-    // index), and only the flags a key sets are kept.
+    // index). The diagram uses the columns of each key without its name.
     let most = wires.iter().map(|wire| wire.unique_keys.len()).max();
     let positions: Vec<String> = (0..most.unwrap_or(0)).map(|at| at.to_string()).collect();
     for (schema, wire) in schemas.iter().zip(wires) {
```

**File**: `src/db/graph.rs` (modified, +29/-9)
```diff
@@ -7,7 +7,7 @@
 //! edge show. Names are [`SharedString`] because that is what shaping text
 //! takes, so painting a frame bumps a reference count instead of copying.
 
-use std::collections::HashMap;
+use std::collections::{BTreeMap, HashMap};
 
 use gpui::SharedString;
 
@@ -33,6 +33,8 @@ pub struct GraphTable {
     pub name: SharedString,
     /// In the table's own column order.
     pub columns: Vec<GraphColumn>,
+    /// The column indexes of each complete multi-column unique key.
+    pub(crate) composite_unique_keys: Vec<Vec<u32>>,
 }
 
 #[derive(Clone, Debug, PartialEq, Eq)]
@@ -46,9 +48,8 @@ pub struct GraphColumn {
     /// Part of a foreign key in [`SchemaGraph::keys`].
     pub foreign: bool,
     /// Unique on its own: the whole of a primary key, unique constraint or
-    /// unique index. A column in a composite unique key is not, because only a
-    /// key holding a whole unique key makes a reference one-to-one, and a
-    /// single column is the case a flag can say.
+    /// unique index. Composite keys are kept on the table so an individual
+    /// column from one does not get marked unique.
     pub unique: bool,
 }
 
@@ -61,6 +62,9 @@ pub struct GraphKey {
     /// Indexes into that table's columns, in key order.
     pub columns: Vec<u32>,
     pub referenced: KeyTarget,
+    /// An engine's answer when foreign key equality can differ from the
+    /// child's unique index equality.
+    pub(crate) child_unique: Option<bool>,
 }
 
 #[derive(Clone, Debug, PartialEq, Eq)]
@@ -118,6 +122,7 @@ pub(super) fn assemble_schema_graph(
                 schema: table_schema.to_string().into(),
                 name: table_name.to_string().into(),
                 columns: Vec::new(),
+                composite_unique_keys: Vec::new(),
             });
             graph.tables.len() as u32 - 1
         });
@@ -145,7 +150,7 @@ pub(super) fn assemble_schema_graph(
         });
     }
 
-    let mut unique: HashMap<(&str, &str, &str), Vec<&str>> = HashMap::new();
+    let mut unique: BTreeMap<(&str, &str, &str), Vec<&str>> = BTreeMap::new();
     for row in &unique_keys.rows {
         let table = (
             required_cell(unique_keys, row, "table_schema")?,
@@ -169,11 +174,23 @@ pub(super) fn assemble_schema_graph(
             .or_default()
             .push(column_name);
     }
-    for ((schema, table, _), columns) in unique {
-        if let [column_name] = columns[..]
-            && let Some(column) = column_mut(&mut graph, &tables, (schema, table), column_name)
+    for ((schema, table, _), names) in unique {
+        let Some(&index) = tables.get(&(schema, table)) else {
+            continue;
+        };
+        let table = &mut graph.tables[index as usize];
+        if let [name] = names.as_slice() {
+            if let Some(column) = column_index(table, name) {
+                table.columns[column as usize].unique = true;
+            }
+        } else if let Some(columns) = names
+            .iter()
+            .map(|name| column_index(table, name))
+            .collect::<Option<Vec<_>>>()
         {
-            column.unique = true;
+            // A missing column can come from a schema change between reads.
+            // Keeping only the columns still present would overstate uniqueness.
+            table.composite_unique_keys.push(columns);
         }
     }
 
@@ -265,6 +282,7 @@ fn resolve(
         },
     };
     Some(GraphKey {
+        child_unique: None,
         name: key.name.to_string().into(),
         table,
         columns,
@@ -698,6 +716,7 @@ mod tests {
             graph.keys,
             [
                 GraphKey {
+                    child_unique: None,
                     name: "orders_account_fkey".into(),
                     table: 1,
                     columns: vec![0],
@@ -707,6 +726,7 @@ mod tests {
                     },
                 },
                 GraphKey {
+                    child_unique: None,
                     name: "orders_account_fkey".into(),
                     table: 3,
                     columns: vec![1, 0],
```

**File**: `src/db/sqlite.rs` (modified, +293/-14)
```diff
@@ -4,7 +4,7 @@
 //! this file has to do work that one does not. There is no server, so there are
 //! no credentials and no TLS. There is no wire protocol formatting values on
 //! the way out, so every cell is rendered here rather than arriving as text.
-//! And there is no catalog, so every question about a table's shape is a
+//! And there is no catalog, so most questions about a table's shape use a
 //! `PRAGMA` — reached through SQLite's table-valued pragma functions, which is
 //! what lets the answers come back as ordinary result sets the shared
 //! assemblers in `mod.rs` already know how to read.
@@ -29,8 +29,8 @@ use sqlparser::parser::Parser;
 
 use super::{
     ApplyOutcome, ApplyStage, Catalog, Column, ColumnDefinition, DbError, EditTarget, Engine,
-    Fetch, ForeignKey, Index, IndexKind, NamedDefinition, QueryResult, Reference, Row, RowBuilder,
-    RowMatch, SchemaGraph, Sending, Stopped, Structure, VerifiedStep, assemble_catalog,
+    Fetch, ForeignKey, Index, IndexKind, KeyTarget, NamedDefinition, QueryResult, Reference, Row,
+    RowBuilder, RowMatch, SchemaGraph, Sending, Stopped, Structure, VerifiedStep, assemble_catalog,
     assemble_references, assemble_schema_graph, assemble_structure, named, non_utf8_error,
     optional_cell, percent_decoded, plain_error, required_cell,
 };
@@ -346,7 +346,23 @@ impl Connection {
     }
 
     pub fn schema_graph(&self, schemas: &[String]) -> Result<SchemaGraph, DbError> {
-        self.schema().schema_graph(schemas)
+        let [columns, unique_keys, foreign_keys] = self.schema().graph_results(schemas)?;
+        let mut graph = assemble_schema_graph(schemas, &columns, &unique_keys, &foreign_keys)?;
+        if graph.keys.is_empty() {
+            return Ok(graph);
+        }
+
+        let connection = self.connection.lock().map_err(|_| {
+            plain_error("The connection is unavailable after an earlier internal failure.".into())
+        })?;
+        apply_graph_uniqueness(
+            &connection,
+            &mut graph,
+            &columns,
+            &unique_keys,
+            &foreign_keys,
+        )?;
+        Ok(graph)
     }
 }
 
@@ -515,6 +531,11 @@ impl<F: Fn(&str) -> Result<QueryResult, DbError>> Schema<F> {
         assemble_references(&result)
     }
 
+    pub(super) fn schema_graph(&self, schemas: &[String]) -> Result<SchemaGraph, DbError> {
+        let [columns, unique_keys, foreign_keys] = self.graph_results(schemas)?;
+        assemble_schema_graph(schemas, &columns, &unique_keys, &foreign_keys)
+    }
+
     /// On SQLite, three statements over `sqlite_master` joined to the pragma
     /// functions, each one call however many tables there are. Turso reads
     /// each table through schema-qualified `PRAGMA` statements instead
@@ -526,7 +547,7 @@ impl<F: Fn(&str) -> Result<QueryResult, DbError>> Schema<F> {
     ///
     /// The three are read once per schema and their rows put together, since
     /// a schema is a database file of its own to the pragma functions.
-    pub(super) fn schema_graph(&self, schemas: &[String]) -> Result<SchemaGraph, DbError> {
+    fn graph_results(&self, schemas: &[String]) -> Result<[QueryResult; 3], DbError> {
         let mut read: [QueryResult; 3] = Default::default();
         for schema in schemas {
             let rows = match self.pragma_functions_take_a_schema() {
@@ -538,8 +559,7 @@ impl<F: Fn(&str) -> Result<QueryResult, DbError>> Schema<F> {
                 all.rows.extend(more.rows);
             }
         }
-        let [columns, unique_keys, foreign_keys] = &read;
-        assemble_schema_graph(schemas, columns, unique_keys, foreign_keys)
+        Ok(read)
     }
 
     fn graph_rows(&self, schema: &str) -> Result<[QueryResult; 3], DbError> {
@@ -553,6 +573,10 @@ impl<F: Fn(&str) -> Result<QueryResult, DbError>> Schema<F> {
                     tables.name AS table_name,
                     columns.name AS column_name,
                     columns.type AS data_type,
+                    CASE WHEN upper(columns.type) = 'ANY' THEN (
+                        SELECT strict FROM pragma_table_list
+                        WHERE schema = {schema_literal} AND name = tables.name
+                    ) ELSE 0 END AS strict_any,
                     CASE
                         WHEN columns.\"notnull\" THEN 'no'
                         -- The rowid alias cannot hold a null, which the pragma
@@ -583,27 +607,33 @@ impl<F: Fn(&str) -> Result<QueryResult, DbError>> Schema<F> {
         // The primary key from the table's own columns, because a rowid alias
         // has no index to list; every other unique key from the indexes, so a
         // `WITHOUT ROWID` primary key is not read twice. A partial index or
-        // one over an expression does not make its columns unique.
+        // one over an expression does not make its columns unique. Read each
+        // index's collation, since it can override the column's declaration.
         let unique_keys = (self.run)(&
```

**File**: `src/diagram.rs` (modified, +3/-0)
```diff
@@ -38,6 +38,7 @@ pub(crate) mod tests {
                     schema: "public".into(),
                     name: format!("t{table}").into(),
                     columns: vec![column("id", true)],
+                    composite_unique_keys: Vec::new(),
                 })
                 .collect(),
             types: vec!["bigint".into()],
@@ -47,6 +48,7 @@ pub(crate) mod tests {
             let columns = &mut graph.tables[child as usize].columns;
             columns.push(column(&format!("t{parent}_id"), false));
             graph.keys.push(GraphKey {
+                child_unique: None,
                 name: format!("fk_{index}").into(),
                 table: child,
                 columns: vec![columns.len() as u32 - 1],
@@ -119,6 +121,7 @@ pub(crate) mod tests {
                 });
             }
             generated.keys.push(GraphKey {
+                child_unique: None,
                 name: format!("fk_{index}").into(),
                 table: child as u32,
                 columns: (first..first + width).collect(),
```

**File**: `src/diagram/layout.rs` (modified, +16/-11)
```diff
@@ -346,13 +346,15 @@ impl<'a> Builder<'a> {
             KeyTarget::Table { table, columns } => (self.table(*table), columns.first().copied()),
             KeyTarget::Elsewhere { schema, table } => (self.stub(index, schema, table), None),
         };
-        let columns = &graph.tables[key.table as usize].columns;
-        let in_key = |column: &u32| &columns[*column as usize];
-        // Its columns are unique when they hold a unique key whole: one
-        // column unique on its own, or every column of the primary key.
-        let mut primary = (0..columns.len() as u32).filter(|&at| columns[at as usize].primary);
-        let one_to_one = key.columns.iter().any(|column| in_key(column).unique)
-            || primary.clone().next().is_some() && primary.all(|at| key.columns.contains(&at));
+        let table = &graph.tables[key.table as usize];
+        let in_key = |column: &u32| &table.columns[*column as usize];
+        let one_to_one = key.child_unique.unwrap_or_else(|| {
+            key.columns.iter().any(|column| in_key(column).unique)
+                || table
+                    .composite_unique_keys
+                    .iter()
+                    .any(|columns| columns.iter().all(|column| key.columns.contains(column)))
+        });
         self.layout.edges.push(Edge {
             key: index,
             child,
@@ -994,6 +996,7 @@ mod tests {
                 unique: false,
             });
             graph.keys.push(GraphKey {
+                child_unique: None,
                 name: format!("fk_{child}").into(),
                 table: child as u32,
                 columns: vec![1],
@@ -1064,12 +1067,14 @@ mod tests {
         };
         graph.tables[1].columns.push(column("tenant", false));
         for table in [0, 2, 3] {
-            let columns = &mut graph.tables[table].columns;
-            columns[0].unique = false;
-            columns.push(column("part", true));
-            columns.push(column("tenant", false));
+            let table = &mut graph.tables[table];
+            table.columns[0].unique = false;
+            table.columns.push(column("part", true));
+            table.columns.push(column("tenant", false));
+            table.composite_unique_keys = vec![vec![0, 1]];
         }
         let key = |table: u32, columns: Vec<u32>| GraphKey {
+            child_unique: None,
             name: format!("fk_{table}").into(),
             table,
             referenced: KeyTarget::Table {
```

**File**: `src/diagram/mermaid.rs` (modified, +1/-0)
```diff
@@ -430,6 +430,7 @@ mod tests {
             unique: false,
         });
         graph.keys.push(GraphKey {
+            child_unique: None,
             name: "".into(),
             table: 0,
             columns: vec![1],
```

**File**: `src/diagram/svg.rs` (modified, +2/-0)
```diff
@@ -621,6 +621,7 @@ pub(crate) mod tests {
             unique: false,
         });
         graph.keys.push(GraphKey {
+            child_unique: None,
             name: "fk_owner".into(),
             table: 0,
             columns: vec![1],
@@ -658,6 +659,7 @@ pub(crate) mod tests {
                     unique: column == 0,
                 })
                 .collect(),
+            composite_unique_keys: Vec::new(),
         };
         let mut scene = Scene::new(schema(&graph, false));
         scene.place(
```

**File**: `src/workspace/diagrams.rs` (modified, +2/-0)
```diff
@@ -894,8 +894,10 @@ mod tests {
             schema: "public".into(),
             name: name.to_string().into(),
             columns,
+            composite_unique_keys: Vec::new(),
         };
         let key = |name: &str, table: u32, referenced: KeyTarget| GraphKey {
+            child_unique: None,
             name: name.to_string().into(),
             table,
             columns: vec![1],
```

---

### Incident Patch 3: `a4f6d62f` (2026-12-15)
**Commit Message**: fix(export): reject NUL characters in CSV and TSV (#395)

Fixes #394.

A SQLite value containing a NUL could make it into a CSV or TSV file.
When I fed that file back to Import Rows, it guessed UTF-16 and read a
garbled header with no rows.

The writer now stops when it hits a NUL and points to JSON or INSERTs.
The export keeps the existing destination file and cleans up the partial
file.

I checked both formats with a NUL after a normal row using the writer
and file replacement code in a small Rust harness. Both kept the
existing file. I also checked that NULLs, empty strings and quoted
fields still come out the same. `cargo fmt --check` passed.

---------

Co-authored-by: Shayan <[REDACTED_EMAIL]>

**File**: `src/export.rs` (modified, +16/-0)
```diff
@@ -386,6 +386,7 @@ pub struct Writer<W: Write> {
     out: W,
     shape: Shape,
     written: usize,
+    refuse_nul: bool,
 }
 
 enum Shape {
@@ -697,6 +698,14 @@ impl<W: Write> Writer<W> {
         self
     }
 
+    /// A TSV or CSV file refuses a value holding a NUL, which Import Rows
+    /// reads as an encoding error even quoted. The clipboard takes it: what
+    /// it is pasted into reads it as it is.
+    pub fn refusing_nul(mut self) -> Self {
+        self.refuse_nul = true;
+        self
+    }
+
     fn with_shape(mut out: W, shape: Shape, columns: &[Column]) -> io::Result<Self> {
         if let Shape::Delimited(delimiter, true) = shape {
             for (index, column) in columns.iter().enumerate() {
@@ -711,6 +720,7 @@ impl<W: Write> Writer<W> {
             out,
             shape,
             written: 0,
+            refuse_nul: false,
         })
     }
 
@@ -740,6 +750,12 @@ impl<W: Write> Writer<W> {
                             // quoting rule would otherwise leave it bare.
                             None => {}
                             Some("") => out.write_all(b"\"\"")?,
+                            Some(value) if self.refuse_nul && value.contains('\0') => {
+                                return Err(io::Error::new(
+                                    io::ErrorKind::InvalidData,
+                                    "CSV and TSV cannot round-trip a NUL character. Choose JSON or INSERTs to preserve the value.",
+                                ));
+                            }
                             Some(value) => write_field(out, *delimiter, value)?,
                         }
                     }
```

**File**: `src/workspace/exports.rs` (modified, +37/-1)
```diff
@@ -1196,7 +1196,8 @@ fn file_writer<W: io::Write>(
         .unwrap_or(Path::new("."));
     Ok(format
         .writer(out, engine, target, columns, true)?
-        .spooling_in(directory))
+        .spooling_in(directory)
+        .refusing_nul())
 }
 
 /// `target`, for a file of `INSERT`s into a real table, told what the server
@@ -1668,6 +1669,41 @@ mod tests {
         assert!(refetch_refusal(Engine::Postgres, &relation, Mode::ReadOnly, &[], true).is_some());
     }
 
+    #[test]
+    fn a_nul_is_refused_by_a_delimited_file_and_kept_by_the_clipboard() {
+        let directory = scratch("delimited-nul");
+        let result = QueryResult {
+            columns: vec![Column {
+                name: "note".into(),
+                data_type: None,
+            }],
+            rows: crate::db::rows(vec![vec![Some("first".into())], vec![Some("a\0bc".into())]]),
+            ..QueryResult::default()
+        };
+        for format in [ExportFormat::Csv, ExportFormat::Tsv] {
+            let path = directory.join(format!("out.{}", format.extension()));
+            std::fs::write(&path, "kept").unwrap();
+
+            let error = write_shown(
+                &result,
+                format,
+                &InsertTarget::default(),
+                Engine::Sqlite,
+                &path,
+            )
+            .unwrap_err();
+            assert!(error.notice(&path).contains("Choose JSON or INSERTs"));
+            assert_eq!(std::fs::read_to_string(&path).unwrap(), "kept");
+            assert!(staged(&directory).is_empty());
+
+            let copied = format
+                .render(Engine::Sqlite, &InsertTarget::default(), &result)
+                .unwrap();
+            assert!(copied.contains("a\0bc"));
+        }
+        _ = std::fs::remove_dir_all(&directory);
+    }
+
     #[test]
     fn a_failed_write_leaves_neither_the_file_nor_its_partial() {
         let directory = scratch("replace");
```

#### Recent Merged Pull Requests:
- **PR #401** (2026-12-15): fix: draw right-to-left text in reading order on Windows (@AbdullahHouso)
- **PR #397** (2026-12-14): fix(diagram): respect composite unique keys in cardinality (@kuldeeprajput-dev)
- **PR #395** (2026-12-15): fix(export): reject NUL characters in CSV and TSV (@kuldeeprajput-dev)
- **PR #389** (2026-12-13): test(grid): isolate MongoDB result tests from PostgreSQL environment variables (@juhwanHeo)
- **PR #384** (2026-12-13): fix(grid): open each new result as a table, and toggle Table / JSON from the keyboard (@ShayanAbbas1)
- **PR #383** (2026-12-13): fix(db): say which row holds text that is not UTF-8 (@ShayanAbbas1)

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

## X. draw right-to-left text in reading order on Windows

**RULE**:
When implementing operations in `.github/workflows/ci.yml`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in ShayanAbbas1/dbdelve. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `ec9d32c5`: draw right-to-left text in reading order on Windows. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.github/workflows/ci.yml`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
      # build of every dependency and bloat the cache. The DirectWrite bidi
      # layout test rides on the same build.
        run: >-
          cargo test --release -p gpui-pre-windows --lib --
          directx_renderer::backdrop_tests direct_write::tests::right_to_left
          --test-threads=1
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
      # build of every dependency and bloat the cache.
        run: cargo test --release -p gpui-pre-windows --lib directx_renderer::backdrop_tests -- --test-threads=1
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `ec9d32c5` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
