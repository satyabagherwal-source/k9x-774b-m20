# Domain I — Content & Information Intelligence: Content & Information Intelligence: authzed-spicedb-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "authzed-spicedb-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-03T05:04:23.485Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-authzed-spicedb-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [authzed-spicedb-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-03T05:04:23.485Z`  
> **Learning ID**: `LEARN-EVO-authzed-spicedb-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain I (Content & Information Intelligence)
- **Secondary Corroborating Domains**: A (Human & Need Intelligence), H (Technical Construction Intelligence), G (Architecture Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 56%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from authzed-spicedb-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/authzed-spicedb-learnings.md`  
> **Source**: github ([https://github.com/authzed/spicedb](https://github.com/authzed/spicedb))  
> **Source Version**: `69c91998`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-03T05:03:48.179Z  
> **Learning ID**: `learn-github-authzed-spicedb`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): authzed/spicedb

> **Canonical Artifact**: `07_PROJECT_LEARNING/authzed-spicedb-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/authzed/spicedb](https://github.com/authzed/spicedb))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-03T05:03:48.174Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `authzed/spicedb`
- **Description**: Open Source, Google Zanzibar-inspired database for scalably storing and querying fine-grained authorization data
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md, Dockerfile
- **Stars / Engagement**: 7260 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: go.mod, README.md, Dockerfile.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `e2e/util.go`
```
package e2e

import (
	"io"
	"testing"
)

// TLogger wraps a testing.TB and makes it conform to io.Writer
type TLogger struct {
	testing.TB
}

// Write satisfied io.Writer
func (t *TLogger) Write(p []byte) (int, error) {
	t.Helper()
	t.Log(string(p))
	return len(p), nil
}

// NewTLog returns a TLogger
func NewTLog(t testing.TB) io.Writer {
	t.Helper()
	return &TLogger{TB: t}
}

```

### Core Architecture Module: `internal/checkbaseline/engine.go`
```
package checkbaseline

import (
	"context"
	"fmt"
	"runtime"
	"slices"
	"time"

	"github.com/authzed/spicedb/internal/caveats"
	"github.com/authzed/spicedb/internal/dispatch"
	dispatchgraph "github.com/authzed/spicedb/internal/dispatch/graph"
	"github.com/authzed/spicedb/internal/graph/computed"
	"github.com/authzed/spicedb/pkg/cache"
	caveattypes "github.com/authzed/spicedb/pkg/caveats/types"
	"github.com/authzed/spicedb/pkg/datalayer"
	"github.com/authzed/spicedb/pkg/datastore"
	v1 "github.com/authzed/spicedb/pkg/proto/dispatch/v1"
	"github.com/authzed/spicedb/pkg/query"
	"github.com/authzed/spicedb/pkg/schema/v2"
	"github.com/authzed/spicedb/pkg/tuple"
)

type Engine interface {
	Name() string
	Preparation() Sample
	Check(context.Context, Case) (Decision, error)
	Close() error
}

var (
	_ Engine = (*classicEngine)(nil)
	_ Engine = (*plannerEngine)(nil)
)

type classicEngine struct {
	prepared   Sample
	dl         datalayer.DataLayer
	revision   datastore.RevisionWithSchemaHash
	dispatcher dispatch.Dispatcher
	policy     Policy
}

func (e *classicEngine) Preparation() Sample { return e.prepared }
func (*classicEngine) Name() string          { return "classic" }
func (e *classicEngine) Close() error        { return e.dispatcher.Close() }
func (e *classicEngine) Check(ctx context.Context, c Case) (Decision, error) {
	q := c.Query
	result, _, err := computed.ComputeCheck(datalayer.ContextWithDataLayer(ctx, e.dl), e.dispatcher, caveattypes.Default.TypeSet, computed.CheckParameters{
		ResourceType: tuple.RelationReference{ObjectType: q.ResourceType, Relation: q.Permission}, Subject: tuple.ObjectAndRelation{ObjectType: q.SubjectType, ObjectID: q.SubjectID, Relation: q.SubjectRelation}, CaveatContext: c.Context, AtRevision: e.revision.Revision, MaximumDepth: c.ClassicDepth, SchemaHash: datalayer.SchemaHash(e.revision.SchemaHash), DebugOption: computed.NoDebugging,
	}, q.ResourceID, e.policy.ClassicChunkSize)
	if err != nil {
		return Decision{Outcome: Error, ErrorClass: err.Error()}, err
	}
	d := Decision{Outcome: Deny}
	switch result.Membership {
	case v1.ResourceCheckResult_MEMBER:
		d.Outcome = Allow
	case v1.ResourceCheckResult_CAVEATED_MEMBER:
		d.Outcome = Conditional
		d.MissingContext = slices.Sorted(slices.Values(result.MissingExprFields))
	}
	return d, nil
}

type plannerEngine struct {
	prepared Sample
	dl       datalayer.DataLayer
	revision datastore.RevisionWithSchemaHash
	plans    map[string]query.Iterator
}

func (e *plannerEngine) Preparation() Sample { return e.prepared }
func (*plannerEngine) Name() string          { return "qp" }
func (*plannerEngine) Close() error          { return nil }
func (e *plannerEngine) Check(ctx context.Context, c Case) (Decision, error) {
	q := c.Query
	reader := e.dl.SnapshotReader(e.revision.Revision, datalayer.SchemaHash(e.revision.SchemaHash))
	runner := caveats.NewCaveatRunner(caveattypes.Default.TypeSet)
	qctx := query.NewLocalContext(ctx, query.WithRevisionedReader(reader), query.WithCaveatRunner(runner), query.WithCaveatContext(c.Context), query.WithMaxRecursionDepth(c.QPDepth), query.WithCheckExecution(query.CheckExecutionOptions{TargetedRecursion: true, BaseFirstExclusion: true, StrictSubjectMatching: true, ExhaustiveIntersectionArrows: true, StopAfterDirectMatch: true, CoalesceDirectWildcards: true, UnfilteredSingleTypeReads: true, BroadSingleUsersetReads: true}))
	it := e.plans[q.ResourceType+"#"+q.Permission]
	path, err := qctx.Check(it, query.NewObject(q.ResourceType, q.ResourceID), query.ObjectAndRelation{ObjectType: q.SubjectType, ObjectID: q.SubjectID, Relation: q.SubjectRelation})
	if err != nil {
		return Decision{Outcome: Error, ErrorClass: err.Error()}, err
	}
	if path == nil {
		return Decision{Outcome: Deny}, nil
	}
	if path.Caveat == nil {
		return Decision{Outcome: Allow}, nil
	}
	sr, err := reader.ReadSchema(ctx)
	if err != nil {
		return Decision{}, err
	}
	res, err := runner.RunCaveatExpression(ctx, path.Caveat, c.Context, sr, caveats.RunCaveatExpressionNoDebugging)
	if err != nil {
		return Decision{}, err
	}
	if res.IsPartial() {
		missing, err := res.MissingVarNames()
		slices.Sort(missing)
		return Decision{Outcome: Conditional, MissingContext: missing}, err
	}
	if res.Value() {
		return Decision{Outcome: Allow}, nil
	}
	return Decision{Outcome: Deny}, nil
}

func PrepareEngines(ctx context.Context, dl datalayer.DataLayer, rev datastore.RevisionWithSchemaHash, s *schema.Schema, cases []Case, p Policy) ([]Engine, error) {
	var before, after runtime.MemStats
	runtime.ReadMemStats(&before)
	start := time.Now()
	params := dispatchgraph.DispatcherParameters{
		ConcurrencyLimits:      dispatchgraph.SharedConcurrencyLimits(p.ClassicConcurrency),
		DispatchChunkSize:      p.ClassicChunkSize,
		TypeSet:                caveattypes.Default.TypeSet,
		RelationshipChunkCache: cache.NoopCache[cache.StringKey, any](),
	}
	d, err := dispatchgraph.NewLocalOnlyDispatcher(params)
	if err != nil {
		return nil, err
	}
	classicNS := time.Since(start).Nanoseconds()
	runtime.ReadMemStats(&after)
	classicPrep := Sample{NSPerOp: float64(classicNS), BytesPerOp: float64(after.TotalAlloc - before.TotalAlloc), AllocsPerOp: float64(after.Mallocs - before.Mallocs), Iterations: 1}
	runtime.ReadMemStats(&before)
	start = time.Now()
	qp := &plannerEngine{dl: dl, revision: rev, plans: map[string]query.Iterator{}}
	for _, c := range cases {
		key := c.Query.ResourceType + "#" + c.Query.Permission
		if _, ok := qp.plans[key]; ok {
			continue
		}
		outline, err := query.BuildOutlineFromSchema(s, c.Query.ResourceType, c.Query.Permission, query.WithSchemaExecutionOrder(), query.WithDeferredCaveats())
		if err != nil {
			_ = d.Close()
			return nil, fmt.Errorf("%s: %w", key, err)
		}
		it, err := outline.Compile()
		if err != nil {
			_ = d.Close()
			return nil, err
		}
		qp.plans[key] = it
	}
	qpNS := time.Since(start).Nanoseconds()
	runtime.ReadMemStats(&after)
	qp.prepared = Sample{NSPerOp: float64(qpNS), BytesPerOp: float64(after.TotalAlloc - before.TotalAlloc), AllocsPerOp: float64(after.Mallocs - before.Mallocs), Iterations: 1}
	return []Engine{&classicEngine{dl: dl, revision: rev, dispatcher: d, policy: p, prepared: classicPrep}, qp}, nil
}

```

### Core Architecture Module: `internal/checkbaseline/report/render.py`
```
#!/usr/bin/env python3
"""Render local checkbaseline JSON as a portable, offline HTML report."""

import argparse
import json
import math
from pathlib import Path


def summarize(values):
    values = sorted(values)
    if not values:
        return None
    if any(not math.isfinite(v) for v in values):
        raise ValueError("non-finite measurement")

    def q(f):
        i = (len(values) - 1) * f
        lo = int(i)
        hi = min(lo + 1, len(values) - 1)
        return values[lo] + (values[hi] - values[lo]) * (i - lo)

    return dict(n=len(values), low=values[0], q1=q(0.25), median=q(0.5), q3=q(0.75), high=values[-1])


def paired_ratio(classic, qp):
    if len(classic) != len(qp):
        raise ValueError("unpaired samples")
    return summarize([b / a for a, b in zip(classic, qp, strict=True) if a > 0])


def safe_json(data):
    return (
        json.dumps(data, separators=(",", ":"), allow_nan=False)
        .replace("<", "\\u003c")
        .replace(">", "\\u003e")
        .replace("&", "\\u0026")
    )


def work_totals(work):
    events = work.get("Events") or []
    loads = [e for e in events if e["Operation"] in ("query", "reverse")]
    return dict(
        loads=len(loads),
        rows=sum(e["Rows"] for e in loads),
        payload=sum(e["Bytes"] for e in loads),
        schema=sum(
            e["Operation"] not in ("query", "reverse", "caveat-leaf", "caveat-expression", "schema-load")
            for e in events
        ),
        caveats=sum(e["Operation"] == "caveat-leaf" for e in events),
        batch=max([e["Batch"] for e in loads], default=0),
    )


def compact(artifact):
    if artifact["Version"] != 1:
        raise ValueError("unsupported artifact version")
    rows = []
    for result in artifact["Results"]:
        engines = []
        for e in result["Engines"]:
            samples = e.get("Samples") or []
            work = [work_totals(w) for w in e["Work"]]
            metrics = {
                key: summarize([w[key] for w in work])
                for key in ("loads", "rows", "payload", "schema", "caveats", "batch")
            }
            metrics["schemaLoads"] = (
                summarize([sum(e["Operation"] == "schema-load" for e in w.get("Events") or []) for w in e["Work"]])
                if artifact["Provenance"].get("schema_load_instrumentation")
                else None
            )
            metrics.update(
                time=summarize([s["NSPerOp"] / 1000 for s in samples]),
                allocations=summarize([s["AllocsPerOp"] for s in samples]),
                memory=summarize([s["BytesPerOp"] for s in samples]),
            )
            prep = e.get("Preparation") or {}
            metrics.update(
                prepareTime=summarize([prep.get("NSPerOp", 0) / 1000]),
                prepareMemory=summarize([prep.get("BytesPerOp", 0)]),
            )
            events = (e["Work"][0].get("Events") or []) if e["Work"] else []
            engines.append(
                dict(
                    name=e["Name"],
                    metrics=metrics,
                    decision=e["Decision"],
                    error=e.get("Error"),
                    preparation=e.get("Preparation"),
                    samples=samples,
                    observations=e.get("Observations"),
                    trace=[{k: v for k, v in event.items() if k != "Relationships"} for event in events[:60]],
                    traceCount=len(events),
                    work=work,
                )
            )
        ratio = None
        if result["Valid"] and result["Status"] == "relationship work matched":
            ratio = paired_ratio(
                [s["NSPerOp"] for s in engines[0]["samples"]], [s["NSPerOp"] for s in engines[1]["samples"]]
            )
        rows.append(
            dict(
                dataset=result["Dataset"],
                case=result["Case"],
                profile=result["Profile"],
                valid=result["Valid"],
                status=result["Status"],
                differences=result.get("Differences") or [],
                engines=engines,
                ratio=ratio,
            )
        )
    return dict(
        created=artifact["Created"],
        provenance=artifact["Provenance"],
        policy=artifact["Policy"],
        repetitions=artifact["Repetitions"],
        samples=artifact["Samples"],
        omissions=artifact.get("Omissions") or [],
        rows=rows,
    )


def render(artifact):
    return (
        Path(__file__).with_name("template.html").read_text().replace("__REPORT_DATA__", safe_json(compact(artifact)))
    )


def main():
    parser = argparse.ArgumentParser(description=__doc__)
    parser.add_argument("input", type=Path)
    parser.add_argument("output", type=Path)
    args = parser.parse_args()
    with args.input.open() as f:
        artifact = json.load(f)
    args.output.write_text(render(artifact))
    print(f"Wrote {args.output}: {len(artifact['Results'])} comparisons")


if __name__ == "__main__":
    main()

```

### Core Architecture Module: `internal/datastore/crdb/schema/indexutil.go`
```
package schema

import (
	"fmt"
	"regexp"
	"strings"

	"github.com/authzed/spicedb/internal/datastore/common"
	"github.com/authzed/spicedb/pkg/datastore"
	"github.com/authzed/spicedb/pkg/genutil/mapz"
	"github.com/authzed/spicedb/pkg/spiceerrors"
)

var parsedColumnsPerIndex = map[string][]string{}

func init() {
	mustInit()
}

func mustInit() {
	for _, idx := range crdbAllIndexes {
		parsed, err := parseIndexColumns(idx.ColumnsSQL)
		if err != nil {
			panic(err)
		}
		parsedColumnsPerIndex[idx.Name] = parsed
	}
}

var indexColumnRegex = regexp.MustCompile(`\(([^)]+)\)`)

func parseIndexColumns(columnsSQL string) ([]string, error) {
	// Match columns within parentheses, handling both PRIMARY KEY and table_name formats
	matches := indexColumnRegex.FindStringSubmatch(columnsSQL)
	if len(matches) < 2 {
		return nil, fmt.Errorf("no columns found in parentheses in SQL: %s", columnsSQL)
	}

	// Split by comma and trim whitespace
	columnsStr := matches[1]
	columns := regexp.MustCompile(`\s*,\s*`).Split(columnsStr, -1)

	// Trim any remaining whitespace
	foundColumns := mapz.NewSet[string]()
	for i, col := range columns {
		trimmed := strings.TrimSpace(col)
		if trimmed == "" {
			return nil, fmt.Errorf("empty column name found in SQL: %s", columnsSQL)
		}

		if !foundColumns.Add(trimmed) {
			return nil, fmt.Errorf("duplicate column found in index definition: %s", trimmed)
		}

		columns[i] = trimmed
	}

	return columns, nil
}

func forcedIndexForFilter(filter datastore.RelationshipsFilter, indexes []common.IndexDefinition) (*common.IndexDefinition, error) {
	// Algorithm: Find the index that has the most leading columns matching the filter.
	// If at any point a column within the index is not in the filter, we stop checking for
	// that index. We return the index with the most leading columns matched. Resource IDs
	// are treated as an *immediate* stop, as prefix scanning does not work well with
	// a following field in the index.
	var bestIndex *common.IndexDefinition
	var bestCount int

	for _, idx := range indexes {
		count, err := checkIfMatchingIndex(filter, idx)
		if err != nil {
			return nil, err
		}

		if count > 0 {
			if count > bestCount {
				bestCount = count
				bestIndex = &idx
			} else if count == bestCount {
				// If we find two matching indexes, let CRDB decide.
				return nil, nil
			}
		}
	}

	return bestIndex, nil
}

const doesNotMatch = -1

func checkIfMatchingIndex(filter datastore.RelationshipsFilter, idx common.IndexDefinition) (int, error) {
	columnNames, ok := parsedColumnsPerIndex[idx.Name]
	if !ok {
		return -1, spiceerrors.MustBugf("index %s not found in parsed columns", idx.Name)
	}

	lastMatchingColIndex := doesNotMatch

	allowAdditionalColumns := true
	for columnIndex, colName := range columnNames {
		filterStatus, err := checkFilterColumnMatchesFilter(colName, filter)
		if err != nil {
			return doesNotMatch, err
		}

		switch filterStatus {
		case columnFilterNoMatch:
			if columnIndex == 0 {
				// If the first column doesn't match, this index is not a match.
				return doesNotMatch, nil
			}

			continue

		case columnFilterStop:
			allowAdditionalColumns = false
			if columnIndex > lastMatchingColIndex+1 {
				// We had a gap in matching columns, so we stop here.
				return doesNotMatch, nil
			}

			lastMatchingColIndex = columnIndex

		case columnFilterMatch:
			// If we have already stopped matching columns, we can't match any more.
			// This handles prefix matching of resource IDs.
			if !allowAdditionalColumns {
				return doesNotMatch, nil
			}

			if columnIndex > lastMatchingColIndex+1 {
				// We had a gap in matching columns, so we stop here.
				return doesNotMatch, nil
			}

			lastMatchingColIndex = columnIndex

		case columnFilterForceNoMatch:
			return doesNotMatch, nil

		default:
			return doesNotMatch, spiceerrors.MustBugf("unknown column filter status: %d", filterStatus)
		}
	}

	return lastMatchingColIndex + 1, nil
}

type columnFilterResult int

const (
	columnFilterNoMatch columnFilterResult = iota
	columnFilterMatch
	columnFilterStop
	columnFilterForceNoMatch
)

func checkFilterColumnMatchesFilter(colName string, filter datastore.RelationshipsFilter) (columnFilterResult, error) {
	switch colName {
	case "namespace":
		if filter.OptionalResourceType == "" {
			return columnFilterNoMatch, nil
		}
		return columnFilterMatch, nil
	case "object_id":
		if filter.OptionalResourceIDPrefix != "" {
			return columnFilterStop, nil
		}
		if len(filter.OptionalResourceIds) == 0 {
			return columnFilterNoMatch, nil
		}
		return columnFilterMatch, nil

	case "relation":
		if filter.OptionalResourceRelation == "" {
			return columnFilterNoMatch, nil
		}
		return columnFilterMatch, nil

	case "userset_namespace":
		if len(filter.OptionalSubjectsSelectors) == 0 {
			return columnFilterNoMatch, nil
		}

		foundCount := 0
		for _, sel := range filter.OptionalSubjectsSelectors {
			if sel.OptionalSubjectType != "" {
				foundCount++
			}
		}
		switch {
		case foundCount == 0:
			return columnFilterNoMatch, nil
		case foundCount < len(filter.OptionalSubjectsSelectors):
			return columnFilterForceNoMatch, nil
		default:
			return columnFilterMatch, nil
		}

	case "userset_object_id":
		if len(filter.OptionalSubjectsSelectors) == 0 {
			return columnFilterNoMatch, nil
		}

		foundCount := 0
		for _, sel := range filter.OptionalSubjectsSelectors {
			if len(sel.OptionalSubjectIds) > 0 {
				foundCount++
			}
		}
		switch {
		case foundCount == 0:
			return columnFilterNoMatch, nil
		case foundCount < len(filter.OptionalSubjectsSelectors):
			return columnFilterForceNoMatch, nil
		default:
			return columnFilterMatch, nil
		}

	case "userset_relation":
		if len(filter.OptionalSubjectsSelectors) == 0 {
			return columnFilterNoMatch, nil
		}

		foundCount := 0
		for _, sel := range filter.OptionalSubjectsSelectors {
			if sel.RelationFilter.NonEllipsisRelation != "" || sel.RelationFilter.IncludeEllipsisRelation {
				foundCount++
			}
		}
		switch {
		case foundCount == 0:
			return columnFilterNoMatch, nil
		case foundCount < len(filter.OptionalSubjectsSelectors):
			return columnFilterForceNoMatch, nil
		default:
			return columnFilterMatch, nil
		}

	default:
		return columnFilterForceNoMatch, spiceerrors.MustBugf("unknown column name: %s", colName)
	}
}

```

### Core Architecture Module: `internal/datastore/postgres/schema/indexutil.go`
```
package schema

import (
	"context"
	"fmt"

	"github.com/jackc/pgx/v5/pgconn"

	"github.com/authzed/spicedb/internal/datastore/common"
	pgxcommon "github.com/authzed/spicedb/internal/datastore/postgres/common"
)

const createIndexTemplate = `
CREATE INDEX CONCURRENTLY 
	%s
	ON
	%s`

const dropIndexTemplate = `
	DROP INDEX CONCURRENTLY IF EXISTS 
	%s;
`

const timeoutMessage = "This typically indicates that your database global statement_timeout needs to be increased and/or spicedb migrate command needs --migration-timeout increased (1h by default)"

type execer interface {
	Exec(ctx context.Context, sql string, arguments ...any) (pgconn.CommandTag, error)
}

// CreateIndexConcurrently creates an index concurrently, dropping the existing index if it exists to ensure
// that indexes are not left in a partially constructed state.
// See: https://www.shayon.dev/post/2024/225/stop-relying-on-if-not-exists-for-concurrent-index-creation-in-postgresql/
func CreateIndexConcurrently(ctx context.Context, conn execer, index common.IndexDefinition) error {
	dropIndexSQL := fmt.Sprintf(dropIndexTemplate, index.Name)
	if _, err := conn.Exec(ctx, dropIndexSQL); err != nil {
		if pgxcommon.IsQueryCanceledError(err) {
			return fmt.Errorf(
				"timed out while trying to drop index %s before recreating it: %w. %s",
				index.Name,
				err,
				timeoutMessage,
			)
		}

		return fmt.Errorf("failed to drop index %s before creating it: %w", index.Name, err)
	}

	createIndexSQL := fmt.Sprintf(createIndexTemplate, index.Name, index.ColumnsSQL)
	if _, err := conn.Exec(ctx, createIndexSQL); err != nil {
		if pgxcommon.IsQueryCanceledError(err) {
			return fmt.Errorf(
				"timed out while trying to create index %s: %w. %s",
				index.Name,
				err,
				timeoutMessage,
			)
		}

		return fmt.Errorf("failed to create index %s: %w", index.Name, err)
	}
	return nil
}

```

### Core Architecture Module: `internal/fdw/tables/util.go`
```
package tables

import (
	"errors"
	"fmt"

	wire "github.com/jeroenrinzema/psql-wire"
	pg_query "github.com/pganalyze/pg_query_go/v6"

	"github.com/authzed/spicedb/internal/fdw/common"
)

func stringValue(valueOrRef valueOrRef, parameters []wire.Parameter) (string, error) {
	if valueOrRef.isSubQueryPlaceholder {
		return "", errors.New("subquery placeholders are not supported in permissions table")
	}

	if valueOrRef.parameterIndex > 0 {
		if int(valueOrRef.parameterIndex) >= len(parameters) {
			return "", errors.New("parameter index out of range")
		}
		return string(parameters[int(valueOrRef.parameterIndex)].Value()), nil
	}

	if valueOrRef.value == "" {
		return "", errors.New("value is empty")
	}

	return valueOrRef.value, nil
}

func optionalStringValue(valueOrRef valueOrRef, parameters []wire.Parameter) (string, error) {
	if valueOrRef.isSubQueryPlaceholder {
		return "", errors.New("subquery placeholders are not supported in permissions table")
	}

	if valueOrRef.parameterIndex > 0 {
		if int(valueOrRef.parameterIndex) >= len(parameters) {
			return "", errors.New("parameter index out of range")
		}
		return string(parameters[int(valueOrRef.parameterIndex)].Value()), nil
	}

	return valueOrRef.value, nil
}

type returningQuery interface {
	GetReturningList() []*pg_query.Node
}

func returningColumnsFromQuery(tableDef tableDefinition, query returningQuery) ([]wire.Column, error) {
	returningColumns := make([]wire.Column, 0, len(query.GetReturningList()))
	for _, returning := range query.GetReturningList() {
		if returning.GetResTarget() == nil {
			return nil, common.NewQueryError(errors.New("returning column is missing a name"))
		}

		columnVal := returning.GetResTarget().GetVal()
		if columnVal == nil {
			return nil, common.NewQueryError(errors.New("returning column is missing a value"))
		}

		if columnVal.GetColumnRef() == nil {
			return nil, common.NewQueryError(errors.New("returning column is not a column reference"))
		}

		columnNameFields := columnVal.GetColumnRef().GetFields()
		if len(columnNameFields) != 1 {
			return nil, common.NewQueryError(errors.New("returning column has multiple fields"))
		}

		columnNameString := columnNameFields[0].GetString_()
		if columnNameString == nil {
			return nil, common.NewQueryError(errors.New("returning column is not a string"))
		}

		columnName := columnNameString.Sval
		column, ok := tableDef.getSchemaColumn(columnName)
		if !ok {
			return nil, common.NewQueryError(fmt.Errorf("returning column %q does not exist", columnName))
		}

		returningColumns = append(returningColumns, column)
	}
	return returningColumns, nil
}

```

### Core Architecture Module: `internal/fdw/util.go`
```
package fdw

import "iter"

func mustFirst[T any](slice iter.Seq[T]) T {
	for v := range slice {
		return v
	}
	panic("mustFirst: slice is empty")
}

```

### Core Architecture Module: `internal/lsp/util.go`
```
package lsp

import (
	"encoding/json"
	"errors"
	"io"
	"os"

	"github.com/sourcegraph/jsonrpc2"
)

const (
	codeUninitialized int64 = 32002
)

func unmarshalParams[T any](r *jsonrpc2.Request) (T, error) {
	var params T
	if r.Params == nil {
		return params, invalidParams(errors.New("params not provided"))
	}
	if err := json.Unmarshal(*r.Params, &params); err != nil {
		return params, invalidParams(err)
	}
	return params, nil
}

func invalidParams(err error) *jsonrpc2.Error {
	return &jsonrpc2.Error{
		Code:    jsonrpc2.CodeInvalidParams,
		Message: err.Error(),
	}
}

func invalidRequest(err error) *jsonrpc2.Error {
	return &jsonrpc2.Error{
		Code:    jsonrpc2.CodeInvalidRequest,
		Message: err.Error(),
	}
}

type stdrwc struct{}

var _ io.ReadWriteCloser = (*stdrwc)(nil)

func (stdrwc) Read(p []byte) (int, error)  { return os.Stdin.Read(p) }
func (stdrwc) Write(p []byte) (int, error) { return os.Stdout.Write(p) }
func (stdrwc) Close() error {
	if err := os.Stdin.Close(); err != nil {
		return err
	}
	return os.Stdout.Close()
}

```

### Core Architecture Module: `internal/namespace/util.go`
```
package namespace

import (
	"context"

	"github.com/authzed/spicedb/pkg/datalayer"
	"github.com/authzed/spicedb/pkg/datastore"
	"github.com/authzed/spicedb/pkg/genutil/mapz"
	core "github.com/authzed/spicedb/pkg/proto/core/v1"
)

// ReadNamespaceAndRelation checks that the specified namespace and relation exist in the
// datastore.
//
// Returns NamespaceNotFoundError if the namespace cannot be found.
// Returns RelationNotFoundError if the relation was not found in the namespace.
// Returns the direct downstream error for all other unknown error.
func ReadNamespaceAndRelation(
	ctx context.Context,
	namespace string,
	relation string,
	sr datalayer.SchemaReader,
) (*core.NamespaceDefinition, *core.Relation, error) {
	revDef, found, err := sr.LookupTypeDefByName(ctx, namespace)
	if err != nil {
		return nil, nil, err
	}
	if !found {
		return nil, nil, datastore.NewNamespaceNotFoundErr(namespace)
	}
	config := revDef.Definition

	for _, rel := range config.Relation {
		if rel.Name == relation {
			return config, rel, nil
		}
	}

	return nil, nil, NewRelationNotFoundErr(namespace, relation)
}

// TypeAndRelationToCheck is a single check of a namespace+relation pair.
type TypeAndRelationToCheck struct {
	// NamespaceName is the namespace name to ensure exists.
	NamespaceName string

	// RelationName is the relation name to ensure exists under the namespace.
	RelationName string

	// AllowEllipsis, if true, allows for the ellipsis as the RelationName.
	AllowEllipsis bool
}

// CheckNamespaceAndRelations ensures that the given namespace+relation checks all succeed. If any fail, returns an error.
//
// Returns NamespaceNotFoundError if the namespace cannot be found.
// Returns RelationNotFoundError if the relation was not found in the namespace.
// Returns the direct downstream error for all other unknown error.
func CheckNamespaceAndRelations(ctx context.Context, checks []TypeAndRelationToCheck, sr datalayer.SchemaReader) error {
	nsNames := mapz.NewSet[string]()
	for _, toCheck := range checks {
		nsNames.Insert(toCheck.NamespaceName)
	}

	if nsNames.IsEmpty() {
		return nil
	}

	foundDefs, err := sr.LookupTypeDefinitionsByNames(ctx, nsNames.AsSlice())
	if err != nil {
		return err
	}

	mappedNamespaces := make(map[string]*core.NamespaceDefinition, len(foundDefs))
	for name, nsDef := range foundDefs {
		mappedNamespaces[name] = nsDef
	}

	for _, toCheck := range checks {
		nsDef, ok := mappedNamespaces[toCheck.NamespaceName]
		if !ok {
			return NewNamespaceNotFoundErr(toCheck.NamespaceName)
		}

		if toCheck.AllowEllipsis && toCheck.RelationName == datastore.Ellipsis {
			continue
		}

		foundRelation := false
		for _, rel := range nsDef.Relation {
			if rel.Name == toCheck.RelationName {
				foundRelation = true
				break
			}
		}

		if !foundRelation {
			return NewRelationNotFoundErr(toCheck.NamespaceName, toCheck.RelationName)
		}
	}

	return nil
}

// CheckNamespaceAndRelation checks that the specified namespace and relation exist in the
// datastore.
//
// Returns datastore.NamespaceNotFoundError if the namespace cannot be found.
// Returns RelationNotFoundError if the relation was not found in the namespace.
// Returns the direct downstream error for all other unknown error.
func CheckNamespaceAndRelation(
	ctx context.Context,
	namespace string,
	relation string,
	allowEllipsis bool,
	sr datalayer.SchemaReader,
) error {
	revDef, found, err := sr.LookupTypeDefByName(ctx, namespace)
	if err != nil {
		return err
	}
	if !found {
		return datastore.NewNamespaceNotFoundErr(namespace)
	}
	config := revDef.Definition

	if allowEllipsis && relation == datastore.Ellipsis {
		return nil
	}

	for _, rel := range config.Relation {
		if rel.Name == relation {
			return nil
		}
	}

	return NewRelationNotFoundErr(namespace, relation)
}

// ListReferencedNamespaces returns the names of all namespaces referenced in the
// given namespace definitions. This includes the namespaces themselves, as well as
// any found in type information on relations.
func ListReferencedNamespaces(nsdefs []*core.NamespaceDefinition) []string {
	referencedNamespaceNamesSet := mapz.NewSet[string]()
	for _, nsdef := range nsdefs {
		referencedNamespaceNamesSet.Insert(nsdef.Name)

		for _, relation := range nsdef.Relation {
			if relation.GetTypeInformation() != nil {
				for _, allowedRel := range relation.GetTypeInformation().AllowedDirectRelations {
					referencedNamespaceNamesSet.Insert(allowedRel.GetNamespace())
				}
			}
		}
	}
	return referencedNamespaceNamesSet.AsSlice()
}

```

### Core Architecture Module: `internal/services/v1/genutil.go`
```
package v1

import (
	"google.golang.org/grpc"
	"google.golang.org/protobuf/proto"
	"google.golang.org/protobuf/reflect/protoreflect"
	"google.golang.org/protobuf/reflect/protoregistry"
)

// fakeServiceRegistrar implements the grpc.ServiceRegistrar interface
// so that we can interrogate the registered methods.
type fakeServiceRegistrar struct {
	// desc is a Service Description which we can interrogate
	desc *grpc.ServiceDesc
}

func (d *fakeServiceRegistrar) RegisterService(desc *grpc.ServiceDesc, impl any) {
	d.desc = desc
}

// inputMessagesForService takes a registration function for a service
// and the unimplemented service struct and returns a list of instantiated
// messages for those services. returns nil if it's unable to unpack the service.
// Used to pre-warm protovalidator caches.
func inputMessagesForService[S any](
	registerFn func(grpc.ServiceRegistrar, S),
	impl S,
) []proto.Message {
	registrar := &fakeServiceRegistrar{}
	registerFn(registrar, impl)

	desc, err := protoregistry.GlobalFiles.FindDescriptorByName(
		protoreflect.FullName(registrar.desc.ServiceName),
	)
	if err != nil {
		return nil
	}
	svcDesc := desc.(protoreflect.ServiceDescriptor)

	var msgs []proto.Message //nolint:prealloc  // we don't have any foreknowledge and also this isn't perf sensitive
	// iterate over Methods to capture unary services
	for _, md := range registrar.desc.Methods {
		methodDesc := svcDesc.Methods().ByName(protoreflect.Name(md.MethodName))
		msgType, err := protoregistry.GlobalTypes.FindMessageByName(methodDesc.Input().FullName())
		if err != nil {
			return nil
		}
		msgs = append(msgs, msgType.New().Interface())
	}
	// iterate over Streams to capture streaming services
	for _, sd := range registrar.desc.Streams {
		methodDesc := svcDesc.Methods().ByName(protoreflect.Name(sd.StreamName))
		msgType, err := protoregistry.GlobalTypes.FindMessageByName(methodDesc.Input().FullName())
		if err != nil {
			return nil
		}
		msgs = append(msgs, msgType.New().Interface())
	}
	return msgs
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #3551** (2026-12-02): **chore: make release check failures more legible**
  *Symptoms*: ## Description This surfaced in working on #3550. A release check failure doesn't necessarily give the user context on why the failure happened, which would be necessary for a bug report. This fixes that by providing more context.  ## Changes * Increase the amount of context that a failure provides * Add testing for that logic ## Testing Review.
  **Post-Mortem & Fix Analysis**:
  > ## [Codecov](https://app.codecov.io/gh/authzed/spicedb/pull/3551?dropdown=coverage&src=pr&el=h1&utm_medium=referral&utm_source=github&utm_content=comment&utm_campaign=pr+comments&utm_term=authzed) Report :white_check_mark: All modified and coverable lines are covered by tests.  :loudspeaker: Thoughts on this report? [Let us know!](https://github.com/codecov/feedback/issues/255)

- **Issue #3550** (2026-12-02): **chore: use fake for release test**
  *Symptoms*: ## Description At some point in the past we changed this test to make a live call to Github. This helps us ensure that the call is correct, but it comes at the cost of making a live call in unit tests, and we've seen it flake with a 403 before. This removes the live-call behavior.  ## Changes * Remove live-call behavior ## Testing Review.
  **Post-Mortem & Fix Analysis**:
  > ## [Codecov](https://app.codecov.io/gh/authzed/spicedb/pull/3550?dropdown=coverage&src=pr&el=h1&utm_medium=referral&utm_source=github&utm_content=comment&utm_campaign=pr+comments&utm_term=authzed) Report :x: Patch coverage is `0%` with `1 line` in your changes missing coverage. Please review. | [Files with missing lines](https://app.codecov.io/gh/authzed/spicedb/pull/3550?dropdown=coverage&src=pr&el=tree&utm_medium=referral&utm_source=github&utm_content=comment&utm_campaign=pr+comments&utm_term=authzed) | Patch % | Lines | |---|---|---| | [pkg/releases/releases.go](https://app.codecov.io/gh/authzed/spicedb/pull/3550?src=pr&el=tree&utm_medium=referral&utm_source=github&utm_content=comment&utm_campaign=pr+comments&utm_term=authzed#diff-cGtnL3JlbGVhc2VzL3JlbGVhc2VzLmdv) | 0.00% | [1 Missing :warning: ](https://app.codecov.io/gh/authzed/spicedb/pull/3550?src=pr&el=tree&utm_medium=referral&utm_source=github&utm_content=comment&utm_campaign=pr+comments&utm_term=authzed) |  :loudspeaker: Thou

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

### Incident Patch 1: `69c91998` (2026-12-02)
**Commit Message**: chore: fix test flake (#3548)

**File**: `internal/datastore/mysql/datastore_test.go` (modified, +0/-1)
```diff
@@ -49,7 +49,6 @@ func (dst *datastoreTester) createDatastore(tb testing.TB, revisionParameters te
 			TablePrefix(dst.prefix),
 			DebugAnalyzeBeforeStatistics(),
 			OverrideLockWaitTimeout(1),
-			MaxRetries(3),
 		)
 		require.NoError(tb, err)
 		return indexcheck.WrapWithIndexCheckingDatastoreProxyIfApplicable(ds)
```

---

### Incident Patch 2: `9e9963af` (2026-12-02)
**Commit Message**: chore: fix timing flake (#3549)

**File**: `internal/dispatch/remote/cluster_test.go` (modified, +12/-8)
```diff
@@ -889,13 +889,15 @@ func TestCheckUsesDelayByDefaultForPrimary(t *testing.T) {
 		SecondaryDispatchExprs: map[string]*DispatchExpr{
 			"check": parsed,
 		},
-		StartingPrimaryHedgingDelay: 10 * time.Millisecond,
+		// Long enough that the secondary wins even on a loaded CI runner; the primary stops
+		// waiting as soon as the secondary's result ends the race.
+		StartingPrimaryHedgingDelay: 5 * time.Second,
 	})
 	require.NoError(t, err)
 	require.True(t, dispatcher.ReadyState().IsReady)
 
-	// Dispatch the check, which should (since it is the first request) add a delay of ~5ms to
-	// the primary, thus ensuring the secondary is used without any timeout for either,.
+	// Dispatch the check, which should (since it is the first request) apply the starting delay
+	// to the primary, thus ensuring the secondary is used without any timeout for either.
 	resp, err := dispatcher.DispatchCheck(t.Context(), &v1.DispatchCheckRequest{
 		ResourceRelation: &corev1.RelationReference{Namespace: "sometype", Relation: "somerel"},
 		ResourceIds:      []string{"foo"},
@@ -1181,13 +1183,15 @@ func TestCheckToUnsupportedRemovesHedgingDelay(t *testing.T) {
 		SecondaryDispatchExprs: map[string]*DispatchExpr{
 			"check": parsed,
 		},
-		StartingPrimaryHedgingDelay: 25 * time.Millisecond,
-	}) // NOTE: We use 25ms to reduce the risk of flakiness
+		// Far longer than the bound asserted below, so a slow CI runner cannot be mistaken for the
+		// delay. The first dispatch does not wait it out: the secondary's error starts the primary.
+		StartingPrimaryHedgingDelay: 5 * time.Second,
+	})
 	require.NoError(t, err)
 	require.True(t, dispatcher.ReadyState().IsReady)
 
-	// Dispatch the check, which should (since it is the first request) add a delay of at most ~25ms to
-	// the primary, but fallback to the primary on the error.
+	// Dispatch the check, which should (since it is the first request) apply the starting delay to
+	// the primary, but fall back to the primary on the secondary's error.
 	resp, err := dispatcher.DispatchCheck(t.Context(), &v1.DispatchCheckRequest{
 		ResourceRelation: &corev1.RelationReference{Namespace: "sometype", Relation: "somerel"},
 		ResourceIds:      []string{"foo"},
@@ -1219,7 +1223,7 @@ func TestCheckToUnsupportedRemovesHedgingDelay(t *testing.T) {
 	endTime := time.Now()
 	require.NoError(t, err)
 	require.Equal(t, uint32(1), resp.Metadata.DispatchCount)
-	require.LessOrEqual(t, endTime.Sub(startTime), 25*time.Millisecond)
+	require.Less(t, endTime.Sub(startTime), 1*time.Second)
 }
 
 type testResourceRelationError struct {
```

---

### Incident Patch 3: `cbd74078` (2026-12-02)
**Commit Message**: fix: reduce validation window for writeschema in postgres (#3528)

**File**: `CHANGELOG.md` (modified, +1/-0)
```diff
@@ -32,6 +32,7 @@ The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).
 - Single Schema Store: If a schema was written and reverted within a quantization window, CRDB and Spanner-backed SpiceDB instances could select the wrong pairing of datastore revision and schema revision. (https://github.com/authzed/spicedb/pull/3510)
 - Server: a shutdown that begins before the gRPC or dispatch server has started serving is no longer reported as a failure. The server's `Run` returned `grpc: the server has been stopped`, and SpiceDB logged `error shutting down server`, when the stop won the race against `Serve`, such as on a signal received during startup. A stop before `Serve` is now a clean shutdown, as a stop during `Serve` already was. (https://github.com/authzed/spicedb/pull/3541)
 - LookupSubjects: no longer intermittently omits subjects when a group is reached through multiple parent groups. Subjects granted by CheckPermission could previously be missing from some LookupSubjects responses while present in others for the same data. (https://github.com/authzed/spicedb/pull/3522)
+- WriteSchema: WriteSchema calls under the new Single Schema Store contend with WriteRelationships calls for locks on the schema hash row during relation removal validation. In Postgres, WriteSchema now does two validation passes, one without a lock over all relationships, then another with a lock over only those relationships written since the first check started, which should significantly reduce contention. (https://github.com/authzed/spicedb/pull/3528)
 
 ## [1.57.1] - 2026-11-10
 ### Fixed
```

**File**: `internal/datastore/postgres/createdafter.go` (added, +59/-0)
```diff
@@ -0,0 +1,59 @@
+package postgres
+
+import (
+	"fmt"
+
+	sq "github.com/Masterminds/squirrel"
+
+	"github.com/authzed/spicedb/internal/datastore/common"
+	pgxcommon "github.com/authzed/spicedb/internal/datastore/postgres/common"
+	"github.com/authzed/spicedb/internal/datastore/postgres/schema"
+	"github.com/authzed/spicedb/pkg/datastore"
+	"github.com/authzed/spicedb/pkg/spiceerrors"
+)
+
+var _ datastore.CreatedRelationshipsReader = (*pgDatastore)(nil)
+
+// RelationshipsCreatedAfter implements datastore.CreatedRelationshipsReader.
+//
+// The querier is a reader on the write pool, so that it reads the primary outside any
+// transaction, whose rows are the live relationships created after the revision instead of
+// those alive at a snapshot. Its queries stream their results and apply their filters and limits
+// in SQL, like those of any other reader.
+func (pgd *pgDatastore) RelationshipsCreatedAfter(revisionRaw datastore.Revision) (datastore.RelationshipQuerier, error) {
+	revision, ok := revisionRaw.(postgresRevision)
+	if !ok {
+		return nil, spiceerrors.MustBugf("unexpected revision type %T", revisionRaw)
+	}
+
+	queryFuncs := pgxcommon.QuerierFuncsFor(pgd.writePool)
+	executor := common.QueryRelationshipsExecutor{
+		Executor: pgxcommon.NewPGXQueryRelationshipsExecutor(queryFuncs, pgd),
+	}
+
+	return &pgReader{
+		queryFuncs,
+		executor,
+		buildCreatedAfterFilter(revision),
+		pgd.filterMaximumIDCount,
+		pgd.schema,
+	}, nil
+}
+
+// buildCreatedAfterFilter returns a filter for the live relationships created by transactions
+// that revision does not include.
+func buildCreatedAfterFilter(revision postgresRevision) queryFilterer {
+	createdAfterTXN := sq.Expr(fmt.Sprintf(
+		snapshotAlive,
+		schema.ColCreatedXid,
+	), revision.snapshot, false)
+
+	return func(original sq.SelectBuilder) sq.SelectBuilder {
+		return original.
+			Where(sq.Eq{schema.ColDeletedXid: liveDeletedTxnID}).
+			// Redundant with the next condition, since the revision includes every transaction
+			// below its xmin, but it lets the planner bound the rows by ix_watch_api_index.
+			Where(sq.GtOrEq{schema.ColCreatedXid: revision.snapshot.xmin}).
+			Where(createdAfterTXN)
+	}
+}
```

**File**: `internal/datastore/postgres/createdafter_test.go` (added, +111/-0)
```diff
@@ -0,0 +1,111 @@
+//go:build datastore && postgres
+
+package postgres
+
+import (
+	"context"
+	"testing"
+
+	"github.com/stretchr/testify/require"
+
+	testdatastore "github.com/authzed/spicedb/internal/testserver/datastore"
+	"github.com/authzed/spicedb/pkg/datastore"
+	"github.com/authzed/spicedb/pkg/datastore/options"
+	"github.com/authzed/spicedb/pkg/tuple"
+)
+
+func TestRelationshipsCreatedAfter(t *testing.T) {
+	ctx := t.Context()
+	b := testdatastore.RunPostgresForTesting(t, postgresConfig.pgVersion, postgresConfig.pgbouncer)
+	ds := b.NewDatastore(t, func(engine, uri string) datastore.Datastore {
+		ds, err := NewPostgresDatastore(ctx, uri)
+		require.NoError(t, err)
+		return ds
+	})
+
+	write := func(updates ...tuple.RelationshipUpdate) {
+		t.Helper()
+		_, err := ds.ReadWriteTx(ctx, func(ctx context.Context, rwt datastore.ReadWriteTransaction) error {
+			return rwt.WriteRelationships(ctx, updates)
+		})
+		require.NoError(t, err)
+	}
+
+	write(tuple.Create(tuple.MustParse("document:before#viewer@user:tom")))
+
+	head, err := ds.HeadRevision(ctx)
+	require.NoError(t, err)
+
+	write(
+		tuple.Create(tuple.MustParse("document:after#viewer@user:tom")),
+		tuple.Create(tuple.MustParse("document:after#editor@user:sarah")),
+		tuple.Create(tuple.MustParse("document:caveated#viewer@user:tom[somecaveat:{\"a\":1}]")),
+		tuple.Create(tuple.MustParse("document:expired#viewer@user:tom[expiration:2000-01-01T00:00:00Z]")),
+		tuple.Create(tuple.MustParse("document:deleted#viewer@user:tom")),
+		tuple.Create(tuple.MustParse("folder:after#parent@document:after#viewer")),
+	)
+	write(tuple.Delete(tuple.MustParse("document:deleted#viewer@user:tom")))
+
+	reader := datastore.UnwrapAs[datastore.CreatedRelationshipsReader](ds)
+	require.NotNil(t, reader)
+	querier, err := reader.RelationshipsCreatedAfter(head.Revision)
+	require.NoError(t, err)
+
+	collect := func(it datastore.RelationshipIterator, err error) []string {
+		t.Helper()
+		require.NoError(t, err)
+		var rels []string
+		for rel, err := range it {
+			require.NoError(t, err)
+			rels = append(rels, tuple.MustString(rel))
+		}
+		return rels
+	}
+
+	t.Run("resource type", func(t *testing.T) {
+		// Not "before", which the revision includes, nor the expired or deleted relationships.
+		require.ElementsMatch(t, []string{
+			"document:after#viewer@user:tom",
+			"document:after#editor@user:sarah",
+			"document:caveated#viewer@user:tom[somecaveat:{\"a\":1}]",
+		}, collect(querier.QueryRelationships(ctx, datastore.RelationshipsFilter{OptionalResourceType: "document"})))
+	})
+
+	t.Run("relation and subject", func(t *testing.T) {
+		require.ElementsMatch(t, []string{"document:after#editor@user:sarah"}, collect(querier.QueryRelationships(ctx, datastore.RelationshipsFilter{
+			OptionalResourceType:     "document",
+			OptionalResourceRelation: "editor",
+			OptionalSubjectsSelectors: []datastore.SubjectsSelector{{
+				OptionalSubjectType: "user",
+				RelationFilter:      datastore.SubjectRelationFilter{}.WithEllipsisRelation(),
+			}},
+		})))
+	})
+
+	t.Run("caveat", func(t *testing.T) {
+		require.ElementsMatch(t, []string{"document:caveated#viewer@user:tom[somecaveat:{\"a\":1}]"}, collect(querier.QueryRelationships(ctx, datastore.RelationshipsFilter{
+			OptionalResourceType:     "document",
+			OptionalCaveatNameFilter: datastore.WithCaveatName("somecaveat"),
+		})))
+	})
+
+	t.Run("limit", func(t *testing.T) {
+		require.Len(t, collect(querier.QueryRelationships(ctx, datastore.RelationshipsFilter{OptionalResourceType: "document"},
+			options.WithLimit(options.LimitOne))), 1)
+	})
+
+	t.Run("reverse", func(t *testing.T) {
+		require.ElementsMatch(t, []string{"folder:after#parent@document:after#viewer"}, collect(querier.ReverseQueryRelationships(ctx, datastore.SubjectsFilter{
+			SubjectType:    "document",
+			RelationFilter: datastore.SubjectRelationFilter{}.WithRelation("viewer"),
+		})))
+	})
+
+	t.Run("nothing created after head", func(t *testing.T) {
+		latest, err := ds.HeadRevision(ctx)
+		require.NoError(t, err)
+		querier, err := reader.RelationshipsCreatedAfter(latest.Revision)
+		require.NoError(t, err)
+		require.Empty(t, collect(querier.QueryRelationships(ctx, datastore.RelationshipsFilter{OptionalResourceType: "document"})))
+	})
+}
```

**File**: `internal/services/integrationtesting/writeschema_precheck_test.go` (added, +122/-0)
```diff
@@ -0,0 +1,122 @@
+//go:build datastore
+
+package integrationtesting_test
+
+import (
+	"context"
+	"testing"
+	"time"
+
+	"github.com/jackc/pgx/v5"
+	"github.com/stretchr/testify/require"
+	"google.golang.org/grpc/codes"
+	"google.golang.org/grpc/status"
+
+	v1 "github.com/authzed/authzed-go/proto/authzed/api/v1"
+
+	"github.com/authzed/spicedb/internal/testserver"
+	testdatastore "github.com/authzed/spicedb/internal/testserver/datastore"
+	"github.com/authzed/spicedb/internal/testserver/datastore/config"
+	dsconfig "github.com/authzed/spicedb/pkg/cmd/datastore"
+	"github.com/authzed/spicedb/pkg/cmd/server"
+	"github.com/authzed/spicedb/pkg/datastore"
+	"github.com/authzed/spicedb/pkg/datastore/options"
+	"github.com/authzed/spicedb/pkg/tuple"
+)
+
+// TestWriteSchemaCatchesRelationshipWrittenWhileWaitingForLock checks that a schema write rejects
+// a relationship under a relation it removes, when the relationship is committed after the
+// schema write's checks at a snapshot passed but before it took the schema lock.
+//
+// A relationship write takes the schema lock (FOR SHARE), writes the relationship, and waits. The
+// schema write runs its checks at a snapshot, which pass because the relationship is not
+// committed, and then waits for the lock (FOR UPDATE). The relationship write then commits, and
+// the schema write must find the relationship under the lock.
+func TestWriteSchemaCatchesRelationshipWrittenWhileWaitingForLock(t *testing.T) {
+	for _, relaxed := range []bool{false, true} {
+		name := "serializable"
+		if relaxed {
+			name = "repeatable-read"
+		}
+		t.Run(name, func(t *testing.T) {
+			ctx := t.Context()
+
+			b := testdatastore.RunDatastoreEngine(t, "postgres")
+			var uri string
+			initFunc := config.DatastoreConfigInitFunc(t,
+				dsconfig.WithRelaxedIsolationLevel(relaxed),
+				dsconfig.WithWriteAcquisitionTimeout(5*time.Second),
+			)
+			ds := b.NewDatastore(t, func(engine, u string) datastore.Datastore {
+				uri = u
+				return initFunc(engine, u)
+			})
+
+			conns := testserver.TestClusterWithDispatch(t, 1, ds, server.WithExperimentalSchemaMode("read-new-write-new"))
+			schemaClient := v1.NewSchemaServiceClient(conns[0])
+
+			_, err := schemaClient.WriteSchema(ctx, &v1.WriteSchemaRequest{
+				Schema: "definition user {}\ndefinition document {\n\trelation viewer: user\n\trelation editor: user\n}",
+			})
+			require.NoError(t, err)
+
+			head, err := ds.HeadRevision(ctx)
+			require.NoError(t, err)
+			require.NotEmpty(t, head.SchemaHash)
+
+			// The relationship write: hold FOR SHARE with the relationship written but not
+			// committed.
+			relWriteInside := make(chan struct{})
+			releaseRelWrite := make(chan struct{})
+			relWriteDone := make(chan error, 1)
+			go func() {
+				_, err := ds.ReadWriteTx(ctx, func(ctx context.Context, rwt datastore.ReadWriteTransaction) error {
+					if err := rwt.WriteRelationships(ctx, []tuple.RelationshipUpdate{
+						tuple.Create(tuple.MustParse("document:doc1#editor@user:tom")),
+					}); err != nil {
+						return err
+					}
+					close(relWriteInside)
+					<-releaseRelWrite
+					return nil
+				}, options.WithSchemaHashPrecondition(head.SchemaHash), options.WithDisableRetries(true))
+				relWriteDone <- err
+			}()
+			<-relWriteInside
+
+			// The schema write removes the relation.
+			schemaWriteDone := make(chan error, 1)
+			go func() {
+				_, err := schemaClient.WriteSchema(ctx, &v1.WriteSchemaRequest{
+					Schema: "definition user {}\ndefinition document {\n\trelation viewer: user\n}",
+				})
+				schemaWriteDone <- err
+			}()
+
+			// Wait for the schema write to be waiting for the lock, which is after its checks at a
+			// snapshot.
+			monitor, err := pgx.Connect(ctx, uri)
+			require.NoError(t, err)
+			t.Cleanup(func() { _ = monitor.Close(context.Background()) })
+			require.Eventually(t, func() bool {
+				var waiting int
+				require.NoError(t, monitor.QueryRow(ctx, `
+					SELECT count(*) FROM pg_stat_activity
+					WHERE wait_event_type = 'Lock' AND query LIKE '%schema_revision%FOR UPDATE%'`).Scan(&waiting))
+				return waiting > 0
+			}, 10*time.Second, 10*time.Millisecond, "the schema write did not wait for the schema lock")
+
+			close(releaseRelWrite)
+			require.NoError(t, <-relWriteDone)
+
+			select {
+			case err := <-schemaWriteDone:
+				require.Error(t, err, "the schema write removed a relation with a relationship under it")
+				require.Equal(t, codes.InvalidArgument, status.Code(err), err.Error())
+				require.Contains(t, err.Error(), "document:doc1#editor@user:tom")
+			case <-time.After(20 * time.Second):
+				t.Fatal("the schema write did not finish")
+			}
+		})
+	}
+}
```

**File**: `internal/services/shared/schema.go` (modified, +137/-32)
```diff
@@ -106,19 +106,68 @@ type AppliedSchemaChanges struct {
 // ApplySchemaChanges applies schema changes found in the validated changes struct, via the specified
 // ReadWriteTransaction.
 func ApplySchemaChanges(ctx context.Context, rwt datalayer.ReadWriteTransaction, caveatTypeSet *caveattypes.TypeSet, validated *ValidatedSchemaChanges) (*AppliedSchemaChanges, error) {
+	return ApplySchemaChangesWithQuerier(ctx, rwt, rwt, caveatTypeSet, validated)
+}
+
+// ApplySchemaChangesWithQuerier applies schema changes like ApplySchemaChanges, but runs the
+// checks for relationships that the changes would orphan against querier instead of rwt.
+func ApplySchemaChangesWithQuerier(ctx context.Context, rwt datalayer.ReadWriteTransaction, querier RelationshipQuerier, caveatTypeSet *caveattypes.TypeSet, validated *ValidatedSchemaChanges) (*AppliedSchemaChanges, error) {
 	ctx, span := tracer.Start(ctx, "schema.ApplySchemaChanges")
 	defer span.End()
-	sr, err := rwt.ReadSchema(ctx)
+	existingCaveats, existingObjectDefs, err := readExistingDefinitions(ctx, rwt)
 	if err != nil {
-		if !errors.Is(err, datastore.ErrSchemaNotFound) {
-			return nil, err
+		return nil, err
+	}
+	return applySchemaChangesOverExisting(ctx, rwt, querier, caveatTypeSet, validated, existingCaveats, existingObjectDefs)
+}
+
+// CheckSchemaChanges runs the checks of ApplySchemaChanges against reader, without writing
+// anything: it fails if the changes would leave relationships without schema. It returns the
+// text of the schema it diffed against, which is empty if there is no schema.
+func CheckSchemaChanges(ctx context.Context, reader datalayer.RevisionedReader, caveatTypeSet *caveattypes.TypeSet, validated *ValidatedSchemaChanges) (string, error) {
+	ctx, span := tracer.Start(ctx, "schema.CheckSchemaChanges")
+	defer span.End()
+	existingCaveats, existingObjectDefs, err := readExistingDefinitions(ctx, reader)
+	if err != nil {
+		return "", err
+	}
+	if _, err := checkSchemaChanges(ctx, reader, caveatTypeSet, validated, existingCaveats, existingObjectDefs); err != nil {
+		return "", err
+	}
+	return ExistingSchemaText(ctx, reader)
+}
+
+// ExistingSchemaText returns the text of the schema reader sees, or an empty string if there
+// is no schema.
+func ExistingSchemaText(ctx context.Context, reader datalayer.RevisionedReader) (string, error) {
+	sr, err := reader.ReadSchema(ctx)
+	if err != nil {
+		if errors.Is(err, datastore.ErrSchemaNotFound) {
+			return "", nil
 		}
-		return ApplySchemaChangesOverExisting(ctx, rwt, caveatTypeSet, validated, nil, nil)
+		return "", err
+	}
+	text, err := sr.SchemaText(ctx)
+	if errors.Is(err, datastore.ErrSchemaNotFound) {
+		return "", nil
+	}
+	return text, err
+}
+
+// readExistingDefinitions returns the caveat and object definitions reader sees. Both are empty
+// if there is no schema.
+func readExistingDefinitions(ctx context.Context, reader datalayer.RevisionedReader) ([]*core.CaveatDefinition, []*core.NamespaceDefinition, error) {
+	sr, err := reader.ReadSchema(ctx)
+	if err != nil {
+		if errors.Is(err, datastore.ErrSchemaNotFound) {
+			return nil, nil, nil
+		}
+		return nil, nil, err
 	}
 
 	existingCaveatDefs, err := sr.ListAllCaveatDefinitions(ctx)
 	if err != nil {
-		return nil, err
+		return nil, nil, err
 	}
 	existingCaveats := make([]*core.CaveatDefinition, 0, len(existingCaveatDefs))
 	for _, caveatDef := range existingCaveatDefs {
@@ -127,14 +176,14 @@ func ApplySchemaChanges(ctx context.Context, rwt datalayer.ReadWriteTransaction,
 
 	existingTypeDefs, err := sr.ListAllTypeDefinitions(ctx)
 	if err != nil {
-		return nil, err
+		return nil, nil, err
 	}
 	existingObjectDefs := make([]*core.NamespaceDefinition, 0, len(existingTypeDefs))
 	for _, typeDef := range existingTypeDefs {
 		existingObjectDefs = append(existingObjectDefs, typeDef.Definition)
 	}
 
-	return ApplySchemaChangesOverExisting(ctx, rwt, caveatTypeSet, validated, existingCaveats, existingObjectDefs)
+	return existingCaveats, existingObjectDefs, nil
 }
 
 // ApplySchemaChangesOverExisting applies schema changes found in the validated changes struct, against
@@ -149,8 +198,29 @@ func ApplySchemaChangesOverExisting(
 	existingCaveats []*core.CaveatDefinition,
 	existingObjectDefs []*core.NamespaceDefinition,
 ) (*AppliedSchemaChanges, error) {
-	ctx, span := tracer.Start(ctx, "schema.ApplySchemaChangesOverExisting")
-	defer span.End()
+	return applySchemaChangesOverExisting(ctx, rwt, rwt, caveatTypeSet, validated, existingCaveats, existingObjectDefs)
+}
+
+// checkedSchemaChanges is the result of checkSchemaChanges.
+type checkedSchemaChanges struct {
+	caveatDefsWithChanges  []*core.CaveatDefinition
+	objectDefsWithChanges  []*core.NamespaceDefinition
+	existingCaveatDefNames *mapz.Set[string]
+	existingObjectDefNames *mapz.Set[string]
+	removedCaveatDefNames  *mapz.Set[string]
+	removedObjectDefNames  *mapz.Set[string]
+}
+
+// checkSchemaChanges diffs the validated changes against the existing definitions and uses

```

**File**: `internal/services/shared/schemaquerier.go` (added, +9/-0)
```diff
@@ -0,0 +1,9 @@
+package shared
+
+import "github.com/authzed/spicedb/pkg/datastore"
+
+// RelationshipQuerier is the part of a reader that the schema change checks use to look for
+// relationships that a change would leave without schema. A datalayer.ReadWriteTransaction is
+// one; the querier from datastore.CreatedRelationshipsReader, which covers only the
+// relationships created after a revision, is another.
+type RelationshipQuerier = datastore.RelationshipQuerier
```

**File**: `internal/services/shared/schemaquerier_test.go` (added, +157/-0)
```diff
@@ -0,0 +1,157 @@
+package shared
+
+import (
+	"context"
+	"testing"
+
+	"github.com/stretchr/testify/require"
+
+	"github.com/authzed/spicedb/internal/datastore/common"
+	"github.com/authzed/spicedb/internal/datastore/dsfortesting"
+	"github.com/authzed/spicedb/internal/datastore/memdb"
+	"github.com/authzed/spicedb/internal/testfixtures"
+	caveattypes "github.com/authzed/spicedb/pkg/caveats/types"
+	"github.com/authzed/spicedb/pkg/datalayer"
+	"github.com/authzed/spicedb/pkg/datastore"
+	"github.com/authzed/spicedb/pkg/datastore/options"
+	"github.com/authzed/spicedb/pkg/schemadsl/compiler"
+	"github.com/authzed/spicedb/pkg/schemadsl/input"
+	"github.com/authzed/spicedb/pkg/tuple"
+)
+
+// sliceQuerier is a RelationshipQuerier over a fixed list of relationships, standing in for the
+// querier over the relationships created after a revision.
+type sliceQuerier []tuple.Relationship
+
+func (q sliceQuerier) QueryRelationships(_ context.Context, filter datastore.RelationshipsFilter, _ ...options.QueryOptionsOption) (datastore.RelationshipIterator, error) {
+	return q.matching(filter.Test), nil
+}
+
+func (q sliceQuerier) ReverseQueryRelationships(_ context.Context, subjectsFilter datastore.SubjectsFilter, _ ...options.ReverseQueryOptionsOption) (datastore.RelationshipIterator, error) {
+	selector := subjectsFilter.AsSelector()
+	return q.matching(func(rel tuple.Relationship) bool { return selector.Test(rel.Subject) }), nil
+}
+
+func (q sliceQuerier) matching(test func(tuple.Relationship) bool) datastore.RelationshipIterator {
+	var matched []tuple.Relationship
+	for _, rel := range q {
+		if test(rel) {
+			matched = append(matched, rel)
+		}
+	}
+	return common.NewSliceRelationshipIterator(matched)
+}
+
+// TestApplySchemaChangesWithQuerier checks that the schema change checks run against the given
+// querier, and not against the transaction.
+func TestApplySchemaChangesWithQuerier(t *testing.T) {
+	const startingSchema = `
+		definition user {}
+
+		definition document {
+			relation viewer: user | user with somecaveat | user:*
+			relation editor: user
+		}
+
+		caveat somecaveat(somecondition int) {
+			somecondition == 42
+		}`
+
+	tcs := []struct {
+		name          string
+		endingSchema  string
+		created       []string
+		expectedError string
+	}{
+		{
+			name: "removed relation with no created relationships",
+			endingSchema: `
+				definition user {}
+				definition document {
+					relation viewer: user | user with somecaveat | user:*
+				}
+				caveat somecaveat(somecondition int) {
+					somecondition == 42
+				}`,
+		},
+		{
+			name: "removed relation with a created relationship under it",
+			endingSchema: `
+				definition user {}
+				definition document {
+					relation viewer: user | user with somecaveat | user:*
+				}
+				caveat somecaveat(somecondition int) {
+					somecondition == 42
+				}`,
+			created:       []string{"document:doc2#editor@user:sarah"},
+			expectedError: "cannot delete relation `editor` in object definition `document`, as at least one relationship exists under it: document:doc2#editor@user:sarah",
+		},
+		{
+			name: "removed allowed type with a created relationship of another type",
+			endingSchema: `
+				definition user {}
+				definition document {
+					relation viewer: user | user:*
+					relation editor: user
+				}
+				caveat somecaveat(somecondition int) {
+					somecondition == 42
+				}`,
+			created: []string{"document:doc2#viewer@user:sarah", "document:doc2#viewer@user:*"},
+		},
+		{
+			name: "removed allowed type with a created relationship of that type",
+			endingSchema: `
+				definition user {}
+				definition document {
+					relation viewer: user | user:*
+					relation editor: user
+				}
+				caveat somecaveat(somecondition int) {
+					somecondition == 42
+				}`,
+			created:       []string{"document:doc2#viewer@user:sarah[somecaveat]"},
+			expectedError: "cannot remove allowed type `user with somecaveat` from relation `viewer` in object definition `document`, as a relationship exists with it: document:doc2#viewer@user:sarah[somecaveat]",
+		},
+	}
+
+	for _, tc := range tcs {
+		t.Run(tc.name, func(t *testing.T) {
+			rawDS, err := dsfortesting.NewMemDBDatastoreForTesting(t, 0, 0, memdb.DisableGC)
+			require.NoError(t, err)
+
+			// The datastore has a relationship under the removed relation. The checks must not
+			// see it: they run only against the created relationships.
+			ds, _ := testfixtures.DatastoreFromSchemaAndTestRelationships(t, rawDS, startingSchema, []tuple.Relationship{
+				tuple.MustParse("document:doc1#editor@user:tom"),
+				tuple.MustParse("document:doc1#viewer@user:tom[somecaveat]"),
+			})
+
+			compiled, err := compiler.Compile(compiler.InputSchema{
+				Source:       input.Source("schema"),
+				SchemaString: tc.endingSchema,
+			}, compiler.AllowUnprefixedObjectType())
+			require.NoError(t, err)
+
+			validated, err := ValidateSchemaChanges(t.Context(), compiled, caveattypes.Default.TypeSet, false,
```

**File**: `internal/services/v1/schema.go` (modified, +82/-1)
```diff
@@ -19,6 +19,7 @@ import (
 	"github.com/authzed/spicedb/internal/services/shared"
 	caveattypes "github.com/authzed/spicedb/pkg/caveats/types"
 	"github.com/authzed/spicedb/pkg/datalayer"
+	"github.com/authzed/spicedb/pkg/datastore"
 	"github.com/authzed/spicedb/pkg/datastore/options"
 	"github.com/authzed/spicedb/pkg/genutil"
 	"github.com/authzed/spicedb/pkg/middleware/consistency"
@@ -156,9 +157,21 @@ func (ss *schemaServer) WriteSchema(ctx context.Context, in *v1.WriteSchemaReque
 		return nil, ss.rewriteError(ctx, err)
 	}
 
+	// Check the changes against the relationships at a snapshot, without holding the schema lock.
+	// Under the lock, only the relationships created since then need to be checked.
+	precheck, err := ss.precheckSchemaChanges(ctx, dl, validated)
+	if err != nil {
+		return nil, ss.rewriteError(ctx, err)
+	}
+
 	var writtenSchemaHash datalayer.SchemaHash
 	revision, err := dl.ReadWriteTx(ctx, func(ctx context.Context, rwt datalayer.ReadWriteTransaction) error {
-		applied, err := shared.ApplySchemaChanges(ctx, rwt, ss.caveatTypeSet, validated)
+		querier, err := precheck.querier(ctx, rwt)
+		if err != nil {
+			return err
+		}
+
+		applied, err := shared.ApplySchemaChangesWithQuerier(ctx, rwt, querier, ss.caveatTypeSet, validated)
 		if err != nil {
 			return err
 		}
@@ -188,6 +201,74 @@ func (ss *schemaServer) WriteSchema(ctx context.Context, in *v1.WriteSchemaReque
 	}, nil
 }
 
+// schemaPrecheck records schema change checks that passed at a revision, without the schema
+// lock.
+type schemaPrecheck struct {
+	// reader lists the relationships created after a revision. It is nil if no checks ran.
+	reader datastore.CreatedRelationshipsReader
+
+	// revision is the revision the checks ran at.
+	revision datastore.Revision
+
+	// schemaText is the text of the schema the changes were diffed against at revision.
+	schemaText string
+}
+
+// precheckSchemaChanges runs the schema change checks against the relationships at the head
+// revision, without holding the schema lock, and returns an error if they fail. It runs no
+// checks if the datastore cannot list the relationships created after a revision, or if
+// relationship writes do not take the schema lock, which is the case when schema is read from
+// legacy storage.
+func (ss *schemaServer) precheckSchemaChanges(ctx context.Context, dl datalayer.DataLayer, validated *shared.ValidatedSchemaChanges) (*schemaPrecheck, error) {
+	ds := datalayer.UnwrapDatastore(dl)
+	if ds == nil {
+		return &schemaPrecheck{}, nil
+	}
+	reader := datastore.UnwrapAs[datastore.CreatedRelationshipsReader](ds)
+	if reader == nil {
+		return &schemaPrecheck{}, nil
+	}
+
+	headRev, schemaHash, err := dl.HeadRevision(ctx)
+	if err != nil {
+		return nil, err
+	}
+	if schemaHash == datalayer.NoSchemaHashInLegacyMode {
+		return &schemaPrecheck{}, nil
+	}
+
+	ctx, span := tracer.Start(ctx, "precheckSchemaChanges")
+	defer span.End()
+	schemaText, err := shared.CheckSchemaChanges(ctx, dl.SnapshotReader(headRev, schemaHash), ss.caveatTypeSet, validated)
+	if err != nil {
+		return nil, err
+	}
+
+	return &schemaPrecheck{reader: reader, revision: headRev, schemaText: schemaText}, nil
+}
+
+// querier returns the querier for the schema change checks under the schema lock, which rwt
+// holds. If the checks passed at an earlier revision against the schema rwt sees, it queries only
+// the relationships created since that revision: rwt holds the lock, so no relationship write
+// can commit until rwt does. Otherwise it is rwt, and every check runs again.
+func (p *schemaPrecheck) querier(ctx context.Context, rwt datalayer.ReadWriteTransaction) (shared.RelationshipQuerier, error) {
+	if p.reader == nil {
+		return rwt, nil
+	}
+
+	// The schema can change between the precheck and taking the lock. The checks depend on the
+	// diff against the existing schema, so they carry over only if it is the same schema.
+	schemaText, err := shared.ExistingSchemaText(ctx, rwt)
+	if err != nil {
+		return nil, err
+	}
+	if schemaText != p.schemaText {
+		return rwt, nil
+	}
+
+	return p.reader.RelationshipsCreatedAfter(p.revision)
+}
+
 func (ss *schemaServer) ReflectSchema(ctx context.Context, req *v1.ReflectSchemaRequest) (*v1.ReflectSchemaResponse, error) {
 	perfinsights.SetInContext(ctx, perfinsights.NoLabels)
 
```

#### Recent Merged Pull Requests:
- **PR #3551** (2026-12-02): chore: make release check failures more legible (@tstirrat15)
- **PR #3550** (2026-12-02): chore: use fake for release test (@tstirrat15)
- **PR #3549** (2026-12-02): chore: fix timing flake (@tstirrat15)
- **PR #3548** (2026-12-02): chore: fix test flake (@tstirrat15)
- **PR #3544** (2026-12-01): test: deflake TestGenerateVariantWithMutationKindWeight (@ostafen)
- **PR #3541** (2026-12-01): fix(cmd): treat a stop before Serve as a clean gRPC shutdown (@nikolauspschuetz)

---

## 3. Empirical Evidence & Compliance Certification
- **Evidence Provenance**: Fetched directly from verified official GitHub REST API.
- **Zero Disk Footprint**: 0 bytes of unnecessary repository bloat stored locally.
- **TOS & Free-Tier Adherence**: Request pace complied with public API guidelines without fee, penalty, or unauthorized scraping.

---

## 4. Promotion & Integration Status
- **Status**: HARVESTED_DEEP_FORENSIC
- **Master Brain Sync**: Auto-committed to local/remote Master Brain repository.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
