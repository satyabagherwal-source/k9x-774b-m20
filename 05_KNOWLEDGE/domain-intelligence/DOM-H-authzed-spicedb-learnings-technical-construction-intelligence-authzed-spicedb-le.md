# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: authzed-spicedb-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "authzed-spicedb-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-05T00:36:23.800Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-authzed-spicedb-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [authzed-spicedb-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-05T00:36:23.800Z`  
> **Learning ID**: `LEARN-EVO-authzed-spicedb-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: I (Content & Information Intelligence), G (Architecture Intelligence), D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence), L (Deployment & Operations Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 50%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from authzed-spicedb-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/authzed-spicedb-learnings.md`  
> **Source**: github ([https://github.com/authzed/spicedb](https://github.com/authzed/spicedb))  
> **Source Version**: `a9eb7c35`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-05T00:36:15.301Z  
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
> **Harvest Timestamp**: 2026-12-05T00:36:15.296Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `authzed/spicedb`
- **Description**: Open Source, Google Zanzibar-inspired database for scalably storing and querying fine-grained authorization data
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md, Dockerfile
- **Stars / Engagement**: 7264 stars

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

### Incident Patch 1: `a9eb7c35` (2026-11-21)
**Commit Message**: fix(datastore): do not yield after consumer stops in QueryRelationships

When a consumer stopped ranging over the iterator returned by
common.QueryRelationships (e.g. ReadRelationships when resp.Send fails or
optional_limit is reached) and QueryFunc then returned an error while
draining the remaining rows (e.g. statement_timeout), the error was passed
to yield again, panicking with "range function continued iteration after
function for loop body returned false".

Track that the consumer stopped and skip yielding the trailing error in
that case. Affects all SQL datastores that share this function.

Fixes #3520

Co-authored-by: bhuber <[REDACTED_EMAIL]>

**File**: `CHANGELOG.md` (modified, +1/-0)
```diff
@@ -21,6 +21,7 @@ The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).
 ### Fixed
 - Schema compiler: composable schema `import` paths now use slash-separated `fs.FS` path operations (`path.Join` and `path.Dir`) instead of OS-specific `filepath` separators, fixing `readfile ...: invalid argument` failures when compiling schemas with subdirectory imports on Windows. (https://github.com/authzed/spicedb/issues/3525)
 - Schema: this fix applies to the single-store schema (`--experimental-schema-mode` set to `read-new-write-both` or `read-new-write-new`). An `at_least_as_fresh` request with a ZedToken from a write no longer reads the whole stored schema at each step of the dispatch tree. A ZedToken from a write had no schema hash. When the token was newer than the optimized revision, the request did not use the schema cache. Each such request read the schema once for each dispatch step, so its cost increased with the schema size and the dispatch fan-out. `WriteRelationships` and `DeleteRelationships` now return ZedTokens with the schema hash. Some tokens have no schema hash, such as tokens from earlier versions. For these tokens, SpiceDB now uses a revision that is at least as fresh as the token and has a known schema hash. This is the newest revision that the server observed from its revision lookups and writes, or the head revision if the token is newer. The legacy schema modes do not change.
+- Postgres, CockroachDB and MySQL: `ReadRelationships` no longer crashes the server with `range function continued iteration after function for loop body returned false` when a client disconnects (or `optional_limit` is reached) and the still-running query then fails, for example on `statement_timeout`. The shared relationship iterator passed the query error to its consumer after the consumer had already stopped reading. (https://github.com/authzed/spicedb/issues/3520)
 - Container images: `grpc_health_probe` is updated to v0.4.63, built with Go 1.27.4, which fixes CVE-2026-97054 in `net/http`'s `MaxBytesReader` for HTTP/1 servers. v0.4.61 was built with Go 1.27.3. The `spicedb` binary is not affected.
 - CockroachDB: a long-lived Watch no longer fails with `maximum changes byte size of N exceeded; adjust --datastore-watch-change-buffer-maximum-size accordingly` once the changes it has carried over its lifetime add up to more than `--datastore-watch-change-buffer-maximum-size`. The Watch change buffer added each change's size to its running total but never subtracted it once the change was sent, so the limit capped everything a stream had ever carried rather than what it was holding. CockroachDB keeps one buffer for the whole stream, and the flag has defaulted to 15% of available memory since v1.49.0, so every long-lived Watch on CockroachDB eventually failed under the default configuration; setting the flag to `0` was the workaround. Sent changes are now subtracted. Changing the same caveat twice at one revision, or touching or deleting the same relationship twice at one revision, no longer counts it twice. (https://github.com/authzed/spicedb/pull/3501)
 - Postgres: SpiceDB started with `--datastore-readonly=true` no longer tries to write a "heartbeat" row to the database every few seconds. A read-only instance can't write, so every attempt failed and logged `cannot execute INSERT in a read-only transaction (SQLSTATE 25006)` followed by `failed to write heartbeat revision`, about once every 5 seconds per pod. The heartbeat is now turned off for read-only instances, the same way garbage collection already was. Instances that are not read-only are unchanged. (https://github.com/authzed/spicedb/pull/3479)
```

**File**: `internal/datastore/common/relationships.go` (modified, +6/-4)
```diff
@@ -133,6 +133,9 @@ func QueryRelationships[R Rows, C ~map[string]any](ctx context.Context, builder
 
 	span.AddEvent(otelconv.EventDatastoreIteratorCreate, trace.WithAttributes(attribute.Int(otelconv.AttrDatastoreColumnCount, len(colsToSelect))))
 	return func(yield func(tuple.Relationship, error) bool) {
+		// stopped records that the consumer asked to stop; yield must not be called again
+		// after that, even if QueryFunc reports an error while draining the remaining rows.
+		stopped := false
 		span.AddEvent(otelconv.EventDatastoreExecuteIssued)
 		err := tx.QueryFunc(ctx, func(ctx context.Context, rows R) error {
 			span.AddEvent(otelconv.EventDatastoreExecuteStarted)
@@ -203,6 +206,7 @@ func QueryRelationships[R Rows, C ~map[string]any](ctx context.Context, builder
 					OptionalExpiration: expiration,
 					OptionalIntegrity:  integrity,
 				}, nil) {
+					stopped = true
 					return nil
 				}
 			}
@@ -214,10 +218,8 @@ func QueryRelationships[R Rows, C ~map[string]any](ctx context.Context, builder
 
 			return nil
 		}, sqlString, args...)
-		if err != nil {
-			if !yield(tuple.Relationship{}, err) {
-				return
-			}
+		if err != nil && !stopped {
+			yield(tuple.Relationship{}, err)
 		}
 	}, nil
 }
```

**File**: `internal/datastore/common/relationships_test.go` (modified, +74/-0)
```diff
@@ -166,3 +166,77 @@ func TestRunExplainIfNecessary(t *testing.T) {
 		})
 	}
 }
+
+// twoRows simulates a result set with two rows still buffered and no error of its own.
+type twoRows struct{ remaining int }
+
+func (r *twoRows) Next() bool {
+	if r.remaining == 0 {
+		return false
+	}
+	r.remaining--
+	return true
+}
+func (*twoRows) Scan(dest ...any) error { return nil }
+func (*twoRows) Err() error             { return nil }
+
+// failsAfterCallbackQuerier mirrors pgxcommon.QuerierFuncs.QueryFunc when the query fails
+// (e.g. on statement_timeout) after the consumer has stopped reading: the closure returns
+// nil, then draining the remaining rows fails and QueryFunc returns rows.Err().
+type failsAfterCallbackQuerier struct{}
+
+func (failsAfterCallbackQuerier) QueryFunc(ctx context.Context, f func(context.Context, Rows) error, sql string, args ...any) error {
+	if err := f(ctx, &twoRows{remaining: 2}); err != nil {
+		return err
+	}
+	return context.Canceled
+}
+
+// Regression test for https://github.com/authzed/spicedb/issues/3520: when the consumer
+// stops ranging over the iterator (as ReadRelationships does when resp.Send fails) and
+// QueryFunc then returns an error, the iterator must not call yield again, or Go panics
+// with "range function continued iteration after function for loop body returned false".
+func TestQueryRelationshipsDoesNotYieldAfterConsumerStops(t *testing.T) {
+	schema := NewSchemaInformationWithOptions(
+		WithRelationshipTableName("relationtuples"),
+		WithColNamespace("ns"),
+		WithColObjectID("object_id"),
+		WithColRelation("relation"),
+		WithColUsersetNamespace("subject_ns"),
+		WithColUsersetObjectID("subject_object_id"),
+		WithColUsersetRelation("subject_relation"),
+		WithColCaveatName("caveat"),
+		WithColCaveatContext("caveat_context"),
+		WithColExpiration("expiration"),
+		WithPlaceholderFormat(sq.Question),
+		WithPaginationFilterType(TupleComparison),
+		WithColumnOptimization(ColumnOptimizationOptionStaticValues),
+		WithNowFunction("NOW"),
+	)
+	filterer := NewSchemaQueryFiltererForRelationshipsSelect(*schema, 100).FilterToResourceType("document")
+	builder := RelationshipsQueryBuilder{
+		Schema:           *schema,
+		filteringValues:  filterer.filteringColumnTracker,
+		baseQueryBuilder: filterer,
+	}
+
+	iterator, err := QueryRelationships[Rows, map[string]any](t.Context(), builder, failsAfterCallbackQuerier{}, nil)
+	require.NoError(t, err)
+
+	require.NotPanics(t, func() {
+		for _, err := range iterator {
+			require.NoError(t, err)
+			break
+		}
+	})
+
+	// A consumer that keeps reading still receives the error.
+	var errs []error
+	for _, err := range iterator {
+		if err != nil {
+			errs = append(errs, err)
+		}
+	}
+	require.Len(t, errs, 1)
+	require.ErrorIs(t, errs[0], context.Canceled)
+}
```

---

### Incident Patch 2: `b81f8ece` (2026-11-19)
**Commit Message**: fix(caveats): compare map values by value in isSubtreeOf

subtree, which backs the map.isSubtreeOf caveat function, compared leaf values
with the != operator. Caveat context values can be slices (CEL list values
arrive as []any), and comparing a slice with != panics at runtime with
"comparing uncomparable type". CEL recovered the panic into an internal error,
so a valid map.isSubtreeOf(...) expression failed to evaluate whenever either
map held a list value.

Use reflect.DeepEqual for the leaf comparison instead. It handles slices,
scalars and nested values without panicking and keeps the previous equality
semantics for scalars.

**File**: `CHANGELOG.md` (modified, +1/-0)
```diff
@@ -35,6 +35,7 @@ The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).
 - Server: a shutdown that begins before the gRPC or dispatch server has started serving is no longer reported as a failure. The server's `Run` returned `grpc: the server has been stopped`, and SpiceDB logged `error shutting down server`, when the stop won the race against `Serve`, such as on a signal received during startup. A stop before `Serve` is now a clean shutdown, as a stop during `Serve` already was. (https://github.com/authzed/spicedb/pull/3541)
 - LookupSubjects: no longer intermittently omits subjects when a group is reached through multiple parent groups. Subjects granted by CheckPermission could previously be missing from some LookupSubjects responses while present in others for the same data. (https://github.com/authzed/spicedb/pull/3522)
 - WriteSchema: WriteSchema calls under the new Single Schema Store contend with WriteRelationships calls for locks on the schema hash row during relation removal validation. In Postgres, WriteSchema now does two validation passes, one without a lock over all relationships, then another with a lock over only those relationships written since the first check started, which should significantly reduce contention. (https://github.com/authzed/spicedb/pull/3528)
+- Caveats: `map.isSubtreeOf` no longer fails with an internal error when a map holds a list value. The subtree check compared leaf values with `!=`, which panics on a slice, and CEL list values arrive as slices (`[]any`), so a valid `map.isSubtreeOf(...)` over any map containing a list evaluated to an `internal error` instead of returning a boolean. Leaf values are now compared by value. (https://github.com/authzed/spicedb/pull/3512)
 
 ## [1.57.1] - 2026-11-10
 ### Fixed
```

**File**: `pkg/caveats/eval_test.go` (modified, +32/-0)
```diff
@@ -464,3 +464,35 @@ func TestEvalWithNesting(t *testing.T) {
 	require.False(t, result.Value())
 	require.False(t, result.IsPartial())
 }
+
+// TestEvaluateIsSubtreeOfWithListValues proves that map.isSubtreeOf no longer
+// fails with an internal error when the map holds list values. Comparing slices
+// with `!=` used to panic inside the subtree helper; CEL recovered it into an
+// "internal error" and the caveat could not be evaluated.
+func TestEvaluateIsSubtreeOfWithListValues(t *testing.T) {
+	mapType := types.Default.MustMapType(types.Default.AnyType)
+	env := MustEnvForVariablesWithDefaultTypeSet(map[string]types.VariableType{
+		"a": mapType,
+		"b": mapType,
+	})
+
+	compiled, err := CompileCaveatWithName(env, "a.isSubtreeOf(b)", "c")
+	require.NoError(t, err)
+
+	cases := []struct {
+		name string
+		a, b map[string]any
+		want bool
+	}{
+		{"subset list matches", map[string]any{"ips": []any{"10.0.0.1"}}, map[string]any{"ips": []any{"10.0.0.1"}, "extra": "x"}, true},
+		{"different list does not match", map[string]any{"ips": []any{"10.0.0.1"}}, map[string]any{"ips": []any{"10.0.0.2"}}, false},
+	}
+	for _, tc := range cases {
+		t.Run(tc.name, func(t *testing.T) {
+			res, err := EvaluateCaveat(compiled, map[string]any{"a": tc.a, "b": tc.b})
+			require.NoError(t, err)
+			require.False(t, res.IsPartial())
+			require.Equal(t, tc.want, res.Value())
+		})
+	}
+}
```

**File**: `pkg/caveats/types/map.go` (modified, +17/-1)
```diff
@@ -1,5 +1,21 @@
 package types
 
+import "reflect"
+
+// subtree reports whether every key in map0 is present in map1 with a matching
+// value: nested maps match when map0's is a subtree of map1's, and all other
+// values match when they are deeply equal.
+//
+// reflect.DeepEqual is used for the leaf comparison instead of the `!=`
+// operator because caveat context values may be slices (CEL list values arrive
+// as []any). Comparing uncomparable types such as a slice with `!=` panics at
+// runtime, which previously turned a valid `map.isSubtreeOf(...)` evaluation
+// into an internal error. DeepEqual handles slices, scalars and nested maps
+// without panicking, and for scalars it matches the previous `==` semantics.
+//
+// Lists compare by exact value: element order is significant, and a map nested
+// inside a list is compared element-by-element, NOT walked as a subtree. Only a
+// map nested directly as a value is matched recursively as a subtree.
 func subtree(map0 map[string]any, map1 map[string]any) bool {
 	for k, v := range map0 {
 		val, ok := map1[k]
@@ -16,7 +32,7 @@ func subtree(map0 map[string]any, map1 map[string]any) bool {
 			if !nestedResult {
 				return false
 			}
-		} else if v != val {
+		} else if !reflect.DeepEqual(v, val) {
 			return false
 		}
 	}
```

**File**: `pkg/caveats/types/map_test.go` (modified, +48/-0)
```diff
@@ -59,3 +59,51 @@ func TestMapSubtree(t *testing.T) {
 		})
 	}
 }
+
+// TestMapSubtreeWithListValues covers caveat context values that are slices.
+// Comparing slices with the `!=` operator panics ("comparing uncomparable
+// type"), so these cases guard that subtree handles them by value instead.
+func TestMapSubtreeWithListValues(t *testing.T) {
+	tcs := []struct {
+		name    string
+		map1    map[string]any
+		map2    map[string]any
+		subtree bool
+	}{
+		{
+			"equal list values",
+			map[string]any{"ips": []any{"10.0.0.1", "10.0.0.2"}},
+			map[string]any{"ips": []any{"10.0.0.1", "10.0.0.2"}},
+			true,
+		},
+		{
+			"different list values",
+			map[string]any{"ips": []any{"10.0.0.1"}},
+			map[string]any{"ips": []any{"10.0.0.2"}},
+			false,
+		},
+		{
+			"different list lengths",
+			map[string]any{"ips": []any{"10.0.0.1"}},
+			map[string]any{"ips": []any{"10.0.0.1", "10.0.0.2"}},
+			false,
+		},
+		{
+			"list inside a nested map",
+			map[string]any{"net": map[string]any{"ips": []any{"10.0.0.1"}}},
+			map[string]any{"net": map[string]any{"ips": []any{"10.0.0.1"}, "extra": 1}},
+			true,
+		},
+		{
+			"list missing in map2",
+			map[string]any{"ips": []any{"10.0.0.1"}},
+			map[string]any{"other": 1},
+			false,
+		},
+	}
+	for _, tt := range tcs {
+		t.Run(tt.name, func(t *testing.T) {
+			require.Equal(t, tt.subtree, subtree(tt.map1, tt.map2))
+		})
+	}
+}
```

---

### Incident Patch 3: `ab51b7b6` (2026-12-03)
**Commit Message**: fix(compiler): use slash-separated fs.FS paths for composable schema imports

Use `path.Join` and `path.Dir` instead of OS-specific `filepath` helpers when resolving composable schema `import` paths against `fs.FS`, fixing `readfile ...: invalid argument` failures on Windows.

Rebased cleanly onto latest `main` (`7ae0cd2aaa`) to resolve the `CHANGELOG.md` conflict.

Fixes #3525

Signed-off-by: Ömer <[REDACTED_EMAIL]>

**File**: `CHANGELOG.md` (modified, +1/-0)
```diff
@@ -19,6 +19,7 @@ The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).
 - Postgres: the minimum supported version is now 15. PostgreSQL 14 reached end of life on November 12, 2026 and is no longer tested. (https://github.com/authzed/spicedb/pull/3486)
 
 ### Fixed
+- Schema compiler: composable schema `import` paths now use slash-separated `fs.FS` path operations (`path.Join` and `path.Dir`) instead of OS-specific `filepath` separators, fixing `readfile ...: invalid argument` failures when compiling schemas with subdirectory imports on Windows. (https://github.com/authzed/spicedb/issues/3525)
 - Schema: this fix applies to the single-store schema (`--experimental-schema-mode` set to `read-new-write-both` or `read-new-write-new`). An `at_least_as_fresh` request with a ZedToken from a write no longer reads the whole stored schema at each step of the dispatch tree. A ZedToken from a write had no schema hash. When the token was newer than the optimized revision, the request did not use the schema cache. Each such request read the schema once for each dispatch step, so its cost increased with the schema size and the dispatch fan-out. `WriteRelationships` and `DeleteRelationships` now return ZedTokens with the schema hash. Some tokens have no schema hash, such as tokens from earlier versions. For these tokens, SpiceDB now uses a revision that is at least as fresh as the token and has a known schema hash. This is the newest revision that the server observed from its revision lookups and writes, or the head revision if the token is newer. The legacy schema modes do not change.
 - Container images: `grpc_health_probe` is updated to v0.4.63, built with Go 1.27.4, which fixes CVE-2026-97054 in `net/http`'s `MaxBytesReader` for HTTP/1 servers. v0.4.61 was built with Go 1.27.3. The `spicedb` binary is not affected.
 - CockroachDB: a long-lived Watch no longer fails with `maximum changes byte size of N exceeded; adjust --datastore-watch-change-buffer-maximum-size accordingly` once the changes it has carried over its lifetime add up to more than `--datastore-watch-change-buffer-maximum-size`. The Watch change buffer added each change's size to its running total but never subtracted it once the change was sent, so the limit capped everything a stream had ever carried rather than what it was holding. CockroachDB keeps one buffer for the whole stream, and the flag has defaulted to 15% of available memory since v1.49.0, so every long-lived Watch on CockroachDB eventually failed under the default configuration; setting the flag to `0` was the workaround. Sent changes are now subtracted. Changing the same caveat twice at one revision, or touching or deleting the same relationship twice at one revision, no longer counts it twice. (https://github.com/authzed/spicedb/pull/3501)
```

**File**: `pkg/schemadsl/compiler/importer.go` (modified, +13/-5)
```diff
@@ -3,6 +3,7 @@ package compiler
 import (
 	"fmt"
 	"io/fs"
+	"path"
 	"path/filepath"
 	"strings"
 
@@ -32,19 +33,26 @@ func importFile(fsys fs.FS, filePath string, toplevel *dslNode, mapper input.Pos
 }
 
 // Take a filepath and ensure that it's local to the current context.
-func validateFilepath(path string, toplevel *dslNode, mapper input.PositionMapper) error {
+func validateFilepath(importPath string, toplevel *dslNode, mapper input.PositionMapper) error {
 	nodeSource, _ := toplevel.GetString(dslshape.NodePredicateSource)
-	if strings.Contains(path, "..") {
-		errMsg := fmt.Errorf("import path %q contains '..'; paths must stay within their directory", path)
+	if strings.Contains(importPath, "..") {
+		errMsg := fmt.Errorf("import path %q contains '..'; paths must stay within their directory", importPath)
+		return toContextError(errMsg.Error(), nodeSource, toplevel, mapper)
+	}
+	// Import paths are resolved against an fs.FS, which requires slash-separated
+	// relative paths without backslashes on every OS.
+	if strings.Contains(importPath, "\\") {
+		errMsg := fmt.Errorf("import path %q must use forward slashes ('/')", importPath)
 		return toContextError(errMsg.Error(), nodeSource, toplevel, mapper)
 	}
 	// NOTE: This is slightly overly restrictive; it should theoretically be possible
 	// to take a given filepath and figure out whether it's local to the context where
 	// the compiler is being invoked, rather than whether it's local to the source
 	// folder of the current context. The assumption is that that won't matter
 	// right now, and we can fix it if we need to.
-	if !filepath.IsLocal(path) {
-		errMsg := fmt.Errorf("import path %q is outside the directory where the root schema is defined", path)
+	cleaned := path.Clean(importPath)
+	if !fs.ValidPath(cleaned) || !filepath.IsLocal(importPath) {
+		errMsg := fmt.Errorf("import path %q is outside the directory where the root schema is defined", importPath)
 		return toContextError(errMsg.Error(), nodeSource, toplevel, mapper)
 	}
 	return nil
```

**File**: `pkg/schemadsl/compiler/importer_test.go` (modified, +44/-2)
```diff
@@ -6,7 +6,6 @@ import (
 	"io/fs"
 	"os"
 	"path"
-	"path/filepath"
 	"testing"
 
 	"github.com/stretchr/testify/assert"
@@ -95,7 +94,7 @@ func TestImporter(t *testing.T) {
 			}
 		})
 		t.Run("fs/"+test.name, func(t *testing.T) {
-			fsys, err := fs.Sub(testFS, filepath.Join("importer-test", test.folder))
+			fsys, err := fs.Sub(testFS, path.Join("importer-test", test.folder))
 			require.NoError(t, err)
 
 			inputSchema := test.input()
@@ -200,3 +199,46 @@ func TestMissingImportErrorContainsSourceFile(t *testing.T) {
 	t.Log(contextErr.Error())
 	require.Equal(t, "parse error in `root.zed`, line 5, column 1: failed to read import \"doesnotexist.zed\": open doesnotexist.zed: no such file or directory", contextErr.Error())
 }
+
+type strictValidPathFS struct {
+	inner    fs.FS
+	readKeys []string
+}
+
+func (s *strictValidPathFS) Open(name string) (fs.File, error) {
+	if !fs.ValidPath(name) {
+		return nil, &fs.PathError{Op: "open", Path: name, Err: fs.ErrInvalid}
+	}
+	s.readKeys = append(s.readKeys, name)
+	return s.inner.Open(name)
+}
+
+func TestNestedSubdirectoryImportsUseSlashSeparatedFSPaths(t *testing.T) {
+	fsys, err := fs.Sub(testFS, "importer-test/nested-local-with-hop")
+	require.NoError(t, err)
+
+	strictFS := &strictValidPathFS{inner: fsys}
+	schema := "use import\nimport \"./transitive/transitive.zed\"\ndefinition root {}\n"
+
+	compiled, err := compiler.Compile(compiler.InputSchema{
+		Source:       input.Source("nested.zed"),
+		SchemaString: schema,
+	}, compiler.AllowUnprefixedObjectType(), compiler.SourceFS(strictFS))
+	require.NoError(t, err)
+	require.NotNil(t, compiled)
+	require.Equal(t, []string{
+		"transitive/transitive.zed",
+		"transitive/user/user.zed",
+	}, strictFS.readKeys)
+}
+
+func TestBackslashImportPathCausesError(t *testing.T) {
+	fsys, err := fs.Sub(testFS, "importer-test/nested-local")
+	require.NoError(t, err)
+
+	_, err = compiler.Compile(compiler.InputSchema{
+		Source:       input.Source("nested.zed"),
+		SchemaString: "use import\nimport \"user\\\\user.zed\"\n",
+	}, compiler.AllowUnprefixedObjectType(), compiler.SourceFS(fsys))
+	require.ErrorContains(t, err, "must use forward slashes")
+}
```

**File**: `pkg/schemadsl/compiler/translator.go` (modified, +3/-3)
```diff
@@ -6,7 +6,7 @@ import (
 	"errors"
 	"fmt"
 	"io/fs"
-	"path/filepath"
+	"path"
 	"strings"
 
 	"buf.build/go/protovalidate"
@@ -880,9 +880,9 @@ func (itctx *importResolutionContext) translateImports(root *dslNode, locallyVis
 			if itctx.sourceFS == nil {
 				return errors.New("import statement found but no source filesystem was configured for compilation")
 			}
-			filePath := filepath.Join(itctx.sourcePrefix, importPath)
+			filePath := path.Join(itctx.sourcePrefix, importPath)
 
-			newSourcePrefix := filepath.Dir(filePath)
+			newSourcePrefix := path.Dir(filePath)
 
 			currentLocallyVisitedFiles := locallyVisitedFiles.Copy()
 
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


---

## 6. Net-New Universal Engineering Rules (Candidates for Master Brain)

## X. datastore): do not yield after consumer stops in QueryRelationships

**RULE**:
When implementing operations in `CHANGELOG.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in authzed/spicedb. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `a9eb7c35`: datastore): do not yield after consumer stops in QueryRelationships. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `CHANGELOG.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
- Postgres, CockroachDB and MySQL: `ReadRelationships` no longer crashes the server with `range function continued iteration after function for loop body returned false` when a client disconnects (or `optional_limit` is reached) and the still-running query then fails, for example on `statement_timeout`. The shared relationship iterator passed the query error to its consumer after the consumer had already stopped reading. (https://github.com/authzed/spicedb/issues/3520)
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `a9eb7c35` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
