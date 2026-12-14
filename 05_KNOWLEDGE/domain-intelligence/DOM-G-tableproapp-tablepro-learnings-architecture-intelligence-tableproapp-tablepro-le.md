# Domain G — Architecture Intelligence: Architecture Intelligence: tableproapp-tablepro-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "tableproapp-tablepro-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-14T18:03:32.245Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-tableproapp-tablepro-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [tableproapp-tablepro-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-14T18:03:32.245Z`  
> **Learning ID**: `LEARN-EVO-tableproapp-tablepro-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), K (Quality & Verification Intelligence), F (Design Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 59%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from tableproapp-tablepro-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/tableproapp-tablepro-learnings.md`  
> **Source**: github ([https://github.com/TableProApp/TablePro](https://github.com/TableProApp/TablePro))  
> **Source Version**: `eab9885b`  
> **License**: AGPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-14T18:03:23.465Z  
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
> **Harvest Timestamp**: 2026-12-14T18:03:23.457Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `TableProApp/TablePro`
- **Description**: Free, open-source native database client for macOS, Linux, iPhone and iPad.
- **Primary Language / Ecosystem**: Swift
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 6637 stars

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

#endif

```

### Core Architecture Module: `apple/Packages/TableProCore/Sources/CSQLite/tablepro_sqlite3.c`
```
#include "tablepro_sqlite3.h"

int tablepro_sqlite3_set_extension_loading(sqlite3 *db, int enabled, int *isEnabled) {
    return sqlite3_db_config(db, SQLITE_DBCONFIG_ENABLE_LOAD_EXTENSION, enabled ? 1 : 0, isEnabled);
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
- **Issue #5004** (2026-12-13): **Oracle 11.2.0.1 always fails with ORA-01017 (11.2.0.4 and other clients work)**
  *Symptoms*: ### What happened?  Connecting to an Oracle 11g 11.2.0.1.0 server always fails with ORA-01017: invalid username/password; logon denied — on Test Connection and on connect.  The credentials are correct. Same host / port / service / password:  | Client | Result | |---|---| | Navicat Premium 16 | connects | | python-oracledb 26.2 thick (OCI 23.1) | connects → 11.2.0.1.0 | | python-oracledb thin | DPY-3010 (expected, 12.1+ baseline) | | TablePro | ORA-01017 |  Account: <account>, ACCOUNT_STATUS=OPEN, PASSWORD_VERSIONS="10G 11G".  On the wire (local TCP proxy, plaintext TNS, no network encryption) TablePro sends the complete 11g O5LOGON exchange: server AUTH_SESSKEY 48B + AUTH_VFR_DATA 10B, client AUTH_SESSKEY 48B + AUTH_PASSWORD 32B, SESSION_CLIENT_DRIVER_NAME="oracle-nio thn : 1.0.0". Same field set and sizes as the working OCI client. The server parses the whole request (it replies with SESSKEY/VFR_DATA and a final 22-byte packet), then rejects AUTH_PASSWORD.  So the 11g path is implemented; the verifier response is what 11.2.0.1 refuses.  Version matrix: 11.2.0.4 logs in fine (#4629) · 11.2.0.1 always ORA-01017.  Suggestion: if 11.2.0.1 is meant to be supported, revisit the AUTH_PASSWORD derivation for the pre-11.2.0.2 O5LOGON variant. If it is out of scope, fail explicitly ("Oracle 11.2.0.1 is not supported") instead of ORA-01017, which sends users hunting for a password that is correct.  Docs: README says 12.1+, plugin UI says "11.1 and later". They should agree.  ### Steps 

- **Issue #4933** (2026-12-09): **Pg Up and Pg Down don't work on the resultset table**
  *Symptoms*: ### What happened?  Pressing Page Up or Page Down while focused on the table does nothing.  ### Steps to reproduce  Run a query Move to the result table Press page down  ### Expected behavior  _No response_  ### Database type  _No response_  ### Database server version  _No response_  ### TablePro version  every version  ### Platform  macOS  ### OS version & hardware  _No response_  ### Installed from (Linux)  _No response_  ### Debugging information (Linux)  ```text  ```  ### Screenshots / Logs  _No response_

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

### Incident Patch 1: `45878cbe` (2026-12-14)
**Commit Message**: test(linux): fix the terminal's two app tests that failed in CI (#5015)

**File**: `linux/crates/app/src/services/terminal/launch.rs` (modified, +4/-2)
```diff
@@ -527,11 +527,13 @@ mod tests {
 
     #[test]
     fn the_roots_folder_goes_when_its_holder_does() {
-        let root = tempfile::tempdir().expect("a folder");
+        // A folder the root makes itself, as the app's is, since a temporary folder's mode follows the umask.
+        let parent = tempfile::tempdir().expect("a folder");
+        let root = parent.path().join("terminal");
         let mut tls = TlsConfig::disabled();
         tls.mode = TlsMode::VerifyFull;
 
-        let roots = trusted_roots(&target(TlsMode::VerifyFull), &tls, root.path()).expect("the roots");
+        let roots = trusted_roots(&target(TlsMode::VerifyFull), &tls, &root).expect("the roots");
 
         let Some(roots) = roots else {
             // A machine with no system store gives no bundle, and plan_cli refuses the mode then.
```

**File**: `linux/crates/app/src/ui/workspace/tests/terminal.rs` (modified, +4/-2)
```diff
@@ -16,8 +16,10 @@ fn a_new_terminal_tab_takes_the_keyboard_from_the_sidebar_search() {
         .set_terminal_enabled(true)
         .expect("the terminal on");
     let workspace = test.workspace();
-    let search = shell_of(&workspace).imp().table_search.get();
-    wait_until(WAIT, || search.is_mapped()).expect("the sidebar on screen");
+    let shell = shell_of(&workspace);
+    shell.imp().table_search_bar.set_search_mode(true);
+    let search = shell.imp().table_search.get();
+    wait_until(WAIT, || search.is_mapped()).expect("the sidebar's search on screen");
     search.grab_focus();
     let focused = || test.window.root().and_then(|root| root.focus());
     assert!(focused().is_some_and(|focus| focus.is_ancestor(&search) || focus == *search.upcast_ref::<gtk4::Widget>()));
```

---

### Incident Patch 2: `6256ceb6` (2026-12-14)
**Commit Message**: fix(linux): close the terminal follow-ups' review findings (#5020)

**File**: `apple/changelog.d/5020.added.md` (added, +1/-0)
```diff
@@ -0,0 +1 @@
+Shortcut presets now set the New Terminal Tab key when the app they come from has one.
```

**File**: `linux/changelog.d/5020.added.md` (added, +1/-0)
```diff
@@ -0,0 +1 @@
+Shortcut presets now set the New Terminal Tab key when the app they come from has one.
```

**File**: `linux/crates/app/src/ui/terminal/tests.rs` (modified, +2/-1)
```diff
@@ -268,7 +268,8 @@ fn every_accessible_text_method_answers_through_gtk() {
         &shown.tab,
         sh("printf 'echo hello_world\\n\\346\\227\\245 b\\n'; sleep 30"),
     );
-    wait_until(WAIT, || screen_text(&shown.tab).contains("hello_world")).expect("the output");
+    // Each line can arrive in a read of its own, and the test reads both.
+    wait_until(WAIT, || screen_text(&shown.tab).contains("\u{65e5} b")).expect("the output");
     let view = shown.tab.view();
     let session = view.session().expect("a session");
     assert_eq!(session.select_all(), Ok(true));
```

**File**: `linux/crates/app/src/ui/terminal/view/bidi.rs` (modified, +38/-3)
```diff
@@ -38,11 +38,29 @@ pub(crate) fn logical(order: Option<&VisualOrder>, visual: u16) -> u16 {
     order.map_or(visual, |order| order.logical_of(visual))
 }
 
-// The text that can open a right-to-left run: strong right-to-left letters and marks, and the explicit right-to-left
-// embedding, override and isolates.
+// The text that can open a right-to-left run: strong right-to-left letters and marks, Arabic numbers, which read
+// right to left in groups even with no letter beside them, and the explicit right-to-left embedding, override and
+// isolates.
 fn starts_rtl(character: char) -> bool {
     pango::unichar_direction(character) == pango::Direction::Rtl
         || matches!(character, '\u{202b}' | '\u{202e}' | '\u{2067}' | '\u{2068}')
+        || arabic_number(character)
+}
+
+// Unicode's bidirectional class AN.
+fn arabic_number(character: char) -> bool {
+    matches!(
+        u32::from(character),
+        0x0600..=0x0605
+            | 0x0660..=0x0669
+            | 0x066B..=0x066C
+            | 0x06DD
+            | 0x0890..=0x0891
+            | 0x08E2
+            | 0x10D30..=0x10D39
+            | 0x10D40..=0x10D49
+            | 0x10E60..=0x10E7E
+    )
 }
 
 // A cell's run in the text handed to Pango: its first byte, its logical column and the columns it covers.
@@ -195,7 +213,7 @@ mod tests {
             terminal.write(b"\x1b[?1049h");
         }
         terminal.write(bytes);
-        let mut view = RenderView::new(&mut terminal).expect("a render view");
+        let mut view = RenderView::new(&terminal).expect("a render view");
         let frame = view.fetch(&mut terminal).expect("a frame");
         let context = gtk4::prelude::WidgetExt::pango_context(&gtk4::Label::new(None));
         visual_order(&context, frame, 0)
@@ -233,6 +251,23 @@ mod tests {
         }
     }
 
+    #[gtk4::test]
+    fn two_arabic_numbers_swap_and_keep_their_digits_in_order() {
+        let order = order_of("\u{661}\u{662} \u{663}\u{664}".as_bytes(), false).expect("a reordered row");
+
+        assert_eq!(drawn(&order), [3, 4, 2, 0, 1, 5, 6, 7, 8, 9, 10, 11]);
+    }
+
+    #[test]
+    fn arabic_numbers_are_the_unicode_an_class() {
+        for character in ['\u{660}', '\u{669}', '\u{6dd}', '\u{10d40}', '\u{10d49}', '\u{10e60}'] {
+            assert!(arabic_number(character), "{character:?}");
+        }
+        for character in ['0', '\u{6f0}', 'a', '\u{5d0}'] {
+            assert!(!arabic_number(character), "{character:?}");
+        }
+    }
+
     #[gtk4::test]
     fn the_alternate_screen_stays_logical() {
         assert_eq!(order_of("\u{5d0}\u{5d1}\u{5d2}".as_bytes(), true), None);
```

**File**: `linux/crates/app/src/ui/terminal/view/box_table.rs` (modified, +134/-132)
```diff
@@ -3,137 +3,139 @@
 
 use super::builtin::{BoxGlyph, Corner, Diagonal, dash, lines};
 
+// U+2500 to U+257F, in order.
+const BOX_GLYPHS: [BoxGlyph; 128] = [
+    lines(0, 1, 0, 1),                     // U+2500
+    lines(0, 2, 0, 2),                     // U+2501
+    lines(1, 0, 1, 0),                     // U+2502
+    lines(2, 0, 2, 0),                     // U+2503
+    dash(false, 3, 1),                     // U+2504
+    dash(false, 3, 2),                     // U+2505
+    dash(true, 3, 1),                      // U+2506
+    dash(true, 3, 2),                      // U+2507
+    dash(false, 4, 1),                     // U+2508
+    dash(false, 4, 2),                     // U+2509
+    dash(true, 4, 1),                      // U+250A
+    dash(true, 4, 2),                      // U+250B
+    lines(0, 1, 1, 0),                     // U+250C
+    lines(0, 2, 1, 0),                     // U+250D
+    lines(0, 1, 2, 0),                     // U+250E
+    lines(0, 2, 2, 0),                     // U+250F
+    lines(0, 0, 1, 1),                     // U+2510
+    lines(0, 0, 1, 2),                     // U+2511
+    lines(0, 0, 2, 1),                     // U+2512
+    lines(0, 0, 2, 2),                     // U+2513
+    lines(1, 1, 0, 0),                     // U+2514
+    lines(1, 2, 0, 0),                     // U+2515
+    lines(2, 1, 0, 0),                     // U+2516
+    lines(2, 2, 0, 0),                     // U+2517
+    lines(1, 0, 0, 1),                     // U+2518
+    lines(1, 0, 0, 2),                     // U+2519
+    lines(2, 0, 0, 1),                     // U+251A
+    lines(2, 0, 0, 2),                     // U+251B
+    lines(1, 1, 1, 0),                     // U+251C
+    lines(1, 2, 1, 0),                     // U+251D
+    lines(2, 1, 1, 0),                     // U+251E
+    lines(1, 1, 2, 0),                     // U+251F
+    lines(2, 1, 2, 0),                     // U+2520
+    lines(2, 2, 1, 0),                     // U+2521
+    lines(1, 2, 2, 0),                     // U+2522
+    lines(2, 2, 2, 0),                     // U+2523
+    lines(1, 0, 1, 1),                     // U+2524
+    lines(1, 0, 1, 2),                     // U+2525
+    lines(2, 0, 1, 1),                     // U+2526
+    lines(1, 0, 2, 1),                     // U+2527
+    lines(2, 0, 2, 1),                     // U+2528
+    lines(2, 0, 1, 2),                     // U+2529
+    lines(1, 0, 2, 2),                     // U+252A
+    lines(2, 0, 2, 2),                     // U+252B
+    lines(0, 1, 1, 1),                     // U+252C
+    lines(0, 1, 1, 2),                     // U+252D
+    lines(0, 2, 1, 1),                     // U+252E
+    lines(0, 2, 1, 2),                     // U+252F
+    lines(0, 1, 2, 1),                     // U+2530
+    lines(0, 1, 2, 2),                     // U+2531
+    lines(0, 2, 2, 1),                     // U+2532
+    lines(0, 2, 2, 2),                     // U+2533
+    lines(1, 1, 0, 1),                     // U+2534
+    lines(1, 1, 0, 2),                     // U+2535
+    lines(1, 2, 0, 1),                     // U+2536
+    lines(1, 2, 0, 2),                     // U+2537
+    lines(2, 1, 0, 1),                     // U+2538
+    lines(2, 1, 0, 2),                     // U+2539
+    lines(2, 2, 0, 1),                     // U+253A
+    lines(2, 2, 0, 2),                     // U+253B
+    lines(1, 1, 1, 1),                     // U+253C
+    lines(1, 1, 1, 2),                     // U+253D
+    lines(1, 2, 1, 1),                     // U+253E
+    lines(1, 2, 1, 2),                     // U+253F
+    lines(2, 1, 1, 1),                     // U+2540
+    lines(1, 1, 2, 1),                     // U+2541
+    lines(2, 1, 2, 1),                     // U+2542
+    lines(2, 1, 1, 2),                     // U+2543
+    lines(2, 2, 1, 1),                     // U+2544
+    lines(1, 1, 2, 2),                     // U+2545
+    lines(1, 2, 2, 1),                     // U+2546
+    lines(2, 2, 1, 2),                     // U+2547
+    lines(1, 2, 2, 2),                     // U+2548
+    lines(2, 1, 2, 2),                     // U+2549
+    lines(2, 2, 2, 1),                     // U+254A
+    lines(2, 2, 2, 2),                     // U+254B
+    dash(false, 2, 1),                     // U+254C
+    dash(false, 2, 2),                     // U+254D
+    dash(true, 2, 1),                      // U+254E
+    dash(true, 2, 2),                      // U+254F
+    lines(0, 3, 0, 3),                     // U+2550
+    lines(3, 0, 3, 0),                     // U+2551
+    lines(0, 3, 1, 0),                     // U+2552
+    lines(0, 1, 3, 0),                     // U+2553
+    lines(0, 3, 3, 0),                     // U+2554
+    lines(0, 0, 1, 3),                     // U+2555
+    lines(0, 0, 3, 1),                     // U+2556
+    lines(0, 0, 3, 3),                     // U+2557
+    lines(1, 3, 0, 0),                     // U+2558
+    lines(3, 1, 0, 0),            
```

**File**: `linux/crates/app/src/ui/terminal/view/builtin.rs` (modified, +89/-21)
```diff
@@ -64,24 +64,11 @@ struct Pen<'a> {
     snapshot: &'a gtk::Snapshot,
     color: gdk::RGBA,
     scale: f64,
+    // A stroke reaches half its width past its path, so it is clipped to its cell, which the next cell's text owns.
+    cell: graphene::Rect,
 }
 
 impl Pen<'_> {
-    // To whole device pixels, so two cells' shapes meet on the same pixel.
-    fn snap(&self, value: f64) -> f64 {
-        (value * self.scale).round() / self.scale
-    }
-
-    fn fill(&self, left: f64, top: f64, right: f64, bottom: f64) {
-        let (left, top, right, bottom) = (self.snap(left), self.snap(top), self.snap(right), self.snap(bottom));
-        if right > left && bottom > top {
-            self.snapshot.append_color(
-                &self.color,
-                &graphene::Rect::new(left as f32, top as f32, (right - left) as f32, (bottom - top) as f32),
-            );
-        }
-    }
-
     // A rectangle already in device pixels.
     fn fill_px(&self, left: f64, top: f64, right: f64, bottom: f64) {
         if right > left && bottom > top {
@@ -99,8 +86,10 @@ impl Pen<'_> {
     }
 
     fn stroke(&self, path: &gsk::PathBuilder, width: f64) {
+        self.snapshot.push_clip(&self.cell);
         self.snapshot
             .append_stroke(&path.to_path(), &gsk::Stroke::new(width as f32), &self.color);
+        self.snapshot.pop();
     }
 
     fn fill_path(&self, path: &gsk::PathBuilder) {
@@ -114,6 +103,7 @@ pub(super) fn draw(snapshot: &gtk::Snapshot, scalar: u32, cell: Cell, color: gdk
         snapshot,
         color,
         scale: metrics.scale,
+        cell: graphene::Rect::new(cell.left as f32, 0.0, cell.width as f32, cell.height as f32),
     };
     match box_glyph(scalar) {
         Some(glyph) => draw_box(&pen, glyph, cell, metrics),
@@ -165,7 +155,11 @@ fn draw_box(pen: &Pen<'_>, glyph: BoxGlyph, cell: Cell, metrics: CellMetrics) {
         }
         BoxGlyph::Arc(corner) => {
             let right_edge = cell.left + cell.width;
-            let radius = cell.width.min(cell.height) / 2.0;
+            // The stroke's middle sits on a pixel, a little off the cell's, and the curve keeps inside the cell.
+            let radius = (center_x - cell.left)
+                .min(right_edge - center_x)
+                .min(center_y)
+                .min(cell.height - center_y);
             let (from_y, to_x) = match corner {
                 Corner::DownRight => (cell.height, right_edge),
                 Corner::DownLeft => (cell.height, cell.left),
@@ -325,9 +319,23 @@ fn quadrants(scalar: u32) -> [bool; 4] {
 
 fn draw_block(pen: &Pen<'_>, scalar: u32, cell: Cell, metrics: CellMetrics) {
     let (left, width, height) = (cell.left, cell.width, cell.height);
-    // Fractions of the cell, left to right and top to bottom.
-    let fill =
-        |x0: f64, y0: f64, x1: f64, y1: f64| pen.fill(left + x0 * width, y0 * height, left + x1 * width, y1 * height);
+    let px = |logical: f64| (logical * pen.scale).round();
+    let (x0, cell_width, cell_height) = (px(left), px(width), px(height));
+    // Fractions of the cell, left to right and top to bottom, in device pixels. A block too thin for one keeps a pixel
+    // on the side of the cell it belongs to, so it never draws nothing.
+    let fill = |from_x: f64, from_y: f64, to_x: f64, to_y: f64| {
+        let keep = |from: f64, to: f64, length: f64| {
+            let (start, end) = ((from * length).round(), (to * length).round());
+            match (end > start, to >= 1.0) {
+                (true, _) => (start, end),
+                (false, true) => (end - 1.0, end),
+                (false, false) => (start, start + 1.0),
+            }
+        };
+        let (x_start, x_end) = keep(from_x, to_x, cell_width);
+        let (y_start, y_end) = keep(from_y, to_y, cell_height);
+        pen.fill_px(x0 + x_start, y_start, x0 + x_end, y_end);
+    };
     let eighths = |count: u32| f64::from(count) / 8.0;
     match scalar {
         0x2580 => fill(0.0, 0.0, 1.0, 0.5),
@@ -341,8 +349,9 @@ fn draw_block(pen: &Pen<'_>, scalar: u32, cell: Cell, metrics: CellMetrics) {
                 snapshot: pen.snapshot,
                 color: shade,
                 scale: pen.scale,
+                cell: pen.cell,
             };
-            shaded.fill(left, 0.0, left + width, height);
+            shaded.fill_px(x0, 0.0, x0 + cell_width, cell_height);
         }
         0x2594 => fill(0.0, 0.0, 1.0, eighths(1)),
         0x2595 => fill(1.0 - eighths(1), 0.0, 1.0, 1.0),
@@ -376,7 +385,7 @@ fn draw_block(pen: &Pen<'_>, scalar: u32, cell: Cell, metrics: CellMetrics) {
                 path.close();
                 pen.fill_path(&path);
             } else {
-                pen.stroke(&path, pen.snap(metrics.line).max(1.0 / pen.scale));
+                pen.stroke(&path, px(metrics.line).max(1.0) / pen.scale);
             }
         }
         _ => {}
@@ -509,6 +518,65 @@ mod tests {
         );
     }
 
+    #[gtk4::test]
+    fn an_eighth_block_keeps_a
```

**File**: `linux/crates/app/src/ui/terminal/view/imp.rs` (modified, +28/-25)
```diff
@@ -711,28 +711,25 @@ impl TerminalView {
         self.schedule_refresh();
     }
 
-    // Built from the grid itself, so the mouse encoder counts the view's columns and rows: the view's own size
-    // rounded to device pixels at a fractional scale can hold one cell fewer.
     pub(super) fn surface(&self) -> SurfaceSize {
+        let view = self.obj();
         let scale = self.scale();
         let (cell_width_px, cell_height_px) = self.metrics.get().device_px(scale);
-        let (cols, rows) = self.grid.get();
-        let padding = (PADDING * scale).round().max(0.0) as u32;
+        let px = |logical: i32| (f64::from(logical) * scale).round().max(0.0) as u32;
         SurfaceSize {
-            width_px: padding * 2 + cell_width_px.saturating_mul(u32::from(cols)),
-            height_px: padding * 2 + cell_height_px.saturating_mul(u32::from(rows)),
+            width_px: px(view.width()),
+            height_px: px(view.height()),
             cell_width_px,
             cell_height_px,
-            padding_top_px: padding,
-            padding_bottom_px: padding,
-            padding_left_px: padding,
-            padding_right_px: padding,
+            padding_top_px: px(PADDING as i32),
+            padding_bottom_px: px(PADDING as i32),
+            padding_left_px: px(PADDING as i32),
+            padding_right_px: px(PADDING as i32),
         }
     }
 
-    // In the encoder's device pixels: from the padding `surface` gives it, at the distance the point is from the
-    // grid as drawn, so it finds the cell the view shows. The program reads logical columns, so a point over a
-    // reordered row moves to its logical cell.
+    // The program reads logical columns, so a point over a cell of a reordered row moves to that cell's logical
+    // place; any other point, one past the grid's edge included, is reported as it is.
     pub(super) fn mouse_event(
         &self,
         action: MouseAction,
@@ -742,25 +739,37 @@ impl TerminalView {
         state: gdk::ModifierType,
     ) -> MouseEvent {
         let scale = self.scale();
-        let padding = (PADDING * scale).round();
-        let px = |logical: f64| (padding + (logical - PADDING) * scale).max(0.0) as f32;
         MouseEvent {
             action,
             button,
             mods: super::keys::mods_of(state, self.right.get()),
-            x_px: px(self.logical_x(x, y)),
-            y_px: px(y),
+            x_px: (self.logical_x(x, y) * scale) as f32,
+            y_px: (y * scale) as f32,
         }
     }
 
+    fn on_grid(&self, x: f64, y: f64) -> bool {
+        let metrics = self.metrics.get();
+        let (cols, rows) = self.grid.get();
+        x >= PADDING
+            && y >= PADDING
+            && x < PADDING + metrics.width * f64::from(cols)
+            && y < PADDING + metrics.height * f64::from(rows)
+    }
+
     fn logical_x(&self, x: f64, y: f64) -> f64 {
+        if !self.on_grid(x, y) {
+            return x;
+        }
         let drawn = self.drawn_cell_at(x, y);
         let scene = self.scene.borrow();
         let Some(order) = scene.order(drawn.y) else {
             return x;
         };
         let width = self.metrics.get().width;
-        let within = (x - PADDING - f64::from(drawn.x) * width).clamp(0.0, width);
+        // Short of the cell's far edge, which is the next logical cell's near one.
+        let inside = (width - 1.0 / self.scale()).max(0.0);
+        let within = (x - PADDING - f64::from(drawn.x) * width).clamp(0.0, inside);
         PADDING + f64::from(order.logical_of(drawn.x)) * width + within
     }
 
@@ -826,13 +835,7 @@ impl TerminalView {
     }
 
     fn link_id_at(&self, x: f64, y: f64) -> u32 {
-        let metrics = self.metrics.get();
-        let (cols, rows) = self.grid.get();
-        let inside = x >= PADDING
-            && y >= PADDING
-            && x < PADDING + metrics.width * f64::from(cols)
-            && y < PADDING + metrics.height * f64::from(rows);
-        if !inside {
+        if !self.on_grid(x, y) {
             return 0;
         }
         let cell = self.cell_at(x, y);
```

**File**: `linux/crates/app/src/ui/terminal/view/input.rs` (modified, +17/-4)
```diff
@@ -65,7 +65,7 @@ pub(super) fn install(view: &TerminalView) {
     let weak = view.downgrade();
     keys.connect_modifiers(move |_, state| {
         if let Some(view) = weak.upgrade() {
-            view.imp().control.set(state.contains(gdk::ModifierType::CONTROL_MASK));
+            view.imp().control.set(link_modifiers(state));
             view.imp().track_pointer();
         }
         glib::Propagation::Proceed
@@ -356,10 +356,14 @@ pub(super) fn shown_address(uri: &str) -> String {
     shown
 }
 
+// Ctrl alone, which the hand pointer shows and a click acts on.
+fn link_modifiers(state: gdk::ModifierType) -> bool {
+    state & SHORTCUT_MODS == gdk::ModifierType::CONTROL_MASK
+}
+
 // Ctrl and a primary click open the link under it, whatever the program does with the mouse.
 fn opens_link(view: &TerminalView, number: u32, state: gdk::ModifierType, x: f64, y: f64) -> Option<String> {
-    let held = state & SHORTCUT_MODS;
-    (number == 1 && held == gdk::ModifierType::CONTROL_MASK)
+    (number == 1 && link_modifiers(state))
         .then(|| view.imp().link_at(x, y))
         .flatten()
 }
@@ -472,12 +476,21 @@ fn install_motion(view: &TerminalView) {
         };
         view.imp().pointer.set(Some((x, y)));
         let state = controller.current_event_state();
-        view.imp().control.set(state.contains(gdk::ModifierType::CONTROL_MASK));
+        view.imp().control.set(link_modifiers(state));
         view.imp().track_pointer();
         if program_takes_mouse(&view, state) {
             send_mouse(&view, MouseAction::Motion, view.imp().held.get(), x, y, state);
         }
     });
+    // A view shown under a still pointer, as after a tab switch from the keyboard, gets an enter and no motion.
+    let weak = view.downgrade();
+    motion.connect_enter(move |controller, x, y| {
+        if let Some(view) = weak.upgrade() {
+            view.imp().pointer.set(Some((x, y)));
+            view.imp().control.set(link_modifiers(controller.current_event_state()));
+            view.imp().track_pointer();
+        }
+    });
     let weak = view.downgrade();
     motion.connect_leave(move |_| {
         if let Some(view) = weak.upgrade() {
```

---

### Incident Patch 3: `b8ac0b25` (2026-12-14)
**Commit Message**: feat(linux): open terminal links, draw right-to-left rows and box glyphs, and open a row's client from the tree (#5019)

**File**: `apple/TablePro/Views/Terminal/TerminalBoxTable.swift` (modified, +2/-2)
```diff
@@ -1,5 +1,5 @@
-// Generated by apple/scripts/terminal/generate-tables.py from libghostty-vt's src/font/sprite/draw/box.zig. Do
-// not edit.
+// Generated by scripts/ghostty-vt/generate-tables.py from libghostty-vt's src/font/sprite/draw/box.zig. Do not
+// edit.
 
 let terminalBoxGlyphs: [UInt32: TerminalBoxGlyph] = [
     0x2500: .lines(up: 0, right: 1, down: 0, left: 1),
```

**File**: `apple/TablePro/Views/Terminal/TerminalKeyMap.swift` (modified, +2/-2)
```diff
@@ -1,5 +1,5 @@
-// Generated by apple/scripts/terminal/generate-tables.py from libghostty-vt's src/input/keycodes.zig (mac
-// column) and key/event.h. Do not edit.
+// Generated by scripts/ghostty-vt/generate-tables.py from libghostty-vt's src/input/keycodes.zig (mac column)
+// and key/event.h. Do not edit.
 
 // A Mac virtual key code to its GhosttyKey value, the W3C UI Events `code` TerminalKeyEvent.key takes.
 let terminalKeyCodes: [UInt16: UInt32] = [
```

**File**: `apple/scripts/terminal/generate-tables.py` (removed, +0/-107)
```diff
@@ -1,107 +0,0 @@
-#!/usr/bin/env python3
-"""Writes the terminal view's key map and box-drawing table from libghostty-vt's source.
-
-Usage: generate-tables.py <libghostty-vt source folder> <key/event.h>
-
-The source folder is the libghostty-vt tarball core/crates/ghostty-vt-sys/ghostty-vt.lock pins, unpacked; event.h is in
-the prefix scripts/ghostty-vt/build-prefix.sh builds, under include/ghostty/vt/key. Run it after the lock moves to
-another release and commit what it writes.
-"""
-
-from __future__ import annotations
-
-import re
-import sys
-from pathlib import Path
-
-VIEWS = Path(__file__).resolve().parents[2] / "TablePro" / "Views" / "Terminal"
-WEIGHTS = {"light": 1, "heavy": 2, "double": 3}
-
-
-def key_map(source: Path, header: Path) -> str:
-    zig = (source / "src/input/keycodes.zig").read_text(encoding="utf-8")
-    values = dict(re.findall(r"^\s+(GHOSTTY_KEY_[A-Z0-9_]+) = (\d+),", header.read_text(encoding="utf-8"), re.M))
-    names = dict(re.findall(r'\.\{\s*"([A-Za-z0-9]+)",\s*\.([a-z0-9_]+)\s*\}', zig))
-    rows = re.findall(
-        r'\.\{\s*0x[0-9a-fA-F]+,\s*0x[0-9a-fA-F]+,\s*0x[0-9a-fA-F]+,\s*0x[0-9a-fA-F]+,\s*0x([0-9a-fA-F]+),\s*"([A-Za-z0-9]*)"\s*\}',
-        zig,
-    )
-    entries, missing = [], []
-    for mac, code in rows:
-        keycode = int(mac, 16)
-        if keycode == 0xFFFF or not code:
-            continue
-        name = names.get(code)
-        if not name:
-            missing.append(code)
-            continue
-        name = name[4:] if name.startswith("key_") and len(name) == 5 else name
-        constant = "GHOSTTY_KEY_" + name.upper()
-        if constant not in values:
-            missing.append(f"{code} ({constant})")
-            continue
-        entries.append((keycode, int(values[constant]), code))
-    sys.stderr.write(f"key map: {len(entries)} entries; no C value for {', '.join(missing) or 'none'}\n")
-    lines = [
-        "// Generated by apple/scripts/terminal/generate-tables.py from libghostty-vt's src/input/keycodes.zig (mac",
-        "// column) and key/event.h. Do not edit.",
-        "",
-        "// A Mac virtual key code to its GhosttyKey value, the W3C UI Events `code` TerminalKeyEvent.key takes.",
-        "let terminalKeyCodes: [UInt16: UInt32] = [",
-    ]
-    lines += [f"    0x{keycode:02X}: {value}, // {code}" for keycode, value, code in sorted(entries)]
-    lines.append("]")
-    return "\n".join(lines) + "\n"
-
-
-def box_table(source: Path) -> str:
-    zig = (source / "src/font/sprite/draw/box.zig").read_text(encoding="utf-8")
-    pattern = (
-        r"0x(25[0-7][0-9a-fA-F])\s*=>\s*(linesChar\([^)]*\{([^}]*)\}\)|dash(Horizontal|Vertical)\(\s*metrics,\s*canvas,"
-        r"\s*(\d),\s*Thickness\.(\w+)|try arc\(metrics, canvas, \.(\w+), \.(\w+)\)|(\w+Diagonal\w*)\()"
-    )
-    glyphs = {}
-    for match in re.finditer(pattern, zig):
-        point = int(match.group(1), 16)
-        if match.group(3) is not None:
-            arms = dict(re.findall(r"\.(\w+)\s*=\s*\.(\w+)", match.group(3)))
-            up, right, down, left = (WEIGHTS.get(arms.get(side), 0) for side in ("up", "right", "down", "left"))
-            glyphs[point] = f".lines(up: {up}, right: {right}, down: {down}, left: {left})"
-        elif match.group(4):
-            vertical = "true" if match.group(4) == "Vertical" else "false"
-            glyphs[point] = f".dash(vertical: {vertical}, count: {match.group(5)}, weight: {WEIGHTS[match.group(6)]})"
-        elif match.group(7):
-            glyphs[point] = f".arc(.{match.group(7)})"
-        elif match.group(9):
-            kind = match.group(9)
-            if "Cross" in kind:
-                glyphs[point] = ".diagonal(.cross)"
-            elif "UpperRight" in kind:
-                glyphs[point] = ".diagonal(.upperRightToLowerLeft)"
-            else:
-                glyphs[point] = ".diagonal(.upperLeftToLowerRight)"
-    missing = [f"U+{point:04X}" for point in range(0x2500, 0x2580) if point not in glyphs]
-    sys.stderr.write(f"box table: {len(glyphs)} entries; missing {', '.join(missing) or 'none'}\n")
-    lines = [
-        "// Generated by apple/scripts/terminal/generate-tables.py from libghostty-vt's src/font/sprite/draw/box.zig. Do",
-        "// not edit.",
-        "",
-        "let terminalBoxGlyphs: [UInt32: TerminalBoxGlyph] = [",
-    ]
-    lines += [f"    0x{point:04X}: {glyph}," for point, glyph in sorted(glyphs.items())]
-    lines.append("]")
-    return "\n".join(lines) + "\n"
-
-
-def main() -> int:
-    if len(sys.argv) != 3:
-        sys.stderr.write(__doc__)
-        return 2
-    source, header = Path(sys.argv[1]), Path(sys.argv[2])
-    (VIEWS / "TerminalKeyMap.swift").write_text(key_map(source, header), encoding="utf-8")
-    (VIEWS / "TerminalBoxTable.swift").write_text(box_table(source), encoding="utf-8")
-    return 0
-
-
-if __name__ == "__main__":
-    sys.exit(main())
```

**File**: `core/crates/core/keymaps.json` (modified, +2/-1)
```diff
@@ -95,7 +95,8 @@
         { "action": "toggleHistory", "key": "ctrl+alt+e", "mac": "alt+cmd+e" },
         { "action": "showSettings", "key": "ctrl+alt+s", "mac": "cmd+," },
         { "action": "cancelQuery", "key": "ctrl+f2", "mac": "cmd+f2" },
-        { "action": "commitTransaction", "key": "ctrl+shift+alt+enter", "mac": "shift+alt+cmd+enter" }
+        { "action": "commitTransaction", "key": "ctrl+shift+alt+enter", "mac": "shift+alt+cmd+enter" },
+        { "action": "newTerminalTab", "key": "alt+f12" }
       ]
     },
     {
```

**File**: `core/crates/core/src/keymap/context.rs` (modified, +2/-1)
```diff
@@ -39,7 +39,8 @@ impl KeymapAction {
             | Self::ToggleHistory
             | Self::CommitTransaction
             | Self::DiscardChanges
-            | Self::ShowSettings => CommandContext::Global,
+            | Self::ShowSettings
+            | Self::NewTerminalTab => CommandContext::Global,
         }
     }
 }
```

**File**: `core/crates/core/src/keymap/mod.rs` (modified, +4/-1)
```diff
@@ -50,10 +50,11 @@ pub enum KeymapAction {
     CommitTransaction,
     DiscardChanges,
     ShowSettings,
+    NewTerminalTab,
 }
 
 impl KeymapAction {
-    pub const ALL: [Self; 24] = [
+    pub const ALL: [Self; 25] = [
         Self::ExecuteQuery,
         Self::ExecuteAllStatements,
         Self::ExplainQuery,
@@ -78,6 +79,7 @@ impl KeymapAction {
         Self::CommitTransaction,
         Self::DiscardChanges,
         Self::ShowSettings,
+        Self::NewTerminalTab,
     ];
 
     pub fn as_str(self) -> &'static str {
@@ -106,6 +108,7 @@ impl KeymapAction {
             Self::CommitTransaction => "commitTransaction",
             Self::DiscardChanges => "discardChanges",
             Self::ShowSettings => "showSettings",
+            Self::NewTerminalTab => "newTerminalTab",
         }
     }
 
```

**File**: `core/crates/core/tests/keymaps.rs` (modified, +15/-0)
```diff
@@ -237,6 +237,21 @@ fn the_decided_rows_are_in_the_file() {
             "{id}"
         );
     }
+    // A source with a key of its own for a terminal gives the same chord everywhere.
+    let mut terminal_keys = Vec::new();
+    for summary in keymap::presets().expect("the bundled presets") {
+        for platform in summary.platforms.iter().copied() {
+            if let Some(found) = chord(&summary.id, platform, KeymapAction::NewTerminalTab) {
+                terminal_keys.push((summary.id.clone(), found));
+            }
+        }
+    }
+    assert_eq!(terminal_keys.len(), 3, "{terminal_keys:?}");
+    assert!(
+        terminal_keys
+            .iter()
+            .all(|(id, found)| *id == terminal_keys[0].0 && found == "alt+f12")
+    );
     // DBeaver's macOS Control chords stay Control.
     assert_eq!(
         chord("dbeaver", Platform::MacOs, KeymapAction::FormatQuery).as_deref(),
```

**File**: `linux/changelog.d/5019.added.md` (added, +1/-0)
```diff
@@ -0,0 +1 @@
+Terminal tabs open links with Ctrl+click, and a connection's sidebar menu opens its command-line client.
```

#### Recent Merged Pull Requests:
- **PR #5023** (2026-12-14): docs(core): ADR 0126's sealed-password note names 0.90, since the presets shipped in 0.91.0 (@datlechin)
- **PR #5022** (2026-12-14): chore(release): v0.91.0 (@datlechin)
- **PR #5021** (2026-12-14): chore(release): v0.91.0 (@datlechin)
- **PR #5020** (2026-12-14): fix(linux): close the terminal follow-ups' review findings (@datlechin)
- **PR #5019** (2026-12-14): feat(linux): open terminal links, draw right-to-left rows and box glyphs, and open a row's client from the tree (@datlechin)
- **PR #5017** (2026-12-14): chore(release): v0.91.0 (@datlechin)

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

## X. test(linux): fix the terminal's two app tests that failed in CI

**RULE**:
When implementing operations in `linux/crates/app/src/services/terminal/launch.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in TableProApp/TablePro. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `45878cbe`: test(linux): fix the terminal's two app tests that failed in CI. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `linux/crates/app/src/services/terminal/launch.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
        // A folder the root makes itself, as the app's is, since a temporary folder's mode follows the umask.
        let parent = tempfile::tempdir().expect("a folder");
        let root = parent.path().join("terminal");
        let roots = trusted_roots(&target(TlsMode::VerifyFull), &tls, &root).expect("the roots");
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
        let root = tempfile::tempdir().expect("a folder");
        let roots = trusted_roots(&target(TlsMode::VerifyFull), &tls, root.path()).expect("the roots");
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `45878cbe` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
