# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: tableproapp-tablepro-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "tableproapp-tablepro-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-01T02:53:50.535Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-tableproapp-tablepro-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [tableproapp-tablepro-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-01T02:53:50.535Z`  
> **Learning ID**: `LEARN-EVO-tableproapp-tablepro-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), A (Human & Need Intelligence), F (Design Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), L (Deployment & Operations Intelligence), J (Search & Distribution Intelligence), B (Product Intelligence)
- **Confidence Rating**: 59%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from tableproapp-tablepro-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/tableproapp-tablepro-learnings.md`  
> **Source**: github ([https://github.com/TableProApp/TablePro](https://github.com/TableProApp/TablePro))  
> **Source Version**: `87a3ec41`  
> **License**: AGPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-01T02:53:42.623Z  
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
> **Harvest Timestamp**: 2026-12-01T02:53:42.616Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `TableProApp/TablePro`
- **Description**: Free, open-source native database client for macOS, Linux, iPhone and iPad.
- **Primary Language / Ecosystem**: Swift
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 6572 stars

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

### Incident Patch 1: `2cb1566b` (2026-11-30)
**Commit Message**: fix(sync): a dismissed step-up notice for a lost reset stays dismissed, and Windows says to sign out when its lock refuses a reset (#4765)

**File**: `apple/changelog.d/4765.fixed.md` (added, +1/-0)
```diff
@@ -0,0 +1 @@
+The ask to confirm it's you for a key reset a server restore lost came back on every sync after you dismissed it.
```

**File**: `core/crates/sync/src/keys/mod.rs` (modified, +21/-4)
```diff
@@ -124,6 +124,9 @@ pub struct KeyService {
     // pushed back for. No row takes a released key device again within an epoch, so every later plan in it leaves them
     // out whatever a listing says, and planning again ends. Another restore can give a row its key device back.
     released_key_devices: Mutex<(Option<EpochId>, HashSet<KeyDeviceId>)>,
+    // Each own reset whose lost proposal asked the person to step up this session: the personal epoch it asked in, and
+    // whether the person dismissed the notice, which then stays dismissed until another restore (0106).
+    step_up_asks: Mutex<HashMap<ResetId, reset::StepUpAsk>>,
 }
 
 impl KeyService {
@@ -151,6 +154,7 @@ impl KeyService {
             met_rotations: Mutex::new(HashMap::new()),
             personal_unlisted: AtomicBool::new(false),
             released_key_devices: Mutex::new((None, HashSet::new())),
+            step_up_asks: Mutex::new(HashMap::new()),
         }
     }
 
@@ -328,10 +332,23 @@ impl KeyService {
     }
 
     pub fn dismiss(&self, notice: NoticeId) -> bool {
-        let mut notices = lock(&self.notices);
-        let before = notices.len();
-        notices.retain(|held| held.id != notice);
-        notices.len() != before
+        // The step-up asks first, as a pass that raises one takes them, so no pass raises it again between the notice
+        // going and the mark that keeps it dismissed.
+        let mut asks = lock(&self.step_up_asks);
+        let dismissed = {
+            let mut notices = lock(&self.notices);
+            let at = notices.iter().position(|held| held.id == notice);
+            at.map(|at| notices.remove(at))
+        };
+        let Some(dismissed) = dismissed else {
+            return false;
+        };
+        if let KeyNoticeKind::ResetWaitsForStepUp { reset } = dismissed.kind
+            && let Some(ask) = asks.get_mut(&reset)
+        {
+            ask.dismissed = true;
+        }
+        true
     }
 
     // A key object at its id in a scope, as `key_objects` holds it.
```

**File**: `core/crates/sync/src/keys/reset/mod.rs` (modified, +30/-6)
```diff
@@ -21,7 +21,7 @@ use self::record::{HOLD_US, ResetRecord};
 use self::steps::proposal_digest;
 use super::account_genesis::ShownKey;
 use super::approval::{Pushed, pushed};
-use super::{HeldDeviceKeys, KeyService, ResetKeys, create_change};
+use super::{HeldDeviceKeys, KeyService, ResetKeys, create_change, lock};
 use crate::api::error::SyncError;
 use crate::api::ids::ScopeName;
 use crate::api::key_flows::{
@@ -31,6 +31,12 @@ use crate::api::key_flows::{
 use crate::api::state::{Row, RowKey, RowRange, StateTxn, Table};
 use crate::api::transport::{DpopKey, RejectedCode, TransportError};
 
+// A lost kind 3 proposal's ask for a step-up: the personal epoch it was raised in, and whether the person dismissed it.
+pub(super) struct StepUpAsk {
+    pub(super) epoch: Option<crate::api::ids::EpochId>,
+    pub(super) dismissed: bool,
+}
+
 // R' as shown, with the two of its 14 groups the person types back before anything is pushed.
 struct ResetDraft {
     kind: ResetKind,
@@ -257,7 +263,7 @@ impl ResetFlows for KeyService {
                             Err(error @ SyncError::Transport(TransportError::StepUpRequired(_)))
                                 if record.kind == ResetKind::StartEmpty =>
                             {
-                                self.awaits_step_up(reset)?;
+                                self.awaits_step_up(reset).await?;
                                 return Err(error);
                             }
                             other => other?,
@@ -622,17 +628,35 @@ impl KeyService {
         Ok(())
     }
 
-    // Raised once: the notice stays until the person dismisses it or the proposal goes up.
-    fn awaits_step_up(&self, reset: ResetId) -> Result<(), SyncError> {
+    // Raised once per restore that lost the proposal: the notice stays until the person dismisses it or the proposal
+    // goes up, and one the person dismissed comes back only when another restore moves the epoch (0106).
+    async fn awaits_step_up(&self, reset: ResetId) -> Result<(), SyncError> {
+        let epoch = {
+            let mut txn = self.begin().await?;
+            personal_epoch(txn.as_mut()).await?
+        };
         let kind = KeyNoticeKind::ResetWaitsForStepUp { reset };
-        if !self.held_notices().iter().any(|notice| notice.kind == kind) {
-            self.raise_notice(kind)?;
+        // Held while the notice is judged and raised, so a dismissal lands wholly before or after it.
+        let mut asks = lock(&self.step_up_asks);
+        if self.held_notices().iter().any(|notice| notice.kind == kind)
+            || asks.get(&reset).is_some_and(|ask| ask.dismissed && ask.epoch == epoch)
+        {
+            return Ok(());
         }
+        asks.insert(
+            reset,
+            StepUpAsk {
+                epoch,
+                dismissed: false,
+            },
+        );
+        self.raise_notice(kind)?;
         Ok(())
     }
 
     // The proposal went up again, so nothing asks the person to confirm it's them any more.
     fn step_up_no_longer_awaited(&self, reset: ResetId) {
+        lock(&self.step_up_asks).remove(&reset);
         let kind = KeyNoticeKind::ResetWaitsForStepUp { reset };
         for notice in self.held_notices() {
             if notice.kind == kind {
```

**File**: `core/crates/sync/tests/device_flows/reset_kinds.rs` (modified, +51/-2)
```diff
@@ -7,11 +7,11 @@ use tablepro_keys::record_id::KeyRecordId;
 use tablepro_sync::api::error::SyncError;
 use tablepro_sync::api::ids::ScopeName;
 use tablepro_sync::api::key_flows::{
-    AccountFlows, CancelWith, DeviceFlows, KeyState, LockCause, ResetFlows, ResetKind, ResetState,
+    AccountFlows, CancelWith, DeviceFlows, KeyNoticeKind, KeyState, LockCause, ResetFlows, ResetKind, ResetState,
 };
 use tablepro_sync::api::scopes::Role;
 use tablepro_sync::api::state::{KeyVersionState, Row, RowKey, StoppedCause};
-use tablepro_sync::api::transport::{RejectedCode, TransportError};
+use tablepro_sync::api::transport::{RejectedCode, StepUpChallenge, TransportError};
 use tablepro_sync_testing::FakeServer;
 
 use crate::harness::{
@@ -256,3 +256,52 @@ async fn a_kind_3_proposal_s_own_certificate_served_back_ends_nothing() {
     assert_eq!(d.pending_reset_state().await, Some(ResetState::Pending));
     assert!(d.service.reset_keys(proposed.reset).await.unwrap().is_some());
 }
+
+fn step_up_challenge() -> TransportError {
+    TransportError::StepUpRequired(StepUpChallenge {
+        acr_values: vec!["urn:tablepro:acr:passkey".to_owned()],
+        max_age_secs: 300,
+    })
+}
+
+// A kind 3 proposal a restore lost waits for a step-up, and its notice asks the person once. Dismissed, it stays
+// dismissed while every later pass meets the same challenge, until another restore loses the proposal again (0106).
+#[tokio::test]
+async fn a_dismissed_step_up_notice_comes_back_only_after_another_restore() {
+    let server = FakeServer::new();
+    let account = new_account();
+    let a = Device::new(&server, account, "dev_a").await;
+    a.genesis().await;
+    let d = Device::new(&server, account, "dev_d").await;
+    d.pull().await;
+    let backup = server.backup();
+    let proposed = propose_reset(&d, ResetKind::StartEmpty).await;
+    server.restore(&backup);
+    d.pull().await;
+    let waits = KeyNoticeKind::ResetWaitsForStepUp { reset: proposed.reset };
+    let asking = |device: &Device| {
+        device
+            .service
+            .held_notices()
+            .into_iter()
+            .filter(|notice| notice.kind == waits)
+            .collect::<Vec<_>>()
+    };
+
+    d.wire.fail_next_push(step_up_challenge());
+    d.service.resume_reset(proposed.reset).await.unwrap_err();
+    let asked = asking(&d);
+    d.service.dismiss_notice(asked[0].id).await.unwrap();
+    d.wire.fail_next_push(step_up_challenge());
+    d.service.resume_reset(proposed.reset).await.unwrap_err();
+    let after_dismissal = asking(&d).len();
+    server.restore(&backup);
+    d.pull().await;
+    d.wire.fail_next_push(step_up_challenge());
+    d.service.resume_reset(proposed.reset).await.unwrap_err();
+    let after_another_restore = asking(&d).len();
+
+    assert_eq!(asked.len(), 1);
+    assert_eq!(after_dismissal, 0);
+    assert_eq!(after_another_restore, 1);
+}
```

**File**: `windows/changelog.d/4765.fixed.1.md` (added, +1/-0)
```diff
@@ -0,0 +1 @@
+The ask to confirm it's you for a key reset a server restore lost came back on every sync after you dismissed it.
```

**File**: `windows/changelog.d/4765.fixed.md` (added, +1/-0)
```diff
@@ -0,0 +1 @@
+A key reset this computer's lock refused never said that signing out and in again is the way to reset.
```

**File**: `windows/src/TablePro.App.Model/ResetKeys.cs` (modified, +3/-0)
```diff
@@ -246,6 +246,9 @@ public sealed class ResetProposal(ResetKind kind, Func<Task<IKeyFlows>> flows, S
 
     public PendingReset? Proposed { get; private set; }
 
+    // This computer's lock refused the reset, which a new sign-in clears (core ADR 0106), so the dialog says so.
+    public bool RefusedForLock => Failure?.Sync is SyncFailure.Locked;
+
     // The teams a reset would leave with no one to confirm this account again (core ADR 0106).
     public IReadOnlyList<ResetTeam> TeamsOnlyYouConfirm { get; private set; } = [];
 
```

**File**: `windows/src/TablePro.App/Strings/en-US/Resources.resw` (modified, +3/-0)
```diff
@@ -8007,6 +8007,9 @@ New fingerprint: {2}</value>
   <data name="KeysResetSignOutFirst" xml:space="preserve">
     <value>To reset your keys from this computer, sign out, then sign in again.</value>
   </data>
+  <data name="KeysResetLockedSignOut" xml:space="preserve">
+    <value>This computer can't reset your keys while it's locked. Sign out, then sign in again to reset them.</value>
+  </data>
   <data name="KeysResetOnlyYouConfirm" xml:space="preserve">
     <value>You're the only owner or admin of {0}, and others there hold the team key. Make another holder an admin first, so they can confirm you after the reset.</value>
   </data>
```

---

### Incident Patch 2: `2816e637` (2026-11-30)
**Commit Message**: fix(drivers): a Stop that reaches MySQL or PostgreSQL late never skips or cancels the host's COMMIT or ROLLBACK (#4784)

**File**: `apple/Plugins/MySQLDriverPlugin/MariaDBPluginConnection.swift` (modified, +57/-12)
```diff
@@ -213,6 +213,8 @@ final class MariaDBPluginConnection: @unchecked Sendable {
     /// next statement to collect. Written from the cancel queue and the statement queue, so it lives
     /// under the same lock the flavor does.
     private var _killLatch = MySQLKillLatch()
+    private var _runsHostCleanup = false
+    private let pendingKills = DispatchGroup()
 
     private func recordKillDelivered(generation: Int) {
         stateLock.withLock { _killLatch.recordDelivered(generation: generation) }
@@ -696,13 +698,27 @@ final class MariaDBPluginConnection: @unchecked Sendable {
     ///
     /// A kill that ends the session goes out only when the caller says nothing in it would be lost;
     /// otherwise only the gate is set, and the server runs the statement to its end.
-    func cancelCurrentQuery(mayEndSession: Bool) {
-        guard let generation = cancellationGate.cancel() else { return }
+    // `beforeEndingSession` runs only when the kill about to go out ends the session. The kill counts as pending from
+    // the moment the generation is cancelled, so the host's cleanup waits for it to be out first.
+    func cancelCurrentQuery(mayEndSession: Bool, beforeEndingSession: () -> Void = {}) {
+        let cancelled: Int? = stateLock.withLock {
+            guard !_runsHostCleanup, let generation = cancellationGate.cancel() else { return nil }
+            pendingKills.enter()
+            return generation
+        }
+        guard let generation = cancelled else { return }
 
         let target = killTarget
-        guard mayEndSession || !target.endsSession else { return }
-        guard let threadId = connectedThreadId, let statement = target.statement(threadId: threadId) else { return }
+        guard mayEndSession || !target.endsSession,
+              let threadId = connectedThreadId,
+              let statement = target.statement(threadId: threadId)
+        else {
+            pendingKills.leave()
+            return
+        }
+        if target.endsSession { beforeEndingSession() }
         cancelQueue.async { [self] in
+            defer { pendingKills.leave() }
             let delivered = deliverKill(statement)
             if delivered, target.endsSession {
                 recordSessionEndedByKill(approved: true)
@@ -1042,14 +1058,16 @@ final class MariaDBPluginConnection: @unchecked Sendable {
         rowCap: Int? = nil,
         byteLimit: Int? = nil,
         ticket: PluginStatementTickets.Ticket? = nil,
-        progress: MySQLStatementProgress? = nil
+        progress: MySQLStatementProgress? = nil,
+        isHostCleanup: Bool = false
     ) async throws -> MariaDBPluginQueryResult {
         let queryToRun = String(query)
 
         return try await pluginDispatchAsync(on: queue) { [self] in
             guard !isShuttingDown else { throw MariaDBPluginError.notConnected }
             return try executeQuerySync(
-                queryToRun, rowCap: rowCap, byteLimit: byteLimit, ticket: ticket, progress: progress
+                queryToRun, rowCap: rowCap, byteLimit: byteLimit, ticket: ticket, progress: progress,
+                isHostCleanup: isHostCleanup
             )
         }
     }
@@ -1150,15 +1168,42 @@ final class MariaDBPluginConnection: @unchecked Sendable {
         rowCap: Int? = nil,
         byteLimit: Int? = nil,
         ticket: PluginStatementTickets.Ticket? = nil,
-        progress: MySQLStatementProgress? = nil
+        progress: MySQLStatementProgress? = nil,
+        isHostCleanup: Bool = false
     ) throws -> MariaDBPluginQueryResult {
-        try runStatement(query) {
-            try self.runCancellableStatement(admitting: ticket) { mysql, generation in
-                try self.runTextStatement(
-                    query, rowCap: rowCap, byteLimit: byteLimit, on: mysql, generation: generation, progress: progress
-                )
+        let run = { (mysql: UnsafeMutablePointer<MYSQL>, generation: Int) in
+            try self.runTextStatement(
+                query, rowCap: rowCap, byteLimit: byteLimit, on: mysql, generation: generation, progress: progress
+            )
+        }
+        // A kill a Stop sent for the statement before goes out first, so the latch check in `runStatement` sees it.
+        if isHostCleanup { pendingKills.wait() }
+        return try runStatement(query) {
+            guard isHostCleanup else { return try self.runCancellableStatement(admitting: ticket, run) }
+            return try self.runHostCleanup(run)
+        }
+    }
+
+    // The host's cleanup: the COMMIT or ROLLBACK that ends the transaction a Stop left open, and what it marks
+    // `isHostCleanup`. A Stop meant for the statement before can reach the driver only now, and cancelling the
+    // `SQL_SELECT_LIMIT` reset ahead of it skipped the statement, so no Stop reaches this one: its generation opens with
+    // the flag under `stateLock`, where a Stop reads it.
+    private func runHostCleanup<T>(_ body: (UnsafeMutablePointer<MYSQL>, Int) 
```

**File**: `apple/Plugins/MySQLDriverPlugin/MySQLPluginDriver.swift` (modified, +27/-8)
```diff
@@ -397,6 +397,19 @@ final class MySQLPluginDriver: PluginDatabaseDriver, @unchecked Sendable {
         _ = try await execute(query: flavor.beginTransactionStatement(mode: mode))
     }
 
+    // The host ends the transaction a Stop left open through these, so no Stop reaches them.
+    func commitTransaction() async throws {
+        _ = try await retryingAfterStop {
+            try await self.executeWithReconnect(query: "COMMIT", isRetry: false, isHostCleanup: true)
+        }
+    }
+
+    func rollbackTransaction() async throws {
+        _ = try await retryingAfterStop {
+            try await self.executeWithReconnect(query: "ROLLBACK", isRetry: false, isHostCleanup: true)
+        }
+    }
+
     /// No round trip: the transaction is the flag the server put in the reply to the last statement,
     /// and the table lock is what the footprint saw go past. The connection's flags are read before
     /// the lock is taken, which is the order `endOperation` writes them in.
@@ -531,10 +544,7 @@ final class MySQLPluginDriver: PluginDatabaseDriver, @unchecked Sendable {
     func cancelQuery() throws {
         statementTickets.stop {
             guard let conn = sessionLock.withLock({ mariadbConnection }) else { return }
-            if conn.killTarget.endsSession {
-                noteSessionMayEnd(on: ObjectIdentifier(conn))
-            }
-            conn.cancelCurrentQuery(mayEndSession: true)
+            conn.cancelCurrentQuery(mayEndSession: true) { noteSessionMayEnd(on: ObjectIdentifier(conn)) }
         }
     }
 
@@ -561,7 +571,8 @@ final class MySQLPluginDriver: PluginDatabaseDriver, @unchecked Sendable {
         rowCap: Int? = nil,
         byteLimit: Int? = nil,
         countsAsActivity: Bool = true,
-        ticket: PluginStatementTickets.Ticket? = nil
+        ticket: PluginStatementTickets.Ticket? = nil,
+        isHostCleanup: Bool = false
     ) async throws -> PluginQueryResult {
         let startTime = Date()
 
@@ -572,7 +583,8 @@ final class MySQLPluginDriver: PluginDatabaseDriver, @unchecked Sendable {
 
         do {
             let result = try await conn.executeQuery(
-                query, rowCap: rowCap, byteLimit: byteLimit, ticket: ticket, progress: progress
+                query, rowCap: rowCap, byteLimit: byteLimit, ticket: ticket, progress: progress,
+                isHostCleanup: isHostCleanup
             )
             return Self.pluginResult(result, startedAt: startTime)
         } catch let error as MariaDBPluginError where !isRetry
@@ -585,7 +597,8 @@ final class MySQLPluginDriver: PluginDatabaseDriver, @unchecked Sendable {
                 rowCap: rowCap,
                 byteLimit: byteLimit,
                 countsAsActivity: countsAsActivity,
-                ticket: ticket
+                ticket: ticket,
+                isHostCleanup: isHostCleanup
             )
         } catch {
             if let noted {
@@ -1528,8 +1541,14 @@ extension MySQLPluginDriver {
         }
     }
 
-    // Host cleanup after a Stop comes here too, so only a statement the host marks as the user's takes a ticket.
+    // Host cleanup after a Stop comes here too, so only a statement the host marks as the user's takes a ticket, and one
+    // it marks as its cleanup runs where no Stop reaches it.
     func execute(query: String, context: PluginStatementContext) async throws -> PluginQueryResult {
+        if context.isHostCleanup {
+            return try await retryingAfterStop {
+                try await self.executeWithReconnect(query: query, isRetry: false, isHostCleanup: true)
+            }
+        }
         guard context.isUserStatement else { return try await execute(query: query, context: context, ticket: nil) }
         return try await statementTickets.ticketed { ticket in
             try await execute(query: query, context: context, ticket: ticket)
```

**File**: `apple/Plugins/MySQLDriverTests/MySQLStopBeforeStatementTests.swift` (modified, +53/-0)
```diff
@@ -336,4 +336,57 @@ struct MySQLStopBeforeStatementTests {
         #expect(alone.footprint == MySQLSessionFootprint())
         #expect(overlapped.footprint.hasLockedTables)
     }
+
+    // The host ends the transaction a Stop left open, or puts the session back, and a Stop meant for the stopped
+    // statement can reach the driver only then. A capped read left `SQL_SELECT_LIMIT` set, so the cleanup first resets it.
+    private static func runningHostCleanup(
+        _ cleanup: @escaping @Sendable (MySQLPluginDriver) async throws -> Void
+    ) async throws -> (failure: (any Error)?, queries: [String]) {
+        let trigger = Trigger()
+        let server = try Self.server(
+            firingAt: { $0.uppercased().hasPrefix("SET") && $0.uppercased().contains("SQL_SELECT_LIMIT") },
+            trigger: trigger
+        )
+        defer { server.close() }
+        async let session = server.serveOneSession()
+        let driver = Self.driver(port: server.port)
+        try await driver.connect()
+        _ = try await driver.executeUserQuery(
+            query: "SELECT id FROM t", rowCap: 5, parameters: nil, context: PluginStatementContext()
+        )
+        trigger.arm { try? driver.cancelQuery() }
+
+        let failure = await Self.failure { try await cleanup(driver) }
+        driver.disconnect()
+
+        return (failure, await session.queries)
+    }
+
+    @Test("A Stop that reaches the driver while the host's ROLLBACK resets the row cap still sends the ROLLBACK")
+    func stopDuringHostRollbackStillRollsBack() async throws {
+        let outcome = try await Self.runningHostCleanup { try await $0.rollbackTransaction() }
+
+        #expect(outcome.failure == nil)
+        #expect(outcome.queries.contains("ROLLBACK"))
+    }
+
+    @Test("A Stop that reaches the driver while the host's COMMIT resets the row cap still sends the COMMIT")
+    func stopDuringHostCommitStillCommits() async throws {
+        let outcome = try await Self.runningHostCleanup { try await $0.commitTransaction() }
+
+        #expect(outcome.failure == nil)
+        #expect(outcome.queries.contains("COMMIT"))
+    }
+
+    @Test("A Stop that reaches the driver while a statement the host marks as its cleanup resets the row cap still sends it")
+    func stopDuringMarkedHostCleanupStillSendsIt() async throws {
+        var cleanup = PluginStatementContext()
+        cleanup.isHostCleanup = true
+        let outcome = try await Self.runningHostCleanup { [cleanup] driver in
+            _ = try await driver.execute(query: "SET FOREIGN_KEY_CHECKS = 1", context: cleanup)
+        }
+
+        #expect(outcome.failure == nil)
+        #expect(outcome.queries.contains("SET FOREIGN_KEY_CHECKS = 1"))
+    }
 }
```

**File**: `apple/Plugins/PostgreSQLDriverPlugin/LibPQDriverCore.swift` (modified, +17/-3)
```diff
@@ -334,11 +334,14 @@ final class LibPQDriverCore: @unchecked Sendable {
     func execute(
         query: String,
         probesBeforeBlock: Bool = false,
-        ticket: PluginStatementTickets.Ticket? = nil
+        ticket: PluginStatementTickets.Ticket? = nil,
+        isHostCleanup: Bool = false
     ) async throws -> PluginQueryResult {
         let pqConn = try connection()
         let startTime = Date()
-        let result = try await pqConn.executeQuery(query, probesBeforeBlock: probesBeforeBlock, ticket: ticket)
+        let result = try await pqConn.executeQuery(
+            query, probesBeforeBlock: probesBeforeBlock, ticket: ticket, isHostCleanup: isHostCleanup
+        )
         return PluginQueryResult(
             columns: result.columns,
             columnTypeNames: result.columnTypeNames,
@@ -921,7 +924,9 @@ extension LibPQBackedDriver {
         }
         // The catalog entry runs its text as a multi-statement string, so it takes only the app's own SQL.
         if context.readsCatalog, context.origin == .app { return try await catalogRead(query) }
-        // Host cleanup after a Stop comes here too, so only a statement the host marks as the user's takes a ticket.
+        // Host cleanup after a Stop comes here too, so only a statement the host marks as the user's takes a ticket, and
+        // one it marks as its cleanup runs where no Stop reaches it.
+        if context.isHostCleanup { return try await core.execute(query: query, probesBeforeBlock: true, isHostCleanup: true) }
         guard context.isUserStatement else { return try await execute(query: query) }
         return try await core.statementTickets.ticketed { ticket in
             try await core.execute(query: query, probesBeforeBlock: true, ticket: ticket)
@@ -1112,6 +1117,15 @@ extension LibPQBackedDriver {
         _ = try await core.execute(query: postgresBeginTransactionStatement(mode: mode), probesBeforeBlock: true)
     }
 
+    // The host ends the transaction a Stop left open through these, so no Stop reaches them.
+    func commitTransaction() async throws {
+        _ = try await core.execute(query: "COMMIT", isHostCleanup: true)
+    }
+
+    func rollbackTransaction() async throws {
+        _ = try await core.execute(query: "ROLLBACK", isHostCleanup: true)
+    }
+
     var serverVersion: String? { core.serverVersion }
     var hasLostConnection: Bool { core.hasLostConnection }
     var parameterStyle: ParameterStyle { .dollar }
```

**File**: `apple/Plugins/PostgreSQLDriverPlugin/LibPQPluginConnection.swift` (modified, +59/-11)
```diff
@@ -85,6 +85,10 @@ final class LibPQPluginConnection: @unchecked Sendable {
     private var _interruptsBlockedCallOnDisconnect = false
     // A copy-in sends its own cancel request (LibPQCopyIn), so none outlives it.
     private var copyInRunning = false
+    private var hostCleanupRunning = false
+    // A cancel `stopRunningQuery()` agreed to, until it is out. The host's cleanup waits for it, so a cancel meant for
+    // the statement before lands while the session is idle, where the server drops it.
+    private let pendingStopCancels = DispatchGroup()
     private var serverMessages: Unmanaged<LibPQServerMessageSink>?
     private var _standardConformingStrings = true
     // Queue-confined. Non-nil until every schema/flavor/catalog bootstrap probe has completed.
@@ -653,15 +657,21 @@ final class LibPQPluginConnection: @unchecked Sendable {
 
     // PQgetCancel copies what the request needs while the lock is held: disconnect() takes `conn` under that lock
     // before the PQfinish it queues can free the connection.
-    private func requestServerCancelOnCurrentConnection(evenWhenSuppressed: Bool = false) {
+    private func requestServerCancelOnCurrentConnection(
+        evenWhenSuppressed: Bool = false,
+        whenSent: @escaping @Sendable () -> Void = {}
+    ) {
         let request: LibPQCancelRequest? = stateLock.withLock {
             guard evenWhenSuppressed || !suppressServerSideCancel, let conn, let cancelObject = PQgetCancel(conn) else {
                 return nil
             }
             return LibPQCancelRequest(cancelObject)
         }
-        guard let request else { return }
-        Self.cancellationQueue.async { request.perform() }
+        guard let request else { return whenSent() }
+        Self.cancellationQueue.async {
+            request.perform()
+            whenSent()
+        }
     }
 
     private func requestServerCancel(on connection: OpaquePointer, evenWhenSuppressed: Bool = false) {
@@ -781,17 +791,48 @@ final class LibPQPluginConnection: @unchecked Sendable {
 
     func cancelCurrentQuery() {
         guard stopRunningQuery() else { return }
-        requestServerCancelOnCurrentConnection()
+        requestServerCancelForStop()
     }
 
     // The half of a Stop that runs under the driver's ticket lock. Whether a server cancel has to follow, which
     // `requestServerCancelForStop()` sends once the lock is let go.
     func stopRunningQuery() -> Bool {
-        cancellationGate.cancel() != nil && !stateLock.withLock({ copyInRunning })
+        stateLock.withLock {
+            guard !hostCleanupRunning, cancellationGate.cancel() != nil, !copyInRunning else { return false }
+            pendingStopCancels.enter()
+            return true
+        }
+    }
+
+    // The host's cleanup: the COMMIT or ROLLBACK that ends the transaction a Stop left open, and what it marks
+    // `isHostCleanup`. A cancel that lands while a COMMIT runs its deferred triggers rolls the whole transaction back
+    // (measured on PostgreSQL 18.7), and a Stop meant for the statement before can reach the driver only now. So no Stop
+    // reaches this one: its generation opens with the flag under `stateLock`, where a Stop reads it.
+    private func beginHostCleanup() -> Int {
+        stateLock.withLock {
+            hostCleanupRunning = true
+            return cancellationGate.beginQuery()
+        }
+    }
+
+    // Bounded as `sendServerCancelAndWait` is: a cancel connection that never answers must not hold the cleanup, or the
+    // disconnect queued behind it, for good. Its cancel can then still reach a COMMIT, which the server rolls back.
+    private func awaitPendingStopCancels() {
+        let deadline = DispatchTime.now() + .milliseconds(connectTimeout.milliseconds)
+        while pendingStopCancels.wait(timeout: .now() + .milliseconds(100)) == .timedOut {
+            guard !isShuttingDown, DispatchTime.now() < deadline else { return }
+        }
+    }
+
+    private func endHostCleanup(_ generation: Int) {
+        stateLock.withLock {
+            cancellationGate.endQuery(generation)
+            hostCleanupRunning = false
+        }
     }
 
     func requestServerCancelForStop() {
-        requestServerCancelOnCurrentConnection()
+        requestServerCancelOnCurrentConnection { [pendingStopCancels] in pendingStopCancels.leave() }
     }
 
     private func beginGeneration() throws -> Int {
@@ -811,7 +852,8 @@ final class LibPQPluginConnection: @unchecked Sendable {
     func executeQuery(
         _ query: String,
         probesBeforeBlock: Bool = false,
-        ticket: PluginStatementTickets.Ticket? = nil
+        ticket: PluginStatementTickets.Ticket? = nil,
+        isHostCleanup: Bool = false
     ) async throws -> LibPQPluginQueryResult {
         let queryToRun = String(query)
 
@@ -821,7 +863,9 @@ final class LibPQPluginConnection: @unchecked Sendable {
                 if let deadline = activeConnectDeadline {
                     return try e
```

**File**: `apple/Plugins/PostgreSQLDriverTests/LibPQScriptedServer.swift` (modified, +24/-4)
```diff
@@ -14,7 +14,9 @@ import Foundation
 // requests arrive on connections of their own: each is counted, and a statement waiting for one then fails as a
 // cancelled statement does. A query answered with `copyIn` starts a copy-in: the server keeps every CopyData byte, and
 // answers CopyDone with `COPY <line count>` (or the scripted failure) and CopyFail with 57014, as PostgreSQL does, or
-// takes no data until a cancel request arrives.
+// takes no data until a cancel request arrives. With `holdsCancelUntil`, the server keeps each cancel request's connection
+// open until that query arrives on the session or five seconds pass, as libpq's PQcancel waits for the server to
+// close it, and `events` records the order of each query and each closed cancel.
 final class LibPQScriptedServer: @unchecked Sendable {
     struct SetupFailure: Error {}
 
@@ -81,6 +83,9 @@ final class LibPQScriptedServer: @unchecked Sendable {
     private let onQuery: @Sendable (String) -> Void
     private let answer: @Sendable (String) -> Answer?
     private let cancelArrived = DispatchSemaphore(value: 0)
+    private let holdsCancelUntil: String?
+    private let heldQueryArrived = DispatchSemaphore(value: 0)
+    private var happened: [String] = []
     private let failingStatement: String?
     private let lock = NSLock()
     private var received: [String] = []
@@ -110,6 +115,10 @@ final class LibPQScriptedServer: @unchecked Sendable {
         lock.withLock { cancels }
     }
 
+    var events: [String] {
+        lock.withLock { happened }
+    }
+
     var copyData: Data {
         lock.withLock { copied }
     }
@@ -123,12 +132,14 @@ final class LibPQScriptedServer: @unchecked Sendable {
         status: @escaping @Sendable (_ query: String, _ earlier: [String]) -> UInt8 = { _, _ in LibPQScriptedServer.idle },
         onQuery: @escaping @Sendable (String) -> Void = { _ in },
         answer: @escaping @Sendable (String) -> Answer? = { _ in nil },
-        failingStatement: String? = nil
+        failingStatement: String? = nil,
+        holdsCancelUntil: String? = nil
     ) throws {
         self.status = status
         self.onQuery = onQuery
         self.answer = answer
         self.failingStatement = failingStatement
+        self.holdsCancelUntil = holdsCancelUntil
         let socketFD = socket(AF_INET, SOCK_STREAM, 0)
         guard socketFD >= 0 else { throw SetupFailure() }
         var option: Int32 = 1
@@ -237,10 +248,15 @@ final class LibPQScriptedServer: @unchecked Sendable {
     }
 
     private func record(_ query: String) -> [String] {
-        lock.withLock { () -> [String] in
-            defer { received.append(query) }
+        let earlier = lock.withLock { () -> [String] in
+            defer {
+                received.append(query)
+                happened.append("query \(query)")
+            }
             return received
         }
+        if query == holdsCancelUntil { heldQueryArrived.signal() }
+        return earlier
     }
 
     // The rows go out before any wait, as a server streams them, so the client can stop and cancel while it waits.
@@ -318,6 +334,10 @@ final class LibPQScriptedServer: @unchecked Sendable {
             if let packet = receiveBody(client), packet.count == 12, Self.uint32(packet.prefix(4)) == Self.cancelRequest {
                 lock.withLock { cancels += 1 }
                 cancelArrived.signal()
+                if holdsCancelUntil != nil {
+                    _ = heldQueryArrived.wait(timeout: .now() + Self.cancelWait)
+                    lock.withLock { happened.append("cancel closed") }
+                }
             }
             Darwin.close(client)
         }
```

**File**: `apple/Plugins/PostgreSQLDriverTests/LibPQStopWhileQueuedTests.swift` (modified, +88/-0)
```diff
@@ -153,4 +153,92 @@ struct LibPQStopWhileQueuedTests {
         #expect(failure is CancellationError)
         #expect(!server.queries.contains("SELECT 'stopped'"))
     }
+
+    // A COMMIT runs the transaction's deferred triggers and constraint checks, and a cancel that lands then rolls the
+    // whole transaction back (measured on PostgreSQL 18.7, apple/scripts/probes/check-stop-during-transaction-end.sh).
+    // A Stop meant for the stopped statement can reach the driver only while the host runs its cleanup.
+    private static func runningHostCleanup(
+        with statement: String,
+        _ cleanup: @escaping @Sendable (PostgreSQLPluginDriver) async throws -> Void
+    ) async throws -> (failure: (any Error)?, cancels: Int) {
+        let trigger = Trigger()
+        let server = try LibPQScriptedServer(
+            onQuery: { if $0 == statement { trigger.fire() } },
+            answer: { $0 == statement ? .init(waitsForCancel: true, completion: statement) : nil }
+        )
+        server.start()
+        let driver = PostgreSQLPluginDriver(config: DriverConnectionConfig(
+            host: "127.0.0.1", port: server.port, username: "postgres", password: "", database: "postgres"
+        ))
+        defer {
+            driver.disconnect()
+            server.close()
+        }
+        try await driver.connect()
+        trigger.arm { try? driver.cancelQuery() }
+
+        let failure = await Self.failure { try await cleanup(driver) }
+        return (failure, server.cancelRequests)
+    }
+
+    @Test("A Stop that reaches the driver while the host's COMMIT runs sends the server no cancel")
+    func stopDuringHostCommitCancelsNothing() async throws {
+        let outcome = try await Self.runningHostCleanup(with: "COMMIT") { try await $0.commitTransaction() }
+
+        #expect(outcome.failure == nil)
+        #expect(outcome.cancels == 0)
+    }
+
+    @Test("A Stop that reaches the driver while the host's ROLLBACK runs sends the server no cancel")
+    func stopDuringHostRollbackCancelsNothing() async throws {
+        let outcome = try await Self.runningHostCleanup(with: "ROLLBACK") { try await $0.rollbackTransaction() }
+
+        #expect(outcome.failure == nil)
+        #expect(outcome.cancels == 0)
+    }
+
+    @Test("A Stop that reaches the driver while a statement the host marks as its cleanup runs sends the server no cancel")
+    func stopDuringMarkedHostCleanupCancelsNothing() async throws {
+        var cleanup = PluginStatementContext()
+        cleanup.isHostCleanup = true
+        let statement = "ROLLBACK TO SAVEPOINT tp_cleanup"
+        let outcome = try await Self.runningHostCleanup(with: statement) { [cleanup] driver in
+            _ = try await driver.execute(query: statement, context: cleanup)
+        }
+
+        #expect(outcome.failure == nil)
+        #expect(outcome.cancels == 0)
+    }
+
+    // The cancel meant for the stopped statement must be out before the host's COMMIT goes, so it reaches the server
+    // while the session is idle, where PostgreSQL drops it, and not during the COMMIT.
+    @Test("The host's COMMIT after a Stop waits until the Stop's cancel is out")
+    func hostCommitWaitsForTheStopsCancel() async throws {
+        let trigger = Trigger()
+        let server = try LibPQScriptedServer(
+            onQuery: { if $0 == "SELECT 'stopped'" { trigger.fire() } },
+            answer: { $0 == "SELECT 'stopped'" ? .init(waitsForCancel: true) : nil },
+            holdsCancelUntil: "COMMIT"
+        )
+        server.start()
+        let driver = PostgreSQLPluginDriver(config: DriverConnectionConfig(
+            host: "127.0.0.1", port: server.port, username: "postgres", password: "", database: "postgres"
+        ))
+        defer {
+            driver.disconnect()
+            server.close()
+        }
+        try await driver.connect()
+        trigger.arm { try? driver.cancelQuery() }
+
+        let stopped = await Self.failure { _ = try await driver.execute(query: "SELECT 'stopped'") }
+        let committed = await Self.failure { try await driver.commitTransaction() }
+
+        let events = server.events
+        let cancelOut = try #require(events.firstIndex(of: "cancel closed"))
+        let commit = try #require(events.firstIndex(of: "query COMMIT"))
+        #expect(stopped != nil)
+        #expect(committed == nil)
+        #expect(cancelOut < commit)
+    }
 }
```

**File**: `apple/changelog.d/4784.fixed.md` (added, +1/-0)
```diff
@@ -0,0 +1 @@
+After Stop on MySQL, MariaDB or PostgreSQL, the open transaction could stay open with its locks, or its COMMIT could roll it back.
```

---

### Incident Patch 3: `f2adcfd1` (2026-11-30)
**Commit Message**: fix(oracle): follow a listener redirect through the connection's SSH tunnel or SOCKS proxy (#4785)

**File**: `apple/Packages/TableProCore/Tests/TableProPluginKitTests/DriverConnectionConfigOpenForwardTests.swift` (added, +37/-0)
```diff
@@ -0,0 +1,37 @@
+import Foundation
+import TableProPluginKit
+import Testing
+
+struct DriverConnectionConfigOpenForwardTests {
+    @Test("A config the host builds without a forward-capable tunnel offers no forward")
+    func noForwardByDefault() {
+        let config = DriverConnectionConfig(
+            host: "db.example.com",
+            port: 1_521,
+            username: "scott",
+            password: "tiger",
+            database: "orcl",
+            refreshPassword: nil
+        )
+        #expect(config.openForward == nil)
+    }
+
+    @Test("The host's forward opener reaches the driver as given")
+    func forwardOpenerReachesTheDriver() async throws {
+        let config = DriverConnectionConfig(
+            host: "127.0.0.1",
+            port: 60_001,
+            username: "scott",
+            password: "tiger",
+            database: "orcl",
+            openForward: { host, port in
+                #expect(host == "node2.example.com")
+                #expect(port == 1_531)
+                return PluginForwardedEndpoint(host: "127.0.0.1", port: 60_002)
+            }
+        )
+        let open = try #require(config.openForward)
+
+        #expect(try await open("node2.example.com", 1_531) == PluginForwardedEndpoint(host: "127.0.0.1", port: 60_002))
+    }
+}
```

**File**: `apple/Packages/TableProOracle/Package.resolved` (modified, +1/-1)
```diff
@@ -15,7 +15,7 @@
       "kind" : "remoteSourceControl",
       "location" : "https://github.com/TableProApp/oracle-nio",
       "state" : {
-        "revision" : "628e4d457ff12d9d1c41548b659bd270ded1bc82"
+        "revision" : "3f594c31b5f936bb8c79994058b8028bf1149284"
       }
     },
     {
```

**File**: `apple/Packages/TableProOracle/Package.swift` (modified, +1/-1)
```diff
@@ -14,7 +14,7 @@ let package = Package(
     dependencies: [
         .package(
             url: "https://github.com/TableProApp/oracle-nio",
-            revision: "628e4d457ff12d9d1c41548b659bd270ded1bc82"
+            revision: "3f594c31b5f936bb8c79994058b8028bf1149284"
         ),
         .package(url: "https://github.com/apple/swift-nio.git", from: "2.81.0"),
         .package(url: "https://github.com/apple/swift-nio-ssl.git", from: "2.29.0"),
```

**File**: `apple/Packages/TableProOracle/Sources/TableProOracleCore/OracleConnectFailureMapping.swift` (modified, +9/-1)
```diff
@@ -100,7 +100,7 @@ enum OracleConnectFailureMapping {
         }
         switch redirect.reason {
         case .notFollowed:
-            // Following is turned off only when the dial is a tunnel's forward.
+            // Following is turned off only when the dial is a tunnel's forward that carries one address.
             return .listenerRedirectFailed(.throughTunnel, target: target)
         case .unreadable:
             return .listenerRedirectFailed(.unreadable, target: nil)
@@ -109,6 +109,14 @@ enum OracleConnectFailureMapping {
         case .tooManyRedirects:
             return .listenerRedirectFailed(.tooManyRedirects, target: target)
         case .targetUnreachable:
+            switch redirect.underlying as? OracleRedirectForwardFailure {
+            case .targetIsAnAddress:
+                return .listenerRedirectFailed(.needsHostName, target: target)
+            case .tunnel(let detail):
+                return .listenerRedirectFailed(.forwardFailed(detail: detail), target: target)
+            case nil:
+                break
+            }
             let detail = redirect.underlying.flatMap(OracleTransportFailure.detail)
             return .listenerRedirectFailed(.unreachable(detail: detail), target: target)
         case .targetRefused:
```

**File**: `apple/Packages/TableProOracle/Sources/TableProOracleCore/OracleConnectionOptions.swift` (modified, +4/-5)
```diff
@@ -1,6 +1,6 @@
 import Foundation
 
-public struct OracleConnectionOptions: Sendable, Equatable {
+public struct OracleConnectionOptions: Sendable {
     public enum IdentifierMode: String, Sendable, Equatable, Codable, CaseIterable {
         case service
         case sid
@@ -55,8 +55,7 @@ public struct OracleConnectionOptions: Sendable, Equatable {
     public var tls: OracleTLSDescription
     public var networkEncryption: NetworkEncryption
     public var loginTimeoutSeconds: Double
-    // Off when the dial is a tunnel's forward: the address a listener redirects to is one only the far side reaches.
-    public var followsListenerRedirects: Bool
+    public var listenerRedirects: OracleListenerRedirects
 
     public init(
         host: String,
@@ -71,7 +70,7 @@ public struct OracleConnectionOptions: Sendable, Equatable {
         tls: OracleTLSDescription = OracleTLSDescription(),
         networkEncryption: NetworkEncryption = .accepted,
         loginTimeoutSeconds: Double = OracleConnectionOptions.defaultLoginTimeoutSeconds,
-        followsListenerRedirects: Bool = true
+        listenerRedirects: OracleListenerRedirects = .dialTarget
     ) {
         self.host = host
         self.port = port
@@ -85,7 +84,7 @@ public struct OracleConnectionOptions: Sendable, Equatable {
         self.tls = tls
         self.networkEncryption = networkEncryption
         self.loginTimeoutSeconds = loginTimeoutSeconds
-        self.followsListenerRedirects = followsListenerRedirects
+        self.listenerRedirects = listenerRedirects
     }
 
     public var identifier: String {
```

**File**: `apple/Packages/TableProOracle/Sources/TableProOracleCore/OracleCoreConnection.swift` (modified, +9/-1)
```diff
@@ -157,7 +157,15 @@ public final class OracleCoreConnection: @unchecked Sendable {
         )
         configuration.mode = authenticationMode(for: options.role)
         configuration.nativeNetworkEncryption = encryptionLevel(for: options.networkEncryption)
-        configuration.followsListenerRedirects = options.followsListenerRedirects
+        switch options.listenerRedirects {
+        case .dialTarget:
+            configuration.followsListenerRedirects = true
+        case .forwardThroughTunnel(let open):
+            configuration.followsListenerRedirects = true
+            configuration.redirectDialAddress = OracleRedirectForward.dialAddress(open, tls: options.tls)
+        case .notFollowed:
+            configuration.followsListenerRedirects = false
+        }
         // The driver owns the channel, so it is the only thing that can end a login the
         // server has stopped answering, and it names the handshake phase when it does.
         // The wrapper in connect() stays a grace period behind it as a backstop for a driver
```

**File**: `apple/Packages/TableProOracle/Sources/TableProOracleCore/OracleCoreError.swift` (modified, +16/-0)
```diff
@@ -20,6 +20,8 @@ public enum OracleRedirectFailure: Sendable, Equatable {
     case tooManyRedirects
     case unreachable(detail: String?)
     case refused(detail: String)
+    case forwardFailed(detail: String)
+    case needsHostName
 }
 
 public enum OracleCoreError: LocalizedError, Sendable, Equatable {
@@ -149,6 +151,20 @@ public enum OracleCoreError: LocalizedError, Sendable, Equatable {
                 target,
                 detail
             )
+        case .needsHostName:
+            return String(
+                format: String(localized: """
+                    The Oracle listener redirected the connection to %@, an IP address. Through a tunnel, Verify \
+                    Identity checks the certificate against a host name. Set SSL Mode to Verify CA for this connection.
+                    """),
+                target
+            )
+        case .forwardFailed(let detail):
+            return String(
+                format: String(localized: "The Oracle listener redirected the connection to %1$@, and the tunnel could not open a forward to it. %2$@"),
+                target,
+                detail
+            )
         case .unreachable(let detail):
             guard let detail else {
                 return String(
```

**File**: `apple/Packages/TableProOracle/Sources/TableProOracleCore/OracleListenerRedirects.swift` (added, +49/-0)
```diff
@@ -0,0 +1,49 @@
+import Foundation
+
+public enum OracleListenerRedirects: Sendable {
+    case dialTarget
+    // The dial is a tunnel's forward, and the target is an address only the tunnel's far side reaches.
+    case forwardThroughTunnel(@Sendable (_ host: String, _ port: Int) async throws -> (host: String, port: Int))
+    // The tunnel carries one address only.
+    case notFollowed
+}
+
+public extension OracleListenerRedirects {
+    // A tunnel that opens more forwards follows a redirect through one; any other tunnel names the target instead.
+    static func forDial(
+        throughTunnel: Bool,
+        openForward: (@Sendable (_ host: String, _ port: Int) async throws -> (host: String, port: Int))?
+    ) -> OracleListenerRedirects {
+        if let openForward {
+            return .forwardThroughTunnel(openForward)
+        }
+        return throughTunnel ? .notFollowed : .dialTarget
+    }
+}
+
+// Why a hop through the tunnel never dialed, kept apart from a hop that failed after it dialed.
+public enum OracleRedirectForwardFailure: Error, Sendable, Equatable {
+    case targetIsAnAddress
+    case tunnel(detail: String)
+}
+
+enum OracleRedirectForward {
+    static func dialAddress(
+        _ open: @escaping @Sendable (_ host: String, _ port: Int) async throws -> (host: String, port: Int),
+        tls: OracleTLSDescription
+    ) -> @Sendable (_ host: String, _ port: Int) async throws -> (host: String, port: Int) {
+        { host, port in
+            // NIOSSL matches an address only against the peer it dialed, which is the forward on this device.
+            if tls.mode == .verifyIdentity, OracleTLSMapper.isIPAddress(host) {
+                throw OracleRedirectForwardFailure.targetIsAnAddress
+            }
+            do {
+                return try await open(host, port)
+            } catch let cancellation as CancellationError {
+                throw cancellation
+            } catch {
+                throw OracleRedirectForwardFailure.tunnel(detail: error.localizedDescription)
+            }
+        }
+    }
+}
```

#### Recent Merged Pull Requests:
- **PR #4789** (2026-11-30): chore(release): move release/0.89 to main 87a3ec417d for v0.89.0-beta.4 (@datlechin)
- **PR #4788** (2026-11-30): test(plugins): an in-app statement's context carries the user-statement mark #4778 added (@datlechin)
- **PR #4787** (2026-11-30): chore(release): move release/0.89 to main 76fe312f8d for v0.89.0-beta.4 (@datlechin)
- **PR #4786** (2026-11-30): docs(release): the 4784 fragment fits 120 characters (@datlechin)
- **PR #4785** (2026-11-30): fix(oracle): follow a listener redirect through the connection's SSH tunnel or SOCKS proxy (@datlechin)
- **PR #4784** (2026-11-30): fix(drivers): a Stop that reaches MySQL or PostgreSQL late never skips or cancels the host's COMMIT or ROLLBACK (@datlechin)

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

## X. sync): a dismissed step-up notice for a lost reset stays dismissed, and Windows 

**RULE**:
When implementing operations in `apple/changelog.d/4765.fixed.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in TableProApp/TablePro. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `2cb1566b`: sync): a dismissed step-up notice for a lost reset stays dismissed, and Windows says to sign out when its lock refuses a reset. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `apple/changelog.d/4765.fixed.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
The ask to confirm it's you for a key reset a server restore lost came back on every sync after you dismissed it.
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `2cb1566b` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
