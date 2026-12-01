# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: liftbridge-io-liftbridge-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "liftbridge-io-liftbridge-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-01T04:30:34.988Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-liftbridge-io-liftbridge-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [liftbridge-io-liftbridge-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-01T04:30:34.988Z`  
> **Learning ID**: `LEARN-EVO-liftbridge-io-liftbridge-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), L (Deployment & Operations Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 77%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from liftbridge-io-liftbridge-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/liftbridge-io-liftbridge-learnings.md`  
> **Source**: github ([https://github.com/liftbridge-io/liftbridge](https://github.com/liftbridge-io/liftbridge))  
> **Source Version**: `95aa9d60`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-01T04:30:28.319Z  
> **Learning ID**: `learn-github-liftbridge-io-liftbridge`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): liftbridge-io/liftbridge

> **Canonical Artifact**: `07_PROJECT_LEARNING/liftbridge-io-liftbridge-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/liftbridge-io/liftbridge](https://github.com/liftbridge-io/liftbridge))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-01T04:30:28.313Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `liftbridge-io/liftbridge`
- **Description**: Open source streaming and pipeline engine: durable, replicated streams with native pipelines and connectors, every one free. Single binary, written in Go.
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md, Dockerfile
- **Stars / Engagement**: 2806 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: go.mod, README.md, Dockerfile.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `server/commitlog/util.go`
```
package commitlog

import (
	"fmt"
	"os"
	"path/filepath"
	"sort"
	"sync/atomic"

	"github.com/pkg/errors"
)

// findSegment returns the first segment whose next assignable offset is
// greater than the given offset. Returns nil and the index where the segment
// would be if there is no such segment.
func findSegment(segments []*segment, offset int64) (*segment, int) {
	n := len(segments)
	idx := sort.Search(n, func(i int) bool {
		return segments[i].NextOffset() > offset
	})
	if idx == n {
		return nil, idx
	}
	return segments[idx], idx
}

// findSegmentContains returns the first segment whose next assignable offset
// is greater than the given offset and a bool indicating if the returned
// segment contains the offset, meaning the offset is between the segment's
// base offset and next assignable offset. Note that because the segment could
// be compacted, "contains" does not guarantee the offset is actually present,
// only that it's within the bounds.
func findSegmentContains(segments []*segment, offset int64) (*segment, bool) {
	seg, _ := findSegment(segments, offset)
	if seg == nil {
		return nil, false
	}
	return seg, seg.BaseOffset <= offset
}

// findSegmentIndexByTimestamp returns the index of the first segment whose
// base timestamp is greater than the given timestamp. Returns the index where
// the segment would be if there is no segment whose base timestamp is greater,
// i.e. the length of the slice.
func findSegmentIndexByTimestamp(segments []*segment, timestamp int64) (int, error) {
	var (
		n   = len(segments)
		err error
	)
	idx := sort.Search(n, func(i int) bool {
		// Read the first entry in the segment to determine the base timestamp.
		var entry entry
		if e := segments[i].Index.ReadEntryAtLogOffset(&entry, 0); e != nil {
			err = e
			return true
		}
		return entry.Timestamp > timestamp
	})
	return idx, err
}

// findSegmentByBaseOffset returns the first segment whose base offset is
// greater than or equal to the given offset. Returns nil if there is no such
// segment.
func findSegmentByBaseOffset(segments []*segment, offset int64) *segment {
	n := len(segments)
	idx := sort.Search(n, func(i int) bool {
		return segments[i].BaseOffset >= offset
	})
	if idx == n {
		return nil
	}
	return segments[idx]
}

func roundDown(total, factor int64) int64 {
	return factor * (total / factor)
}

func exists(path string) bool {
	_, err := os.Stat(path)
	return err == nil
}

// removeSegmentFiles removes the log and index files of a segment with the
// given suffix (e.g. a temporary copy left by an interrupted cleaning or
// truncation), if present.
func removeSegmentFiles(path string, baseOffset int64, suffix string) error {
	for _, name := range []string{
		filepath.Join(path, fmt.Sprintf(fileFormat, baseOffset, logSuffix+suffix)),
		filepath.Join(path, fmt.Sprintf(fileFormat, baseOffset, indexSuffix+suffix)),
	} {
		if err := os.Remove(name); err != nil && !os.IsNotExist(err) {
			return err
		}
	}
	return nil
}

// syncFile makes the file's data durable. A failure is reported as fatal by
// callers: after a failed fsync the kernel may have dropped the dirty pages,
// so retrying could report success for lost data.
func syncFile(f *os.File) error {
	fsOp("sync", f.Name())
	if err := f.Sync(); err != nil {
		return errors.Wrapf(err, "fsync of %s failed", f.Name())
	}
	return nil
}

// syncDir makes the directory's entries (created, renamed and removed files)
// durable.
func syncDir(path string) error {
	fsOp("dirsync", path)
	d, err := os.Open(path)
	if err != nil {
		return err
	}
	defer d.Close()
	if err := d.Sync(); err != nil {
		return errors.Wrapf(err, "fsync of directory %s failed", path)
	}
	return nil
}

// fsOpHook, if set, is called before each file operation that matters for
// durability: "create", "sync", "dirsync", "rename", "unlink", "checkpoint"
// (tests check their order).
var fsOpHook atomic.Value // func(op, path string)

func fsOp(op, path string) {
	if hook, ok := fsOpHook.Load().(func(op, path string)); ok && hook != nil {
		hook(op, path)
	}
}

```

### Core Architecture Module: `api/py/api_pb2.py`
```
# -*- coding: utf-8 -*-
# Generated by the protocol buffer compiler.  DO NOT EDIT!
# NO CHECKED-IN PROTOBUF GENCODE
# source: api.proto
# Protobuf Python Version: 7.35.1
"""Generated protocol buffer code."""
from google.protobuf import descriptor as _descriptor
from google.protobuf import descriptor_pool as _descriptor_pool
from google.protobuf import runtime_version as _runtime_version
from google.protobuf import symbol_database as _symbol_database
from google.protobuf.internal import builder as _builder
_runtime_version.ValidateProtobufRuntimeVersion(
    _runtime_version.Domain.PUBLIC,
    7,
    35,
    1,
    '',
    'api.proto'
)
# @@protoc_insertion_point(imports)

_sym_db = _symbol_database.Default()




DESCRIPTOR = _descriptor_pool.Default().AddSerializedFile(b'\n\tapi.proto\x12\x05proto\"\x1e\n\rNullableInt64\x12\r\n\x05value\x18\x01 \x01(\x03\"\x1e\n\rNullableInt32\x12\r\n\x05value\x18\x01 \x01(\x05\"\x1d\n\x0cNullableBool\x12\r\n\x05value\x18\x01 \x01(\x08\"\xe1\x05\n\x13\x43reateStreamRequest\x12\x0c\n\x04name\x18\x02 \x01(\t\x12\x19\n\x11replicationFactor\x18\x04 \x01(\x05\x12\x12\n\npartitions\x18\x05 \x01(\x05\x12/\n\x11retentionMaxBytes\x18\x06 \x01(\x0b\x32\x14.proto.NullableInt64\x12\x32\n\x14retentionMaxMessages\x18\x07 \x01(\x0b\x32\x14.proto.NullableInt64\x12-\n\x0fretentionMaxAge\x18\x08 \x01(\x0b\x32\x14.proto.NullableInt64\x12-\n\x0f\x63leanerInterval\x18\t \x01(\x0b\x32\x14.proto.NullableInt64\x12-\n\x0fsegmentMaxBytes\x18\n \x01(\x0b\x32\x14.proto.NullableInt64\x12+\n\rsegmentMaxAge\x18\x0b \x01(\x0b\x32\x14.proto.NullableInt64\x12\x32\n\x14\x63ompactMaxGoroutines\x18\x0c \x01(\x0b\x32\x14.proto.NullableInt32\x12+\n\x0e\x63ompactEnabled\x18\r \x01(\x0b\x32\x13.proto.NullableBool\x12+\n\rautoPauseTime\x18\x0e \x01(\x0b\x32\x14.proto.NullableInt64\x12:\n\x1d\x61utoPauseDisableIfSubscribers\x18\x0f \x01(\x0b\x32\x13.proto.NullableBool\x12$\n\x06minIsr\x18\x10 \x01(\x0b\x32\x14.proto.NullableInt32\x12\x39\n\x1coptimisticConcurrencyControl\x18\x11 \x01(\x0b\x32\x13.proto.NullableBool\x12\'\n\nencryption\x18\x12 \x01(\x0b\x32\x13.proto.NullableBoolJ\x04\x08\x01\x10\x02J\x04\x08\x03\x10\x04R\x07subjectR\x05group\"\x16\n\x14\x43reateStreamResponse\"#\n\x13\x44\x65leteStreamRequest\x12\x0c\n\x04name\x18\x01 \x01(\t\"\x16\n\x14\x44\x65leteStreamResponse\"I\n\x12PauseStreamRequest\x12\x0c\n\x04name\x18\x01 \x01(\t\x12\x12\n\npartitions\x18\x02 \x03(\x05\x12\x11\n\tresumeAll\x18\x03 \x01(\x08\"\x15\n\x13PauseStreamResponse\"N\n\x18SetStreamReadonlyRequest\x12\x0c\n\x04name\x18\x01 \x01(\t\x12\x12\n\npartitions\x18\x02 \x03(\x05\x12\x10\n\x08readonly\x18\x03 \x01(\x08\"\x1b\n\x19SetStreamReadonlyResponse\"C\n\x08\x43onsumer\x12\x0f\n\x07groupId\x18\x01 \x01(\t\x12\x12\n\ngroupEpoch\x18\x02 \x01(\x04\x12\x12\n\nconsumerId\x18\x03 \x01(\t\"\xd1\x02\n\x10SubscribeRequest\x12\x0e\n\x06stream\x18\x01 \x01(\t\x12\x11\n\tpartition\x18\x02 \x01(\x05\x12+\n\rstartPosition\x18\x03 \x01(\x0e\x32\x14.proto.StartPosition\x12\x17\n\x0bstartOffset\x18\x04 \x01(\x03\x42\x02\x30\x01\x12\x1a\n\x0estartTimestamp\x18\x05 \x01(\x03\x42\x02\x30\x01\x12\x16\n\x0ereadISRReplica\x18\x06 \x01(\x08\x12\x0e\n\x06resume\x18\x07 \x01(\x08\x12)\n\x0cstopPosition\x18\x08 \x01(\x0e\x32\x13.proto.StopPosition\x12\x16\n\nstopOffset\x18\t \x01(\x03\x42\x02\x30\x01\x12\x19\n\rstopTimestamp\x18\n \x01(\x03\x42\x02\x30\x01\x12!\n\x08\x63onsumer\x18\x0b \x01(\x0b\x32\x0f.proto.Consumer\x12\x0f\n\x07reverse\x18\x0c \x01(\x08\"7\n\x14\x46\x65tchMetadataRequest\x12\x0f\n\x07streams\x18\x01 \x03(\t\x12\x0e\n\x06groups\x18\x02 \x03(\t\"\x9b\x01\n\x15\x46\x65tchMetadataResponse\x12\x1e\n\x07\x62rokers\x18\x01 \x03(\x0b\x32\r.proto.Broker\x12-\n\x0estreamMetadata\x18\x02 \x03(\x0b\x32\x15.proto.StreamMetadata\x12\x33\n\rgroupMetadata\x18\x03 \x03(\x0b\x32\x1c.proto.ConsumerGroupMetadata\"B\n\x1d\x46\x65tchPartitionMetadataRequest\x12\x0e\n\x06stream\x18\x01 \x01(\t\x12\x11\n\tpartition\x18\x02 \x01(\x05\"L\n\x1e\x46\x65tchPartitionMetadataResponse\x12*\n\x08metadata\x18\x01 \x01(\x0b\x32\x18.proto.PartitionMetadata\"\x9c\x02\n\x0ePublishRequest\x12\x0b\n\x03key\x18\x01 \x01(\x0c\x12\r\n\x05value\x18\x02 \x01(\x0c\x12\x0e\n\x06stream\x18\x03 \x01(\t\x12\x11\n\tpartition\x18\x04 \x01(\x05\x12\x33\n\x07headers\x18\x05 \x03(\x0b\x32\".proto.PublishRequest.HeadersEntry\x12\x15\n\rcorrelationId\x18\x07 \x01(\t\x12#\n\tackPolicy\x18\x08 \x01(\x0e\x32\x10.proto.AckPolicy\x12\x1a\n\x0e\x65xpectedOffset\x18\t \x01(\x03\x42\x02\x30\x01\x1a.\n\x0cHeadersEntry\x12\x0b\n\x03key\x18\x01 \x01(\t\x12\r\n\x05value\x18\x02 \x01(\x0c:\x02\x38\x01J\x04\x08\x06\x10\x07R\x08\x61\x63kInbox\"\xe7\x01\n\x11PublishAsyncError\x12+\n\x04\x63ode\x18\x01 \x01(\x0e\x32\x1d.proto.PublishAsyncError.Code\x12\x0f\n\x07message\x18\x02 \x01(\t\"\x93\x01\n\x04\x43ode\x12\x0b\n\x07UNKNOWN\x10\x00\x12\x0f\n\x0b\x42\x41\x44_REQUEST\x10\x01\x12\r\n\tNOT_FOUND\x10\x02\x12\x0c\n\x08INTERNAL\x10\x03\x12\x0c\n\x08READONLY\x10\x04\x12\x14\n\x10INCORRECT_OFFSET\x10\x05\x12\x15\n\x11\x45NCRYPTION_FAILED\x10\x06\x12\x15\n\x11PERMISSION_DENIED\x10\x07\"o\n\x0fPublishResponse\x12\x17\n\x03\x61\x63k\x18\x01 \x01(\x0b\x32\n.proto.Ack\x12,\n\nasyncError\x18\x02 \x01(\x0b\x32\x18.proto.PublishAsyncError\x12\x15\n\rcorrelationId\x18\x03 \x01(\t\"[\n\x10SetCursorRequest\x12\x0e\n\x06stream\x18\x01 \x01(\t\x12\x11\n\tpartition\x18\x02 \x01(\x05\x12\x10\n\x08\x63ursorId\x18\x03 \x01(\t\x12\x12\n\x06offset\x18\x04 \x01(\x03\x42\x02\x30\x01\"\x13\n\x11SetCursorResponse\"I\n\x12\x46\x65tchCursorRequest\x12\x0e\n\x06stream\x18\x01 \x01(\t\x12\x11\n\tpartition\x18\x02 \x01(\x05\x12\x10\n\x08\x63ursorId\x18\x03 \x01(\t\")\n\x13\x46\x65tchCursorResponse\x12\x12\n\x06offset\x18\x01 \x01(\x03\x42\x02\x30\x01\"P\n\x18JoinConsumerGroupRequest\x12\x0f\n\x07groupId\x18\x01 \x01(\t\x12\x12\n\nconsumerId\x18\x02 \x01(\t\x12\x0f\n\x07streams\x18\x03 \x03(\t\"\x80\x01\n\x19JoinConsumerGroupResponse\x12\x13\n\x0b\x63oordinator\x18\x01 \x01(\t\x12\x11\n\x05\x65poch\x18\x02 \x01(\x04\x42\x02\x30\x01\x12\x1b\n\x0f\x63onsumerTimeout\x18\x03 \x01(\x03\x42\x02\x30\x01\x12\x1e\n\x12\x63oordinatorTimeout\x18\x04 \x01(\x03\x42\x02\x30\x01\"@\n\x19LeaveConsumerGroupRequest\x12\x0f\n\x07groupId\x18\x01 \x01(\t\x12\x12\n\nconsumerId\x18\x02 \x01(\t\"\x1c\n\x1aLeaveConsumerGroupResponse\"^\n$FetchConsumerGroupAssignmentsRequest\x12\x0f\n\x07groupId\x18\x01 \x01(\t\x12\x12\n\nconsumerId\x18\x02 \x01(\t\x12\x11\n\x05\x65poch\x18\x03 \x01(\x04\x42\x02\x30\x01\"9\n\x13PartitionAssignment\x12\x0e\n\x06stream\x18\x01 \x01(\t\x12\x12\n\npartitions\x18\x02 \x03(\x05\"k\n%FetchConsumerGroupAssignmentsResponse\x12\x11\n\x05\x65poch\x18\x01 \x01(\x04\x42\x02\x30\x01\x12/\n\x0b\x61ssignments\x18\x02 \x03(\x0b\x32\x1a.proto.PartitionAssignment\"t\n%ReportConsumerGroupCoordinatorRequest\x12\x0f\n\x07groupId\x18\x01 \x01(\t\x12\x12\n\nconsumerId\x18\x02 \x01(\t\x12\x13\n\x0b\x63oordinator\x18\x03 \x01(\t\x12\x11\n\x05\x65poch\x18\x04 \x01(\x04\x42\x02\x30\x01\"(\n&ReportConsumerGroupCoordinatorResponse\"]\n\x06\x42roker\x12\n\n\x02id\x18\x01 \x01(\t\x12\x0c\n\x04host\x18\x02 \x01(\t\x12\x0c\n\x04port\x18\x03 \x01(\x05\x12\x16\n\x0epartitionCount\x18\x04 \x01(\x05\x12\x13\n\x0bleaderCount\x18\x05 \x01(\x05\"\xa5\x02\n\x0eStreamMetadata\x12\x0c\n\x04name\x18\x01 \x01(\t\x12*\n\x05\x65rror\x18\x03 \x01(\x0e\x32\x1b.proto.StreamMetadata.Error\x12\x39\n\npartitions\x18\x04 \x03(\x0b\x32%.proto.StreamMetadata.PartitionsEntry\x12\x1d\n\x11\x63reationTimestamp\x18\x05 \x01(\x03\x42\x02\x30\x01\x1aK\n\x0fPartitionsEntry\x12\x0b\n\x03key\x18\x01 \x01(\x05\x12\'\n\x05value\x18\x02 \x01(\x0b\x32\x18.proto.PartitionMetadata:\x02\x38\x01\"#\n\x05\x45rror\x12\x06\n\x02OK\x10\x00\x12\x12\n\x0eUNKNOWN_STREAM\x10\x01J\x04\x08\x02\x10\x03R\x07subject\"\xa7\x01\n\x15\x43onsumerGroupMetadata\x12\x0f\n\x07groupId\x18\x01 \x01(\t\x12\x31\n\x05\x65rror\x18\x02 \x01(\x0e\x32\".proto.ConsumerGroupMetadata.Error\x12\x13\n\x0b\x63oordinator\x18\x03 \x01(\t\x12\x11\n\x05\x65poch\x18\x04 \x01(\x04\x42\x02\x30\x01\"\"\n\x05\x45rror\x12\x06\n\x02OK\x10\x00\x12\x11\n\rUNKNOWN_GROUP\x10\x01\"S\n\x18PartitionEventTimestamps\x12\x1a\n\x0e\x66irstTimestamp\x18\x01 \x01(\x03\x42\x02\x30\x01\x12\x1b\n\x0flatestTimestamp\x18\x02 \x01(\x03\x42\x02\x30\x01\"\xe1\x02\n\x11PartitionMetadata\x12\n\n\x02id\x18\x01 \x01(\x05\x12\x0e\n\x06leader\x18\x02 \x01(\t\x12\x10\n\x08replicas\x18\x03 \x03(\t\x12\x0b\n\x03isr\x18\x04 \x03(\t\x12\x19\n\rhighWatermark\x18\x05 \x01(\x03\x42\x02\x30\x01\x12\x18\n\x0cnewestOffset\x18\x06 \x01(\x03\x42\x02\x30\x01\x12\x0e\n\x06paused\x18\x07 \x01(\x08\x12\x10\n\x08readonly\x18\x08 \x01(\x08\x12\x43\n\x1amessagesReceivedTimestamps\x18\t \x01(\x0b\x32\x1f.proto.PartitionEventTimestamps\x12\x38\n\x0fpauseTimestamps\x18\n \x01(\x0b\x32\x1f.proto.PartitionEventTimestamps\x12;\n\x12readonlyTimestamps\x18\x0b \x01(\x0b\x32\x1f.proto.PartitionEventTimestamps\"\xaa\x02\n\x07Message\x12\x12\n\x06offset\x18\x01 \x01(\x03\x42\x02\x30\x01\x12\x0b\n\x03key\x18\x02 \x01(\x0c\x12\r\n\x05value\x18\x03 \x01(\x0c\x12\x15\n\ttimestamp\x18\x04 \x01(\x03\x42\x02\x30\x01\x12\x0e\n\x06stream\x18\x05 \x01(\t\x12\x11\n\tpartition\x18\x06 \x01(\x05\x12,\n\x07headers\x18\t \x03(\x0b\x32\x1b.proto.Message.HeadersEntry\x1a.\n\x0cHeadersEntry\x12\x0b\n\x03key\x18\x01 \x01(\t\x12\r\n\x05value\x18\x02 \x01(\x0c:\x02\x38\x01J\x04\x08\x07\x10\x08J\x04\x08\x08\x10\tJ\x04\x08\n\x10\x0bJ\x04\x08\x0b\x10\x0cJ\x04\x08\x0c\x10\rR\x07subjectR\x0creplySubjectR\x08\x61\x63kInboxR\rcorrelationIdR\tackPolicy\"\xe6\x02\n\x03\x41\x63k\x12\x0e\n\x06stream\x18\x01 \x01(\t\x12\x12\n\x06offset\x18\x04 \x01(\x03\x42\x02\x30\x01\x12\x15\n\rcorrelationId\x18\x06 \x01(\t\x12#\n\tackPolicy\x18\x07 \x01(\x0e\x32\x10.proto.AckPolicy\x12\x1e\n\x12receptionTimestamp\x18\x08 \x01(\x03\x42\x02\x30\x01\x12\x1b\n\x0f\x63ommitTimestamp\x18\t \x01(\x03\x42\x02\x30\x01\x12\"\n\x08\x61\x63kError\x18\n \x01(\x0e\x32\x10.proto.Ack.Error\x12\x11\n\tpartition\x18\x0b \x01(\x05\"Q\n\x05\x45rror\x12\x06\n\x02OK\x10\x00\x12\x0b\n\x07
```

### Core Architecture Module: `api/py/api_pb2_grpc.py`
```
# Generated by the gRPC Python protocol compiler plugin. DO NOT EDIT!
"""Client and server classes corresponding to protobuf-defined services."""
import grpc
import warnings

import api_pb2 as api__pb2

GRPC_GENERATED_VERSION = '1.86.0'
GRPC_VERSION = grpc.__version__
_version_not_supported = False

try:
    from grpc._utilities import first_version_is_lower
    _version_not_supported = first_version_is_lower(GRPC_VERSION, GRPC_GENERATED_VERSION)
except ImportError:
    _version_not_supported = True

if _version_not_supported:
    raise RuntimeError(
        f'The grpc package installed is at version {GRPC_VERSION},'
        + ' but the generated code in api_pb2_grpc.py depends on'
        + f' grpcio>={GRPC_GENERATED_VERSION}.'
        + f' Please upgrade your grpc module to grpcio>={GRPC_GENERATED_VERSION}'
        + f' or downgrade your generated code using grpcio-tools<={GRPC_VERSION}.'
    )


class APIStub:
    """API is the main Liftbridge server interface clients interact with.
    """

    def __init__(self, channel):
        """Constructor.

        Args:
            channel: A grpc.Channel.
        """
        self.CreateStream = channel.unary_unary(
                '/proto.API/CreateStream',
                request_serializer=api__pb2.CreateStreamRequest.SerializeToString,
                response_deserializer=api__pb2.CreateStreamResponse.FromString,
                _registered_method=True)
        self.DeleteStream = channel.unary_unary(
                '/proto.API/DeleteStream',
                request_serializer=api__pb2.DeleteStreamRequest.SerializeToString,
                response_deserializer=api__pb2.DeleteStreamResponse.FromString,
                _registered_method=True)
        self.PauseStream = channel.unary_unary(
                '/proto.API/PauseStream',
                request_serializer=api__pb2.PauseStreamRequest.SerializeToString,
                response_deserializer=api__pb2.PauseStreamResponse.FromString,
                _registered_method=True)
        self.SetStreamReadonly = channel.unary_unary(
                '/proto.API/SetStreamReadonly',
                request_serializer=api__pb2.SetStreamReadonlyRequest.SerializeToString,
                response_deserializer=api__pb2.SetStreamReadonlyResponse.FromString,
                _registered_method=True)
        self.Subscribe = channel.unary_stream(
                '/proto.API/Subscribe',
                request_serializer=api__pb2.SubscribeRequest.SerializeToString,
                response_deserializer=api__pb2.Message.FromString,
                _registered_method=True)
        self.FetchMetadata = channel.unary_unary(
                '/proto.API/FetchMetadata',
                request_serializer=api__pb2.FetchMetadataRequest.SerializeToString,
                response_deserializer=api__pb2.FetchMetadataResponse.FromString,
                _registered_method=True)
        self.FetchPartitionMetadata = channel.unary_unary(
                '/proto.API/FetchPartitionMetadata',
                request_serializer=api__pb2.FetchPartitionMetadataRequest.SerializeToString,
                response_deserializer=api__pb2.FetchPartitionMetadataResponse.FromString,
                _registered_method=True)
        self.Publish = channel.unary_unary(
                '/proto.API/Publish',
                request_serializer=api__pb2.PublishRequest.SerializeToString,
                response_deserializer=api__pb2.PublishResponse.FromString,
                _registered_method=True)
        self.PublishAsync = channel.stream_stream(
                '/proto.API/PublishAsync',
                request_serializer=api__pb2.PublishRequest.SerializeToString,
                response_deserializer=api__pb2.PublishResponse.FromString,
                _registered_method=True)
        self.SetCursor = channel.unary_unary(
                '/proto.API/SetCursor',
                request_serializer=api__pb2.SetCursorRequest.SerializeToString,
                response_deserializer=api__pb2.SetCursorResponse.FromString,
                _registered_method=True)
        self.FetchCursor = channel.unary_unary(
                '/proto.API/FetchCursor',
                request_serializer=api__pb2.FetchCursorRequest.SerializeToString,
                response_deserializer=api__pb2.FetchCursorResponse.FromString,
                _registered_method=True)
        self.JoinConsumerGroup = channel.unary_unary(
                '/proto.API/JoinConsumerGroup',
                request_serializer=api__pb2.JoinConsumerGroupRequest.SerializeToString,
                response_deserializer=api__pb2.JoinConsumerGroupResponse.FromString,
                _registered_method=True)
        self.LeaveConsumerGroup = channel.unary_unary(
                '/proto.API/LeaveConsumerGroup',
                request_serializer=api__pb2.LeaveConsumerGroupRequest.SerializeToString,
                response_deserializer=api__pb2.LeaveConsumerGroupResponse.FromString,
                _registered_method=True)
        self.FetchConsumerGroupAssignments = channel.unary_unary(
                '/proto.API/FetchConsumerGroupAssignments',
                request_serializer=api__pb2.FetchConsumerGroupAssignmentsRequest.SerializeToString,
                response_deserializer=api__pb2.FetchConsumerGroupAssignmentsResponse.FromString,
                _registered_method=True)
        self.ReportConsumerGroupCoordinator = channel.unary_unary(
                '/proto.API/ReportConsumerGroupCoordinator',
                request_serializer=api__pb2.ReportConsumerGroupCoordinatorRequest.SerializeToString,
                response_deserializer=api__pb2.ReportConsumerGroupCoordinatorResponse.FromString,
                _registered_method=True)


class APIServicer:
    """API is the main Liftbridge server interface clients interact with.
    """

    def CreateStream(self, request, context):
        """CreateStream creates a new stream. It returns an AlreadyExists status
        code if a stream with the given name already exists.
        """
        context.set_code(grpc.StatusCode.UNIMPLEMENTED)
        context.set_details('Method not implemented!')
        raise NotImplementedError('Method not implemented!')

    def DeleteStream(self, request, context):
        """DeleteStream deletes a stream.
        """
        context.set_code(grpc.StatusCode.UNIMPLEMENTED)
        context.set_details('Method not implemented!')
        raise NotImplementedError('Method not implemented!')

    def PauseStream(self, request, context):
        """PauseStream pauses a stream's partitions. If no partitions are
        specified, all of the stream's partitions will be paused. Partitions are
        resumed when they are published to via the Liftbridge Publish API.
        """
        context.set_code(grpc.StatusCode.UNIMPLEMENTED)
        context.set_details('Method not implemented!')
        raise NotImplementedError('Method not implemented!')

    def SetStreamReadonly(self, request, context):
        """SetStreamReadonly sets a read-only flag to a partition. Returns a
        NoSuchStream error code if the given stream or partition does not exist.
        """
        context.set_code(grpc.StatusCode.UNIMPLEMENTED)
        context.set_details('Method not implemented!')
        raise NotImplementedError('Method not implemented!')

    def Subscribe(self, request, context):
        """Subscribe creates an ephemeral subscription for the given stream. It
        begins to receive messages starting at the given offset and waits for
        new messages when it reaches the end of the stream. Use the request
        context to close the subscription.
        """
        context.set_code(grpc.StatusCode.UNIMPLEMENTED)
        context.set_details('Method not implemented!')
        raise NotImplementedError('Method not implemented!')

    def FetchMetadata(self, request, context):
        """FetchMetadata retrieves the latest cluster metadata, including stream
        broker information.
        """
        context.set_code(grpc.StatusCode.UNIMPLEMENTED)
        context.set_details('Method not implemented!')
        raise NotImplementedError('Method not implemented!')

    def FetchPartitionMetadata(self, request, context):
        """FetchPartitionMetadata retrieves the latest partition metadata from partition leader
        The main interest is to retrieve Highest Watermark and Newest Offset
        """
        context.set_code(grpc.StatusCode.UNIMPLEMENTED)
        context.set_details('Method not implemented!')
        raise NotImplementedError('Method not implemented!')

    def Publish(self, request, context):
        """Publish a new message to a stream. If the AckPolicy is not NONE and a
        deadline is provided, this will synchronously block until the ack is
        received. If the ack is not received in time, a DeadlineExceeded status
        code is returned.
        """
        context.set_code(grpc.StatusCode.UNIMPLEMENTED)
        context.set_details('Method not implemented!')
        raise NotImplementedError('Method not implemented!')

    def PublishAsync(self, request_iterator, context):
        """PublishAsync is used to asynchronously publish messages to a stream in a
        pipelined fashion. This returns a stream which will yield
        PublishResponses for messages whose AckPolicy is not NONE.
        """
        context.set_code(grpc.StatusCode.UNIMPLEMENTED)
        context.set_details('Method not implemented!')
        raise NotImplementedError('Method not implemented!')

    def SetCursor(self, request, context):
        """SetCursor stores a cursor position for a particular stream partition
        which is uniquely identified by an opaque string.

        NOTE: This is a beta endpoint and is subject to change. It is not
        included as part of Liftbridge's semantic versioning scheme.
        """
        context.set_code(grpc.StatusCode.UNIMPLEMENTED)
        context.set_details('Method not implem
```

### Core Architecture Module: `bench/common/message.go`
```
package common

import (
	"crypto/rand"
	"fmt"
)

// PreparedMessage holds a pre-generated message ready for publishing.
type PreparedMessage struct {
	Key   []byte
	Value []byte
}

// PreGenerateMessages creates all message batches upfront.
// This allows benchmarks to measure pure ingestion performance
// without including data generation time.
func PreGenerateMessages(numMessages, messageSize, batchSize int) [][]PreparedMessage {
	if batchSize <= 0 {
		batchSize = numMessages
	}

	numBatches := numMessages / batchSize
	remainder := numMessages % batchSize

	// Allocate batches
	totalBatches := numBatches
	if remainder > 0 {
		totalBatches++
	}

	batches := make([][]PreparedMessage, totalBatches)

	// Pre-generate the payload template once
	payload := make([]byte, messageSize)
	rand.Read(payload)

	msgIndex := 0
	for i := 0; i < numBatches; i++ {
		batches[i] = make([]PreparedMessage, batchSize)
		for j := 0; j < batchSize; j++ {
			batches[i][j] = PreparedMessage{
				Key:   []byte(fmt.Sprintf("key-%d", msgIndex)),
				Value: generatePayload(messageSize, payload),
			}
			msgIndex++
		}
	}

	// Handle remainder
	if remainder > 0 {
		batches[numBatches] = make([]PreparedMessage, remainder)
		for j := 0; j < remainder; j++ {
			batches[numBatches][j] = PreparedMessage{
				Key:   []byte(fmt.Sprintf("key-%d", msgIndex)),
				Value: generatePayload(messageSize, payload),
			}
			msgIndex++
		}
	}

	return batches
}

// PreGenerateMessagesFlat creates all messages as a flat slice.
// Useful when batch structure isn't needed.
func PreGenerateMessagesFlat(numMessages, messageSize int) []PreparedMessage {
	messages := make([]PreparedMessage, numMessages)

	// Pre-generate the payload template once
	payload := make([]byte, messageSize)
	rand.Read(payload)

	for i := 0; i < numMessages; i++ {
		messages[i] = PreparedMessage{
			Key:   []byte(fmt.Sprintf("key-%d", i)),
			Value: generatePayload(messageSize, payload),
		}
	}

	return messages
}

// generatePayload creates a new payload by copying and slightly modifying the template.
// This is more efficient than calling crypto/rand for every message.
func generatePayload(size int, template []byte) []byte {
	payload := make([]byte, size)
	copy(payload, template)
	// Add some variation by modifying a few bytes
	if size > 8 {
		rand.Read(payload[:8])
	}
	return payload
}

// TotalMessageCount returns the total number of messages across all batches.
func TotalMessageCount(batches [][]PreparedMessage) int {
	total := 0
	for _, batch := range batches {
		total += len(batch)
	}
	return total
}

// TotalByteSize returns the total bytes across all messages.
func TotalByteSize(batches [][]PreparedMessage) int64 {
	var total int64
	for _, batch := range batches {
		for _, msg := range batch {
			total += int64(len(msg.Value))
		}
	}
	return total
}

```

### Core Architecture Module: `bench/common/output.go`
```
package common

import (
	"encoding/json"
	"fmt"
	"os"
	"text/tabwriter"

	"github.com/dustin/go-humanize"
)

// BenchmarkResult holds the formatted benchmark results.
type BenchmarkResult struct {
	Duration          string  `json:"duration"`
	TotalMessages     int64   `json:"total_messages"`
	TotalBytes        int64   `json:"total_bytes"`
	MessagesPerSecond float64 `json:"messages_per_second"`
	BytesPerSecond    float64 `json:"bytes_per_second"`
	MBPerSecond       float64 `json:"mb_per_second"`
	LatencyMin        string  `json:"latency_min,omitempty"`
	LatencyMean       string  `json:"latency_mean,omitempty"`
	LatencyP50        string  `json:"latency_p50,omitempty"`
	LatencyP95        string  `json:"latency_p95,omitempty"`
	LatencyP99        string  `json:"latency_p99,omitempty"`
	LatencyP999       string  `json:"latency_p999,omitempty"`
	LatencyMax        string  `json:"latency_max,omitempty"`
	Errors            int64   `json:"errors"`
}

// PrintProducerResults outputs the producer benchmark results.
func PrintProducerResults(stats *Stats, format string) {
	result := BenchmarkResult{
		Duration:          stats.Duration().String(),
		TotalMessages:     stats.MessagesSent(),
		TotalBytes:        stats.BytesSent(),
		MessagesPerSecond: stats.MessagesPerSecond(),
		BytesPerSecond:    stats.BytesPerSecond(),
		MBPerSecond:       stats.MBPerSecond(),
		Errors:            stats.Errors(),
	}

	// Include latency stats if we have samples
	if stats.LatencyCount() > 0 {
		result.LatencyMin = stats.LatencyMin().String()
		result.LatencyMean = stats.LatencyMean().String()
		result.LatencyP50 = stats.LatencyPercentile(50).String()
		result.LatencyP95 = stats.LatencyPercentile(95).String()
		result.LatencyP99 = stats.LatencyPercentile(99).String()
		result.LatencyP999 = stats.LatencyPercentile(99.9).String()
		result.LatencyMax = stats.LatencyMax().String()
	}

	switch format {
	case "json":
		printJSON(result)
	default:
		printTextProducer(result)
	}
}

// PrintConsumerResults outputs the consumer benchmark results.
func PrintConsumerResults(stats *Stats, format string) {
	result := BenchmarkResult{
		Duration:          stats.Duration().String(),
		TotalMessages:     stats.MessagesReceived(),
		TotalBytes:        stats.BytesReceived(),
		MessagesPerSecond: stats.MessagesPerSecond(),
		BytesPerSecond:    stats.BytesPerSecond(),
		MBPerSecond:       stats.MBPerSecond(),
		Errors:            stats.Errors(),
	}

	switch format {
	case "json":
		printJSON(result)
	default:
		printTextConsumer(result)
	}
}

func printJSON(result BenchmarkResult) {
	enc := json.NewEncoder(os.Stdout)
	enc.SetIndent("", "  ")
	enc.Encode(result)
}

func printTextProducer(r BenchmarkResult) {
	w := tabwriter.NewWriter(os.Stdout, 0, 0, 2, ' ', 0)
	fmt.Fprintln(w, "")
	fmt.Fprintln(w, "=== Producer Benchmark Results ===")
	fmt.Fprintln(w, "")
	fmt.Fprintf(w, "Duration:\t%s\n", r.Duration)
	fmt.Fprintf(w, "Messages Sent:\t%s\n", humanize.Comma(r.TotalMessages))
	fmt.Fprintf(w, "Bytes Sent:\t%s\n", humanize.Bytes(uint64(r.TotalBytes)))
	fmt.Fprintf(w, "Throughput:\t%s msgs/sec\n", humanize.CommafWithDigits(r.MessagesPerSecond, 2))
	fmt.Fprintf(w, "Bandwidth:\t%.2f MB/sec\n", r.MBPerSecond)
	fmt.Fprintln(w, "")

	if r.LatencyP50 != "" {
		fmt.Fprintln(w, "--- Ack Latency ---")
		fmt.Fprintf(w, "Min:\t%s\n", r.LatencyMin)
		fmt.Fprintf(w, "Mean:\t%s\n", r.LatencyMean)
		fmt.Fprintf(w, "P50:\t%s\n", r.LatencyP50)
		fmt.Fprintf(w, "P95:\t%s\n", r.LatencyP95)
		fmt.Fprintf(w, "P99:\t%s\n", r.LatencyP99)
		fmt.Fprintf(w, "P99.9:\t%s\n", r.LatencyP999)
		fmt.Fprintf(w, "Max:\t%s\n", r.LatencyMax)
		fmt.Fprintln(w, "")
	}

	fmt.Fprintf(w, "Errors:\t%d\n", r.Errors)
	fmt.Fprintln(w, "")
	w.Flush()
}

func printTextConsumer(r BenchmarkResult) {
	w := tabwriter.NewWriter(os.Stdout, 0, 0, 2, ' ', 0)
	fmt.Fprintln(w, "")
	fmt.Fprintln(w, "=== Consumer Benchmark Results ===")
	fmt.Fprintln(w, "")
	fmt.Fprintf(w, "Duration:\t%s\n", r.Duration)
	fmt.Fprintf(w, "Messages Received:\t%s\n", humanize.Comma(r.TotalMessages))
	fmt.Fprintf(w, "Bytes Received:\t%s\n", humanize.Bytes(uint64(r.TotalBytes)))
	fmt.Fprintf(w, "Throughput:\t%s msgs/sec\n", humanize.CommafWithDigits(r.MessagesPerSecond, 2))
	fmt.Fprintf(w, "Bandwidth:\t%.2f MB/sec\n", r.MBPerSecond)
	fmt.Fprintln(w, "")
	fmt.Fprintf(w, "Errors:\t%d\n", r.Errors)
	fmt.Fprintln(w, "")
	w.Flush()
}

```

### Core Architecture Module: `bench/common/result.go`
```
package common

import (
	"context"
	"encoding/json"
	"fmt"
	"os"
	"syscall"
	"time"

	lift "github.com/liftbridge-io/liftbridge/client/v3"
	"github.com/serialx/hashring"
)

// Result is the machine-readable outcome of one benchmark run, printed as a
// single JSON object on stdout.
type Result struct {
	Tool        string         `json:"tool"`
	Label       string         `json:"label,omitempty"`
	Mode        string         `json:"mode"`
	Stream      string         `json:"stream"`
	Partitions  int            `json:"partitions"`
	RF          int            `json:"replication_factor"`
	Size        int            `json:"message_size"`
	AckPolicy   string         `json:"ack_policy,omitempty"`
	Concurrency int            `json:"concurrency,omitempty"`
	RateTarget  float64        `json:"rate_target,omitempty"`
	DurationS   float64        `json:"duration_s"`
	Attempted   int64          `json:"attempted"`
	Acked       int64          `json:"acked"`
	Errors      int64          `json:"errors"`
	MsgsPerS    float64        `json:"msgs_per_s"`
	MBPerS      float64        `json:"mb_per_s"`
	LatP50Us    int64          `json:"lat_p50_us"`
	LatP99Us    int64          `json:"lat_p99_us"`
	LatP999Us   int64          `json:"lat_p999_us"`
	LatMaxUs    int64          `json:"lat_max_us"`
	ClientCPUS  float64        `json:"client_cpu_s"`
	Routing     []RoutingEntry `json:"routing,omitempty"`
	Notes       []string       `json:"notes,omitempty"`
}

// RoutingEntry records where the client sends a partition's publishes (the
// broker its hashring picks) and which broker leads the partition.
type RoutingEntry struct {
	Partition int32  `json:"partition"`
	Leader    string `json:"leader"`
	Target    string `json:"target"`
	Local     bool   `json:"local"`
}

// Fill sets the throughput and latency fields from stats.
func (r *Result) Fill(stats *Stats) {
	r.DurationS = stats.Duration().Seconds()
	r.Acked = stats.MessagesSent() + stats.MessagesReceived()
	r.Errors = stats.Errors()
	if r.DurationS > 0 {
		r.MsgsPerS = float64(r.Acked) / r.DurationS
		r.MBPerS = float64(stats.TotalBytes()) / r.DurationS / 1024 / 1024
	}
	r.LatP50Us = stats.LatencyPercentile(50).Microseconds()
	r.LatP99Us = stats.LatencyPercentile(99).Microseconds()
	r.LatP999Us = stats.LatencyPercentile(99.9).Microseconds()
	r.LatMaxUs = stats.LatencyMax().Microseconds()
	r.ClientCPUS = ProcessCPUSeconds()
}

// Print writes the result as one JSON line on stdout.
func (r *Result) Print() {
	b, err := json.Marshal(r)
	if err != nil {
		fmt.Fprintf(os.Stderr, "failed to encode result: %v\n", err)
		os.Exit(1)
	}
	fmt.Println(string(b))
}

// Logf logs progress to stderr (stdout carries only the JSON result).
func Logf(format string, args ...interface{}) {
	fmt.Fprintf(os.Stderr, format+"\n", args...)
}

// ProcessCPUSeconds returns the user+system CPU time this process used.
func ProcessCPUSeconds() float64 {
	var ru syscall.Rusage
	if err := syscall.Getrusage(syscall.RUSAGE_SELF, &ru); err != nil {
		return 0
	}
	return time.Duration(ru.Utime.Nano() + ru.Stime.Nano()).Seconds()
}

// Routing computes, for each partition of the stream, the broker the Go client
// routes publishes to and the partition leader. It reproduces the Go client's
// choice (client/, unchanged since go-liftbridge v2.4.0): a hashring over the
// metadata's broker addresses plus the bootstrap addresses, keyed by
// "stream:partition" (brokers.go, metadata.go).
func Routing(ctx context.Context, client lift.Client, bootstrap []string, stream string) ([]RoutingEntry, error) {
	var (
		md  *lift.Metadata
		s   *lift.StreamInfo
		err error
	)
	// A broker that hasn't applied the stream yet may answer: retry briefly.
	for attempt := 0; attempt < 50 && s == nil; attempt++ {
		if attempt > 0 {
			time.Sleep(100 * time.Millisecond)
		}
		if md, err = client.FetchMetadata(ctx); err != nil {
			return nil, err
		}
		s = md.GetStream(stream)
	}
	if s == nil {
		return nil, fmt.Errorf("stream %s not in metadata", stream)
	}
	var (
		addrs  []string
		byAddr = make(map[string]string)
	)
	for _, b := range md.Brokers() {
		addrs = append(addrs, b.Addr())
		byAddr[b.Addr()] = b.ID()
	}
	addrs = append(addrs, bootstrap...)
	ring := hashring.New(addrs)
	var entries []RoutingEntry
	for id, p := range s.Partitions() {
		target, _ := ring.GetNode(fmt.Sprintf("%s:%d", stream, id))
		targetID, ok := byAddr[target]
		if !ok {
			targetID = target // A bootstrap address no broker advertises
		}
		leader := ""
		if p.Leader() != nil {
			leader = p.Leader().ID()
		}
		entries = append(entries, RoutingEntry{
			Partition: id, Leader: leader, Target: targetID, Local: leader == targetID,
		})
	}
	return entries, nil
}

// WaitForStream waits until every partition of the stream has a leader and an
// ISR of rf members.
func WaitForStream(ctx context.Context, client lift.Client, stream string, partitions, rf int) error {
	for {
		md, err := client.FetchMetadata(ctx)
		if err == nil {
			if s := md.GetStream(stream); s != nil && len(s.Partitions()) == partitions {
				ready := true
				for _, p := range s.Partitions() {
					if p.Leader() == nil || len(p.ISR()) < rf {
						ready = false
					}
				}
				if ready {
					return nil
				}
			}
		}
		select {
		case <-ctx.Done():
			return fmt.Errorf("stream %s not ready: %w", stream, ctx.Err())
		case <-time.After(100 * time.Millisecond):
		}
	}
}

// PayloadPool returns n payloads of the given size with varied content, reused
// by publishers so large sizes don't need memory per message.
func PayloadPool(n, size int) [][]byte {
	pool := make([][]byte, n)
	for i := range pool {
		p := make([]byte, size)
		for j := range p {
			p[j] = byte('a' + (i+j)%26)
		}
		pool[i] = p
	}
	return pool
}

```

### Core Architecture Module: `bench/common/stats.go`
```
package common

import (
	"sync"
	"sync/atomic"
	"time"

	"github.com/HdrHistogram/hdrhistogram-go"
)

// Stats tracks benchmark statistics including throughput and latency.
type Stats struct {
	mu        sync.Mutex
	startTime time.Time
	endTime   time.Time

	messagesSent int64
	messagesRecv int64
	bytesSent    int64
	bytesRecv    int64
	errors       int64

	// HDR histogram for latency tracking (in microseconds)
	// Range: 1 microsecond to 60 seconds, 3 significant figures
	latencyHist *hdrhistogram.Histogram
}

// NewStats creates a new Stats instance with HDR histogram initialized.
func NewStats() *Stats {
	return &Stats{
		latencyHist: hdrhistogram.New(1, 60000000, 3),
	}
}

// Start begins the timing period.
func (s *Stats) Start() {
	s.startTime = time.Now()
}

// Stop ends the timing period.
func (s *Stats) Stop() {
	s.endTime = time.Now()
}

// RecordSent records a sent message with its byte size.
func (s *Stats) RecordSent(bytes int) {
	atomic.AddInt64(&s.messagesSent, 1)
	atomic.AddInt64(&s.bytesSent, int64(bytes))
}

// RecordReceived records a received message with its byte size.
func (s *Stats) RecordReceived(bytes int) {
	atomic.AddInt64(&s.messagesRecv, 1)
	atomic.AddInt64(&s.bytesRecv, int64(bytes))
}

// RecordLatency records a latency measurement.
func (s *Stats) RecordLatency(d time.Duration) {
	s.mu.Lock()
	s.latencyHist.RecordValue(d.Microseconds())
	s.mu.Unlock()
}

// RecordError increments the error counter.
func (s *Stats) RecordError() {
	atomic.AddInt64(&s.errors, 1)
}

// Duration returns the total benchmark duration.
func (s *Stats) Duration() time.Duration {
	return s.endTime.Sub(s.startTime)
}

// MessagesSent returns the total messages sent.
func (s *Stats) MessagesSent() int64 {
	return atomic.LoadInt64(&s.messagesSent)
}

// MessagesReceived returns the total messages received.
func (s *Stats) MessagesReceived() int64 {
	return atomic.LoadInt64(&s.messagesRecv)
}

// TotalMessages returns sent + received messages.
func (s *Stats) TotalMessages() int64 {
	return s.MessagesSent() + s.MessagesReceived()
}

// BytesSent returns the total bytes sent.
func (s *Stats) BytesSent() int64 {
	return atomic.LoadInt64(&s.bytesSent)
}

// BytesReceived returns the total bytes received.
func (s *Stats) BytesReceived() int64 {
	return atomic.LoadInt64(&s.bytesRecv)
}

// TotalBytes returns sent + received bytes.
func (s *Stats) TotalBytes() int64 {
	return s.BytesSent() + s.BytesReceived()
}

// Errors returns the total error count.
func (s *Stats) Errors() int64 {
	return atomic.LoadInt64(&s.errors)
}

// MessagesPerSecond calculates the message throughput.
func (s *Stats) MessagesPerSecond() float64 {
	duration := s.Duration().Seconds()
	if duration == 0 {
		return 0
	}
	return float64(s.TotalMessages()) / duration
}

// BytesPerSecond calculates the byte throughput.
func (s *Stats) BytesPerSecond() float64 {
	duration := s.Duration().Seconds()
	if duration == 0 {
		return 0
	}
	return float64(s.TotalBytes()) / duration
}

// MBPerSecond calculates the MB/s throughput.
func (s *Stats) MBPerSecond() float64 {
	return s.BytesPerSecond() / 1024 / 1024
}

// LatencyPercentile returns the latency at a given percentile.
func (s *Stats) LatencyPercentile(p float64) time.Duration {
	s.mu.Lock()
	defer s.mu.Unlock()
	return time.Duration(s.latencyHist.ValueAtQuantile(p)) * time.Microsecond
}

// LatencyMean returns the mean latency.
func (s *Stats) LatencyMean() time.Duration {
	s.mu.Lock()
	defer s.mu.Unlock()
	return time.Duration(s.latencyHist.Mean()) * time.Microsecond
}

// LatencyMin returns the minimum latency recorded.
func (s *Stats) LatencyMin() time.Duration {
	s.mu.Lock()
	defer s.mu.Unlock()
	return time.Duration(s.latencyHist.Min()) * time.Microsecond
}

// LatencyMax returns the maximum latency recorded.
func (s *Stats) LatencyMax() time.Duration {
	s.mu.Lock()
	defer s.mu.Unlock()
	return time.Duration(s.latencyHist.Max()) * time.Microsecond
}

// LatencyCount returns the number of latency samples recorded.
func (s *Stats) LatencyCount() int64 {
	s.mu.Lock()
	defer s.mu.Unlock()
	return s.latencyHist.TotalCount()
}

```

### Core Architecture Module: `bench/consumer/main.go`
```
// Command consumer benchmarks reading a Liftbridge stream: it subscribes to
// every partition and measures throughput from the first message to the Nth,
// or, with --e2e, the publish-to-delivery latency of messages stamped by the
// producer (run concurrently). It prints one JSON result on stdout.
package main

import (
	"context"
	"encoding/binary"
	"fmt"
	"os"
	"strings"
	"sync"
	"sync/atomic"
	"time"

	lift "github.com/liftbridge-io/liftbridge/client/v3"
	"github.com/urfave/cli"

	"github.com/liftbridge-io/liftbridge/bench/common"
)

const sendTimeHeader = "bench-ts"

func main() {
	app := cli.NewApp()
	app.Name = "liftbridge-bench-consumer"
	app.Usage = "Benchmark reading from Liftbridge"
	app.Flags = []cli.Flag{
		cli.StringSliceFlag{Name: "servers, s", Usage: "Liftbridge server addresses", EnvVar: "LIFTBRIDGE_SERVERS"},
		cli.StringFlag{Name: "stream", Usage: "Stream to read"},
		cli.IntFlag{Name: "messages, n", Usage: "Stop after this many messages (all partitions)"},
		cli.DurationFlag{Name: "duration, d", Usage: "Or stop after this long (e2e mode)"},
		cli.DurationFlag{Name: "timeout", Value: 2 * time.Minute},
		cli.BoolFlag{Name: "e2e", Usage: "Measure publish-to-delivery latency from the producer's header; read only new messages"},
		cli.StringFlag{Name: "label", Usage: "Scenario label copied to the result"},
	}
	app.Action = run
	if err := app.Run(os.Args); err != nil {
		fmt.Fprintf(os.Stderr, "Error: %v\n", err)
		os.Exit(1)
	}
}

func run(c *cli.Context) error {
	var servers []string
	for _, s := range c.StringSlice("servers") {
		servers = append(servers, strings.Split(s, ",")...)
	}
	if len(servers) == 0 {
		servers = []string{"localhost:9292"}
	}
	stream := c.String("stream")
	want := int64(c.Int("messages"))
	e2e := c.Bool("e2e")
	if stream == "" || (want <= 0 && c.Duration("duration") <= 0) {
		return fmt.Errorf("--stream and --messages or --duration are required")
	}

	client, err := lift.Connect(servers)
	if err != nil {
		return fmt.Errorf("failed to connect: %w", err)
	}
	defer client.Close()
	md, err := client.FetchMetadata(context.Background())
	if err != nil {
		return err
	}
	info := md.GetStream(stream)
	if info == nil {
		return fmt.Errorf("stream %s not found", stream)
	}

	var (
		stats       = common.NewStats()
		count       int64
		bytes       int64
		first       sync.Once
		done        = make(chan struct{})
		doneOnce    sync.Once
		ctx, cancel = context.WithTimeout(context.Background(), c.Duration("timeout"))
	)
	defer cancel()
	start := lift.StartAtEarliestReceived()
	if e2e {
		start = lift.StartAtLatestReceived()
	}
	for id := range info.Partitions() {
		err := client.Subscribe(ctx, stream, func(msg *lift.Message, err error) {
			if err != nil {
				return
			}
			if e2e {
				first.Do(stats.Start)
				if ts, ok := msg.Headers()[sendTimeHeader]; ok && len(ts) == 8 {
					sent := time.Unix(0, int64(binary.BigEndian.Uint64(ts)))
					stats.RecordLatency(time.Since(sent))
				}
			}
			atomic.AddInt64(&bytes, int64(len(msg.Value())))
			if n := atomic.AddInt64(&count, 1); want > 0 && n >= want {
				doneOnce.Do(func() { close(done) })
			}
		}, lift.Partition(id), start)
		if err != nil {
			return fmt.Errorf("failed to subscribe to partition %d: %w", id, err)
		}
	}
	common.Logf("subscribed to %d partitions of %s", len(info.Partitions()), stream)
	if !e2e {
		// Time from the moment every partition is subscribed (the first
		// partitions may have delivered a little meanwhile; negligible over
		// millions of messages), not from the first message.
		first.Do(stats.Start)
	}

	var timer <-chan time.Time
	if d := c.Duration("duration"); d > 0 {
		timer = time.After(d)
	}
	result := common.Result{Tool: "consumer", Label: c.String("label"), Stream: stream,
		Partitions: len(info.Partitions()), Mode: "read"}
	if e2e {
		result.Mode = "e2e"
	}
	select {
	case <-done:
	case <-timer:
	case <-ctx.Done():
		result.Notes = append(result.Notes, "timed out")
	}
	stats.Stop()
	n := atomic.LoadInt64(&count)
	result.Attempted = want
	result.Fill(stats)
	result.Acked = n
	if result.DurationS > 0 {
		result.MsgsPerS = float64(n) / result.DurationS
		result.MBPerS = float64(atomic.LoadInt64(&bytes)) / result.DurationS / 1024 / 1024
	}
	result.Print()
	return nil
}

```

### Core Architecture Module: `bench/producer/main.go`
```
// Command producer benchmarks publishing to a Liftbridge stream. It creates a
// fresh stream per run (unless --use-stream is given), publishes for a fixed
// duration (or message count) either closed-loop (each publisher waits for its
// ack) or open-loop at a fixed rate (latency measured from the intended send
// time, so a slow server can't hide queueing), and prints one JSON result on
// stdout. Progress goes to stderr.
package main

import (
	"context"
	"encoding/binary"
	"fmt"
	"os"
	"strconv"
	"strings"
	"sync"
	"sync/atomic"
	"time"

	lift "github.com/liftbridge-io/liftbridge/client/v3"
	"github.com/urfave/cli"

	"github.com/liftbridge-io/liftbridge/bench/common"
)

// sendTimeHeader carries the intended send time (Unix nanoseconds) for
// end-to-end latency measured by the consumer.
const sendTimeHeader = "bench-ts"

func main() {
	app := cli.NewApp()
	app.Name = "liftbridge-bench-producer"
	app.Usage = "Benchmark publishing to Liftbridge"
	app.Flags = []cli.Flag{
		cli.StringSliceFlag{Name: "servers, s", Usage: "Liftbridge server addresses (use the address servers advertise, e.g. localhost:9292, so routing is labelled correctly)", EnvVar: "LIFTBRIDGE_SERVERS"},
		cli.StringFlag{Name: "stream-prefix", Value: "bench", Usage: "Prefix of the stream created for the run"},
		cli.StringFlag{Name: "use-stream", Usage: "Publish to this existing stream instead of creating one"},
		cli.BoolFlag{Name: "create-only", Usage: "Create the stream, print its name and exit"},
		cli.BoolFlag{Name: "delete-after", Usage: "Delete the stream after the run"},
		cli.IntFlag{Name: "expect-brokers", Usage: "Fail unless the metadata lists at least this many brokers"},
		cli.IntFlag{Name: "partitions, p", Value: 1},
		cli.IntFlag{Name: "replication-factor, rf", Value: 1},
		cli.StringFlag{Name: "routing", Value: "any", Usage: "any, local or remote: retry stream creation until partition 0's leader is (or isn't) the broker the client routes to"},
		cli.StringFlag{Name: "leader-node", Usage: "Retry stream creation until partition 0's leader is this server ID"},
		cli.IntFlag{Name: "message-size, ms", Value: 256},
		cli.StringFlag{Name: "ack-policy", Value: "leader", Usage: "leader or all"},
		cli.IntFlag{Name: "concurrent, c", Value: 1, Usage: "Publisher goroutines (closed loop) or in-flight limit (open loop)"},
		cli.DurationFlag{Name: "duration, d", Value: 20 * time.Second},
		cli.IntFlag{Name: "messages, n", Usage: "Publish this many messages instead of running for --duration"},
		cli.Float64Flag{Name: "rate", Usage: "Open loop: messages per second (0: closed loop)"},
		cli.DurationFlag{Name: "warmup", Value: time.Second},
		cli.BoolFlag{Name: "e2e", Usage: "Stamp the intended send time in a header for end-to-end latency"},
		cli.StringFlag{Name: "label", Usage: "Scenario label copied to the result"},
	}
	app.Action = run
	if err := app.Run(os.Args); err != nil {
		fmt.Fprintf(os.Stderr, "Error: %v\n", err)
		os.Exit(1)
	}
}

type config struct {
	servers     []string
	partitions  int
	rf          int
	size        int
	ackPolicy   string
	concurrency int
	duration    time.Duration
	messages    int
	rate        float64
	e2e         bool
}

// publishFunc publishes message i; intended is when it was meant to be sent
// (stamped for end-to-end latency when stamp is set).
type publishFunc func(i int64, intended time.Time, stamp bool) error

func run(c *cli.Context) error {
	cfg := config{
		servers:     normalizeServers(c.StringSlice("servers")),
		partitions:  c.Int("partitions"),
		rf:          c.Int("replication-factor"),
		size:        c.Int("message-size"),
		ackPolicy:   strings.ToLower(c.String("ack-policy")),
		concurrency: c.Int("concurrent"),
		duration:    c.Duration("duration"),
		messages:    c.Int("messages"),
		rate:        c.Float64("rate"),
		e2e:         c.Bool("e2e"),
	}
	if cfg.ackPolicy != "leader" && cfg.ackPolicy != "all" {
		return fmt.Errorf("ack-policy must be leader or all")
	}
	if cfg.concurrency < 1 {
		cfg.concurrency = 1
	}
	client, err := lift.Connect(cfg.servers)
	if err != nil {
		return fmt.Errorf("failed to connect: %w", err)
	}
	defer client.Close()
	ctx := context.Background()

	if n := c.Int("expect-brokers"); n > 0 {
		md, err := client.FetchMetadata(ctx)
		if err != nil {
			return err
		}
		if len(md.Brokers()) < n {
			return fmt.Errorf("metadata lists %d brokers, want %d", len(md.Brokers()), n)
		}
	}

	stream := c.String("use-stream")
	var routing []common.RoutingEntry
	if stream == "" {
		stream, routing, err = createStream(ctx, client, cfg, c.String("stream-prefix"),
			c.String("routing"), c.String("leader-node"))
		if err != nil {
			return err
		}
	} else if routing, err = common.Routing(ctx, client, cfg.servers, stream); err != nil {
		return err
	}
	cfg.partitions = len(routing)
	if c.Bool("delete-after") {
		defer func() {
			if err := client.DeleteStream(ctx, stream); err != nil {
				common.Logf("failed to delete stream %s: %v", stream, err)
			}
		}()
	}
	if c.Bool("create-only") {
		fmt.Println(stream)
		return nil
	}

	ackOpt := lift.AckPolicyLeader()
	if cfg.ackPolicy == "all" {
		ackOpt = lift.AckPolicyAll()
	}
	// go-liftbridge v2.4.0 sends every publish to a broker on one shared gRPC
	// stream without serializing Send, which isn't safe for concurrent use
	// (it deadlocks once flow control kicks in; liftbridge-io/go-liftbridge#129).
	// Serialize sends per target broker (PublishAsync returns once the request
	// is sent) and wait for each ack separately, so publishes pipeline. The
	// bench picks partitions round-robin itself to know each one's broker.
	sendMu := make(map[string]*sync.Mutex)
	partMu := make([]*sync.Mutex, cfg.partitions)
	for _, e := range routing {
		if sendMu[e.Target] == nil {
			sendMu[e.Target] = new(sync.Mutex)
		}
		partMu[e.Partition] = sendMu[e.Target]
	}
	pool := common.PayloadPool(1024, cfg.size)
	publish := func(i int64, intended time.Time, stamp bool) error {
		partition := int32(i % int64(cfg.partitions))
		opts := []lift.MessageOption{ackOpt, lift.ToPartition(partition),
			lift.Key([]byte(strconv.FormatInt(i%1024, 10)))}
		if stamp {
			ts := make([]byte, 8)
			binary.BigEndian.PutUint64(ts, uint64(intended.UnixNano()))
			opts = append(opts, lift.Header(sendTimeHeader, ts))
		}
		pctx, cancel := context.WithTimeout(ctx, 10*time.Second)
		defer cancel()
		acked := make(chan error, 1)
		mu := partMu[partition]
		mu.Lock()
		err := client.PublishAsync(pctx, stream, pool[i%int64(len(pool))], func(_ *lift.Ack, err error) {
			acked <- err
		}, opts...)
		mu.Unlock()
		if err != nil {
			return err
		}
		return <-acked
	}

	// Warm up connections and the stream (not measured, not stamped).
	warmupEnd := time.Now().Add(c.Duration("warmup"))
	for i := int64(0); time.Now().Before(warmupEnd); i++ {
		if err := publish(i, time.Now(), false); err != nil {
			return fmt.Errorf("warmup publish failed: %w", err)
		}
	}

	stats := common.NewStats()
	result := common.Result{
		Tool: "producer", Label: c.String("label"), Stream: stream, Partitions: cfg.partitions,
		RF: cfg.rf, Size: cfg.size, AckPolicy: cfg.ackPolicy, Concurrency: cfg.concurrency,
		RateTarget: cfg.rate, Routing: routing,
	}
	cpuBefore := common.ProcessCPUSeconds()
	var attempted int64
	if cfg.rate > 0 {
		result.Mode = "open"
		var lag time.Duration
		attempted, lag = openLoop(cfg, stats, publish)
		result.Notes = append(result.Notes, fmt.Sprintf("max dispatch lag %s", lag.Round(time.Microsecond)))
	} else {
		result.Mode = "closed"
		attempted = closedLoop(cfg, stats, publish)
	}
	result.Attempted = attempted
	result.Fill(stats)
	result.ClientCPUS = common.ProcessCPUSeconds() - cpuBefore
	if cfg.rate > 0 && result.DurationS > 0 {
		if achieved := float64(attempted) / result.DurationS; achieved < cfg.rate*0.98 {
			result.Notes = append(result.Notes, fmt.Sprintf("achieved rate %.0f/s below target", achieved))
		}
	}
	result.Print()
	return nil
}

// createStream creates a uniquely named stream and waits until it's fully
// replicated. With routing local or remote, or a leader node, it retries until
// partition 0 matches.
func createStream(ctx context.Context, client lift.Client, cfg config, prefix, routing, leaderNode string) (string, []common.RoutingEntry, error) {
	// Leaders are placed by load, so rejected streams are kept until one
	// matches (deleting them right away would place every attempt alike).
	var rejected []string
	defer func() {
		for _, name := range rejected {
			if err := client.DeleteStream(ctx, name); err != nil {
				common.Logf("failed to delete stream %s: %v", name, err)
			}
		}
	}()
	for attempt := 0; attempt < 60; attempt++ {
		name := fmt.Sprintf("%s-%d-%d", prefix, time.Now().UnixNano(), attempt)
		err := client.CreateStream(ctx, name,
			lift.Partitions(int32(cfg.partitions)), lift.ReplicationFactor(int32(cfg.rf)))
		if err != nil {
			return "", nil, fmt.Errorf("failed to create stream: %w", err)
		}
		wctx, cancel := context.WithTimeout(ctx, 30*time.Second)
		err = common.WaitForStream(wctx, client, name, cfg.partitions, cfg.rf)
		cancel()
		if err != nil {
			return "", nil, err
		}
		entries, err := common.Routing(ctx, client, cfg.servers, name)
		if err != nil {
			return "", nil, err
		}
		var p0 common.RoutingEntry
		for _, e := range entries {
			if e.Partition == 0 {
				p0 = e
			}
		}
		if (routing == "any" || (routing == "local") == p0.Local) && (leaderNode == "" || p0.Leader == leaderNode) {
			common.Logf("stream %s ready (routing %+v)", name, entries)
			return name, entries, nil
		}
		common.Logf("stream %s rejected (partition 0 leader %s, client routes to %s)", name, p0.Leader, p0.Target)
		rejected = append(rejected, name)
	}
	return "", nil, fmt.Errorf("no stream with routing %s and leader %q after 60 attempts", routing, leaderNode)
}

// closedLoop runs cfg.concurrency publishers, each publishing and waiting for
// its ack, until the duration or message count is reached. Failed publishes
// count as errors and their latency is recorde
```

### Core Architecture Module: `bench/summarize.py`
```
#!/usr/bin/env python3
"""Summarizes a bench/run-matrix.sh output directory as a Markdown table:
median and range over repetitions per scenario, flagging spreads over 10%."""
import json
import os
import statistics
import sys
from collections import defaultdict

ORDER = ["S1", "S2", "S2x2", "S3", "S4-50k", "S4-80k", "S5-64K", "S5-512K", "S5-900K",
         "S6", "R1", "CL", "CR", "C1", "C2", "C2x2", "C3", "E1", "E1-load"]


def load(out):
    runs, failed = defaultdict(list), defaultdict(int)
    with open(os.path.join(out, "results.jsonl")) as f:
        for line in f:
            r = json.loads(line)
            if r.get("failed") or not r.get("result"):
                failed[r["label"]] += 1
            else:
                runs[r["label"]].append(r)
    return runs, failed


def fmt_range(vals, digits=0):
    med = statistics.median(vals)
    s = f"{med:,.{digits}f}"
    if len(vals) > 1:
        s += f" ({min(vals):,.{digits}f}–{max(vals):,.{digits}f})"
    return med, s


def main(out):
    runs, failed = load(out)
    env = json.load(open(os.path.join(out, "env.json")))
    print(f"# Benchmark {env['bin_label']} (binary {env['bin_sha256']}, {env['date']})\n")
    print(f"{env['cpu']}, {env['ncpu']} CPUs, {env['os']}, {env['go']}, "
          f"client {env.get('client') or env.get('go_liftbridge')}, power: {env['power']}; "
          f"{env['duration']} per scenario; harness {env['harness_sha']}"
          f"{' (dirty)' if env.get('harness_dirty') else ''}; open-loop rates S4 {env.get('s4_rates')}, "
          f"E1 {env.get('e1_rate')} msg/s.\n")
    print("| Scenario | reps | msg/s | MB/s | p50 µs | p99 µs | p99.9 µs | errors | server CPU µs/msg | routing (local) | flags |")
    print("|---|---|---|---|---|---|---|---|---|---|---|")
    labels = [l for l in ORDER if l in runs or l in failed]
    labels += sorted(l for l in set(runs) | set(failed) if l not in ORDER)
    for label in labels:
        rs = runs.get(label, [])
        if not rs:
            print(f"| {label} | 0 | | | | | | | | | all {failed[label]} failed |")
            continue
        res = [r["result"] for r in rs]
        cells, spread = [], []
        for key, digits in [("msgs_per_s", 0), ("mb_per_s", 1), ("lat_p50_us", 0),
                            ("lat_p99_us", 0), ("lat_p999_us", 0)]:
            vals = [x[key] for x in res]
            med, s = fmt_range(vals, digits)
            if med and len(vals) > 1 and (max(vals) - min(vals)) / med > 0.10:
                spread.append(key)
            cells.append(s)
        errors = sum(x["errors"] for x in res)
        cpu = [r["server_cpu_s"] * 1e6 / max(1, x["acked"]) for r, x in zip(rs, res) if "server_cpu_s" in r]
        cpu_s = fmt_range(cpu)[1] if cpu else ""
        local = [sum(e["local"] for e in x["routing"]) / len(x["routing"]) for x in res if x.get("routing")]
        routing = f"{statistics.mean(local):.0%}" + (f" ({min(local):.0%}–{max(local):.0%})" if len(local) > 1 else "") if local else ""
        notes = sorted({n for x in res for n in (x.get("notes") or []) if not n.startswith("max dispatch lag")})
        lags = [n for x in res for n in (x.get("notes") or []) if n.startswith("max dispatch lag")]
        flags = []
        if spread:
            flags.append("spread>10%: " + ", ".join(spread))
        flags += notes
        if lags:
            flags.append(sorted(lags)[-1])
        if failed[label]:
            flags.append(f"{failed[label]} failed")
        print(f"| {label} | {len(rs)} | " + " | ".join(cells) + f" | {errors} | {cpu_s} | {routing} | {'; '.join(flags)} |")

    rss = os.path.join(out, "rss.jsonl")
    if os.path.exists(rss):
        peaks = defaultdict(list)
        for line in open(rss):
            r = json.loads(line)
            peaks[r["topology"]].append(r["peak_rss_bytes"])
        print("\nPeak RSS per server (max over nodes and reps): " +
              ", ".join(f"{t} {max(v) / 1024 / 1024:.0f} MB" for t, v in peaks.items()))


if __name__ == "__main__":
    main(sys.argv[1])

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #515** (2026-12-01): **PublishAsync sends responses on one gRPC stream from two goroutines**
  *Symptoms*: `publishAsyncSession` (server/api.go) sends on the same server stream from the NATS ack callback (`p.stream.Send` for acks, and `sendPublishAsyncError` for rejected acks) and from `publishLoop` (error responses). gRPC streams don't support concurrent `SendMsg` calls (the client side of this was liftbridge-io/go-liftbridge#129, where concurrent sends corrupted flow control and deadlocked). Serialize sends per session (a mutex around `p.stream.Send`).

- **Issue #451** (2026-07-15): **Docker: Fix volume permissions to avoid running as root**
  *Symptoms*: ## Problem  When running Liftbridge with Docker and mounting a volume for data persistence, the container fails with a permission error:  ``` panic: failed to recover or persist metadata state: open /tmp/liftbridge/liftbridge-default/liftbridge: permission denied ```  This happens because the container runs as the `liftbridge` user (uid 1001), but Docker volumes are created with root ownership by default.  ## Current Workaround  Users must run the container as root:  ```yaml services:   liftbridge:     image: ghcr.io/liftbridge-io/liftbridge:26.01.1     user: root  # Required workaround     volumes:       - liftbridge-data:/tmp/liftbridge     command: ["--nats-servers", "nats://nats:4222", "--raft-bootstrap-seed"] ```  ## Proposed Fix  Update the Dockerfile to create the data directory with proper ownership before switching to the non-root user:  ```dockerfile RUN mkdir -p /tmp/liftbridge && chown liftbridge:liftbridge /tmp/liftbridge ```  This will allow the container to run as the `liftbridge` user (which is more secure) while still being able to write to mounted volumes.  ## Target  26.03.1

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

### Incident Patch 1: `89abe645` (2026-11-30)
**Commit Message**: fix(commitlog): make logs durable across power loss

Nothing fsynced segment data (#482), and Replace renamed an unsynced
copy without a directory sync (#506): after a power loss a log could
refuse to open or silently lose committed messages. Data is now made
durable before what vouches for it:

- Roll: the old segment's log then index are synced before the new
  segment's file is created (under appendMu, outside the log lock),
  the directory after.
- Close: a segment's log is synced before its index (a cleanly closed
  index vouches for the log); the HW checkpoint after the segments.
- Replace (compaction, truncation): the copy is synced as it closes,
  then renamed, then the directory synced.
- Truncate: the directory is synced before the leader epoch checkpoint
  records the truncation.
- One per-log flusher replaces the HW checkpoint loop: it syncs the
  active log if written since the last flush and checkpoints the HW if
  it changed, outside the log lock (checkpointMu, taken before mu);
  a lowered HW checkpoint is made durable. streams.flush.interval sets
  a shorter interval (server-wide). Logs start flushing with jitter.
- A failed fsync on a flush, roll or truncation pan

**File**: `CHANGELOG.md` (modified, +19/-0)
```diff
@@ -50,6 +50,25 @@ This replaces the previous semantic versioning (v1.x.x) to better reflect the pr
 
 ### Bug Fixes
 
+- **Commit logs survive power loss**
+  ([#482](https://github.com/liftbridge-io/liftbridge/issues/482),
+  [#506](https://github.com/liftbridge-io/liftbridge/issues/506)): nothing
+  fsynced segment data, so after a power loss or OS crash (unlike a process
+  kill) a log could fail to open (a segment other than the last one
+  incomplete, or a cleanly closed index over lost data) or silently lose
+  committed messages (a compacted or truncated segment replaced by an
+  unsynced copy). Now data is made durable before what vouches for it: a
+  segment is synced before the next one is created, a log is synced before
+  its index on close, a compacted or truncated copy is synced before it
+  replaces the original (and the directory after), a truncation is durable
+  before the leader epoch checkpoint records it, and a lowered high
+  watermark checkpoint is synced. New messages are flushed periodically
+  (`streams.flush.interval`, by default every 5s with the high watermark
+  checkpoint, which is now only rewritten when it changed). A failed fsync of
+  a log on a flush, roll or truncation stops the server instead of being
+  retried (the data it was for may be lost).
+- **`streams.concurrency.control` in the server configuration is applied**:
+  streams only used it when set on the stream itself.
 - **A segment roll no longer races an append**
   ([#484](https://github.com/liftbridge-io/liftbridge/issues/484)): an
   age-based segment roll (`streams.segment.max.age`) from the log cleaner
```

**File**: `documentation/configuration.md` (modified, +1/-0)
```diff
@@ -179,6 +179,7 @@ overriding these settings.
 | retention.max.messages | | The maximum size a stream's log can grow to, in number of messages, before we will discard old log segments to free up space. A value of 0 indicates no limit. | int64 | 0 | |
 | retention.max.age | | The TTL for stream log segment files, after which they are deleted. A value of 0 indicates no TTL. | duration | 168h | |
 | cleaner.interval | | The frequency to check if a new stream log segment file should be rolled and whether any segments are eligible for deletion based on the retention policy or compaction if enabled. | duration | 5m | |
+| flush.interval | | How often each stream log's new messages are flushed to disk (fsync), if less than the high watermark checkpoint interval (5s), which flushes them otherwise. Server-wide; durability against a node failure mainly comes from replication (see Deployment). | duration | 0 (with the high watermark checkpoint, every 5s) | |
 | segment.max.bytes | | The maximum size of a single stream log segment file in bytes. Retention is always done a file at a time, so a larger segment size means fewer files but less granular control over retention. | int64 | 268435456 | |
 | segment.max.age | | The maximum time before a new stream log segment is rolled out. A value of 0 means new segments will only be rolled when `segment.max.bytes` is reached. Retention is always done a file at a time, so a larger value means fewer files but less granular control over retention. | duration | value of `retention.max.age` | |
 | compact.enabled | | Enables stream log compaction. Compaction works by retaining only the latest message for each key and discarding older messages. The frequency in which compaction runs is controlled by `cleaner.interval`. | bool | false | |
```

**File**: `documentation/deployment.md` (modified, +13/-0)
```diff
@@ -110,6 +110,19 @@ To tear down your local environment, run:
 $ make kind-down
 ```
 
+## Durability
+
+Liftbridge, like Kafka, relies on replication for durability: with
+`AckPolicy_ALL`, a message is acknowledged once every in-sync replica has it,
+so it survives the loss of any of them (keep `clustering.replication.max`
+replicas on separate failure domains, and `clustering.min.insync.replicas`
+above 1). Each server also makes its logs durable locally: a segment is
+synced to disk before the next one is started, logs are synced when closed,
+and new messages are flushed every `streams.flush.interval` (by default with
+the high watermark checkpoint, every 5 seconds). After a power loss, a server
+may lose at most the messages written since its last flush, which it gets
+back from the other replicas.
+
 ## Shutdown
 
 Liftbridge shuts down gracefully on `SIGTERM` (what `docker stop`, Kubernetes
```

**File**: `server/commitlog/commitlog.go` (modified, +111/-26)
```diff
@@ -4,6 +4,7 @@ package commitlog
 import (
 	"io"
 	"math"
+	"math/rand"
 	"os"
 	"path/filepath"
 	"sort"
@@ -53,6 +54,10 @@ type commitLog struct {
 	deleted          bool
 	cleanMu          sync.Mutex // Serializes Clean
 	appendMu         sync.Mutex // Serializes appends with segment rolls
+	checkpointMu     sync.Mutex // Serializes flushes and HW checkpoints (taken before mu)
+	writeGen         uint64     // Atomic: bumped by every write to the log
+	syncedGen        uint64     // writeGen at the last flush (guarded by checkpointMu)
+	checkpointedHW   int64      // HW in the checkpoint file (guarded by checkpointMu)
 	truncatedBelow   int64      // Lowest offset truncated since the current compaction run started (guarded by mu)
 	Options
 }
@@ -69,7 +74,8 @@ type Options struct {
 	Compact              bool          // Run compaction on log clean
 	CompactMaxGoroutines int           // Max number of goroutines to use in a log compaction
 	CleanerInterval      time.Duration // Frequency to enforce retention policy
-	HWCheckpointInterval time.Duration // Frequency to checkpoint HW to disk
+	HWCheckpointInterval time.Duration // Frequency to checkpoint HW to disk (and flush the log)
+	FlushInterval        time.Duration // Frequency to flush (fsync) the log, if shorter than HWCheckpointInterval
 	ConcurrencyControl   bool          // Optimistic Concurrency Control
 	Logger               logger.Logger
 
@@ -162,7 +168,7 @@ func New(opts Options) (CommitLog, error) {
 		return nil, err
 	}
 
-	go l.checkpointHWLoop()
+	go l.flushLoop()
 	go l.cleanerLoop()
 
 	return l, nil
@@ -225,6 +231,7 @@ func (l *commitLog) open() error {
 				return errors.Wrap(err, "parse high watermark file failed")
 			}
 			l.hw = hw
+			l.checkpointedHW = hw
 		}
 	}
 	// Make each segment's log and index agree after an unclean shutdown.
@@ -258,7 +265,7 @@ func (l *commitLog) open() error {
 		l.hw = newest
 		// Persist it now: if the process died before the next checkpoint,
 		// the next open wouldn't truncate anything and would keep the old HW.
-		if err := l.checkpointHW(); err != nil {
+		if err := l.writeHWCheckpoint(l.hw); err != nil {
 			return errors.Wrap(err, "failed to checkpoint high watermark")
 		}
 	}
@@ -348,6 +355,7 @@ func (l *commitLog) append(segment *segment, ms []byte, entries []*entry) ([]int
 		prevOffset = entry.Offset
 		offsets[i] = entry.Offset
 	}
+	atomic.AddUint64(&l.writeGen, 1)
 	return offsets, nil
 }
 
@@ -579,21 +587,24 @@ func (l *commitLog) close() error {
 		return nil
 	default:
 	}
-	if err := l.checkpointHW(); err != nil {
-		return err
-	}
 	close(l.closed)
+	// Segments sync their data as they close: then the HW checkpoint.
 	for _, segment := range l.segments {
 		if err := segment.Close(); err != nil {
 			return err
 		}
 	}
-	return nil
+	if l.deleted {
+		return nil
+	}
+	return l.writeHWCheckpoint(l.hw)
 }
 
 // Close closes each log segment file and stops the background goroutine
 // checkpointing the high watermark to disk.
 func (l *commitLog) Close() error {
+	l.checkpointMu.Lock()
+	defer l.checkpointMu.Unlock()
 	l.mu.Lock()
 	defer l.mu.Unlock()
 
@@ -603,6 +614,8 @@ func (l *commitLog) Close() error {
 // Delete closes the log and removes all data associated with it from the
 // filesystem.
 func (l *commitLog) Delete() error {
+	l.checkpointMu.Lock()
+	defer l.checkpointMu.Unlock()
 	l.mu.Lock()
 	defer l.mu.Unlock()
 
@@ -735,6 +748,13 @@ func (l *commitLog) Truncate(offset int64) error {
 	atomic.StorePointer((*unsafe.Pointer)(unsafe.Pointer(&l.vActiveSegment)),
 		unsafe.Pointer(activeSegment))
 	l.segments = segments
+	atomic.AddUint64(&l.writeGen, 1)
+	// The removed and replaced files must be durable before the leader epoch
+	// checkpoint says the log ends here: if they came back after a power
+	// loss, their (divergent) messages would be taken for the new epoch's.
+	if err := syncDir(l.Path); err != nil {
+		panic(errors.Wrap(err, "failed to make log truncation durable"))
+	}
 	return l.leaderEpochCache.ClearLatest(offset)
 }
 
@@ -797,6 +817,16 @@ func (l *commitLog) checkAndPerformSplit() (bool, error) {
 		if !activeSegment.CheckSplit(l.MaxSegmentAge) {
 			return false, nil
 		}
+		// The old segment's data must be durable before a newer segment
+		// exists: after a power loss, only the last segment may be
+		// incomplete (see segment.recover). Callers hold appendMu, so it gets
+		// no writes meanwhile; a truncation may close or replace it.
+		if err := activeSegment.Sync(); err != nil {
+			if errors.Cause(err) == ErrSegmentClosed {
+				continue
+			}
+			panic(errors.Wrap(err, "failed to sync segment before rolling"))
+		}
 		if err := l.split(activeSegment); err != nil {
 			// ErrSegmentExists indicates another thread has already performed
 			// the segment split, so reload the new active segment and check
@@ -807,6 +837,11 @@ func (l *commitLog) checkAndPerformSplit() (bool, error) {
 			return false, err
 		}
 		activeSegment.Seal()
+		// Make 
```

**File**: `server/commitlog/durability_test.go` (added, +317/-0)
```diff
@@ -0,0 +1,317 @@
+package commitlog
+
+import (
+	"os"
+	"path/filepath"
+	"strings"
+	"sync"
+	"testing"
+	"time"
+
+	"github.com/stretchr/testify/require"
+)
+
+// opLog records the durability-relevant file operations (see fsOpHook) and
+// the size of each file when it was last synced.
+type opLog struct {
+	mu     sync.Mutex
+	ops    []string // "op base-name"
+	synced map[string]int64
+}
+
+func recordOps(t *testing.T) *opLog {
+	o := &opLog{synced: make(map[string]int64)}
+	fsOpHook = func(op, path string) {
+		o.mu.Lock()
+		defer o.mu.Unlock()
+		o.ops = append(o.ops, op+" "+filepath.Base(path))
+		if op == "sync" {
+			if fi, err := os.Stat(path); err == nil {
+				o.synced[path] = fi.Size()
+			}
+		}
+	}
+	t.Cleanup(func() { fsOpHook = nil })
+	return o
+}
+
+// index returns the position of the first op matching prefix and containing
+// name, or -1.
+func (o *opLog) index(prefix, name string) int {
+	o.mu.Lock()
+	defer o.mu.Unlock()
+	for i, op := range o.ops {
+		if strings.HasPrefix(op, prefix+" ") && strings.Contains(op, name) {
+			return i
+		}
+	}
+	return -1
+}
+
+// after returns the position of the first op matching prefix (and name) after
+// position i, or -1.
+func (o *opLog) after(i int, prefix, name string) int {
+	o.mu.Lock()
+	defer o.mu.Unlock()
+	for j := i + 1; j < len(o.ops); j++ {
+		if strings.HasPrefix(o.ops[j], prefix+" ") && strings.Contains(o.ops[j], name) {
+			return j
+		}
+	}
+	return -1
+}
+
+// powerLoss copies the log directory as a power loss would leave it: every
+// file cut back to its size at its last sync (zero-filled up to its current
+// size if zeroFill: the size persisted but not the data), files never synced
+// emptied. Namespace changes aren't reverted (see the dirsync ordering tests).
+func (o *opLog) powerLoss(t *testing.T, dir string, zeroFill bool) string {
+	o.mu.Lock()
+	defer o.mu.Unlock()
+	dst := tempDir(t)
+	entries, err := os.ReadDir(dir)
+	require.NoError(t, err)
+	for _, e := range entries {
+		src := filepath.Join(dir, e.Name())
+		data, err := os.ReadFile(src)
+		require.NoError(t, err)
+		if !strings.HasSuffix(e.Name(), logSuffix) && !strings.HasSuffix(e.Name(), indexSuffix) {
+			// Checkpoints are written atomically (synced temp file + rename).
+			require.NoError(t, os.WriteFile(filepath.Join(dst, e.Name()), data, 0o644))
+			continue
+		}
+		keep := o.synced[src] // 0 if never synced
+		if keep > int64(len(data)) {
+			keep = int64(len(data))
+		}
+		out := append([]byte(nil), data[:keep]...)
+		if zeroFill {
+			out = append(out, make([]byte, int64(len(data))-keep)...)
+		}
+		require.NoError(t, os.WriteFile(filepath.Join(dst, e.Name()), out, 0o644))
+	}
+	return dst
+}
+
+func durabilityOptions(path string) Options {
+	return Options{Path: path, MaxSegmentBytes: 200, CleanerInterval: time.Hour, HWCheckpointInterval: time.Hour}
+}
+
+func appendN(t *testing.T, l CommitLog, n int) {
+	for i := 0; i < n; i++ {
+		_, err := l.Append([]*Message{{Key: []byte("k"), Value: []byte("value"), Timestamp: time.Now().UnixNano()}})
+		require.NoError(t, err)
+	}
+}
+
+// Ensure a roll makes the old segment durable (log, then index) before the
+// new segment's file exists, and the new file durable after.
+func TestRollSyncsBeforeNextSegment(t *testing.T) {
+	path := tempDir(t)
+	defer remove(t, path)
+	ops := recordOps(t)
+	l, err := New(durabilityOptions(path))
+	require.NoError(t, err)
+	defer l.Close()
+	appendN(t, l, 10) // Several rolls (200-byte segments)
+	segments := l.(*commitLog).Segments()
+	require.Greater(t, len(segments), 1)
+
+	next := filepath.Base(segments[1].logPath())
+	create := ops.index("create", next)
+	require.GreaterOrEqual(t, create, 0)
+	first := filepath.Base(segments[0].logPath())
+	logSync := ops.index("sync", first)
+	require.GreaterOrEqual(t, logSync, 0, "old segment's log not synced")
+	require.Less(t, logSync, create, "old segment's log synced after the next segment exists")
+	indexSync := ops.after(logSync, "sync", strings.TrimSuffix(first, logSuffix)+indexSuffix)
+	require.GreaterOrEqual(t, indexSync, 0)
+	require.Less(t, indexSync, create, "old segment's index synced after the next segment exists")
+	require.Greater(t, ops.after(create, "dirsync", ""), create, "new segment's file not made durable")
+}
+
+// Ensure closing a segment syncs its log before its index (a cleanly closed
+// index vouches for the log).
+func TestCloseSyncsLogBeforeIndex(t *testing.T) {
+	path := tempDir(t)
+	defer remove(t, path)
+	ops := recordOps(t)
+	l, err := New(Options{Path: path, MaxSegmentBytes: 1 << 20, CleanerInterval: time.Hour, HWCheckpointInterval: time.Hour})
+	require.NoError(t, err)
+	appendN(t, l, 3)
+	require.NoError(t, l.Close())
+	name := filepath.Base(l.(*commitLog).Segments()[0].logPath())
+	logSync := ops.index("sync", name)
+	require.GreaterOrEqual(t, logSync, 0, "log not synced on close")
+	indexSync := ops.after(logSync, "sync", strings.TrimSuffix(name, logSuffix)+indexSuffix)
+	require.Greater(t, index
```

**File**: `server/commitlog/index.go` (modified, +6/-3)
```diff
@@ -224,12 +224,15 @@ func (idx *index) sync() error {
 	if idx.closed {
 		return ErrSegmentClosed
 	}
-	if err := idx.file.Sync(); err != nil {
-		return errors.Wrap(err, "file sync failed")
-	}
+	// The mapped pages first, then the file (on darwin the file sync is the
+	// one that flushes the drive's cache).
 	if err := idx.mmap.Sync(gommap.MS_SYNC); err != nil {
 		return errors.Wrap(err, "mmap sync failed")
 	}
+	fsOp("sync", idx.file.Name())
+	if err := idx.file.Sync(); err != nil {
+		return errors.Wrap(err, "file sync failed")
+	}
 	return nil
 }
 
```

**File**: `server/commitlog/leader_epoch_cache.go` (modified, +1/-0)
```diff
@@ -290,6 +290,7 @@ func (l *leaderEpochCache) flush() error {
 			return err
 		}
 	}
+	fsOp("checkpoint", l.checkpointFile)
 	return atomic_file.WriteFile(l.checkpointFile, b)
 }
 
```

**File**: `server/commitlog/segment.go` (modified, +39/-0)
```diff
@@ -98,6 +98,7 @@ func newSegment(path string, baseOffset, maxBytes int64, isNew bool, suffix stri
 	if isNew && exists(s.logPath()) {
 		return nil, ErrSegmentExists
 	}
+	fsOp("create", s.logPath())
 	log, err := os.OpenFile(s.logPath(), os.O_RDWR|os.O_CREATE|os.O_APPEND, 0644)
 	if err != nil {
 		return nil, errors.Wrap(err, "open file failed")
@@ -396,6 +397,11 @@ func (s *segment) close() error {
 	if s.closed {
 		return nil
 	}
+	// The log before the index: a cleanly closed index vouches for the log
+	// (see recover), so it must not reach the disk first.
+	if err := syncFile(s.log); err != nil {
+		return err
+	}
 	if err := s.log.Close(); err != nil {
 		return err
 	}
@@ -407,6 +413,32 @@ func (s *segment) close() error {
 	return nil
 }
 
+// Sync makes the segment's data durable: its log, then its index (the index
+// vouches for the log, see recover). It returns ErrSegmentClosed if the
+// segment was closed (closing syncs it).
+func (s *segment) Sync() error {
+	s.RLock()
+	defer s.RUnlock()
+	if s.closed {
+		return ErrSegmentClosed
+	}
+	if err := syncFile(s.log); err != nil {
+		return err
+	}
+	return s.Index.Sync()
+}
+
+// SyncLog makes the segment's log durable. It returns ErrSegmentClosed if the
+// segment was closed (closing syncs it).
+func (s *segment) SyncLog() error {
+	s.RLock()
+	defer s.RUnlock()
+	if s.closed {
+		return ErrSegmentClosed
+	}
+	return syncFile(s.log)
+}
+
 // Cleaned creates a cleaned segment for this segment.
 func (s *segment) Cleaned() (*segment, error) {
 	return newSegment(s.path, s.BaseOffset, s.maxBytes, false, cleanedSuffix)
@@ -429,12 +461,18 @@ func (s *segment) Replace(old *segment) error {
 	if err := s.close(); err != nil {
 		return err
 	}
+	fsOp("rename", s.logPath())
 	if err := os.Rename(s.logPath(), old.logPath()); err != nil {
 		return err
 	}
+	fsOp("rename", s.indexPath())
 	if err := os.Rename(s.indexPath(), old.indexPath()); err != nil {
 		return err
 	}
+	// Make the renames durable: until then the old files may come back.
+	if err := syncDir(s.path); err != nil {
+		return err
+	}
 	s.suffix = ""
 	log, err := os.OpenFile(s.logPath(), os.O_RDWR|os.O_CREATE|os.O_APPEND, 0644)
 	if err != nil {
@@ -510,6 +548,7 @@ func (s *segment) Delete() error {
 	s.Lock()
 	defer s.Unlock()
 	if exists(s.log.Name()) {
+		fsOp("unlink", s.log.Name())
 		if err := os.Remove(s.log.Name()); err != nil {
 			return err
 		}
```

---

### Incident Patch 2: `e8596a8c` (2026-11-30)
**Commit Message**: fix(server): make stopping during startup safe

- setRaft publishes the Raft node under the server mutex and refuses if
  the server is stopping (Stop holds the mutex while stopping and closes
  raftInitialized): the node is shut down by its creator, and
  raftInitialized is closed once (it panicked on a double close).
- The join subscription is kept only if the node didn't shut down
  meanwhile (it leaked).
- The join handler waits on AddVoter/AddNonvoter at most the default
  apply timeout (Raft may never answer a future it accepted before
  shutting down).
- recoverLatestCommittedFSMLog tolerates no published Raft node.
- Test: Stop right before the node is published (panicked before).

**File**: `CHANGELOG.md` (modified, +5/-0)
```diff
@@ -50,6 +50,11 @@ This replaces the previous semantic versioning (v1.x.x) to better reflect the pr
 
 ### Bug Fixes
 
+- **Stopping a server while it starts no longer panics**
+  ([#480](https://github.com/liftbridge-io/liftbridge/issues/480)): a stop
+  (e.g. a signal) racing startup could close an internal channel twice, or
+  leak the Raft join subscription; the join request handler also waited on
+  Raft without a deadline.
 - **A segment roll no longer races an append**
   ([#484](https://github.com/liftbridge-io/liftbridge/issues/484)): an
   age-based segment roll (`streams.segment.max.age`) from the log cleaner
```

**File**: `server/fsm.go` (modified, +4/-1)
```diff
@@ -14,8 +14,11 @@ import (
 // recoverLatestCommittedFSMLog returns the last committed Raft FSM log entry.
 // It returns nil if there are no entries in the Raft log.
 func (s *Server) recoverLatestCommittedFSMLog(applyIndex uint64) (*raft.Log, error) {
+	raftNode := s.getRaft()
+	if raftNode == nil {
+		return nil, nil // Stopped before Raft was published
+	}
 	var (
-		raftNode        = s.getRaft()
 		commitIndex     = raftNode.getCommitIndex()
 		firstIndex, err = raftNode.store.FirstIndex()
 	)
```

**File**: `server/raft.go` (modified, +42/-6)
```diff
@@ -105,8 +105,25 @@ type raftNode struct {
 	store     *raftboltdb.BoltStore
 	transport *raft.NetworkTransport
 	logInput  io.WriteCloser
-	joinSub   *nats.Subscription
 	notifyCh  <-chan bool
+
+	joinMu   sync.Mutex
+	joinSub  *nats.Subscription // Guarded by joinMu
+	shutDown bool               // Guarded by joinMu: no join subscription is kept after
+}
+
+// setJoinSub keeps the join request subscription, unless the node already
+// shut down (Stop ran meanwhile): it's unsubscribed then, and this returns
+// false.
+func (r *raftNode) setJoinSub(sub *nats.Subscription) bool {
+	r.joinMu.Lock()
+	defer r.joinMu.Unlock()
+	if r.shutDown {
+		sub.Unsubscribe() // nolint: errcheck
+		return false
+	}
+	r.joinSub = sub
+	return true
 }
 
 // isLeader indicates if the Raft node is currently the leader.
@@ -215,8 +232,12 @@ func (r *raftNode) doShutdown() error {
 			errs = append(errs, err)
 		}
 	}
-	if r.joinSub != nil {
-		if err := r.joinSub.Unsubscribe(); err != nil {
+	r.joinMu.Lock()
+	r.shutDown = true
+	joinSub := r.joinSub
+	r.joinMu.Unlock()
+	if joinSub != nil {
+		if err := joinSub.Unsubscribe(); err != nil {
 			errs = append(errs, err)
 		}
 	}
@@ -436,6 +457,10 @@ func (s *Server) detectBootstrapMisconfig() {
 	}
 }
 
+// testBeforeSetRaft, if set, is called right before the Raft node is
+// published (tests).
+var testBeforeSetRaft func(*Server)
+
 // testRaftTrailingLogs, if set, is the number of Raft log entries kept after
 // a snapshot (tests use it to make lagging servers install snapshots).
 var testRaftTrailingLogs uint64
@@ -551,7 +576,14 @@ func (s *Server) createRaftNode() (*raftNode, bool, error) {
 		logInput:  logWriter,
 		notifyCh:  raftNotifyCh,
 	}
-	s.setRaft(raftNode)
+	if testBeforeSetRaft != nil {
+		testBeforeSetRaft(s)
+	}
+	if !s.setRaft(raftNode) {
+		// The server stopped while Raft was starting.
+		raftNode.shutdown()
+		return nil, false, errors.New("server is stopping")
+	}
 
 	// Finish replaying the metadata the server started with if no applied
 	// entry does (see recoveryState.caughtUp).
@@ -568,7 +600,9 @@ func (s *Server) createRaftNode() (*raftNode, bool, error) {
 		raftNode.shutdown()
 		return nil, false, err
 	}
-	raftNode.joinSub = sub
+	if !raftNode.setJoinSub(sub) {
+		return nil, false, errors.New("server is stopping")
+	}
 
 	return raftNode, existingState, nil
 }
@@ -620,7 +654,9 @@ func (s *Server) newClusterJoinRequestHandler(node *raft.Raft) func(*nats.Msg) {
 					raft.ServerID(req.NodeID),
 					raft.ServerAddress(req.NodeAddr), 0, 0)
 			}
-			if err := future.Error(); err != nil {
+			// Raft may never answer a future it accepted before shutting
+			// down: don't wait forever.
+			if err := newTimeoutFuture(time.Now().Add(defaultRaftApplyTimeout), future).Error(); err != nil {
 				resp.Error = err.Error()
 			}
 		}
```

**File**: `server/server.go` (modified, +14/-8)
```diff
@@ -84,6 +84,7 @@ type Server struct {
 	metadata           *metadataAPI
 	shutdownCh         chan struct{}
 	raftInitialized    chan struct{}
+	raftInitOnce       sync.Once // Closes raftInitialized
 	raft               atomic.Value
 	leaderSub          *nats.Subscription
 	fsmMu              sync.Mutex    // Serializes FSM applies, restores and recovery
@@ -269,12 +270,8 @@ func (s *Server) Stop() error {
 	s.logger.Info("Shutting down...")
 
 	// Close the raftInitialized channel in case the Raft node was never
-	// initialized to prevent a deadlock.
-	select {
-	case <-s.raftInitialized:
-	default:
-		close(s.raftInitialized)
-	}
+	// initialized to prevent a deadlock (setRaft won't publish one now).
+	s.raftInitOnce.Do(func() { close(s.raftInitialized) })
 
 	close(s.shutdownCh)
 	if s.grpcServer != nil {
@@ -664,10 +661,19 @@ func (s *Server) startRaftLeadershipLoop(node *raftNode) {
 
 // setRaft sets the Raft node for the server. This should only be called once
 // on server start.
-func (s *Server) setRaft(r *raftNode) {
+// setRaft publishes the Raft node. It returns false, publishing nothing, if
+// the server stopped meanwhile (Stop holds s.mu while stopping, and closed
+// raftInitialized): the caller shuts the node down.
+func (s *Server) setRaft(r *raftNode) bool {
+	s.mu.Lock()
+	defer s.mu.Unlock()
+	if s.shutdown {
+		return false
+	}
 	s.raft.Store(r)
-	close(s.raftInitialized)
+	s.raftInitOnce.Do(func() { close(s.raftInitialized) })
 	s.logger.Debug("Raft node initialized")
+	return true
 }
 
 // getRaft returns the Raft node for the server.
```

**File**: `server/shutdown_test.go` (modified, +19/-0)
```diff
@@ -207,3 +207,22 @@ func TestStopDuringRecovery(t *testing.T) {
 		t.Fatal("Stop hung during recovery")
 	}
 }
+
+// Ensure a server stopped while starting, after its Raft node started but
+// before it's published, fails to start cleanly: no double close of
+// raftInitialized, and the node is shut down.
+func TestStopBeforeRaftPublished(t *testing.T) {
+	defer cleanupStorage(t)
+	testBeforeSetRaft = func(s *Server) { require.NoError(t, s.Stop()) }
+	defer func() { testBeforeSetRaft = nil }()
+
+	server := New(getTestConfig("a", true, 5050))
+	require.Error(t, server.Start())
+	require.NoError(t, server.Stop())
+
+	// The ports and data are free: a new server starts.
+	testBeforeSetRaft = nil
+	server = runServerWithConfig(t, getTestConfig("a", true, 5050))
+	defer server.Stop()
+	getMetadataLeader(t, 10*time.Second, server)
+}
```

---

### Incident Patch 3: `a1b09414` (2026-11-30)
**Commit Message**: fix(commitlog): address durability review findings

- A roll on a closed log (an append or the cleaner racing Close/Delete
  with a full or old active segment) retried forever: it returns
  ErrCommitLogClosed, and waits briefly while a truncation replaces the
  active segment.
- Syncing a segment's log no longer holds its lock: flushes (and the
  roll's sync) don't stall appends and reads.
- The checkpointed HW starts at -1 (HW 0 was never checkpointed without
  a file), and the first flush after opening syncs the log.
- Segments track whether they were written since their last sync: close
  syncs only those, and data about to be deleted or replaced (retention,
  truncation, Delete, Replace's original) isn't synced.
- A failed directory sync after a segment replacement panics (the files
  are already replaced).
- fsOpHook is an atomic.Value (background flushers read it).
- The server-level streams.concurrency.control seeding is reverted: it
  breaks internal streams (#519).
- Docs: deployment durability wording; flush.interval also sets the HW
  checkpoint cadence and costs fsyncs.
- Tests: a roll on a closed log returns; a flush's fsync doesn't block
  appends.

**File**: `CHANGELOG.md` (modified, +2/-4)
```diff
@@ -65,10 +65,8 @@ This replaces the previous semantic versioning (v1.x.x) to better reflect the pr
   watermark checkpoint is synced. New messages are flushed periodically
   (`streams.flush.interval`, by default every 5s with the high watermark
   checkpoint, which is now only rewritten when it changed). A failed fsync of
-  a log on a flush, roll or truncation stops the server instead of being
-  retried (the data it was for may be lost).
-- **`streams.concurrency.control` in the server configuration is applied**:
-  streams only used it when set on the stream itself.
+  a log on a flush, roll, truncation or segment replacement stops the server
+  instead of being retried (the data it was for may be lost).
 - **A segment roll no longer races an append**
   ([#484](https://github.com/liftbridge-io/liftbridge/issues/484)): an
   age-based segment roll (`streams.segment.max.age`) from the log cleaner
```

**File**: `documentation/configuration.md` (modified, +1/-1)
```diff
@@ -179,7 +179,7 @@ overriding these settings.
 | retention.max.messages | | The maximum size a stream's log can grow to, in number of messages, before we will discard old log segments to free up space. A value of 0 indicates no limit. | int64 | 0 | |
 | retention.max.age | | The TTL for stream log segment files, after which they are deleted. A value of 0 indicates no TTL. | duration | 168h | |
 | cleaner.interval | | The frequency to check if a new stream log segment file should be rolled and whether any segments are eligible for deletion based on the retention policy or compaction if enabled. | duration | 5m | |
-| flush.interval | | How often each stream log's new messages are flushed to disk (fsync), if less than the high watermark checkpoint interval (5s), which flushes them otherwise. Server-wide; durability against a node failure mainly comes from replication (see Deployment). | duration | 0 (with the high watermark checkpoint, every 5s) | |
+| flush.interval | | How often each stream log's new messages are flushed to disk (fsync), and its high watermark checkpointed, if less than 5s (they are every 5s otherwise; larger values have no effect). Each flush of a busy log costs a couple of fsyncs: keep it well above your disk's fsync latency times the number of partitions. Server-wide; durability against a node failure mainly comes from replication (see Deployment). | duration | 0 (every 5s) | |
 | segment.max.bytes | | The maximum size of a single stream log segment file in bytes. Retention is always done a file at a time, so a larger segment size means fewer files but less granular control over retention. | int64 | 268435456 | |
 | segment.max.age | | The maximum time before a new stream log segment is rolled out. A value of 0 means new segments will only be rolled when `segment.max.bytes` is reached. Retention is always done a file at a time, so a larger value means fewer files but less granular control over retention. | duration | value of `retention.max.age` | |
 | compact.enabled | | Enables stream log compaction. Compaction works by retaining only the latest message for each key and discarding older messages. The frequency in which compaction runs is controlled by `cleaner.interval`. | bool | false | |
```

**File**: `documentation/deployment.md` (modified, +6/-5)
```diff
@@ -114,14 +114,15 @@ $ make kind-down
 
 Liftbridge, like Kafka, relies on replication for durability: with
 `AckPolicy_ALL`, a message is acknowledged once every in-sync replica has it,
-so it survives the loss of any of them (keep `clustering.replication.max`
-replicas on separate failure domains, and `clustering.min.insync.replicas`
-above 1). Each server also makes its logs durable locally: a segment is
+so it survives the loss of any of them (create streams with a replication
+factor of 3 or more, keep the replicas on separate failure domains, and set
+`clustering.min.insync.replicas` above 1). Each server also makes its logs durable locally: a segment is
 synced to disk before the next one is started, logs are synced when closed,
 and new messages are flushed every `streams.flush.interval` (by default with
 the high watermark checkpoint, every 5 seconds). After a power loss, a server
-may lose at most the messages written since its last flush, which it gets
-back from the other replicas.
+may lose the messages written since its last flush; the other replicas still
+have the committed ones, so don't let several replicas of a partition lose
+power at once.
 
 ## Shutdown
 
```

**File**: `server/commitlog/commitlog.go` (modified, +11/-1)
```diff
@@ -133,6 +133,8 @@ func New(opts Options) (CommitLog, error) {
 		deleteCleaner:    cleaner,
 		compactCleaner:   compactCleaner,
 		hw:               -1,
+		checkpointedHW:   -1,
+		syncedGen:        ^uint64(0), // Sync once after opening (data may be only in the page cache)
 		closed:           make(chan struct{}),
 		hwWaiters:        make(map[contextReader]chan bool),
 		leaderEpochCache: epochCache,
@@ -823,6 +825,13 @@ func (l *commitLog) checkAndPerformSplit() (bool, error) {
 		// no writes meanwhile; a truncation may close or replace it.
 		if err := activeSegment.Sync(); err != nil {
 			if errors.Cause(err) == ErrSegmentClosed {
+				if l.IsClosed() {
+					return false, ErrCommitLogClosed
+				}
+				if l.activeSegment() == activeSegment {
+					// A truncation is replacing it: wait for the new one.
+					time.Sleep(time.Millisecond)
+				}
 				continue
 			}
 			panic(errors.Wrap(err, "failed to sync segment before rolling"))
@@ -1084,7 +1093,8 @@ func (l *commitLog) flushLoop() {
 
 // flush syncs the active segment's log if it was written since the last
 // flush, then checkpoints the HW if it changed since the last checkpoint. The
-// sync runs outside the log lock (appends and HW updates go on meanwhile).
+// sync holds no log or segment lock (appends, reads and HW updates go on
+// meanwhile).
 func (l *commitLog) flush() error {
 	l.checkpointMu.Lock()
 	defer l.checkpointMu.Unlock()
```

**File**: `server/commitlog/durability_test.go` (modified, +74/-3)
```diff
@@ -21,7 +21,7 @@ type opLog struct {
 
 func recordOps(t *testing.T) *opLog {
 	o := &opLog{synced: make(map[string]int64)}
-	fsOpHook = func(op, path string) {
+	fsOpHook.Store(func(op, path string) {
 		o.mu.Lock()
 		defer o.mu.Unlock()
 		o.ops = append(o.ops, op+" "+filepath.Base(path))
@@ -30,8 +30,8 @@ func recordOps(t *testing.T) *opLog {
 				o.synced[path] = fi.Size()
 			}
 		}
-	}
-	t.Cleanup(func() { fsOpHook = nil })
+	})
+	t.Cleanup(func() { fsOpHook.Store(func(op, path string) {}) })
 	return o
 }
 
@@ -315,3 +315,74 @@ func TestLowerHWCheckpointIsDurable(t *testing.T) {
 	require.GreaterOrEqual(t, checkpoint, 0)
 	require.Greater(t, ops.after(checkpoint, "dirsync", ""), checkpoint, "lowered HW not made durable")
 }
+
+// Ensure an append (or a cleaner roll) on a closed log whose active segment is
+// due to roll returns instead of retrying forever.
+func TestRollOnClosedLogReturns(t *testing.T) {
+	path := tempDir(t)
+	defer remove(t, path)
+	cl, err := New(durabilityOptions(path))
+	require.NoError(t, err)
+	l := cl.(*commitLog)
+	for !l.activeSegment().CheckSplit(0) {
+		appendN(t, l, 1)
+	}
+	require.NoError(t, l.Close())
+
+	done := make(chan error, 2)
+	go func() {
+		_, err := l.Append([]*Message{{Value: []byte("x")}})
+		done <- err
+	}()
+	go func() {
+		_, err := l.rollIfDue()
+		done <- err
+	}()
+	for i := 0; i < 2; i++ {
+		select {
+		case err := <-done:
+			require.Error(t, err)
+		case <-time.After(3 * time.Second):
+			t.Fatal("a roll on a closed log never returned")
+		}
+	}
+}
+
+// Ensure appends don't wait for a flush's fsync.
+func TestFlushDoesNotBlockAppends(t *testing.T) {
+	path := tempDir(t)
+	defer remove(t, path)
+	cl, err := New(Options{Path: path, MaxSegmentBytes: 1 << 20, CleanerInterval: time.Hour, HWCheckpointInterval: time.Hour})
+	require.NoError(t, err)
+	l := cl.(*commitLog)
+	defer l.Close()
+	appendN(t, l, 1)
+
+	syncing := make(chan struct{})
+	release := make(chan struct{})
+	fsOpHook.Store(func(op, path string) {
+		if op == "sync" && strings.HasSuffix(path, logSuffix) {
+			close(syncing)
+			<-release
+		}
+	})
+	defer fsOpHook.Store(func(op, path string) {})
+	flushed := make(chan error, 1)
+	go func() { flushed <- l.flush() }()
+	<-syncing
+
+	appended := make(chan error, 1)
+	go func() {
+		_, err := l.Append([]*Message{{Value: []byte("x")}})
+		appended <- err
+	}()
+	select {
+	case err := <-appended:
+		require.NoError(t, err)
+	case <-time.After(time.Second):
+		close(release)
+		t.Fatal("append waited for the flush's fsync")
+	}
+	close(release)
+	require.NoError(t, <-flushed)
+}
```

**File**: `server/commitlog/segment.go` (modified, +40/-16)
```diff
@@ -69,6 +69,7 @@ type segment struct {
 	waiters        map[interface{}]chan struct{}
 	sealed         bool
 	closed         bool
+	dirty          bool // Written since its log was last synced
 	replaced       bool
 	deleted        bool // marked for deletion, excluded from read path
 	// uncleanIndex records whether the index was found preallocated past its
@@ -306,6 +307,7 @@ func (s *segment) write(p []byte, entries []*entry) (n int, err error) {
 		return 0, ErrSegmentClosed
 	}
 	n, err = s.writer.Write(p)
+	s.dirty = true
 	if err != nil {
 		return n, errors.Wrap(err, "log write failed")
 	}
@@ -394,13 +396,22 @@ func (s *segment) Close() error {
 }
 
 func (s *segment) close() error {
+	return s.closeSync(true)
+}
+
+// closeSync closes the segment, syncing its log first if sync is set and it
+// was written since it was last synced (not for data about to be deleted).
+func (s *segment) closeSync(sync bool) error {
 	if s.closed {
 		return nil
 	}
 	// The log before the index: a cleanly closed index vouches for the log
 	// (see recover), so it must not reach the disk first.
-	if err := syncFile(s.log); err != nil {
-		return err
+	if sync && s.dirty {
+		if err := syncFile(s.log); err != nil {
+			return err
+		}
+		s.dirty = false
 	}
 	if err := s.log.Close(); err != nil {
 		return err
@@ -417,26 +428,34 @@ func (s *segment) close() error {
 // vouches for the log, see recover). It returns ErrSegmentClosed if the
 // segment was closed (closing syncs it).
 func (s *segment) Sync() error {
-	s.RLock()
-	defer s.RUnlock()
-	if s.closed {
-		return ErrSegmentClosed
-	}
-	if err := syncFile(s.log); err != nil {
+	if err := s.SyncLog(); err != nil {
 		return err
 	}
 	return s.Index.Sync()
 }
 
-// SyncLog makes the segment's log durable. It returns ErrSegmentClosed if the
-// segment was closed (closing syncs it).
+// SyncLog makes the segment's log durable, without holding the segment's lock
+// during the sync (appends and reads go on). It returns ErrSegmentClosed if
+// the segment was closed (closing syncs it).
 func (s *segment) SyncLog() error {
-	s.RLock()
-	defer s.RUnlock()
+	s.Lock()
 	if s.closed {
+		s.Unlock()
 		return ErrSegmentClosed
 	}
-	return syncFile(s.log)
+	log := s.log
+	s.dirty = false // Writes from here on make it dirty again
+	s.Unlock()
+	if err := syncFile(log); err != nil {
+		s.RLock()
+		closed := s.closed
+		s.RUnlock()
+		if closed && errors.Is(err, os.ErrClosed) {
+			return ErrSegmentClosed // Closed meanwhile (closing syncs it)
+		}
+		return err
+	}
+	return nil
 }
 
 // Cleaned creates a cleaned segment for this segment.
@@ -455,7 +474,7 @@ func (s *segment) Replace(old *segment) error {
 	defer s.Unlock()
 	old.Lock()
 	defer old.Unlock()
-	if err := old.close(); err != nil {
+	if err := old.closeSync(false); err != nil { // Its data is being replaced
 		return err
 	}
 	if err := s.close(); err != nil {
@@ -470,8 +489,9 @@ func (s *segment) Replace(old *segment) error {
 		return err
 	}
 	// Make the renames durable: until then the old files may come back.
+	// The files are already replaced: a failure can't be undone or retried.
 	if err := syncDir(s.path); err != nil {
-		return err
+		panic(errors.Wrap(err, "failed to make segment replacement durable"))
 	}
 	s.suffix = ""
 	log, err := os.OpenFile(s.logPath(), os.O_RDWR|os.O_CREATE|os.O_APPEND, 0644)
@@ -542,7 +562,11 @@ func (s *segment) findEntryByTimestamp(timestamp int64) (*entry, error) {
 
 // Delete closes the segment and then deletes its log and index files.
 func (s *segment) Delete() error {
-	if err := s.Close(); err != nil {
+	// Its data is about to be removed: don't sync it.
+	s.Lock()
+	err := s.closeSync(false)
+	s.Unlock()
+	if err != nil {
 		return err
 	}
 	s.Lock()
```

**File**: `server/commitlog/util.go` (modified, +4/-3)
```diff
@@ -5,6 +5,7 @@ import (
 	"os"
 	"path/filepath"
 	"sort"
+	"sync/atomic"
 
 	"github.com/pkg/errors"
 )
@@ -125,10 +126,10 @@ func syncDir(path string) error {
 // fsOpHook, if set, is called before each file operation that matters for
 // durability: "create", "sync", "dirsync", "rename", "unlink", "checkpoint"
 // (tests check their order).
-var fsOpHook func(op, path string)
+var fsOpHook atomic.Value // func(op, path string)
 
 func fsOp(op, path string) {
-	if fsOpHook != nil {
-		fsOpHook(op, path)
+	if hook, ok := fsOpHook.Load().(func(op, path string)); ok && hook != nil {
+		hook(op, path)
 	}
 }
```

**File**: `server/partition.go` (modified, +0/-1)
```diff
@@ -220,7 +220,6 @@ func (s *Server) newPartition(protoPartition *proto.Partition, recovered bool, c
 		AutoPauseDisableIfSubscribers: s.config.Streams.AutoPauseDisableIfSubscribers,
 		MinISR:                        s.config.Clustering.MinISR,
 		Encryption:                    s.config.Streams.Encryption,
-		ConcurrencyControl:            s.config.Streams.ConcurrencyControl,
 	}
 	streamsConfig.ApplyOverrides(config)
 	var (
```

#### Recent Merged Pull Requests:
- **PR #552** (2026-12-01): test: check rogue routes on the accepting side (@xe-nvdk)
- **PR #537** (2026-12-01): feat!: move the API and the Go client into this repository (@xe-nvdk)
- **PR #535** (2026-12-01): feat!: streams by name only; NATS subjects are internal (API v3) (@xe-nvdk)
- **PR #531** (2026-11-30): feat: run NATS inside every node and mesh nodes over routes (@xe-nvdk)
- **PR #530** (2026-11-30): fix: authorization coverage, log redaction, Go 1.27 and dependency updates (@xe-nvdk)
- **PR #524** (2026-12-01): fix(api): serialize PublishAsync stream.Send calls (@aloneangel45)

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

## X. commitlog): make logs durable across power loss

**RULE**:
When implementing operations in `CHANGELOG.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in liftbridge-io/liftbridge. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `89abe645`: commitlog): make logs durable across power loss. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `CHANGELOG.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
- **Commit logs survive power loss**
  ([#482](https://github.com/liftbridge-io/liftbridge/issues/482),
  [#506](https://github.com/liftbridge-io/liftbridge/issues/506)): nothing
  fsynced segment data, so after a power loss or OS crash (unlike a process
  kill) a log could fail to open (a segment other than the last one
  incomplete, or a cleanly closed index over lost data) or silently lose
  committed messages (a compacted or truncated segment replaced by an
  unsynced copy). Now data is made durable before what vouches for it: a
  segment is synced before the next one is created, a log is synced before
  its index on close, a compacted or truncated copy is synced before it
  replaces the original (and the directory after), a truncation is durable
  before the leader epoch checkpoint records it, and a lowered high
  watermark checkpoint is synced. New messages are flushed periodically
  (`streams.flush.interval`, by default every 5s with the high watermark
  checkpoint, which is now only rewritten when it changed). A failed fsync of
  a log on a flush, roll or truncation stops the server instead of being
  retried (the data it was for may be lost).
- **`streams.concurrency.contr
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `89abe645` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
