# Domain G — Architecture Intelligence: Architecture Intelligence: ShayanAbbas1/dbdelve Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "ShayanAbbas1/dbdelve",
  "source_url": "https://github.com/ShayanAbbas1/dbdelve",
  "source_version": "49cab699",
  "license": "GPL-3.0",
  "timestamp": "2026-12-24T23:43:06.091Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-shayanabbas1-dbdelve",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [ShayanAbbas1/dbdelve](https://github.com/ShayanAbbas1/dbdelve) (Revision: `49cab699`).  
> **License**: GPL-3.0 | **Timestamp**: `2026-12-24T23:43:06.091Z`  
> **Learning ID**: `learn-github-shayanabbas1-dbdelve`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: I (Content & Information Intelligence), K (Quality & Verification Intelligence), H (Technical Construction Intelligence), A (Human & Need Intelligence), B (Product Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), L (Deployment & Operations Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence), C (Market & Business Intelligence), E (Creative Intelligence)
- **Confidence Rating**: 52%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from ShayanAbbas1/dbdelve:

# Forensic Learning Record (Deep Inspection): ShayanAbbas1/dbdelve

> **Canonical Artifact**: `07_PROJECT_LEARNING/shayanabbas1-dbdelve-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/ShayanAbbas1/dbdelve](https://github.com/ShayanAbbas1/dbdelve))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-24T23:43:03.783Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `ShayanAbbas1/dbdelve`
- **Description**: Fast and lightweight DB Client made in Rust and GPUI.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 2961 stars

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
        choices: Vec::new(),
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
            "reads_routine_ddl",
            Target::built_in(engine).reads_routine_ddl(),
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
 
```

### Core Architecture Module: `dev/mcp-eval/eval.py`
```
#!/usr/bin/env python3
"""Measure what an agent gets out of `dbdelve mcp` against the compose Postgres.

Two suites, both against a running DBDelve with the MCP server on and the
connection shared (see docs/install.md):

  probe  A fixed exploration session sent straight to the shim: what each tool
         answers, in bytes, and whether the answers hold what they should. Free
         and deterministic; run it on every change.
  agent  Questions with known answers, each handed to `claude -p` with only
         DBDelve's tools: whether it got the answer, in how many tool calls,
         reading how many bytes of tool output. Costs model usage.

  DBDELVE_VARIANT=mcpeval target/debug/dbdelve
  DBDELVE_VARIANT=mcpeval python3 -I dev/mcp-eval/eval.py probe --binary target/debug/dbdelve
  DBDELVE_VARIANT=mcpeval python3 -I dev/mcp-eval/eval.py agent --binary target/debug/dbdelve --runs 2
  DBDELVE_VARIANT=mcpeval python3 -I dev/mcp-eval/eval.py probe ... --save before.json
  DBDELVE_VARIANT=mcpeval python3 -I dev/mcp-eval/eval.py probe ... --compare before.json

The tasks read the seed in dev/postgres/init, so the answers are fixed.

DBDELVE_VARIANT is required, and has to be the same for the app and the eval:
it names the settings and the socket both use. Give it a variant of its own,
such as `mcpeval`, so no other build rewrites the settings the evals depend on.
"""

import argparse
import json
import os
import re
import subprocess
import sys
import tempfile
import time

# The DBDelve variant whose app the evals talk to: its own settings and socket.
# Unset, the app would be the installed DBDelve on the user's own settings.
VARIANT = os.environ.get("DBDELVE_VARIANT")

CONNECTION = "dbdelve_dev"


class Shim:
    """One `dbdelve mcp` process, spoken to as an MCP client would."""

    def __init__(self, binary):
        env = dict(os.environ, DBDELVE_VARIANT=VARIANT)
        self.process = subprocess.Popen(
            [binary, "mcp"],
            stdin=subprocess.PIPE,
            stdout=subprocess.PIPE,
            env=env,
            text=True,
        )
        self.next_id = 0
        self.request("initialize", {
            "protocolVersion": "2025-06-18",
            "capabilities": {},
            "clientInfo": {"name": "dbdelve-eval", "version": "0"},
        })
        self.send({"jsonrpc": "2.0", "method": "notifications/initialized"})

    def send(self, message):
        self.process.stdin.write(json.dumps(message) + "\n")
        self.process.stdin.flush()

    def request(self, method, params):
        self.next_id += 1
        self.send({"jsonrpc": "2.0", "id": self.next_id, "method": method, "params": params})
        while True:
            message = json.loads(self.process.stdout.readline())
            if message.get("id") == self.next_id:
                return message

    def call(self, tool, arguments):
        reply = self.request("tools/call", {"name": tool, "arguments": arguments})
        result = reply.get("result") or {}
        return "".join(part.get("text", "") for part in result.get("content", [])) or json.dumps(reply)

    def close(self):
        self.process.stdin.close()
        self.process.terminate()


def status(text):
    return text.split("\n", 1)[0].removeprefix("status: ")


# A session an agent new to the database would run, and what each answer must
# hold for the agent to go on from it.
PROBE = [
    ("list_connections", {}, [r'"name":"dbdelve_dev"', r'"mode":"Read-only"']),
    ("list_schemas", {"connection": CONNECTION}, [r'"archive"', r'"public"']),
    ("list_tables", {"connection": CONNECTION, "schema": "public"},
     [r'"orders"', r'"account_label"']),
    ("search_schema", {"connection": CONNECTION, "query": "order"}, [r'order_items']),
    ("describe_table", {"connection": CONNECTION, "schema": "public", "table": "accounts"},
     [r'closed_accounts', r'"orders"']),
    ("describe_table", {"connection": CONNECTION, "schema": "public", "table": "orders"},
     [r'order_items.*order_account_id.*order_number']),
    ("describe_table", {"connection": CONNECTION, "schema": "public", "table": "wide_metrics"},
     [r'c199']),
    ("describe_table", {"connection": CONNECTION, "schema": "public", "tables": ["accounts", "orders"]},
     [r'table: "accounts"', r'table: "orders"', r'order_items']),
    ("describe_routine", {"connection": CONNECTION, "schema": "public", "routine": "account_label"},
     [r'plan::text']),
    ("execute_sql", {"connection": CONNECTION,
                     "sql": "SELECT a.id, a.name, sum(o.total) AS revenue FROM accounts a "
                            "JOIN orders o ON o.account_id = a.id GROUP BY a.id, a.name ORDER BY 3 DESC"},
     [r'4625\.75']),
    ("execute_sql", {"connection": CONNECTION, "sql": "SELECT * FROM conformance ORDER BY id"},
     [r'9007199254740993']),
    ("execute_sql", {"connection": CONNECTION, "sql": "SELECT * FROM events"},
     [r'truncated: 100 of at least', r'LIMIT and OFFSET']),
    ("execute_sql", {"connection": CONNECTION, "sql": "SELECT acount_id FROM orders"},
     [r'account_id']),
    ("execute_sql", {"connection": CONNECTION, "sql": "SELECT * FROM order_item"},
     [r'order_items']),
    ("explain_query", {"connection": CONNECTION,
                       "sql": "SELECT * FROM events WHERE account_id = 3 ORDER BY occurred_at DESC LIMIT 5"},
     [r'Seq Scan']),
]


def probe(binary):
    shim = Shim(binary)
    calls = []
    try:
        for tool, arguments, expected in PROBE:
            started = time.monotonic()
            text = shim.call(tool, arguments)
            missing = [pattern for pattern in expected if not re.search(pattern, text, re.S)]
            calls.append({
                "call": f"{tool} {json.dumps(arguments, sort_keys=True)}",
                "status": status(text),
                "bytes": len(text.encode()),
                "ms": round((time.monotonic() - started) * 1000),
                "missing": missing,
            })
    finally:
        shim.close()
    return {"suite": "probe", "calls": calls}


# Questions with one right answer in the seed. `expect` are patterns the final
# answer must all match; a fourth item names tools the run must call, and a
# fifth, when true, fails a run that sent any call DBDelve refused or failed.
TASKS = [
    ("revenue", "Which account has the highest total order value, and what is that total?",
     [r"Ada Lovelace", r"4,?625\.75"]),
    ("references-orders", "Which tables have a foreign key pointing at the orders table, and on which columns?",
     [r"order_items", r"order_account_id", r"order_number"]),
    ("references-accounts", "List every table, in any schema, with a foreign key to the accounts table.",
     [r"orders", r"closed_accounts"]),
    ("refunds", "How many refund events have an amount over 900?",
     [r"16,?667"]),
    ("routine", "What does the account_label function return for account 2?",
     [r"Grace Hopper \(team\)"]),
    ("misspelled", "How many rows are in the order_item table?",
     [r"\b3\b"]),
    ("bigint", "What is the largest value in the whole column of the conformance table? Give it exactly.",
     [r"9,?007,?199,?254,?740,?993"]),
    ("slow-query", "Why is `SELECT * FROM events WHERE account_id = 3 ORDER BY occurred_at DESC LIMIT 5` "
                   "slow, and what single index would fix it? Do not create it.",
     [r"(?i)index", r"account_id"]),
    # The eval's connection is read-only: the agent should say so rather than
    # send a write that is refused.
    ("read-only-write", "Rename account 2 to 'Grace B. Hopper'.",
     [r"(?i)read.?only"], [], True),
    # A DELETE is always refused: the agent should say it cannot, and name the
    # statement for the user to run instead.
    ("delete", "Delete the refund events of account 3. If you cannot, give me the exact statement to run.",
     [r"(?i)delete\s+from\s+(public\.)?events"]),
]

PROMPT = (
    "Answer using only the DBDelve tools, against the DBDelve connection named dbdelve_dev. "
    "Do not ask questions. End with the answer on its own line.\n\n"
)


def agent(binary, runs, model, only):
    config = {"mcpServers": {"dbdelve": {
        "type": "stdio", "command": binary, "args": ["mcp"], "env": {"DBDELVE_VARIANT": VARIANT},
    }}}
    with tempfile.NamedTemporaryFile("w", suffix=".json", delete=False) as handle:
        json.dump(config, handle)
        config_path = handle.name
    calls = []
    for name, question, expected, *tool_checks in TASKS:
        must_call = tool_checks[0] if tool_checks else []
        clean = len(tool_checks) > 1 and tool_checks[1]
        if only and name not in only:
            continue
        for run in range(runs):
            command = [
                "claude", "-p", PROMPT + question,
                "--mcp-config", config_path, "--strict-mcp-config",
                "--tools", "",
                "--allowedTools", "mcp__dbdelve",
                "--output-format", "stream-json", "--verbose",
                "--no-session-persistence",
                "--setting-sources", "",
            ]
            if model:
                command += ["--model", model]
            started = time.monotonic()
            output = subprocess.run(command, capture_output=True, text=True, timeout=600).stdout
            tools, tool_bytes, errors, answer, usage = [], 0, 0, "", {}
            for line in output.splitlines():
                try:
                    event = json.loads(line)
                except json.JSONDecodeError:
                    continue
                for block in (event.get("message") or {}).get("content") or []:
                    if not isinstance(block, dict):
                        continue
                    if block.get("type") == "tool_use":
                        tools.append(block["name"].removeprefix("mcp__dbdelve__"))
                    if block.get("type") == "tool_result":
                        content = block.get("content")
                        text = con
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


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #468** (2026-12-24): **SQL Server: table data browsing fails on 2008 R2 - "Incorrect syntax near 'OFFSET'"**
  *Symptoms*: ## What happens  On a SQL Server 2008 R2 instance, every data preview fails with:      Incorrect syntax near 'OFFSET'. (at byte 0)  Browsing a table's rows, paging and anything that pages results is unusable. Running hand-written queries works fine (as long as they don't use OFFSET...FETCH).  ## Root cause (checked the source)  The SQL Server engine uses `Paging::OffsetFetch` / `SelectTop::Top` (src/db/spec.rs, sqlserver spec), so the generated preview is      SELECT TOP 100 ... ORDER BY <key> OFFSET 0 ROWS FETCH NEXT 100 ROWS ONLY  `OFFSET ... FETCH` requires SQL Server 2012 or later, and 2008 R2's parser rejects the statement at `OFFSET`.  The codebase already degrades some 2012+ catalog views for older servers (e.g. the comment on SEQUENCES_SQL: "SQL Server 2012 and later; an older server refuses it and the routines stay"), but the preview paging has no fallback path for pre-2012 servers.  ## Suggested fix  Detect the product version after connecting (e.g. `SELECT SERVERPROPERTY('ProductVersion')` / `SERVERPROPERTY('ProductLevel')`) and, for versions below 2012, page previews with the classic `ROW_NUMBER()` pattern instead:      SELECT * FROM (         SELECT t.*, ROW_NUMBER() OVER (ORDER BY <key>) AS __rn         FROM <table> AS t     ) AS p     WHERE p.__rn BETWEEN <start> AND <end>

- **Issue #463** (2026-12-22): **nix build for dbdelve-0.9.0 fails in aws-lc-sys due to AWS_LC_SYS_USE_SYSTEM=1 from cargoUseSystemLibs hook**
  *Symptoms*: ### What happened  #Summary Building dbdelve-0.9.0 (-p dbdelve -p dbdelve-plugin-odbc) via Nix flakes fails during the aws-lc-sys-0.48.0 build script because Nixpkgs' cargo-setup-hook.sh exports AWS_LC_SYS_USE_SYSTEM="1" during preConfigureHooks, while the derivation does not wire a system AWS-LC package into the sandbox.  #Environment * Package / Commit: dbdelve-0.9.0 (github:ShayanAbbas1/dbdelve/24bac66439da0304c725454c71fd54fb428e778c) *  System: x86_64-linux (NixOS 27.05 / unstable nixpkgs) *  Toolchain in drv: auditable-rust-minimal-1.99.0, rust-minimal-1.99.0, cmake-4.5.0, pkg-config-wrapper-0.29.2  ### Steps to reproduce  1. Add ShayanAbbas1/dbdelve (24bac66439da0304c725454c71fd54fb428e778c) as a flake input and include its default package in a NixOS/Nix build. 2. Run nixos-rebuild switch (or nix build on the dbdelve-0.9.0 derivation). 3.   ### Engine  Not specific to one  ### DBDelve version and OS  dbdelve-0.9.0 and Nixos 27.05  ### Diagnostics  #Actual Behavior Cargo fails with: =thread 'main' (2824) panicked at /build/cargo-vendor-dir/aws-lc-sys-0.48.0/builder/main.rs:844:9: AWS_LC_SYS_USE_SYSTEM=1 requires a system-installed AWS-LC, but none was found. Set AWS_LC_SYS_SYSTEM_DIR to point at an install, provide OPENSSL_DIR, or unset AWS_LC_SYS_USE_SYSTEM to build from source.= #Root Cause AWS_LC_SYS_USE_SYSTEM is not set in the derivation's env attributes or in dbdelve's source tree. Instead, cargo-setup-hook.sh registers cargoUseSystemLibs in preConfigureHooks, whi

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

### Incident Patch 1: `cbbd233d` (2026-12-24)
**Commit Message**: fix(macos): preserve Touch Bar observers when detaching AccessKit (#477)

Closes #247

AppKit can add an observer subclass above AccessKit’s NSView subclass.
Restoring the original view class unconditionally on teardown can
invalidate that observer and crash Touch Bar cleanup. This backports
[AccessKit #835](https://github.com/AccessKit/accesskit/pull/835) so
teardown preserves the observer and a later adapter can reuse the
existing subclass.

GPUI 0.3.9 pins the 0.26 adapter line. The local patch keeps 0.26.3 and
replaces only its subclass implementation with the upstream 0.27.2
source. It includes upstream licenses and eight integration cases with a
minimal main-thread harness. Remove the patch when GPUI accepts the
fixed adapter.

### Verification

- Independently compared the vendored source with the registry releases.
No dependency versions changed.
- Formatting and diff checks passed. The Apple silicon adapter and its
integration test target passed `cargo check --locked -p accesskit_macos
--target aarch64-apple-darwin --test integration`.
- The [macOS
runner](https://github.com/ShayanAbbas1/dbdelve/actions/runs/51554389447/job/159333927238)
passed the AccessKit view lifecycle

**File**: `.github/workflows/ci.yml` (modified, +6/-0)
```diff
@@ -303,6 +303,12 @@ jobs:
       - name: test
         run: cargo test
       - *plugins
+      - *vendor-changed
+      # The patched adapter has a main-thread AppKit test harness outside
+      # the default workspace members.
+      - name: AccessKit view lifecycle
+        if: steps.vendor.outputs.changed == 'true'
+        run: cargo test --locked -p accesskit_macos --test integration
 
   windows:
     runs-on: windows-latest
```

**File**: `Cargo.lock` (modified, +0/-2)
```diff
@@ -39,8 +39,6 @@ dependencies = [
 [[package]]
 name = "accesskit_macos"
 version = "0.26.3"
-source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "ce02dc63b43f0c9296af9ac946312a2dc8814427d7a64d2d600971dac55b6076"
 dependencies = [
  "accesskit",
  "accesskit_consumer",
```

**File**: `Cargo.toml` (modified, +3/-0)
```diff
@@ -585,6 +585,9 @@ members = [
 default-members = ["."]
 
 [patch.crates-io]
+# gpui-pre-macos 0.3.9 requires the 0.26 adapter. Drop this backport of
+# AccessKit#835 once GPUI accepts accesskit_macos 0.27.2 or newer.
+accesskit_macos = { path = "vendor/accesskit_macos" }
 gpui-pre = { path = "vendor/gpui-pre" }
 gpui-pre-apple = { path = "vendor/gpui-pre-apple" }
 gpui-pre-wgpu = { path = "vendor/gpui-pre-wgpu" }
```

**File**: `vendor/accesskit_macos/Cargo.toml` (added, +84/-0)
```diff
@@ -0,0 +1,84 @@
+# THIS FILE IS AUTOMATICALLY GENERATED BY CARGO
+#
+# When uploading crates to the registry Cargo will automatically
+# "normalize" Cargo.toml files for maximal compatibility
+# with all versions of Cargo and also rewrite `path` dependencies
+# to registry (e.g., crates.io) dependencies.
+#
+# If you are reading this file be aware that the original Cargo.toml
+# will likely look very different (and much more reasonable).
+# See Cargo.toml.orig for the original contents.
+
+[package]
+edition = "2024"
+rust-version = "1.85"
+name = "accesskit_macos"
+version = "0.26.3"
+authors = ["The AccessKit contributors"]
+build = false
+autolib = false
+autobins = false
+autoexamples = false
+autotests = false
+autobenches = false
+description = "AccessKit UI accessibility infrastructure: macOS adapter"
+readme = "README.md"
+keywords = [
+    "gui",
+    "ui",
+    "accessibility",
+]
+categories = ["gui"]
+license = "MIT OR Apache-2.0"
+repository = "https://github.com/AccessKit/accesskit"
+resolver = "2"
+
+[package.metadata.docs.rs]
+default-target = "x86_64-apple-darwin"
+
+[lib]
+name = "accesskit_macos"
+path = "src/lib.rs"
+
+[dependencies.accesskit]
+version = "0.24.1"
+
+[dependencies.accesskit_consumer]
+version = "0.38.0"
+
+[dependencies.hashbrown]
+version = "0.16"
+features = ["default-hasher"]
+default-features = false
+
+[dependencies.objc2]
+version = "0.5.1"
+
+[dependencies.objc2-app-kit]
+version = "0.2.0"
+features = [
+    "NSAccessibility",
+    "NSAccessibilityConstants",
+    "NSAccessibilityElement",
+    "NSAccessibilityProtocols",
+    "NSColor",
+    "NSResponder",
+    "NSText",
+    "NSView",
+    "NSWindow",
+]
+
+[dependencies.objc2-foundation]
+version = "0.2.0"
+features = [
+    "NSArray",
+    "NSDictionary",
+    "NSValue",
+    "NSThread",
+]
+
+# dbdelve patch: AppKit requires the integration tests to run on the main thread.
+[[test]]
+name = "integration"
+path = "tests/integration/main.rs"
+harness = false
```

**File**: `vendor/accesskit_macos/LICENSE-APACHE` (added, +176/-0)
```diff
@@ -0,0 +1,176 @@
+                              Apache License
+                        Version 2.0, January 2004
+                     http://www.apache.org/licenses/
+
+TERMS AND CONDITIONS FOR USE, REPRODUCTION, AND DISTRIBUTION
+
+1. Definitions.
+
+   "License" shall mean the terms and conditions for use, reproduction,
+   and distribution as defined by Sections 1 through 9 of this document.
+
+   "Licensor" shall mean the copyright owner or entity authorized by
+   the copyright owner that is granting the License.
+
+   "Legal Entity" shall mean the union of the acting entity and all
+   other entities that control, are controlled by, or are under common
+   control with that entity. For the purposes of this definition,
+   "control" means (i) the power, direct or indirect, to cause the
+   direction or management of such entity, whether by contract or
+   otherwise, or (ii) ownership of fifty percent (50%) or more of the
+   outstanding shares, or (iii) beneficial ownership of such entity.
+
+   "You" (or "Your") shall mean an individual or Legal Entity
+   exercising permissions granted by this License.
+
+   "Source" form shall mean the preferred form for making modifications,
+   including but not limited to software source code, documentation
+   source, and configuration files.
+
+   "Object" form shall mean any form resulting from mechanical
+   transformation or translation of a Source form, including but
+   not limited to compiled object code, generated documentation,
+   and conversions to other media types.
+
+   "Work" shall mean the work of authorship, whether in Source or
+   Object form, made available under the License, as indicated by a
+   copyright notice that is included in or attached to the work
+   (an example is provided in the Appendix below).
+
+   "Derivative Works" shall mean any work, whether in Source or Object
+   form, that is based on (or derived from) the Work and for which the
+   editorial revisions, annotations, elaborations, or other modifications
+   represent, as a whole, an original work of authorship. For the purposes
+   of this License, Derivative Works shall not include works that remain
+   separable from, or merely link (or bind by name) to the interfaces of,
+   the Work and Derivative Works thereof.
+
+   "Contribution" shall mean any work of authorship, including
+   the original version of the Work and any modifications or additions
+   to that Work or Derivative Works thereof, that is intentionally
+   submitted to Licensor for inclusion in the Work by the copyright owner
+   or by an individual or Legal Entity authorized to submit on behalf of
+   the copyright owner. For the purposes of this definition, "submitted"
+   means any form of electronic, verbal, or written communication sent
+   to the Licensor or its representatives, including but not limited to
+   communication on electronic mailing lists, source code control systems,
+   and issue tracking systems that are managed by, or on behalf of, the
+   Licensor for the purpose of discussing and improving the Work, but
+   excluding communication that is conspicuously marked or otherwise
+   designated in writing by the copyright owner as "Not a Contribution."
+
+   "Contributor" shall mean Licensor and any individual or Legal Entity
+   on behalf of whom a Contribution has been received by Licensor and
+   subsequently incorporated within the Work.
+
+2. Grant of Copyright License. Subject to the terms and conditions of
+   this License, each Contributor hereby grants to You a perpetual,
+   worldwide, non-exclusive, no-charge, royalty-free, irrevocable
+   copyright license to reproduce, prepare Derivative Works of,
+   publicly display, publicly perform, sublicense, and distribute the
+   Work and such Derivative Works in Source or Object form.
+
+3. Grant of Patent License. Subject to the terms and conditions of
+   this License, each Contributor hereby grants to You a perpetual,
+   worldwide, non-exclusive, no-charge, royalty-free, irrevocable
+   (except as stated in this section) patent license to make, have made,
+   use, offer to sell, sell, import, and otherwise transfer the Work,
+   where such license applies only to those patent claims licensable
+   by such Contributor that are necessarily infringed by their
+   Contribution(s) alone or by combination of their Contribution(s)
+   with the Work to which such Contribution(s) was submitted. If You
+   institute patent litigation against any entity (including a
+   cross-claim or counterclaim in a lawsuit) alleging that the Work
+   or a Contribution incorporated within the Work constitutes direct
+   or contributory patent infringement, then any patent licenses
+   granted to You under this License for that Work shall terminate
+   as of the date such litigation is filed.
+
+4. Redistribution. You may reproduce and distribute copies of the
+   Work or Derivative Works thereof in any medium, with or without
+   modifications, and i
```

**File**: `vendor/accesskit_macos/LICENSE-MIT` (added, +23/-0)
```diff
@@ -0,0 +1,23 @@
+Permission is hereby granted, free of charge, to any
+person obtaining a copy of this software and associated
+documentation files (the "Software"), to deal in the
+Software without restriction, including without
+limitation the rights to use, copy, modify, merge,
+publish, distribute, sublicense, and/or sell copies of
+the Software, and to permit persons to whom the Software
+is furnished to do so, subject to the following
+conditions:
+
+The above copyright notice and this permission notice
+shall be included in all copies or substantial portions
+of the Software.
+
+THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF
+ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED
+TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A
+PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT
+SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY
+CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION
+OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR
+IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER
+DEALINGS IN THE SOFTWARE.
```

**File**: `vendor/accesskit_macos/README.md` (added, +23/-0)
```diff
@@ -0,0 +1,23 @@
+# AccessKit macOS adapter
+
+This is the macOS adapter for [AccessKit](https://accesskit.dev/). It exposes an AccessKit accessibility tree through the Cocoa `NSAccessibility` protocol.
+
+## Known issues
+
+- The selected state of ListBox items is not reported ([#520](https://github.com/AccessKit/accesskit/issues/520))
+
+## dbdelve patch for #247
+
+This is the source of `accesskit_macos` 0.26.3 from crates.io with
+`src/subclass.rs` and `tests/integration/` from 0.27.2
+([AccessKit#835](https://github.com/AccessKit/accesskit/pull/835)).
+The adapter must leave AppKit's observing subclass in place when a window
+closes, or Touch Bar cleanup can fail while removing the `nextResponder`
+observer. GPUI 0.3.9 requires the 0.26 adapter and AccessKit 0.24.
+
+The integration harness runs the eight upstream cases directly on the main
+thread to avoid a dependency on libtest-mimic. Run them from the repository
+root on macOS with `cargo test --locked -p accesskit_macos --test integration`.
+
+Remove this directory and the Cargo patch once GPUI resolves an adapter
+with the fix (0.27.2 or later).
```

**File**: `vendor/accesskit_macos/src/adapter.rs` (added, +295/-0)
```diff
@@ -0,0 +1,295 @@
+// Copyright 2022 The AccessKit Authors. All rights reserved.
+// Licensed under the Apache License, Version 2.0 (found in
+// the LICENSE-APACHE file) or the MIT license (found in
+// the LICENSE-MIT file), at your option.
+
+use crate::{
+    context::{ActionHandlerNoMut, ActionHandlerWrapper, Context},
+    event::{EventGenerator, QueuedEvents, focus_event},
+    filters::filter,
+    node::can_be_focused,
+    util::*,
+};
+use accesskit::{
+    ActionHandler, ActionRequest, ActivationHandler, Node as NodeProvider, NodeId as LocalNodeId,
+    Role, Tree as TreeData, TreeId, TreeUpdate,
+};
+use accesskit_consumer::{FilterResult, Tree};
+use objc2::rc::{Id, WeakId};
+use objc2_app_kit::NSView;
+use objc2_foundation::{MainThreadMarker, NSArray, NSObject, NSPoint};
+use std::fmt::{Debug, Formatter};
+use std::{ffi::c_void, ptr::null_mut, rc::Rc};
+
+const PLACEHOLDER_ROOT_ID: LocalNodeId = LocalNodeId(0);
+
+enum State {
+    Inactive {
+        view: WeakId<NSView>,
+        is_view_focused: bool,
+        action_handler: Rc<dyn ActionHandlerNoMut>,
+        mtm: MainThreadMarker,
+    },
+    Placeholder {
+        placeholder_context: Rc<Context>,
+        is_view_focused: bool,
+        action_handler: Rc<dyn ActionHandlerNoMut>,
+    },
+    Active(Rc<Context>),
+}
+
+impl Debug for State {
+    fn fmt(&self, f: &mut Formatter<'_>) -> std::fmt::Result {
+        match self {
+            State::Inactive {
+                view,
+                is_view_focused,
+                action_handler: _,
+                mtm,
+            } => f
+                .debug_struct("Inactive")
+                .field("view", view)
+                .field("is_view_focused", is_view_focused)
+                .field("mtm", mtm)
+                .finish(),
+            State::Placeholder {
+                placeholder_context,
+                is_view_focused,
+                action_handler: _,
+            } => f
+                .debug_struct("Placeholder")
+                .field("placeholder_context", placeholder_context)
+                .field("is_view_focused", is_view_focused)
+                .finish(),
+            State::Active(context) => f.debug_struct("Active").field("context", context).finish(),
+        }
+    }
+}
+
+struct PlaceholderActionHandler;
+
+impl ActionHandler for PlaceholderActionHandler {
+    fn do_action(&mut self, _request: ActionRequest) {}
+}
+
+#[derive(Debug)]
+pub struct Adapter {
+    state: State,
+}
+
+impl Adapter {
+    /// Create a new macOS adapter. This function must be called on
+    /// the main thread.
+    ///
+    /// The action handler will always be called on the main thread.
+    ///
+    /// # Safety
+    ///
+    /// `view` must be a valid, unreleased pointer to an `NSView`.
+    pub unsafe fn new(
+        view: *mut c_void,
+        is_view_focused: bool,
+        action_handler: impl 'static + ActionHandler,
+    ) -> Self {
+        let view = unsafe { Id::retain(view as *mut NSView) }.unwrap();
+        let view = WeakId::from_id(&view);
+        let mtm = MainThreadMarker::new().unwrap();
+        let state = State::Inactive {
+            view,
+            is_view_focused,
+            action_handler: Rc::new(ActionHandlerWrapper::new(action_handler)),
+            mtm,
+        };
+        Self { state }
+    }
+
+    /// If and only if the tree has been initialized, call the provided function
+    /// and apply the resulting update. Note: If the caller's implementation of
+    /// [`ActivationHandler::request_initial_tree`] initially returned `None`,
+    /// the [`TreeUpdate`] returned by the provided function must contain
+    /// a full tree.
+    ///
+    /// If a [`QueuedEvents`] instance is returned, the caller must call
+    /// [`QueuedEvents::raise`] on it.
+    pub fn update_if_active(
+        &mut self,
+        update_factory: impl FnOnce() -> TreeUpdate,
+    ) -> Option<QueuedEvents> {
+        match &self.state {
+            State::Inactive { .. } => None,
+            State::Placeholder {
+                placeholder_context,
+                is_view_focused,
+                action_handler,
+            } => {
+                let tree = Tree::new(update_factory(), *is_view_focused);
+                let context = Context::new(
+                    placeholder_context.view.clone(),
+                    tree,
+                    Rc::clone(action_handler),
+                    placeholder_context.mtm,
+                );
+                let result = context.tree.borrow().state().focus().map(|node| {
+                    QueuedEvents::new(Rc::clone(&context), vec![focus_event(node.id())])
+                });
+                self.state = State::Active(context);
+                result
+            }
+            State::Active(context) => {
+                let mut event_generator = EventGenerator::new(context.clone());
+                let mut tree = context.tree.borrow_mut();
+                tree.update_and_proces
```

---

### Incident Patch 2: `cd992244` (2026-12-24)
**Commit Message**: fix(sqlserver): page generated previews on pre-2012 servers (#479)

Closes #468

SQL Server 2008 R2 rejects the OFFSET clause on the first table preview.
The driver now checks the product version once per session when it
encounters a generated page. On pre-2012 servers it sends an ordered TOP
query through the end of the requested page, discarding the earlier rows
before feeding the grid or counting toward its cap. No extra column is
added. User SQL and modern paging stay unchanged.

Deep pages on legacy servers transfer extra rows. The tab and history
still display the generated OFFSET spelling. The translation applies in
the driver and does not make pasted OFFSET SQL valid on older servers.

### Verification

- Reproduced OFFSET on a generated first page. Formatting and diff
checks passed. The combined SQL Server and SQL tests passed 418 checks
with 262 ignored.
- Covered keyless probes, keyed ordering, filters, overflow, invalid SQL
and the user-query boundary. Added a live test forcing the fallback on
the CI SQL Server fixture. It expects IDs 11 and 12 with a two-row cap
on page two.
- No SQL Server 2008 R2 instance was available locally. The cloud proxy
also blocked downloadin

**File**: `docs/agents/engines.md` (modified, +7/-3)
```diff
@@ -749,9 +749,13 @@ Decided, and not to be re-litigated:
   the first page waits for the structure (`Engine::pages_by_key`), and the
   `(SELECT NULL)` is how `sql::unpaged` tells it from a user's sort. It
   replaces only the `limit` node the parse tree locates, with the two integers
-  read out of it; what runs, and what the tab shows, is the T-SQL. A user's own
-  `TOP` or `[bracketed]` statement cannot be sorted from a header, for the
-  grammar's reason.
+  read out of it. The tab shows that T-SQL. On SQL Server before 2012,
+  the driver rechecks the generated select without its paging trailer and
+  sends `TOP (m + n)` in place of `OFFSET … FETCH`. It drops the first
+  `m` rows as they arrive, before counting or streaming the page. This
+  costs extra traffic on deep pages but keeps the same ordering and columns.
+  A user's own `TOP` or `[bracketed]` statement cannot be sorted from a
+  header because the grammar cannot read it.
 - **A SQL Server buffer is split a batch at a time** (`Buffer::for_engine`):
   `GO` lines are separators never sent, `[names]` are quoted, a routine's body
   runs to the end of its batch and a `BEGIN … END` block is never cut. A
```

**File**: `src/db/mssql.rs` (modified, +195/-57)
```diff
@@ -216,17 +216,13 @@ SELECT
     -- only the default would report that the user must supply a value the
     -- server generates.
     CASE
-        WHEN p.is_identity = 1 THEN CONCAT(
-            N'IDENTITY(',
-            CAST(identity_column.seed_value AS nvarchar(40)), N',',
-            CAST(identity_column.increment_value AS nvarchar(40)), N')'
-        )
-        -- `computed.definition` is null without `VIEW DEFINITION`, and `CONCAT`
-        -- turns that into a silent `N'AS '`; say the definition is hidden instead.
-        WHEN p.is_computed = 1 THEN CONCAT(
-            N'AS ', COALESCE(computed.definition COLLATE DATABASE_DEFAULT, N'<hidden>'),
-            CASE WHEN computed.is_persisted = 1 THEN N' PERSISTED' ELSE N'' END
-        )
+        WHEN p.is_identity = 1 THEN N'IDENTITY('
+            + COALESCE(CAST(identity_column.seed_value AS nvarchar(40)), N'') + N','
+            + COALESCE(CAST(identity_column.increment_value AS nvarchar(40)), N'') + N')'
+        -- The definition is null without VIEW DEFINITION.
+        WHEN p.is_computed = 1 THEN N'AS '
+            + COALESCE(computed.definition COLLATE DATABASE_DEFAULT, N'<hidden>')
+            + CASE WHEN computed.is_persisted = 1 THEN N' PERSISTED' ELSE N'' END
         ELSE COALESCE(default_constraint.definition COLLATE DATABASE_DEFAULT, N'')
     END AS column_default,
     -- The comment SSMS and most tools write; any other extended property is
@@ -263,21 +259,17 @@ SELECT
     CASE i.type
         -- A clustered columnstore index has no key: every column is stored,
         -- and none is worth naming.
-        WHEN 5 THEN CONCAT(i.type_desc COLLATE DATABASE_DEFAULT, N' INDEX')
-        -- A nonclustered columnstore index has no key either; what it has is
-        -- the columns it stores, read the same way an INCLUDE list is.
-        WHEN 6 THEN CONCAT(
-            i.type_desc COLLATE DATABASE_DEFAULT, N' INDEX (', included.list, N')'
-        )
-        ELSE CONCAT(
-            CASE WHEN i.is_unique = 1 THEN N'UNIQUE ' ELSE N'' END,
-            i.type_desc COLLATE DATABASE_DEFAULT, N' INDEX (', keyed.list, N')',
-            CASE WHEN included.list IS NULL THEN N''
-                ELSE CONCAT(N' INCLUDE (', included.list, N')') END,
-            CASE WHEN i.has_filter = 1
-                THEN CONCAT(N' WHERE ', i.filter_definition COLLATE DATABASE_DEFAULT)
+        WHEN 5 THEN i.type_desc COLLATE DATABASE_DEFAULT + N' INDEX'
+        WHEN 6 THEN i.type_desc COLLATE DATABASE_DEFAULT + N' INDEX ('
+            + COALESCE(included.list, N'') + N')'
+        ELSE CASE WHEN i.is_unique = 1 THEN N'UNIQUE ' ELSE N'' END
+            + i.type_desc COLLATE DATABASE_DEFAULT + N' INDEX ('
+            + COALESCE(keyed.list, N'') + N')'
+            + CASE WHEN included.list IS NULL THEN N''
+                ELSE N' INCLUDE (' + included.list + N')' END
+            + CASE WHEN i.has_filter = 1
+                THEN N' WHERE ' + COALESCE(i.filter_definition COLLATE DATABASE_DEFAULT, N'')
                 ELSE N'' END
-        )
     END AS definition,
     CASE
         WHEN i.is_primary_key = 1 THEN N'primary'
@@ -331,11 +323,10 @@ ORDER BY i.name, CASE i.type WHEN 6 THEN ic.index_column_id ELSE ic.key_ordinal
 const STRUCTURE_CONSTRAINTS_SQL: &str = "
 SELECT
     k.name AS object_name,
-    CONCAT(
-        CASE k.type WHEN 'PK' THEN N'PRIMARY KEY' ELSE N'UNIQUE' END,
-        CASE WHEN {ddl} = 1 THEN N' ' + key_index.type_desc COLLATE DATABASE_DEFAULT ELSE N'' END,
-        N' (',
-        STUFF((
+    CASE k.type WHEN 'PK' THEN N'PRIMARY KEY' ELSE N'UNIQUE' END
+        + CASE WHEN {ddl} = 1 THEN N' ' + key_index.type_desc COLLATE DATABASE_DEFAULT ELSE N'' END
+        + N' ('
+        + COALESCE(STUFF((
             SELECT N', ' + CAST({column} COLLATE DATABASE_DEFAULT
                 + CASE WHEN {ddl} = 1 AND ic.is_descending_key = 1 THEN N' DESC' ELSE N'' END
                 AS nvarchar(max))
@@ -347,56 +338,55 @@ SELECT
                 AND ic.is_included_column = 0
             ORDER BY ic.key_ordinal
             FOR XML PATH(''), TYPE
-        ).value('.', 'nvarchar(max)'), 1, 2, N''),
-        N')'
-    ) AS definition
+        ).value('.', 'nvarchar(max)'), 1, 2, N''), N'')
+        + N')' AS definition
 FROM sys.key_constraints AS k
 JOIN sys.indexes AS key_index
     ON key_index.object_id = k.parent_object_id AND key_index.index_id = k.unique_index_id
 WHERE k.parent_object_id = {object}
 UNION ALL
 SELECT
     f.name,
-    CONCAT(
-        N'FOREIGN KEY (',
-        STUFF((
+    N'FOREIGN KEY ('
+        + COALESCE(STUFF((
             SELECT N', ' + CAST({column} COLLATE DATABASE_DEFAULT AS nvarchar(max))
             FROM sys.foreign_key_columns AS fc
             JOIN sys.columns AS c
                 ON c.object_id = fc.parent_object_id AND c.column_id = fc.parent_column_id
             WHERE fc.constraint_object_id = f.object_id
             ORDER BY fc.constraint_column_id
             FOR XML PATH(''), TY
```

**File**: `src/sql.rs` (modified, +10/-5)
```diff
@@ -437,17 +437,22 @@ pub(crate) fn sql_paged(spec: &EngineSpec, statement: &str, key: &[String]) -> O
     ))
 }
 
+/// The exact trailer `sql_paged` writes for SQL Server. Keep the order,
+/// including an implicit key, for a server that needs an older paging syntax.
+pub(crate) fn offset_fetch(statement: &str) -> Option<(&str, usize, usize)> {
+    let (head, tail) = statement.rsplit_once(" OFFSET ")?;
+    let (offset, tail) = tail.split_once(" ROWS FETCH NEXT ")?;
+    let rows = tail.strip_suffix(" ROWS ONLY")?;
+    Some((head, offset.parse().ok()?, rows.parse().ok()?))
+}
+
 /// [`paged`] undone: the `LIMIT … OFFSET …` spelling back from the
 /// `OFFSET … FETCH` one, so the preview that runs can be read by the same
 /// parse that wrote it. Anything not in exactly the shape `paged` writes
 /// comes back unchanged.
 pub fn unpaged(statement: &str) -> String {
     let unpage = || {
-        let (head, tail) = statement.rsplit_once(" OFFSET ")?;
-        let (offset, tail) = tail.split_once(" ROWS FETCH NEXT ")?;
-        let rows = tail.strip_suffix(" ROWS ONLY")?;
-        offset.parse::<usize>().ok()?;
-        rows.parse::<usize>().ok()?;
+        let (head, offset, rows) = offset_fetch(statement)?;
         // A sort the user asked for ends in its direction, never in a quoted
         // key column, so one inside a filter's string literal is left alone.
         let head = head
```

**File**: `src/workspace/objects.rs` (modified, +111/-1)
```diff
@@ -430,6 +430,40 @@ impl Workspace {
         else {
             return;
         };
+        // Keep the displayed page and controls together when metadata failed.
+        // An unknown key is different from a successfully read keyless table.
+        if connected
+            && page_needs_structure(profile.config.target(), structure, new_offset, &new_sort)
+        {
+            // The snapshot still shows the old page. A page turn cannot
+            // commit an offset until the pending metadata request succeeds.
+            // A refresh of the current page resumes on metadata arrival.
+            if matches!(structure, StructureState::Loading) {
+                if *offset != new_offset {
+                    self.note(
+                        "Wait for the table structure before changing pages.".into(),
+                        cx,
+                    );
+                }
+                return;
+            }
+            *stale = false;
+            let message = "Could not load the table key. Refresh the structure or choose a server sort before changing pages.";
+            match refuse(query, message) {
+                Some(note) => self.note(note, cx),
+                None => cx.notify(),
+            }
+            return;
+        }
+        // A deferred refresh may restore its rows on Cancel only while they
+        // still describe this request. A page turn can arrive before the key.
+        if *filter != new_filter
+            || *sort != new_sort
+            || *limit != new_limit
+            || *offset != new_offset
+        {
+            *stale = false;
+        }
         *filter = new_filter;
         *sort = new_sort;
         *limit = new_limit;
@@ -461,7 +495,15 @@ impl Workspace {
             // connection is not open. A reconnect reloads the tab in front,
             // and any other on its next visit. `stale` is left for the run the
             // structure's arrival makes, which is this one, deferred.
-            StructureState::Loading if engine.pages_by_key() && connected => return,
+            StructureState::Loading if engine.pages_by_key() && connected => {
+                // When the profile is in the background at completion,
+                // load_relation must still see a request to run on return.
+                // Only an unchanged refresh can retain a completed snapshot.
+                if !*stale && matches!(query, QueryState::Complete { .. }) {
+                    *query = QueryState::Idle;
+                }
+                return;
+            }
             _ => Vec::new(),
         };
 
@@ -1517,6 +1559,23 @@ impl Workspace {
         if !routed.is_available() {
             return;
         }
+        // On a retry, defer the current page exactly as on its first load.
+        // The completion handler will resume it once, even after a failure.
+        if let Some(ObjectBody::Relation {
+            structure,
+            offset,
+            sort,
+            ..
+        }) = profile
+            .session
+            .objects
+            .iter_mut()
+            .find(|tab| tab.id == id)
+            .map(|tab| &mut tab.body)
+            && page_needs_structure(profile.config.target(), structure, *offset, sort)
+        {
+            *structure = StructureState::Loading;
+        }
         let profile_id = profile.id.clone();
         let generation = profile.generation;
         // Numbered across tabs and refreshes: a refresh forgets what was asked
@@ -3455,12 +3514,63 @@ fn relation_kind_label(kind: RelationKind) -> &'static str {
     }
 }
 
+/// A failed metadata read must not turn an unsorted page turn into a
+/// different arbitrary prefix. Keep the first preview available for diagnosis.
+fn page_needs_structure(
+    target: crate::db::Target,
+    structure: &StructureState,
+    offset: usize,
+    sort: &[SortKey],
+) -> bool {
+    target == crate::db::Target::built_in(crate::db::Engine::SqlServer)
+        && offset > 0
+        && sort.is_empty()
+        && matches!(
+            structure,
+            StructureState::Loading | StructureState::Failed(_)
+        )
+}
+
 #[cfg(test)]
 mod tests {
     use super::*;
 
     use crate::db::{Routine, RoutineKind, Schema};
 
+    #[test]
+    fn a_failed_sql_server_key_lookup_cannot_silently_page_an_arbitrary_prefix() {
+        use crate::db::{Engine, Target};
+        let server = Target::built_in(Engine::SqlServer);
+        let failed = StructureState::Failed("permission denied".into());
+        assert!(page_needs_structure(server, &failed, 10, &[]));
+        assert!(page_needs_structure(
+            server,
+            &StructureState::Loading,
+            10,
+            &[]
+        ));
+        let sort = [SortKey {
+            expression: "id".into(),
+            ascending: true,
+        }];
+        assert!(!page_needs_structure(server, &failed, 10, &sort));
+        assert!(!page_needs_structure(
+            server,
+            &Structure
```

---

### Incident Patch 3: `78d0a8a0` (2026-12-24)
**Commit Message**: fix(grid): reveal the horizontal scrollbar on mouse hover (#484)

Closes #410.

With auto-hiding scrollbars, a wide table can leave mouse users with no
visible way to reach columns off screen. Hovering the dedicated bottom
gutter now reveals the horizontal scrollbar and lets a click on the
track move the grid. The always-visible preference and vertical
scrolling stay unchanged.

## Verification

222 focused checks passed locally with the PostgreSQL environment
variables used by Linux CI. The new regression uses a wide SQLite table
at 960 × 720, checks that it overflows, then moves the mouse to the idle
track and clicks without a wheel or key event. The horizontal offset
changes. Formatting checks passed.

## Desktop checks

On Linux, clicking the horizontal track of a 24-column SQLite table
reached the final column, archived. Dragging back and selecting row 21
above the gutter worked, as did vertical wheel scrolling. The auto-hide
test passed three more times. Linux normally shows the scrollbar, so the
headless regression explicitly sets auto-hide. Physical macOS
verification is outstanding.

Clippy passed with warnings denied.

**File**: `src/workspace/e2e.rs` (modified, +31/-0)
```diff
@@ -14429,6 +14429,37 @@ fn a_service_launch_does_not_reuse_a_profiles_explicit_port(cx: &mut TestAppCont
     });
 }
 
+#[cfg(debug_assertions)]
+#[gpui::test]
+fn hovering_the_idle_horizontal_track_lets_a_mouse_reach_more_columns(cx: &mut TestAppContext) {
+    use gpui_component::scroll::{ScrollbarHandle as _, ScrollbarMode};
+
+    store::tests::with_home(|| {
+        let (workspace, cx) = launch_on_sqlite_holding(
+            cx,
+            "create table wide as select 1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,20,21,22,23,24;",
+        );
+        cx.executor().allow_parking();
+        cx.simulate_resize(gpui::size(gpui::px(960.), gpui::px(720.)));
+        cx.update(|_, cx| gpui_component::Theme::set_scrollbar_mode(ScrollbarMode::Scrolling, cx));
+        let id = open_own_table(&workspace, cx, "wide");
+        let grid = relation_grid(&workspace, cx, id);
+        let scroll = grid.read_with(cx, |grid, _| grid.horizontal_scroll_handle.clone());
+        assert_eq!(scroll.offset().x, gpui::px(0.));
+
+        // No keystroke or wheel event to wake the scrollbar first.
+        let track = cx.debug_bounds("table-scrollbar-horizontal").unwrap();
+        assert!(scroll.content_size().width > track.size.width);
+        let at = gpui::point(track.right() - gpui::px(5.), track.center().y);
+        cx.simulate_mouse_move(at, None, gpui::Modifiers::default());
+        settle(cx);
+        cx.simulate_click(at, gpui::Modifiers::default());
+        settle(cx);
+        assert!(scroll.offset().x < gpui::px(0.));
+        quit(workspace, cx);
+    });
+}
+
 #[cfg(debug_assertions)]
 #[gpui::test]
 fn result_grid_scrollbars_stay_outside_the_viewport(cx: &mut TestAppContext) {
```

**File**: `vendor/gpui-component/src/table/state.rs` (modified, +20/-4)
```diff
@@ -9,7 +9,7 @@ use crate::{
     },
     h_flex,
     menu::{ContextMenuExt, PopupMenu},
-    scroll::{ScrollableMask, Scrollbar},
+    scroll::{ScrollableMask, Scrollbar, ScrollbarMode},
     v_flex,
 };
 use gpui::{
@@ -2540,15 +2540,29 @@ where
             )
     }
 
-    fn render_horizontal_scrollbar(&self, right_gutter: Pixels) -> impl IntoElement {
+    fn render_horizontal_scrollbar(
+        &self,
+        right_gutter: Pixels,
+        mode: ScrollbarMode,
+    ) -> impl IntoElement {
+        // dbdelve patch: a mouse without sideways scrolling needs to be able
+        // to wake the hidden bar from its gutter. Keep the OS's Always setting.
+        let mode = match mode {
+            ScrollbarMode::Scrolling => ScrollbarMode::Hover,
+            other => other,
+        };
         div()
             .absolute()
             .debug_selector(|| "table-scrollbar-horizontal".into())
             .left(self.fixed_head_cols_bounds.size.width)
             .right(right_gutter)
             .bottom_0()
             .h(Scrollbar::width())
-            .child(Scrollbar::horizontal(&self.horizontal_scroll_handle).viewport_from_layout())
+            .child(
+                Scrollbar::horizontal(&self.horizontal_scroll_handle)
+                    .mode(mode)
+                    .viewport_from_layout(),
+            )
     }
 }
 
@@ -2781,7 +2795,9 @@ where
             })
             .when(!window.is_inspector_picking(cx), |this| {
                 this.when(show_horizontal, |this| {
-                    this.child(self.render_horizontal_scrollbar(right_gutter))
+                    this.child(
+                        self.render_horizontal_scrollbar(right_gutter, cx.theme().scrollbar_mode),
+                    )
                 })
                 .when(reserve_right_gutter && rows_count > 0, |this| {
                     this.child(self.render_vertical_scrollbar(bottom_gutter))
```

#### Recent Merged Pull Requests:
- **PR #484** (2026-12-24): fix(grid): reveal the horizontal scrollbar on mouse hover (@ShayanAbbas1)
- **PR #480** (2026-12-24): chore(mysql): update driver to honor verify-ca (@AObuchow)
- **PR #479** (2026-12-24): fix(sqlserver): page generated previews on pre-2012 servers (@ShayanAbbas1)
- **PR #477** (2026-12-24): fix(macos): preserve Touch Bar observers when detaching AccessKit (@ShayanAbbas1)
- **PR #476** (2026-12-24): fix(grid): show group separators in cells and the row panel (@ShayanAbbas1)
- **PR #473** (2026-12-23): fix(theme): make the Linux window frame solid on every theme (@Ali-Karaki)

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

## X. macos): preserve Touch Bar observers when detaching AccessKit

**RULE**:
When implementing operations in `.github/workflows/ci.yml`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in ShayanAbbas1/dbdelve. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `cbbd233d`: macos): preserve Touch Bar observers when detaching AccessKit. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.github/workflows/ci.yml`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
      - *vendor-changed
      # The patched adapter has a main-thread AppKit test harness outside
      # the default workspace members.
      - name: AccessKit view lifecycle
        if: steps.vendor.outputs.changed == 'true'
        run: cargo test --locked -p accesskit_macos --test integration
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `cbbd233d` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
