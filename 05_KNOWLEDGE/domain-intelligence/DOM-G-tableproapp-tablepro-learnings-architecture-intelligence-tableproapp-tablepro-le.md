# Domain G — Architecture Intelligence: Architecture Intelligence: tableproapp-tablepro-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "tableproapp-tablepro-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-25T07:30:58.237Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-tableproapp-tablepro-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [tableproapp-tablepro-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-25T07:30:58.237Z`  
> **Learning ID**: `LEARN-EVO-tableproapp-tablepro-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), I (Content & Information Intelligence), F (Design Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), M (Feedback & Evolution Intelligence), B (Product Intelligence), L (Deployment & Operations Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 61%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from tableproapp-tablepro-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/tableproapp-tablepro-learnings.md`  
> **Source**: github ([https://github.com/TableProApp/TablePro](https://github.com/TableProApp/TablePro))  
> **Source Version**: `7fe45f34`  
> **License**: AGPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-25T07:30:51.696Z  
> **Learning ID**: `learn-github-tableproapp-tablepro`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): TableProApp/TablePro

> **Canonical Artifact**: `07_PROJECT_LEARNING/tableproapp-tablepro-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/TableProApp/TablePro](https://github.com/TableProApp/TablePro))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-25T07:30:51.566Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `TableProApp/TablePro`
- **Description**: Free, open-source native database client for macOS, Windows, Linux, iPhone and iPad.
- **Primary Language / Ecosystem**: Swift
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 6679 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: Cargo.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `apple/Native/HanaBridge/internal/hana/statement.go`
```
package hana

import (
	"context"
	"database/sql"
	"fmt"

	hdb "github.com/SAP/go-hdb/driver"
)

func runStatement(conn *sql.Conn, op *operation, request executeRequest) (*resultEnvelope, error) {
	if op.stopped() {
		return nil, errOperationStopped
	}
	if request.hasParameters() {
		return runParameterized(conn, op, request)
	}
	if routesToExec(request.SQL) {
		return runCountingStatement(conn, request.SQL)
	}
	return runQuery(conn, op, request.SQL, request.rowLimit())
}

func runCountingStatement(conn *sql.Conn, statement string) (*resultEnvelope, error) {
	result, err := conn.ExecContext(context.Background(), statement)
	if err != nil {
		return nil, err
	}
	return affectedRowsEnvelope(rowsAffected(result)), nil
}

func runQuery(conn *sql.Conn, op *operation, statement string, rowLimit int) (envelope *resultEnvelope, err error) {
	rows, err := conn.QueryContext(context.Background(), statement)
	if err != nil {
		return nil, err
	}
	defer cleanupInto(&err, rows.Close)
	return readFirstResultSet(rows, op, rowLimit)
}

type preparedPlan struct {
	arguments   []any
	returnsRows bool
	bindsLob    bool
}

func runParameterized(conn *sql.Conn, op *operation, request executeRequest) (envelope *resultEnvelope, err error) {
	var metadata hdb.StmtMetadata
	statement, err := conn.PrepareContext(hdb.WithStmtMetadata(context.Background(), &metadata), request.SQL)
	if err != nil {
		return nil, err
	}
	plan, failure := planPreparedStatement(metadata, *request.Parameters)
	if failure != nil {
		return nil, joinCleanupFailure(failure, statement.Close())
	}
	if plan.bindsLob {
		if err := joinCleanupFailure(nil, statement.Close()); err != nil {
			return nil, err
		}
		return runInTransaction(conn, op, request, plan)
	}
	defer cleanupInto(&err, statement.Close)
	return runPrepared(statement, op, request.rowLimit(), plan)
}

func planPreparedStatement(metadata hdb.StmtMetadata, values []cell) (preparedPlan, *bridgeError) {
	if metadata == nil {
		return preparedPlan{}, internalError("the prepared statement carries no metadata")
	}
	parameters := describeParameters(metadata.ParameterTypes())
	if failure := refuseOutputParameters(parameters); failure != nil {
		return preparedPlan{}, failure
	}
	arguments, failure := bindParameters(values, parameters)
	if failure != nil {
		return preparedPlan{}, failure
	}
	return preparedPlan{
		arguments:   arguments,
		returnsRows: len(metadata.ColumnTypes()) > 0,
		bindsLob:    bindsLargeObject(parameters),
	}, nil
}

func runInTransaction(conn *sql.Conn, op *operation, request executeRequest, plan preparedPlan) (*resultEnvelope, error) {
	if op.stopped() {
		return nil, errOperationStopped
	}
	transaction, err := conn.BeginTx(context.Background(), nil)
	if err != nil {
		return nil, err
	}
	envelope, err := runTransactionStatement(transaction, op, request, plan)
	if err == nil && op.stopped() {
		err = errOperationStopped
	}
	if err != nil {
		if rollbackErr := transaction.Rollback(); rollbackErr != nil {
			return nil, unsettledTransaction(err, rollbackErr)
		}
		return nil, err
	}
	if err := transaction.Commit(); err != nil {
		return nil, unsettledTransaction(nil, err)
	}
	return envelope, nil
}

func runTransactionStatement(transaction *sql.Tx, op *operation, request executeRequest, plan preparedPlan) (envelope *resultEnvelope, err error) {
	statement, err := transaction.PrepareContext(context.Background(), request.SQL)
	if err != nil {
		return nil, err
	}
	defer cleanupInto(&err, statement.Close)
	return runPrepared(statement, op, request.rowLimit(), plan)
}

func runPrepared(statement *sql.Stmt, op *operation, rowLimit int, plan preparedPlan) (envelope *resultEnvelope, err error) {
	if op.stopped() {
		return nil, errOperationStopped
	}
	if !plan.returnsRows {
		result, err := statement.ExecContext(context.Background(), plan.arguments...)
		if err != nil {
			return nil, err
		}
		return affectedRowsEnvelope(rowsAffected(result)), nil
	}
	rows, err := statement.QueryContext(context.Background(), plan.arguments...)
	if err != nil {
		return nil, err
	}
	defer cleanupInto(&err, rows.Close)
	return readFirstResultSet(rows, op, rowLimit)
}

func describeParameters(parameters []hdb.ParameterType) []parameterType {
	described := make([]parameterType, len(parameters))
	for index, parameter := range parameters {
		described[index] = describeParameter(parameter)
	}
	return described
}

func rowsAffected(result sql.Result) int64 {
	count, err := result.RowsAffected()
	if err != nil {
		return 0
	}
	return count
}

func readFirstResultSet(rows *sql.Rows, op *operation, rowLimit int) (*resultEnvelope, error) {
	found, err := moveToFirstResultSet(rows)
	if err != nil {
		return nil, err
	}
	if !found {
		return affectedRowsEnvelope(0), nil
	}
	return readResultSet(rows, op, rowLimit)
}

func moveToFirstResultSet(rows *sql.Rows) (bool, error) {
	for {
		columns, err := rows.Columns()
		if err != nil {
			return false, err
		}
		if len(columns) > 0 {
			return true, nil
		}
		if !rows.NextResultSet() {
			return false, rows.Err()
		}
	}
}

func readResultSet(rows *sql.Rows, op *operation, rowLimit int) (*resultEnvelope, error) {
	columns, err := describeColumns(rows)
	if err != nil {
		return nil, err
	}
	envelope := tabularEnvelope(columns)
	reader := &resultReader{rows: rows, columns: columns, op: op}
	collected := &collectedRows{limit: rowLimit}
	ended, err := reader.read(collected)
	if err != nil {
		return nil, err
	}
	envelope.rows = collected.rows
	envelope.isTruncated = !ended
	envelope.truncatedLobCount = collected.truncatedLobs
	return envelope, nil
}

type rowSink interface {
	full() bool
	add(row []cell, truncatedLobs int)
}

type resultReader struct {
	rows    *sql.Rows
	columns []columnInfo
	op      *operation
	// Next has moved to a row that no sink has taken yet, so the next read starts with it.
	pending bool
}

// The bool is true once the result set has no rows left.
func (r *resultReader) read(sink rowSink) (bool, error) {
	for {
		if !r.pending {
			if !r.rows.Next() {
				return true, r.rows.Err()
			}
			r.pending = true
		}
		if r.op.stopped() {
			return false, errOperationStopped
		}
		if sink.full() {
			return false, nil
		}
		row, truncatedLobs, err := scanRow(r.rows, r.columns, r.op)
		if err != nil {
			return false, err
		}
		r.pending = false
		sink.add(row, truncatedLobs)
	}
}

type collectedRows struct {
	limit         int
	rows          [][]cell
	truncatedLobs int
}

func (c *collectedRows) full() bool {
	return c.limit > 0 && len(c.rows) >= c.limit
}

func (c *collectedRows) add(row []cell, truncatedLobs int) {
	c.rows = append(c.rows, row)
	c.truncatedLobs += truncatedLobs
}

func describeColumns(rows *sql.Rows) (columns []columnInfo, err error) {
	defer func() {
		if recovered := recover(); recovered != nil {
			columns = nil
			err = internalError(fmt.Sprintf("unsupported column type: %v", recovered))
		}
	}()
	columnTypes, err := rows.ColumnTypes()
	if err != nil {
		return nil, err
	}
	columns = make([]columnInfo, len(columnTypes))
	for index, columnType := range columnTypes {
		columns[index] = describeColumn(columnType)
	}
	return columns, nil
}

func scanRow(rows *sql.Rows, columns []columnInfo, op *operation) ([]cell, int, error) {
	values := make([]any, len(columns))
	lobs := make([]*lobCell, len(columns))
	destinations := make([]any, len(columns))
	for index, column := range columns {
		if column.isLob() {
			lobs[index] = newLobCell(lobCellLimit, op.stopped)
			destinations[index] = lobs[index]
			continue
		}
		destinations[index] = &values[index]
	}
	if err := rows.Scan(destinations...); err != nil {
		return nil, 0, err
	}
	row := make([]cell, len(columns))
	truncatedLobs := 0
	for index, column := range columns {
		lob := lobs[index]
		if lob == nil {
			row[index] = formatValue(values[index], column)
			continue
		}
		row[index] = lob.cell(column)
		if lob.truncated {
			truncatedLobs++
		}
	}
	return row, truncatedLobs, nil
}

```

### Core Architecture Module: `apple/Packages/TableProCore/Package.swift`
```
// swift-tools-version: 6.0

import PackageDescription

// The plugins and the iOS app compile this code under SWIFT_APPROACHABLE_CONCURRENCY and MemberImportVisibility.
let pluginCoreSettings: [SwiftSetting] = [
    .enableUpcomingFeature("NonisolatedNonsendingByDefault"),
    .enableUpcomingFeature("InferIsolatedConformances"),
    .enableUpcomingFeature("MemberImportVisibility")
]

let package = Package(
    name: "TableProCore",
    platforms: [
        .macOS(.v13),
        .iOS(.v17)
    ],
    products: [
        .library(name: "TableProCoreTypes", targets: ["TableProCoreTypes"]),
        .library(name: "TableProGeometry", targets: ["TableProGeometry"]),
        .library(name: "TableProTheme", targets: ["TableProTheme"]),
        .library(name: "TableProPluginKit", targets: ["TableProPluginKit"]),
        .library(name: "TableProModels", targets: ["TableProModels"]),
        .library(name: "TableProImport", targets: ["TableProImport"]),
        .library(name: "TableProDatabase", targets: ["TableProDatabase"]),
        .library(name: "TableProQuery", targets: ["TableProQuery"]),
        .library(name: "TableProSyncTransport", targets: ["TableProSyncTransport"]),
        .library(name: "TableProUIModels", targets: ["TableProUIModels"]),
        .library(name: "TableProSync", targets: ["TableProSync"]),
        .library(name: "TableProMSSQLCore", targets: ["TableProMSSQLCore"]),
        .library(name: "TableProKerberos", targets: ["TableProKerberos"]),
        .library(name: "TableProTeradataCore", targets: ["TableProTeradataCore"]),
        .library(name: "TableProTrinoCore", targets: ["TableProTrinoCore"]),
        .library(name: "TableProDamengCore", targets: ["TableProDamengCore"]),
        .library(name: "TableProTLSClientIdentity", targets: ["TableProTLSClientIdentity"]),
        .library(name: "TableProTLSTestFixtures", targets: ["TableProTLSTestFixtures"]),
        .library(name: "TableProGoogleCloud", targets: ["TableProGoogleCloud"]),
        .library(name: "TableProSpannerCore", targets: ["TableProSpannerCore"]),
        .library(name: "TableProWeaviateCore", targets: ["TableProWeaviateCore"]),
        .library(name: "TableProWeaviateClient", targets: ["TableProWeaviateClient"]),
        .library(name: "TableProQdrantCore", targets: ["TableProQdrantCore"]),
        .library(name: "TableProQdrantClient", targets: ["TableProQdrantClient"]),
        .library(name: "TableProInfluxDBCore", targets: ["TableProInfluxDBCore"]),
        .library(name: "TableProNeo4jCore", targets: ["TableProNeo4jCore"]),
        .library(name: "TableProFirebaseCore", targets: ["TableProFirebaseCore"]),
        .library(name: "TableProFirebaseClient", targets: ["TableProFirebaseClient"]),
        .library(name: "TableProBigtableCore", targets: ["TableProBigtableCore"]),
        .library(name: "TableProNumberFormatting", targets: ["TableProNumberFormatting"]),
        .library(name: "TableProDocumentPath", targets: ["TableProDocumentPath"]),
        .library(name: "TableProJavaScriptText", targets: ["TableProJavaScriptText"]),
        .library(name: "TableProLogRedaction", targets: ["TableProLogRedaction"]),
        .library(name: "TableProR2SQLCore", targets: ["TableProR2SQLCore"]),
        .library(name: "TableProConnectionLibrary", targets: ["TableProConnectionLibrary"]),
        .library(name: "TableProSQLGrammar", targets: ["TableProSQLGrammar"]),
        .library(name: "TableProSQLFile", targets: ["TableProSQLFile"]),
        .library(name: "TableProSQLQuoting", targets: ["TableProSQLQuoting"]),
        .library(name: "TableProProcess", targets: ["TableProProcess"]),
        .library(name: "TableProSQLVocabulary", targets: ["TableProSQLVocabulary"]),
        .library(name: "TableProAutocomplete", targets: ["TableProAutocomplete"]),
        .library(name: "TableProSSHTransport", targets: ["TableProSSHTransport"]),
        .library(name: "CSQLite", targets: ["CSQLite"]),
        .library(name: "TableProSQLiteCore", targets: ["TableProSQLiteCore"]),
        .library(name: "TableProTabularIO", targets: ["TableProTabularIO"]),
        .library(name: "TableProTabular", targets: ["TableProTabular"]),
        .library(name: "TableProMySQLCore", targets: ["TableProMySQLCore"]),
        .library(name: "TableProPostgreSQLCore", targets: ["TableProPostgreSQLCore"]),
        .library(name: "TableProRedisCore", targets: ["TableProRedisCore"]),
        .library(name: "TableProMemcachedCore", targets: ["TableProMemcachedCore"]),
        .library(name: "TableProHTTP", targets: ["TableProHTTP"]),
        .library(name: "TableProSnowflakeCore", targets: ["TableProSnowflakeCore"]),
        .library(name: "TableProTestSupport", targets: ["TableProTestSupport"]),
        .library(name: "TableProWireIO", targets: ["TableProWireIO"]),
        .library(name: "TableProGzip", targets: ["TableProGzip"]),
        .library(name: "TableProKafkaCore", targets: ["TableProKafkaCore"]),
        .library(name: "TableProCassandraCore", targets: ["TableProCassandraCore"]),
        .library(name: "TableProEtcdCore", targets: ["TableProEtcdCore"]),
        .library(name: "TableProElasticsearchCore", targets: ["TableProElasticsearchCore"]),
        .library(name: "TableProDuckDBCore", targets: ["TableProDuckDBCore"])
    ],
    // Kafka brokers hand back whatever codec the producer stored, and macOS has no zstd.
    dependencies: [
        .package(url: "https://github.com/facebook/zstd", from: "1.5.0")
    ],
    targets: [
        .target(
            name: "TableProNumberFormatting",
            dependencies: [],
            path: "Sources/TableProNumberFormatting"
        ),
        .target(
            name: "TableProDocumentPath",
            dependencies: [],
            path: "Sources/TableProDocumentPath"
        ),
        .target(
            name: "TableProJavaScriptText",
            dependencies: [],
            path: "Sources/TableProJavaScriptText"
        ),
        .target(
            name: "TableProLogRedaction",
            dependencies: [],
            path: "Sources/TableProLogRedaction"
        ),
        .target(
            name: "TableProCoreTypes",
            dependencies: [],
            path: "Sources/TableProCoreTypes"
        ),
        .target(
            name: "TableProGeometry",
            dependencies: [],
            path: "Sources/TableProGeometry"
        ),
        .target(
            name: "TableProTheme",
            dependencies: [],
            path: "Sources/TableProTheme"
        ),
        .target(
            name: "TableProPluginKit",
            dependencies: [],
            path: "Sources/TableProPluginKit"
        ),
        .target(
            name: "TableProModels",
            dependencies: ["TableProPluginKit", "TableProCoreTypes", "TableProSSHTransport"],
            path: "Sources/TableProModels"
        ),
        .target(
            name: "TableProImport",
            dependencies: ["TableProConnectionLibrary", "TableProCoreTypes", "TableProSSHTransport"],
            path: "Sources/TableProImport"
        ),
        .target(
            name: "TableProDatabase",
            dependencies: ["TableProModels", "TableProCoreTypes", "TableProPluginKit", "TableProSQLGrammar", "TableProSQLQuoting", "TableProSSHTransport"],
            path: "Sources/TableProDatabase"
        ),
        .target(
            name: "TableProQuery",
            dependencies: [
                "TableProModels", "TableProPluginKit", "TableProCoreTypes", "TableProSQLGrammar", "TableProSQLQuoting",
                "TableProRedisCore"
            ],
            path: "Sources/TableProQuery"
        ),
        .target(
            name: "TableProSyncTransport",
            dependencies: [],
            path: "Sources/TableProSyncTransport"
        ),
        .target(
            name: "TableProUIModels",
            dependencies: [],
            path: "Sources/TableProUIModels"
        ),
        .target(
            name: "TableProSync",
            dependencies: ["TableProSyncTransport", "TableProModels", "TableProCoreTypes", "TableProConnectionLibrary"],
            path: "Sources/TableProSync"
        ),
        .target(
            name: "TableProMSSQLCore",
            dependencies: ["TableProCoreTypes", "TableProSQLGrammar", "TableProSQLQuoting"],
            path: "Sources/TableProMSSQLCore"
        ),
        .target(
            name: "TableProKerberos",
            dependencies: ["TableProCoreTypes"],
            path: "Sources/TableProKerberos"
        ),
        .target(
            name: "TableProTeradataCore",
            dependencies: ["TableProSQLQuoting", "TableProWireIO"],
            path: "Sources/TableProTeradataCore"
        ),
        .target(
            name: "TableProTrinoCore",
            dependencies: ["TableProSQLGrammar", "TableProSQLQuoting", "TableProTLSClientIdentity", "TableProHTTP"],
            path: "Sources/TableProTrinoCore"
        ),
        .target(
            name: "TableProDamengCore",
            dependencies: ["TableProSQLGrammar"],
            path: "Sources/TableProDamengCore",
            swiftSettings: pluginCoreSettings
        ),
        .target(
            name: "TableProTLSClientIdentity",
            dependencies: [],
            path: "Sources/TableProTLSClientIdentity"
        ),
        .target(
            name: "TableProTLSTestFixtures",
            dependencies: [],
            path: "Tests/TableProTLSTestFixtures"
        ),
        .target(
            name: "TableProTestSupport",
            dependencies: [],
            path: "Tests/TableProTestSupport"
        ),
        .target(
            name: "TableProGoogleCloud",
            dependencies: ["TableProHTTP", "TableProSQLQuoting", "TableProWireIO"],
            path: "Sources/TableProGoogleCloud"
        ),
        .target(
            name: "TableProSpannerCore",
            dependencies: ["TableProGoogleCloud", "TableProSQLQuoting"],
            path: "Sources/TableProSpannerCore"
        ),
        .
```

### Core Architecture Module: `apple/Packages/TableProCore/Sources/CSQLite/include/sqlite3.h`
```
/*
** 2001-09-15
**
** The author disclaims copyright to this source code.  In place of
** a legal notice, here is a blessing:
**
**    May you do good and not evil.
**    May you find forgiveness for yourself and forgive others.
**    May you share freely, never taking more than you give.
**
*************************************************************************
** This header file defines the interface that the SQLite library
** presents to client programs.  If a C-function, structure, datatype,
** or constant definition does not appear in this file, then it is
** not a published API of SQLite, is subject to change without
** notice, and should not be referenced by programs that use SQLite.
**
** Some of the definitions that are in this file are marked as
** "experimental".  Experimental interfaces are normally new
** features recently added to SQLite.  We do not anticipate changes
** to experimental interfaces but reserve the right to make minor changes
** if experience from use "in the wild" suggest such changes are prudent.
**
** The official C-language API documentation for SQLite is derived
** from comments in this file.  This file is the authoritative source
** on how SQLite interfaces are supposed to operate.
**
** The name of this file under configuration management is "sqlite.h.in".
** The makefile makes some minor changes to this file (such as inserting
** the version number) and changes its name to "sqlite3.h" as
** part of the build process.
*/
#ifndef SQLITE3_H
#define SQLITE3_H
#include <stdarg.h>     /* Needed for the definition of va_list */

/*
** Make sure we can call this stuff from C++.
*/
#ifdef __cplusplus
extern "C" {
#endif


/*
** Facilitate override of interface linkage and calling conventions.
** Be aware that these macros may not be used within this particular
** translation of the amalgamation and its associated header file.
**
** The SQLITE_EXTERN and SQLITE_API macros are used to instruct the
** compiler that the target identifier should have external linkage.
**
** The SQLITE_CDECL macro is used to set the calling convention for
** public functions that accept a variable number of arguments.
**
** The SQLITE_APICALL macro is used to set the calling convention for
** public functions that accept a fixed number of arguments.
**
** The SQLITE_STDCALL macro is no longer used and is now deprecated.
**
** The SQLITE_CALLBACK macro is used to set the calling convention for
** function pointers.
**
** The SQLITE_SYSAPI macro is used to set the calling convention for
** functions provided by the operating system.
**
** Currently, the SQLITE_CDECL, SQLITE_APICALL, SQLITE_CALLBACK, and
** SQLITE_SYSAPI macros are used only when building for environments
** that require non-default calling conventions.
*/
#ifndef SQLITE_EXTERN
# define SQLITE_EXTERN extern
#endif
#ifndef SQLITE_API
# define SQLITE_API
#endif
#ifndef SQLITE_CDECL
# define SQLITE_CDECL
#endif
#ifndef SQLITE_APICALL
# define SQLITE_APICALL
#endif
#ifndef SQLITE_STDCALL
# define SQLITE_STDCALL SQLITE_APICALL
#endif
#ifndef SQLITE_CALLBACK
# define SQLITE_CALLBACK
#endif
#ifndef SQLITE_SYSAPI
# define SQLITE_SYSAPI
#endif

/*
** These no-op macros are used in front of interfaces to mark those
** interfaces as either deprecated or experimental.  New applications
** should not use deprecated interfaces - they are supported for backwards
** compatibility only.  Application writers should be aware that
** experimental interfaces are subject to change in point releases.
**
** These macros used to resolve to various kinds of compiler magic that
** would generate warning messages when they were used.  But that
** compiler magic ended up generating such a flurry of bug reports
** that we have taken it all out and gone back to using simple
** noop macros.
*/
#define SQLITE_DEPRECATED
#define SQLITE_EXPERIMENTAL

/*
** Ensure these symbols were not defined by some previous header file.
*/
#ifdef SQLITE_VERSION
# undef SQLITE_VERSION
#endif
#ifdef SQLITE_VERSION_NUMBER
# undef SQLITE_VERSION_NUMBER
#endif

/*
** CAPI3REF: Compile-Time Library Version Numbers
**
** ^(The [SQLITE_VERSION] C preprocessor macro in the sqlite3.h header
** evaluates to a string literal that is the SQLite version in the
** format "X.Y.Z" where X is the major version number (always 3 for
** SQLite3) and Y is the minor version number and Z is the release number.)^
** ^(The [SQLITE_VERSION_NUMBER] C preprocessor macro resolves to an integer
** with the value (X*1000000 + Y*1000 + Z) where X, Y, and Z are the same
** numbers used in [SQLITE_VERSION].)^
** The SQLITE_VERSION_NUMBER for any given release of SQLite will also
** be larger than the release from which it is derived.  Either Y will
** be held constant and Z will be incremented or else Y will be incremented
** and Z will be reset to zero.
**
** Since [version 3.6.18] ([dateof:3.6.18]),
** SQLite source code has been stored in the
** <a href="http://fossil-scm.org/">Fossil configuration management
** system</a>.  ^The SQLITE_SOURCE_ID macro evaluates to
** a string which identifies a particular check-in of SQLite
** within its configuration management system.  ^The SQLITE_SOURCE_ID
** string contains the date and time of the check-in (UTC) and a SHA1
** or SHA3-256 hash of the entire source tree.  If the source code has
** been edited in any way since it was last checked in, then the last
** four hexadecimal digits of the hash may be modified.
**
** See also: [sqlite3_libversion()],
** [sqlite3_libversion_number()], [sqlite3_sourceid()],
** [sqlite_version()] and [sqlite_source_id()].
*/
#define SQLITE_VERSION        "3.53.4"
#define SQLITE_VERSION_NUMBER 3053004
#define SQLITE_SOURCE_ID      "2026-07-24 19:02:57 bf7c7f30031888f4e796e429ab3978879485813aaca6f641c7b33e4e09459bcc"
#define SQLITE_SCM_BRANCH     "branch-3.53"
#define SQLITE_SCM_TAGS       "release version-3.53.4"
#define SQLITE_SCM_DATETIME   "2026-07-24T19:02:57.525Z"

/*
** CAPI3REF: Run-Time Library Version Numbers
** KEYWORDS: sqlite3_version sqlite3_sourceid
**
** These interfaces provide the same information as the [SQLITE_VERSION],
** [SQLITE_VERSION_NUMBER], and [SQLITE_SOURCE_ID] C preprocessor macros
** but are associated with the library instead of the header file.  ^(Cautious
** programmers might include assert() statements in their application to
** verify that values returned by these interfaces match the macros in
** the header, and thus ensure that the application is
** compiled with matching library and header files.
**
** <blockquote><pre>
** assert( sqlite3_libversion_number()==SQLITE_VERSION_NUMBER );
** assert( strncmp(sqlite3_sourceid(),SQLITE_SOURCE_ID,80)==0 );
** assert( strcmp(sqlite3_libversion(),SQLITE_VERSION)==0 );
** </pre></blockquote>)^
**
** ^The sqlite3_version[] string constant contains the text of the
** [SQLITE_VERSION] macro.  ^The sqlite3_libversion() function returns a
** pointer to the sqlite3_version[] string constant.  The sqlite3_libversion()
** function is provided for use in DLLs since DLL users usually do not have
** direct access to string constants within the DLL.  ^The
** sqlite3_libversion_number() function returns an integer equal to
** [SQLITE_VERSION_NUMBER].  ^(The sqlite3_sourceid() function returns
** a pointer to a string constant whose value is the same as the
** [SQLITE_SOURCE_ID] C preprocessor macro.  Except if SQLite is built
** using an edited copy of [the amalgamation], then the last four characters
** of the hash might be different from [SQLITE_SOURCE_ID].)^
**
** See also: [sqlite_version()] and [sqlite_source_id()].
*/
SQLITE_API SQLITE_EXTERN const char sqlite3_version[];
SQLITE_API const char *sqlite3_libversion(void);
SQLITE_API const char *sqlite3_sourceid(void);
SQLITE_API int sqlite3_libversion_number(void);

/*
** CAPI3REF: Run-Time Library Compilation Options Diagnostics
**
** ^The sqlite3_compileoption_used() function returns 0 or 1
** indicating whether the specified option was defined at
** compile time.  ^The SQLITE_ prefix may be omitted from the
** option name passed to sqlite3_compileoption_used().
**
** ^The sqlite3_compileoption_get() function allows iterating
** over the list of options that were defined at compile time by
** returning the N-th compile time option string.  ^If N is out of range,
** sqlite3_compileoption_get() returns a NULL pointer.  ^The SQLITE_
** prefix is omitted from any strings returned by
** sqlite3_compileoption_get().
**
** ^Support for the diagnostic functions sqlite3_compileoption_used()
** and sqlite3_compileoption_get() may be omitted by specifying the
** [SQLITE_OMIT_COMPILEOPTION_DIAGS] option at compile time.
**
** See also: SQL functions [sqlite_compileoption_used()] and
** [sqlite_compileoption_get()] and the [compile_options pragma].
*/
#ifndef SQLITE_OMIT_COMPILEOPTION_DIAGS
SQLITE_API int sqlite3_compileoption_used(const char *zOptName);
SQLITE_API const char *sqlite3_compileoption_get(int N);
#else
# define sqlite3_compileoption_used(X) 0
# define sqlite3_compileoption_get(X)  ((void*)0)
#endif

/*
** CAPI3REF: Test To See If The Library Is Threadsafe
**
** ^The sqlite3_threadsafe() function returns zero if and only if
** SQLite was compiled with mutexing code omitted due to the
** [SQLITE_THREADSAFE] compile-time option being set to 0.
**
** SQLite can be compiled with or without mutexes.  When
** the [SQLITE_THREADSAFE] C preprocessor macro is 1 or 2, mutexes
** are enabled and SQLite is threadsafe.  When the
** [SQLITE_THREADSAFE] macro is 0,
** the mutexes are omitted.  Without the mutexes, it is not safe
** to use SQLite concurrently from more than one thread.
**
** Enabling mutexes incurs a measurable performance penalty.
** So if speed is of utmost importance, it makes sense to disable
** the mutexes.  But for maximum safety, mutexes should be enabled.
** ^The default behavior is for mutexes to be enabled.
**
** This interface can be used by an application to make sure that the
** version of SQLite that it is li
```

### Core Architecture Module: `apple/Packages/TableProCore/Sources/CSQLite/include/sqlite3ext.h`
```
/*
** 2006 June 7
**
** The author disclaims copyright to this source code.  In place of
** a legal notice, here is a blessing:
**
**    May you do good and not evil.
**    May you find forgiveness for yourself and forgive others.
**    May you share freely, never taking more than you give.
**
*************************************************************************
** This header file defines the SQLite interface for use by
** shared libraries that want to be imported as extensions into
** an SQLite instance.  Shared libraries that intend to be loaded
** as extensions by SQLite should #include this file instead of 
** sqlite3.h.
*/
#ifndef SQLITE3EXT_H
#define SQLITE3EXT_H
#include "sqlite3.h"

/*
** The following structure holds pointers to all of the SQLite API
** routines.
**
** WARNING:  In order to maintain backwards compatibility, add new
** interfaces to the end of this structure only.  If you insert new
** interfaces in the middle of this structure, then older different
** versions of SQLite will not be able to load each other's shared
** libraries!
*/
struct sqlite3_api_routines {
  void * (*aggregate_context)(sqlite3_context*,int nBytes);
  int  (*aggregate_count)(sqlite3_context*);
  int  (*bind_blob)(sqlite3_stmt*,int,const void*,int n,void(*)(void*));
  int  (*bind_double)(sqlite3_stmt*,int,double);
  int  (*bind_int)(sqlite3_stmt*,int,int);
  int  (*bind_int64)(sqlite3_stmt*,int,sqlite_int64);
  int  (*bind_null)(sqlite3_stmt*,int);
  int  (*bind_parameter_count)(sqlite3_stmt*);
  int  (*bind_parameter_index)(sqlite3_stmt*,const char*zName);
  const char * (*bind_parameter_name)(sqlite3_stmt*,int);
  int  (*bind_text)(sqlite3_stmt*,int,const char*,int n,void(*)(void*));
  int  (*bind_text16)(sqlite3_stmt*,int,const void*,int,void(*)(void*));
  int  (*bind_value)(sqlite3_stmt*,int,const sqlite3_value*);
  int  (*busy_handler)(sqlite3*,int(*)(void*,int),void*);
  int  (*busy_timeout)(sqlite3*,int ms);
  int  (*changes)(sqlite3*);
  int  (*close)(sqlite3*);
  int  (*collation_needed)(sqlite3*,void*,void(*)(void*,sqlite3*,
                           int eTextRep,const char*));
  int  (*collation_needed16)(sqlite3*,void*,void(*)(void*,sqlite3*,
                             int eTextRep,const void*));
  const void * (*column_blob)(sqlite3_stmt*,int iCol);
  int  (*column_bytes)(sqlite3_stmt*,int iCol);
  int  (*column_bytes16)(sqlite3_stmt*,int iCol);
  int  (*column_count)(sqlite3_stmt*pStmt);
  const char * (*column_database_name)(sqlite3_stmt*,int);
  const void * (*column_database_name16)(sqlite3_stmt*,int);
  const char * (*column_decltype)(sqlite3_stmt*,int i);
  const void * (*column_decltype16)(sqlite3_stmt*,int);
  double  (*column_double)(sqlite3_stmt*,int iCol);
  int  (*column_int)(sqlite3_stmt*,int iCol);
  sqlite_int64  (*column_int64)(sqlite3_stmt*,int iCol);
  const char * (*column_name)(sqlite3_stmt*,int);
  const void * (*column_name16)(sqlite3_stmt*,int);
  const char * (*column_origin_name)(sqlite3_stmt*,int);
  const void * (*column_origin_name16)(sqlite3_stmt*,int);
  const char * (*column_table_name)(sqlite3_stmt*,int);
  const void * (*column_table_name16)(sqlite3_stmt*,int);
  const unsigned char * (*column_text)(sqlite3_stmt*,int iCol);
  const void * (*column_text16)(sqlite3_stmt*,int iCol);
  int  (*column_type)(sqlite3_stmt*,int iCol);
  sqlite3_value* (*column_value)(sqlite3_stmt*,int iCol);
  void * (*commit_hook)(sqlite3*,int(*)(void*),void*);
  int  (*complete)(const char*sql);
  int  (*complete16)(const void*sql);
  int  (*create_collation)(sqlite3*,const char*,int,void*,
                           int(*)(void*,int,const void*,int,const void*));
  int  (*create_collation16)(sqlite3*,const void*,int,void*,
                             int(*)(void*,int,const void*,int,const void*));
  int  (*create_function)(sqlite3*,const char*,int,int,void*,
                          void (*xFunc)(sqlite3_context*,int,sqlite3_value**),
                          void (*xStep)(sqlite3_context*,int,sqlite3_value**),
                          void (*xFinal)(sqlite3_context*));
  int  (*create_function16)(sqlite3*,const void*,int,int,void*,
                            void (*xFunc)(sqlite3_context*,int,sqlite3_value**),
                            void (*xStep)(sqlite3_context*,int,sqlite3_value**),
                            void (*xFinal)(sqlite3_context*));
  int (*create_module)(sqlite3*,const char*,const sqlite3_module*,void*);
  int  (*data_count)(sqlite3_stmt*pStmt);
  sqlite3 * (*db_handle)(sqlite3_stmt*);
  int (*declare_vtab)(sqlite3*,const char*);
  int  (*enable_shared_cache)(int);
  int  (*errcode)(sqlite3*db);
  const char * (*errmsg)(sqlite3*);
  const void * (*errmsg16)(sqlite3*);
  int  (*exec)(sqlite3*,const char*,sqlite3_callback,void*,char**);
  int  (*expired)(sqlite3_stmt*);
  int  (*finalize)(sqlite3_stmt*pStmt);
  void  (*free)(void*);
  void  (*free_table)(char**result);
  int  (*get_autocommit)(sqlite3*);
  void * (*get_auxdata)(sqlite3_context*,int);
  int  (*get_table)(sqlite3*,const char*,char***,int*,int*,char**);
  int  (*global_recover)(void);
  void  (*interruptx)(sqlite3*);
  sqlite_int64  (*last_insert_rowid)(sqlite3*);
  const char * (*libversion)(void);
  int  (*libversion_number)(void);
  void *(*malloc)(int);
  char * (*mprintf)(const char*,...);
  int  (*open)(const char*,sqlite3**);
  int  (*open16)(const void*,sqlite3**);
  int  (*prepare)(sqlite3*,const char*,int,sqlite3_stmt**,const char**);
  int  (*prepare16)(sqlite3*,const void*,int,sqlite3_stmt**,const void**);
  void * (*profile)(sqlite3*,void(*)(void*,const char*,sqlite_uint64),void*);
  void  (*progress_handler)(sqlite3*,int,int(*)(void*),void*);
  void *(*realloc)(void*,int);
  int  (*reset)(sqlite3_stmt*pStmt);
  void  (*result_blob)(sqlite3_context*,const void*,int,void(*)(void*));
  void  (*result_double)(sqlite3_context*,double);
  void  (*result_error)(sqlite3_context*,const char*,int);
  void  (*result_error16)(sqlite3_context*,const void*,int);
  void  (*result_int)(sqlite3_context*,int);
  void  (*result_int64)(sqlite3_context*,sqlite_int64);
  void  (*result_null)(sqlite3_context*);
  void  (*result_text)(sqlite3_context*,const char*,int,void(*)(void*));
  void  (*result_text16)(sqlite3_context*,const void*,int,void(*)(void*));
  void  (*result_text16be)(sqlite3_context*,const void*,int,void(*)(void*));
  void  (*result_text16le)(sqlite3_context*,const void*,int,void(*)(void*));
  void  (*result_value)(sqlite3_context*,sqlite3_value*);
  void * (*rollback_hook)(sqlite3*,void(*)(void*),void*);
  int  (*set_authorizer)(sqlite3*,int(*)(void*,int,const char*,const char*,
                         const char*,const char*),void*);
  void  (*set_auxdata)(sqlite3_context*,int,void*,void (*)(void*));
  char * (*xsnprintf)(int,char*,const char*,...);
  int  (*step)(sqlite3_stmt*);
  int  (*table_column_metadata)(sqlite3*,const char*,const char*,const char*,
                                char const**,char const**,int*,int*,int*);
  void  (*thread_cleanup)(void);
  int  (*total_changes)(sqlite3*);
  void * (*trace)(sqlite3*,void(*xTrace)(void*,const char*),void*);
  int  (*transfer_bindings)(sqlite3_stmt*,sqlite3_stmt*);
  void * (*update_hook)(sqlite3*,void(*)(void*,int ,char const*,char const*,
                                         sqlite_int64),void*);
  void * (*user_data)(sqlite3_context*);
  const void * (*value_blob)(sqlite3_value*);
  int  (*value_bytes)(sqlite3_value*);
  int  (*value_bytes16)(sqlite3_value*);
  double  (*value_double)(sqlite3_value*);
  int  (*value_int)(sqlite3_value*);
  sqlite_int64  (*value_int64)(sqlite3_value*);
  int  (*value_numeric_type)(sqlite3_value*);
  const unsigned char * (*value_text)(sqlite3_value*);
  const void * (*value_text16)(sqlite3_value*);
  const void * (*value_text16be)(sqlite3_value*);
  const void * (*value_text16le)(sqlite3_value*);
  int  (*value_type)(sqlite3_value*);
  char *(*vmprintf)(const char*,va_list);
  /* Added ??? */
  int (*overload_function)(sqlite3*, const char *zFuncName, int nArg);
  /* Added by 3.3.13 */
  int (*prepare_v2)(sqlite3*,const char*,int,sqlite3_stmt**,const char**);
  int (*prepare16_v2)(sqlite3*,const void*,int,sqlite3_stmt**,const void**);
  int (*clear_bindings)(sqlite3_stmt*);
  /* Added by 3.4.1 */
  int (*create_module_v2)(sqlite3*,const char*,const sqlite3_module*,void*,
                          void (*xDestroy)(void *));
  /* Added by 3.5.0 */
  int (*bind_zeroblob)(sqlite3_stmt*,int,int);
  int (*blob_bytes)(sqlite3_blob*);
  int (*blob_close)(sqlite3_blob*);
  int (*blob_open)(sqlite3*,const char*,const char*,const char*,sqlite3_int64,
                   int,sqlite3_blob**);
  int (*blob_read)(sqlite3_blob*,void*,int,int);
  int (*blob_write)(sqlite3_blob*,const void*,int,int);
  int (*create_collation_v2)(sqlite3*,const char*,int,void*,
                             int(*)(void*,int,const void*,int,const void*),
                             void(*)(void*));
  int (*file_control)(sqlite3*,const char*,int,void*);
  sqlite3_int64 (*memory_highwater)(int);
  sqlite3_int64 (*memory_used)(void);
  sqlite3_mutex *(*mutex_alloc)(int);
  void (*mutex_enter)(sqlite3_mutex*);
  void (*mutex_free)(sqlite3_mutex*);
  void (*mutex_leave)(sqlite3_mutex*);
  int (*mutex_try)(sqlite3_mutex*);
  int (*open_v2)(const char*,sqlite3**,int,const char*);
  int (*release_memory)(int);
  void (*result_error_nomem)(sqlite3_context*);
  void (*result_error_toobig)(sqlite3_context*);
  int (*sleep)(int);
  void (*soft_heap_limit)(int);
  sqlite3_vfs *(*vfs_find)(const char*);
  int (*vfs_register)(sqlite3_vfs*,int);
  int (*vfs_unregister)(sqlite3_vfs*);
  int (*xthreadsafe)(void);
  void (*result_zeroblob)(sqlite3_context*,int);
  void (*result_error_code)(sqlite3_context*,int);
  int (*test_control)(int, ...);
  void (*randomness)(int,void*);
  sqlite3 *(*context_db_handle)(sqlite3_context*);
  int (*extended_result_codes)(sqlite3*,int);
  int (*limit)(sqlite3*,int,int);
  sqlite3_stmt *(*next_stmt)(sqlite3*,sqlite
```

### Core Architecture Module: `apple/Packages/TableProCore/Sources/CSQLite/include/tablepro_sqlite3.h`
```
#ifndef TABLEPRO_SQLITE3_H
#define TABLEPRO_SQLITE3_H

#include "sqlite3.h"

int tablepro_sqlite3_set_extension_loading(sqlite3 *db, int enabled, int *isEnabled);
int tablepro_sqlite3_set_defensive(sqlite3 *db, int enabled, int *isEnabled);

#endif

```

### Core Architecture Module: `apple/Packages/TableProCore/Sources/CSQLite/tablepro_sqlite3.c`
```
#include "tablepro_sqlite3.h"

int tablepro_sqlite3_set_extension_loading(sqlite3 *db, int enabled, int *isEnabled) {
    return sqlite3_db_config(db, SQLITE_DBCONFIG_ENABLE_LOAD_EXTENSION, enabled ? 1 : 0, isEnabled);
}

int tablepro_sqlite3_set_defensive(sqlite3 *db, int enabled, int *isEnabled) {
    return sqlite3_db_config(db, SQLITE_DBCONFIG_DEFENSIVE, enabled, isEnabled);
}

```

### Core Architecture Module: `apple/Packages/TableProCore/Sources/TableProAutocomplete/DerivedTableParser.swift`
```
import Foundation

struct DerivedTable: Equatable, Sendable {
    let alias: String
    let projection: DerivedProjection
    let isCommonTableExpression: Bool

    // What the statement text names, before the catalog expands a `*`.
    var columns: [String] {
        projection.columns { _ in nil }
    }
}

// A `*` stays a table until the provider can ask the catalog for its columns.
struct DerivedProjection: Hashable, Sendable {
    struct Table: Hashable, Sendable {
        let name: String
        let schema: String?
    }

    enum Entry: Hashable, Sendable {
        case column(String)
        case unnamed
        case allColumns(Table)
        case nested(DerivedProjection)
        // A USING join outputs its join columns once, ahead of what is left of each side.
        case excluding([String], DerivedProjection)
        // A NATURAL join does the same for the columns both sides share, which only the catalog can name.
        case natural(DerivedProjection, DerivedProjection)
    }

    var entries: [Entry]
    // `name (a, b) AS (...)` and `AS x(a, b)` rename the output by position and keep the rest.
    var declaredNames: [String] = []

    static let empty = DerivedProjection(entries: [])

    var tables: [Table] {
        entries.flatMap { entry -> [Table] in
            switch entry {
            case .allColumns(let table): return [table]
            case .nested(let projection), .excluding(_, let projection): return projection.tables
            case .natural(let left, let right): return left.tables + right.tables
            case .column, .unnamed: return []
            }
        }
    }

    func declaring(_ names: [String]) -> DerivedProjection {
        guard !names.isEmpty else { return self }
        guard declaredNames.isEmpty else { return DerivedProjection(entries: [.nested(self)], declaredNames: names) }
        return DerivedProjection(entries: entries, declaredNames: names)
    }

    // `expand` answers nil for a table it cannot read, whose width also hides where the declared names land. Names
    // stay case-sensitive, since `"Value"` and `"value"` are two columns.
    func columns(expanding expand: (Table) -> [String]?) -> [String] {
        var seen = Set<String>()
        return resolve(expand).names.compactMap { $0 }.filter { seen.insert($0).inserted }
    }

    private func resolve(_ expand: (Table) -> [String]?) -> (names: [String?], knownWidth: Int?) {
        var names: [String?] = []
        var knownWidth: Int?
        for entry in entries {
            switch entry {
            case .column(let name):
                names.append(name)
            case .unnamed:
                names.append(nil)
            case .allColumns(let table):
                if let columns = expand(table) {
                    names += columns.map { Optional($0) }
                } else if knownWidth == nil {
                    knownWidth = names.count
                }
            case .nested(let projection):
                let inner = projection.resolve(expand)
                if knownWidth == nil, let innerWidth = inner.knownWidth {
                    knownWidth = names.count + innerWidth
                }
                names += inner.names
            case .excluding(let excluded, let projection):
                let inner = projection.resolve(expand)
                let dropped = Set(excluded.map { $0.lowercased() })
                let keeps: (String?) -> Bool = { name in name.map { !dropped.contains($0.lowercased()) } ?? true }
                if knownWidth == nil, let innerWidth = inner.knownWidth {
                    knownWidth = names.count + inner.names[..<innerWidth].filter(keeps).count
                }
                names += inner.names.filter(keeps)
            case .natural(let left, let right):
                let lhs = left.resolve(expand)
                let rhs = right.resolve(expand)
                guard lhs.knownWidth == nil, rhs.knownWidth == nil else {
                    if knownWidth == nil { knownWidth = names.count }
                    names += lhs.names + rhs.names
                    continue
                }
                let rightNames = Set(rhs.names.compactMap { $0?.lowercased() })
                let shared = Set(lhs.names.compactMap { $0?.lowercased() }.filter { rightNames.contains($0) })
                let isShared: (String?) -> Bool = { name in name.map { shared.contains($0.lowercased()) } ?? false }
                names += lhs.names.filter(isShared) + lhs.names.filter { !isShared($0) } + rhs.names.filter { !isShared($0) }
            }
        }
        let known = knownWidth ?? names.count
        for (index, name) in declaredNames.enumerated() where index < known {
            names[index] = name
        }
        guard declaredNames.count > known else { return (names, knownWidth) }
        // A declared name past an unread `*` still names a column, only not which one it replaces.
        names.insert(contentsOf: declaredNames[known...].map { Optional($0) }, at: known)
        return (names, knownWidth.map { _ in declaredNames.count })
    }
}

// Read from the analyzer's code view, where comments and literal bodies are blank and quoted names are masked, so a
// parenthesis or quote inside one never counts, whatever the engine's quoting rules.
struct SQLTokenStream {
    enum Kind {
        case word, quoted, literal, number, openParen, closeParen, comma, dot, star, other
    }

    struct Token {
        let kind: Kind
        let range: NSRange
        let upper: String
        var partner: Int
    }

    let tokens: [Token]
    let original: NSString

    private static let space: unichar = 0x20
    private static let tab: unichar = 0x09
    private static let newline: unichar = 0x0A
    private static let verticalTab: unichar = 0x0B
    private static let formFeed: unichar = 0x0C
    private static let cr: unichar = 0x0D
    private static let noBreakSpace: unichar = 0xA0
    private static let dollar: unichar = 0x24
    private static let openParen: unichar = 0x28
    private static let closeParen: unichar = 0x29
    private static let star: unichar = 0x2A
    private static let comma: unichar = 0x2C
    private static let dot: unichar = 0x2E
    private static let underscore: unichar = 0x5F
    private static let singleQuote: unichar = 0x27
    private static let doubleQuote: unichar = 0x22
    private static let backtick: unichar = 0x60
    private static let openBracket: unichar = 0x5B
    private static let closeBracket: unichar = 0x5D

    init(code: NSString, original: NSString, bracketQuotes: Bool) {
        self.original = original
        let length = min(code.length, original.length)
        var tokens: [Token] = []
        var openParens: [Int] = []
        var index = 0
        while index < length {
            let unit = code.character(at: index)
            if Self.isWhitespace(unit) {
                index += 1
                continue
            }
            let start = index
            let kind: Kind
            if Self.isWordStart(unit) {
                index += 1
                while index < length, Self.isWordPart(code.character(at: index)) { index += 1 }
                kind = .word
            } else if unit >= 0x30 && unit <= 0x39 {
                index += 1
                while index < length, Self.isWordPart(code.character(at: index)) || code.character(at: index) == Self.dot {
                    index += 1
                }
                kind = .number
            } else if unit == Self.doubleQuote || unit == Self.backtick || (bracketQuotes && unit == Self.openBracket) {
                index = Self.end(closing: unit == Self.openBracket ? Self.closeBracket : unit, in: code, from: index, length)
                kind = .quoted
            } else if unit == Self.singleQuote {
                index = Self.end(closing: Self.singleQuote, in: code, from: index, length)
                kind = .literal
            } else {
                index += 1
                switch unit {
                case Self.openParen: kind = .openParen
                case Self.closeParen: kind = .closeParen
                case Self.comma: kind = .comma
                case Self.dot: kind = .dot
                case Self.star: kind = .star
                default: kind = .other
                }
            }
            let range = NSRange(location: start, length: index - start)
            let upper = kind == .word ? original.substring(with: range).uppercased() : ""
            tokens.append(Token(kind: kind, range: range, upper: upper, partner: -1))
            if kind == .openParen {
                openParens.append(tokens.count - 1)
            } else if kind == .closeParen, let open = openParens.popLast() {
                tokens[open].partner = tokens.count - 1
                tokens[tokens.count - 1].partner = open
            }
        }
        for open in openParens {
            tokens[open].partner = tokens.count
        }
        self.tokens = tokens
    }

    var count: Int { tokens.count }

    func text(_ index: Int) -> String {
        original.substring(with: tokens[index].range)
    }

    func isWord(_ index: Int, _ upper: String) -> Bool {
        index >= 0 && index < tokens.count && tokens[index].kind == .word && tokens[index].upper == upper
    }

    func isWord(_ index: Int, in words: Set<String>) -> Bool {
        index >= 0 && index < tokens.count && tokens[index].kind == .word && words.contains(tokens[index].upper)
    }

    func kind(_ index: Int) -> Kind? {
        index >= 0 && index < tokens.count ? tokens[index].kind : nil
    }

    func isName(_ index: Int) -> Bool {
        kind(index) == .word || kind(index) == .quoted
    }

    func name(_ index: Int) -> String {
        Self.unquoted(text(index))
    }

    // The index after an open parenthesis's partner, or the end when it never closes.
    func after(_ open: Int) -> Int {
        min(tokens[open].partner, tokens.count - 1) 
```

### Core Architecture Module: `apple/Packages/TableProCore/Sources/TableProAutocomplete/KeywordUppercaseHelper.swift`
```
import Foundation
import TableProSQLGrammar

public enum KeywordUppercaseHelper {
    public static func isWordBoundary(_ string: String) -> Bool {
        guard (string as NSString).length == 1, let ch = string.unicodeScalars.first else { return false }
        switch ch {
        case " ", "\t", "\n", "\r", "(", ")", ",", ";":
            return true
        default:
            return false
        }
    }

    static func isWordCharacter(_ ch: unichar) -> Bool {
        (ch >= 0x41 && ch <= 0x5A) || (ch >= 0x61 && ch <= 0x7A) ||
        (ch >= 0x30 && ch <= 0x39) || ch == 0x5F
    }

    // Read with the session's grammar from `codeStart`, a point known to sit in code such as the start of the statement:
    // a literal can open any distance back, and where it ends is the engine's rule.
    static func isInsideProtectedContext(
        _ text: NSString,
        at position: Int,
        from codeStart: Int = 0,
        grammar: SQLLexicalGrammar
    ) -> Bool {
        let length = text.length
        let runsExecutableComments = grammar.contains(.executableComments)
        var index = min(max(0, codeStart), position)
        while index < position {
            // The server runs the body of `/*! ... */`, so it is code.
            if runsExecutableComments, let opener = SqlLexer.executableCommentOpenerLength(text, at: index, length: length) {
                index += opener
                continue
            }
            guard let span = SQLNonCodeSpan.span(at: index, in: text, grammar: grammar) else {
                index += 1
                continue
            }
            if SQLContextAnalyzer.holds(span, cursor: position) { return true }
            index = max(span.end, index + 1)
        }
        return false
    }

    // Nil when the word is not a keyword, sits in a comment, a literal or a quoted name, or is already in the target case.
    // `codeStart` is where reading for a literal or comment may begin: a statement start the scanner found, or the top.
    // Finding it can cost a scan, so it is asked for only once the word is a keyword that would change.
    public static func keywordBeforePosition(
        _ text: NSString,
        at position: Int,
        uppercase: Bool = true,
        codeStart: @autoclosure () -> Int = 0,
        grammar: SQLLexicalGrammar
    ) -> (word: String, folded: String, range: NSRange)? {
        var wordStart = position
        while wordStart > 0 {
            let ch = text.character(at: wordStart - 1)
            guard isWordCharacter(ch) else { break }
            wordStart -= 1
        }

        let wordLength = position - wordStart
        guard wordLength > 0 else { return nil }

        let word = text.substring(with: NSRange(location: wordStart, length: wordLength))
        guard SQLKeywords.keywordSet.contains(word.lowercased()) else { return nil }

        let folded = uppercase ? word.uppercased() : word.lowercased()
        guard folded != word else { return nil }
        guard !isInsideProtectedContext(text, at: wordStart, from: codeStart(), grammar: grammar) else { return nil }

        return (word: word, folded: folded, range: NSRange(location: wordStart, length: wordLength))
    }
}

```

### Core Architecture Module: `apple/Packages/TableProCore/Sources/TableProAutocomplete/Mongo/MongoContextAnalyzer.swift`
```
import Foundation

public enum MongoCompletionPosition: Equatable, Sendable {
    case statementStart
    case databaseMember
    case collectionMethod(collection: String)
    case cursorMethod
    case filterDocument(collection: String?)
    case projectionDocument(collection: String?)
    case updateDocument
    case updatePipelineStage
    case plainDocument(collection: String?)
    case pipelineStage(collection: String?)
    case stageExpression(collection: String?)
    case suppressed
}

public struct MongoContext: Equatable, Sendable {
    public let position: MongoCompletionPosition
    public let prefix: String
    public let prefixRange: NSRange
}

public enum MongoContextAnalyzer {
    private static let openParen = UInt16(UnicodeScalar("(").value)
    private static let closeParen = UInt16(UnicodeScalar(")").value)
    private static let openBrace = UInt16(UnicodeScalar("{").value)
    private static let closeBrace = UInt16(UnicodeScalar("}").value)
    private static let openBracket = UInt16(UnicodeScalar("[").value)
    private static let closeBracket = UInt16(UnicodeScalar("]").value)
    private static let comma = UInt16(UnicodeScalar(",").value)
    private static let dot = UInt16(UnicodeScalar(".").value)
    private static let dollar = UInt16(UnicodeScalar("$").value)
    private static let underscore = UInt16(UnicodeScalar("_").value)
    private static let backslash = UInt16(UnicodeScalar("\\").value)
    private static let slash = UInt16(UnicodeScalar("/").value)
    private static let star = UInt16(UnicodeScalar("*").value)
    private static let newline = UInt16(UnicodeScalar("\n").value)
    private static let singleQuote = UInt16(UnicodeScalar("'").value)
    private static let doubleQuote = UInt16(UnicodeScalar("\"").value)
    private static let backtick = UInt16(UnicodeScalar("`").value)

    private struct Frame {
        let opener: UInt16
        let openIndex: Int
        let callee: String?
        var argumentIndex: Int
    }

    private struct ScanState {
        var frames: [Frame] = []
        var isInString = false
        var isInComment = false
    }

    // The scan reads from the start of the text, so a long script costs a linear pass, run off the main actor.
    @concurrent
    public static func analyze(_ text: String, cursor: Int) async -> MongoContext {
        analyze(text: text as NSString, cursor: cursor)
    }

    public static func analyze(text: NSString, cursor: Int) -> MongoContext {
        let bounded = max(0, min(cursor, text.length))
        let prefixRange = prefixRange(in: text, endingAt: bounded)
        let prefix = text.substring(with: prefixRange)
        let state = scan(text: text, upTo: prefixRange.location)

        return MongoContext(
            position: position(for: state, text: text, tokenStart: prefixRange.location),
            prefix: prefix,
            prefixRange: prefixRange
        )
    }

    public static func prefixRange(in text: NSString, endingAt offset: Int) -> NSRange {
        var start = max(0, min(offset, text.length))

        while start > 0 {
            let character = text.character(at: start - 1)
            guard isTokenCharacter(character) else { break }
            start -= 1
        }

        if start > 0, text.character(at: start - 1) == dollar {
            start -= 1
            if start > 0, text.character(at: start - 1) == dollar {
                start -= 1
            }
        }

        return NSRange(location: start, length: offset - start)
    }

    private static func isTokenCharacter(_ character: UInt16) -> Bool {
        (character >= 0x41 && character <= 0x5A)
            || (character >= 0x61 && character <= 0x7A)
            || (character >= 0x30 && character <= 0x39)
            || character == underscore
    }

    private static func isIdentifierStart(_ character: UInt16) -> Bool {
        (character >= 0x41 && character <= 0x5A) || (character >= 0x61 && character <= 0x7A)
            || character == underscore || character == dollar
    }

    private static func scan(text: NSString, upTo end: Int) -> ScanState {
        var units = [UInt16](repeating: 0, count: end)
        text.getCharacters(&units, range: NSRange(location: 0, length: end))
        var state = ScanState()
        var index = 0
        var stringDelimiter: UInt16 = 0
        var isInLineComment = false
        var isInBlockComment = false

        while index < end {
            let character = units[index]

            if isInLineComment {
                if character == newline { isInLineComment = false }
                index += 1
                continue
            }

            if isInBlockComment {
                if character == star, index + 1 < end, units[index + 1] == slash {
                    isInBlockComment = false
                    index += 2
                    continue
                }
                index += 1
                continue
            }

            if stringDelimiter != 0 {
                if character == backslash {
                    index += 2
                    continue
                }
                if character == stringDelimiter { stringDelimiter = 0 }
                index += 1
                continue
            }

            if character == slash, index + 1 < end {
                let next = units[index + 1]
                if next == slash {
                    isInLineComment = true
                    index += 2
                    continue
                }
                if next == star {
                    isInBlockComment = true
                    index += 2
                    continue
                }
            }

            if character == singleQuote || character == doubleQuote || character == backtick {
                stringDelimiter = character
                index += 1
                continue
            }

            switch character {
            case openParen:
                state.frames.append(
                    Frame(
                        opener: openParen,
                        openIndex: index,
                        callee: identifier(in: text, endingBefore: index),
                        argumentIndex: 0
                    )
                )
            case openBrace:
                state.frames.append(Frame(opener: openBrace, openIndex: index, callee: nil, argumentIndex: 0))
            case openBracket:
                state.frames.append(Frame(opener: openBracket, openIndex: index, callee: nil, argumentIndex: 0))
            case closeParen, closeBrace, closeBracket:
                if !state.frames.isEmpty { state.frames.removeLast() }
            case comma:
                if !state.frames.isEmpty { state.frames[state.frames.count - 1].argumentIndex += 1 }
            default:
                break
            }

            index += 1
        }

        state.isInString = stringDelimiter != 0
        state.isInComment = isInLineComment || isInBlockComment
        return state
    }

    private static func identifier(in text: NSString, endingBefore index: Int) -> String? {
        var end = index
        while end > 0, text.character(at: end - 1) == UInt16(UnicodeScalar(" ").value) {
            end -= 1
        }
        var start = end
        while start > 0, isTokenCharacter(text.character(at: start - 1)) {
            start -= 1
        }
        guard start < end, isIdentifierStart(text.character(at: start)) else { return nil }
        return text.substring(with: NSRange(location: start, length: end - start))
    }

    private static func position(for state: ScanState, text: NSString, tokenStart: Int) -> MongoCompletionPosition {
        if state.isInComment { return .suppressed }

        if state.frames.isEmpty, !state.isInString {
            return topLevelPosition(text: text, tokenStart: tokenStart)
        }

        guard let callFrameIndex = state.frames.lastIndex(where: { $0.opener == openParen }),
              let callee = state.frames[callFrameIndex].callee else {
            return state.isInString ? .suppressed : .statementStart
        }

        let argumentIndex = state.frames[callFrameIndex].argumentIndex
        let nested = Array(state.frames.suffix(from: callFrameIndex + 1))
        let collection = collectionName(in: text, endingBefore: state.frames[callFrameIndex].openIndex)

        if state.isInString, nested.isEmpty { return .suppressed }

        switch callee {
        case "find", "findOne":
            if argumentIndex == 0 { return .filterDocument(collection: collection) }
            if argumentIndex == 1 { return .projectionDocument(collection: collection) }
            return .suppressed
        case "countDocuments", "deleteOne", "deleteMany", "findOneAndDelete", "distinct":
            return argumentIndex == 0 || callee == "distinct"
                ? .filterDocument(collection: collection)
                : .suppressed
        case "updateOne", "updateMany", "findOneAndUpdate":
            if argumentIndex == 0 { return .filterDocument(collection: collection) }
            if argumentIndex == 1 {
                return nested.first?.opener == openBracket ? .updatePipelineStage : .updateDocument
            }
            return .suppressed
        case "replaceOne", "findOneAndReplace":
            if argumentIndex == 0 { return .filterDocument(collection: collection) }
            if argumentIndex == 1 { return .plainDocument(collection: collection) }
            return .suppressed
        case "insertOne", "insertMany":
            return .plainDocument(collection: collection)
        case "aggregate":
            guard nested.first?.opener == openBracket else { return .suppressed }
            let documentDepth = nested.filter { $0.opener == openBrace }.count
            return documentDepth <= 1
                ? .pipelineStage(collection: collection)
                : .stageExpression(collection: collection)
        case "createIndex", "createIndexes", "dropI
```

### Core Architecture Module: `apple/Packages/TableProCore/Sources/TableProAutocomplete/Mongo/MongoVocabulary.swift`
```
import Foundation

public enum MongoVocabulary {
    public static let databaseMethods: [(name: String, detail: String)] = [
        ("getCollectionNames", "Array of collection and view names"),
        ("getCollectionInfos", "Collection and view info documents"),
        ("getCollection", "Collection object for a name that is not a valid identifier"),
        ("getSiblingDB", "Switch to another database in the same connection"),
        ("createCollection", "Create a collection or view"),
        ("createView", "Create a read-only view over a pipeline"),
        ("aggregate", "Run a collectionless aggregation pipeline"),
        ("runCommand", "Run a database command"),
        ("adminCommand", "Run a command against the admin database"),
        ("stats", "Database storage statistics"),
        ("dropDatabase", "Drop the current database"),
        ("version", "Server version"),
        ("hello", "Server description and topology"),
        ("hostInfo", "Host machine information"),
        ("serverStatus", "Server status counters"),
        ("serverBuildInfo", "Server build information"),
        ("currentOp", "Operations in progress"),
        ("killOp", "Terminate an operation by opid"),
        ("getProfilingStatus", "Current profiling level"),
        ("setProfilingLevel", "Set the profiling level"),
        ("getUsers", "Users defined on this database"),
        ("getRoles", "Roles defined on this database"),
        ("createUser", "Create a user"),
        ("dropUser", "Drop a user"),
        ("createRole", "Create a role"),
        ("dropRole", "Drop a role"),
        ("watch", "Open a change stream on the database")
    ]

    public static let collectionMethods: [(name: String, detail: String)] = [
        ("find", "Select documents and return a cursor"),
        ("findOne", "Return one matching document, or null"),
        ("aggregate", "Run an aggregation pipeline"),
        ("countDocuments", "Accurate count using an aggregation"),
        ("estimatedDocumentCount", "Fast approximate count from collection metadata"),
        ("distinct", "Array of distinct values for a field"),
        ("insertOne", "Insert one document"),
        ("insertMany", "Insert an array of documents"),
        ("updateOne", "Update the first matching document"),
        ("updateMany", "Update every matching document"),
        ("replaceOne", "Replace the first matching document"),
        ("deleteOne", "Delete the first matching document"),
        ("deleteMany", "Delete every matching document"),
        ("findOneAndUpdate", "Find one document, update it, return it"),
        ("findOneAndReplace", "Find one document, replace it, return it"),
        ("findOneAndDelete", "Find one document, delete it, return it"),
        ("bulkWrite", "Several write operations in one command"),
        ("createIndex", "Build an index"),
        ("createIndexes", "Build one or more indexes"),
        ("dropIndex", "Drop one index by name or key spec"),
        ("dropIndexes", "Drop the given indexes"),
        ("getIndexes", "Documents describing every index"),
        ("hideIndex", "Hide an index from the query planner"),
        ("unhideIndex", "Make a hidden index visible again"),
        ("drop", "Drop the collection and its indexes"),
        ("renameCollection", "Rename within the same database"),
        ("stats", "Collection storage statistics"),
        ("dataSize", "Uncompressed size of the documents, in bytes"),
        ("storageSize", "Bytes allocated for document storage"),
        ("totalIndexSize", "Total bytes used by all indexes"),
        ("totalSize", "Storage size plus total index size"),
        ("isCapped", "True if the collection is capped"),
        ("validate", "Validate collection and index integrity"),
        ("explain", "Return the query plan instead of results")
    ]

    /// What a cursor answers to, which is what `find()` and `aggregate()` return.
    public static let cursorMethods: [(name: String, detail: String)] = [
        ("sort", "Order the results by one or more fields"),
        ("limit", "Return at most this many documents"),
        ("skip", "Skip this many documents first"),
        ("projection", "Choose which fields come back"),
        ("hint", "Name the index to use"),
        ("collation", "Language rules for string comparison"),
        ("maxTimeMS", "Give up after this many milliseconds"),
        ("batchSize", "Documents per round trip"),
        ("allowDiskUse", "Let a large sort spill to disk"),
        ("forEach", "Call a function for every document"),
        ("map", "Build an array from every document"),
        ("toArray", "Read every document into an array"),
        ("hasNext", "True while documents remain"),
        ("next", "Read the next document"),
        ("tryNext", "Read the next document, or null"),
        ("count", "Number of documents matching the query"),
        ("itcount", "Count by reading the cursor to its end"),
        ("size", "Documents remaining, after skip and limit"),
        ("explain", "Return the query plan instead of results"),
        ("pretty", "Format the documents for reading"),
        ("close", "Release the cursor"),
        ("isExhausted", "True once nothing remains"),
        ("objsLeftInBatch", "Documents left in the current batch")
    ]

    public static let deprecatedCollectionMethods: Set<String> = [
        "insert", "update", "remove", "count", "findAndModify", "mapReduce", "reIndex", "ensureIndex"
    ]

    public static let queryOperators: [(name: String, detail: String)] = [
        ("$eq", "Matches values equal to a specified value"),
        ("$ne", "Matches values not equal to a specified value"),
        ("$gt", "Matches values greater than a specified value"),
        ("$gte", "Matches values greater than or equal to a specified value"),
        ("$lt", "Matches values less than a specified value"),
        ("$lte", "Matches values less than or equal to a specified value"),
        ("$in", "Matches any of the values in an array"),
        ("$nin", "Matches none of the values in an array"),
        ("$and", "Joins query clauses with a logical AND"),
        ("$or", "Joins query clauses with a logical OR"),
        ("$nor", "Joins query clauses with a logical NOR"),
        ("$not", "Inverts the effect of a query expression"),
        ("$exists", "Matches documents that have the specified field"),
        ("$type", "Matches documents where a field is of the specified BSON type"),
        ("$expr", "Allows an aggregation expression inside a query predicate"),
        ("$jsonSchema", "Validates documents against the given JSON Schema"),
        ("$mod", "Performs a modulo operation on a field value"),
        ("$regex", "Selects documents where a value matches a regular expression"),
        ("$options", "Regular expression options for $regex"),
        ("$text", "Performs a text search on a text-indexed field"),
        ("$where", "Matches documents against a JavaScript predicate (deprecated in 8.0)"),
        ("$all", "Matches arrays containing all the specified elements"),
        ("$elemMatch", "Matches arrays with at least one element matching all conditions"),
        ("$size", "Matches arrays with the specified number of elements"),
        ("$bitsAllClear", "Matches where all the given bit positions are 0"),
        ("$bitsAllSet", "Matches where all the given bit positions are 1"),
        ("$bitsAnyClear", "Matches where any of the given bit positions is 0"),
        ("$bitsAnySet", "Matches where any of the given bit positions is 1"),
        ("$geoIntersects", "Matches geometries that intersect a GeoJSON geometry"),
        ("$geoWithin", "Matches geometries within a bounding geometry"),
        ("$near", "Matches points near a given point, nearest first"),
        ("$nearSphere", "Matches points near a point on a sphere, nearest first"),
        ("$geometry", "GeoJSON geometry argument for a geospatial operator"),
        ("$minDistance", "Minimum distance for $near and $nearSphere"),
        ("$maxDistance", "Maximum distance for $near and $nearSphere"),
        ("$box", "Rectangle argument for $geoWithin"),
        ("$center", "Circle argument for $geoWithin, on a flat plane"),
        ("$centerSphere", "Circle argument for $geoWithin, on a sphere"),
        ("$polygon", "Polygon argument for $geoWithin")
    ]

    public static let updateOperators: [(name: String, detail: String)] = [
        ("$set", "Sets the value of a field"),
        ("$unset", "Removes the field from the document"),
        ("$setOnInsert", "Sets the field only when the update inserts a document"),
        ("$inc", "Increments the field by the specified amount"),
        ("$mul", "Multiplies the field by the specified amount"),
        ("$min", "Updates only if the specified value is less than the current one"),
        ("$max", "Updates only if the specified value is greater than the current one"),
        ("$rename", "Renames a field"),
        ("$currentDate", "Sets the field to the current date or timestamp"),
        ("$addToSet", "Adds a value to an array only if it is not already present"),
        ("$push", "Appends a value to an array"),
        ("$pull", "Removes every array element matching a condition"),
        ("$pullAll", "Removes every listed value from an array"),
        ("$pop", "Removes the first (-1) or last (1) element of an array"),
        ("$each", "Applies a push or addToSet to several values"),
        ("$position", "Insert position for a $push with $each"),
        ("$slice", "Limits the array length after a $push with $each"),
        ("$sort", "Reorders an array after a $push with $each"),
        ("$bit", "Performs a bitwise and, or, or xor on an integer field")
    ]

    public static let updatePipelineStages: [(name: String, detail: String)] = [
        ("$set", "Adds or overwrites fields, as an aggregation stage"),
        ("$addFields", "Adds or overwrites fields"),
        ("$unset", "Removes the named fi
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #5503** (2026-12-24): **iOS: a second table opened after a relaunch loads forever**
  *Symptoms*: On iPhone, a table opened after the app restored a connection can load forever. The spinner flickers and the app keeps one core busy.  **Steps** (sample database, iOS 27.1 simulator, main at a4413a2ed)  1. Open the sample database, then quit the app and launch it again. It comes back to the table list. 2. Open a table, for example Invoice. It loads. 3. Go back and open another one, for example Album.  Album shows the spinner and never its rows, at 85 to 100% CPU. It keeps going until you go back. Cards and Grid both do it. The steps failed in every run of the repro.  **What the debugger shows**  - `DataBrowserView` appears, starts `viewModel.load(isInitial: true)`, disappears (`onDisappear` runs `viewModel.cancel()`), and appears again, about as fast as it can. - Each round publishes and withdraws the Data menu through `SceneMenuState.table`. `SceneRootView.body` reads it, so `ConnectionListView` and its `NavigationSplitView` rebuild twice a round. - That is not the cause. The loop goes on with those reads moved out of `SceneRootView.body`, and also with `publishTable` skipped in the debugger. - `ScenePresenter.compactColumn` and `columnVisibility` setters and `showDetail()` were not hit during the loop.  The cause is not known. What takes the pushed detail off screen is the next thing to find.  It was seen on one simulator, an iPhone with two displays. No other device was tried.  Found while working on #5430, which does not cause it: main without that change does the same. 

- **Issue #5452** (2026-12-23): **Windows: text built in code follows the app's theme**
  *Symptoms*: From the December 2026 UI review. Each line says what the app does today and what should change. Confirm a line in the current code before fixing it.  - [ ] **Dialogs and panes built in code** (WN2). With Settings > Theme set to Dark on a light Windows, or the reverse, secondary text is drawn in the other theme's colour and nearly disappears. **Change:** Use the existing text styles (`SecondaryCaptionTextBlockStyle` and its siblings), as the import dialog does. Add a check that fails on a brush read this way.  Nothing here removes a capability. A change people will notice needs a changelog fragment and a paired docs pull request. 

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

### Incident Patch 1: `aa884cfd` (2026-12-24)
**Commit Message**: fix(macos): changing tabs keeps the sort, and the inspector has no white band (#5554)

**File**: `.claude/rules/design.md` (modified, +1/-1)
```diff
@@ -23,7 +23,7 @@ Use the control AppKit or SwiftUI already has, the way Apple documents it, in th
 
 - **Glass belongs to controls and navigation**: toolbars, sidebars, inspectors, floating bars. Content such as the grid, the editor, lists and forms sits on the window's background. Don't put glass on content or on other glass.
 - **Take glass from the system** (`.buttonStyle(.glass)`, `glassEffect` in a `GlassEffectContainer`, `NSGlassEffectView`). Don't imitate it with a blur.
-- **A bar over scrolling content goes in `SplitItemTopBar`**, and only on the window's own split view. On a nested split view AppKit draws an opaque band behind it, so stack the bar above the content there.
+- **A bar over scrolling content goes in `SplitItemTopBar`**, and only on the window's own split view. On a nested split view AppKit draws an opaque band behind it, so stack the bar above the content there. In an inspector, pass `blendsIntoItem`, or the bar is a white band across its material.
 - **A window or sheet takes its content's size**: `sizingOptions = .preferredContentSize`, or `.presentationSizing(.fitted)` for a SwiftUI sheet. A sheet that loads content after it opens needs a minimum height that fits it.
 - **A hosting controller inside a split item, a cell or a sized container sets `sizingOptions = []`.** Otherwise its content's minimum width locks the window's dividers.
 - **A split item's `holdingPriority` stays below 490**, or its divider can't be dragged. Use `.splitPaneHolding`.
```

**File**: `apple/AGENTS.md` (modified, +1/-0)
```diff
@@ -52,6 +52,7 @@ Don't pass `SWIFT_VERSION=`, or turn on parallel testing or retries. Don't run `
 - **Nothing in the Mac app may depend on the `TableProPluginKit` package**: `.claude/rules/plugin-system.md`.
 - **A `switch` over `DatabaseType` keeps a `default`.** Plugins add their own types.
 - **Don't write `ForEach($items)` over an `@Observable` list that can shrink.** It crashes. Use `ForEach(items)` with a binding you make yourself.
+- **Use `onValueChange(of:)` when the action reads a value the view was given.** The one-parameter `onChange(of:)`, all macOS 13 has, still sees the value from before the change.
 - **Log with `Logger(subsystem: "com.TablePro", category: ...)`**, not `print()`.
 
 ## Every change
```

**File**: `apple/TablePro/Core/Plugins/PluginManager+Registration.swift` (modified, +25/-4)
```diff
@@ -401,15 +401,32 @@ extension PluginManager {
     }
 
     func tableEntityName(for databaseType: DatabaseType) -> String {
-        PluginMetadataRegistry.shared.snapshot(for: databaseType)?
-            .schema.tableEntityName ?? "Tables"
+        Self.localizedEntityName(PluginMetadataRegistry.shared.snapshot(for: databaseType)?
+            .schema.tableEntityName ?? "Tables")
     }
 
     func containerEntityName(for databaseType: DatabaseType) -> String {
+        Self.localizedEntityName(declaredContainerEntityName(for: databaseType))
+    }
+
+    func declaredContainerEntityName(for databaseType: DatabaseType) -> String {
         PluginMetadataRegistry.shared.snapshot(for: databaseType)?
             .schema.containerEntityName ?? "Database"
     }
 
+    // A plugin declares its names in English. The everyday words follow the app's language; an engine's own term,
+    // such as Keyspace, stays as its documentation writes it.
+    static func localizedEntityName(_ declared: String) -> String {
+        switch declared {
+        case "Tables":    return String(localized: "Tables")
+        case "Database":  return String(localized: "Database")
+        case "Databases": return String(localized: "Databases")
+        case "Schema":    return String(localized: "Schema")
+        case "Schemas":   return String(localized: "Schemas")
+        default:          return declared
+        }
+    }
+
     func defaultUnixSocketPath(for databaseType: DatabaseType) -> String? {
         PluginMetadataRegistry.shared.snapshot(for: databaseType)?
             .connection.defaultUnixSocketPath
@@ -421,16 +438,20 @@ extension PluginManager {
     }
 
     func containerEntityNamePlural(for databaseType: DatabaseType) -> String {
-        containerEntityName(for: databaseType) + "s"
+        Self.localizedEntityName(declaredContainerEntityName(for: databaseType) + "s")
     }
 
     func schemaEntityName(for databaseType: DatabaseType) -> String {
+        Self.localizedEntityName(declaredSchemaEntityName(for: databaseType))
+    }
+
+    private func declaredSchemaEntityName(for databaseType: DatabaseType) -> String {
         PluginMetadataRegistry.shared.snapshot(for: databaseType)?
             .schema.schemaEntityName ?? "Schema"
     }
 
     func schemaEntityNamePlural(for databaseType: DatabaseType) -> String {
-        schemaEntityName(for: databaseType) + "s"
+        Self.localizedEntityName(declaredSchemaEntityName(for: databaseType) + "s")
     }
 
     func supportsCascadeDrop(for databaseType: DatabaseType) -> Bool {
```

**File**: `apple/TablePro/Core/Windows/Shell/MainSplitViewController.swift` (modified, +1/-1)
```diff
@@ -295,7 +295,7 @@ internal final class MainSplitViewController: NSSplitViewController {
 
         inspectorPaneHost = WorkspacePaneHost()
         inspectorPaneHost.installBackdrop(SplitItemBackdrop.makeView())
-        inspectorSplitItem = SplitItemTopBar(content: inspectorPaneHost, bar: trailingPaneBar) {
+        inspectorSplitItem = SplitItemTopBar(content: inspectorPaneHost, bar: trailingPaneBar, blendsIntoItem: true) {
             NSSplitViewItem(inspectorWithViewController: $0)
         }.item
         inspectorSplitItem.canCollapse = true
```

**File**: `apple/TablePro/Extensions/View+OnValueChange.swift` (modified, +13/-2)
```diff
@@ -8,6 +8,9 @@ import SwiftUI
 internal extension View {
     /// The two-value `onChange(of:_:)` is macOS 14. This keeps the previous value in local
     /// state so the single-value form can still report what it was.
+    ///
+    /// Use it too when the action reads a value the view was given: the single-value form runs the
+    /// closure from before the change.
     func onValueChange<Value: Equatable>(
         of value: Value,
         _ action: @escaping (Value, Value) -> Void
@@ -47,17 +50,25 @@ private struct PairedValueChangeModifier<Value: Equatable>: ViewModifier {
     /// Seeded on the first appearance only. A pane re-attached after a workspace switch runs
     /// `onAppear` before the change it missed while detached, so a reseed would swallow that change.
     @State private var previous: Value?
+    @State private var latest = LatestAction<Value>()
 
     func body(content: Content) -> some View {
-        content
+        latest.run = action
+        return content
             .onAppear {
                 if previous == nil { previous = value }
             }
             .onChange(of: value) { current in
                 let old = previous ?? current
                 previous = current
                 guard old != current else { return }
-                action(old, current)
+                latest.run(old, current)
             }
     }
 }
+
+/// The one-parameter `onChange` runs the closure from before the change, so an action reading a value its view was given
+/// sees the old one. The change is delivered after the body has run again, by when this holds the new closure.
+private final class LatestAction<Value> {
+    var run: (Value, Value) -> Void = { _, _ in }
+}
```

**File**: `apple/TablePro/Views/AIChat/AIChatPanelView.swift` (modified, +1/-1)
```diff
@@ -63,7 +63,7 @@ struct AIChatPanelView: View {
             viewModel.connection = connection
             viewModel.trackTableMentions()
         }
-        .onChange(of: connection.id) { _ in
+        .onValueChange(of: connection.id) { _, _ in
             viewModel.connection = connection
         }
         .task(id: ModelListTrigger(
```

**File**: `apple/TablePro/Views/Compare/CompareTableScopeEditor.swift` (modified, +3/-3)
```diff
@@ -92,13 +92,13 @@ internal struct CompareTableScopeEditor: View {
         .padding(.vertical, 8)
         .disabled(!session.canChangeSetup)
         .onAppear(perform: prepare)
-        .onChange(of: plan.id) { _ in
+        .onValueChange(of: plan.id) { _, _ in
             commitSourceFilter()
             commitTargetFilter()
             prepare()
         }
-        .onChange(of: plan.scope.sourceFilter) { _ in syncDraftsFromScope() }
-        .onChange(of: plan.scope.targetFilter) { _ in syncDraftsFromScope() }
+        .onValueChange(of: plan.scope.sourceFilter) { _, _ in syncDraftsFromScope() }
+        .onValueChange(of: plan.scope.targetFilter) { _, _ in syncDraftsFromScope() }
         .onValueChange(of: focusedField) { previous, current in
             if previous == sourceFieldIdentity, current != sourceFieldIdentity {
                 commitSourceFilter()
```

**File**: `apple/TablePro/Views/Components/DesignSystem/ChoiceTiles.swift` (modified, +3/-1)
```diff
@@ -77,7 +77,9 @@ struct ChoiceTileButton: View {
                 Image(systemName: symbol)
                     .frame(width: 20)
             }
-            .frame(maxWidth: .infinity, alignment: .leading)
+            // The system button trims its side margins once its label would rather be wider than it is, so a tile with a
+            // wrapped detail started 7 pt before its neighbors. A small ideal width keeps the margins equal.
+            .frame(minWidth: 0, idealWidth: 200, maxWidth: .infinity, alignment: .leading)
         }
         .toggleStyle(.button)
         .buttonBorderShape(.roundedRectangle)
```

---

### Incident Patch 2: `4a2a9897` (2026-12-24)
**Commit Message**: fix(macos): the footer leaves unsaved rows out of its range, and Generate Rows shows its whole preview (#5569)

**File**: `apple/TablePro/Core/Coordinators/FindCoordinator.swift` (modified, +1/-1)
```diff
@@ -49,7 +49,7 @@ final class FindCoordinator {
               tab.filterState.filters.isEmpty else { return false }
         let rows = parent.tabSessionRegistry.tableRows(for: tabID)
         // The server searches a cut value whole, where the page holds only its first characters.
-        let pageIsPartial = tab.pagination.hasUnloadedRows(loadedRowCount: rows.rows.count) || rows.hasUnloadedValues
+        let pageIsPartial = tab.pagination.hasUnloadedRows(loadedRowCount: rows.fetchedRowCount) || rows.hasUnloadedValues
         return pageIsPartial && !serverSearchableColumns(in: rows).isEmpty
     }
 
```

**File**: `apple/TablePro/Core/Coordinators/PaginationCoordinator.swift` (modified, +1/-1)
```diff
@@ -24,7 +24,7 @@ final class PaginationCoordinator: ObservableObject {
 
     func goToNextPage() {
         guard canSeek, let (tab, _) = parent.tabManager.selectedTabAndIndex, tab.tabType == .table else { return }
-        let loadedRowCount = parent.tabSessionRegistry.tableRows(for: tab.id).rows.count
+        let loadedRowCount = parent.tabSessionRegistry.tableRows(for: tab.id).fetchedRowCount
         guard tab.pagination.canGoToNextPage(loadedRowCount: loadedRowCount) else { return }
         paginateAfterConfirmation(tabId: tab.id, move: .next) { $0.goToNextPage(loadedRowCount: loadedRowCount) }
     }
```

**File**: `apple/TablePro/Models/Query/Result/ResultStatusModel.swift` (modified, +6/-5)
```diff
@@ -192,9 +192,9 @@ struct ResultStatusModel: Equatable {
         }
         guard snapshot.tabType == .table else { return false }
         if pagination.hasExactRowCount, let total = pagination.totalRowCount {
-            return total > snapshot.rowCount
+            return total > snapshot.fetchedRowCount
         }
-        return pagination.hasPreviousPage || pagination.canGoToNextPage(loadedRowCount: snapshot.rowCount)
+        return pagination.hasPreviousPage || pagination.canGoToNextPage(loadedRowCount: snapshot.fetchedRowCount)
     }
 
     private static func resolveReadout(snapshot: StatusBarSnapshot, selectedRowCount: Int) -> ResultStatusReadout {
@@ -220,11 +220,12 @@ struct ResultStatusModel: Equatable {
             return .partialLoad(displayed)
         }
 
-        if snapshot.tabType == .table {
+        // With nothing fetched, only unsaved rows are on screen and there is no range to name.
+        if snapshot.tabType == .table, snapshot.fetchedRowCount > 0 {
             if let total = pagination.totalRowCount, total > 0 {
                 return .range(
                     start: pagination.rangeStart,
-                    end: pagination.rangeEnd(loadedRowCount: snapshot.rowCount),
+                    end: pagination.rangeEnd(loadedRowCount: snapshot.fetchedRowCount),
                     total: total,
                     isEstimate: pagination.isApproximateRowCount
                 )
@@ -233,7 +234,7 @@ struct ResultStatusModel: Equatable {
             if snapshot.isPagedWithUnknownTotal || pagination.isCountPending {
                 return .rangeOfUnknownTotal(
                     start: pagination.rangeStart,
-                    end: pagination.rangeEnd(loadedRowCount: snapshot.rowCount)
+                    end: pagination.rangeEnd(loadedRowCount: snapshot.fetchedRowCount)
                 )
             }
         }
```

**File**: `apple/TablePro/Models/Query/Result/StatusBarSnapshot.swift` (modified, +6/-0)
```diff
@@ -12,6 +12,9 @@ struct StatusBarSnapshot: Equatable {
     let hasColumns: Bool
     /// Rows held in the loaded page buffer.
     let rowCount: Int
+    /// Rows of the page that came from the server. Kept apart from `rowCount` because a row waiting for Save is in no
+    /// total: counting it gave "1-11 of 10 rows".
+    let fetchedRowCount: Int
     /// Rows the grid is actually showing, which a per-column value filter narrows without re-querying.
     ///
     /// Kept apart from `rowCount` because selection indices are display positions: counting a
@@ -34,6 +37,7 @@ struct StatusBarSnapshot: Equatable {
         hasRows: Bool,
         hasColumns: Bool,
         rowCount: Int,
+        fetchedRowCount: Int? = nil,
         displayRowCount: Int? = nil,
         isValueFiltered: Bool = false,
         hasTableName: Bool,
@@ -48,6 +52,7 @@ struct StatusBarSnapshot: Equatable {
         self.hasRows = hasRows
         self.hasColumns = hasColumns
         self.rowCount = rowCount
+        self.fetchedRowCount = fetchedRowCount ?? rowCount
         self.displayRowCount = displayRowCount ?? rowCount
         self.isValueFiltered = isValueFiltered
         self.hasTableName = hasTableName
@@ -83,6 +88,7 @@ struct StatusBarSnapshot: Equatable {
             hasRows: !(tableRows?.rows.isEmpty ?? true),
             hasColumns: !(tableRows?.columns.isEmpty ?? true),
             rowCount: loaded,
+            fetchedRowCount: tableRows?.fetchedRowCount,
             displayRowCount: displayed,
             isValueFiltered: displayed != loaded,
             hasTableName: tab?.tableContext.tableName != nil,
```

**File**: `apple/TablePro/Models/Query/Tab/TableRows.swift` (modified, +2/-0)
```diff
@@ -8,6 +8,8 @@ import TableProPluginKit
 
 struct TableRows: Sendable {
     var rows: ContiguousArray<Row>
+    // The rows that came from the server: a row waiting for Save is in `rows` but on no page.
+    var fetchedRowCount: Int { rows.count - overlay.insertedCount }
     private var positions: RowPositions
     private var sparse = SparseRowState()
     // The fetched values held columnar in the core store (ADR 0063), original (pre-mask): masks and edits apply at
```

**File**: `apple/TablePro/Views/Main/Child/DataTabGridAdapter.swift` (modified, +1/-1)
```diff
@@ -62,7 +62,7 @@ final class DataTabGridAdapter: DataGridDataSource, DataGridActions {
     // A cut value holds only its first characters, so a find over it covers part of the page, as over a page of more.
     var gridHasUnloadedRows: Bool {
         guard let tab else { return false }
-        return tab.pagination.hasUnloadedRows(loadedRowCount: gridRows.rows.count) || gridRows.hasUnloadedValues
+        return tab.pagination.hasUnloadedRows(loadedRowCount: gridRows.fetchedRowCount) || gridRows.hasUnloadedValues
     }
 
     var gridHighlightRules: [HighlightRule] {
```

**File**: `apple/TablePro/Views/Results/ResultStatusBar.swift` (modified, +1/-1)
```diff
@@ -172,7 +172,7 @@ struct ResultStatusBar: View {
     private var paginationControls: some View {
         PaginationControlsView(
             pagination: snapshot.pagination,
-            loadedRowCount: snapshot.rowCount,
+            loadedRowCount: snapshot.fetchedRowCount,
             tabId: snapshot.tabId,
             showsPageNavigation: model.controls.showsPageNavigation,
             maximumPageSize: snapshot.paginationCapability.maximumRows,
```

**File**: `apple/TablePro/Views/RowGeneration/GenerateRowsConfigureView.swift` (modified, +5/-4)
```diff
@@ -11,8 +11,7 @@ internal struct GenerateRowsConfigureView: View {
     internal var body: some View {
         VStack(spacing: 0) {
             runSettings
-                .padding(.horizontal, 20)
-                .padding(.vertical, 12)
+                .padding(.bottom, 12)
             Divider()
             HStack(spacing: 0) {
                 GenerateRowsColumnList(session: session)
@@ -33,7 +32,8 @@ internal struct GenerateRowsConfigureView: View {
             .frame(maxHeight: .infinity)
             Divider()
             GenerateRowsPreviewView(session: session)
-                .frame(minHeight: 120, idealHeight: 170)
+                .frame(minHeight: 120, idealHeight: GenerateRowsPreviewView.fittingHeight)
+                .frame(maxHeight: GenerateRowsPreviewView.fittingHeight)
         }
     }
 
@@ -69,7 +69,8 @@ internal struct GenerateRowsConfigureView: View {
             Text(String(localized: "The same seed and settings give the same rows."))
                 .font(.callout)
                 .foregroundStyle(.secondary)
-                .lineLimit(1)
+                .lineLimit(2)
+                .fixedSize(horizontal: false, vertical: true)
             Spacer(minLength: 0)
         }
     }
```

---

### Incident Patch 3: `227059a4` (2026-12-24)
**Commit Message**: fix(macos): the database chooser works from the keyboard and goes back (#5568)

**File**: `apple/TablePro/Extensions/NSPopover+EmptyFocus.swift` (added, +35/-0)
```diff
@@ -0,0 +1,35 @@
+//
+//  NSPopover+EmptyFocus.swift
+//  TablePro
+//
+
+import AppKit
+
+internal extension NSPopover {
+    /// Leaves the keyboard focus of `window` empty when the popover closes. For a window where nothing had the focus
+    /// before the popover was shown: showing it already moves the focus, so ask first.
+    ///
+    /// A closing popover gives the focus back to what had it. When nothing did, AppKit takes the window's next key
+    /// view, which can be a toolbar's search field: that then opens to its full width and pushes other items into the
+    /// overflow menu. It happens inside the close, before a click that closed the popover is delivered, so a click in
+    /// the window keeps the focus it is about to set.
+    @MainActor
+    func leavesFocusEmpty(in window: NSWindow) -> any NSObjectProtocol {
+        NotificationCenter.default.addObserver(
+            forName: NSPopover.willCloseNotification,
+            object: self,
+            queue: .main
+        ) { [weak window] _ in
+            MainActor.assumeIsolated {
+                guard !Self.isClick(NSApp.currentEvent, in: window) else { return }
+                DispatchQueue.main.async { _ = window?.makeFirstResponder(nil) }
+            }
+        }
+    }
+
+    @MainActor
+    private static func isClick(_ event: NSEvent?, in window: NSWindow?) -> Bool {
+        guard let event, let window, event.window === window else { return false }
+        return [.leftMouseDown, .rightMouseDown, .otherMouseDown].contains(event.type)
+    }
+}
```

**File**: `apple/TablePro/Resources/Localizable.xcstrings` (modified, +1/-1)
```diff
@@ -339763,7 +339763,7 @@
         "tr" : {
           "stringUnit" : {
             "state" : "translated",
-            "value" : "Read-Only"
+            "value" : "Salt Okunur"
           }
         },
         "vi" : {
```

**File**: `apple/TablePro/Views/Compare/CompareEndpointToolbarController.swift` (modified, +10/-7)
```diff
@@ -20,7 +20,7 @@ internal final class CompareEndpointToolbarController: NSObject {
 
     private var identifiers: [DatabaseEndpointSide: NSToolbarItem.Identifier] = [:]
     private var popover: NSPopover?
-    private var closeObserver: (any NSObjectProtocol)?
+    private var closeObservers: [any NSObjectProtocol] = []
 
     internal init(
         session: CompareSyncSession,
@@ -106,18 +106,23 @@ internal final class CompareEndpointToolbarController: NSObject {
             dismiss()
             return
         }
+        let window = windowProvider()
+        let focusWasEmpty = window?.firstResponder === window
         guard let shown = showChooser(for: side) else { return }
         popover = shown
+        if let window, focusWasEmpty {
+            closeObservers.append(shown.leavesFocusEmpty(in: window))
+        }
         /// AppKit closes a transient popover by itself and reports it nowhere else. Without this
         /// the controller holds a closed popover, and through it the SwiftUI tree and every
         /// database list the chooser loaded, until the next presentation.
-        closeObserver = NotificationCenter.default.addObserver(
+        closeObservers.append(NotificationCenter.default.addObserver(
             forName: NSPopover.didCloseNotification,
             object: shown,
             queue: .main
         ) { [weak self] _ in
             MainActor.assumeIsolated { self?.forgetPopover() }
-        }
+        })
     }
 
     private func showChooser(for side: DatabaseEndpointSide) -> NSPopover? {
@@ -167,10 +172,8 @@ internal final class CompareEndpointToolbarController: NSObject {
     }
 
     private func forgetPopover() {
-        if let closeObserver {
-            NotificationCenter.default.removeObserver(closeObserver)
-        }
-        closeObserver = nil
+        closeObservers.forEach { NotificationCenter.default.removeObserver($0) }
+        closeObservers = []
         popover = nil
     }
 
```

**File**: `apple/TablePro/Views/Components/DatabaseEndpointPicker.swift` (modified, +198/-169)
```diff
@@ -49,6 +49,8 @@ internal enum DatabaseEndpointSide: Hashable {
     }
 }
 
+// The search field keeps the focus and drives the list, as in the app's other choosers, so every level can be used
+// from the keyboard. The levels are drawn here rather than in a NavigationStack, which shows no back button in a popover.
 internal struct DatabaseEndpointPicker: View {
     internal let side: DatabaseEndpointSide
     internal let current: DatabaseEndpoint?
@@ -61,14 +63,14 @@ internal struct DatabaseEndpointPicker: View {
     @State private var path: [DatabaseEndpointRoute] = []
     @State private var connections: [DatabaseConnection] = []
     @State private var filter = ""
+    @State private var highlighted: DatabaseEndpointPickerRow.ID?
 
     internal var body: some View {
-        NavigationStack(path: $path) {
-            connectionList
-                .navigationTitle(side.title)
-                .navigationDestination(for: DatabaseEndpointRoute.self) { route in
-                    destination(route)
-                }
+        VStack(spacing: 0) {
+            if let route = path.last {
+                levelHeader(title(of: route))
+            }
+            level
         }
         .frame(width: Self.contentSize.width, height: Self.contentSize.height)
         .onAppear { connections = ConnectionScope.shared.connections }
@@ -77,127 +79,113 @@ internal struct DatabaseEndpointPicker: View {
             connections = ConnectionScope.shared.connections
             let kept = DatabaseEndpointRoute.path(path, listing: Set(connections.map(\.id)))
             if kept != path {
-                path = kept
+                show(kept)
             }
         }
-        /// Each level filters its own list, so moving between them starts clean rather than
-        /// arriving at a database list already narrowed by a connection's name.
-        .onChange(of: path) { _ in filter = "" }
+        .task(id: path) { await loadLevel() }
     }
 
-    // MARK: - Search
+    // MARK: - Levels
 
-    /// A server answers with hundreds of databases and the picker is 320 points wide, so scrolling
-    /// is not a way to find one. `NSSearchField` rather than a text field: it brings the clear
-    /// button and it takes Escape itself, so clearing a filter never closes the popover.
-    private func searchable(_ list: some View, prompt: String) -> some View {
-        VStack(spacing: 0) {
-            NativeSearchField(
-                text: $filter,
-                placeholder: prompt,
-                controlSize: .small,
-                accessibilityIdentifier: "database-endpoint-search"
-            )
-            .padding(.horizontal, 10)
-            .padding(.vertical, 6)
-            Divider()
-            list
-        }
+    /// Each level filters its own list, so moving between them starts clean rather than arriving at a database list
+    /// already narrowed by a connection's name.
+    private func show(_ newPath: [DatabaseEndpointRoute], highlighting row: DatabaseEndpointPickerRow.ID? = nil) {
+        path = newPath
+        filter = ""
+        highlighted = row
     }
 
-    private func matches(_ value: String) -> Bool {
-        let query = filter.trimmingCharacters(in: .whitespacesAndNewlines)
-        guard !query.isEmpty else { return true }
-        return value.localizedCaseInsensitiveContains(query)
+    // Back lands on the row that opened the level just left.
+    private func goBack() {
+        show(Array(path.dropLast()), highlighting: path.last?.rowID)
     }
 
-    private var noMatchesPane: some View {
-        UnavailableStateView {
-            Label("No Matches", systemImage: "magnifyingglass")
-        } description: {
-            Text("Nothing here matches the search.")
-        }
+    private func connection(_ id: UUID) -> DatabaseConnection? {
+        connections.first { $0.id == id }
     }
 
-    // MARK: - Connections
-
-    private var connectionList: some View {
-        Group {
-            if connections.isEmpty {
-                UnavailableStateView {
-                    Label("No Saved Connections", systemImage: "externaldrive.badge.questionmark")
-                } description: {
-                    Text("Add a connection first.")
-                }
-            } else {
-                searchable(matchingConnectionList, prompt: String(localized: "Search Connections"))
-            }
+    private func title(of route: DatabaseEndpointRoute) -> String {
+        switch route {
+        case let .databases(connectionId):
+            return connection(connectionId)?.name ?? ""
+        case let .schemas(endpoint, _):
+            return endpoint.databaseLabel
         }
     }
 
-    @ViewBuilder
-    private var matchingConnectionList: some View {
-        let matching = connections.filter { matches($0.name) }
-        if matching.isEmpty {
-            noMatchesPane
-        } else {
-            List(matching) { connection in
-                connectionRow
```

**File**: `apple/TablePro/Views/Components/DatabaseEndpointPickerRow.swift` (added, +118/-0)
```diff
@@ -0,0 +1,118 @@
+//
+//  DatabaseEndpointPickerRow.swift
+//  TablePro
+//
+
+import Foundation
+
+// One line of the endpoint chooser at any level, and what choosing it does.
+internal struct DatabaseEndpointPickerRow: Identifiable {
+    internal enum Choice {
+        case open(DatabaseEndpointRoute)
+        case pick(DatabaseEndpoint)
+    }
+
+    internal let id: String
+    internal let title: String
+    internal let help: String
+    internal var connection: DatabaseConnection?
+    // Why it can't be chosen; nil when it can.
+    internal var reason: String?
+    internal let choice: Choice
+
+    internal var isEnabled: Bool { reason == nil }
+
+    internal func isPick(of endpoint: DatabaseEndpoint?) -> Bool {
+        guard case let .pick(own) = choice, let endpoint else { return false }
+        return own.id == endpoint.id
+    }
+
+    // Whether the endpoint is this row or lies under it.
+    private func leads(to endpoint: DatabaseEndpoint) -> Bool {
+        switch choice {
+        case .open(.databases(let connectionId)):
+            return connectionId == endpoint.connectionId
+        case .open(.schemas(let own, _)):
+            return own.connectionId == endpoint.connectionId && own.database == endpoint.database
+        case .pick:
+            return isPick(of: endpoint)
+        }
+    }
+}
+
+@MainActor
+internal extension DatabaseEndpointPickerRow {
+    static func connections(
+        _ connections: [DatabaseConnection],
+        side: DatabaseEndpointSide
+    ) -> [DatabaseEndpointPickerRow] {
+        connections.map { connection in
+            let reason = side == .target
+                ? DatabaseEndpoint.from(connection: connection).ineligibleAsTargetReason
+                : nil
+            return DatabaseEndpointPickerRow(
+                id: connection.id.uuidString,
+                title: connection.name,
+                help: reason ?? connection.name,
+                connection: connection,
+                reason: reason,
+                choice: .open(.databases(connection.id))
+            )
+        }
+    }
+
+    // A connection that lists no databases, such as one to a file, has itself to choose.
+    static func databases(
+        _ names: [String],
+        of connection: DatabaseConnection,
+        opensSchemas: Bool
+    ) -> [DatabaseEndpointPickerRow] {
+        let base = DatabaseEndpoint.from(connection: connection)
+        guard !names.isEmpty else {
+            return [picking(base, title: base.databaseLabel.isEmpty ? connection.name : base.databaseLabel)]
+        }
+        return names.map { name in
+            let endpoint = base.withDatabase(name, label: DatabaseEndpoint.label(for: name, type: connection.type))
+            guard opensSchemas else { return picking(endpoint, title: endpoint.databaseLabel) }
+            return DatabaseEndpointPickerRow(
+                id: endpoint.id,
+                title: endpoint.databaseLabel,
+                help: endpoint.fullDescription,
+                choice: .open(.schemas(endpoint, connection.id))
+            )
+        }
+    }
+
+    static func schemas(_ names: [String], of endpoint: DatabaseEndpoint) -> [DatabaseEndpointPickerRow] {
+        names.map { picking(endpoint.withSchema($0), title: $0) }
+    }
+
+    private static func picking(_ endpoint: DatabaseEndpoint, title: String) -> DatabaseEndpointPickerRow {
+        DatabaseEndpointPickerRow(id: endpoint.id, title: title, help: endpoint.fullDescription, choice: .pick(endpoint))
+    }
+
+    static func matching(_ rows: [DatabaseEndpointPickerRow], query: String) -> [DatabaseEndpointPickerRow] {
+        let query = query.trimmingCharacters(in: .whitespacesAndNewlines)
+        guard !query.isEmpty else { return rows }
+        return rows.filter { $0.title.localizedCaseInsensitiveContains(query) }
+    }
+
+    // The row Return takes: the one moved to, or else the one already chosen, or else the first that can be.
+    static func highlight(
+        _ id: ID?,
+        in rows: [DatabaseEndpointPickerRow],
+        current: DatabaseEndpoint?
+    ) -> ID? {
+        let choices = rows.filter(\.isEnabled)
+        if let id, choices.contains(where: { $0.id == id }) { return id }
+        if let current, let row = choices.first(where: { $0.leads(to: current) }) { return row.id }
+        return choices.first?.id
+    }
+
+    // Steps over the rows that can't be chosen, and stops at either end.
+    static func moved(from id: ID?, by offset: Int, in rows: [DatabaseEndpointPickerRow]) -> ID? {
+        let choices = rows.filter(\.isEnabled)
+        guard let index = choices.firstIndex(where: { $0.id == id }) else { return choices.first?.id }
+        return choices[min(max(index + offset, 0), choices.count - 1)].id
+    }
+}
```

**File**: `apple/TableProTests/Extensions/NSPopoverEmptyFocusTests.swift` (added, +65/-0)
```diff
@@ -0,0 +1,65 @@
+//
+//  NSPopoverEmptyFocusTests.swift
+//  TableProTests
+//
+
+import AppKit
+@testable import TablePro
+import TableProTestSupport
+import Testing
+
+@MainActor
+struct NSPopoverEmptyFocusTests {
+    private final class SearchToolbar: NSObject, NSToolbarDelegate {
+        private let search = NSToolbarItem.Identifier("search")
+
+        func toolbarAllowedItemIdentifiers(_ toolbar: NSToolbar) -> [NSToolbarItem.Identifier] { [search] }
+        func toolbarDefaultItemIdentifiers(_ toolbar: NSToolbar) -> [NSToolbarItem.Identifier] { [search] }
+
+        func toolbar(
+            _ toolbar: NSToolbar,
+            itemForItemIdentifier identifier: NSToolbarItem.Identifier,
+            willBeInsertedIntoToolbar flag: Bool
+        ) -> NSToolbarItem? {
+            NSSearchToolbarItem(itemIdentifier: identifier)
+        }
+    }
+
+    @Test("Closing a popover over a window without focus doesn't put the cursor in the toolbar's search field")
+    func closingLeavesTheFocusEmpty() async throws {
+        let items = SearchToolbar()
+        let window = SecondaryWindowShell.makeWindow(
+            identifier: "popover-focus-test",
+            size: NSSize(width: 700, height: 400),
+            minSize: NSSize(width: 300, height: 200)
+        )
+        window.isReleasedWhenClosed = false
+        let toolbar = NSToolbar(identifier: "popover-focus-test")
+        toolbar.delegate = items
+        window.toolbar = toolbar
+        window.orderFront(nil)
+        defer { window.close() }
+        window.makeFirstResponder(nil)
+
+        let popover = NSPopover()
+        popover.animates = false
+        let content = NSViewController()
+        let field = NSTextField(frame: NSRect(x: 10, y: 10, width: 160, height: 24))
+        content.view = NSView(frame: NSRect(x: 0, y: 0, width: 180, height: 60))
+        content.view.addSubview(field)
+        popover.contentViewController = content
+        let observer = popover.leavesFocusEmpty(in: window)
+        defer { NotificationCenter.default.removeObserver(observer) }
+
+        let anchor = try #require(window.contentView)
+        popover.show(relativeTo: anchor.bounds, of: anchor, preferredEdge: .minY)
+        field.window?.makeFirstResponder(field)
+        popover.close()
+
+        // The focus is given back on the next turn of the main queue.
+        await withCheckedContinuation { done in
+            DispatchQueue.main.async { done.resume() }
+        }
+        #expect(window.firstResponder === window)
+    }
+}
```

**File**: `apple/TableProTests/Views/Components/DatabaseEndpointPickerRowTests.swift` (added, +96/-0)
```diff
@@ -0,0 +1,96 @@
+//
+//  DatabaseEndpointPickerRowTests.swift
+//  TableProTests
+//
+
+import Foundation
+@testable import TablePro
+import Testing
+
+@MainActor
+struct DatabaseEndpointPickerRowTests {
+    private func connection(_ name: String, safeMode: SafeModeLevel = .silent) -> DatabaseConnection {
+        var connection = DatabaseConnection(name: name, type: .postgresql)
+        connection.safeModeLevel = safeMode
+        return connection
+    }
+
+    private func names(_ rows: [DatabaseEndpointPickerRow]) -> [String] { rows.map(\.title) }
+
+    @Test("Return takes the first row that matches the search")
+    func returnTakesTheFirstMatch() {
+        let rows = DatabaseEndpointPickerRow.connections([connection("Orders"), connection("Music")], side: .source)
+        let matching = DatabaseEndpointPickerRow.matching(rows, query: " mus ")
+        #expect(names(matching) == ["Music"])
+        #expect(DatabaseEndpointPickerRow.highlight(nil, in: matching, current: nil) == matching.first?.id)
+    }
+
+    @Test("The arrows step over a connection that can't be a target, and stop at the ends")
+    func arrowsSkipWhatCannotBeChosen() {
+        let rows = DatabaseEndpointPickerRow.connections(
+            [connection("A"), connection("Locked", safeMode: .readOnly), connection("B")],
+            side: .target
+        )
+        #expect(rows.map(\.isEnabled) == [true, false, true])
+        let first = DatabaseEndpointPickerRow.highlight(nil, in: rows, current: nil)
+        #expect(first == rows[0].id)
+        let second = DatabaseEndpointPickerRow.moved(from: first, by: 1, in: rows)
+        #expect(second == rows[2].id)
+        #expect(DatabaseEndpointPickerRow.moved(from: second, by: 1, in: rows) == rows[2].id)
+        #expect(DatabaseEndpointPickerRow.moved(from: first, by: -1, in: rows) == rows[0].id)
+    }
+
+    @Test("A read-only connection can still be read from")
+    func readOnlyIsASource() {
+        let rows = DatabaseEndpointPickerRow.connections([connection("Locked", safeMode: .readOnly)], side: .source)
+        #expect(rows.first?.isEnabled == true)
+    }
+
+    @Test("Nothing is highlighted when nothing can be chosen")
+    func nothingToHighlight() {
+        let rows = DatabaseEndpointPickerRow.connections([connection("Locked", safeMode: .readOnly)], side: .target)
+        #expect(DatabaseEndpointPickerRow.highlight(nil, in: rows, current: nil) == nil)
+        #expect(DatabaseEndpointPickerRow.moved(from: nil, by: 1, in: rows) == nil)
+        #expect(DatabaseEndpointPickerRow.moved(from: nil, by: 1, in: []) == nil)
+    }
+
+    @Test("Opening the chooser again starts on what was chosen, at every level")
+    func startsOnTheCurrentChoice() {
+        let shop = connection("Shop")
+        let current = DatabaseEndpoint.from(connection: shop).withDatabase("orders").withSchema("audit")
+
+        let connections = DatabaseEndpointPickerRow.connections([connection("Music"), shop], side: .source)
+        #expect(DatabaseEndpointPickerRow.highlight(nil, in: connections, current: current) == connections[1].id)
+
+        let databases = DatabaseEndpointPickerRow.databases(["app", "orders"], of: shop, opensSchemas: true)
+        #expect(DatabaseEndpointPickerRow.highlight(nil, in: databases, current: current) == databases[1].id)
+
+        let schemas = DatabaseEndpointPickerRow.schemas(["public", "audit"], of: current)
+        #expect(DatabaseEndpointPickerRow.highlight(nil, in: schemas, current: current) == schemas[1].id)
+        #expect(schemas.map { $0.isPick(of: current) } == [false, true])
+    }
+
+    @Test("Going back lands on the row that opened the level")
+    func backLandsOnTheRowThatOpened() {
+        let shop = connection("Shop")
+        let connections = DatabaseEndpointPickerRow.connections([connection("Music"), shop], side: .source)
+        #expect(DatabaseEndpointRoute.databases(shop.id).rowID == connections[1].id)
+
+        let databases = DatabaseEndpointPickerRow.databases(["app", "orders"], of: shop, opensSchemas: true)
+        guard case .open(let route) = databases[1].choice else {
+            Issue.record("a database with schemas should open them")
+            return
+        }
+        #expect(route.rowID == databases[1].id)
+    }
+
+    @Test("A connection that lists no databases has itself to choose")
+    func noDatabasesLeavesTheConnection() {
+        let rows = DatabaseEndpointPickerRow.databases([], of: connection("Shop"), opensSchemas: true)
+        #expect(rows.count == 1)
+        guard case .pick = rows.first?.choice else {
+            Issue.record("the only row should pick the connection's own database")
+            return
+        }
+    }
+}
```

**File**: `apple/changelog.d/5568.fixed.md` (added, +1/-0)
```diff
@@ -0,0 +1 @@
+Choosing a database in Compare & Sync and Copy To works from the keyboard, and has a Back button.
```

#### Recent Merged Pull Requests:
- **PR #5572** (2026-12-25): chore(release): move release/0.93 to main 7fe45f3450 for v0.93.0-beta.3 (@datlechin)
- **PR #5571** (2026-12-25): chore(release): v0.92.1 (@datlechin)
- **PR #5570** (2026-12-25): test(windows): four tests wait for the app instead of racing it (@datlechin)
- **PR #5569** (2026-12-24): fix(macos): the footer leaves unsaved rows out of its range, and Generate Rows shows its whole preview (@datlechin)
- **PR #5568** (2026-12-24): fix(macos): the database chooser works from the keyboard and goes back (@datlechin)
- **PR #5567** (2026-12-24): fix(macos): Compare & Sync opens at its own size (@datlechin)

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

## X. macos): changing tabs keeps the sort, and the inspector has no white band

**RULE**:
When implementing operations in `.claude/rules/design.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in TableProApp/TablePro. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `aa884cfd`: macos): changing tabs keeps the sort, and the inspector has no white band. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `.claude/rules/design.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
- **A bar over scrolling content goes in `SplitItemTopBar`**, and only on the window's own split view. On a nested split view AppKit draws an opaque band behind it, so stack the bar above the content there. In an inspector, pass `blendsIntoItem`, or the bar is a white band across its material.
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
- **A bar over scrolling content goes in `SplitItemTopBar`**, and only on the window's own split view. On a nested split view AppKit draws an opaque band behind it, so stack the bar above the content there.
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `aa884cfd` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
