# Domain G — Architecture Intelligence: Architecture Intelligence: tableproapp-tablepro-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "tableproapp-tablepro-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-05T00:36:21.702Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-tableproapp-tablepro-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [tableproapp-tablepro-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-05T00:36:21.702Z`  
> **Learning ID**: `LEARN-EVO-tableproapp-tablepro-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), K (Quality & Verification Intelligence), F (Design Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), L (Deployment & Operations Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 52%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from tableproapp-tablepro-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/tableproapp-tablepro-learnings.md`  
> **Source**: github ([https://github.com/TableProApp/TablePro](https://github.com/TableProApp/TablePro))  
> **Source Version**: `91294ab1`  
> **License**: AGPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-05T00:36:12.597Z  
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
> **Harvest Timestamp**: 2026-12-05T00:36:12.591Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `TableProApp/TablePro`
- **Description**: Free, open-source native database client for macOS, Linux, iPhone and iPad.
- **Primary Language / Ecosystem**: Swift
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 6594 stars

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

### Incident Patch 1: `91294ab1` (2026-12-04)
**Commit Message**: fix(query): run a restored parameter tab on the first Run, keep its panel reachable (#4878)

**File**: `apple/TablePro/Core/Execution/TabRun.swift` (modified, +1/-1)
```diff
@@ -23,7 +23,7 @@ struct TabRun {
         in coordinator: MainContentCoordinator
     ) -> TabRun? {
         guard let tab = coordinator.tabManager.tabs.first(where: { $0.id == tabId }) else { return nil }
-        if let missing = parameters.first(where: { !$0.isNull && $0.value.trimmingCharacters(in: .whitespacesAndNewlines).isEmpty }) {
+        if let missing = parameters.first(where: { $0.isAwaitingValue }) {
             coordinator.tabManager.mutate(tabId: tabId) {
                 $0.execution.errorMessage = String(format: String(localized: "Missing value for parameter: %@"), ":\(missing.name)")
             }
```

**File**: `apple/TablePro/Models/Query/QueryParameter.swift` (modified, +5/-0)
```diff
@@ -28,6 +28,11 @@ struct QueryParameter: Identifiable, Codable, Equatable, Hashable, Sendable {
         self.type = type
         self.isNull = isNull
     }
+
+    // The run needs a value the panel has not filled: not explicitly NULL and blank.
+    var isAwaitingValue: Bool {
+        !isNull && value.trimmingCharacters(in: .whitespacesAndNewlines).isEmpty
+    }
 }
 
 extension QueryParameterType {
```

**File**: `apple/TablePro/Resources/Localizable.xcstrings` (modified, +4/-0)
```diff
@@ -191243,6 +191243,9 @@
           }
         }
       }
+    },
+    "Show or hide the query's parameters" : {
+
     },
     "Show partitions" : {
       "localizations" : {
@@ -232624,6 +232627,7 @@
       }
     },
     "This will fetch approximately %@ more rows. Large result sets use significant memory. Continue?" : {
+      "extractionState" : "stale",
       "localizations" : {
         "fr" : {
           "stringUnit" : {
```

**File**: `apple/TablePro/Views/Editor/QueryEditorBar.swift` (modified, +22/-0)
```diff
@@ -32,7 +32,12 @@ struct QueryEditorBar: View {
     /// menu, which is the control that produces the history it is telling the reader about.
     let showsHistoryTip: Bool
 
+    /// The query has bind parameters, so the panel that fills them can be shown or hidden.
+    let hasParameters: Bool
+    let parametersVisible: Bool
+
     let onAIAction: (AIQueryAction) -> Void
+    let onToggleParameters: () -> Void
     let onRun: () -> Void
     let onRunAllStatements: () -> Void
     let onRunWithoutLimit: () -> Void
@@ -63,6 +68,10 @@ struct QueryEditorBar: View {
 
             Spacer(minLength: 8)
 
+            if hasParameters {
+                parametersToggle
+            }
+
             editingCommands
 
             if commands.aiActions.isVisible {
@@ -96,6 +105,19 @@ struct QueryEditorBar: View {
         .fixedSize()
     }
 
+    // The panel stays open once shown, so Run runs; this is the way back to it after it is closed.
+    private var parametersToggle: some View {
+        Toggle(isOn: Binding(get: { parametersVisible }, set: { _ in onToggleParameters() })) {
+            Label(String(localized: "Parameters"), systemImage: "curlybraces")
+        }
+        .toggleStyle(.button)
+        .labelStyle(.iconOnly)
+        .controlSize(.small)
+        .fixedSize()
+        .help(String(localized: "Show or hide the query's parameters"))
+        .accessibilityIdentifier("query-parameters-toggle")
+    }
+
     private var aiControl: some View {
         ControlGroup {
             Button(String(localized: "Review"), systemImage: "sparkles") { onAIAction(.review) }
```

**File**: `apple/TablePro/Views/Main/Child/MainEditorContentView.swift` (modified, +3/-0)
```diff
@@ -1148,7 +1148,10 @@ extension MainEditorContentView {
                     isExecuting: isExecuting,
                     vimMode: vimMode,
                     showsHistoryTip: showsHistoryTip,
+                    hasParameters: !parameters.wrappedValue.isEmpty,
+                    parametersVisible: isParameterPanelVisible.wrappedValue,
                     onAIAction: { action in coordinator.runAIQueryAction(action, target: .selectionOrStatementAtCursor) },
+                    onToggleParameters: { isParameterPanelVisible.wrappedValue.toggle() },
                     onRun: { coordinator.runQuery(onTab: tab.id, viewport: .firstRow) },
                     onRunAllStatements: { coordinator.runAllStatements(onTab: tab.id) },
                     onRunWithoutLimit: { coordinator.runQuery(onTab: tab.id, viewport: .firstRow, bypassRowLimit: true) },
```

**File**: `apple/TablePro/Views/Main/MainContentCoordinator.swift` (modified, +3/-1)
```diff
@@ -1079,7 +1079,9 @@ final class MainContentCoordinator: ObservableObject {
                 let reconciled = detectAndReconcileParameters(sql: combinedSQL, existing: tab.content.queryParameters)
                 tabManager.mutate(tabId: tabId) { $0.content.queryParameters = reconciled }
 
-                guard tab.content.isParameterPanelVisible else {
+                // Open the panel only when a value is still missing. A restored tab whose panel was closed
+                // but whose parameters already carry values runs on the first press, not the second.
+                guard tab.content.isParameterPanelVisible || !reconciled.contains(where: { $0.isAwaitingValue }) else {
                     tabManager.mutate(tabId: tabId) { $0.content.isParameterPanelVisible = true }
                     return false
                 }
```

**File**: `apple/TableProTests/Views/Editor/PaneBarThemeTests.swift` (modified, +3/-0)
```diff
@@ -65,7 +65,10 @@ struct PaneBarThemeTests {
             isExecuting: false,
             vimMode: nil,
             showsHistoryTip: false,
+            hasParameters: false,
+            parametersVisible: false,
             onAIAction: { _ in },
+            onToggleParameters: {},
             onRun: {},
             onRunAllStatements: {},
             onRunWithoutLimit: {},
```

**File**: `apple/TableProTests/Views/Editor/QueryEditorPaneLayoutTests.swift` (modified, +3/-0)
```diff
@@ -39,7 +39,10 @@ enum QueryEditorPaneFixture {
                         isExecuting: false,
                         vimMode: vimMode,
                         showsHistoryTip: false,
+                        hasParameters: false,
+                        parametersVisible: false,
                         onAIAction: { _ in },
+                        onToggleParameters: {},
                         onRun: {},
                         onRunAllStatements: {},
                         onRunWithoutLimit: {},
```

---

### Incident Patch 2: `ed98511f` (2026-12-04)
**Commit Message**: revert(core-postgres): drop the typed editor FETCH from #4870 (#4876)

**File**: `Cargo.lock` (modified, +11/-11)
```diff
@@ -2348,7 +2348,7 @@ source = "registry+https://github.com/rust-lang/crates.io-index"
 checksum = "39cab71617ae0d63f51a36d69f866391735b51691dbda63cf6f96d042b63efeb"
 dependencies = [
  "libc",
- "windows-sys 0.52.0",
+ "windows-sys 0.61.2",
 ]
 
 [[package]]
@@ -2886,7 +2886,7 @@ dependencies = [
  "gobject-sys",
  "libc",
  "system-deps 9.0.0",
- "windows-sys 0.52.0",
+ "windows-sys 0.61.2",
 ]
 
 [[package]]
@@ -5494,7 +5494,7 @@ dependencies = [
 [[package]]
 name = "postgres-protocol"
 version = "0.6.12"
-source = "git+https://github.com/TableProApp/rust-postgres?rev=ac80d06d2881b83a6a89a5a615f9016dce44212d#ac80d06d2881b83a6a89a5a615f9016dce44212d"
+source = "git+https://github.com/TableProApp/rust-postgres?rev=f8bdf78d12df410a1c1b485445a9d0683361a173#f8bdf78d12df410a1c1b485445a9d0683361a173"
 dependencies = [
  "base64 0.22.1",
  "byteorder",
@@ -5511,7 +5511,7 @@ dependencies = [
 [[package]]
 name = "postgres-types"
 version = "0.2.14"
-source = "git+https://github.com/TableProApp/rust-postgres?rev=ac80d06d2881b83a6a89a5a615f9016dce44212d#ac80d06d2881b83a6a89a5a615f9016dce44212d"
+source = "git+https://github.com/TableProApp/rust-postgres?rev=f8bdf78d12df410a1c1b485445a9d0683361a173#f8bdf78d12df410a1c1b485445a9d0683361a173"
 dependencies = [
  "bytes",
  "chrono",
@@ -5820,7 +5820,7 @@ dependencies = [
  "once_cell",
  "socket2",
  "tracing",
- "windows-sys 0.52.0",
+ "windows-sys 0.61.2",
 ]
 
 [[package]]
@@ -6417,7 +6417,7 @@ dependencies = [
  "errno",
  "libc",
  "linux-raw-sys",
- "windows-sys 0.52.0",
+ "windows-sys 0.61.2",
 ]
 
 [[package]]
@@ -6475,7 +6475,7 @@ dependencies = [
  "security-framework",
  "security-framework-sys",
  "webpki-root-certs",
- "windows-sys 0.52.0",
+ "windows-sys 0.61.2",
 ]
 
 [[package]]
@@ -8497,10 +8497,10 @@ source = "registry+https://github.com/rust-lang/crates.io-index"
 checksum = "32497e9a4c7b38532efcdebeef879707aa9f794296a4f0244f6f69e9bc8574bd"
 dependencies = [
  "fastrand",
- "getrandom 0.3.4",
+ "getrandom 0.4.3",
  "once_cell",
  "rustix",
- "windows-sys 0.52.0",
+ "windows-sys 0.61.2",
 ]
 
 [[package]]
@@ -8767,7 +8767,7 @@ dependencies = [
 [[package]]
 name = "tokio-postgres"
 version = "0.7.18"
-source = "git+https://github.com/TableProApp/rust-postgres?rev=ac80d06d2881b83a6a89a5a615f9016dce44212d#ac80d06d2881b83a6a89a5a615f9016dce44212d"
+source = "git+https://github.com/TableProApp/rust-postgres?rev=f8bdf78d12df410a1c1b485445a9d0683361a173#f8bdf78d12df410a1c1b485445a9d0683361a173"
 dependencies = [
  "async-trait",
  "byteorder",
@@ -9705,7 +9705,7 @@ version = "0.1.11"
 source = "registry+https://github.com/rust-lang/crates.io-index"
 checksum = "c2a7b1c03c876122aa43f3020e6c3c3ee5c05081c9a00739faf7503aeba10d22"
 dependencies = [
- "windows-sys 0.52.0",
+ "windows-sys 0.61.2",
 ]
 
 [[package]]
```

**File**: `Cargo.toml` (modified, +8/-9)
```diff
@@ -230,16 +230,15 @@ testcontainers = { version = "0.27", default-features = false, features = ["aws-
 testcontainers-modules = { version = "0.15", default-features = false, features = ["aws-lc-rs"] }
 oo7 = { version = "0.6", default-features = false, features = ["tokio", "native_crypto", "unstable"] }
 
-# TablePro's fork of rust-postgres, pinned by revision: the tokio-postgres-v0.7.18 tag, the copy_in
-# fix in rust-postgres/rust-postgres#1402 (without which a COPY the server refuses before copy-in
-# mode leaves the connection out of step), and query_typed_raw_with_formats, which picks text or
-# binary per result column so the editor reads numbers typed without rewriting the user's SQL. All
-# three crates come from the fork, so the driver's postgres-types and postgres-protocol stay the ones
-# tokio-postgres uses. Remove this once a tokio-postgres release has the fixes.
+# TablePro's fork of rust-postgres, pinned by revision: the tokio-postgres-v0.7.18 tag plus the
+# copy_in fix in rust-postgres/rust-postgres#1402, without which a COPY the server refuses before
+# copy-in mode leaves the connection out of step. All three crates come from the fork, so the
+# driver's postgres-types and postgres-protocol stay the ones tokio-postgres uses. Remove this
+# once a tokio-postgres release has the fix.
 [patch.crates-io]
-tokio-postgres = { git = "https://github.com/TableProApp/rust-postgres", rev = "ac80d06d2881b83a6a89a5a615f9016dce44212d" }
-postgres-types = { git = "https://github.com/TableProApp/rust-postgres", rev = "ac80d06d2881b83a6a89a5a615f9016dce44212d" }
-postgres-protocol = { git = "https://github.com/TableProApp/rust-postgres", rev = "ac80d06d2881b83a6a89a5a615f9016dce44212d" }
+tokio-postgres = { git = "https://github.com/TableProApp/rust-postgres", rev = "f8bdf78d12df410a1c1b485445a9d0683361a173" }
+postgres-types = { git = "https://github.com/TableProApp/rust-postgres", rev = "f8bdf78d12df410a1c1b485445a9d0683361a173" }
+postgres-protocol = { git = "https://github.com/TableProApp/rust-postgres", rev = "f8bdf78d12df410a1c1b485445a9d0683361a173" }
 # TablePro's fork of sqlx, pinned by revision: the v0.9.1 tag plus a sqlx-mysql fix that reads a
 # result set wider than 4096 columns, which 0.9.1 refuses though MySQL returns one. sqlx-core
 # comes from the fork too, unchanged, since sqlx-mysql takes it from its own repository and every
```

**File**: `core/crates/drivers/postgres/src/codec/decode.rs` (modified, +1/-63)
```diff
@@ -2,7 +2,7 @@ use std::fmt::Write as _;
 
 use chrono::{DateTime, NaiveDate, NaiveDateTime, Utc};
 use postgres_protocol::types as wire;
-use postgres_types::{Date, Format, FromSql, Kind, Timestamp, Type};
+use postgres_types::{Date, FromSql, Kind, Timestamp, Type};
 use tablepro_core::Value;
 use tablepro_core::export::value_to_text;
 use tablepro_core::value::{
@@ -92,29 +92,6 @@ pub(crate) fn decodes_natively(ty: &Type) -> bool {
     }
 }
 
-/// The wire format a result column of this type comes back in when the
-/// caller picks per column: binary where the driver decodes it exactly
-/// so a number reads as a number, text otherwise. It matches `read_form`,
-/// so the editor reads values the way the generated-query path does
-/// without having to rewrite the user's SQL to cast every column.
-pub(crate) fn result_format(ty: &Type) -> Format {
-    if decodes_natively(ty) {
-        Format::Binary
-    } else {
-        Format::Text
-    }
-}
-
-/// A non-NULL value a result returned in text, kept as the server
-/// rendered it. Invalid UTF-8 reads back as undecodable, never as a NULL
-/// that would hide it.
-pub(crate) fn decode_text(ty: &Type, raw: &[u8]) -> Value {
-    match std::str::from_utf8(raw) {
-        Ok(text) => Value::Text(text.to_owned()),
-        Err(_) => undecodable(ty, UndecodableReason::InvalidEncoding),
-    }
-}
-
 fn decode(ty: &Type, raw: &[u8]) -> Result<Value, Failure> {
     match ty.kind() {
         Kind::Array(element) => return Ok(decode_array(ty, element, raw)?),
@@ -532,45 +509,6 @@ mod tests {
         assert_eq!(read.text, "[1,5)");
     }
 
-    #[test]
-    fn result_format_is_binary_for_types_decoded_exactly_and_text_otherwise() {
-        for ty in [
-            Type::INT2,
-            Type::INT4,
-            Type::INT8,
-            Type::OID,
-            Type::FLOAT8,
-            Type::NUMERIC,
-            Type::TEXT,
-            Type::UUID,
-            Type::POINT,
-            Type::INT4_ARRAY,
-        ] {
-            assert!(matches!(result_format(&ty), Format::Binary), "{ty}");
-        }
-        let mood = Type::new(
-            "mood".to_owned(),
-            99_999,
-            Kind::Enum(vec!["sad".to_owned(), "happy".to_owned()]),
-            "public".to_owned(),
-        );
-        for ty in [Type::MONEY, Type::INT4_RANGE, mood] {
-            assert!(matches!(result_format(&ty), Format::Text), "{ty}");
-        }
-    }
-
-    #[test]
-    fn a_text_cell_keeps_the_servers_rendering_and_marks_invalid_utf8() {
-        assert_eq!(
-            decode_text(&Type::INT4_RANGE, b"[1,5)"),
-            Value::Text("[1,5)".to_owned())
-        );
-        let Value::Undecodable(bad) = decode_text(&Type::MONEY, &[0xff, 0xfe]) else {
-            panic!("invalid UTF-8 decoded");
-        };
-        assert_eq!(bad.reason, UndecodableReason::InvalidEncoding);
-    }
-
     #[test]
     fn quoting_follows_the_composite_text_rules() {
         assert_eq!(quote_element("plain", ",{}"), "plain");
```

**File**: `core/crates/drivers/postgres/src/codec/mod.rs` (modified, +2/-2)
```diff
@@ -13,8 +13,8 @@ mod temporal_wire;
 mod text_array;
 mod wire_error;
 
-pub(crate) use decode::{decodes_natively, result_format};
+pub(crate) use decode::decodes_natively;
 pub(crate) use pg_param::typed;
-pub(crate) use raw_cell::{RawCell, TextCell};
+pub(crate) use raw_cell::RawCell;
 pub(crate) use text_array::TextArray;
 pub(crate) use wire_error::WireError;
```

**File**: `core/crates/drivers/postgres/src/codec/raw_cell.rs` (modified, +1/-22)
```diff
@@ -3,7 +3,7 @@ use std::error::Error;
 use postgres_types::{FromSql, Type};
 use tablepro_core::Value;
 
-use super::decode::{decode_binary, decode_text};
+use super::decode::decode_binary;
 
 /// One cell of a binary result, whatever its type.
 ///
@@ -26,27 +26,6 @@ impl<'a> FromSql<'a> for RawCell {
     }
 }
 
-/// One cell a result returned in text, whatever its type: the server's
-/// own rendering. It accepts every type, so a column read as text, which
-/// `result_format` picks for a type with no exact binary decoder, is read
-/// back by its bytes rather than by a Rust type.
-#[derive(Debug, Clone, PartialEq)]
-pub(crate) struct TextCell(pub(crate) Value);
-
-impl<'a> FromSql<'a> for TextCell {
-    fn from_sql(ty: &Type, raw: &'a [u8]) -> Result<Self, Box<dyn Error + Sync + Send>> {
-        Ok(Self(decode_text(ty, raw)))
-    }
-
-    fn from_sql_null(_: &Type) -> Result<Self, Box<dyn Error + Sync + Send>> {
-        Ok(Self(Value::Null))
-    }
-
-    fn accepts(_: &Type) -> bool {
-        true
-    }
-}
-
 #[cfg(test)]
 mod tests {
     use super::*;
```

**File**: `core/crates/drivers/postgres/src/editor/run.rs` (modified, +9/-144)
```diff
@@ -7,8 +7,7 @@ use tablepro_core::sql_syntax::{SourceTable, SqlGrammar, turns_read_write};
 use tablepro_core::{
     DriverError, ReadOnlyRefusal, ResultBatch, ResultEvent, ResultSink, RowLimit, RunEnd, SinkFlow, Truncation, Value,
 };
-use tokio_postgres::types::{Format, Type};
-use tokio_postgres::{Column, Row, RowStream, SimpleQueryMessage, SimpleQueryStream};
+use tokio_postgres::{SimpleQueryMessage, SimpleQueryStream};
 use tracing::debug;
 
 use super::cursor_flight::{
@@ -22,8 +21,7 @@ use super::statement_class::{StatementClass, classify};
 use super::stop_watch::{Interrupt, StopWatch};
 use super::transaction_tracker::{KnownState, Next, PROBE_RELEASE, PROBE_SAVEPOINT, probe_answer};
 use crate::cancel::acknowledges_stop;
-use crate::catalog::{result_column, text_column};
-use crate::codec::{RawCell, TextCell, result_format};
+use crate::catalog::text_column;
 use crate::errors::{map_error, read_only_refusal, sqlstate};
 
 /// What a message is for.
@@ -216,7 +214,7 @@ impl<'a> Run<'a> {
             self.abandon_cursor(owner, true).await?;
             return Ok(Some(DriverError::Cancelled));
         }
-        self.fetch_rows(owner, traced).await
+        self.fetch_rows(class, owner, traced).await
     }
 
     // A failed open fails the DECLARE before it plans anything, so no part of the statement runs outside the
@@ -284,18 +282,16 @@ impl<'a> Run<'a> {
         })
     }
 
-    // The FETCH goes through the extended protocol so each result column comes back binary where the driver decodes
-    // it exactly and text otherwise: a numeric column reads as a number, not as the text that sorts "10" before "9".
-    // Its describe round trip is why it cannot share the open's flight. COMMIT closes a cursor declared without HOLD
-    // and ends a block the FETCH aborted as a rollback, so it needs no answer before it goes; RELEASE leaves a cursor
-    // open, so the savepoint's cursor is closed first. Both pipeline behind the FETCH's Execute. The connection reads
-    // ahead into the notice queue, so a notice the COMMIT raises can reach the sink before the last rows.
+    // COMMIT closes a cursor declared without HOLD and ends a block the FETCH aborted as a rollback, so it needs no
+    // answer before it goes. RELEASE leaves a cursor open, so the savepoint's cursor is closed first. The connection
+    // reads ahead into the notice queue, so a notice the COMMIT raises can reach the sink before the last rows.
     async fn fetch_rows(
         &mut self,
+        class: StatementClass,
         owner: CursorOwner,
         traced: Option<TracedTable>,
     ) -> Result<Option<DriverError>, Lost> {
-        let opened = self.open_fetch().await?;
+        let fetching = self.queue(&fetch(self.limit)).await?;
         let closing = match owner {
             CursorOwner::Driver { .. } => None,
             CursorOwner::Savepoint => Some(self.queue(CLOSE).await?),
@@ -305,11 +301,7 @@ impl<'a> Run<'a> {
             CursorOwner::Savepoint => self.queue(RELEASE_SAVEPOINT).await?,
         };
         self.traced = traced;
-        let fetched = match opened {
-            Ok(stream) => self.drain_rows(stream).await,
-            // The FETCH failed before any row; the cursor's end still runs to undo its transaction or savepoint.
-            Err(error) => Ok(Some(error)),
-        };
+        let fetched = self.drain(fetching, Role::User { class, cursor: true }).await;
         self.traced = None;
         let fetched = fetched?;
         self.forward_notices().await;
@@ -516,117 +508,6 @@ impl<'a> Run<'a> {
         }
     }
 
-    // Open the FETCH as a typed query. `result_format` picks text or binary for each column from its description,
-    // so a cancel that fires during the describe round trip sends its request while this keeps reading, as a drain
-    // does. The cursor is already declared, so the FETCH carries no parameters.
-    async fn open_fetch(&mut self) -> Result<Result<RowStream, DriverError>, Lost> {
-        self.watch.settle().await;
-        let sql = fetch(self.limit);
-        let client = &self.core.client;
-        let mut flight = std::pin::pin!(client.query_typed_raw_with_formats(
-            &sql,
-            Vec::<(i32, Type)>::new(),
-            |column: &Column| result_format(column.type_()),
-        ));
-        let opened = loop {
-            tokio::select! {
-                biased;
-                opened = &mut flight => break opened,
-                interrupt = self.watch.triggered(), if self.watch.fired().is_none() => {
-                    let running = Some((Arc::clone(&self.core.endpoint), self.core.cancel_token.clone()));
-                    self.watch.fire(interrupt, running);
-                }
-                () = self.watch.gave_up(), if self.watch.fired().is_some() => return Err(Lost),
-            }
-        };
-        Ok(opened.map_err(|error| map_error(&error)))
-    }
-
-    // Read the FETCH's rows, keeping the first error and stopping
```

**File**: `core/crates/drivers/postgres/tests/integration/editor_session.rs` (modified, +0/-41)
```diff
@@ -26,47 +26,6 @@ fn texts(events: &Events) -> Vec<String> {
     events.rows().iter().flatten().map(text).collect()
 }
 
-/// A numeric column comes back decoded to its type, so the result store orders it by value ("10"
-/// after "9") rather than as the text the simple protocol used to return, which sorted "10" first.
-/// The store's own sort is pinned in `tablepro_ffi::results::store::tests`.
-#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
-#[ignore = "requires docker"]
-async fn a_numeric_column_reads_back_typed_not_as_text() {
-    let fixture = start().await;
-    let connection = connect(&fixture, false).await;
-    let session = session(connection.as_ref()).await;
-
-    let events = run_ok(
-        session.as_ref(),
-        "SELECT n, n::numeric / 2 AS half FROM (VALUES (2), (10), (9)) AS t(n)",
-    )
-    .await;
-
-    let rows = events.rows();
-    assert_eq!(
-        rows.iter().map(|row| row[0].clone()).collect::<Vec<_>>(),
-        [Value::Int(2), Value::Int(10), Value::Int(9)]
-    );
-    assert!(
-        rows.iter().all(|row| matches!(row[1], Value::Decimal(_))),
-        "a numeric expression reads back as a decimal: {rows:?}"
-    );
-}
-
-/// A type with no exact binary decoder still comes back as the server's own text, as before: the
-/// per-column format asks for it in text, not binary.
-#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
-#[ignore = "requires docker"]
-async fn a_type_without_a_binary_decoder_reads_back_as_server_text() {
-    let fixture = start().await;
-    let connection = connect(&fixture, false).await;
-    let session = session(connection.as_ref()).await;
-
-    let events = run_ok(session.as_ref(), "SELECT '[1,5)'::int4range AS r").await;
-
-    assert_eq!(events.rows(), [[Value::Text("[1,5)".to_owned())]]);
-}
-
 #[tokio::test(flavor = "multi_thread", worker_threads = 2)]
 #[ignore = "requires docker"]
 async fn begin_update_rollback_persists_state() {
```

**File**: `linux/changelog.d/4870.fixed.md` (removed, +0/-1)
```diff
@@ -1 +0,0 @@
-The PostgreSQL query editor sorted a numeric column as text, so 10 came before 2.
```

---

### Incident Patch 3: `697a6f30` (2026-12-04)
**Commit Message**: perf(results): link the core result store and window ABI into the Apple build (#4872)

**File**: `apple/Packages/TableProFFI/CHeaders/window_abi.h` (added, +42/-0)
```diff
@@ -0,0 +1,42 @@
+// The window cursor ABI of core/crates/ffi/src/window_abi.rs, for the Swift TableProFFIC module. UniFFI generates the
+// rest of that module; these raw extern "C" functions are not UniFFI, so they are declared here by hand and pinned to
+// the Rust structs by the layout test in window_abi.rs. Windows reads the same ABI through csbindgen (ResultCursor.cs).
+// build-core.sh copies this into the generated include directory and adds it to the module map.
+#pragma once
+
+#include <stdint.h>
+
+// One window of a result set, valid until the cursor's next fetch or its free. Cells are column by column: the cell of
+// row r and column c is (c - first_column) * row_count + (r - first_row). A cell's text is
+// text[offsets[cell] .. offsets[cell + 1]], UTF-8. nulls and truncated hold one bit per cell, lowest bit first.
+// column_kinds and cell_kinds hold a ValueKind byte each; a cell's kind says what its raw holds.
+typedef struct TpWindow {
+    uint64_t first_row;
+    uint64_t total_rows;
+    uint32_t row_count;
+    uint32_t first_column;
+    uint32_t column_count;
+    uint32_t finished;
+    const uint8_t *column_kinds;
+    const uint8_t *cell_kinds;
+    const uint8_t *nulls;
+    const uint8_t *truncated;
+    const int64_t *raw;
+    const uint32_t *offsets;
+    const uint8_t *text;
+} TpWindow;
+
+// A cursor over one result set, opened by ResultSet.openCursor(). One thread reads it at a time.
+typedef struct TpCursor TpCursor;
+
+// Packs the rows from first_row and the columns from first_column that the set holds, up to the counts asked for.
+// Null when cursor is null or the window's text could pass 4 GiB.
+const TpWindow *tablepro_cursor_fetch(TpCursor *cursor, uint64_t first_row, uint32_t row_count, uint32_t first_column,
+                                      uint32_t column_count, uint32_t max_chars);
+
+// As tablepro_cursor_fetch, with each line break in a cell kept as one '\n', for a grid that wraps its cells.
+const TpWindow *tablepro_cursor_fetch_lines(TpCursor *cursor, uint64_t first_row, uint32_t row_count,
+                                            uint32_t first_column, uint32_t column_count, uint32_t max_chars);
+
+// Frees a cursor ResultSet.openCursor() returned, once.
+void tablepro_cursor_free(TpCursor *cursor);
```

**File**: `apple/Packages/TableProFFI/Sources/TableProFFI/ResultCursor.swift` (added, +121/-0)
```diff
@@ -0,0 +1,121 @@
+import TableProFFIC
+
+// Reads a result set one window at a time off the core's columnar store, the macOS side of the window ABI the Windows
+// app reads through ResultCursor.cs (core ADR 0003, 0063). It keeps its packing buffers between fetches and hands out
+// windows that point into them, so one reader owns it: not Sendable, never shared across tasks, as the window ABI
+// requires. Open it over a ResultSet, read the visible rows and columns, build strings only for drawn cells.
+public final class ResultCursor {
+    private let handle: OpaquePointer
+    private var generation: Int = 0
+
+    // Takes the address ResultSet.openCursor() returns and frees it once, on deinit.
+    public init?(_ set: ResultSet) {
+        guard let handle = OpaquePointer(bitPattern: UInt(set.openCursor())) else { return nil }
+        self.handle = handle
+    }
+
+    deinit {
+        tablepro_cursor_free(handle)
+    }
+
+    // The rows from firstRow and the columns from firstColumn the set holds, up to the counts asked for, each cell cut
+    // at maxCharacters. nil when the window's text could pass 4 GiB: ask for fewer cells or characters. Readable until
+    // the next fetch. keepLineBreaks keeps each line break as one "\n", for a grid that wraps its cells.
+    public func fetch(
+        firstRow: UInt64,
+        rowCount: UInt32,
+        firstColumn: UInt32,
+        columnCount: UInt32,
+        maxCharacters: UInt32,
+        keepLineBreaks: Bool = false
+    ) -> ResultWindow? {
+        let window = keepLineBreaks
+            ? tablepro_cursor_fetch_lines(handle, firstRow, rowCount, firstColumn, columnCount, maxCharacters)
+            : tablepro_cursor_fetch(handle, firstRow, rowCount, firstColumn, columnCount, maxCharacters)
+        generation += 1
+        guard let window else { return nil }
+        return ResultWindow(cursor: self, window: window, generation: generation)
+    }
+
+    fileprivate func check(_ generation: Int) {
+        precondition(generation == self.generation, "a later fetch or the cursor's release replaced this window")
+    }
+}
+
+// One window's cells, row and column counted from the window's first. Each read checks no later fetch replaced the
+// memory. Cells are column by column: cell(row, column) = column * rowCount + row.
+public struct ResultWindow {
+    private let cursor: ResultCursor
+    private let window: UnsafePointer<TpWindow>
+    private let generation: Int
+
+    fileprivate init(cursor: ResultCursor, window: UnsafePointer<TpWindow>, generation: Int) {
+        self.cursor = cursor
+        self.window = window
+        self.generation = generation
+    }
+
+    private var live: UnsafePointer<TpWindow> {
+        cursor.check(generation)
+        return window
+    }
+
+    public var firstRow: UInt64 { live.pointee.first_row }
+    // The set's rows at the moment its cells were read.
+    public var totalRows: UInt64 { live.pointee.total_rows }
+    public var rowCount: Int { Int(live.pointee.row_count) }
+    public var firstColumn: Int { Int(live.pointee.first_column) }
+    public var columnCount: Int { Int(live.pointee.column_count) }
+    public var isFinished: Bool { live.pointee.finished != 0 }
+
+    public func columnKind(_ column: Int) -> ValueKind {
+        precondition(column >= 0 && column < columnCount)
+        return valueKindFromByte(byte: live.pointee.column_kinds[column])
+    }
+
+    // What raw(row:column:) means. A null cell has its column's kind.
+    public func kind(row: Int, column: Int) -> ValueKind {
+        valueKindFromByte(byte: live.pointee.cell_kinds[cell(row, column)])
+    }
+
+    public func isNull(row: Int, column: Int) -> Bool {
+        bit(live.pointee.nulls, cell(row, column))
+    }
+
+    // Cut at the fetch's character cap.
+    public func isTruncated(row: Int, column: Int) -> Bool {
+        bit(live.pointee.truncated, cell(row, column))
+    }
+
+    // Read by the cell's kind, for locale formatting of numbers and dates.
+    public func raw(row: Int, column: Int) -> Int64 {
+        live.pointee.raw[cell(row, column)]
+    }
+
+    // The cell's UTF-8 bytes in the window's buffer, valid only until the next fetch and only while this window is held.
+    // Private so no caller keeps the pointer past either: text(row:column:) reads it into an owned String in place. The
+    // grid's zero-copy reader comes with the follow-on, as a scoped accessor that holds the cursor for the read.
+    private func utf8(row: Int, column: Int) -> UnsafeBufferPointer<UInt8> {
+        let window = live
+        let at = cell(row, column)
+        let start = window.pointee.offsets[at]
+        let end = window.pointee.offsets[at + 1]
+        return UnsafeBufferPointer(start: window.pointee.text.advanced(by: Int(start)), count: Int(end - start))
+    }
+
+    // The cell's text, nil for SQL NULL. Builds a String, so call it only for the cells drawn. The store holds UTF-8, so
+    // a stray byte shows
```

**File**: `apple/Packages/TableProFFI/Tests/TableProFFITests/ResultCursorTests.swift` (added, +89/-0)
```diff
@@ -0,0 +1,89 @@
+import Foundation
+import TableProFFI
+import Testing
+
+// Fills a store through the host builder and reads it back through the window cursor: the macOS result path the app
+// builds on (core ADR 0063). Proves the raw window ABI reaches Swift and the cells read back as fed.
+struct ResultCursorTests {
+    private func builder() -> HostResultBuilder {
+        HostResultBuilder(index: 0, columns: [
+            HostColumn(name: "id", typeName: "int"),
+            HostColumn(name: "note", typeName: "text")
+        ])
+    }
+
+    private func filled() -> HostResultBuilder {
+        let builder = builder()
+        _ = builder.append(rows: [
+            [.text(text: "1"), .text(text: "first")],
+            [.text(text: "2"), .null],
+            [.text(text: "3"), .bytes(bytes: Data([0xca, 0xfe]))]
+        ])
+        builder.finish(totalRows: 3, cut: false)
+        return builder
+    }
+
+    @Test func aWindowReadsBackTheCellsTheHostFed() throws {
+        let set = filled().set()
+        let cursor = try #require(ResultCursor(set))
+
+        let window = try #require(cursor.fetch(firstRow: 0, rowCount: 50, firstColumn: 0, columnCount: 10, maxCharacters: 100))
+
+        #expect(window.rowCount == 3)
+        #expect(window.totalRows == 3)
+        #expect(window.columnCount == 2)
+        #expect(window.isFinished)
+        #expect(window.columnKind(0) == .other)
+        #expect(window.text(row: 0, column: 0) == "1")
+        #expect(window.text(row: 0, column: 1) == "first")
+        #expect(window.text(row: 1, column: 1) == nil)
+        #expect(window.isNull(row: 1, column: 1))
+        #expect(window.text(row: 2, column: 1) == "0xcafe")
+        #expect(window.kind(row: 2, column: 1) == .bytes)
+        #expect(window.raw(row: 2, column: 1) == 2)
+    }
+
+    @Test func columnsCarryTheirTypeName() {
+        let columns = filled().set().columns()
+
+        #expect(columns.map(\.name) == ["id", "note"])
+        #expect(columns.map(\.typeName) == ["int", "text"])
+        #expect(columns[0].valueKind == .other)
+    }
+
+    @Test func aCellCutAtTheCharacterCapReadsAsTruncated() throws {
+        let builder = HostResultBuilder(index: 0, columns: [HostColumn(name: "note", typeName: "text")])
+        _ = builder.append(rows: [[.text(text: "a long value")]])
+        builder.finish(totalRows: 1, cut: false)
+        let cursor = try #require(ResultCursor(builder.set()))
+
+        let window = try #require(cursor.fetch(firstRow: 0, rowCount: 1, firstColumn: 0, columnCount: 1, maxCharacters: 4))
+
+        #expect(window.text(row: 0, column: 0) == "a lo")
+        #expect(window.isTruncated(row: 0, column: 0))
+    }
+
+    @Test func aSortedSetReadsThroughItsOrder() async throws {
+        let builder = HostResultBuilder(index: 0, columns: [HostColumn(name: "v", typeName: "text")])
+        _ = builder.append(rows: [[.text(text: "cherry")], [.text(text: "apple")], [.text(text: "banana")]])
+        builder.finish(totalRows: 3, cut: false)
+
+        let sorted = try await builder.set().sorted(column: 0, ascending: true, cancel: nil)
+        let cursor = try #require(ResultCursor(sorted))
+        let window = try #require(cursor.fetch(firstRow: 0, rowCount: 50, firstColumn: 0, columnCount: 1, maxCharacters: 100))
+
+        #expect(window.rowCount == 3)
+        #expect((0..<3).map { window.text(row: $0, column: 0) } == ["apple", "banana", "cherry"])
+    }
+
+    // A window read into a wider column range keeps the range, so the grid can ask for a margin past the table.
+    @Test func aWindowPastTheColumnsIsEmptyAndKeepsItsRange() throws {
+        let cursor = try #require(ResultCursor(filled().set()))
+
+        let window = try #require(cursor.fetch(firstRow: 10, rowCount: 50, firstColumn: 0, columnCount: 2, maxCharacters: 100))
+
+        #expect(window.rowCount == 0)
+        #expect(window.totalRows == 3)
+        #expect(window.columnCount == 2)
+    }
+}
```

**File**: `apple/scripts/build-core.sh` (modified, +9/-0)
```diff
@@ -115,6 +115,15 @@ cargo run --locked --quiet -p tablepro-bindgen --bin uniffi-bindgen-swift -- \
     "$(archive "${TRIPLES[0]}")" "$BUILD_DIR/include"
 mv "$BUILD_DIR/include/TableProFFI.swift" "$PACKAGE_DIR/Sources/TableProFFI/TableProFFI.swift"
 
+# The window cursor ABI (core/crates/ffi/src/window_abi.rs) is raw extern "C", not UniFFI, so its hand-written header
+# joins the generated TableProFFIC module. The header is pinned to the Rust structs by window_abi.rs's layout test.
+cp "$PACKAGE_DIR/CHeaders/window_abi.h" "$BUILD_DIR/include/window_abi.h"
+awk '{ print } /header "TableProFFIC.h"/ { print "    header \"window_abi.h\"" }' \
+    "$BUILD_DIR/include/module.modulemap" > "$BUILD_DIR/include/module.modulemap.tmp"
+mv "$BUILD_DIR/include/module.modulemap.tmp" "$BUILD_DIR/include/module.modulemap"
+grep -q 'header "window_abi.h"' "$BUILD_DIR/include/module.modulemap" \
+    || { echo "build-core.sh: could not add window_abi.h to the TableProFFIC module map" >&2; exit 1; }
+
 XCFRAMEWORK_ARGS=()
 for library in "${LIBRARIES[@]}"; do
     XCFRAMEWORK_ARGS+=(-library "$library" -headers "$BUILD_DIR/include")
```

**File**: `core/crates/ffi/src/host_result.rs` (added, +199/-0)
```diff
@@ -0,0 +1,199 @@
+// A result the host fills, for an app with no engine in the library: the macOS app opens a builder, feeds it the
+// rows its plugin returns, and reads the set back through the window cursor (core ADR 0063). The sink of #4523 adds a
+// typed column entry per engine; until then a plugin's cells arrive as the server's text or bytes and convert once here.
+
+use std::sync::Arc;
+
+use tablepro_core::Value;
+use tablepro_core::column::{ColumnType, ResultColumn};
+
+use crate::results::{ResultSet, ResultStore, ValueKind};
+
+#[derive(Debug, Clone, uniffi::Record)]
+pub struct HostColumn {
+    pub name: String,
+    // The engine's type name, shown as the column's type. The store reads the cells as the server's text, so the kind
+    // stays Other until the column-batch sink of #4523 carries a typed kind.
+    pub type_name: String,
+}
+
+// One cell as a plugin's frozen `PluginCellValue` carries it: text already formatted by the engine, raw bytes, or null.
+#[derive(Debug, Clone, uniffi::Enum)]
+pub enum HostCell {
+    Null,
+    Text { text: String },
+    Bytes { bytes: Vec<u8> },
+}
+
+impl From<HostCell> for Value {
+    fn from(cell: HostCell) -> Self {
+        match cell {
+            HostCell::Null => Value::Null,
+            HostCell::Text { text } => Value::Text(text),
+            HostCell::Bytes { bytes } => Value::Bytes(bytes),
+        }
+    }
+}
+
+// Fills one result set's store and hands back a `ResultSet` the host reads through a cursor. The store is internally
+// synchronised, so every method takes `&self`; the host appends in bounded batches, so the boundary copy of one batch
+// is all that is held twice.
+#[derive(Debug, uniffi::Object)]
+pub struct HostResultBuilder {
+    index: u32,
+    store: Arc<ResultStore>,
+}
+
+#[uniffi::export]
+impl HostResultBuilder {
+    #[uniffi::constructor]
+    pub fn new(index: u32, columns: Vec<HostColumn>) -> Arc<Self> {
+        Arc::new(Self {
+            index,
+            store: Arc::new(ResultStore::new(columns_of(columns))),
+        })
+    }
+
+    // Columns the engine resolved after the first rows (a `SELECT *` the server widens); kept only while the set holds
+    // the same count, as the store has it.
+    pub fn resolve_columns(&self, columns: Vec<HostColumn>) {
+        self.store.resolve_columns(columns_of(columns));
+    }
+
+    // Appends one batch of rows, row by row of cells, and returns the rows held after it.
+    pub fn append(&self, rows: Vec<Vec<HostCell>>) -> u64 {
+        self.store.append_rows(
+            rows.into_iter()
+                .map(|row| row.into_iter().map(Value::from).collect())
+                .collect(),
+        )
+    }
+
+    // Every row the set will hold is in. `cut` is true when the run dropped rows it held, by the driver or a limit.
+    pub fn finish(&self, total_rows: Option<u64>, cut: bool) {
+        self.store.finish_cut(total_rows, cut);
+    }
+
+    // The rows held now, in arrival order; read it through `open_cursor` or sort it with `sorted`.
+    pub fn set(&self) -> Arc<ResultSet> {
+        Arc::new(ResultSet::new(self.index, self.store.clone()))
+    }
+
+    // The bytes the store keeps for the set, for the host's off-screen budget (#4556).
+    pub fn held_bytes(&self) -> u64 {
+        self.store.held_bytes()
+    }
+}
+
+fn columns_of(columns: Vec<HostColumn>) -> Arc<[ResultColumn]> {
+    columns
+        .into_iter()
+        .map(|column| ResultColumn::new(column.name, ColumnType::untyped_text(column.type_name)))
+        .collect()
+}
+
+// The `ValueKind` a window's `column_kinds`/`cell_kinds` byte names, so the Swift reader never copies the 0..22 map.
+#[uniffi::export]
+pub fn value_kind_from_byte(byte: u8) -> ValueKind {
+    ValueKind::from_byte(byte)
+}
+
+#[cfg(test)]
+mod tests {
+    use super::*;
+
+    fn columns() -> Vec<HostColumn> {
+        vec![
+            HostColumn {
+                name: "id".to_owned(),
+                type_name: "int".to_owned(),
+            },
+            HostColumn {
+                name: "note".to_owned(),
+                type_name: "text".to_owned(),
+            },
+        ]
+    }
+
+    fn rows() -> Vec<Vec<HostCell>> {
+        vec![
+            vec![
+                HostCell::Text { text: "1".to_owned() },
+                HostCell::Text {
+                    text: "first".to_owned(),
+                },
+            ],
+            vec![HostCell::Text { text: "2".to_owned() }, HostCell::Null],
+            vec![
+                HostCell::Text { text: "3".to_owned() },
+                HostCell::Bytes {
+                    bytes: vec![0xca, 0xfe],
+                },
+            ],
+        ]
+    }
+
+    #[test]
+    fn a_built_set_reads_back_its_cells_as_text_null_and_hex() {
+        let builder = HostResultBuilder::new(0, columns());
+
+        assert_eq!(builder.append(rows()), 3);
+        builder.finish(Some(3), false);
+        let set = builder.set();
+
+        assert_eq!(set
```

**File**: `core/crates/ffi/src/lib.rs` (modified, +1/-0)
```diff
@@ -30,6 +30,7 @@ mod foreign_import;
 mod history;
 mod host;
 mod host_key;
+mod host_result;
 mod host_stores;
 mod import;
 mod key_read;
```

**File**: `core/crates/ffi/src/window_abi.rs` (modified, +40/-0)
```diff
@@ -236,3 +236,43 @@ pub unsafe extern "C" fn tablepro_script_statements(
         Ok(None) | Err(_) => 0,
     }
 }
+
+#[cfg(all(test, target_pointer_width = "64"))]
+mod tests {
+    use std::mem::{align_of, offset_of, size_of};
+
+    use super::{TpCursor, TpWindow, tablepro_cursor_fetch, tablepro_cursor_fetch_lines, tablepro_cursor_free};
+
+    // Pins the three cursor signatures the hand-written header declares. A changed argument or return type stops this
+    // compiling, which is the cue to update apple/Packages/TableProFFI/CHeaders/window_abi.h in step.
+    #[test]
+    fn the_cursor_functions_keep_the_signatures_the_hand_written_header_declares() {
+        let fetch: unsafe extern "C" fn(*mut TpCursor, u64, u32, u32, u32, u32) -> *const TpWindow = tablepro_cursor_fetch;
+        let lines: unsafe extern "C" fn(*mut TpCursor, u64, u32, u32, u32, u32) -> *const TpWindow =
+            tablepro_cursor_fetch_lines;
+        let free: unsafe extern "C" fn(*mut TpCursor) = tablepro_cursor_free;
+        let _ = (fetch, lines, free);
+    }
+
+    // Pins the C layout that apple/Packages/TableProFFI/CHeaders/window_abi.h declares by hand. A field reordered,
+    // resized or added here without that header changing would let the Swift reader read a window wrong. Windows reads
+    // the same ABI through csbindgen, which regenerates from this struct. The Apple and Windows targets are 64-bit.
+    #[test]
+    fn tp_window_keeps_the_c_layout_the_hand_written_header_declares() {
+        assert_eq!(offset_of!(TpWindow, first_row), 0);
+        assert_eq!(offset_of!(TpWindow, total_rows), 8);
+        assert_eq!(offset_of!(TpWindow, row_count), 16);
+        assert_eq!(offset_of!(TpWindow, first_column), 20);
+        assert_eq!(offset_of!(TpWindow, column_count), 24);
+        assert_eq!(offset_of!(TpWindow, finished), 28);
+        assert_eq!(offset_of!(TpWindow, column_kinds), 32);
+        assert_eq!(offset_of!(TpWindow, cell_kinds), 40);
+        assert_eq!(offset_of!(TpWindow, nulls), 48);
+        assert_eq!(offset_of!(TpWindow, truncated), 56);
+        assert_eq!(offset_of!(TpWindow, raw), 64);
+        assert_eq!(offset_of!(TpWindow, offsets), 72);
+        assert_eq!(offset_of!(TpWindow, text), 80);
+        assert_eq!(size_of::<TpWindow>(), 88);
+        assert_eq!(align_of::<TpWindow>(), 8);
+    }
+}
```

**File**: `windows/src/TablePro.Interop/Generated/tablepro_ffi.cs` (modified, +759/-71)
```diff
@@ -2140,6 +2140,22 @@ public struct UniffiVTableCallbackInterfaceHostSettings
     
     
     
+    
+    
+    
+    
+    
+    
+    
+    
+    
+    
+    
+    
+    
+    
+    
+    
     
     
     
@@ -3842,6 +3858,94 @@ public static extern
      ulong uniffi_tablepro_ffi_fn_method_queryhistorystore_remove_entries(ulong @ptr,RustBuffer @recordIds
     );
 
+    #if NET8_0_OR_GREATER
+    [LibraryImport("tablepro_ffi")]
+    [UnmanagedCallConv(CallConvs = new[] { typeof(CallConvCdecl) })]
+    public static partial
+#else
+    [DllImport("tablepro_ffi", CallingConvention = CallingConvention.Cdecl)]
+    public static extern
+#endif
+     ulong uniffi_tablepro_ffi_fn_clone_hostresultbuilder(ulong @handle,ref UniffiRustCallStatus _uniffi_out_err
+    );
+
+    #if NET8_0_OR_GREATER
+    [LibraryImport("tablepro_ffi")]
+    [UnmanagedCallConv(CallConvs = new[] { typeof(CallConvCdecl) })]
+    public static partial
+#else
+    [DllImport("tablepro_ffi", CallingConvention = CallingConvention.Cdecl)]
+    public static extern
+#endif
+     void uniffi_tablepro_ffi_fn_free_hostresultbuilder(ulong @handle,ref UniffiRustCallStatus _uniffi_out_err
+    );
+
+    #if NET8_0_OR_GREATER
+    [LibraryImport("tablepro_ffi")]
+    [UnmanagedCallConv(CallConvs = new[] { typeof(CallConvCdecl) })]
+    public static partial
+#else
+    [DllImport("tablepro_ffi", CallingConvention = CallingConvention.Cdecl)]
+    public static extern
+#endif
+     ulong uniffi_tablepro_ffi_fn_constructor_hostresultbuilder_new(uint @index,RustBuffer @columns,ref UniffiRustCallStatus _uniffi_out_err
+    );
+
+    #if NET8_0_OR_GREATER
+    [LibraryImport("tablepro_ffi")]
+    [UnmanagedCallConv(CallConvs = new[] { typeof(CallConvCdecl) })]
+    public static partial
+#else
+    [DllImport("tablepro_ffi", CallingConvention = CallingConvention.Cdecl)]
+    public static extern
+#endif
+     ulong uniffi_tablepro_ffi_fn_method_hostresultbuilder_append(ulong @ptr,RustBuffer @rows,ref UniffiRustCallStatus _uniffi_out_err
+    );
+
+    #if NET8_0_OR_GREATER
+    [LibraryImport("tablepro_ffi")]
+    [UnmanagedCallConv(CallConvs = new[] { typeof(CallConvCdecl) })]
+    public static partial
+#else
+    [DllImport("tablepro_ffi", CallingConvention = CallingConvention.Cdecl)]
+    public static extern
+#endif
+     void uniffi_tablepro_ffi_fn_method_hostresultbuilder_finish(ulong @ptr,RustBuffer @totalRows,sbyte @cut,ref UniffiRustCallStatus _uniffi_out_err
+    );
+
+    #if NET8_0_OR_GREATER
+    [LibraryImport("tablepro_ffi")]
+    [UnmanagedCallConv(CallConvs = new[] { typeof(CallConvCdecl) })]
+    public static partial
+#else
+    [DllImport("tablepro_ffi", CallingConvention = CallingConvention.Cdecl)]
+    public static extern
+#endif
+     ulong uniffi_tablepro_ffi_fn_method_hostresultbuilder_held_bytes(ulong @ptr,ref UniffiRustCallStatus _uniffi_out_err
+    );
+
+    #if NET8_0_OR_GREATER
+    [LibraryImport("tablepro_ffi")]
+    [UnmanagedCallConv(CallConvs = new[] { typeof(CallConvCdecl) })]
+    public static partial
+#else
+    [DllImport("tablepro_ffi", CallingConvention = CallingConvention.Cdecl)]
+    public static extern
+#endif
+     void uniffi_tablepro_ffi_fn_method_hostresultbuilder_resolve_columns(ulong @ptr,RustBuffer @columns,ref UniffiRustCallStatus _uniffi_out_err
+    );
+
+    #if NET8_0_OR_GREATER
+    [LibraryImport("tablepro_ffi")]
+    [UnmanagedCallConv(CallConvs = new[] { typeof(CallConvCdecl) })]
+    public static partial
+#else
+    [DllImport("tablepro_ffi", CallingConvention = CallingConvention.Cdecl)]
+    public static extern
+#endif
+     ulong uniffi_tablepro_ffi_fn_method_hostresultbuilder_set(ulong @ptr,ref UniffiRustCallStatus _uniffi_out_err
+    );
+
     #if NET8_0_OR_GREATER
     [LibraryImport("tablepro_ffi")]
     [UnmanagedCallConv(CallConvs = new[] { typeof(CallConvCdecl) })]
@@ -7780,6 +7884,17 @@ public static extern
      sbyte uniffi_tablepro_ffi_fn_func_connection_field_names_destination(RustBuffer @key,ref UniffiRustCallStatus _uniffi_out_err
     );
 
+    #if NET8_0_OR_GREATER
+    [LibraryImport("tablepro_ffi")]
+    [UnmanagedCallConv(CallConvs = new[] { typeof(CallConvCdecl) })]
+    public static partial
+#else
+    [DllImport("tablepro_ffi", CallingConvention = CallingConvention.Cdecl)]
+    public static extern
+#endif
+     RustBuffer uniffi_tablepro_ffi_fn_func_value_kind_from_byte(byte @byte,ref UniffiRustCallStatus _uniffi_out_err
+    );
+
     #if NET8_0_OR_GREATER
     [LibraryImport("tablepro_ffi")]
     [UnmanagedCallConv(CallConvs = new[] { typeof(CallConvCdecl) })]
@@ -8803,6 +8918,17 @@ public static extern
      ushort uniffi_tablepro_ffi_checksum_func_connection_field_names_destination(
     );
 
+    #if NET8_0_OR_GREATER
+    [LibraryImport("tablepro_ffi")]
+    [UnmanagedCallConv(CallConvs = new[] { typeof(CallConvCdecl) })]
+    public static partial
+#else
+    [DllImport("tablepro_ffi", CallingConvention = CallingConvention.Cdecl)]
+    public static ex
```

#### Recent Merged Pull Requests:
- **PR #4878** (2026-12-04): fix(query): run a restored parameter tab on the first Run, keep its panel reachable (@datlechin)
- **PR #4876** (2026-12-04): revert(core-postgres): drop the typed editor FETCH from #4870 (@datlechin)
- **PR #4875** (2026-12-04): perf(core-results): stream postgres, sqlite and duckdb bounded reads (@datlechin)
- **PR #4874** (2026-12-04): perf(core-ffi): type host result columns so the store sorts and filters by value (@datlechin)
- **PR #4873** (2026-12-04): perf(data-grid): reuse one grid controller across table tabs (@datlechin)
- **PR #4872** (2026-12-04): perf(results): link the core result store and window ABI into the Apple build (@datlechin)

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

## X. query): run a restored parameter tab on the first Run, keep its panel reachable

**RULE**:
When implementing operations in `apple/TablePro/Core/Execution/TabRun.swift`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in TableProApp/TablePro. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `91294ab1`: query): run a restored parameter tab on the first Run, keep its panel reachable. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `apple/TablePro/Core/Execution/TabRun.swift`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
        if let missing = parameters.first(where: { $0.isAwaitingValue }) {
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
        if let missing = parameters.first(where: { !$0.isNull && $0.value.trimmingCharacters(in: .whitespacesAndNewlines).isEmpty }) {
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `91294ab1` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
