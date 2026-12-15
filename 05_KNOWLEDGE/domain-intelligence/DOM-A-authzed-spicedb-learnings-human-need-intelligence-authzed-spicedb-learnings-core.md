# Domain A — Human & Need Intelligence: Human & Need Intelligence: authzed-spicedb-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "authzed-spicedb-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-15T17:20:01.277Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-authzed-spicedb-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [authzed-spicedb-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-15T17:20:01.277Z`  
> **Learning ID**: `LEARN-EVO-authzed-spicedb-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain A (Human & Need Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), I (Content & Information Intelligence), G (Architecture Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 56%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from authzed-spicedb-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/authzed-spicedb-learnings.md`  
> **Source**: github ([https://github.com/authzed/spicedb](https://github.com/authzed/spicedb))  
> **Source Version**: `77e1edb8`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-15T17:14:51.903Z  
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
> **Harvest Timestamp**: 2026-12-15T17:14:51.694Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `authzed/spicedb`
- **Description**: Open Source, Google Zanzibar-inspired database for scalably storing and querying fine-grained authorization data
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md, Dockerfile
- **Stars / Engagement**: 7278 stars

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
- **Issue #3582** (2026-12-14): **chore: roll changelog**
  *Symptoms*: ## Description The last part of the v1.58.0 release.  ## Changes * Roll the changelog  ## Testing Review.

- **Issue #3580** (2026-12-14): **LookupResources fails with "cannot call HintForEntrypoint for kind SELF_ENTRYPOINT"**
  *Symptoms*: ### What platforms are affected?  others  ### What architectures are affected?  others  ### What SpiceDB version are you using?  v1.57.2 (also reproduced on v1.57.1; reported on v1.52.0)  ### Steps to Reproduce  Schema:  ``` use self  definition user {   relation settings: settings   permission as_participant = self & settings->can }  definition role {   relation user_assignee: user }  definition settings {   relation enabled: role   permission can = enabled->user_assignee }  definition meeting {   relation participant: user   permission edit = participant->as_participant } ```  Relationships:  ``` user:alice#settings@settings:s1 settings:s1#enabled@role:r1 role:r1#user_assignee@user:alice meeting:m1#participant@user:alice ```  Run against `spicedb serve-testing` (Docker `authzed/spicedb:v1.57.2`):  ``` zed permission lookup-resources meeting edit user:alice ```  ### Expected Result  `meeting:m1`  ### Actual Result  ``` Unknown: BUG: cannot call HintForEntrypoint for kind SELF_ENTRYPOINT   pkg/spiceerrors/bug.go:36   internal/graph/hints/checkhints.go:68   internal/graph/lr2streams.go:121   internal/graph/lr2streams.go:94 ```  ### Notes  - CheckPermission returns the correct result for the same schema and data. - `HintForEntrypoint` treats `SELF_ENTRYPOINT` as a bug, and it is also called from `lookupresources2.go` and `lookupresources3.go`, so the exact trigger may be broader than this case. This repro reaches it via `participant->as_participant` where `as_participant = self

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

### Incident Patch 1: `82659b7e` (2026-12-09)
**Commit Message**: fix: stop LR2 and LR3 dispatches from sharing cache entries

LookupResources2 and LookupResources3 dispatches built their cache keys
from the same fields with the same prefix. Without a cursor, the two
keys were equal. Thus a node with LR3 results in its cache served them
for an LR2 request with the same parameters.

The LR3 bytes decode as LR2 responses without an error, but they have
no metadata. The caching dispatcher of the requesting node read the nil
metadata and the process crashed. The results were also wrong: several
LR3 items merged into one LR2 resource, so resources were lost. LR2
bytes read as LR3 gave corrupted items.

Give LR3 its own cache key prefix. LR3 dispatch routing uses the same
key, so during a rolling upgrade an LR3 request can go to a different
node than before. This only causes cache misses.

LR2 and LR3 are not supported at the same time. Every node of a cluster
must use the same --experimental-lookup-resources-version, except for
the brief window of a rollout that changes it. Say so in the flag help
text and in docs/spicedb.md.

The steelthread tests now run every LookupResources operation on an LR3
server and on an LR2 server that share one caching dis

**File**: `CHANGELOG.md` (modified, +2/-0)
```diff
@@ -12,13 +12,15 @@ The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).
 - LookupResources: the v1 `LookupResources` stream can now pack several resources into one response. A client sets `optional_response_batch_size` on the request, and the server returns batched messages carrying up to that many resources with a single resume cursor per batch, instead of one message (and one cursor) per resource, cutting per-message gRPC overhead and cursor-token payload for high-cardinality lookups. `0`, the default, keeps one resource per message. A request whose `optional_response_batch_size` exceeds `--max-lookup-resources-response-batch-size` (default 1000) is rejected. Requires the LR3 LookupResources engine. (https://github.com/authzed/spicedb/pull/3517)
 
 ### Changed
+- Server: the `--experimental-lookup-resources-version` help text now says that LR2 and LR3 are not supported at the same time. Every node of a cluster must use the same value, except for the brief window of a rollout that changes it. Behavior is unchanged. (https://github.com/authzed/spicedb/pull/3554)
 - Server: the `--grpc-preshared-key` help text now explains that any configured key is accepted, but only the first is used to authenticate dispatch requests sent to other SpiceDB nodes, so the order of keys matters when rotating them. Behavior is unchanged. (https://github.com/authzed/spicedb/pull/3530)
 - Migrations: `migrate.BackfillBatchSize` in `pkg/migrate` is now a typed `ctxkey` key and the `migrate.MigrationVariable` type is removed. Programs that embed SpiceDB and run migrations themselves must set the batch size with `migrate.BackfillBatchSize.Set(ctx, size)`; a value set with `context.WithValue` is no longer read. (https://github.com/authzed/spicedb/pull/3524)
 - Server: `--experimental-lookup-resources-version` now defaults to `lr3`, enabling the LR3 LookupResources engine by default. Set it to an empty value to opt back out. (https://github.com/authzed/spicedb/pull/3517)
 - Dispatch: when the primary fails a Check with an error that may be transient, such as being unavailable, the Check now waits for the secondary dispatchers and returns a secondary's answer if one succeeds, as LookupResources and LookupSubjects already did. Errors caused by the request itself are still returned at once. A Check that every dispatcher fails is no longer counted under `handler_name="$primary"` in `spicedb_dispatch_remote_dispatch_handler_total`. (https://github.com/authzed/spicedb/pull/3468)
 - Postgres: the minimum supported version is now 15. PostgreSQL 14 reached end of life on November 12, 2026 and is no longer tested. (https://github.com/authzed/spicedb/pull/3486)
 
 ### Fixed
+- Dispatch: LookupResources2 and LookupResources3 dispatches no longer share dispatch cache entries. With the same parameters and no cursor, both had the same cache key, so a node could serve cached LR3 results for an LR2 request, for example while a rollout changed `--experimental-lookup-resources-version`. The LR3 results decoded as LR2 responses without metadata, and the requesting node crashed with a nil pointer dereference in the caching dispatcher. The results were also wrong: several LR3 items merged into one LR2 resource, so resources were lost. LR3 now has its own cache key prefix. (https://github.com/authzed/spicedb/pull/3554)
 - Build with `golang.org/x/net` v0.64.0, which fixes GO-2026-7051, excessive CPU use in IDNA processing that the update check in `pkg/releases` reaches through `net/http`. (https://github.com/authzed/spicedb/pull/3573)
 - Postgres, single-store schema (`--experimental-schema-mode` set to `read-new-write-both` or `read-new-write-new`): a Watch that includes schema changes no longer misses a schema write that was still in progress when the revision it starts from was taken. Postgres revisions are transaction snapshots, so such a write's revision is neither before nor after the starting revision. The Watch compared a stored schema write only when its revision was after the last one compared, so it dropped that write and never reported its definitions. It now skips only writes at or before the last one compared, which is all a repeated delivery can be. CockroachDB, Spanner and memdb revisions are totally ordered and were not affected; MySQL does not support schema watches. (https://github.com/authzed/spicedb/pull/3570)
 - CockroachDB (without relationship integrity): `ReadRelationships`, relationship counters, precondition checks and `DeleteRelationships` (except limited batches with `optional_allow_partial_deletions`, which still use the primary key) no longer force `ix_relation_tuple_by_subject_relation` for a filter with an exact resource ID, no resource relation, and a subject type and relation but no subject ID (for example `org:acme` with `role#member`). That index could scan every relationship of the resource type, subject type and subject relation before filtering to the requested ID; CockroachDB now picks th
```

**File**: `docs/spicedb.md` (modified, +1/-1)
```diff
@@ -624,7 +624,7 @@ spicedb serve [flags]
       --experimental-full-relation-cache-max-cost string                                upper bound (in bytes or as a percent of available memory) of the cache for full relations (has no effect unless --experimental-full-relation-cache=enabled) (default "30%")
       --experimental-full-relation-cache-maximum-set-size uint                          maximum number of relationships in a materialized set; larger sets are memoized as too-big and served from the datastore (default 1024)
       --experimental-full-relation-cache-metrics[=true|false]                           enable metrics for the cache for full relations (has no effect unless --experimental-full-relation-cache=enabled) (default true)
-      --experimental-lookup-resources-version lr3                                       the version of the lookup resources API to use: lr3 (default) or empty to disable (default "lr3")
+      --experimental-lookup-resources-version lr3                                       the version of the lookup resources API to use: lr3 (default) or empty to use LR2. LR2 and LR3 are not supported at the same time: every node of a cluster must use the same value, except for the brief window of a rollout that changes it (default "lr3")
       --experimental-query-plan check                                                   comma-separated list of operations to route through the experimental query plan engine; valid values are check, `lr` (LookupResources), and `ls` (LookupSubjects)
       --experimental-schema-mode string                                                 schema storage mode for migration to unified schema: read-legacy-write-legacy, read-legacy-write-both, read-new-write-both, read-new-write-new (default "read-legacy-write-legacy")
       --grpc-addr string                                                                address to listen on to serve gRPC (default ":50051")
```

**File**: `internal/dispatch/caching/caching.go` (modified, +6/-0)
```diff
@@ -255,6 +255,9 @@ func (cd *Dispatcher) DispatchLookupResources2(req *v1.DispatchLookupResources2R
 		Ctx:    stream.Context(),
 		Processor: func(result *v1.DispatchLookupResources2Response) (*v1.DispatchLookupResources2Response, bool, error) {
 			adjustedResult := result.CloneVT()
+			if adjustedResult.Metadata == nil {
+				adjustedResult.Metadata = &v1.ResponseMeta{}
+			}
 			adjustedResult.Metadata.CachedDispatchCount = adjustedResult.Metadata.DispatchCount
 			adjustedResult.Metadata.DispatchCount = 0
 			adjustedResult.Metadata.DebugInfo = nil
@@ -379,6 +382,9 @@ func (cd *Dispatcher) DispatchLookupSubjects(req *v1.DispatchLookupSubjectsReque
 		Ctx:    stream.Context(),
 		Processor: func(result *v1.DispatchLookupSubjectsResponse) (*v1.DispatchLookupSubjectsResponse, bool, error) {
 			adjustedResult := result.CloneVT()
+			if adjustedResult.Metadata == nil {
+				adjustedResult.Metadata = &v1.ResponseMeta{}
+			}
 			adjustedResult.Metadata.CachedDispatchCount = adjustedResult.Metadata.DispatchCount
 			adjustedResult.Metadata.DispatchCount = 0
 			adjustedResult.Metadata.DebugInfo = nil
```

**File**: `internal/dispatch/caching/cachingdispatch_test.go` (modified, +82/-0)
```diff
@@ -383,3 +383,85 @@ func (ddm delegateDispatchMock) ReadyState() dispatch.ReadyState {
 }
 
 var _ dispatch.Dispatcher = &delegateDispatchMock{}
+
+// nilMetadataStreamingDelegate publishes streamed responses without metadata, as a remote
+// peer can.
+type nilMetadataStreamingDelegate struct {
+	delegateDispatchMock
+	calls atomic.Uint64
+}
+
+func (d *nilMetadataStreamingDelegate) DispatchLookupResources2(_ *v1.DispatchLookupResources2Request, stream dispatch.LookupResources2Stream) error {
+	d.calls.Add(1)
+	return stream.Publish(&v1.DispatchLookupResources2Response{
+		Resource: &v1.PossibleResource{ResourceId: "doc1"},
+	})
+}
+
+func (d *nilMetadataStreamingDelegate) DispatchLookupSubjects(req *v1.DispatchLookupSubjectsRequest, stream dispatch.LookupSubjectsStream) error {
+	d.calls.Add(1)
+	return stream.Publish(&v1.DispatchLookupSubjectsResponse{
+		FoundSubjectsByResourceId: map[string]*v1.FoundSubjects{
+			req.ResourceIds[0]: {FoundSubjects: []*v1.FoundSubject{{SubjectId: "alice"}}},
+		},
+	})
+}
+
+func TestStreamingResponsesWithoutMetadata(t *testing.T) {
+	resolverMeta := func() *v1.ResolverMeta {
+		return &v1.ResolverMeta{
+			AtRevision:     decimal.Zero.String(),
+			DepthRemaining: 50,
+			SchemaHash:     []byte(datalayer.NoSchemaHashForTesting),
+		}
+	}
+
+	t.Run("lookup resources", func(t *testing.T) {
+		delegate := &nilMetadataStreamingDelegate{}
+		dispatcher, err := NewCachingDispatcher(DispatchTestCache(t), dispatch.MetricsOptions{}, nil)
+		require.NoError(t, err)
+		dispatcher.SetDelegate(delegate)
+		t.Cleanup(func() { _ = dispatcher.Close() })
+
+		req := &v1.DispatchLookupResources2Request{
+			ResourceRelation: RR("document", "viewer"),
+			SubjectRelation:  RR("user", "..."),
+			SubjectIds:       []string{"alice"},
+			TerminalSubject:  tuple.MustParseSubjectONR("user:alice").ToCoreONR(),
+			Metadata:         resolverMeta(),
+		}
+
+		// The first dispatch misses the cache and runs the delegate; the second is served
+		// from the cache. Neither may panic on the missing metadata.
+		for range 2 {
+			stream := dispatch.NewCollectingDispatchStream[*v1.DispatchLookupResources2Response](t.Context())
+			require.NoError(t, dispatcher.DispatchLookupResources2(req, stream))
+			require.Len(t, stream.Results(), 1)
+			require.Equal(t, "doc1", stream.Results()[0].Resource.ResourceId)
+		}
+		require.Equal(t, uint64(1), delegate.calls.Load())
+	})
+
+	t.Run("lookup subjects", func(t *testing.T) {
+		delegate := &nilMetadataStreamingDelegate{}
+		dispatcher, err := NewCachingDispatcher(DispatchTestCache(t), dispatch.MetricsOptions{}, nil)
+		require.NoError(t, err)
+		dispatcher.SetDelegate(delegate)
+		t.Cleanup(func() { _ = dispatcher.Close() })
+
+		req := &v1.DispatchLookupSubjectsRequest{
+			ResourceRelation: RR("document", "viewer"),
+			ResourceIds:      []string{"doc1"},
+			SubjectRelation:  RR("user", "..."),
+			Metadata:         resolverMeta(),
+		}
+
+		for range 2 {
+			stream := dispatch.NewCollectingDispatchStream[*v1.DispatchLookupSubjectsResponse](t.Context())
+			require.NoError(t, dispatcher.DispatchLookupSubjects(req, stream))
+			require.Len(t, stream.Results(), 1)
+			require.Contains(t, stream.Results()[0].FoundSubjectsByResourceId, "doc1")
+		}
+		require.Equal(t, uint64(1), delegate.calls.Load())
+	})
+}
```

**File**: `internal/dispatch/dispatch.go` (modified, +4/-0)
```diff
@@ -140,6 +140,10 @@ func CheckDepth(ctx context.Context, req DispatchableRequest) error {
 // AddResponseMetadata adds the metadata found in the incoming metadata to the existing
 // metadata, *modifying it in place*.
 func AddResponseMetadata(existing *v1.ResponseMeta, incoming *v1.ResponseMeta) {
+	if incoming == nil {
+		return
+	}
+
 	existing.DispatchCount += incoming.DispatchCount
 	existing.CachedDispatchCount += incoming.CachedDispatchCount
 	existing.DepthRequired = max(existing.DepthRequired, incoming.DepthRequired)
```

**File**: `internal/dispatch/dispatch_test.go` (added, +20/-0)
```diff
@@ -0,0 +1,20 @@
+package dispatch
+
+import (
+	"testing"
+
+	"github.com/stretchr/testify/require"
+
+	v1 "github.com/authzed/spicedb/pkg/proto/dispatch/v1"
+)
+
+func TestAddResponseMetadata(t *testing.T) {
+	existing := &v1.ResponseMeta{DispatchCount: 1, CachedDispatchCount: 2, DepthRequired: 3}
+
+	AddResponseMetadata(existing, &v1.ResponseMeta{DispatchCount: 4, CachedDispatchCount: 5, DepthRequired: 2})
+	require.Equal(t, &v1.ResponseMeta{DispatchCount: 5, CachedDispatchCount: 7, DepthRequired: 3}, existing)
+
+	// Nil incoming metadata leaves the existing metadata unchanged.
+	AddResponseMetadata(existing, nil)
+	require.Equal(t, &v1.ResponseMeta{DispatchCount: 5, CachedDispatchCount: 7, DepthRequired: 3}, existing)
+}
```

**File**: `internal/dispatch/keys/computed.go` (modified, +5/-1)
```diff
@@ -19,6 +19,7 @@ const (
 	checkViaRelationPrefix    cachePrefix = "cr"
 	checkViaCanonicalPrefix   cachePrefix = "cc"
 	lookupPrefix              cachePrefix = "l"
+	lookupResources3Prefix    cachePrefix = "l3"
 	expandPrefix              cachePrefix = "e"
 	lookupSubjectsPrefix      cachePrefix = "ls"
 	planCheckPrefix           cachePrefix = "pc"
@@ -30,6 +31,7 @@ var cachePrefixes = []cachePrefix{
 	checkViaRelationPrefix,
 	checkViaCanonicalPrefix,
 	lookupPrefix,
+	lookupResources3Prefix,
 	expandPrefix,
 	lookupSubjectsPrefix,
 	planCheckPrefix,
@@ -108,7 +110,9 @@ func lookupResourcesRequest3ToKey(req *v1.DispatchLookupResources3Request) (Disp
 	if err != nil {
 		return emptyDispatchCacheKey, err
 	}
-	return dispatchCacheKeyHash(lookupPrefix, req.Metadata.AtRevision,
+	// LR3 must not share LR2's prefix: the two cache different response types, and with
+	// equal keys one would be decoded as the other.
+	return dispatchCacheKeyHash(lookupResources3Prefix, req.Metadata.AtRevision,
 		hashableRelationReference{req.ResourceRelation},
 		hashableRelationReference{req.SubjectRelation},
 		hashableIds(req.SubjectIds),
```

**File**: `internal/dispatch/keys/computed_test.go` (modified, +145/-0)
```diff
@@ -439,6 +439,83 @@ func TestStableCacheKeys(t *testing.T) {
 			},
 			"de839ec8eea2f7bf19",
 		},
+		{
+			"lookup resources 3",
+			func() DispatchCacheKey {
+				key, _ := lookupResourcesRequest3ToKey(&v1.DispatchLookupResources3Request{
+					ResourceRelation: RR("document", "view"),
+					SubjectRelation:  RR("user", "..."),
+					SubjectIds:       []string{"mariah"},
+					TerminalSubject:  ONR("user", "mariah", "..."),
+					Metadata: &v1.ResolverMeta{
+						AtRevision: "1234",
+						SchemaHash: []byte(datalayer.NoSchemaHashForTesting),
+					},
+				})
+				return key
+			},
+			"f99fb584a582dfdf07",
+		},
+		{
+			"lookup resources 3 with non-zero limit",
+			func() DispatchCacheKey {
+				key, _ := lookupResourcesRequest3ToKey(&v1.DispatchLookupResources3Request{
+					ResourceRelation: RR("document", "view"),
+					SubjectRelation:  RR("user", "..."),
+					SubjectIds:       []string{"mariah"},
+					TerminalSubject:  ONR("user", "mariah", "..."),
+					Metadata: &v1.ResolverMeta{
+						AtRevision: "1234",
+						SchemaHash: []byte(datalayer.NoSchemaHashForTesting),
+					},
+					OptionalLimit: 42,
+				})
+				return key
+			},
+			"9a9cd28acfe69ed544",
+		},
+		{
+			"lookup resources 3 with context",
+			func() DispatchCacheKey {
+				key, _ := lookupResourcesRequest3ToKey(&v1.DispatchLookupResources3Request{
+					ResourceRelation: RR("document", "view"),
+					SubjectRelation:  RR("user", "..."),
+					SubjectIds:       []string{"mariah"},
+					TerminalSubject:  ONR("user", "mariah", "..."),
+					Metadata: &v1.ResolverMeta{
+						AtRevision: "1234",
+						SchemaHash: []byte(datalayer.NoSchemaHashForTesting),
+					},
+					Context: func() *structpb.Struct {
+						v, _ := structpb.NewStruct(map[string]any{
+							"foo": 1,
+							"bar": true,
+						})
+						return v
+					}(),
+				})
+				return key
+			},
+			"94e983bcb698aabab401",
+		},
+		{
+			"lookup resources 3 with cursor",
+			func() DispatchCacheKey {
+				key, _ := lookupResourcesRequest3ToKey(&v1.DispatchLookupResources3Request{
+					ResourceRelation: RR("document", "view"),
+					SubjectRelation:  RR("user", "..."),
+					SubjectIds:       []string{"mariah"},
+					TerminalSubject:  ONR("user", "mariah", "..."),
+					Metadata: &v1.ResolverMeta{
+						AtRevision: "1234",
+						SchemaHash: []byte(datalayer.NoSchemaHashForTesting),
+					},
+					OptionalCursor: []string{"foo", "bar"},
+				})
+				return key
+			},
+			"caebaa9986ecb7cf30",
+		},
 	}
 
 	for _, tc := range tcs {
@@ -529,6 +606,31 @@ var generatorFuncs = map[string]generatorFunc{
 		}
 	},
 
+	// Lookup Resources 3. It uses the same data as Lookup Resources 2, so its keys must differ
+	// from LR2's only by prefix.
+	string(lookupResources3Prefix): func(
+		resourceIds []string,
+		subjectIds []string,
+		resourceRelation *core.RelationReference,
+		subjectRelation *core.RelationReference,
+		metadata *v1.ResolverMeta,
+	) (DispatchCacheKey, []string) {
+		key, _ := lookupResourcesRequest3ToKey(&v1.DispatchLookupResources3Request{
+			ResourceRelation: resourceRelation,
+			SubjectRelation:  subjectRelation,
+			SubjectIds:       subjectIds,
+			TerminalSubject:  ONR(subjectRelation.Namespace, subjectIds[0], subjectRelation.Relation),
+			Metadata:         metadata,
+		})
+		return key, []string{
+			resourceRelation.Namespace,
+			resourceRelation.Relation,
+			subjectRelation.Namespace,
+			subjectIds[0],
+			subjectRelation.Relation,
+		}
+	},
+
 	// Expand.
 	string(expandPrefix): func(
 		resourceIds []string,
@@ -717,6 +819,49 @@ func TestCacheKeyNoOverlap(t *testing.T) {
 	}
 }
 
+// TestLookupResources2And3KeysDiffer checks that LR2 and LR3 requests with the same fields get
+// different cache keys, so a cached response of one type is never served for the other.
+func TestLookupResources2And3KeysDiffer(t *testing.T) {
+	newMetadata := func() *v1.ResolverMeta {
+		return &v1.ResolverMeta{
+			AtRevision: "1234",
+			SchemaHash: []byte(datalayer.NoSchemaHashForTesting),
+		}
+	}
+
+	for _, cursor := range [][]string{nil, {"section1", "section2"}} {
+		t.Run(fmt.Sprintf("cursor=%v", cursor), func(t *testing.T) {
+			lr2Req := &v1.DispatchLookupResources2Request{
+				ResourceRelation: RR("document", "view"),
+				SubjectRelation:  RR("user", "..."),
+				SubjectIds:       []string{"tom"},
+				TerminalSubject:  ONR("user", "tom", "..."),
+				OptionalLimit:    10,
+				Metadata:         newMetadata(),
+			}
+			if cursor != nil {
+				lr2Req.OptionalCursor = &v1.Cursor{Sections: cursor}
+			}
+
+			lr2Key, err := lookupResourcesRequest2ToKey(lr2Req)
+			require.NoError(t, err)
+
+			lr3Key, err := lookupResourcesRequest3ToKey(&v1.DispatchLookupResources3Request{
+				ResourceRelation: RR("document", "view"),
+				SubjectRelation:  RR("user", "..."),
+				SubjectIds:       []string{"tom"},
+				TerminalSubject:  ONR("user", "tom", "..."),
+				OptionalCursor:   cursor,
+				OptionalLimit:    10,
+				Metadata:         newMetadata(),
+			})
+	
```

---

### Incident Patch 2: `30a1de57` (2026-11-30)
**Commit Message**: fix(postgres): make ComposedTracer a pgx batch tracer

When a connection has no batch tracer, pgx closes rows read from a batch by
calling TraceQueryEnd without a matching TraceQueryStart, and
tracelog.TraceLog panics on that. ComposedTracer now forwards the batch hooks
to the tracers that implement pgx.BatchTracer.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

**File**: `internal/datastore/postgres/common/pgx.go` (modified, +31/-0)
```diff
@@ -205,6 +205,37 @@ func (m *ComposedTracer) TraceQueryEnd(ctx context.Context, conn *pgx.Conn, data
 	}
 }
 
+// ComposedTracer must also be a pgx.BatchTracer: when a connection has no batch
+// tracer, pgx closes rows read from a batch by calling TraceQueryEnd without a
+// matching TraceQueryStart, and tracelog.TraceLog panics on that.
+var _ pgx.BatchTracer = &ComposedTracer{}
+
+func (m *ComposedTracer) TraceBatchStart(ctx context.Context, conn *pgx.Conn, data pgx.TraceBatchStartData) context.Context {
+	for _, t := range m.Tracers {
+		if bt, ok := t.(pgx.BatchTracer); ok {
+			ctx = bt.TraceBatchStart(ctx, conn, data)
+		}
+	}
+
+	return ctx
+}
+
+func (m *ComposedTracer) TraceBatchQuery(ctx context.Context, conn *pgx.Conn, data pgx.TraceBatchQueryData) {
+	for _, t := range m.Tracers {
+		if bt, ok := t.(pgx.BatchTracer); ok {
+			bt.TraceBatchQuery(ctx, conn, data)
+		}
+	}
+}
+
+func (m *ComposedTracer) TraceBatchEnd(ctx context.Context, conn *pgx.Conn, data pgx.TraceBatchEndData) {
+	for _, t := range m.Tracers {
+		if bt, ok := t.(pgx.BatchTracer); ok {
+			bt.TraceBatchEnd(ctx, conn, data)
+		}
+	}
+}
+
 // DBFuncQuerier is satisfied by RetryPool and QuerierFuncs (which can wrap a pgxpool or transaction)
 type DBFuncQuerier interface {
 	ExecFunc(ctx context.Context, tagFunc func(ctx context.Context, tag pgconn.CommandTag, err error) error, sql string, arguments ...any) error
```

---

### Incident Patch 3: `2faec710` (2026-12-14)
**Commit Message**: fix(datastore): share a head revision call only with callers that arrive before it starts

The singleflight proxy shared one HeadRevision call between concurrent
callers. A caller that arrived during a call got the result of that call.
That result could be from before a write that the caller saw as
acknowledged. Thus a fully_consistent request could miss a write from the
same client.

resenje.org/singleflight also shares a finished call until the last waiter
collects the result. Under sustained load, the new benchmark shows callers
that got revisions approximately two seconds old.

HeadRevision now uses a group that makes one call at a time. A caller that
arrives during a call waits for the next call and shares it. A caller can
stop waiting at any time. Each call stops after 10 seconds. The separating
context proxy now passes the context of HeadRevision through. Thus the
limit also gets to CockroachDB, Postgres and MySQL.

Before this change, the new end-to-end test found that approximately 40% of
fully_consistent checks on Postgres, MySQL and Spanner missed the write.
After this change, no check missed the write.

Fixes #3542

**File**: `CHANGELOG.md` (modified, +1/-0)
```diff
@@ -26,6 +26,7 @@ The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).
 - Postgres: in single schema store mode (`--experimental-schema-mode` set to `read-new-write-both` or `read-new-write-new`), `OptimizedRevision` and `HeadRevision` now evaluate `schema_revision` visibility with `pg_visible_in_snapshot` against the selected snapshot rather than comparing scalar `xid8` values, preventing a concurrent schema write from pairing the wrong schema hash with the selected revision. As defense in depth, the stored-schema cache now verifies that a loaded schema's embedded hash matches the requested key before caching it. (https://github.com/authzed/spicedb/issues/3535)
 - Postgres: reads served from a hot-standby read replica no longer miss a write that the requested revision includes. A standby's `pg_current_snapshot()` never lists in-progress transactions, so when a write committed after a transaction with a higher xid, the strict read guard could accept a replica that had applied the later transaction but not the write. `at_least_as_fresh` reads with the write's own ZedToken, and `fully_consistent` reads, then returned results without it and did not fall back to the primary. On a replica that does not list its in-progress transactions, the guard now also requires the replica's snapshot xmin to have passed every transaction the revision treats as committed. (https://github.com/authzed/spicedb/pull/3543)
 - Dispatch: LookupResources2 and LookupResources3 dispatches no longer share dispatch cache entries. With the same parameters and no cursor, both had the same cache key, so a node could serve cached LR3 results for an LR2 request, for example while a rollout changed `--experimental-lookup-resources-version`. The LR3 results decoded as LR2 responses without metadata, and the requesting node crashed with a nil pointer dereference in the caching dispatcher. The results were also wrong: several LR3 items merged into one LR2 resource, so resources were lost. LR3 now has its own cache key prefix. (https://github.com/authzed/spicedb/pull/3554)
+- Datastores: a `fully_consistent` request now sees all writes that were acknowledged before the request. Before, a request could share a head revision lookup that started before the request, or one that was already finished. Under sustained concurrent load, the revision could be seconds old. Now a request shares only a lookup that starts after the request arrives. A shared lookup stops after 10 seconds. `at_least_as_fresh` and `at_exact_snapshot` were not affected. (https://github.com/authzed/spicedb/issues/3542)
 - Build with `golang.org/x/net` v0.64.0, which fixes GO-2026-7051, excessive CPU use in IDNA processing that the update check in `pkg/releases` reaches through `net/http`. (https://github.com/authzed/spicedb/pull/3573)
 - Postgres, single-store schema (`--experimental-schema-mode` set to `read-new-write-both` or `read-new-write-new`): a Watch that includes schema changes no longer misses a schema write that was still in progress when the revision it starts from was taken. Postgres revisions are transaction snapshots, so such a write's revision is neither before nor after the starting revision. The Watch compared a stored schema write only when its revision was after the last one compared, so it dropped that write and never reported its definitions. It now skips only writes at or before the last one compared, which is all a repeated delivery can be. CockroachDB, Spanner and memdb revisions are totally ordered and were not affected; MySQL does not support schema watches. (https://github.com/authzed/spicedb/pull/3570)
 - CockroachDB (without relationship integrity): `ReadRelationships`, relationship counters, precondition checks and `DeleteRelationships` (except limited batches with `optional_allow_partial_deletions`, which still use the primary key) no longer force `ix_relation_tuple_by_subject_relation` for a filter with an exact resource ID, no resource relation, and a subject type and relation but no subject ID (for example `org:acme` with `role#member`). That index could scan every relationship of the resource type, subject type and subject relation before filtering to the requested ID; CockroachDB now picks the access path from its statistics. Result order and cursors are unchanged. (https://github.com/authzed/spicedb/issues/3563)
```

**File**: `internal/datastore/proxy/headrevision.go` (added, +119/-0)
```diff
@@ -0,0 +1,119 @@
+package proxy
+
+import (
+	"context"
+	"sync"
+	"time"
+
+	"github.com/authzed/spicedb/pkg/datastore"
+)
+
+// defaultHeadRevisionTimeout is the maximum time for one shared HeadRevision
+// call. The call does not stop when its callers stop. Thus, without a limit,
+// a call that does not return blocks all later callers.
+const defaultHeadRevisionTimeout = 10 * time.Second
+
+// headRevisionGroup shares HeadRevision calls between concurrent callers.
+// A caller shares only a call that starts after the caller arrives.
+//
+// It is like singleflight, but a caller does not join the call in progress.
+// The caller waits for the next call. Callers still share calls, but each
+// caller gets a revision that was read after the caller asked.
+//
+// A head revision must include all writes that were acknowledged before the
+// caller asked for it. A call that is in progress can read the head before
+// such a write commits. Thus a caller that arrives during a call waits for the
+// next call. All callers that arrive during one call share the next call.
+// A burst of callers causes a maximum of two datastore calls.
+//
+// For example, with callers A to D. Time goes to the right. * is when a
+// caller arrives, and @ is when it gets its result:
+//
+//	    |----call 1----|----call 2----|----call 3----|
+//	A   *--------------@
+//	B       *-------------------------@
+//	C            *--------------------@
+//	D                        *-----------------------@
+//
+// A starts call 1. B and C arrive during call 1, so they wait for call 2 and
+// share it. D arrives during call 2, so it waits for call 3. Singleflight
+// gives B and C the result of call 1. That result can be from before a write
+// that B or C saw acknowledged.
+type headRevisionGroup struct {
+	fetch   func(ctx context.Context) (datastore.RevisionWithSchemaHash, error)
+	timeout time.Duration
+
+	mu      sync.Mutex
+	running bool              // GUARDED_BY(mu); true while run executes
+	next    *headRevisionCall // GUARDED_BY(mu); the call that new callers join, not started
+}
+
+type headRevisionCall struct {
+	// ctx has the values of the first caller, but not its cancellation.
+	ctx context.Context
+
+	done chan struct{}
+	rev  datastore.RevisionWithSchemaHash
+	err  error
+}
+
+// do returns a head revision from a call that starts after do is called.
+func (g *headRevisionGroup) do(ctx context.Context) (datastore.RevisionWithSchemaHash, error) {
+	g.mu.Lock()
+	// Join the queued call, or queue a new call. The queued call has not
+	// started, so it reads the head after this caller arrived.
+	c := g.next
+	if c == nil {
+		c = &headRevisionCall{ctx: context.WithoutCancel(ctx), done: make(chan struct{})}
+		g.next = c
+	}
+	// If the run loop is not active, start it. An active loop takes g.next
+	// after its current call.
+	if !g.running {
+		g.running = true
+		go g.run()
+	}
+	g.mu.Unlock()
+
+	// Return when the call is done or when the caller stops waiting. If the
+	// caller stops, the call continues for the other callers.
+	select {
+	case <-c.done:
+		return c.rev, c.err
+	case <-ctx.Done():
+		return datastore.RevisionWithSchemaHash{Revision: datastore.NoRevision}, ctx.Err()
+	}
+}
+
+// run makes calls one at a time. It stops when no call is queued.
+func (g *headRevisionGroup) run() {
+	for {
+		g.mu.Lock()
+		// Take the queued call. After this, no new caller can join it.
+		c := g.next
+		g.next = nil
+		if c == nil {
+			g.running = false
+			g.mu.Unlock()
+			return
+		}
+		g.mu.Unlock()
+
+		// Make the call outside the lock, so that new callers can queue the
+		// next call while this call runs.
+		g.call(c)
+	}
+}
+
+func (g *headRevisionGroup) call(c *headRevisionCall) {
+	ctx, cancel := context.WithTimeout(c.ctx, g.timeout)
+	defer cancel()
+
+	// This is the only write of c.rev and c.err. Callers read them only after
+	// <-c.done, and the close orders the writes before the reads. Thus all
+	// callers of the call get the same result.
+	c.rev, c.err = g.fetch(ctx)
+
+	// Close, not send, so that all callers that wait for the call wake up.
+	close(c.done)
+}
```

**File**: `internal/datastore/proxy/headrevision_bench_test.go` (added, +139/-0)
```diff
@@ -0,0 +1,139 @@
+package proxy
+
+import (
+	"context"
+	"fmt"
+	"runtime"
+	"slices"
+	"sync"
+	"sync/atomic"
+	"testing"
+	"time"
+
+	"resenje.org/singleflight"
+
+	"github.com/authzed/spicedb/internal/datastore/revisions"
+	"github.com/authzed/spicedb/pkg/datastore"
+)
+
+// sleepingHeadRevisionDatastore answers HeadRevision after a fixed round trip.
+// The Nth call returns revision N and records its start time. Thus a test can
+// find if a caller got a revision from a call that started before the caller
+// asked.
+type sleepingHeadRevisionDatastore struct {
+	datastore.Datastore
+
+	roundTrip time.Duration
+	calls     atomic.Uint64
+
+	mu     sync.Mutex
+	starts []time.Time // GUARDED_BY(mu); starts[N-1] is the start time of call N
+}
+
+// callStart returns the start time of the call that read rev.
+func (f *sleepingHeadRevisionDatastore) callStart(rev datastore.Revision) time.Time {
+	f.mu.Lock()
+	defer f.mu.Unlock()
+	return f.starts[uint64(rev.(revisions.TransactionIDRevision))-1]
+}
+
+func (f *sleepingHeadRevisionDatastore) HeadRevision(ctx context.Context) (datastore.RevisionWithSchemaHash, error) {
+	f.mu.Lock()
+	n := f.calls.Add(1)
+	f.starts = append(f.starts, time.Now())
+	f.mu.Unlock()
+
+	select {
+	case <-time.After(f.roundTrip):
+		return datastore.RevisionWithSchemaHash{Revision: revisions.NewForTransactionID(n)}, nil
+	case <-ctx.Done():
+		return datastore.RevisionWithSchemaHash{Revision: datastore.NoRevision}, ctx.Err()
+	}
+}
+
+// joinInFlightHeadRevision is a baseline. A caller shares any call in the
+// group, also a call that started before the caller arrived.
+type joinInFlightHeadRevision struct {
+	datastore.Datastore
+
+	group singleflight.Group[string, datastore.RevisionWithSchemaHash]
+}
+
+func (j *joinInFlightHeadRevision) HeadRevision(ctx context.Context) (datastore.RevisionWithSchemaHash, error) {
+	rev, _, err := j.group.Do(ctx, "", j.Datastore.HeadRevision)
+	return rev, err
+}
+
+// BenchmarkHeadRevision runs concurrent callers against a datastore with a
+// fixed round trip. It reports these metrics:
+//   - p50-µs and p99-µs: the latency of each caller.
+//   - calls/op: the datastore calls for each caller.
+//   - stale/op: the fraction of callers that got a revision from a call that
+//     started before the caller asked. Such a revision can miss a write that
+//     was acknowledged before the caller asked.
+//   - max-stale-µs: the largest time from the start of such a call to the
+//     request of the caller.
+func BenchmarkHeadRevision(b *testing.B) {
+	strategies := []struct {
+		name string
+		wrap func(datastore.Datastore) datastore.Datastore
+	}{
+		{"unshared", func(d datastore.Datastore) datastore.Datastore { return d }},
+		{"join-in-flight", func(d datastore.Datastore) datastore.Datastore { return &joinInFlightHeadRevision{Datastore: d} }},
+		{"join-next", NewSingleflightDatastoreProxy},
+	}
+
+	for _, roundTrip := range []time.Duration{200 * time.Microsecond, time.Millisecond} {
+		for _, parallelism := range []int{1, 4, 32} {
+			for _, s := range strategies {
+				name := fmt.Sprintf("rtt=%s/callers=%d/%s", roundTrip, parallelism*runtime.GOMAXPROCS(0), s.name)
+				b.Run(name, func(b *testing.B) {
+					fake := &sleepingHeadRevisionDatastore{roundTrip: roundTrip}
+					ds := s.wrap(fake)
+
+					var mu sync.Mutex
+					var latencies []time.Duration
+					var stale int
+					var maxStale time.Duration
+
+					b.SetParallelism(parallelism)
+					b.ResetTimer()
+					b.RunParallel(func(pb *testing.PB) {
+						local := make([]time.Duration, 0, 1024)
+						var localStale int
+						var localMaxStale time.Duration
+						for pb.Next() {
+							start := time.Now()
+							rev, err := ds.HeadRevision(b.Context())
+							if err != nil {
+								b.Error(err)
+								return
+							}
+							local = append(local, time.Since(start))
+							if age := start.Sub(fake.callStart(rev.Revision)); age > 0 {
+								localStale++
+								localMaxStale = max(localMaxStale, age)
+							}
+						}
+						mu.Lock()
+						latencies = append(latencies, local...)
+						stale += localStale
+						maxStale = max(maxStale, localMaxStale)
+						mu.Unlock()
+					})
+					b.StopTimer()
+
+					slices.Sort(latencies)
+					quantile := func(q float64) float64 {
+						return float64(latencies[int(q*float64(len(latencies)-1))].Microseconds())
+					}
+					b.ReportMetric(quantile(0.5), "p50-µs")
+					b.ReportMetric(quantile(0.99), "p99-µs")
+					b.ReportMetric(float64(fake.calls.Load())/float64(len(latencies)), "calls/op")
+					b.ReportMetric(float64(stale)/float64(len(latencies)), "stale/op")
+					b.ReportMetric(float64(maxStale.Microseconds()), "max-stale-µs")
+				})
+			}
+		}
+	}
+}
```

**File**: `internal/datastore/proxy/headrevision_test.go` (added, +247/-0)
```diff
@@ -0,0 +1,247 @@
+package proxy
+
+import (
+	"context"
+	"sync"
+	"sync/atomic"
+	"testing"
+	"testing/synctest"
+	"time"
+
+	"github.com/stretchr/testify/require"
+
+	"github.com/authzed/spicedb/internal/datastore/revisions"
+	"github.com/authzed/spicedb/pkg/datastore"
+)
+
+// gatedHeadRevisionDatastore returns revision N from its Nth HeadRevision call.
+// Each call waits until the test sends to release, or until its context stops.
+type gatedHeadRevisionDatastore struct {
+	datastore.Datastore
+
+	release chan struct{}
+
+	mu        sync.Mutex
+	calls     uint64 // GUARDED_BY(mu)
+	cancelled int    // GUARDED_BY(mu)
+}
+
+func newGatedHeadRevisionDatastore() *gatedHeadRevisionDatastore {
+	return &gatedHeadRevisionDatastore{release: make(chan struct{})}
+}
+
+func (f *gatedHeadRevisionDatastore) HeadRevision(ctx context.Context) (datastore.RevisionWithSchemaHash, error) {
+	f.mu.Lock()
+	f.calls++
+	n := f.calls
+	f.mu.Unlock()
+
+	select {
+	case <-f.release:
+		return datastore.RevisionWithSchemaHash{Revision: revisions.NewForTransactionID(n)}, nil
+	case <-ctx.Done():
+		f.mu.Lock()
+		f.cancelled++
+		f.mu.Unlock()
+		return datastore.RevisionWithSchemaHash{Revision: datastore.NoRevision}, ctx.Err()
+	}
+}
+
+func (f *gatedHeadRevisionDatastore) callCount() uint64 {
+	f.mu.Lock()
+	defer f.mu.Unlock()
+	return f.calls
+}
+
+func (f *gatedHeadRevisionDatastore) cancelledCount() int {
+	f.mu.Lock()
+	defer f.mu.Unlock()
+	return f.cancelled
+}
+
+type headRevisionResult struct {
+	rev datastore.RevisionWithSchemaHash
+	err error
+}
+
+func startHeadRevision(ctx context.Context, ds datastore.Datastore) <-chan headRevisionResult {
+	ch := make(chan headRevisionResult, 1)
+	go func() {
+		rev, err := ds.HeadRevision(ctx)
+		ch <- headRevisionResult{rev, err}
+	}()
+	return ch
+}
+
+func requireRevision(t *testing.T, ch <-chan headRevisionResult, txID uint64) {
+	t.Helper()
+	r := <-ch
+	require.NoError(t, r.err)
+	require.True(t, r.rev.Revision.Equal(revisions.NewForTransactionID(txID)), "got %s, want %d", r.rev.Revision, txID)
+}
+
+// TestHeadRevisionDoesNotShareCallStartedBeforeCaller tests the fully_consistent
+// case. A call that is in progress can miss a write that was acknowledged
+// during the call. A caller that arrives after the write must not get the
+// result of that call.
+func TestHeadRevisionDoesNotShareCallStartedBeforeCaller(t *testing.T) {
+	synctest.Test(t, func(t *testing.T) {
+		fake := newGatedHeadRevisionDatastore()
+		ds := NewSingleflightDatastoreProxy(fake)
+
+		first := startHeadRevision(t.Context(), ds)
+		synctest.Wait()
+		require.Equal(t, uint64(1), fake.callCount())
+
+		second := startHeadRevision(t.Context(), ds)
+		synctest.Wait()
+		require.Equal(t, uint64(1), fake.callCount(), "the second caller must wait, not start its own call")
+
+		fake.release <- struct{}{}
+		requireRevision(t, first, 1)
+
+		synctest.Wait()
+		require.Equal(t, uint64(2), fake.callCount(), "the second caller needs a call that started after it arrived")
+		fake.release <- struct{}{}
+		requireRevision(t, second, 2)
+	})
+}
+
+func TestHeadRevisionCallersArrivingDuringACallShareTheNext(t *testing.T) {
+	synctest.Test(t, func(t *testing.T) {
+		fake := newGatedHeadRevisionDatastore()
+		ds := NewSingleflightDatastoreProxy(fake)
+
+		first := startHeadRevision(t.Context(), ds)
+		synctest.Wait()
+
+		const waiting = 10
+		results := make([]<-chan headRevisionResult, 0, waiting)
+		for range waiting {
+			results = append(results, startHeadRevision(t.Context(), ds))
+		}
+		synctest.Wait()
+
+		fake.release <- struct{}{}
+		requireRevision(t, first, 1)
+		synctest.Wait()
+		fake.release <- struct{}{}
+		for _, r := range results {
+			requireRevision(t, r, 2)
+		}
+		require.Equal(t, uint64(2), fake.callCount())
+	})
+}
+
+func TestHeadRevisionCallsWhenIdle(t *testing.T) {
+	synctest.Test(t, func(t *testing.T) {
+		fake := newGatedHeadRevisionDatastore()
+		ds := NewSingleflightDatastoreProxy(fake)
+
+		for i := range uint64(3) {
+			r := startHeadRevision(t.Context(), ds)
+			synctest.Wait()
+			fake.release <- struct{}{}
+			requireRevision(t, r, i+1)
+		}
+	})
+}
+
+// TestHeadRevisionCallerLeavesQueuedCall checks that a caller can leave before
+// its call is made, and that other callers continue to use the queued call.
+func TestHeadRevisionCallerLeavesQueuedCall(t *testing.T) {
+	synctest.Test(t, func(t *testing.T) {
+		fake := newGatedHeadRevisionDatastore()
+		ds := NewSingleflightDatastoreProxy(fake)
+
+		first := startHeadRevision(t.Context(), ds)
+		synctest.Wait()
+
+		// B joins the queued call. Then B leaves.
+		ctx, cancel := context.WithCancel(t.Context())
+		second := startHeadRevision(ctx, ds)
+		synctest.Wait()
+		cancel()
+		require.ErrorIs(t, (<-second).err, context.Canceled)
+
+		// C joins the same queued call.
+		third := startHeadRevision(t.Context(), ds)
+		synctest.Wait()
+
+		fake.release <- struct{}{}
+		requireRevision(t, first, 1)
+		synctest.Wait()
+		fake.release
```

**File**: `internal/datastore/proxy/singleflight.go` (modified, +4/-6)
```diff
@@ -12,11 +12,11 @@ import (
 // NewSingleflightDatastoreProxy creates a new Datastore proxy which
 // deduplicates calls to Datastore methods that can share results.
 func NewSingleflightDatastoreProxy(d datastore.Datastore) datastore.Datastore {
-	return &singleflightProxy{delegate: d}
+	return &singleflightProxy{delegate: d, headRev: headRevisionGroup{fetch: d.HeadRevision, timeout: defaultHeadRevisionTimeout}}
 }
 
 type singleflightProxy struct {
-	headRevGroup  singleflight.Group[string, datastore.RevisionWithSchemaHash]
+	headRev       headRevisionGroup
 	checkRevGroup singleflight.Group[string, string]
 	statsGroup    singleflight.Group[string, datastore.Stats]
 	delegate      datastore.Datastore
@@ -61,10 +61,8 @@ func (p *singleflightProxy) HeadRevision(ctx context.Context) (datastore.Revisio
 	ctx, span := tracer.Start(ctx, "singleflightProxy.HeadRevision")
 	defer span.End()
 
-	rev, _, err := p.headRevGroup.Do(ctx, "", func(ctx context.Context) (datastore.RevisionWithSchemaHash, error) {
-		return p.delegate.HeadRevision(ctx)
-	})
-	return rev, err
+	// HeadRevision does not use singleflight. See headRevisionGroup.
+	return p.headRev.do(ctx)
 }
 
 func (p *singleflightProxy) RevisionFromString(serialized string) (datastore.Revision, error) {
```

**File**: `pkg/consistency/test/consistency.go` (modified, +4/-0)
```diff
@@ -110,6 +110,10 @@ func ConsistencyForEngine(t *testing.T, engineID string, tester dstest.Datastore
 		}
 	}
 
+	t.Run("fully-consistent-read-after-write", func(t *testing.T) {
+		fullyConsistentReadAfterWrite(t, newDatastore(t))
+	})
+
 	for _, filePath := range consistencyTestFiles {
 		t.Run(path.Base(filePath), func(t *testing.T) {
 			// Fixtures are independent: each gets its own datastore, and the test
```

**File**: `pkg/consistency/test/readafterwrite.go` (added, +146/-0)
```diff
@@ -0,0 +1,146 @@
+package test
+
+import (
+	"context"
+	"fmt"
+	"sync"
+	"sync/atomic"
+	"testing"
+	"time"
+
+	"github.com/stretchr/testify/require"
+	"google.golang.org/grpc"
+
+	v1 "github.com/authzed/authzed-go/proto/authzed/api/v1"
+
+	"github.com/authzed/spicedb/internal/testserver"
+	"github.com/authzed/spicedb/pkg/datastore"
+)
+
+const (
+	readAfterWriteDuration   = 5 * time.Second
+	readAfterWriteWriters    = 8
+	readAfterWriteBackground = 32
+)
+
+// fullyConsistentReadAfterWrite checks that a fully_consistent request sees a
+// write that was acknowledged before the request. It runs against one SpiceDB
+// server with the default datastore proxies, on an empty datastore.
+//
+// Background callers send fully_consistent checks without a stop. Thus the
+// server always has a head revision call in progress. Each writer uses its own
+// relationships, and it does these steps in a loop:
+//  1. Write a relationship. Then check it with fully_consistent. The check
+//     must find the permission.
+//  2. Delete the relationship. Then check it with fully_consistent. The check
+//     must not find the permission.
+func fullyConsistentReadAfterWrite(t *testing.T, ds datastore.Datastore) {
+	conn := testserver.TestClusterWithDispatch(t, 1, ds)[0]
+
+	_, err := v1.NewSchemaServiceClient(conn).WriteSchema(t.Context(), &v1.WriteSchemaRequest{
+		Schema: `definition user {}
+definition document {
+	relation viewer: user
+	permission view = viewer
+}`,
+	})
+	require.NoError(t, err)
+
+	// The writers stop at end. The requests do not use end as a deadline,
+	// because then a request in progress at end fails.
+	end := time.Now().Add(readAfterWriteDuration)
+	running := func() bool { return time.Now().Before(end) && !t.Failed() }
+
+	ctx, cancelBackground := context.WithCancel(t.Context())
+	var background sync.WaitGroup
+	for i := range readAfterWriteBackground {
+		background.Go(func() {
+			check := checkRequest(fmt.Sprintf("background%d", i), "user0")
+			for ctx.Err() == nil {
+				_, _ = v1.NewPermissionsServiceClient(conn).CheckPermission(ctx, check)
+			}
+		})
+	}
+
+	var rounds, missedWrites, missedDeletes atomic.Uint64
+	var writers sync.WaitGroup
+	for i := range readAfterWriteWriters {
+		writers.Go(func() {
+			for n := 0; running(); n++ {
+				doc, user := fmt.Sprintf("writer%d_%d", i, n), fmt.Sprintf("user%d_%d", i, n)
+
+				if !writeRelationship(t, conn, v1.RelationshipUpdate_OPERATION_TOUCH, doc, user) {
+					return
+				}
+				has, ok := checkFullyConsistent(t, conn, doc, user)
+				if !ok {
+					return
+				}
+				if !has {
+					missedWrites.Add(1)
+				}
+
+				if !writeRelationship(t, conn, v1.RelationshipUpdate_OPERATION_DELETE, doc, user) {
+					return
+				}
+				has, ok = checkFullyConsistent(t, conn, doc, user)
+				if !ok {
+					return
+				}
+				if has {
+					missedDeletes.Add(1)
+				}
+				rounds.Add(1)
+			}
+		})
+	}
+	writers.Wait()
+	cancelBackground()
+	background.Wait()
+
+	t.Logf("%d rounds: %d checks after a write did not see it, %d checks after a delete did not see it",
+		rounds.Load(), missedWrites.Load(), missedDeletes.Load())
+	require.NotZero(t, rounds.Load())
+	require.Zero(t, missedWrites.Load(), "fully_consistent checks after an acknowledged write")
+	require.Zero(t, missedDeletes.Load(), "fully_consistent checks after an acknowledged delete")
+}
+
+func checkRequest(doc, user string) *v1.CheckPermissionRequest {
+	return &v1.CheckPermissionRequest{
+		Consistency: &v1.Consistency{Requirement: &v1.Consistency_FullyConsistent{FullyConsistent: true}},
+		Resource:    &v1.ObjectReference{ObjectType: "document", ObjectId: doc},
+		Permission:  "view",
+		Subject:     &v1.SubjectReference{Object: &v1.ObjectReference{ObjectType: "user", ObjectId: user}},
+	}
+}
+
+// writeRelationship returns false if the write failed. A failed write fails
+// the test.
+func writeRelationship(t *testing.T, conn *grpc.ClientConn, op v1.RelationshipUpdate_Operation, doc, user string) bool {
+	_, err := v1.NewPermissionsServiceClient(conn).WriteRelationships(t.Context(), &v1.WriteRelationshipsRequest{
+		Updates: []*v1.RelationshipUpdate{{
+			Operation: op,
+			Relationship: &v1.Relationship{
+				Resource: &v1.ObjectReference{ObjectType: "document", ObjectId: doc},
+				Relation: "viewer",
+				Subject:  &v1.SubjectReference{Object: &v1.ObjectReference{ObjectType: "user", ObjectId: user}},
+			},
+		}},
+	})
+	if err != nil {
+		t.Errorf("write relationship: %v", err)
+		return false
+	}
+	return true
+}
+
+// checkFullyConsistent returns whether the user has the permission. The second
+// result is false if the check failed. A failed check fails the test.
+func checkFullyConsistent(t *testing.T, conn *grpc.ClientConn, doc, user string) (bool, bool) {
+	resp, err := v1.NewPermissionsServiceClient(conn).CheckPermission(t.Context(), checkRequest(doc, user))
+	if err != nil {
+		t.Errorf("check permission: %v", err)
+		return false, false
+	}
+	return resp.Permissionship == v1.
```

**File**: `pkg/datastore/context.go` (modified, +5/-1)
```diff
@@ -61,8 +61,12 @@ func (p *ctxProxy) CheckRevision(ctx context.Context, revision Revision) error {
 	return p.delegate.CheckRevision(context.WithoutCancel(ctx), revision)
 }
 
+// HeadRevision passes the context through unchanged, like OptimizedRevision.
+//
+// The singleflight proxy layered above this one makes the call with its own
+// context and time limit, not the context of a request.
 func (p *ctxProxy) HeadRevision(ctx context.Context) (RevisionWithSchemaHash, error) {
-	return p.delegate.HeadRevision(context.WithoutCancel(ctx))
+	return p.delegate.HeadRevision(ctx)
 }
 
 func (p *ctxProxy) RevisionFromString(serialized string) (Revision, error) {
```

#### Recent Merged Pull Requests:
- **PR #3582** (2026-12-14): chore: roll changelog (@tstirrat15)
- **PR #3579** (2026-12-14): fix: prevent PostgreSQL watch and pool regressions (@josephschorr)
- **PR #3578** (2026-12-14): chore: use new buf action (@tstirrat15)
- **PR #3576** (2026-12-14): chore: 1.57.2 mergeback (@tstirrat15)
- **PR #3575** (2026-12-14): fix(datastore): share a head revision call only with callers that arrive before it starts (@ecordell)
- **PR #3573** (2026-12-14): chore(deps): bump golang.org/x/net to v0.64.0 and klauspost/compress to v1.20.3 (@ostafen)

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

## X. stop LR2 and LR3 dispatches from sharing cache entries

**RULE**:
When implementing operations in `CHANGELOG.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in authzed/spicedb. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `82659b7e`: stop LR2 and LR3 dispatches from sharing cache entries. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `CHANGELOG.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
- Server: the `--experimental-lookup-resources-version` help text now says that LR2 and LR3 are not supported at the same time. Every node of a cluster must use the same value, except for the brief window of a rollout that changes it. Behavior is unchanged. (https://github.com/authzed/spicedb/pull/3554)
- Dispatch: LookupResources2 and LookupResources3 dispatches no longer share dispatch cache entries. With the same parameters and no cursor, both had the same cache key, so a node could serve cached LR3 results for an LR2 request, for example while a rollout changed `--experimental-lookup-resources-version`. The LR3 results decoded as LR2 responses without metadata, and the requesting node crashed with a nil pointer dereference in the caching dispatcher. The results were also wrong: several LR3 items merged into one LR2 resource, so resources were lost. LR3 now has its own cache key prefix. (https://github.com/authzed/spicedb/pull/3554)
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `82659b7e` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
