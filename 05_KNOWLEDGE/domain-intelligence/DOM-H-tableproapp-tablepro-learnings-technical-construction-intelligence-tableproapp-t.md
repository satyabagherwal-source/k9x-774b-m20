# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: tableproapp-tablepro-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "tableproapp-tablepro-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-02T12:42:08.184Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-tableproapp-tablepro-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [tableproapp-tablepro-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-02T12:42:08.184Z`  
> **Learning ID**: `LEARN-EVO-tableproapp-tablepro-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), B (Product Intelligence), I (Content & Information Intelligence), F (Design Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 52%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from tableproapp-tablepro-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/tableproapp-tablepro-learnings.md`  
> **Source**: github ([https://github.com/TableProApp/TablePro](https://github.com/TableProApp/TablePro))  
> **Source Version**: `962bbbca`  
> **License**: AGPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-02T12:41:50.949Z  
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
> **Harvest Timestamp**: 2026-12-02T12:41:50.941Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `TableProApp/TablePro`
- **Description**: Free, open-source native database client for macOS, Linux, iPhone and iPad.
- **Primary Language / Ecosystem**: Swift
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 6576 stars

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
            name: "TableProWeaviateCore",
            dependencies: [],
            path: "Sources/TableProWeaviateCore"
        ),
        // Only the plugin links this; the app tiers statements with TableProWeaviateCore alone.
        .targ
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
- **Issue #4712** (2026-11-29): **fix(cassandra): Amazon Keyspaces IAM sign-in signs with the ISO 8601 timestamp Keyspaces reads**
  *Symptoms*: ## Summary  - The Amazon Keyspaces SigV4 login sends `amzdate`, `X-Amz-Date` and the string-to-sign time as `yyyy-MM-ddTHH:mm:ss.SSSZ`, the form AWS's Java, Python, Go and Node.js Keyspaces plugins send. The compact SigV4 form we sent made Keyspaces answer "Internal Server Error". - Milliseconds are truncated, never rounded into the next second, and the scope date comes from the same instant. - `KeyspacesSigV4Tests/authResponseShape` pinned the old compact `amzdate` and is updated with it. - Body-only change in PluginKit, no ABI change. The host's PluginKit carries it, so installed Cassandra plugins get it with the app.  ## Test plan  - `KeyspacesSigV4Tests/awsReferenceVector` and `awsReferenceVectorWithSessionToken` check the full response against the test vector AWS's plugins share (signature `7f3691c1…`). Both fail on `main` and pass here. - `KeyspacesSigV4Tests/amzDateMilliseconds` covers truncation at a second and a year boundary. - Not run against a live Keyspaces endpoint.  Fixes #4705 

- **Issue #4705** (2026-11-29): **Amazon Keyspaces IAM (SigV4) login fails with "Internal Server Error (0x02000000)"**
  *Symptoms*: ### What happened?  **Environment:** TablePro 0.88.0 on macOS 27.2.1  **Setup:**  - Host `cassandra.<region>.amazonaws.com`, port 9142, SSL on - Auth: AWS IAM with an IAM Identity Center (SSO) profile (`aws sso login` done beforehand) - Region set to `<region>`, matching the host  **Result:** Connecting fails with `Internal Server Error' (0x02000000)`. That's the driver's server-error code, so Keyspaces itself rejected the request.  **Expected:** Connection succeeds.  **Same credentials work elsewhere:** `cqlsh-expansion` with the AWS SigV4 auth plugin connects using the same profile and region:  ```sh AWS_PROFILE=<profile> AWS_DEFAULT_REGION=<region> cqlsh-expansion cassandra.<region>.amazonaws.com 9142 --ssl ```  **Possibly related:** The review on #1572 flagged that the Keyspaces login sends its timestamp (`amzdate`) in the compact SigV4 format. AWS's plugins send `YYYY-MM-DDTHH:mm:ss.SSSZ`. That thread was never resolved.  ### Steps to reproduce  _No response_  ### Expected behavior  _No response_  ### Database type  Cassandra  ### Database server version  _No response_  ### TablePro version  0.88.0  ### Platform  macOS  ### OS version & hardware  macOS 27.2.1 / Apple Silicon  ### Installed from (Linux)  None  ### Debugging information (Linux)  ```text  ```  ### Screenshots / Logs  _No response_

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

### Incident Patch 1: `2a51d3bc` (2026-12-02)
**Commit Message**: fix(core-sync): a locked device that asks to be approved again reads its session's steps (#4823)

**File**: `apple/changelog.d/4823.fixed.md` (added, +1/-0)
```diff
@@ -0,0 +1 @@
+Ask Another Device… no longer waits until the request expires on a Mac a key change left out.
```

**File**: `core/crates/sync/src/api/key_flows.rs` (modified, +6/-0)
```diff
@@ -274,6 +274,12 @@ pub trait ApprovalFlows: Send + Sync {
         let _ = request;
         unimplemented("keys.resume_approval")
     }
+
+    // N's own session runs, from its request until its approval merges or the session ends. Its steps and the approval
+    // arrive only in the personal scope, which a locked device reads for nothing else.
+    async fn asks_for_approval(&self) -> Result<bool, SyncError> {
+        Ok(false)
+    }
 }
 
 // K7-2: Rotation, Removing a device, Recovery.
```

**File**: `core/crates/sync/src/keys/approval/mod.rs` (modified, +6/-0)
```diff
@@ -213,6 +213,12 @@ impl ApprovalFlows for KeyService {
         }
         self.drive(&mut record).await
     }
+
+    async fn asks_for_approval(&self) -> Result<bool, SyncError> {
+        let _serial = self.serialized().await;
+        let mut txn = self.begin().await?;
+        self.own_session_runs(txn.as_mut()).await
+    }
 }
 
 // A key change set whose push failed this way may have applied, or goes through once tried again, so it is queued for
```

**File**: `core/crates/sync/src/keys/approval/steps.rs` (modified, +10/-0)
```diff
@@ -160,6 +160,16 @@ impl KeyService {
         }))
     }
 
+    // A confirmed N waits for the approval past `expires_at`, since the server may have taken it before then.
+    pub(super) async fn own_session_runs(&self, txn: &mut dyn StateTxn) -> Result<bool, SyncError> {
+        let now = self.now_us();
+        Ok(self.session_records(txn).await?.iter().any(|record| {
+            record.role == Role::NewDevice
+                && record.live()
+                && (record.state == tablepro_keys::sas::SessionState::Confirmed || now < record.expires_at_us)
+        }))
+    }
+
     pub(super) async fn revoke_owed(&self, txn: &mut dyn StateTxn) -> Result<bool, SyncError> {
         Ok(self
             .session_records(txn)
```

**File**: `core/crates/sync/src/service/mod.rs` (modified, +16/-3)
```diff
@@ -184,6 +184,8 @@ struct PassCtx {
     adopt: Vec<(ScopeName, EpochId, Vec<LineageEpoch>)>,
     // Nothing personal syncs while the device is locked, and no secret goes up under a stopped or ended key.
     locked: bool,
+    // A locked device that asks to be approved again pulls the personal scope for its session's steps.
+    asking: bool,
     approved: bool,
     // This device's own key state says it holds its keys, whatever the server says: only then is an envelope checked
     // or sealed.
@@ -976,6 +978,7 @@ impl ServiceSync {
             pushed_back: None,
             adopt: Vec::new(),
             locked: false,
+            asking: false,
             approved,
             keys_ready: false,
             named,
@@ -1093,6 +1096,14 @@ impl ServiceSync {
         self.hooks.refresh(lock, stopped, ended);
         ctx.locked = self.hooks.locked().is_some();
         ctx.keys_ready = !ctx.locked && matches!(state, Ok(KeyState::Approved { .. }));
+        ctx.asking = ctx.locked
+            && match self.keys.asks_for_approval().await {
+                Ok(asking) => asking,
+                Err(error) => {
+                    tracing::debug!(code = error.code(), "a locked device's session could not be read");
+                    false
+                }
+            };
         Ok(())
     }
 
@@ -1147,16 +1158,18 @@ impl ServiceSync {
         Ok(())
     }
 
-    // Personal and history calls need this device's key, and nothing personal syncs on a locked device. The history
-    // scope takes no call before approval (0051, Whole-request refusals).
+    // Personal and history calls need this device's key, and nothing personal syncs on a locked device. One that asks to
+    // be approved again still pulls the personal scope, since its session's steps and the approval arrive there and
+    // nowhere else (0056, Rotation, A device left out). It opens no record there: each waits, or is read again once it
+    // can. The history scope takes no call before approval (0051, Whole-request refusals).
     fn reachable(&self, ctx: &PassCtx) -> Vec<ScopeInfo> {
         let locked = ctx.locked;
         ctx.body
             .scopes
             .iter()
             .filter(|info| match info.scope {
                 ScopeName::Team(_) => !self.team_library_off(),
-                ScopeName::Personal => ctx.keyed && !locked,
+                ScopeName::Personal => ctx.keyed && (!locked || ctx.asking),
                 ScopeName::History => {
                     ctx.mode == ServiceMode::Personal && ctx.keyed && !locked && info.approved == Some(true)
                 }
```

**File**: `core/crates/sync/src/service/pull/mod.rs` (modified, +13/-3)
```diff
@@ -53,6 +53,10 @@ struct Pull {
     seen: HashSet<(String, String)>,
     // A locked or unapproved device holds no key to check an envelope with: it keeps each one until it can.
     can_open: bool,
+    // Such a device reads only the personal scope's key objects, whatever the server serves it: it takes no record, no
+    // refill and no held record again, counts no kind as read and settles no base, store or epoch, so the first pull
+    // once it can open reads the records again (0056, A locked device; 0051, Before approval).
+    keys_only: bool,
     // The bytes of key objects and envelopes a snapshot keeps until it is caught up.
     buffered: usize,
     // The kinds this build reads in the scope, which the row keeps once a snapshot read them all.
@@ -394,10 +398,11 @@ impl ServiceSync {
             && waited.get(&scope) != Some(&key_mark(&self.state, scope, can_open, rebuilding).await?);
         // A build that reads a kind the last pull did not fetches again what it held for it (0054, Rules).
         // A kind this device turned off is not read, so turning it on reads it again the same way.
+        let keys_only = scope == ScopeName::Personal && !can_open;
         let mut reading: Vec<KindName> = adapters
             .iter()
             .map(|adapter| adapter.kind())
-            .filter(|kind| categories.syncs(*kind))
+            .filter(|kind| categories.syncs(*kind) && !keys_only)
             .map(KindName::of)
             .collect();
         reading.sort();
@@ -416,6 +421,7 @@ impl ServiceSync {
             held_envelopes: Vec::new(),
             seen: HashSet::new(),
             can_open,
+            keys_only,
             buffered: 0,
             reading,
             new_waits: false,
@@ -445,7 +451,7 @@ impl ServiceSync {
         if stored.as_ref() != Some(&row) {
             self.commit_page(PageWrites::default(), Some(&row)).await?;
         }
-        if !pull.snapshot {
+        if !pull.snapshot && !pull.keys_only {
             self.retry_held(ctx, &mut pull, &adapters).await?;
         }
         let caught_up = self.pull_pages(ctx, &mut pull, &adapters, &mut row).await?;
@@ -712,6 +718,9 @@ impl ServiceSync {
         // Sealed personal records in order since the last run of key objects, each judged at its place.
         let mut sealed: Vec<(PulledRecord, Place)> = Vec::new();
         for mut record in records {
+            if pull.keys_only && family(pull.scope, &record.kind).is_none() {
+                continue;
+            }
             pull.seen
                 .insert((record.kind.as_str().to_owned(), record.record_id.clone()));
             // A personal record is read only sealed, and only by a pull that can open it (0114). A kind turned off is read
@@ -1494,7 +1503,7 @@ impl ServiceSync {
         self.take_sealed(pull, adapters, sealed, &mut writes, &mut opened)
             .await?;
         // Before approval a personal pull serves key objects only: it settles no base, store or epoch.
-        let whole = pull.scope != ScopeName::Personal || info.approved == Some(true);
+        let whole = (pull.scope != ScopeName::Personal || info.approved == Some(true)) && !pull.keys_only;
         if whole {
             self.refill_from_floors(pull, adapters, &mut writes).await?;
         }
@@ -1600,6 +1609,7 @@ impl ServiceSync {
             held_envelopes: Vec::new(),
             seen: HashSet::new(),
             can_open: self.history_opens_now().await,
+            keys_only: false,
             buffered: 0,
             reading: Vec::new(),
             new_waits: false,
```

**File**: `core/crates/sync/tests/core_engine/approval.rs` (modified, +57/-1)
```diff
@@ -3,7 +3,7 @@
 // device).
 
 use tablepro_keys::encoding::TeamId;
-use tablepro_sync::api::key_flows::{ApprovalFlows, KeyState, SessionPhase, TeamFlows};
+use tablepro_sync::api::key_flows::{ApprovalFlows, KeyState, LockCause, SessionPhase, TeamFlows};
 use tablepro_sync::api::scopes::Role;
 use tablepro_sync_testing::FakeServer;
 
@@ -80,3 +80,59 @@ async fn an_approval_confirmed_before_it_arrived_is_taken_by_the_pass_after_a_re
         n.key_state().await
     );
 }
+
+// Replace Recovery Key leaves N out, so N locks and asks again from A. The server no longer approves the key device N
+// holds, so its passes read the personal scope's key objects only: A's `nonce` step, then its approval (0056, Rotation,
+// A device left out; 0051, Before approval).
+#[tokio::test]
+async fn a_device_a_rotation_left_out_asks_again_and_is_approved() {
+    let server = FakeServer::new();
+    let account = new_account();
+    let a = Device::new(&server, account, "dev_a").await;
+    let recovery = a.genesis().await;
+    let n = Device::new(&server, account, "dev_n").await;
+    n.pass().await;
+    let first = n.keys.request_approval().await.unwrap();
+    a.pass().await;
+    a.keys.choose_request(first).await.unwrap();
+    n.pass().await;
+    n.keys.approval_session(first).await.unwrap();
+    a.pass().await;
+    a.keys.approval_session(first).await.unwrap();
+    a.keys.confirm_session(first).await.unwrap();
+    n.pass().await;
+    n.keys.confirm_session(first).await.unwrap();
+    n.approve().await;
+    n.pass().await;
+    a.replace(recovery).await;
+    a.pass().await;
+    server.unapprove(&n.row);
+    n.pass().await;
+    let locked = n.key_state().await;
+
+    let request = n.keys.request_approval().await.unwrap();
+    a.pass().await;
+    a.keys.choose_request(request).await.unwrap();
+    n.pass().await;
+    let n_words = n.keys.approval_session(request).await.unwrap().phase;
+    a.pass().await;
+    let a_words = a.keys.approval_session(request).await.unwrap().phase;
+    a.keys.confirm_session(request).await.unwrap();
+    n.pass().await;
+    let approved = n.keys.confirm_session(request).await.unwrap().phase;
+
+    assert_eq!(
+        locked,
+        KeyState::Locked {
+            cause: LockCause::LeftOutOfRotation
+        }
+    );
+    assert!(matches!(n_words, SessionPhase::Compare { .. }), "{n_words:?}");
+    assert_eq!(n_words, a_words);
+    assert_eq!(approved, SessionPhase::Approved);
+    assert!(
+        matches!(n.key_state().await, KeyState::Approved { av, .. } if av.get() == 2),
+        "{:?}",
+        n.key_state().await
+    );
+}
```

**File**: `core/crates/sync/tests/engine/harness.rs` (modified, +21/-2)
```diff
@@ -18,8 +18,8 @@ use tablepro_sync::api::error::{AdapterError, StateError, SyncError};
 use tablepro_sync::api::ids::{ChangeTag, DeviceRowId, IdempotencyKey, KindName, RecordKey, ScopeName};
 use tablepro_sync::api::key_flows::{
     AccountDevice, AccountFlows, ApprovalFlows, ApprovalRequest, ArrivalOrder, DeviceFlows, KeyApplied, KeyArrival,
-    KeyChangeSet, KeyState, OpenedEnvelope, OpenedRecords, PushBackVerdict, RecordBody, RecordIds, RecordToOpen,
-    RecordToSeal, ResetFlows, RestoreFlows, Roster, SealedOut, StopAction, StopFlows, TeamFlows,
+    KeyChangeSet, KeyState, LockCause, OpenedEnvelope, OpenedRecords, PushBackVerdict, RecordBody, RecordIds,
+    RecordToOpen, RecordToSeal, ResetFlows, RestoreFlows, Roster, SealedOut, StopAction, StopFlows, TeamFlows,
 };
 use tablepro_sync::api::scopes::ScopesAnswer;
 use tablepro_sync::api::state::{
@@ -568,6 +568,9 @@ pub struct KeyLog {
     newest: Mutex<BTreeMap<String, u32>>,
     waiting_for_approval: AtomicBool,
     rebuilding: AtomicBool,
+    // A lock the flows report, and whether this device's own approval session runs meanwhile.
+    locked: Mutex<Option<LockCause>>,
+    asking: AtomicBool,
     // The device's key, which the builder sets.
     proof: Mutex<Option<DpopKey>>,
     // The key devices the account certifies, as another device's approval or removal leaves them.
@@ -607,6 +610,12 @@ impl KeyLog {
         self.waiting_for_approval.store(false, Ordering::SeqCst);
     }
 
+    // Locked for `cause`, asking to be approved again when `asking`; `None` clears the lock as an approval does.
+    pub fn lock_for(&self, cause: Option<LockCause>, asking: bool) {
+        *lock(&self.locked) = cause;
+        self.asking.store(asking, Ordering::SeqCst);
+    }
+
     // The personal keys this device holds: PK at each version up to the newest, a rotation's version record included.
     pub fn personal(&self) -> TestPersonalKeys {
         let applied = lock(&self.newest)
@@ -634,6 +643,9 @@ impl KeyLog {
     }
 
     fn can_open_records(&self) -> Result<(), SyncError> {
+        if let Some(cause) = *lock(&self.locked) {
+            return Err(SyncError::Locked { cause });
+        }
         if self.waiting_for_approval.load(Ordering::SeqCst) || self.rebuilding.load(Ordering::SeqCst) {
             return Err(SyncError::NotAllowed {
                 what: "open a personal record before holding the personal key",
@@ -752,6 +764,9 @@ impl KeyLog {
 #[async_trait]
 impl AccountFlows for KeyLog {
     async fn key_state(&self) -> Result<KeyState, SyncError> {
+        if let Some(cause) = *lock(&self.locked) {
+            return Ok(KeyState::Locked { cause });
+        }
         Ok(if self.waiting_for_approval.load(Ordering::SeqCst) {
             KeyState::NeedsApproval { request: None }
         } else {
@@ -849,6 +864,10 @@ impl ApprovalFlows for KeyLog {
     async fn approval_requests(&self) -> Result<Vec<ApprovalRequest>, SyncError> {
         Ok(lock(&self.requests).clone())
     }
+
+    async fn asks_for_approval(&self) -> Result<bool, SyncError> {
+        Ok(self.asking.load(Ordering::SeqCst))
+    }
 }
 
 #[async_trait]
```

---

### Incident Patch 2: `5a0691f3` (2026-12-01)
**Commit Message**: feat(core-sync): only a team's changes wait for approval, and rows older builds left settle (#4812)

**File**: `apple/changelog.d/4812.changed.md` (added, +1/-0)
```diff
@@ -0,0 +1 @@
+Changes from your other devices on iCloud and TablePro Sync apply without asking; Team Library changes still ask.
```

**File**: `core/crates/ffi/src/sync/secrets_tests.rs` (modified, +9/-24)
```diff
@@ -370,17 +370,6 @@ impl Mac {
         self.pass().await;
     }
 
-    // What waits for the person on this Mac, each record approved whole.
-    async fn approve_all(&self) {
-        for approval in self.service.approvals().await.unwrap() {
-            self.service
-                .decide_record_approval(approval.record, approval.digest, true)
-                .await
-                .unwrap();
-        }
-        self.pass().await;
-    }
-
     // As a connect that kept the password it logged in with, which writes no record.
     async fn save_password(&self, connection: &str, password: &str) {
         let id = Uuid::parse_str(connection).unwrap();
@@ -465,25 +454,21 @@ async fn a_password_saved_on_one_mac_opens_on_the_next_one_and_never_reaches_the
     let sealed = stored_envelope(&server, account, &connection).expect("the envelope went up");
     let second = Mac::open(&tasks, &server, account, "dev_01k8d6wpggfd68tbhz818p4ww5").await;
     second.approved_by(&first, &server).await;
-    let before_approval = second.vault_password(&connection).await;
+    let opened = second.vault_password(&connection).await;
     let held = second.service.held_records().await.unwrap();
-    second.approve_all().await;
-    let after_approval = second.vault_password(&connection).await;
     second.pass().await;
     let unchanged = stored_envelope(&server, account, &connection);
 
     assert!(!sealed.to_string().contains("hunter2"), "{sealed}");
     for member in ["suite", "kv", "nonce", "ct"] {
         assert!(sealed.get(member).is_some(), "{member}: {sealed}");
     }
-    // A new connection waits for the person, and its password with it.
-    assert_eq!(before_approval, None);
+    // A new connection lands with its password, with nothing for the person to approve (0114, Approvals).
+    assert_eq!(opened.as_deref(), Some("hunter2"));
     assert!(
-        held.iter()
-            .any(|held| held.record.kind == "secret_envelope" && held.reason == HeldReasonTag::AwaitingApproval),
+        held.iter().all(|held| held.reason != HeldReasonTag::AwaitingApproval),
         "{held:?}"
     );
-    assert_eq!(after_approval.as_deref(), Some("hunter2"));
     assert_eq!(
         second.keychain.password(&connection.to_lowercase()).as_deref(),
         Some("hunter2")
@@ -505,7 +490,7 @@ async fn a_password_changed_on_either_mac_reaches_the_other_and_a_removed_one_is
     first.first_upload(&server).await;
     let second = Mac::open(&tasks, &server, account, "dev_01k8d6wpggfd68tbhz818p4ww5").await;
     second.approved_by(&first, &server).await;
-    second.approve_all().await;
+    second.pass().await;
 
     second.save_password(&connection, "correct horse").await;
     second.pass().await;
@@ -531,7 +516,7 @@ async fn a_new_recovery_key_seals_every_password_again_under_the_new_key_and_bot
     let recovery = first.first_upload(&server).await;
     let second = Mac::open(&tasks, &server, account, "dev_01k8d6wpggfd68tbhz818p4ww5").await;
     second.approved_by(&first, &server).await;
-    second.approve_all().await;
+    second.pass().await;
     let before = stored_envelope(&server, account, &connection).unwrap();
 
     let draft = first.service.begin_replace_recovery_key(recovery).await.unwrap();
@@ -900,7 +885,7 @@ async fn a_pulled_profile_deletion_leaves_its_password_for_the_app_to_hand_over(
     first.first_upload(&server).await;
     let second = Mac::open(&tasks, &server, account, "dev_01k8d6wpggfd68tbhz818p4ww5").await;
     second.approved_by(&first, &server).await;
-    second.approve_all().await;
+    second.pass().await;
     let landed = (second.profile_password(kept), second.profile_password(deleted));
 
     first.set_profile_password(kept, None);
@@ -1097,7 +1082,7 @@ async fn a_pulled_ssh_profile_deletion_hands_its_tunnel_and_secrets_to_a_linked_
     mac.first_upload(&server).await;
     let pc = Mac::open_as(&tasks, &server, account, "dev_01k8d6wpggfd68tbhz818p4ww5", Keeper::Core).await;
     pc.approved_by(&mac, &server).await;
-    pc.approve_all().await;
+    pc.pass().await;
     let landed = (
         pc.profile_secret(profile, "ssh_password"),
         pc.connection(&connection).await.details.ssh_profile_id,
@@ -1157,7 +1142,7 @@ async fn a_pulled_credential_profile_deletion_hands_its_user_and_password_to_a_l
     mac.first_upload(&server).await;
     let pc = Mac::open_as(&tasks, &server, account, "dev_01k8d6wpggfd68tbhz818p4ww5", Keeper::Core).await;
     pc.approved_by(&mac, &server).await;
-    pc.approve_all().await;
+    pc.pass().await;
     let landed = (
         pc.profile_secret(deleted, "password"),
         pc.vault_password(&prompted).await,
```

**File**: `core/crates/sync-host/src/engines_tests.rs` (modified, +4/-1)
```diff
@@ -250,5 +250,8 @@ async fn a_start_that_failed_for_a_reason_that_stays_is_not_tried_again() {
 
     assert_eq!(first, Some("sync.signed_out"));
     assert_eq!(again, Some("sync.signed_out"));
-    assert!(!slot.waits_for_a_call(), "a wake starts nothing for a failure that stays");
+    assert!(
+        !slot.waits_for_a_call(),
+        "a wake starts nothing for a failure that stays"
+    );
 }
```

**File**: `core/crates/sync-host/src/service.rs` (modified, +2/-2)
```diff
@@ -132,8 +132,8 @@ impl From<SyncStatus> for HostStatus {
     }
 }
 
-// What the team scopes hold is the person's to see too, and a value waiting there asks for them as a personal one
-// does, whatever the personal provider is.
+// What the team scopes hold is the person's to see too, and a value waiting there asks for them, whatever the personal
+// provider is.
 pub(crate) fn with_teams(mut status: HostStatus, teams: Option<&SyncStatus>) -> HostStatus {
     if let Some(teams) = teams {
         status.waiting_approvals = status.waiting_approvals.saturating_add(teams.waiting_approvals);
```

**File**: `core/crates/sync-host/src/service_tests.rs` (modified, +5/-5)
```diff
@@ -26,20 +26,20 @@ fn teams(waiting: u32, conflicts: u32, held: u32) -> SyncStatus {
     }
 }
 
-// E2E F14: the status said Up to Date while values waited. What waits in a team counts on a device whose personal data
-// is on iCloud or nowhere, and any value waiting shows in place of a resting phase.
+// E2E F14: the status said Up to Date while values waited. Only a team's values wait (0114, Approvals): they count on a
+// device whose personal data is on iCloud or nowhere, and show in place of a resting phase.
 #[test]
-fn values_waiting_anywhere_show_as_needing_approval_in_place_of_a_resting_phase() {
+fn values_waiting_in_a_team_show_as_needing_approval_in_place_of_a_resting_phase() {
     let off = with_teams(status(SyncProvider::Off, SyncPhase::Off, 0), Some(&teams(1, 2, 3)));
-    let icloud = with_teams(status(SyncProvider::ICloud, SyncPhase::Idle, 1), Some(&teams(2, 0, 0)));
+    let icloud = with_teams(status(SyncProvider::ICloud, SyncPhase::Idle, 0), Some(&teams(2, 0, 0)));
     let nothing = with_teams(status(SyncProvider::Off, SyncPhase::Off, 0), Some(&teams(0, 0, 0)));
     let syncing = with_teams(status(SyncProvider::TableProSync, SyncPhase::Syncing, 4), None);
 
     assert_eq!(
         (off.phase, off.waiting_approvals, off.conflicts, off.held),
         (SyncPhase::NeedsApproval, 1, 2, 3)
     );
-    assert_eq!((icloud.phase, icloud.waiting_approvals), (SyncPhase::NeedsApproval, 3));
+    assert_eq!((icloud.phase, icloud.waiting_approvals), (SyncPhase::NeedsApproval, 2));
     assert_eq!(nothing.phase, SyncPhase::Off);
     assert_eq!(syncing.phase, SyncPhase::Syncing);
 }
```

**File**: `core/crates/sync/src/adapters/approval.rs` (modified, +230/-68)
```diff
@@ -1,12 +1,12 @@
-// The approval queue (0044, Fields a pull applies only with approval; 0054, Rules for both providers; 0061, 2). A pulled
-// change to an approval-required member never lands in the store: the store keeps the device's value and the pulled one
-// waits for the person on this device. A rejection keeps the device's value as a local override, which never goes up.
-// The diff leaves both out, so the device never pushes its old value back over the pulled one. A row holds its member
-// back only while the store keeps the value the row held back: the person's own later edit goes up as any edit does,
-// and the write the server takes ends the row (0085). A record new to the device that has a member waiting is held
-// whole until each one is decided, since a connection with no host is no connection. The check is against what the
-// store holds, so a value the device applied before it ran the engine counts as approved and the upgrade asks nothing
-// new.
+// The approval queue (0044, Fields a pull applies only with approval; 0054, Rules for both providers; 0061, 2), in team
+// scopes only (0114, Approvals). A pulled change to an approval-required member never lands in the store: the store
+// keeps the device's value and the pulled one waits for the person on this device. A rejection keeps the device's value
+// as a local override, which never goes up. The diff leaves both out, so the device never pushes its old value back
+// over the pulled one. A row holds its member back only while the store keeps the value the row held back: the person's
+// own later edit goes up as any edit does, and the write the server takes ends the row (0085). A record new to the
+// device that has a member waiting is held whole until each one is decided, since a connection with no host is no
+// connection. The check is against what the store holds, so a value the device applied before it ran the engine counts
+// as approved and the upgrade asks nothing new.
 
 use std::collections::{BTreeMap, BTreeSet};
 use std::sync::Arc;
@@ -493,13 +493,34 @@ impl StoreCopy {
     }
 }
 
-// The `legacy_mirror` item that holds an iCloud record's copy from before the pull that started its wait, which the
-// downgrade mirror hands the previous stable while the wait lasts.
-pub(crate) fn prior_item(key: &RecordKey) -> String {
-    format!("{PRIOR}{}/{}", key.kind.as_str(), key.record_id)
+// The `legacy_mirror` items a build before 0114 kept of an iCloud record's copy from before the pull that started its
+// wait, which no mirror reads now.
+const PRIOR: &str = "prior/";
+
+// Where the personal rows a build before 0114 left are settled (0114, Approvals).
+#[derive(Debug, Clone, Copy, PartialEq, Eq)]
+pub enum Earlier {
+    // iCloud: what waited and each record held whole land, as Approve does, and a refusal goes, so the value it kept
+    // goes up as the person's edit.
+    Land,
+    // TablePro Sync: a server that could write those values wrote them, so nothing lands. The start-over sends the
+    // device's own.
+    Drop,
+}
+
+// The personal rows a build before 0114 left.
+#[derive(Default)]
+struct Left {
+    rows: BTreeMap<RecordKey, Vec<ApprovalRow>>,
+    held: BTreeMap<RecordKey, HeldRow>,
+    prior: Vec<String>,
 }
 
-pub(crate) const PRIOR: &str = "prior/";
+impl Left {
+    fn is_empty(&self) -> bool {
+        self.rows.is_empty() && self.held.is_empty() && self.prior.is_empty()
+    }
+}
 
 // The person's side of the queue, over one state file and its stores.
 pub struct Queue<'a> {
@@ -749,15 +770,6 @@ impl Queue<'_> {
                 }
             }
         }
-        // The wait ends with its last approved member, and the copy from before it with it, so a later wait keeps its
-        // own.
-        if rows_of(txn.as_mut(), key)
-            .await?
-            .iter()
-            .all(|row| row.decision == ApprovalDecision::Approved)
-        {
-            txn.delete(&RowKey::LegacyMirror(prior_item(key))).await?;
-        }
         self.fence.check()?;
         txn.commit().await?;
         Ok(())
@@ -800,20 +812,15 @@ impl Queue<'_> {
                 .await?;
         }
         let mut txn = self.state.begin().await?;
-        let mut asked = false;
         for row in rows {
             let held = pulled_value(get(Some(&fields), &row.field));
             if row.decision == ApprovalDecision::Approved || held == row.pulled {
                 txn.delete(&RowKey::Approval(row.key, row.field)).await?;
             } else {
-                asked = true;
                 txn.put(Row::Approval(holding(&row, held))).await?;
             }
         }
         txn.delete(&RowKey::Held(key.clone())).await?;
-        if !asked {
-            txn.delete(&RowKey::LegacyMirror(prior_item(key))).await?;
-        }
         self.fence.check()?;
         txn.commit().await?;
         Ok(())
@@ -830,7 +837,6 @@ impl Queue<'_> {
         if awaits(txn.as_mut(), key).await? {
             txn.delet
```

**File**: `core/crates/sync/src/adapters/fields.rs` (modified, +87/-77)
```diff
@@ -1,7 +1,8 @@
 // Each member of a record by the class that rules it (0044, Fields a pull applies only with approval; 0061): a walk
 // over a record's wire schema to the members a class decides, named by a JSON Pointer (RFC 6901). An object the schema
 // describes is walked into, so its own members decide; an entries list is judged by entry, a settings record by
-// option, and anything else as one value. A member the schema does not name waits for approval.
+// option, and anything else as one value. Only a team's changes wait (0114, Approvals): the personal scope, on TablePro
+// Sync and on iCloud, takes a pulled change on pull. In a team a member the schema does not name waits.
 
 use std::collections::BTreeSet;
 
@@ -26,12 +27,24 @@ impl Rule {
     fn of(class: Class, scope: ScopeName) -> Self {
         match class {
             Class::Inert => Self::Applies,
-            Class::Approval(approval) => Self::Waits(approval),
+            Class::Approval(approval) => Self::waits(approval, scope),
             Class::DeviceOnly | Class::Dropped => Self::Stays,
             // Which entry a driver keeps on the device is the adapter's to leave out; on the wire each one waits.
             Class::ByEntry => Rule::of(entry_class(scope.records_scope(), None), scope),
         }
     }
+
+    fn waits(approval: Approval, scope: ScopeName) -> Self {
+        match scope {
+            ScopeName::Team(_) => Self::Waits(approval),
+            ScopeName::Personal | ScopeName::History => Self::Applies,
+        }
+    }
+
+    // A member no schema or registry names.
+    fn unnamed(scope: ScopeName) -> Self {
+        Self::waits(Approval::Always, scope)
+    }
 }
 
 #[derive(Debug, Clone, PartialEq, Eq)]
@@ -40,8 +53,6 @@ pub struct Member {
     pub rule: Rule,
 }
 
-const ALWAYS: Rule = Rule::Waits(Approval::Always);
-
 // The members of `kind` either copy holds, each once, in a stable order.
 pub fn members(kind: Kind, scope: ScopeName, a: Option<&Value>, b: Option<&Value>) -> Vec<Member> {
     let mut out = Vec::new();
@@ -67,7 +78,10 @@ fn walk_object(
         let pointer = format!("{prefix}/{}", escape(&name));
         let (left, right) = (a.and_then(|a| a.get(&name)), b.and_then(|b| b.get(&name)));
         let Some(field) = fields.iter().find(|field| field.key == name) else {
-            out.push(Member { pointer, rule: ALWAYS });
+            out.push(Member {
+                pointer,
+                rule: Rule::unnamed(scope),
+            });
             continue;
         };
         let rule = Rule::of(field.class, scope);
@@ -121,7 +135,7 @@ fn walk_entries(scope: ScopeName, a: Option<&Value>, b: Option<&Value>, prefix:
 
 // A driver's field by the trust the core gives its id (`field_trust`, the Mac's `ConnectionFieldTrust`): a secret or
 // a value the host sets never comes from a pull, a field for the person's own devices is dropped in a team, and any
-// other field waits.
+// other field waits in a team.
 fn entry_rule(scope: ScopeName, id: &str) -> Rule {
     let trust = field_trust(id).map(|trust| match trust {
         FieldTrust::Secret => "secret",
@@ -150,7 +164,7 @@ fn keyed(value: Option<&Value>) -> bool {
 }
 
 // A settings record's options by the class its platform's registry gives each one in the record's category; an
-// option or a category nobody has classed waits (0061, 6).
+// option or a category nobody has classed is judged as a member no schema names (0061, 6).
 #[expect(
     clippy::too_many_arguments,
     reason = "both copies of the record and of its options, with where they sit"
@@ -177,7 +191,7 @@ fn walk_options(
         Some(Document::List(fields)) if keyed(a) && keyed(b) => walk_list(kind, scope, fields, a, b, prefix, out),
         _ => out.push(Member {
             pointer: prefix.to_owned(),
-            rule: ALWAYS,
+            rule: Rule::unnamed(scope),
         }),
     }
 }
@@ -378,84 +392,90 @@ mod tests {
             .map(|member| member.rule)
     }
 
+    const ALWAYS: Rule = Rule::Waits(Approval::Always);
+
     #[test]
-    fn nested_members_take_their_own_class() {
+    fn nested_members_take_their_own_class_in_a_team() {
         let record = json!({
             "name": "Prod",
             "host": "db",
-            "ssh_config": {"host": "bastion", "totp_digits": 6, "future": 1},
-            "local_only": true,
+            "sshConfig": {"host": "bastion", "totpDigits": 6, "future": 1},
+            "localOnly": true,
+            "future": 1,
         });
+        let rule = |pointer| rule_of(Kind::LibraryConnection, ScopeName::Team(team()), &record, pointer);
+
+        assert_eq!(rule("/name"), Some(Rule::Applies));
+        assert_eq!(rule("/host"), Some(ALWAYS));
+        assert_eq!(rule("/sshConfig/totpDigits"), Some(Rule::Applies));
+        assert_eq!(rule("/sshConfig/host"), Some(ALWAYS));
+        assert_eq!(rule("/sshConfig/future"), Some(ALWAYS));
+        assert_eq!(rule("/localOnly"), Some(Rule::Stays));
+       
```

**File**: `core/crates/sync/src/cloudkit/fetch/mod.rs` (modified, +0/-1)
```diff
@@ -33,7 +33,6 @@ mod stores;
 
 pub(crate) use copy::{key_of_name as listed_key, wire_fields};
 pub use rebase::{RebaseFailure, Rebased, ServerChanged};
-pub(in crate::cloudkit) use settle::{PRIOR, prior_of};
 pub(in crate::cloudkit) use stores::{carried, stored_id};
 
 use copy::Incoming;
```

---

### Incident Patch 3: `eb944691` (2026-12-01)
**Commit Message**: fix(sync): a reopen after a sign-in change gives way to a provider a caller asked for after it (#4799)

**File**: `apple/TablePro/Core/Sync/Coordinator/SyncEngineHost.swift` (modified, +45/-4)
```diff
@@ -51,11 +51,15 @@ final class SyncEngineHost {
     private let open: @MainActor (SyncProviderTag, any SyncListener) async throws -> any SyncEngine
     private let keepICloudAccount: @MainActor (String?) -> Void
     private let keepServiceAccount: @MainActor (String?) -> Void
-    private typealias Opening = (provider: SyncProviderTag, signIn: Int, task: Task<any SyncEngine, any Error>)
+    private typealias Opening = (
+        provider: SyncProviderTag, signIn: Int, index: Int, task: Task<any SyncEngine, any Error>
+    )
     private var opening: Opening?
     private var opened: (provider: SyncProviderTag, engine: any SyncEngine)?
     // Each sign-in, sign-out or switch, so an open that began under the one before is never kept.
     private var signIn = 0
+    // Each open started, so a reopen tells a caller's newer choice from an open that was out before it.
+    private var opens = 0
     private var signInObserver: AnyCancellable?
     // Each closed service's flush of the marks it still held and its close, which a quit waits for.
     private var retiring: [UUID: Task<Void, Never>] = [:]
@@ -95,12 +99,47 @@ final class SyncEngineHost {
             retire(old)
         }
         opened = nil
+        let asked = opens
         Task { [weak self] in
-            guard (try? await self?.engine(for: provider)) != nil else { return }
+            guard await self?.reopen(provider, after: asked) == true else { return }
             self?.reopened.send()
         }
     }
 
+    // The provider the closed service served opens again, unless a caller asked for iCloud's or TablePro Sync's after
+    // the change, which is the newer choice: a reopen that waited behind that open never replaces it. A read of the
+    // account's keys or teams asks for any service, and gives way to the reopen as before.
+    private func reopen(_ provider: SyncProviderTag, after asked: Int) async -> Bool {
+        var asked = asked
+        while true {
+            if let opened {
+                if Self.serves(opened.provider, provider) {
+                    return true
+                }
+                if opened.provider != .off {
+                    return false
+                }
+            }
+            let current: Opening
+            if let opening {
+                if opening.index > asked, opening.provider != .off, !Self.serves(opening.provider, provider) {
+                    return false
+                }
+                current = opening
+            } else {
+                current = startOpening(provider)
+                asked = current.index
+            }
+            let result = await current.task.result
+            if opening?.task == current.task {
+                opening = nil
+            }
+            if case .failure = result, current.signIn == signIn, Self.serves(current.provider, provider) {
+                return false
+            }
+        }
+    }
+
     // Once the quit is decided: a service opened now would hold writes no flush waits for.
     func stopReopening() {
         signInObserver = nil
@@ -212,6 +251,8 @@ final class SyncEngineHost {
             opened = nil
         }
         let started = signIn
+        opens += 1
+        let index = opens
         let task = Task { [weak self, open, listener = SyncEngineListener(host: self)] in
             let engine = try await open(provider, listener)
             if let self, signIn == started {
@@ -222,8 +263,8 @@ final class SyncEngineHost {
             }
             return engine
         }
-        opening = (provider, started, task)
-        return (provider, started, task)
+        opening = (provider, started, index, task)
+        return (provider, started, index, task)
     }
 
     private static func serves(_ opened: SyncProviderTag, _ wanted: SyncProviderTag) -> Bool {
```

**File**: `apple/TableProTests/Core/Sync/SyncProviderCoordinatorTests.swift` (modified, +35/-0)
```diff
@@ -981,6 +981,41 @@ struct SyncEngineHostTests {
         #expect(closes == [[1], [1], []])
     }
 
+    @Test("A reopen after a sign-in change gives way to another provider asked for before it ran")
+    func signInReopenKeepsANewerChoice() async throws {
+        let changes = PassthroughSubject<Void, Never>()
+        let opened = OSAllocatedUnfairLock<[(SyncProviderTag, FakeSyncEngine)]>(initialState: [])
+        let host = Self.reopeningHost(signInChanges: changes, opened: opened)
+        _ = try await host.engine(for: .icloud)
+
+        changes.send()
+        let chosen = try await host.engine(for: .tableproSync)
+        // The reopen waited on that open, and resumes on the main actor once it ended: one more turn runs it.
+        await Task {}.value
+        await host.flushRetired()
+
+        #expect(host.openedEngine(for: .tableproSync) === chosen)
+        #expect(opened.withLock { $0.map { $0.0 } } == [.icloud, .tableproSync])
+    }
+
+    @Test("A reopen after a sign-in change still opens iCloud's service past a read of the account's keys")
+    func signInReopenOutlastsAnAccountRead() async throws {
+        let changes = PassthroughSubject<Void, Never>()
+        let opened = OSAllocatedUnfairLock<[(SyncProviderTag, FakeSyncEngine)]>(initialState: [])
+        let reopenings = OSAllocatedUnfairLock(initialState: 0)
+        let host = Self.reopeningHost(signInChanges: changes, opened: opened)
+        let observer = host.reopened.sink { reopenings.withLock { $0 += 1 } }
+        _ = try await host.engine(for: .icloud)
+
+        changes.send()
+        _ = try await host.accountScopesEngine()
+
+        try await waitUntil { reopenings.withLock { $0 } == 1 }
+        #expect(host.openedEngine(for: .icloud) != nil)
+        #expect(opened.withLock { $0.map { $0.0 } } == [.icloud, .off, .icloud])
+        withExtendedLifetime(observer) {}
+    }
+
     @Test("A sign-in change closes the open service and opens one for the same provider")
     func signInChangeReopens() async throws {
         let changes = PassthroughSubject<Void, Never>()
```

**File**: `apple/changelog.d/4799.fixed.md` (added, +1/-0)
```diff
@@ -0,0 +1 @@
+After a sign-out and sign-in, choosing TablePro Sync could have the Mac open its iCloud sync again in its place.
```

#### Recent Merged Pull Requests:
- **PR #4830** (2026-12-02): docs(ci): xcode-27 is GitHub's standard Xcode 27 image, not a preview (@datlechin)
- **PR #4829** (2026-12-02): fix(sync): the status names what stays out of sync and a key state that stops personal sync (@datlechin)
- **PR #4828** (2026-12-02): fix(core-sync): close waits for Team Library's store writes, and Keep Mine checks the policy before a kept password goes back (@datlechin)
- **PR #4827** (2026-12-02): fix(core-sync): Off and back on the same account no longer asks about another account (@datlechin)
- **PR #4826** (2026-12-02): docs(core): record keyless image signing and the LicenseSigner role in ADR 0115 (@datlechin)
- **PR #4825** (2026-12-02): chore(release): move release/0.89 to main fc3b98c241 for v0.89.0-beta.6 (@datlechin)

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

## X. core-sync): a locked device that asks to be approved again reads its session's s

**RULE**:
When implementing operations in `apple/changelog.d/4823.fixed.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in TableProApp/TablePro. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `2a51d3bc`: core-sync): a locked device that asks to be approved again reads its session's steps. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `apple/changelog.d/4823.fixed.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
Ask Another Device… no longer waits until the request expires on a Mac a key change left out.
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `2a51d3bc` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
