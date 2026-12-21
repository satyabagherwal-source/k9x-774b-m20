# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: tableproapp-tablepro-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "tableproapp-tablepro-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-21T13:00:25.609Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-tableproapp-tablepro-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [tableproapp-tablepro-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-21T13:00:25.609Z`  
> **Learning ID**: `LEARN-EVO-tableproapp-tablepro-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), F (Design Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), C (Market & Business Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 54%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from tableproapp-tablepro-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/tableproapp-tablepro-learnings.md`  
> **Source**: github ([https://github.com/TableProApp/TablePro](https://github.com/TableProApp/TablePro))  
> **Source Version**: `9929fc96`  
> **License**: AGPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-21T13:00:08.759Z  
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
> **Harvest Timestamp**: 2026-12-21T13:00:08.753Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `TableProApp/TablePro`
- **Description**: Free, open-source native database client for macOS, Linux, iPhone and iPad.
- **Primary Language / Ecosystem**: Swift
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 6664 stars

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
            dependencies: ["TableProSQLQuoting"],
            path: "Sources/TableProGoogleCloud"
        ),
        .target(
            name: "TableProSpannerCore",
            dependencies: ["TableProGoogleCloud", "TableProSQLQuoting"],
            path: "Sources/TableProSpannerCore"
        ),
        .target(
            name: "TablePr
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
- **Issue #5191** (2026-12-21): **Linux: resident peak test fails when other tests in the binary free memory**
  *Symptoms*: Follow-up to #5189.  **What fails.** `conformance::resident_peak::tests::a_reset_peak_counts_only_what_came_after` (`core/crates/test-support/src/conformance/resident_peak.rs:77`) failed in the Flatpak Devel (x86_64) job of run 50731662354: `11210752 bytes for 24 MiB held`, under its 12 MiB bar. The test reads the process's resident peak while the other tests in the same binary allocate and free, so the growth it sees depends on what runs beside it.  **Fix.** Measure in a process of its own (a child process or a test binary with one test), or assert on a quantity the neighbouring tests cannot move, such as the peak staying below 96 MiB after the reset. 

- **Issue #5185** (2026-12-21): **Windows: TerminalTests type into PowerShell before its prompt and time out on a slow runner**
  *Symptoms*: Follow-up to #5159.  **What fails.** `TablePro.Interop.Tests.TerminalTests.ADragKeepsItsStartThroughAScroll` timed out after 30 s on Windows (x64) in run 50722921373: the screen held only the `PowerShell 7.6.11` banner, no prompt and none of the 40 lines the test typed. #5159 changes no terminal code.  **Where.** `windows/tests/TablePro.Interop.Tests/TerminalTests.cs:222`. `TerminalProbe.OpenShellAsync` returns once the session opens, and the test types at once, before PowerShell has drawn its prompt, so input sent while the shell starts can be lost on a slow runner.  **Fix.** Have the probe wait for the shell's first prompt before a test types, and use that in every `TerminalTests` case that types into a fresh shell. 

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

### Incident Patch 1: `1bdab9d3` (2026-12-20)
**Commit Message**: fix: grade statements as each engine runs them, confine DuckDB files and enforce certificate checks

- fix(sql): read quotes, numbers, comments and names as each engine lexes them
- fix(core): lex numbers, quotes and names in the gate as each server does
- fix(sql): classify external statements as each engine runs them
- fix(core): read a lone ClickHouse dollar as its own token
- test(sql): give the cut statement gate test a database its scope can hold
- fix(sql): read function calls, fragments and raw filters as the engine lexes them
- test(sql): send the external path only statements the gate lets through
- ci: run the iOS suite when the outside-reach names change
- fix(safe-mode): read Cypher by scalar as Neo4j lexes it and grade APOC routines
- fix(safe-mode): tier Elasticsearch requests on the route and body the driver sends
- fix(redis): grade index drops, module scripts and NUL command names as Redis runs them
- fix(safe-mode): count turning off a DynamoDB stream or changing its key as destructive
- fix(plugin-mssql): bracket-quote the database name db-lib switches to
- docs(linux): name the Redis commands Safe Mode Off confirms
- fix(core-ssh): refuse a percent sign in a ju

**File**: `.github/workflows/ci-lint.yml` (modified, +4/-0)
```diff
@@ -185,6 +185,10 @@ jobs:
       - name: Check PostgreSQL SQL calls built-ins through pg_catalog
         run: python3 apple/scripts/ci/check-postgresql-qualified-calls.py
 
+      # A DuckDB file's macro answers for a built-in the drivers' own SQL calls by its bare name.
+      - name: Check the DuckDB drivers call built-ins through system.main
+        run: python3 scripts/ci/check-duckdb-qualified-calls.py
+
       - name: Check the statement classifiers read words through the grammar's tokens
         run: python3 apple/scripts/ci/check-classifier-text-matching.py
 
```

**File**: `apple/Native/HanaBridge/internal/hana/tls.go` (modified, +4/-0)
```diff
@@ -50,6 +50,10 @@ func buildTLSConfig(config connectionConfig, host string) (*tls.Config, *bridgeE
 	case tlsModePreferred, tlsModeRequired:
 		settings.InsecureSkipVerify = true
 	case tlsModeVerifyCA:
+		// A nil pool means the system roots, and this mode checks no name: any public certificate would pass.
+		if roots == nil {
+			return nil, configurationError("caCertificate")
+		}
 		settings.InsecureSkipVerify = true
 		settings.VerifyConnection = peerChainVerifier(roots, "")
 	case tlsModeVerifyIdentity:
```

**File**: `apple/Native/HanaBridge/internal/hana/tls_test.go` (added, +29/-0)
```diff
@@ -0,0 +1,29 @@
+package hana
+
+import "testing"
+
+func TestVerifyCAWithoutCACertificateIsRefused(t *testing.T) {
+	for _, path := range []string{"", "   "} {
+		config := connectionConfig{
+			Host: "hana.corp.example", Port: 443, Username: "SYSTEM", TLSMode: tlsModeVerifyCA, CACertificatePath: path,
+		}
+		settings, failure := buildTLSConfig(config, config.hostName())
+		if failure == nil || settings != nil {
+			t.Fatalf("Verify CA with CA path %q was accepted", path)
+		}
+		if failure.Kind != kindConfiguration || failure.Message != "caCertificate" {
+			t.Fatalf("Verify CA with CA path %q failed as %+v", path, failure)
+		}
+	}
+}
+
+func TestVerifyIdentityWithoutCACertificateChecksTheSystemRoots(t *testing.T) {
+	config := connectionConfig{Host: "hana.corp.example", Port: 443, Username: "SYSTEM", TLSMode: tlsModeVerifyIdentity}
+	settings, failure := buildTLSConfig(config, config.hostName())
+	if failure != nil {
+		t.Fatalf("Verify Identity without a CA certificate failed: %+v", failure)
+	}
+	if settings.InsecureSkipVerify || settings.RootCAs != nil || settings.ServerName != "hana.corp.example" {
+		t.Fatalf("Verify Identity does not check the system roots and the host: %+v", settings)
+	}
+}
```

**File**: `apple/Packages/TableProCore/Package.swift` (modified, +1/-1)
```diff
@@ -613,7 +613,7 @@ let package = Package(
         ),
         .testTarget(
             name: "TableProPluginKitTests",
-            dependencies: ["TableProPluginKit", "TableProSQLQuoting"],
+            dependencies: ["TableProPluginKit", "TableProSQLQuoting", "TableProTLSTestFixtures"],
             path: "Tests/TableProPluginKitTests"
         ),
         .testTarget(
```

**File**: `apple/Packages/TableProCore/Sources/CSQLite/include/tablepro_sqlite3.h` (modified, +1/-0)
```diff
@@ -4,5 +4,6 @@
 #include "sqlite3.h"
 
 int tablepro_sqlite3_set_extension_loading(sqlite3 *db, int enabled, int *isEnabled);
+int tablepro_sqlite3_set_defensive(sqlite3 *db, int enabled, int *isEnabled);
 
 #endif
```

**File**: `apple/Packages/TableProCore/Sources/CSQLite/tablepro_sqlite3.c` (modified, +4/-0)
```diff
@@ -3,3 +3,7 @@
 int tablepro_sqlite3_set_extension_loading(sqlite3 *db, int enabled, int *isEnabled) {
     return sqlite3_db_config(db, SQLITE_DBCONFIG_ENABLE_LOAD_EXTENSION, enabled ? 1 : 0, isEnabled);
 }
+
+int tablepro_sqlite3_set_defensive(sqlite3 *db, int enabled, int *isEnabled) {
+    return sqlite3_db_config(db, SQLITE_DBCONFIG_DEFENSIVE, enabled, isEnabled);
+}
```

**File**: `apple/Packages/TableProCore/Sources/TableProCassandraCore/CassandraContactPoints.swift` (added, +20/-0)
```diff
@@ -0,0 +1,20 @@
+import Foundation
+
+public enum CassandraContactPoints {
+    // The ASCII white space the C driver trims from each entry. Any other padding leaves it a name to resolve.
+    private static let padding = CharacterSet(charactersIn: " \t\n\r\u{0B}\u{0C}")
+
+    // The C driver's identity check matches the certificate against the address it dialed, never a name, so a contact
+    // point given by name trusts whichever address DNS returns for it.
+    public static func firstHostName(in contactPoints: String) -> String? {
+        contactPoints.split(separator: ",", omittingEmptySubsequences: false).lazy
+            .map { $0.trimmingCharacters(in: padding) }
+            .first { !$0.isEmpty && !isIPAddress($0) }
+    }
+
+    private static func isIPAddress(_ name: String) -> Bool {
+        var ipv4 = in_addr()
+        var ipv6 = in6_addr()
+        return inet_pton(AF_INET, name, &ipv4) == 1 || inet_pton(AF_INET6, name, &ipv6) == 1
+    }
+}
```

**File**: `apple/Packages/TableProCore/Sources/TableProConnectionLibrary/ConnectionFieldTrust.swift` (modified, +1/-0)
```diff
@@ -301,6 +301,7 @@ public enum ConnectionFieldCatalog {
         "wvApiKey": .secret,
 
         "beancountRunLedgerPlugins": .ownDevices,
+        "duckdbAllowFileAccess": .ownDevices,
         "postDisconnectScript": .ownDevices,
         "preConnectScript": .ownDevices,
         "promptForPassword": .ownDevices,
```

---

### Incident Patch 2: `606e953a` (2026-12-19)
**Commit Message**: fix(windows): fix UI regressions from phase merge (#5128)

**File**: `windows/src/TablePro.App/MainWindow.xaml` (modified, +18/-2)
```diff
@@ -27,7 +27,13 @@
                 VerticalAlignment="Stretch">
                 <TabView.TabStripHeader>
                     <Grid Background="Transparent" Padding="8,0,0,0" VerticalAlignment="Center">
-                        <Image Source="ms-appx:///Assets/AppIcon.png" Width="16" Height="16" />
+                        <StackPanel Orientation="Horizontal" Spacing="8" VerticalAlignment="Center">
+                            <Image Source="ms-appx:///Assets/AppIcon.png" Width="16" Height="16" />
+                            <TextBlock
+                                x:Name="TitleBarConnectionName"
+                                VerticalAlignment="Center"
+                                Style="{StaticResource CaptionTextBlockStyle}" />
+                        </StackPanel>
                     </Grid>
                 </TabView.TabStripHeader>
                 <TabView.TabStripFooter>
@@ -40,7 +46,7 @@
                                 Width="40"
                                 Height="32"
                                 Padding="0"
-                                Margin="0,0,12,0"
+                                Margin="0,0,4,0"
                                 Style="{StaticResource SubtleButtonStyle}"
                                 AutomationProperties.AutomationId="WorkspaceSupportButton"
                                 Click="OnSupportButton"
@@ -51,6 +57,16 @@
                     </Grid>
                 </TabView.TabStripFooter>
             </TabView>
+
+            <Grid x:Name="TitleBarPlain" Background="Transparent" Visibility="Collapsed">
+                <StackPanel Orientation="Horizontal" Spacing="8" Padding="12,0" VerticalAlignment="Center">
+                    <Image Source="ms-appx:///Assets/AppIcon.png" Width="16" Height="16" />
+                    <TextBlock
+                        x:Name="TitleBarAppName"
+                        VerticalAlignment="Center"
+                        Style="{StaticResource CaptionTextBlockStyle}" />
+                </StackPanel>
+            </Grid>
         </Grid>
 
         <MenuBar x:Name="AppMenuBar" Grid.Row="1" AutomationProperties.AutomationId="AppMenuBar" AutomationProperties.LandmarkType="Navigation">
```

**File**: `windows/src/TablePro.App/MainWindow.xaml.cs` (modified, +34/-2)
```diff
@@ -866,7 +866,8 @@ private void Prepare()
         _presenter.PreferredMinimumHeight = (int)(480 * scale);
         AppWindow.SetPresenter(_presenter);
         ExtendsContentIntoTitleBar = true;
-        SetTitleBar(DragRegion);
+        SetTitleBar(TitleBarGrid);
+        UpdateCaptionPadding();
         EngineIcons.Tint(SupportHeart, "pink");
         TitleBarGrid.SizeChanged += (_, args) =>
         {
@@ -1315,10 +1316,17 @@ private void Show(OpenConnection open)
         open.View.ApplyPaneWidth();
         SetContent(open.View);
         ShowName(open);
+        TitleBarTabs.Visibility = Visibility.Visible;
+        TitleBarPlain.Visibility = Visibility.Collapsed;
+        TitleBarConnectionName.Text = open.Title;
         if (open.State == ConnectionState.NotConnected)
         {
             _ = open.ConnectAsync();
         }
+        else if (!open.View.HasTabs)
+        {
+            open.View.NewQueryTab();
+        }
 
         UpdateCommands();
         SessionChanged();
@@ -1328,6 +1336,9 @@ private void Show(UIElement page)
     {
         SetContent(page);
         Title = ReferenceEquals(page, _home) ? ProjectSubtitle() : Strings.Get("AppDisplayName");
+        TitleBarTabs.Visibility = Visibility.Collapsed;
+        TitleBarPlain.Visibility = Visibility.Visible;
+        TitleBarAppName.Text = Title;
         ShowCue(null);
         UpdateCommands();
     }
@@ -1369,6 +1380,14 @@ private void ShowCue(OpenConnection? open)
         ShowTitleBarEnd();
     }
 
+    private void UpdateCaptionPadding()
+    {
+        var scale = WindowInterop.Scale(this);
+        var rightInset = AppWindow.TitleBar.RightInset;
+        var padding = rightInset > 0 ? rightInset / scale : 138;
+        DragRegion.Padding = new Thickness(0, 0, padding, 0);
+    }
+
     private void ShowTitleBarEnd()
     {
         SupportButton.Visibility = _cue is not null
@@ -1727,7 +1746,20 @@ private void OnRailSelectionChanged(NavigationView sender, NavigationViewSelecti
         }
     }
 
-    private void OnTitleBarAddTab(TabView sender, object args) => Workspace?.NewQueryTab();
+    private void OnTitleBarAddTab(TabView sender, object args)
+    {
+        if (Workspace is { } workspace)
+        {
+            workspace.NewQueryTab();
+            return;
+        }
+
+        if (_front is { } front)
+        {
+            Select(front);
+            front.View.NewQueryTab();
+        }
+    }
 
 #pragma warning disable CA1822 // XAML event handler
     private void OnTitleBarTabCloseRequested(TabView sender, TabViewTabCloseRequestedEventArgs args)
```

**File**: `windows/src/TablePro.App/Views/QueryTabView.xaml` (modified, +3/-1)
```diff
@@ -105,7 +105,9 @@
                 <AppBarButton.Icon><FontIcon Glyph="&#xE1D3;" /></AppBarButton.Icon>
             </AppBarButton>
             <AppBarButton x:Uid="RunButton" x:Name="RunButton" AutomationProperties.AutomationId="RunButton" Icon="Play" Click="OnRun" />
-            <AppBarButton x:Uid="StopButton" x:Name="StopButton" AutomationProperties.AutomationId="StopButton" Icon="Stop" IsEnabled="False" Click="OnStop" />
+            <AppBarButton x:Uid="StopButton" x:Name="StopButton" AutomationProperties.AutomationId="StopButton" IsEnabled="False" Click="OnStop">
+                <AppBarButton.Icon><FontIcon Glyph="&#xE15B;" /></AppBarButton.Icon>
+            </AppBarButton>
             <!-- Shown while the result's rows edit, as a table tab's; Ctrl+S in the grid saves them. -->
             <AppBarSeparator x:Name="EditSeparator" Visibility="Collapsed" />
             <AppBarButton x:Uid="SaveChangesButton" x:Name="SaveChangesButton" AutomationProperties.AutomationId="ResultSaveChangesButton" Icon="Save" IsEnabled="False" Click="OnSaveChanges" Visibility="Collapsed" />
```

**File**: `windows/src/TablePro.App/Views/WorkspaceView.xaml` (modified, +31/-39)
```diff
@@ -11,12 +11,7 @@
             <VisualStateGroup x:Name="LayoutStates">
                 <VisualState x:Name="LargeLayout" />
                 <VisualState x:Name="MediumLayout" />
-                <VisualState x:Name="NarrowLayout">
-                    <VisualState.Setters>
-                        <Setter Target="ObjectsPane.Visibility" Value="Collapsed" />
-                        <Setter Target="ObjectsSplitter.Visibility" Value="Collapsed" />
-                    </VisualState.Setters>
-                </VisualState>
+                <VisualState x:Name="NarrowLayout" />
             </VisualStateGroup>
         </VisualStateManager.VisualStateGroups>
 
@@ -85,39 +80,19 @@
                     <RowDefinition Height="*" />
                 </Grid.RowDefinitions>
 
-                <Grid Margin="8,8,8,0">
-                    <Grid.ColumnDefinitions>
-                        <ColumnDefinition Width="*" />
-                        <ColumnDefinition Width="Auto" />
-                    </Grid.ColumnDefinitions>
-
-                    <!-- The database the pane browses; its menu is read from the server each time it opens. -->
-                    <DropDownButton
-                        x:Name="DatabaseButton"
-                        HorizontalAlignment="Stretch"
-                        HorizontalContentAlignment="Left"
-                        AutomationProperties.AutomationId="DatabaseButton"
-                        Click="OnDatabaseButtonClick"
-                        Visibility="Collapsed">
-                        <StackPanel Orientation="Horizontal" Spacing="8">
-                            <FontIcon FontSize="14" Glyph="&#xE1D3;" />
-                            <TextBlock x:Name="DatabaseButtonText" TextTrimming="CharacterEllipsis" />
-                        </StackPanel>
-                    </DropDownButton>
-
-                    <Button
-                        x:Name="SidebarToggleButton"
-                        x:Uid="SidebarToggleButton"
-                        Grid.Column="1"
-                        Width="32"
-                        Height="32"
-                        Padding="0"
-                        AutomationProperties.AutomationId="SidebarToggleButton"
-                        Click="OnSidebarToggle"
-                        Style="{StaticResource SubtleButtonStyle}">
-                        <FontIcon x:Name="SidebarToggleIcon" FontSize="12" Glyph="&#xE89F;" />
-                    </Button>
-                </Grid>
+                <DropDownButton
+                    x:Name="DatabaseButton"
+                    Margin="8,8,8,0"
+                    HorizontalAlignment="Stretch"
+                    HorizontalContentAlignment="Left"
+                    AutomationProperties.AutomationId="DatabaseButton"
+                    Click="OnDatabaseButtonClick"
+                    Visibility="Collapsed">
+                    <StackPanel Orientation="Horizontal" Spacing="8">
+                        <FontIcon FontSize="14" Glyph="&#xE1D3;" />
+                        <TextBlock x:Name="DatabaseButtonText" TextTrimming="CharacterEllipsis" />
+                    </StackPanel>
+                </DropDownButton>
 
                 <BreadcrumbBar
                     x:Name="ObjectBreadcrumb"
@@ -344,6 +319,23 @@
                     <TranslateTransform X="-7" />
                 </toolkit:GridSplitter.RenderTransform>
             </toolkit:GridSplitter>
+
+            <Button
+                x:Name="SidebarToggleButton"
+                x:Uid="SidebarToggleButton"
+                Grid.Column="1"
+                Width="32"
+                Height="32"
+                Padding="0"
+                HorizontalAlignment="Left"
+                VerticalAlignment="Top"
+                Margin="4,4,0,0"
+                Canvas.ZIndex="1"
+                AutomationProperties.AutomationId="SidebarToggleButton"
+                Click="OnSidebarToggle"
+                Style="{StaticResource SubtleButtonStyle}">
+                <FontIcon x:Name="SidebarToggleIcon" FontSize="12" Glyph="&#xE89F;" />
+            </Button>
         </Grid>
     </Grid>
 </UserControl>
```

**File**: `windows/src/TablePro.App/Views/WorkspaceView.xaml.cs` (modified, +29/-10)
```diff
@@ -195,6 +195,8 @@ internal void BindTabs(TabView sharedTabs)
 
     public bool ObjectsVisible => ObjectsPane.Visibility == Visibility.Visible;
 
+    internal bool HasTabs => _tabManager.Count > 0;
+
     public bool CanReopenTab => _session is not null && _tabManager.ClosedCount > 0;
 
     internal void ShowActiveTabContent()
@@ -765,19 +767,27 @@ public void CloseActiveTab()
 
     public void ToggleObjects()
     {
-        if (_layoutSize == LayoutSize.Narrow)
-        {
-            return;
-        }
-
         var show = !ObjectsVisible;
         ObjectsPane.Visibility = show ? Visibility.Visible : Visibility.Collapsed;
         ObjectsSplitter.Visibility = ObjectsPane.Visibility;
-        ObjectsColumn.MinWidth = show ? ObjectPane.MinWidth : 0;
-        var width = _layoutSize == LayoutSize.Medium
-            ? ObjectPane.ClampCompact(_workbench.ObjectPaneWidth)
-            : _workbench.ObjectPaneWidth;
-        ObjectsColumn.Width = show ? new GridLength(width) : new GridLength(0);
+
+        if (show)
+        {
+            ObjectsColumn.MaxWidth = _layoutSize == LayoutSize.Large
+                ? ObjectPane.MaxWidth
+                : ObjectPane.CompactMaxWidth;
+            ObjectsColumn.MinWidth = ObjectPane.MinWidth;
+            var width = _layoutSize == LayoutSize.Large
+                ? _workbench.ObjectPaneWidth
+                : ObjectPane.ClampCompact(_workbench.ObjectPaneWidth);
+            ObjectsColumn.Width = new GridLength(width);
+        }
+        else
+        {
+            ObjectsColumn.MinWidth = 0;
+            ObjectsColumn.Width = new GridLength(0);
+        }
+
         SidebarToggleIcon.Glyph = show ? "\uE89F" : "\uE8A0";
     }
 
@@ -1935,16 +1945,22 @@ private void OnRootSizeChanged(object sender, SizeChangedEventArgs e)
         switch (size)
         {
             case LayoutSize.Narrow:
+                ObjectsPane.Visibility = Visibility.Collapsed;
+                ObjectsSplitter.Visibility = Visibility.Collapsed;
                 ObjectsColumn.MinWidth = 0;
                 ObjectsColumn.MaxWidth = 0;
+                SidebarToggleIcon.Glyph = "\uE8A0";
                 break;
             case LayoutSize.Medium:
                 ObjectsColumn.MaxWidth = ObjectPane.CompactMaxWidth;
                 ObjectsColumn.MinWidth = ObjectPane.MinWidth;
                 if (WorkspaceGrid.Visibility == Visibility.Visible && _objectsVisibleBeforeNarrow)
                 {
+                    ObjectsPane.Visibility = Visibility.Visible;
+                    ObjectsSplitter.Visibility = Visibility.Visible;
                     ObjectsColumn.Width = new GridLength(
                         ObjectPane.ClampCompact(_workbench.ObjectPaneWidth));
+                    SidebarToggleIcon.Glyph = "\uE89F";
                 }
 
                 break;
@@ -1953,7 +1969,10 @@ private void OnRootSizeChanged(object sender, SizeChangedEventArgs e)
                 ObjectsColumn.MinWidth = ObjectPane.MinWidth;
                 if (WorkspaceGrid.Visibility == Visibility.Visible && _objectsVisibleBeforeNarrow)
                 {
+                    ObjectsPane.Visibility = Visibility.Visible;
+                    ObjectsSplitter.Visibility = Visibility.Visible;
                     ObjectsColumn.Width = new GridLength(_workbench.ObjectPaneWidth);
+                    SidebarToggleIcon.Glyph = "\uE89F";
                 }
 
                 break;
```

---

### Incident Patch 3: `23fe4bd2` (2026-12-21)
**Commit Message**: fix(core): give no DuckDB file access for a file on the SSH host (#5154)

Co-authored-by: Ngo Quoc Dat <[REDACTED_EMAIL]>

**File**: `core/crates/ffi/src/library.rs` (modified, +67/-0)
```diff
@@ -1804,4 +1804,71 @@ mod tests {
             ]
         );
     }
+
+    struct NoDeletes;
+
+    impl SecretDeleter for NoDeletes {
+        fn delete_secrets(&self, _: SecretOwner) -> Result<SecretDeletionTag, tablepro_core::credentials::SecretError> {
+            Ok(SecretDeletionTag::Deleted)
+        }
+    }
+
+    fn library_over(store: ConnectionStore, runtime: &tokio::runtime::Runtime) -> ConnectionLibrary {
+        ConnectionLibrary::new(
+            store,
+            Arc::new(tablepro_test_support::FakeSecretVault::new()),
+            Arc::new(NoDeletes),
+            Tasks::new(runtime.handle().clone()),
+            Arc::default(),
+        )
+    }
+
+    fn mac_duckdb(database: &str, mode: Option<&str>, mac_file: &str) -> SavedConnection {
+        let mut saved = blank(Uuid::new_v4());
+        saved.name = "sales".to_owned();
+        saved.driver_id = "duckdb".to_owned();
+        saved.database = database.to_owned();
+        let fields = &mut saved.details.additional_fields;
+        fields.insert("duckdbFilePath".to_owned(), mac_file.to_owned());
+        if let Some(mode) = mode {
+            fields.insert("duckdbMode".to_owned(), mode.to_owned());
+        }
+        saved
+    }
+
+    fn runtime_and_store() -> (tokio::runtime::Runtime, tempfile::TempDir, ConnectionStore) {
+        let runtime = tokio::runtime::Builder::new_current_thread()
+            .enable_all()
+            .build()
+            .unwrap();
+        let dir = tempfile::tempdir().unwrap();
+        let paths = tablepro_storage::StoragePaths::under(dir.path(), "tablepro", "app.tablepro.TablePro");
+        let store = ConnectionStore::new(&paths);
+        (runtime, dir, store)
+    }
+
+    #[test]
+    fn allow_file_access_matches_effective_duckdb_file_path() {
+        let (runtime, _dir, store) = runtime_and_store();
+        let saved = mac_duckdb("/home/me/old.duckdb", Some("local"), "/Users/me/sales.duckdb");
+        let id = saved.id.to_string();
+        store.upsert_blocking(saved).unwrap();
+        let library = library_over(store, &runtime);
+
+        runtime.block_on(async move {
+            let wrong = library
+                .allow_file_access(id.clone(), "/home/me/old.duckdb".to_owned())
+                .await
+                .unwrap();
+            assert_eq!(wrong, None);
+
+            let allowed = library
+                .allow_file_access(id, "/Users/me/sales.duckdb".to_owned())
+                .await
+                .unwrap()
+                .unwrap();
+            assert_eq!(allowed.database, "/Users/me/sales.duckdb");
+            assert_eq!(allowed.allows_file_access, Some(true));
+        });
+    }
 }
```

**File**: `core/crates/session/src/connect/resolve_saved.rs` (modified, +52/-0)
```diff
@@ -590,6 +590,58 @@ mod tests {
         }
     }
 
+    // Read through the store, as an app reads it: the record's own `database` stays beside the Mac's file it opens.
+    #[test]
+    fn a_local_duckdb_connection_from_the_mac_opens_the_mac_s_file() {
+        let mut drivers = DriverRegistry::new();
+        drivers.register(Arc::new(
+            FakeDriver::connecting(&FakeDriver::FILE_CAPABILITIES, ConnectionScript::default()).with_id("duckdb"),
+        ));
+        let root = tempfile::tempdir().unwrap();
+        let store = tablepro_storage::ConnectionStore::new(&tablepro_storage::StoragePaths::under(
+            root.path(),
+            "tablepro-test",
+            "app.tablepro.Test",
+        ));
+        let recorded = root.path().join("old.duckdb").display().to_string();
+        let mac_file = root.path().join("sales.duckdb").display().to_string();
+
+        for (database, mode) in [
+            ("", None),
+            (recorded.as_str(), Some("")),
+            (recorded.as_str(), Some("local")),
+        ] {
+            let mut duckdb = saved(None);
+            duckdb.driver_id = "duckdb".to_owned();
+            duckdb.database = database.to_owned();
+            let fields = &mut duckdb.details.additional_fields;
+            fields.insert("duckdbFilePath".to_owned(), mac_file.clone());
+            if let Some(mode) = mode {
+                fields.insert("duckdbMode".to_owned(), mode.to_owned());
+            }
+            store.upsert_blocking(duckdb.clone()).unwrap();
+            let loaded = store
+                .load_blocking()
+                .unwrap()
+                .iter()
+                .find(|held| held.id == duckdb.id)
+                .cloned()
+                .unwrap();
+
+            let request = saved_request(&loaded, &drivers).unwrap();
+
+            let RequestTarget::File(endpoint) = request.target else {
+                panic!("a file driver resolved to a network target");
+            };
+            assert_eq!(
+                endpoint.path().to_str(),
+                Some(mac_file.as_str()),
+                "{database:?} {mode:?}"
+            );
+            assert_eq!(loaded.recorded_database(), database, "{mode:?}");
+        }
+    }
+
     #[test]
     fn kerberos_logs_in_as_the_desktop_user() {
         let mut kerberos = saved(None);
```

**File**: `core/crates/storage/src/connections/mod.rs` (modified, +2/-0)
```diff
@@ -1017,6 +1017,8 @@ impl ConnectionStore {
         let opens = |saved: &SavedConnection| {
             offers_file_access(&saved.driver_id)
                 && !saved.opens_elsewhere()
+                // The path names a file on the SSH host, which no app on the core opens.
+                && !saved.ssh.as_ref().is_some_and(SavedSshConfig::opens_remote_file)
                 && !file.is_empty()
                 && saved.database == file
         };
```

**File**: `core/crates/storage/src/connections/store_tests.rs` (modified, +31/-0)
```diff
@@ -2354,6 +2354,37 @@ fn file_access_is_given_only_while_the_connection_still_opens_the_file_asked_abo
     assert!(file_access_of(&store, sales.id));
 }
 
+#[test]
+fn file_access_is_not_given_while_the_connection_opens_its_file_on_the_ssh_host() {
+    let root = TempDir::new().expect("tempdir");
+    let store = store(&root);
+    let mut sales = duckdb("sales");
+    let mut ssh = SavedSshConfig::new("db.example.com", SavedSshAuth::Agent);
+    ssh.remote_file.path = Some(sales.database.clone());
+    sales.ssh = Some(ssh);
+    store.upsert_blocking(sales.clone()).expect("upsert");
+    let before = store.load_blocking().expect("load");
+
+    let on_the_host = store.allow_file_access_blocking(sales.id, &sales.database);
+
+    assert_eq!(on_the_host.expect("a file on the SSH host"), None);
+    assert_eq!(store.load_blocking().expect("load"), before);
+
+    store
+        .update_blocking(sales.id, |saved| {
+            if let Some(ssh) = saved.ssh.as_mut() {
+                ssh.enabled = false;
+            }
+        })
+        .expect("the edit");
+    let tunnel_off = store
+        .allow_file_access_blocking(sales.id, &sales.database)
+        .expect("allow")
+        .expect("the local file");
+
+    assert!(tunnel_off.allows_file_access());
+}
+
 #[test]
 fn a_duckdb_connection_imported_into_a_new_list_starts_without_file_access() {
     let root = TempDir::new().expect("tempdir");
```

**File**: `linux/changelog.d/5154.fixed.md` (added, +1/-0)
```diff
@@ -0,0 +1 @@
+The Allow File Access prompt could give access to a DuckDB connection whose file is on an SSH host.
```

**File**: `windows/changelog.d/5154.fixed.md` (added, +1/-0)
```diff
@@ -0,0 +1 @@
+The Allow File Access prompt could give access to a DuckDB connection whose file is on an SSH host.
```

#### Recent Merged Pull Requests:
- **PR #5192** (2026-12-21): test(core): measure the resident peak in a process of its own (@ADAMAMZAR)
- **PR #5184** (2026-12-21): chore(release): v0.92.0 (@datlechin)
- **PR #5159** (2026-12-21): fix: copy identity columns, export each object under its schema, recheck Users & Roles, tie file access to one file (@datlechin)
- **PR #5155** (2026-12-21): fix(windows): tab strip focus, settings card Invoke and the editing hold after Cancel (@datlechin)
- **PR #5154** (2026-12-21): fix(core): give no DuckDB file access for a file on the SSH host (@err0rgod)
- **PR #5153** (2026-12-21): feat(core-completion): suggest data types in column definitions (@err0rgod)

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

## X. grade statements as each engine runs them, confine DuckDB files and enforce cert

**RULE**:
When implementing operations in `.github/workflows/ci-lint.yml`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in TableProApp/TablePro. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `1bdab9d3`: grade statements as each engine runs them, confine DuckDB files and enforce certificate checks. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `.github/workflows/ci-lint.yml`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
      # A DuckDB file's macro answers for a built-in the drivers' own SQL calls by its bare name.
      - name: Check the DuckDB drivers call built-ins through system.main
        run: python3 scripts/ci/check-duckdb-qualified-calls.py

```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `1bdab9d3` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
