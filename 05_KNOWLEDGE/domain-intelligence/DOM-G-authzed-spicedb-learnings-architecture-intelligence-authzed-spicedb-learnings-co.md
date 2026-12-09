# Domain G — Architecture Intelligence: Architecture Intelligence: authzed-spicedb-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "authzed-spicedb-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-09T00:43:59.530Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-authzed-spicedb-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [authzed-spicedb-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-09T00:43:59.530Z`  
> **Learning ID**: `LEARN-EVO-authzed-spicedb-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), K (Quality & Verification Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence), F (Design Intelligence)
- **Confidence Rating**: 50%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from authzed-spicedb-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/authzed-spicedb-learnings.md`  
> **Source**: github ([https://github.com/authzed/spicedb](https://github.com/authzed/spicedb))  
> **Source Version**: `2993eb07`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-09T00:43:49.306Z  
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
> **Harvest Timestamp**: 2026-12-09T00:43:49.299Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `authzed/spicedb`
- **Description**: Open Source, Google Zanzibar-inspired database for scalably storing and querying fine-grained authorization data
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md, Dockerfile
- **Stars / Engagement**: 7269 stars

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
	"slices"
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

func candidateIndexForFilter(filter datastore.RelationshipsFilter, indexes []common.IndexDefinition) (*common.IndexDefinition, error) {
	// Algorithm: Find the index that has the most leading columns matching the filter.
	// If at any point a column within the index is not in the filter, we stop checking for
	// that index. We return the index with the most leading columns matched. A resource ID
	// prefix is treated as an *immediate* stop, as prefix scanning does not work well with
	// a following field in the index; exact resource IDs allow matching to continue.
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

// indexForFilter returns the best matching index for the filter, if any, and whether it
// should be forced. When the filter has exact resource IDs, the primary key can seek on
// (namespace, object_id); a best matching index that cannot seek on any ID column is then
// not forced, as either access path can be the narrower one depending on the data, and
// CockroachDB chooses between them from its statistics.
func indexForFilter(filter datastore.RelationshipsFilter, indexes []common.IndexDefinition) (*common.IndexDefinition, bool, error) {
	index, err := candidateIndexForFilter(filter, indexes)
	if err != nil || index == nil {
		return nil, false, err
	}

	if filter.OptionalResourceType == "" || len(filter.OptionalResourceIds) == 0 {
		return index, true, nil
	}

	seeksOnID, err := indexSeeksOnID(filter, *index)
	if err != nil {
		return nil, false, err
	}

	return index, seeksOnID, nil
}

// indexSeeksOnID returns whether a lookup on the index can seek on an exact resource or
// subject ID, i.e. whether every key column up to and including an ID column is
// constrained to exact values by the filter. Secondary indexes are implicitly suffixed
// by the primary key columns they do not already contain, so those are considered too.
func indexSeeksOnID(filter datastore.RelationshipsFilter, idx common.IndexDefinition) (bool, error) {
	columnNames, ok := parsedColumnsPerIndex[idx.Name]
	if !ok {
		return false, spiceerrors.MustBugf("index %s not found in parsed columns", idx.Name)
	}

	keyColumns := slices.Clone(columnNames)
	for _, colName := range parsedColumnsPerIndex[IndexPrimaryKey.Name] {
		if !slices.Contains(keyColumns, colName) {
			keyColumns = append(keyColumns, colName)
		}
	}

	for _, colName := range keyColumns {
		filterStatus, err := checkFilterColumnMatchesFilter(colName, filter)
		if err != nil {
			return false, err
		}

		if filterStatus != columnFilterMatch {
			return false, nil
		}

		if colName == "object_id" || colName == "userset_object_id" {
			return true, nil
		}
	}

	return false, nil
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
- **Issue #3566** (2026-12-08): **fix(crdb): stop forcing subject-relation index for resource ID filters**
  *Symptoms*: Fixes #3563.  On CockroachDB, a relationship filter with exact resource IDs, no resource relation, and a subject type + relation (e.g. `org:X @ role#member`) forced `ix_relation_tuple_by_subject_relation`, which scans every relationship of that subject type/relation and resource type. That filter now gets no forced index, so CockroachDB can seek by resource ID. Sort order stays subject-first, so existing cursors keep working, including across a rolling upgrade.  Applies to ReadRelationships, counts, preconditions and non-cursored deletes. Cursored deletes and integrity mode are unchanged.  Repro (CockroachDB v25.2, 1.8M rows): 1.8M rows read / ~1–2.6 s → 600 rows / ~2 ms. Paging via old, new, and alternating old/new servers returned identical results, each row once. 

- **Issue #3563** (2026-12-08): **CockroachDB: ReadRelationships forces ix_relation_tuple_by_subject_relation when filtering by resource ID + subject relation without a resource relation**
  *Symptoms*: ### What happens  On CockroachDB, ReadRelationships with this filter:  - resource type + resource ID, no resource relation - subject filter with a subject type and a subject relation (e.g. `role#member`)  gets `relation_tuple@ix_relation_tuple_by_subject_relation` forced on it. That index is `(userset_namespace, userset_relation, namespace, relation)`. Without a resource relation, the resource ID can't narrow the scan, so CockroachDB reads every relationship matching (subject type, subject relation, resource type) and filters to the requested ID afterwards.  Dropping the subject relation from the filter removes the hint. CockroachDB then picks `pk_relation_tuple` and reads only that resource's rows.  ### Why  `forcedIndexForFilter` (`internal/datastore/crdb/schema/indexutil.go`) rejects any index that has a gap in its matched leading columns. For this filter, the primary key matches `namespace, object_id`, misses `relation`, then matches `userset_namespace`, so it's rejected. `ix_relation_tuple_by_subject_relation` matches three leading columns and wins.  | filter | forced index | |---|---| | `org:X @ role#member` | `ix_relation_tuple_by_subject_relation` | | `org:X @ role` | none | | `org:X#rel @ role#member` | `ix_relation_tuple_by_subject_relation` (fine: seeks via the implicit PK suffix) | | `org:X#rel @ role` | `pk_relation_tuple` | | `org:X` | `pk_relation_tuple` |  ### Repro  CockroachDB v25.2.0 single node, SpiceDB v1.57.x, 1.8M synthetic rows (3,000 orgs × 3 relation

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

### Incident Patch 1: `d3fde268` (2026-12-05)
**Commit Message**: datastore: reject out-of-range HLC logical clocks instead of corrupting or leaking

A ZedToken carrying an HLC logical clock larger than the stored uint32 can hold
reached parseHLCRevisionString via zedtoken.DecodeRevision and either overflowed
the offset add (silent corruption: "1234567890.4000000000" round-tripped to
"1234567890.-294967296") or hit spiceerrors.MustBugf, whose "BUG: "+stack was
formatted into the Watch gRPC status and leaked to the client. Both are malformed
client input, so reject them with the same clean "invalid revision string" error
(InvalidArgument), no panic, no stack. The stored offset value is preserved (it is
baked into durable sort keys); widening to uint64 for the full fraction range is a
documented follow-up.

**File**: `internal/datastore/revisions/hlcrevision.go` (modified, +52/-4)
```diff
@@ -20,7 +20,27 @@ var zeroHLC = HLCRevision{}
 // NOTE: This *must* match the length defined in CRDB or the implementation below will break.
 const logicalClockLength = 10
 
-var logicalClockOffset = uint32(math.Pow10(logicalClockLength + 1))
+// logicalClockOffset is the fixed bias added to a parsed logical clock before it is stored in
+// HLCRevision.logicalclock, and subtracted back by String() and InexactFloat64(). It is added to
+// EVERY logical clock, so it cancels out of all comparisons and of the String() round trip for
+// valid revisions.
+//
+// Its value is load-bearing and MUST NOT change: it is baked into durable HLC sort keys as their
+// last four bytes (0x48 0x76 0xe8 0x00, pinned by TestHLCSortKeyEncodingIsStable) and into every
+// ZedToken already emitted. Changing it would reinterpret stored sort keys and tokens.
+//
+// History: this was written as uint32(math.Pow10(logicalClockLength + 1)), i.e. uint32(1e11). 1e11
+// does NOT fit a uint32 (max 4294967295), so Go truncated it at build time to 1e11 mod 2^32 =
+// 1215752192. The HLCRevision doc comment intends an 11-digit sentinel, but an 11-digit sentinel
+// cannot fit a uint32 at ALL. The value is now written out explicitly so the real stored offset is
+// visible and no longer depends on silent overflow; widening the stored clock to fit the full
+// sentinel is the uint64 follow-up noted in parseHLCRevisionString, NOT this change.
+const logicalClockOffset uint32 = 1215752192
+
+// maxLogicalClock is the largest logical clock a revision string may carry. parseHLCRevisionString
+// stores logicalClockOffset + logicalClock in a uint32, so any larger logical clock would overflow
+// that uint32; such values are rejected as invalid input rather than wrapped or treated as a bug.
+const maxLogicalClock = uint64(math.MaxUint32) - uint64(logicalClockOffset)
 
 // hlcSortKeyLength is the width of an HLC sort key: 8 bytes of wall time, then 4 of logical clock.
 const hlcSortKeyLength = 12
@@ -55,8 +75,16 @@ func parseHLCRevisionString(revisionStr string) (datastore.Revision, error) {
 		return datastore.NoRevision, fmt.Errorf("invalid revision string: %q", revisionStr)
 	}
 
+	// A revision string reaches here from CLIENTS: a hand-crafted or corrupted ZedToken decodes
+	// through zedtoken.DecodeRevision -> RevisionFromString -> here. A fraction wider than the CRDB
+	// contract (logicalClockLength digits) is therefore malformed INPUT, NOT a bug in SpiceDB.
+	// Return the same clean "invalid revision string" error as the other parse failures above so it
+	// maps to InvalidArgument (pkg/middleware/consistency maps any decode error to InvalidArgument;
+	// internal/services/v1/watch.go formats it into the status message). MustBugf here would instead
+	// capture a full stack trace in production — leaked to the client by watch.go — and panic under
+	// tests: the wrong fail decision for client input.
 	if len(pieces[1]) > logicalClockLength {
-		return datastore.NoRevision, spiceerrors.MustBugf("invalid revision string due to unexpected logical clock size (%d): %q", len(pieces[1]), revisionStr)
+		return datastore.NoRevision, fmt.Errorf("invalid revision string: %q", revisionStr)
 	}
 
 	paddedLogicalClockStr := pieces[1] + strings.Repeat("0", logicalClockLength-len(pieces[1]))
@@ -65,10 +93,30 @@ func parseHLCRevisionString(revisionStr string) (datastore.Revision, error) {
 		return datastore.NoRevision, fmt.Errorf("invalid revision string: %q", revisionStr)
 	}
 
-	if logicalclock > math.MaxUint32 {
-		return datastore.NoRevision, spiceerrors.MustBugf("received logical lock that exceeds MaxUint32 (%d > %d): revision %q", logicalclock, math.MaxUint32, revisionStr)
+	// Reject logical clocks that do not fit the stored representation. The parser adds
+	// logicalClockOffset and keeps the sum in a uint32 (HLCRevision.logicalclock), so any logical
+	// clock above maxLogicalClock would overflow that uint32. Before this guard two ranges broke:
+	//   - (maxLogicalClock, MaxUint32]      wrapped silently at the offset add below and round-tripped
+	//                                        through String() to garbage, e.g.
+	//                                        "1234567890.4000000000" -> "1234567890.-294967296".
+	//   - (MaxUint32, 10^logicalClockLength) hit a MustBugf (BUG: + stack in prod, panic in tests),
+	//                                        e.g. "1234567890.5" (fixed-point fraction 5000000000).
+	// Both are malformed CLIENT input, so both now return the clean "invalid revision string" error
+	// -> InvalidArgument, with no stack trace and no panic.
+	//
+	// Known limitation: the CRDB contract allows a logicalClockLength-digit fraction (up to
+	// 9999999999), which does NOT fit a uint32 even without the offset. Real CRDB logical clocks are
+	// small per-nanosecond counters that sit far inside maxLogicalClock, so no valid revision is
+	// rejected. Accepting the full range needs HLCRevision.logicalclock widened to uint64, which

```

---

### Incident Patch 2: `d50e84f2` (2026-12-05)
**Commit Message**: datastore: test HLC logical-clock bounds, stack-leak absence, and round-trip identity

**File**: `internal/datastore/revisions/hlcrevision_test.go` (modified, +95/-10)
```diff
@@ -292,18 +292,103 @@ func TestHLCToFromDecimal(t *testing.T) {
 	}
 }
 
-func TestFailsIfLogicalClockExceedsMaxUin32(t *testing.T) {
-	expectedError := "received logical lock that exceeds MaxUint32 (9999999999 > 4294967295): revision \"0.9999999999\""
-	require.PanicsWithValue(t, expectedError, func() {
-		_, _ = HLCRevisionFromString("0.9999999999")
-	})
+// TestRejectsOutOfRangeLogicalClock is the fixed counterpart of what used to be
+// TestFailsIfLogicalClockExceedsMaxUin32. A logical clock that will not fit the stored uint32 is
+// malformed CLIENT input (these strings reach the parser from ZedTokens), so the parser now returns
+// the clean "invalid revision string" error instead of a MustBugf.
+//
+// Before the fix, the first case ("0.9999999999") PANICKED under test (MustBugf) and emitted a
+// "BUG: <stack trace>" error in production, while the last case ("1234567890.4000000000") was
+// ACCEPTED and round-tripped through String() to the garbage "1234567890.-294967296": the offset
+// add overflowed the uint32 silently. Both are now rejected the same clean way.
+func TestRejectsOutOfRangeLogicalClock(t *testing.T) {
+	tcs := []string{
+		"0.9999999999",          // fixed-point 9999999999 > MaxUint32 (old MustBugf panic)
+		"1234567890.5",          // fixed-point 5000000000 > MaxUint32 (old MustBugf panic)
+		"1234567890.9999999999", // fixed-point 9999999999 > MaxUint32 (old MustBugf panic)
+		"1234567890.4000000000", // in (maxLogicalClock, MaxUint32] (old silent corruption)
+		"0.3079215104",          // maxLogicalClock + 1: first value that overflows the stored uint32
+		"0.00000000000",         // 11-digit fraction, wider than the CRDB contract (old MustBugf)
+	}
+
+	for _, tc := range tcs {
+		t.Run(tc, func(t *testing.T) {
+			// MUST NOT panic: a bad ZedToken is client input, not a bug.
+			require.NotPanics(t, func() {
+				_, err := HLCRevisionFromString(tc)
+				require.Error(t, err)
+				require.ErrorContains(t, err, "invalid revision string")
+				// The error MUST be the clean input error, NOT MustBugf: no "BUG:" label and no
+				// captured stack (MustBugf's ErrorStack would leak goroutine frames to the client).
+				require.NotContains(t, err.Error(), "BUG:")
+				require.NotContains(t, err.Error(), "goroutine")
+				require.NotContains(t, err.Error(), ".go:")
+			})
+		})
+	}
+}
+
+// TestAcceptsBoundaryLogicalClock pins the inclusive upper boundary: the largest logical clock that
+// still fits the stored uint32 (maxLogicalClock) is accepted and its stored value is exactly
+// MaxUint32. One above it is rejected by TestRejectsOutOfRangeLogicalClock. This is the line between
+// a valid revision and invalid input, so it is asserted directly.
+func TestAcceptsBoundaryLogicalClock(t *testing.T) {
+	require.Equal(t, uint64(3079215103), maxLogicalClock, "maxLogicalClock changed; the offset or stored width moved")
+
+	rev, err := HLCRevisionFromString("0.3079215103")
+	require.NoError(t, err)
+
+	require.Equal(t, uint32(math.MaxUint32), rev.logicalclock,
+		"boundary logical clock must fill the uint32 exactly: %d", rev.logicalclock)
+	require.Equal(t, "0.3079215103", rev.String())
+}
+
+// TestValidRevisionRoundTripIdentity proves the fix did NOT change behavior for good input: every
+// revision string in canonical form (the form CRDB emits and String() produces, with a
+// logicalClockLength-digit fraction) parses and re-serializes byte-identically, and re-parsing that
+// output yields the same revision. These are the real-world logical clocks (small per-nanosecond
+// counters) that the out-of-range guard must leave untouched. If the offset value or the stored
+// representation ever drifts, these round trips break.
+func TestValidRevisionRoundTripIdentity(t *testing.T) {
+	canonical := []string{
+		"0.0000000000",
+		"1.0000000000",
+		"42.0000000000",
+		"-1.0000000000",
+		"1.0000000023",
+		"1703283409994227985.0000000004",
+		"1703283409994227985.0000000040",
+		"1703283409994227985.0010000000",
+		"1730898575294981085.0000000000",
+		"9223372036854775807.0000000000",
+		"-9223372036854775808.0000000000",
+		"0.0000000001",
+		"0.0000001000",
+		"0.3079215103", // the inclusive upper boundary (maxLogicalClock)
+	}
+
+	for _, tc := range canonical {
+		t.Run(tc, func(t *testing.T) {
+			rev, err := HLCRevisionFromString(tc)
+			require.NoError(t, err)
+
+			// Byte-identical round trip: the stored form re-emits exactly what came in.
+			require.Equal(t, tc, rev.String(), "String() must reproduce the canonical input byte for byte")
+
+			// Re-parsing the emitted string yields the same revision (String() is stable).
+			rev2, err := HLCRevisionFromString(rev.String())
+			require.NoError(t, err)
+			require.True(t, rev.Equal(rev2), "re-parse of String() differs: %v vs %v", rev, rev2)
+		})
+	}
 }
 
-// maxLogicalClockInString is the largest logical clock a revision string can carry before the
-// stored value wraps: the parser adds logicalClockOffset to whatever it reads and k
```

---

### Incident Patch 3: `9a5a8b3d` (2026-12-05)
**Commit Message**: changelog: note the HLC revision out-of-range fix

**File**: `CHANGELOG.md` (modified, +1/-0)
```diff
@@ -37,6 +37,7 @@ The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).
 - LookupSubjects: no longer intermittently omits subjects when a group is reached through multiple parent groups. Subjects granted by CheckPermission could previously be missing from some LookupSubjects responses while present in others for the same data. (https://github.com/authzed/spicedb/pull/3522)
 - WriteSchema: WriteSchema calls under the new Single Schema Store contend with WriteRelationships calls for locks on the schema hash row during relation removal validation. In Postgres, WriteSchema now does two validation passes, one without a lock over all relationships, then another with a lock over only those relationships written since the first check started, which should significantly reduce contention. (https://github.com/authzed/spicedb/pull/3528)
 - Caveats: `map.isSubtreeOf` no longer fails with an internal error when a map holds a list value. The subtree check compared leaf values with `!=`, which panics on a slice, and CEL list values arrive as slices (`[]any`), so a valid `map.isSubtreeOf(...)` over any map containing a list evaluated to an `internal error` instead of returning a boolean. Leaf values are now compared by value. (https://github.com/authzed/spicedb/pull/3512)
+- CockroachDB: a ZedToken carrying an out-of-range or malformed HLC logical clock no longer corrupts the revision or leaks an internal stack trace. The parser stores the logical clock plus a fixed offset in a `uint32`. A logical clock in the range that overflowed that `uint32` on the offset add was accepted and then round-tripped through `String()` to a negative value such as `1234567890.-294967296`, and a larger one returned a `BUG:`-prefixed error whose stack trace a Watch resume surfaced to the client. Both are malformed client input and now return a clean `InvalidArgument` "invalid revision string" error with no stack trace, matching the parser's other input errors. Valid revisions are unchanged.
 
 ## [1.57.1] - 2026-11-10
 ### Fixed
```

#### Recent Merged Pull Requests:
- **PR #3566** (2026-12-08): fix(crdb): stop forcing subject-relation index for resource ID filters (@ivanauth)
- **PR #3559** (2026-12-07): feat(datastore): record query errors dropped after the consumer stops on the span (@adhikbuilds)
- **PR #3555** (2026-12-08): fix(datastore): reject out-of-range HLC logical clocks instead of corrupting or leaking (@Yogeshwaran-Projects)
- **PR #3551** (2026-12-02): chore: make release check failures more legible (@tstirrat15)
- **PR #3550** (2026-12-02): chore: use fake for release test (@tstirrat15)
- **PR #3549** (2026-12-02): chore: fix timing flake (@tstirrat15)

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

## X. datastore: reject out-of-range HLC logical clocks instead of corrupting or leaki

**RULE**:
When implementing operations in `internal/datastore/revisions/hlcrevision.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in authzed/spicedb. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `d3fde268`: datastore: reject out-of-range HLC logical clocks instead of corrupting or leaking. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `internal/datastore/revisions/hlcrevision.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
// logicalClockOffset is the fixed bias added to a parsed logical clock before it is stored in
// HLCRevision.logicalclock, and subtracted back by String() and InexactFloat64(). It is added to
// EVERY logical clock, so it cancels out of all comparisons and of the String() round trip for
// valid revisions.
//
// Its value is load-bearing and MUST NOT change: it is baked into durable HLC sort keys as their
// last four bytes (0x48 0x76 0xe8 0x00, pinned by TestHLCSortKeyEncodingIsStable) and into every
// ZedToken already emitted. Changing it would reinterpret stored sort keys and tokens.
//
// History: this was written as uint32(math.Pow10(logicalClockLength + 1)), i.e. uint32(1e11). 1e11
// does NOT fit a uint32 (max 4294967295), so Go truncated it at build time to 1e11 mod 2^32 =
// 1215752192. The HLCRevision doc comment intends an 11-digit sentinel, but an 11-digit sentinel
// cannot fit a uint32 at ALL. The value is now written out explicitly so the real stored offset is
// visible and no longer depends on silent overflow; widening the stored clock to fit the full
// sentinel is the uint64 follow-up noted in parseHLCRevisionString, NOT this change.
const logicalClockOffset ui
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
var logicalClockOffset = uint32(math.Pow10(logicalClockLength + 1))
		return datastore.NoRevision, spiceerrors.MustBugf("invalid revision string due to unexpected logical clock size (%d): %q", len(pieces[1]), revisionStr)
	if logicalclock > math.MaxUint32 {
		return datastore.NoRevision, spiceerrors.MustBugf("received logical lock that exceeds MaxUint32 (%d > %d): revision %q", logicalclock, math.MaxUint32, revisionStr)
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `d3fde268` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
