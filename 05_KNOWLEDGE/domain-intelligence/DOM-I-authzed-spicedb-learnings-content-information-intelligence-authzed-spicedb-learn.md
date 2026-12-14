# Domain I — Content & Information Intelligence: Content & Information Intelligence: authzed-spicedb-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "authzed-spicedb-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-14T14:06:34.422Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-authzed-spicedb-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [authzed-spicedb-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-14T14:06:34.422Z`  
> **Learning ID**: `LEARN-EVO-authzed-spicedb-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain I (Content & Information Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), G (Architecture Intelligence), A (Human & Need Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 80%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from authzed-spicedb-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/authzed-spicedb-learnings.md`  
> **Source**: github ([https://github.com/authzed/spicedb](https://github.com/authzed/spicedb))  
> **Source Version**: `fe9ab8b6`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-14T14:06:25.807Z  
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
> **Harvest Timestamp**: 2026-12-14T14:06:25.802Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `authzed/spicedb`
- **Description**: Open Source, Google Zanzibar-inspired database for scalably storing and querying fine-grained authorization data
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md, Dockerfile
- **Stars / Engagement**: 7275 stars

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
- **Issue #3573** (2026-12-14): **chore(deps): bump golang.org/x/net to v0.64.0 and klauspost/compress to v1.20.3**
  *Symptoms*: New advisories make **Lint Everything** (vulncheck) and **Analyze Code and Docker Image with Trivvy** fail on every PR whose CI ran after they were published (for example #3570, #3569, #3558, #3554, #3543).  - **GO-2026-7051**, excessive CPU use in IDNA processing, fixed in `golang.org/x/net` v0.64.0. govulncheck reports it as reachable from `pkg/releases/releases.go` through `http.Client.Do`. Bumped in the root, `e2e` and `magefiles` modules. `golang.org/x/crypto` moves to v0.60.0 in `e2e` and `magefiles` as a result. The standard-library half of the advisory is already fixed by Go 1.27.5, which CI uses. - **CVE-2026-116591** in `klauspost/compress/zstd`, fixed in v1.20.2. Trivy reports it for v1.20.1, which `magefiles/go.mod` required. The root module was already on v1.20.3, so `magefiles` now matches it.  Verification: `go build ./...`; `go vet` in `e2e` and in `magefiles` (`-tags mage`); `govulncheck ./...` under Go 1.27.5 reports no vulnerabilities.  🤖 Generated with [Claude Code](https://claude.com/claude-code) 

- **Issue #3570** (2026-12-14): **fix(datalayer): report a stored schema write concurrent with the watch start**
  *Symptoms*: ## Summary  On Postgres, in a schema mode that reads the single-store schema (`--experimental-schema-mode` set to `read-new-write-both` or `read-new-write-new`), a Watch that includes schema changes can miss a schema write for good.  The write is missed when it was still in progress at the moment the Watch's starting revision was taken.  ## Cause  `watchViaStoredSchema` (`pkg/datalayer/watch.go`, added in #3513) compared a stored schema write only when `update.Revision.GreaterThan(previousRevision)`. The check is there so that a change delivered again is not compared against a later schema. On Postgres it also drops writes it should report:  1. A schema write S starts. Postgres records its revision from the snapshot it takes when it starts. 2. Another write T starts and commits while S is still in progress. 3. The Watch starts from a revision C taken now. C sees T but not S, because S is in its in-progress list. 4. S commits. The Postgres watch delivers it, since its xid is not visible in C. 5. S's revision doesn't know T, and C doesn't know S. The two snapshots are concurrent, so `GreaterThan` is false. 6. The write is dropped, and its definitions are never reported.  ## Fix  Skip only writes **at or before** the last one compared:  ```go if !update.Revision.Equal(previousRevision) && !update.Revision.LessThan(previousRevision) { ```  - **Repeated deliveries are still skipped.** A repeat has the same revision. The out-of-order repeats the emit-immediately strategy can produc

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

### Incident Patch 1: `fe9ab8b6` (2026-12-14)
**Commit Message**: fix(datalayer): report a stored schema write concurrent with the watch start (#3570)

* fix(datalayer): report a stored schema write concurrent with the watch start

watchViaStoredSchema compared a stored schema write only when its revision
was greater than the last one compared, so that a change delivered again is
not compared against a later schema. Postgres revisions are transaction
snapshots and only partially ordered: a schema write that started before the
watch's starting revision was taken, and committed after, is concurrent with
it. Neither revision is greater, the starting revision does not see the
write, and the Postgres watch delivers it, yet the write was dropped and its
definitions never reported.

Skip only writes at or before the last one compared. A concurrent write
cannot be one already compared: every schema write updates the same
schema_revision row, so two of them never commit concurrently.

Adds a unit test over a partially ordered revision type, and a Postgres test
that holds a schema write open while another write commits, then watches
from the head revision taken in between.

* changelog: link PR 3570

**File**: `CHANGELOG.md` (modified, +1/-0)
```diff
@@ -20,6 +20,7 @@ The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).
 
 ### Fixed
 - Build with `golang.org/x/net` v0.64.0, which fixes GO-2026-7051, excessive CPU use in IDNA processing that the update check in `pkg/releases` reaches through `net/http`. (https://github.com/authzed/spicedb/pull/3573)
+- Postgres, single-store schema (`--experimental-schema-mode` set to `read-new-write-both` or `read-new-write-new`): a Watch that includes schema changes no longer misses a schema write that was still in progress when the revision it starts from was taken. Postgres revisions are transaction snapshots, so such a write's revision is neither before nor after the starting revision. The Watch compared a stored schema write only when its revision was after the last one compared, so it dropped that write and never reported its definitions. It now skips only writes at or before the last one compared, which is all a repeated delivery can be. CockroachDB, Spanner and memdb revisions are totally ordered and were not affected; MySQL does not support schema watches. (https://github.com/authzed/spicedb/pull/3570)
 - CockroachDB (without relationship integrity): `ReadRelationships`, relationship counters, precondition checks and `DeleteRelationships` (except limited batches with `optional_allow_partial_deletions`, which still use the primary key) no longer force `ix_relation_tuple_by_subject_relation` for a filter with an exact resource ID, no resource relation, and a subject type and relation but no subject ID (for example `org:acme` with `role#member`). That index could scan every relationship of the resource type, subject type and subject relation before filtering to the requested ID; CockroachDB now picks the access path from its statistics. Result order and cursors are unchanged. (https://github.com/authzed/spicedb/issues/3563)
 - Schema compiler: composable schema `import` paths now use slash-separated `fs.FS` path operations (`path.Join` and `path.Dir`) instead of OS-specific `filepath` separators, fixing `readfile ...: invalid argument` failures when compiling schemas with subdirectory imports on Windows. (https://github.com/authzed/spicedb/issues/3525)
 - Schema: this fix applies to the single-store schema (`--experimental-schema-mode` set to `read-new-write-both` or `read-new-write-new`). An `at_least_as_fresh` request with a ZedToken from a write no longer reads the whole stored schema at each step of the dispatch tree. A ZedToken from a write had no schema hash. When the token was newer than the optimized revision, the request did not use the schema cache. Each such request read the schema once for each dispatch step, so its cost increased with the schema size and the dispatch fan-out. `WriteRelationships` and `DeleteRelationships` now return ZedTokens with the schema hash. Some tokens have no schema hash, such as tokens from earlier versions. For these tokens, SpiceDB now uses a revision that is at least as fresh as the token and has a known schema hash. This is the newest revision that the server observed from its revision lookups and writes, or the head revision if the token is newer. The legacy schema modes do not change.
```

**File**: `internal/datastore/postgres/postgres_shared_test.go` (modified, +116/-0)
```diff
@@ -28,10 +28,14 @@ import (
 	"github.com/authzed/spicedb/internal/datastore/proxy/indexcheck"
 	"github.com/authzed/spicedb/internal/testfixtures"
 	testdatastore "github.com/authzed/spicedb/internal/testserver/datastore"
+	"github.com/authzed/spicedb/pkg/datalayer"
 	"github.com/authzed/spicedb/pkg/datastore"
 	"github.com/authzed/spicedb/pkg/datastore/options"
 	"github.com/authzed/spicedb/pkg/datastore/test"
 	"github.com/authzed/spicedb/pkg/namespace"
+	core "github.com/authzed/spicedb/pkg/proto/core/v1"
+	"github.com/authzed/spicedb/pkg/schemadsl/compiler"
+	"github.com/authzed/spicedb/pkg/schemadsl/generator"
 	"github.com/authzed/spicedb/pkg/tuple"
 )
 
@@ -230,6 +234,16 @@ func testPostgresDatastore(t *testing.T, config postgresTestConfig) {
 				MigrationPhase(config.migrationPhase),
 			))
 
+			t.Run("StoredSchemaWriteConcurrentWithWatchStart", createDatastoreTest(
+				b,
+				StoredSchemaWriteConcurrentWithWatchStartTest,
+				RevisionQuantization(0),
+				GCWindow(1*time.Millisecond),
+				GCInterval(disableBackgroundGC),
+				WatchBufferLength(50),
+				MigrationPhase(config.migrationPhase),
+			))
+
 			t.Run("RepairTransactionsTest", createDatastoreTest(
 				b,
 				RepairTransactionsTest,
@@ -1489,6 +1503,108 @@ func LongTransactionWatchTest(t *testing.T, ds datastore.Datastore) {
 	}
 }
 
+// StoredSchemaWriteConcurrentWithWatchStartTest starts a watch, in a schema mode
+// that reads the unified stored schema, from a revision taken while a schema write
+// is still in progress, and checks the write is reported once it commits.
+// Postgres records a write's revision from the snapshot it starts with, so a
+// write that commits before the starting revision is taken, but after the schema
+// write began, makes the two revisions concurrent: neither is greater.
+func StoredSchemaWriteConcurrentWithWatchStartTest(t *testing.T, ds datastore.Datastore) {
+	ctx := t.Context()
+	dl := datalayer.NewDataLayer(ds, datalayer.WithSchemaMode(datalayer.SchemaModeReadNewWriteNew))
+
+	writeSchema := func(ctx context.Context, rwt datalayer.ReadWriteTransaction, defs ...*core.NamespaceDefinition) error {
+		schemaDefs := make([]datastore.SchemaDefinition, 0, len(defs))
+		compilerDefs := make([]compiler.SchemaDefinition, 0, len(defs))
+		for _, def := range defs {
+			schemaDefs = append(schemaDefs, def)
+			compilerDefs = append(compilerDefs, def)
+		}
+		schemaText, _, err := generator.GenerateSchema(ctx, compilerDefs)
+		if err != nil {
+			return err
+		}
+		_, err = rwt.WriteSchema(ctx, schemaDefs, schemaText, nil)
+		return err
+	}
+
+	user := namespace.Namespace("user")
+	document := namespace.Namespace("document", namespace.MustRelation("viewer", nil, namespace.AllowedRelation("user", "...")))
+
+	_, err := dl.ReadWriteTx(ctx, func(ctx context.Context, rwt datalayer.ReadWriteTransaction) error {
+		return writeSchema(ctx, rwt, user)
+	})
+	require.NoError(t, err)
+
+	// Hold a schema write open. Retries are off: a retry would start over from a
+	// snapshot that sees the writes below.
+	written := make(chan struct{})
+	release := make(chan struct{})
+	type result struct {
+		rev datastore.Revision
+		err error
+	}
+	schemaWrite := make(chan result, 1)
+	go func() {
+		rev, err := dl.ReadWriteTx(ctx, func(ctx context.Context, rwt datalayer.ReadWriteTransaction) error {
+			if err := writeSchema(ctx, rwt, user, document); err != nil {
+				return err
+			}
+			close(written)
+			<-release
+			return nil
+		}, options.WithDisableRetries(true))
+		schemaWrite <- result{rev, err}
+	}()
+
+	select {
+	case <-written:
+	case res := <-schemaWrite:
+		require.NoError(t, res.err)
+		require.FailNow(t, "schema write committed before it was released")
+	}
+
+	// A write that starts and commits while the schema write is in progress.
+	_, err = ds.ReadWriteTx(ctx, func(ctx context.Context, rwt datastore.ReadWriteTransaction) error {
+		return rwt.WriteRelationships(ctx, []tuple.RelationshipUpdate{
+			tuple.Touch(tuple.MustParse("document:doc1#viewer@user:alice")),
+		})
+	})
+	require.NoError(t, err)
+
+	head, err := ds.HeadRevision(ctx)
+	require.NoError(t, err)
+	start := head.Revision
+
+	close(release)
+	res := <-schemaWrite
+	require.NoError(t, res.err)
+
+	require.False(t, res.rev.Equal(start), "the scenario needs a schema write concurrent with the starting revision")
+	require.False(t, res.rev.GreaterThan(start), "the scenario needs a schema write concurrent with the starting revision")
+	require.False(t, res.rev.LessThan(start), "the scenario needs a schema write concurrent with the starting revision")
+
+	watchCtx, cancel := context.WithTimeout(ctx, 10*time.Second)
+	defer cancel()
+	changes, errs := dl.Watch(watchCtx, start, datastore.WatchOptions{Content: datastore.WatchSchema})
+	for {
+		select {
+		case change, ok := <-changes:
+			require.True(t, ok, "watch ended without reporting the schema write")
+			for _, def := range change.ChangedDefinitions {
+				if def.GetName() == "document" {
+				
```

**File**: `pkg/datalayer/watch.go` (modified, +10/-2)
```diff
@@ -68,8 +68,16 @@ func watchViaStoredSchema(
 					update.StoredSchemaChanged = false
 
 					// A datastore may deliver a change more than once. A write that was already
-					// compared must not be compared again, as it would be against a later schema.
-					if update.Revision.GreaterThan(previousRevision) {
+					// compared must not be compared again, as it would be against a later schema,
+					// so a write at or before the last one compared is skipped.
+					//
+					// That is not the same as comparing only writes after it. Postgres revisions
+					// are partially ordered: a schema write that started before the watch's
+					// starting revision was taken, and committed after, is concurrent with it.
+					// Neither is greater, yet the starting revision does not see the write. It
+					// cannot be a write already compared: schema writes all update the same row,
+					// so two of them never commit concurrently.
+					if !update.Revision.Equal(previousRevision) && !update.Revision.LessThan(previousRevision) {
 						current, err := readStoredSchemaForWatch(ctx, ds, update.Revision)
 						if err != nil {
 							errs <- watchErrorFor(ctx, err)
```

**File**: `pkg/datalayer/watch_test.go` (added, +175/-0)
```diff
@@ -0,0 +1,175 @@
+package datalayer_test
+
+import (
+	"context"
+	"slices"
+	"strconv"
+	"testing"
+	"time"
+
+	"github.com/stretchr/testify/require"
+
+	"github.com/authzed/spicedb/pkg/datalayer"
+	"github.com/authzed/spicedb/pkg/datastore"
+	core "github.com/authzed/spicedb/pkg/proto/core/v1"
+)
+
+// partialRevision is a revision from a partial order, like a Postgres snapshot:
+// two revisions are ordered by seq unless they are marked concurrent, in which
+// case neither is greater or less than the other.
+type partialRevision struct {
+	seq        int
+	concurrent []int
+}
+
+func (r partialRevision) String() string { return strconv.Itoa(r.seq) }
+
+func (r partialRevision) Equal(o datastore.Revision) bool {
+	other, ok := o.(partialRevision)
+	return ok && other.seq == r.seq
+}
+
+func (r partialRevision) GreaterThan(o datastore.Revision) bool {
+	other, ok := o.(partialRevision)
+	return ok && !slices.Contains(r.concurrent, other.seq) && r.seq > other.seq
+}
+
+func (r partialRevision) LessThan(o datastore.Revision) bool {
+	other, ok := o.(partialRevision)
+	return ok && !slices.Contains(r.concurrent, other.seq) && r.seq < other.seq
+}
+
+func (r partialRevision) ByteSortable() bool { return false }
+
+// storedSchemaDatastore replays fixed watch changes and serves the stored
+// schema written at each revision.
+type storedSchemaDatastore struct {
+	datastore.Datastore
+	schemas map[int]*core.StoredSchema_V1StoredSchema
+	changes []datastore.RevisionChanges
+}
+
+func (ds *storedSchemaDatastore) Watch(_ context.Context, _ datastore.Revision, opts datastore.WatchOptions) (<-chan datastore.RevisionChanges, <-chan error) {
+	if opts.Content&datastore.WatchStoredSchema == 0 {
+		panic("the DataLayer must watch the stored schema in a read-new mode")
+	}
+	// Unbuffered, and errs closed last, so every change is received before the
+	// watch can see the end of the stream.
+	changes := make(chan datastore.RevisionChanges)
+	errs := make(chan error)
+	go func() {
+		for _, change := range ds.changes {
+			changes <- change
+		}
+		close(changes)
+		close(errs)
+	}()
+	return changes, errs
+}
+
+func (ds *storedSchemaDatastore) SnapshotReader(rev datastore.Revision) datastore.Reader {
+	return storedSchemaReader{schema: ds.schemas[rev.(partialRevision).seq]}
+}
+
+type storedSchemaReader struct {
+	datastore.Reader
+	schema *core.StoredSchema_V1StoredSchema
+}
+
+func (r storedSchemaReader) ReadStoredSchema(context.Context) (*datastore.ReadOnlyStoredSchema, error) {
+	return datastore.NewReadOnlyStoredSchema(&core.StoredSchema{
+		Version:      1,
+		VersionOneof: &core.StoredSchema_V1{V1: r.schema},
+	}), nil
+}
+
+func storedSchema(hash string, namespaces ...string) *core.StoredSchema_V1StoredSchema {
+	defs := make(map[string]*core.NamespaceDefinition, len(namespaces))
+	for _, name := range namespaces {
+		defs[name] = &core.NamespaceDefinition{Name: name}
+	}
+	return &core.StoredSchema_V1StoredSchema{SchemaHash: hash, NamespaceDefinitions: defs}
+}
+
+func TestWatchViaStoredSchemaRevisionOrder(t *testing.T) {
+	t.Parallel()
+
+	start := partialRevision{seq: 2, concurrent: []int{1}}
+
+	tests := []struct {
+		name    string
+		schemas map[int]*core.StoredSchema_V1StoredSchema
+		changes []datastore.RevisionChanges
+		want    [][]string
+	}{
+		{
+			// A schema write that started before the watch's starting revision and
+			// committed after it, as on Postgres: the starting revision does not see
+			// it, yet neither revision is greater than the other.
+			name: "write concurrent with the starting revision",
+			schemas: map[int]*core.StoredSchema_V1StoredSchema{
+				1: storedSchema("new", "user", "doc"),
+				2: storedSchema("old", "user"),
+			},
+			changes: []datastore.RevisionChanges{
+				{Revision: partialRevision{seq: 1, concurrent: []int{2}}, StoredSchemaChanged: true},
+			},
+			want: [][]string{{"doc"}},
+		},
+		{
+			// A write delivered again after a later one must not be compared against
+			// the later schema, or it would read as a revert.
+			name: "older write delivered again",
+			schemas: map[int]*core.StoredSchema_V1StoredSchema{
+				2: storedSchema("v1", "user"),
+				3: storedSchema("v2", "user", "doc"),
+				4: storedSchema("v3", "user", "doc", "folder"),
+			},
+			changes: []datastore.RevisionChanges{
+				{Revision: partialRevision{seq: 3}, StoredSchemaChanged: true},
+				{Revision: partialRevision{seq: 4}, StoredSchemaChanged: true},
+				{Revision: partialRevision{seq: 3}, StoredSchemaChanged: true},
+			},
+			want: [][]string{{"doc"}, {"folder"}},
+		},
+		{
+			name: "same write delivered twice",
+			schemas: map[int]*core.StoredSchema_V1StoredSchema{
+				2: storedSchema("v1", "user"),
+				3: storedSchema("v2", "user", "doc"),
+			},
+			changes: []datastore.RevisionChanges{
+				{Revision: partialRevision{seq: 3}, StoredSchemaChanged: true},
+				{Revision: partialRevision{seq: 3}, StoredSchemaChanged: true},
+			},
+			want: [][]string{{"doc"}},
+		},
+	}
+
```

#### Recent Merged Pull Requests:
- **PR #3573** (2026-12-14): chore(deps): bump golang.org/x/net to v0.64.0 and klauspost/compress to v1.20.3 (@ostafen)
- **PR #3570** (2026-12-14): fix(datalayer): report a stored schema write concurrent with the watch start (@ostafen)
- **PR #3567** (2026-12-10): fix(v1): include optional resource ID prefix in ReadRelationships cursor hash (@khaledmoayad)
- **PR #3566** (2026-12-08): fix(crdb): stop forcing subject-relation index for resource ID filters (@ivanauth)
- **PR #3560** (closed): chore(deps): bump the go-mod group across 3 directories with 21 updates (@dependabot[bot])
- **PR #3559** (2026-12-07): feat(datastore): record query errors dropped after the consumer stops on the span (@adhikbuilds)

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

## X. datalayer): report a stored schema write concurrent with the watch start

**RULE**:
When implementing operations in `CHANGELOG.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in authzed/spicedb. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `fe9ab8b6`: datalayer): report a stored schema write concurrent with the watch start. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `CHANGELOG.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
- Postgres, single-store schema (`--experimental-schema-mode` set to `read-new-write-both` or `read-new-write-new`): a Watch that includes schema changes no longer misses a schema write that was still in progress when the revision it starts from was taken. Postgres revisions are transaction snapshots, so such a write's revision is neither before nor after the starting revision. The Watch compared a stored schema write only when its revision was after the last one compared, so it dropped that write and never reported its definitions. It now skips only writes at or before the last one compared, which is all a repeated delivery can be. CockroachDB, Spanner and memdb revisions are totally ordered and were not affected; MySQL does not support schema watches. (https://github.com/authzed/spicedb/pull/3570)
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `fe9ab8b6` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
