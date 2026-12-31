# Domain G — Architecture Intelligence: Architecture Intelligence: tw93-mole-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "tw93-mole-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-31T23:49:51.837Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-tw93-mole-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [tw93-mole-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-31T23:49:51.837Z`  
> **Learning ID**: `LEARN-EVO-tw93-mole-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), H (Technical Construction Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), B (Product Intelligence), L (Deployment & Operations Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 67%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from tw93-mole-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/tw93-mole-learnings.md`  
> **Source**: github ([https://github.com/tw93/Mole](https://github.com/tw93/Mole))  
> **Source Version**: `5f6f2e02`  
> **License**: GPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-31T23:48:56.031Z  
> **Learning ID**: `learn-github-tw93-mole`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): tw93/Mole

> **Canonical Artifact**: `07_PROJECT_LEARNING/tw93-mole-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/tw93/Mole](https://github.com/tw93/Mole))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-31T23:48:56.025Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `tw93/Mole`
- **Description**: 🐹 Open-source Mac and PC cleaner. Keep your machine clean, light, and running like new. Fast CLI, plus native Mac and Windows apps.
- **Primary Language / Ecosystem**: Shell
- **Discovered Manifests / Configurations**: go.mod, README.md
- **Stars / Engagement**: 79563 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: go.mod, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `cmd/analyze/cache.go`
```
//go:build darwin

package main

import (
	"bytes"
	"container/heap"
	"context"
	"encoding/gob"
	"encoding/json"
	"errors"
	"fmt"
	"io"
	"os"
	"path/filepath"
	"slices"
	"strconv"
	"strings"
	"sync"
	"sync/atomic"
	"syscall"
	"time"

	"github.com/cespare/xxhash/v2"
	"golang.org/x/sys/unix"
)

// cacheSchemaVersion is bumped whenever directory-size semantics change so
// stale on-disk cache entries are rejected instead of silently reused.
// v2: analyze deduplicates hardlinked files to match `du`.
// v3: ordinary Parallels VM storage is included instead of skipped by name.
// v4: incomplete scans are no longer authoritative directory measurements.
// v5: entries record their scan state, so a partial result lost only to
// permission denials can be cached and still reads as partial.
// v6: deletions invalidate ancestor totals and overview measurements.
// v7: Library overview totals count cross-directory hardlinks once again.
// v8: APFS clones that share every block count once, so v7 totals can be inflated.
// v9: mixed clone/hardlink groups deduplicate together; bounded lists use path ties.
// v10: shortened directory listings must refresh before they are browsed.
// v11: the overview leaves CloudStorage out of the User Library total.
// v12: traversal stops at mount points, so v11 totals can include mounted volumes.
// v13: the Home and old-Downloads overview totals stop at mount points too.
// v14: Home totals deduplicate hardlinks across immediate children.
// v15: directory entries containing shared file identities are not reused.
// v16: full Home and ~/Library browse totals no longer populate overview caches.
// v17: folded directories include their file counts in TotalFiles.
// v18: other overview rows also keep filtered sizes separate from full browses.
// v19: full Home scans use directory results instead of size-only overview snapshots.
const cacheSchemaVersion = 19

type overviewSizeSnapshot struct {
	Size          int64     `json:"size"`
	Partial       bool      `json:"partial,omitempty"`
	Filtered      bool      `json:"filtered,omitempty"`
	Updated       time.Time `json:"updated"`
	SchemaVersion int       `json:"schema_version"`
}

var (
	overviewSnapshotMu    sync.Mutex
	overviewSnapshotCache map[string]overviewSizeSnapshot
	overviewSnapshotFile  os.FileInfo
)

func snapshotFromModel(m model) historyEntry {
	return historyEntry{
		directory:     m.cache[m.path].directory,
		Path:          m.path,
		State:         m.scanState,
		Entries:       slices.Clone(m.entries),
		LargeFiles:    slices.Clone(m.largeFiles),
		TotalSize:     m.totalSize,
		TotalFiles:    m.totalFiles,
		Selected:      m.selected,
		EntryOffset:   m.offset,
		LargeSelected: m.largeSelected,
		LargeOffset:   m.largeOffset,
		NeedsRefresh:  m.viewNeedsRefresh || m.scanning || (m.scanState != scanComplete && m.scanTransient),
		IsOverview:    m.isOverview,
	}
}

func filterNonEmptyEntries(entries []dirEntry) []dirEntry {
	filtered := make([]dirEntry, 0, len(entries))
	for _, entry := range entries {
		if !entry.hiddenWhenEmpty() {
			filtered = append(filtered, entry)
		}
	}
	return filtered
}

func historyEntryFromScanResult(path string, result scanResult, previous historyEntry, needsRefresh bool) historyEntry {
	entry := historyEntry{
		directory:     result.directory,
		Path:          path,
		State:         result.State,
		Entries:       slices.Clone(result.Entries),
		LargeFiles:    slices.Clone(result.LargeFiles),
		TotalSize:     result.TotalSize,
		TotalFiles:    result.TotalFiles,
		Selected:      previous.Selected,
		EntryOffset:   previous.EntryOffset,
		LargeSelected: previous.LargeSelected,
		LargeOffset:   previous.LargeOffset,
		NeedsRefresh:  needsRefresh || !result.persistable(),
		IsOverview:    previous.IsOverview,
	}
	return entry
}

func ensureOverviewSnapshotCacheLocked() error {
	storePath, err := getOverviewSizeStorePath()
	if err != nil {
		return err
	}
	return refreshOverviewSnapshotCacheLocked(storePath)
}

// Atomic replacement gives each published file a new identity. Reuse the
// decoded map until another writer updates the file.
func refreshOverviewSnapshotCacheLocked(storePath string) error {
	info, err := os.Stat(storePath)
	if errors.Is(err, os.ErrNotExist) {
		overviewSnapshotCache = make(map[string]overviewSizeSnapshot)
		overviewSnapshotFile = nil
		return nil
	}
	if err != nil {
		return err
	}
	if old := overviewSnapshotFile; old != nil && os.SameFile(old, info) &&
		old.ModTime().Equal(info.ModTime()) && old.Size() == info.Size() {
		return nil
	}

	file, err := os.Open(storePath)
	if err != nil {
		return err
	}
	defer file.Close() //nolint:errcheck
	info, err = file.Stat()
	if err != nil {
		return err
	}
	data, err := io.ReadAll(file)
	if err != nil {
		return err
	}
	var snapshots map[string]overviewSizeSnapshot
	if err := json.Unmarshal(data, &snapshots); err != nil || snapshots == nil {
		// A cache miss is safe. Readers never rename the file, since a writer
		// may have already replaced the bad data with a valid snapshot.
		snapshots = make(map[string]overviewSizeSnapshot)
	}
	// Drop what the loader would refuse anyway. Snapshots were only ever added,
	// so without this every directory ever browsed stayed in the file forever,
	// and each save re-serialized all of them.
	now := time.Now()
	for path, snapshot := range snapshots {
		if snapshot.SchemaVersion != cacheSchemaVersion || snapshot.Size <= 0 || !stampWithin(now, snapshot.Updated, overviewCacheTTL) {
			delete(snapshots, path)
		}
	}
	overviewSnapshotCache = snapshots
	overviewSnapshotFile = info
	return nil
}

// stampWithin reports whether a stored wall-clock stamp is inside its freshness
// window. A stamp from the future (the system clock was set back) has a
// negative age and reads as expired, so a stale answer is not kept until the
// clock catches up.
func stampWithin(now, stamp time.Time, window time.Duration) bool {
	age := now.Sub(stamp)
	return age >= 0 && age < window
}

func getOverviewSizeStorePath() (string, error) {
	cacheDir, err := getCacheDir()
	if err != nil {
		return "", err
	}
	return filepath.Join(cacheDir, overviewCacheFile), nil
}

func loadStoredOverviewSize(path string) (int64, error) {
	size, _, err := loadStoredOverviewMeasurement(path)
	return size, err
}

func loadStoredOverviewMeasurement(path string) (int64, scanState, error) {

	if path == "" {
		return 0, scanComplete, fmt.Errorf("empty path")
	}
	path = filepath.Clean(path)
	overviewSnapshotMu.Lock()
	defer overviewSnapshotMu.Unlock()
	if err := ensureOverviewSnapshotCacheLocked(); err != nil {
		return 0, scanComplete, err
	}
	if overviewSnapshotCache == nil {
		return 0, scanComplete, fmt.Errorf("snapshot cache unavailable")
	}
	if snapshot, ok := overviewSnapshotCache[path]; ok && snapshot.Size > 0 {
		if stampWithin(time.Now(), snapshot.Updated, overviewCacheTTL) {
			if snapshot.Partial {
				return snapshot.Size, scanPartial, nil
			}
			return snapshot.Size, scanComplete, nil
		}
		return 0, scanComplete, fmt.Errorf("snapshot expired")
	}
	return 0, scanComplete, fmt.Errorf("snapshot not found")
}

func storeOverviewSize(path string, size int64) error {
	return storeOverviewMeasurement(path, size, false)
}

// storeOverviewMeasurement records a size; partial marks one that is missing
// only folders the terminal is not allowed to read.
func storeOverviewMeasurement(path string, size int64, partial bool) error {
	return storeOverviewSnapshot(path, size, partial, false)
}

// storeOverviewSnapshot records an overview size together with whether overview
// exclusion rules (such as skipping ~/Library for Home or CloudStorage/Mobile
// Documents for ~/Library) applied when measuring it.
func storeOverviewSnapshot(path string, size int64, partial, filtered bool) error {
	if path == "" || size <= 0 {
		return fmt.Errorf("invalid overview size")
	}
	path = filepath.Clean(path)
	return updateOverviewSnapshots(func() bool {
		// Re-measuring a directory usually returns the size already on record, and
		// every save re-serializes and rewrites the entire store. Skip the write
		// while the recorded value still stands; the timestamp is only refreshed
		// often enough to keep a live entry from aging out.
		if existing, ok := overviewSnapshotCache[path]; ok && existing.Size == size && existing.Partial == partial &&
			existing.Filtered == filtered &&
			stampWithin(time.Now(), existing.Updated, overviewCacheTTL/overviewRefreshDivisor) {
			return false
		}
		overviewSnapshotCache[path] = overviewSizeSnapshot{
			Size:          size,
			Partial:       partial,
			Filtered:      filtered,
			Updated:       time.Now(),
			SchemaVersion: cacheSchemaVersion,
		}
		evictOverviewSnapshotsLocked()
		return true
	})
}

// evictOverviewSnapshotsLocked keeps the store bounded by dropping the oldest
// snapshots once it outgrows the cap, in one pass down to the low-water mark so
// eviction does not run on every subsequent save.
func evictOverviewSnapshotsLocked() {
	if len(overviewSnapshotCache) <= overviewCacheMaxEntries ||
		overviewCacheKeepEntries >= len(overviewSnapshotCache) {
		return
	}
	type agedSnapshot struct {
		path    string
		updated time.Time
	}
	aged := make([]agedSnapshot, 0, len(overviewSnapshotCache))
	for path, snapshot := range overviewSnapshotCache {
		aged = append(aged, agedSnapshot{path: path, updated: snapshot.Updated})
	}
	slices.SortFunc(aged, func(a, b agedSnapshot) int { return a.updated.Compare(b.updated) })
	for _, entry := range aged[:len(aged)-overviewCacheKeepEntries] {
		delete(overviewSnapshotCache, entry.path)
	}
}

// Use a separate lock file so atomic replacement of the snapshot cannot
// change the inode that writers lock. Hold it only for the read/edit/write
// transaction; directory scans never run while it is held.
func updateOverviewSnapshots(update func() bool) error {
	storePath, err := getOverviewSizeStorePath()
	if err != nil {
		return err
	}
	lock, err := os.OpenFile(storePath+".lock", os.O_CREATE|os.
```

### Core Architecture Module: `cmd/analyze/cleanable.go`
```
//go:build darwin

package main

import (
	"io"
	"os"
	"path/filepath"
	"strings"
)

const (
	cacheDirTagFileName  = "CACHEDIR.TAG"
	cacheDirTagSignature = "Signature: 8a477f597d28d172789f06886806bc55"
	// A writer names itself in the comment under the signature, well within
	// this bounded read, as in mo purge.
	cacheDirTagReadLimit = 1024
)

// isCleanableDir marks paths safe to delete manually (not handled by mo clean).
func isCleanableDir(path string) bool {
	if path == "" {
		return false
	}

	// Exclude paths mo clean already handles.
	if isHandledByMoClean(path) {
		return false
	}

	baseName := filepath.Base(path)

	// Check exact project/build directory names first (O(1) map lookup) before
	// opening and reading CACHEDIR.TAG files on disk.
	if projectDependencyDirs[baseName] {
		return true
	}

	// A CACHEDIR.TAG says "leave this out of backups", not "this can be
	// rebuilt": restic, borg and Kopia users tag a Downloads or VM folder with
	// it. Only the tag a build tool wrote counts, as in mo purge.
	if hasBuildToolCacheDirTag(path) {
		return true
	}

	return false
}

// hasBuildToolCacheDirTag reports a regular CACHEDIR.TAG that starts with the
// signature and names Cargo or Swift Package Manager as its writer, the rule
// mole_cachedir_tag_proves_build_output applies in lib/clean/purge_shared.sh.
func hasBuildToolCacheDirTag(path string) bool {
	tagPath := filepath.Join(path, cacheDirTagFileName)
	info, err := os.Lstat(tagPath)
	if err != nil || !info.Mode().IsRegular() {
		return false
	}

	file, err := os.Open(tagPath)
	if err != nil {
		return false
	}
	defer func() {
		_ = file.Close()
	}()

	head, err := io.ReadAll(io.LimitReader(file, cacheDirTagReadLimit))
	if err != nil {
		return false
	}
	tag := string(head)
	if !strings.HasPrefix(tag, cacheDirTagSignature) {
		return false
	}

	return strings.Contains(tag, "created by cargo") || strings.Contains(tag, "Swift Package Manager")
}

// isHandledByMoClean checks if a path is cleaned by mo clean.
func isHandledByMoClean(path string) bool {
	for _, fragment := range moCleanHandledPathFragments {
		if strings.Contains(path, fragment) {
			return true
		}
	}

	return false
}

var moCleanHandledPathFragments = []string{
	"/Library/Caches/",
	"/Library/Logs/",
	"/Library/Saved Application State/",
	"/.Trash/",
	"/Library/DiagnosticReports/",
}

// Project dependency and build directories.
var projectDependencyDirs = map[string]bool{
	// JavaScript/Node.
	"node_modules":     true,
	"bower_components": true,
	".yarn":            true,
	".pnpm-store":      true,

	// Python.
	"venv":               true,
	".venv":              true,
	"virtualenv":         true,
	"__pycache__":        true,
	".pytest_cache":      true,
	".mypy_cache":        true,
	".ruff_cache":        true,
	".tox":               true,
	".eggs":              true,
	"htmlcov":            true,
	".ipynb_checkpoints": true,

	// Ruby.
	"vendor":  true,
	".bundle": true,

	// Java/Kotlin/Scala.
	".gradle": true,
	"out":     true,

	// Build outputs.
	"build":         true,
	"dist":          true,
	"target":        true,
	".next":         true,
	".nuxt":         true,
	".output":       true,
	".parcel-cache": true,
	".turbo":        true,
	".vite":         true,
	".nx":           true,
	"coverage":      true,
	".coverage":     true,
	".nyc_output":   true,

	// Frontend framework outputs.
	".angular":    true,
	".svelte-kit": true,
	".astro":      true,
	".docusaurus": true,

	// Apple dev.
	"DerivedData": true,
	"Pods":        true,
	".build":      true,
	"Carthage":    true,
	".dart_tool":  true,

	// Other tools.
	".terraform": true,
}

```

### Core Architecture Module: `cmd/analyze/clone_darwin.go`
```
//go:build darwin

package main

import (
	"encoding/binary"
	"unsafe"

	"golang.org/x/sys/unix"
)

// Extended common attributes (sys/attr.h). With FSOPT_ATTR_CMN_EXTENDED they
// travel in the fork group of the attribute list, not in commonattr: asked for
// there, the kernel quietly answers with the plain common attributes (text
// encoding and creation time) and nothing says so.
const (
	attrCmnextCloneID  uint32 = 0x00000100
	attrCmnextExtFlags uint32 = 0x00000200
	efSharesAllBlocks  uint64 = 0x00000040
)

type attrList struct {
	bitmapCount uint16
	reserved    uint16
	commonAttr  uint32
	volAttr     uint32
	dirAttr     uint32
	fileAttr    uint32
	forkAttr    uint32
}

// cloneIdentity reports an APFS file's clone id and whether it still shares
// every block with another file. ok is false when the volume cannot say
// (no clone tracking, a network share) or the path cannot be read, and the
// caller then sizes the file the plain way.
func cloneIdentity(path string) (cloneID uint64, sharesAll bool, ok bool) {
	p, err := unix.BytePtrFromString(path)
	if err != nil {
		return 0, false, false
	}
	list := attrList{
		bitmapCount: unix.ATTR_BIT_MAP_COUNT,
		forkAttr:    attrCmnextCloneID | attrCmnextExtFlags,
	}
	// Reply: u32 length, then the clone id and the extended flags, both u64.
	var buf [20]byte
	_, _, errno := unix.Syscall6(unix.SYS_GETATTRLIST, //nolint:gosec,staticcheck // x/sys has no getattrlist wrapper; the buffers outlive the call
		uintptr(unsafe.Pointer(p)), uintptr(unsafe.Pointer(&list)), //nolint:gosec // see above
		uintptr(unsafe.Pointer(&buf[0])), uintptr(len(buf)), //nolint:gosec // see above
		uintptr(unix.FSOPT_NOFOLLOW|unix.FSOPT_ATTR_CMN_EXTENDED), 0)
	if errno != 0 || binary.LittleEndian.Uint32(buf[0:4]) < uint32(len(buf)) {
		return 0, false, false
	}
	return binary.LittleEndian.Uint64(buf[4:12]), binary.LittleEndian.Uint64(buf[12:20])&efSharesAllBlocks != 0, true
}

```

### Core Architecture Module: `cmd/analyze/clone_other.go`
```
//go:build !darwin

package main

// cloneIdentity has no answer off macOS; files are sized the plain way.
func cloneIdentity(string) (cloneID uint64, sharesAll bool, ok bool) {
	return 0, false, false
}

```

### Core Architecture Module: `cmd/analyze/constants.go`
```
//go:build darwin

package main

import "time"

const (
	// Bound cached and recursive summaries, not the browsed directory listing.
	maxEntries    = 30
	maxLargeFiles = 20
	barWidth      = 24
	// Below this many columns a scanned path is too clipped to tell anything
	// apart, so it moves to its own row instead of sharing the status line.
	scanPathInlineMinWidth = 24
	spotlightMinFileSize   = 100 << 20
	largeFileWarmupMinSize = 1 << 20
	defaultViewport        = 12
	analyzerCacheTTL       = 7 * 24 * time.Hour
	overviewCacheTTL       = 7 * 24 * time.Hour
	overviewCacheFile      = "overview_sizes.json"
	mdlsTimeout            = 5 * time.Second
	duExitWait             = 500 * time.Millisecond
	maxConcurrentOverview  = 8
	batchUpdateSize        = 100
	staleCacheTTL          = 3 * 24 * time.Hour

	// Analyzer cache admission and eviction budget. A subtree is only worth a
	// cache file when rescanning it is actually expensive: on a dev machine's
	// 157k-entry cache the MEDIAN entry described a directory holding one file
	// and 98% held fewer than 100, so nearly every file spent a 4KB APFS block
	// plus an inode memoizing what a single readdir returns. Unbounded and
	// admission-free, that reached 1.88M files / 7.82GB for one user. The
	// thresholds keep the ~1.5% of entries that carry the reuse value; the
	// count/byte caps are the backstop for trees that clear them anyway.
	analyzerCacheDirName    = "analyzer"
	subdirCacheMinFiles     = 100
	subdirCacheMinSize      = 10 << 20
	analyzerCacheMaxEntries = 5000
	analyzerCacheMaxBytes   = 50 << 20
	// Bound per-session in-memory directory snapshots in model.cache so long
	// browsing sessions on low-memory machines do not retain unbounded entries.
	// The current path and history ancestors stay pinned; evicted paths fall
	// back to the on-disk analyzer cache or a fresh scan.
	maxInMemoryCacheEntries = 64
	cacheDirReadBatch       = 512
	legacySweepWorkers      = 4
	staleTempFileTTL        = time.Hour

	// Overview snapshot store budget. The store is one JSON file rewritten in
	// full on every save, so both its length and its save rate have to be held
	// down: the cap bounds the file, and the refresh divisor turns repeat
	// measurements of an unchanged directory into no-ops until the entry is
	// within 1/8 of the TTL of aging out.
	overviewCacheMaxEntries  = 1000
	overviewCacheKeepEntries = 900
	overviewRefreshDivisor   = 8

	// Worker pool limits. Deliberately conservative: the User Library scan
	// blocks many goroutines in syscalls on high-fan-out trees (Steam
	// workshop/temp, browser caches), and each blocked goroutine holds an
	// OS thread. Exceeding the per-user thread limit on macOS produces a
	// fatal "runtime: failed to create new OS thread" with no recovery.
	// Further reduced after #765: System Library (184GB, 261k files) with
	// deep permission checks can still exhaust threads at previous limits.
	minWorkers         = 2
	maxWorkers         = 12
	cpuMultiplier      = 1
	openCommandTimeout = 10 * time.Second
	scanSendTimeout    = 100 * time.Millisecond
	uiTickInterval     = 100 * time.Millisecond
)

var overviewDuIgnoreNames = map[string]bool{
	// iCloud Drive's FileProvider tree can block `du` for tens of seconds even
	// when most entries are cloud placeholders. Keep the overview responsive;
	// users can still drill into the folder explicitly when they need it.
	"Mobile Documents": true,
	// File Provider domains (Dropbox, Google Drive, OneDrive, Proton Drive)
	// hold cloud-only folders too, and walking them asks the provider to
	// materialize each listing. Mole Mac turns materialization off for the
	// same walk (17143ac4c); the overview skips them like Mobile Documents.
	"CloudStorage": true,
}

var foldDirs = map[string]bool{
	// VCS.
	".git": true,
	".svn": true,
	".hg":  true,

	// JavaScript/Node.
	"node_modules":                  true,
	".npm":                          true,
	"_npx":                          true,
	"_cacache":                      true,
	"_logs":                         true,
	"_locks":                        true,
	"_quick":                        true,
	"_libvips":                      true,
	"_prebuilds":                    true,
	"_update-notifier-last-checked": true,
	".yarn":                         true,
	".pnpm-store":                   true,
	".next":                         true,
	".nuxt":                         true,
	"bower_components":              true,
	".vite":                         true,
	".turbo":                        true,
	".parcel-cache":                 true,
	".nx":                           true,
	".rush":                         true,
	"tnpm":                          true,
	".tnpm":                         true,
	".bun":                          true,
	".deno":                         true,

	// Python.
	"__pycache__":   true,
	".pytest_cache": true,
	".mypy_cache":   true,
	".ruff_cache":   true,
	"venv":          true,
	".venv":         true,
	"virtualenv":    true,
	".tox":          true,
	"site-packages": true,
	".eggs":         true,
	"*.egg-info":    true,
	".pyenv":        true,
	".poetry":       true,
	".pip":          true,
	".pipx":         true,

	// Ruby/Go/PHP (vendor), Java/Kotlin/Scala/Rust (target).
	"vendor":        true,
	".bundle":       true,
	"gems":          true,
	".rbenv":        true,
	"target":        true,
	".gradle":       true,
	".m2":           true,
	".ivy2":         true,
	"out":           true,
	"pkg":           true,
	"composer.phar": true,
	".composer":     true,
	".cargo":        true,

	// Build outputs.
	"build":     true,
	"dist":      true,
	".output":   true,
	"coverage":  true,
	".coverage": true,

	// IDE.
	".idea":   true,
	".vscode": true,
	".vs":     true,
	".fleet":  true,

	// Cache directories.
	".cache":                  true,
	"__MACOSX":                true,
	".DS_Store":               true,
	".Trash":                  true,
	"Caches":                  true,
	".Spotlight-V100":         true,
	".fseventsd":              true,
	".DocumentRevisions-V100": true,
	".TemporaryItems":         true,
	"$RECYCLE.BIN":            true,
	".temp":                   true,
	".tmp":                    true,
	"_temp":                   true,
	"_tmp":                    true,
	".Homebrew":               true,
	".rustup":                 true,
	".sdkman":                 true,
	".nvm":                    true,

	// macOS.
	"Application Scripts":     true,
	"Saved Application State": true,

	// iCloud.
	"Mobile Documents": true,

	// Containers.
	".docker":     true,
	".containerd": true,

	// Mobile development.
	"Pods":        true,
	"DerivedData": true,
	".build":      true,
	"xcuserdata":  true,
	"Carthage":    true,
	".dart_tool":  true,

	// Web frameworks.
	".angular":    true,
	".svelte-kit": true,
	".astro":      true,
	".solid":      true,

	// Databases.
	".mysql":    true,
	".postgres": true,
	"mongodb":   true,

	// Other.
	".terraform": true,
	".vagrant":   true,
	"tmp":        true,
	"temp":       true,
}

var skipSystemDirs = map[string]bool{
	"dev":                     true,
	"tmp":                     true,
	"private":                 true,
	"cores":                   true,
	"net":                     true,
	"home":                    true,
	"System":                  true,
	"sbin":                    true,
	"bin":                     true,
	"etc":                     true,
	"var":                     true,
	"opt":                     false,
	"usr":                     false,
	"Volumes":                 true,
	"Network":                 true,
	".vol":                    true,
	".Spotlight-V100":         true,
	".fseventsd":              true,
	".DocumentRevisions-V100": true,
	".TemporaryItems":         true,
	".MobileBackups":          true,
}

var defaultSkipDirs = map[string]bool{
	"nfs":         true,
	"PHD":         true,
	"Permissions": true,

	// Virtualization/Container mounts (NFS, network filesystems).
	"OrbStack":        true, // OrbStack NFS mounts
	"Colima":          true, // Colima VM mounts
	"VMware Fusion":   true, // VMware Fusion VMs
	"VirtualBox VMs":  true, // VirtualBox VMs
	"Rancher Desktop": true, // Rancher Desktop mounts
	".lima":           true, // Lima VM mounts
	".colima":         true, // Colima config/mounts
	".orbstack":       true, // OrbStack config/mounts
}

var skipExtensions = map[string]bool{
	".go":     true,
	".js":     true,
	".ts":     true,
	".tsx":    true,
	".jsx":    true,
	".json":   true,
	".md":     true,
	".txt":    true,
	".yml":    true,
	".yaml":   true,
	".xml":    true,
	".html":   true,
	".css":    true,
	".scss":   true,
	".sass":   true,
	".less":   true,
	".py":     true,
	".rb":     true,
	".java":   true,
	".kt":     true,
	".rs":     true,
	".swift":  true,
	".m":      true,
	".mm":     true,
	".c":      true,
	".cpp":    true,
	".h":      true,
	".hpp":    true,
	".cs":     true,
	".sql":    true,
	".db":     true,
	".lock":   true,
	".gradle": true,
	".mjs":    true,
	".cjs":    true,
	".coffee": true,
	".dart":   true,
	".svelte": true,
	".vue":    true,
	".nim":    true,
	".hx":     true,
}

// Match the shell spinner's centered 2x2 shape in lib/core/ui.sh.
var spinnerFrames = []string{"⠖", "⠲", "⠴", "⠦"}

const (
	colorPurple     = "\033[0;35m"
	colorPurpleBold = "\033[1;35m"
	colorGray       = "\033[0;2m"
	colorRed        = "\033[0;31m"
	colorYellow     = "\033[0;33m"
	colorGreen      = "\033[0;32m"
	colorBlue       = "\033[0;34m"
	colorCyan       = "\033[0;36m"
	colorReset      = "\033[0m"
	colorBold       = "\033[1m"
)

```

### Core Architecture Module: `cmd/analyze/delete.go`
```
//go:build darwin

package main

import (
	"context"
	"fmt"
	"os"
	"os/exec"
	"os/user"
	"path/filepath"
	"slices"
	"sort"
	"strings"
	"sync/atomic"
	"syscall"
	"time"

	tea "charm.land/bubbletea/v2"
	"golang.org/x/sys/unix"
)

const trashTimeout = 30 * time.Second

// trashBinary is Apple's own trash(8). It moves paths to the user Trash without
// involving Finder, which is what makes deletion work over SSH: the Finder
// AppleScript path raises a dialog on the physical machine that a remote user
// cannot answer, so the delete only ever times out (discussion #474).
//
// Invoked by absolute path rather than a PATH lookup so a "trash" shadowed
// earlier in the user's PATH can never receive a delete request. Arguments are
// always absolute paths, so no "--" separator is needed; passing one would make
// trash(8) report a missing file named "--" and exit non-zero even though it
// still trashed the real target, which would trigger a duplicate delete via the
// Finder fallback.
const trashBinary = "/usr/bin/trash"

func deletePathCmd(path string, counter *int64, audit *deleteAudit) tea.Cmd {
	return func() tea.Msg {
		audit.begin()
		count, err := trashPathWithProgress(path, counter)
		audit.record(path, err)
		audit.end()
		return deleteProgressMsg{
			done:       true,
			err:        err,
			count:      count,
			path:       path,
			logWarning: audit.warning(),
		}
	}
}

// deleteMultiplePathsCmd moves paths to Trash and aggregates results.
func deleteMultiplePathsCmd(paths []string, counter *int64, audit *deleteAudit) tea.Cmd {
	return func() tea.Msg {
		var totalCount int64
		var errors []string
		var removedPaths []string
		audit.begin()

		// Process deeper paths first to avoid parent/child conflicts.
		pathsToDelete := append([]string(nil), paths...)
		sort.Slice(pathsToDelete, func(i, j int) bool {
			return strings.Count(pathsToDelete[i], string(filepath.Separator)) > strings.Count(pathsToDelete[j], string(filepath.Separator))
		})

		for _, path := range pathsToDelete {
			count, err := trashPathWithProgress(path, counter)
			audit.record(path, err)
			totalCount += count
			if err != nil {
				if os.IsNotExist(err) {
					removedPaths = append(removedPaths, path)
					continue
				}
				errors = append(errors, err.Error())
				continue
			}
			removedPaths = append(removedPaths, path)
		}

		var resultErr error
		if len(errors) > 0 {
			resultErr = &multiDeleteError{errors: errors}
		}
		audit.end()

		return deleteProgressMsg{
			done:         true,
			err:          resultErr,
			count:        totalCount,
			path:         "",
			removedPaths: removedPaths,
			logWarning:   audit.warning(),
		}
	}
}

// multiDeleteError holds multiple deletion errors.
type multiDeleteError struct {
	errors []string
}

func (e *multiDeleteError) Error() string {
	if len(e.errors) == 1 {
		return e.errors[0]
	}
	return strings.Join(e.errors[:min(3, len(e.errors))], "; ")
}

// trashPathWithProgress moves one selected path to Trash and reports completion.
func trashPathWithProgress(root string, counter *int64) (int64, error) {
	// Verify path exists (use Lstat to handle broken symlinks).
	_, err := os.Lstat(root)
	if err != nil {
		return 0, err
	}

	// Trash moves one selected path as a unit. Recursively counting every file
	// first made large directory deletes appear hung before the move began.
	const count int64 = 1

	// Move through a headless Trash route, with Finder as the last compatibility fallback.
	if err := moveToTrash(root); err != nil {
		return 0, err
	}
	if counter != nil {
		atomic.AddInt64(counter, count)
	}

	return count, nil
}

// moveToTrash moves a file/directory to the user Trash. macOS 15+ ships
// trash(8); older supported systems use an atomic, no-overwrite move into the
// correct per-volume Trash. Finder is only the final compatibility fallback.
func moveToTrash(path string) error {
	// Validate raw input before Abs resolves ".." components away.
	if err := validateTrashTarget(path); err != nil {
		return err
	}

	absPath, err := filepath.Abs(path)
	if err != nil {
		return fmt.Errorf("failed to resolve path: %w", err)
	}

	// Validate resolved path as well (defense-in-depth).
	if err := validateTrashTarget(absPath); err != nil {
		return err
	}

	if trashErr := moveToTrashViaBinary(absPath); trashErr == nil {
		return nil
	}
	if filesystemErr := moveToTrashViaFilesystem(absPath); filesystemErr == nil {
		return nil
	}

	return moveToTrashViaFinder(absPath)
}

// moveToTrashViaBinary moves absPath to Trash using trash(8). Returns an error
// when the binary is missing so callers fall back to Finder.
func moveToTrashViaBinary(absPath string) error {
	if _, err := os.Stat(trashBinary); err != nil {
		return err
	}

	ctx, cancel := context.WithTimeout(context.Background(), trashTimeout)
	defer cancel()

	cmd := exec.CommandContext(ctx, trashBinary, absPath)
	output, err := cmd.CombinedOutput()
	if err != nil {
		if ctx.Err() == context.DeadlineExceeded {
			return fmt.Errorf("timeout moving to Trash")
		}
		return fmt.Errorf("failed to move to Trash: %s", strings.TrimSpace(string(output)))
	}

	return nil
}

// moveToTrashViaFilesystem provides a headless path for macOS versions before
// trash(8). It uses renameatx_np(RENAME_EXCL), so a concurrent name collision
// can never overwrite an existing Trash item.
func moveToTrashViaFilesystem(absPath string) error {
	trashDir, err := trashDirectoryForPath(absPath)
	if err != nil {
		return err
	}

	base := filepath.Base(absPath)
	if base == "." || base == string(filepath.Separator) || base == "" {
		return fmt.Errorf("invalid Trash item name")
	}

	stamp := time.Now().UnixNano()
	for attempt := range 100 {
		name := base
		if attempt > 0 {
			name = fmt.Sprintf("%s.%d.%d.%d", base, stamp, os.Getpid(), attempt)
		}
		dest := filepath.Join(trashDir, name)
		err = unix.RenameatxNp(unix.AT_FDCWD, absPath, unix.AT_FDCWD, dest, unix.RENAME_EXCL)
		if err == nil {
			return nil
		}
		if err != syscall.EEXIST {
			return fmt.Errorf("failed to move to Trash: %w", err)
		}
	}

	return fmt.Errorf("failed to choose unique Trash destination for %s", absPath)
}

func trashDirectoryForPath(absPath string) (string, error) {
	home, err := os.UserHomeDir()
	if err != nil {
		return "", fmt.Errorf("failed to resolve home directory: %w", err)
	}

	// A rename moves the link itself. Statfs follows its target, which may
	// be missing or on a different volume. Keep mount points on their own volume.
	info, err := os.Lstat(absPath)
	if err != nil {
		return "", fmt.Errorf("failed to inspect Trash item: %w", err)
	}
	if info.Mode()&os.ModeSymlink != 0 {
		absPath = filepath.Dir(absPath)
	}

	var pathFS, homeFS unix.Statfs_t
	if err := unix.Statfs(absPath, &pathFS); err != nil {
		return "", fmt.Errorf("failed to inspect target volume: %w", err)
	}
	if err := unix.Statfs(home, &homeFS); err != nil {
		return "", fmt.Errorf("failed to inspect home volume: %w", err)
	}

	if pathFS.Fsid == homeFS.Fsid {
		trashDir := filepath.Join(home, ".Trash")
		if err := ensureOwnedTrashDirectory(trashDir, true); err != nil {
			return "", err
		}
		return trashDir, nil
	}

	mountPoint := strings.TrimRight(string(pathFS.Mntonname[:]), "\x00")
	if mountPoint == "" {
		return "", fmt.Errorf("target volume has no mount point")
	}
	trashRoot := filepath.Join(mountPoint, ".Trashes")
	rootInfo, err := os.Lstat(trashRoot)
	if err != nil {
		return "", fmt.Errorf("volume Trash is unavailable: %w", err)
	}
	if rootInfo.Mode()&os.ModeSymlink != 0 || !rootInfo.IsDir() {
		return "", fmt.Errorf("volume Trash is not a normal directory")
	}

	trashDir := filepath.Join(trashRoot, fmt.Sprintf("%d", os.Getuid()))
	if err := ensureOwnedTrashDirectory(trashDir, true); err != nil {
		return "", err
	}
	return trashDir, nil
}

func ensureOwnedTrashDirectory(path string, create bool) error {
	info, err := os.Lstat(path)
	if os.IsNotExist(err) && create {
		if err := os.Mkdir(path, 0o700); err != nil {
			return fmt.Errorf("failed to create Trash directory: %w", err)
		}
		info, err = os.Lstat(path)
	}
	if err != nil {
		return fmt.Errorf("failed to inspect Trash directory: %w", err)
	}
	if info.Mode()&os.ModeSymlink != 0 || !info.IsDir() {
		return fmt.Errorf("trash path is not a normal directory")
	}

	stat, ok := info.Sys().(*syscall.Stat_t)
	if !ok || stat.Uid != uint32(os.Getuid()) {
		return fmt.Errorf("trash directory is not owned by the current user")
	}
	if info.Mode().Perm()&0o022 != 0 {
		return fmt.Errorf("trash directory is writable by another user")
	}
	return nil
}

// moveToTrashViaFinder remains as a last fallback for unusual volume layouts.
func moveToTrashViaFinder(absPath string) error {
	// Escape path for AppleScript (handle quotes and backslashes).
	escapedPath := strings.ReplaceAll(absPath, "\\", "\\\\")
	escapedPath = strings.ReplaceAll(escapedPath, "\"", "\\\"")

	script := fmt.Sprintf(`tell application "Finder" to delete POSIX file "%s"`, escapedPath)

	ctx, cancel := context.WithTimeout(context.Background(), trashTimeout)
	defer cancel()

	cmd := exec.CommandContext(ctx, "/usr/bin/osascript", "-e", script)
	output, err := cmd.CombinedOutput()
	if err != nil {
		if ctx.Err() == context.DeadlineExceeded {
			return fmt.Errorf("timeout moving to Trash")
		}
		return fmt.Errorf("failed to move to Trash: %s", strings.TrimSpace(string(output)))
	}

	return nil
}

func validateTrashTarget(path string) error {
	if err := validatePath(path); err != nil {
		return err
	}
	if isProtectedAnalyzeDeletePath(path) {
		return fmt.Errorf("protected path cannot be deleted: %s", path)
	}
	if resolvedPath, err := filepath.EvalSymlinks(path); err == nil && isProtectedAnalyzeDeletePath(resolvedPath) {
		return fmt.Errorf("protected path cannot be deleted: %s", path)
	}
	if isMountPointPath(path) {
		return fmt.Errorf("mount point cannot be deleted: %s", path)
	}
	return nil
}

// isMountPointPath reports whether path is itself where a volume is mounted, as
// a row of `mo analyze /Volumes` is. macOS ref
```

### Core Architecture Module: `cmd/analyze/format.go`
```
//go:build darwin

package main

import (
	"context"
	"errors"
	"fmt"
	"math"
	"os"
	"strings"
	"time"
	"unicode/utf8"

	"github.com/charmbracelet/x/ansi"

	"github.com/tw93/mole/internal/units"
)

// Left-aligned block elements filling 1/8 through 7/8 of a cell, indexed by
// eighths. Index 0 is unused: no eighths means nothing to draw.
var subCellBlocks = [8]string{"", "▏", "▎", "▍", "▌", "▋", "▊", "▉"}

func resolveDisplayHome() string {
	home, err := os.UserHomeDir()
	if err != nil {
		return ""
	}
	return strings.TrimSuffix(home, "/")
}

func displayPathWithHome(path, home string) string {
	if home == "" {
		return path
	}
	if path == home {
		return "~"
	}
	if rest, ok := strings.CutPrefix(path, home+"/"); ok {
		return "~/" + rest
	}
	return path
}

func displayPath(path string) string {
	return displayPathWithHome(path, resolveDisplayHome())
}

// truncateMiddle trims the middle, keeping head and tail.
func truncateMiddle(s string, maxWidth int) string {
	maxWidth = max(0, maxWidth)
	if !utf8.ValidString(s) {
		s = strings.ToValidUTF8(s, "\uFFFD")
	}
	width := displayWidth(s)
	if width <= maxWidth {
		return s
	}
	if maxWidth < 10 {
		out := ansi.Truncate(s, maxWidth, "")
		if displayWidth(out) > maxWidth {
			return ansi.Truncate(ansi.Strip(s), maxWidth, "")
		}
		return out
	}
	head := (maxWidth - 3) / 3
	tail := maxWidth - 3 - head
	left := ansi.Truncate(s, head, "")
	for head > 0 && displayWidth(left) > head {
		head--
		left = ansi.Truncate(s, head, "")
	}
	// TruncateLeft keeps a wide grapheme that straddles the cut, so an odd tail
	// over CJK or flags would overshoot the budget by one cell; cut once more.
	cut := width - tail
	right := ansi.TruncateLeft(s, cut, "")
	for displayWidth(right) > tail {
		cut++
		right = ansi.TruncateLeft(s, cut, "")
	}
	out := left + "..." + right
	for displayWidth(out) > maxWidth && cut < width {
		cut++
		right = ansi.TruncateLeft(s, cut, "")
		out = left + "..." + right
	}
	if displayWidth(out) > maxWidth {
		return ansi.Truncate(ansi.Strip(out), maxWidth, "")
	}
	return out
}

func formatNumber(n int64) string {
	if n < 1000 {
		return fmt.Sprintf("%d", n)
	}
	// Compare against the threshold the label rounds to, not the raw count:
	// 999,950 printed with one decimal in thousands is "1000.0k", which
	// should read as the next unit, the same way units.BytesSI steps up.
	if n < 999950 {
		return fmt.Sprintf("%.1fk", float64(n)/1000)
	}
	return fmt.Sprintf("%.1fM", float64(n)/1000000)
}

func humanizeBytes(size int64) string {
	return units.BytesSI(size)
}

func formatPercent(percent float64, known bool) string {
	const width = 6
	if !known {
		return "  --  "
	}

	label := fmt.Sprintf("%.1f%%", percent)
	if percent > 0 && percent < 0.1 {
		label = "< 0.1%"
	}
	return fmt.Sprintf("%*s", width, label)
}

func coloredProgressBar(value, maxValue int64, percent float64, width int) string {
	if width <= 0 {
		return ""
	}
	if value <= 0 || maxValue <= 0 {
		return strings.Repeat(" ", width)
	}

	var barColor string
	if percent >= 50 {
		barColor = colorRed
	} else if percent >= 20 {
		barColor = colorYellow
	} else if percent >= 5 {
		barColor = colorBlue
	} else {
		barColor = colorGreen
	}

	// Length is measured in eighths of a cell throughout, so one ruler covers
	// the whole range. Mixing shaded blocks for the remainder with width blocks
	// below one cell made a 2.3% row look lighter than a 1.3% one, because the
	// two glyph families encode magnitude differently.
	//
	// The ratio is taken in float64 rather than scaling the byte count first:
	// value * width * 8 overflows int64 at 42.7 PB and wraps negative, which
	// reaches strings.Repeat with a negative count and panics. float64 carries
	// far more precision than 192 distinct lengths need.
	eighths := max(int64(math.Round(float64(value)/float64(maxValue)*float64(width)*8)), 0)
	full := int(eighths / 8)
	remainder := int(eighths % 8)
	if full >= width {
		return barColor + strings.Repeat("█", width) + colorReset
	}

	if full == 0 && remainder == 0 {
		// Under an eighth of a cell there is no honest length left to draw, but
		// the row still holds a real value and an empty column reads as a
		// rendering fault. A gray tick holds the place without competing with
		// the bars above it, which is what the old colored sliver did: stacked
		// down a long tail it formed a bright vertical rule over the least
		// significant rows.
		return colorGray + subCellBlocks[1] + strings.Repeat(" ", width-1) + colorReset
	}

	var bar strings.Builder
	bar.WriteString(barColor)
	bar.WriteString(strings.Repeat("█", full))
	drawn := full
	if remainder > 0 {
		bar.WriteString(subCellBlocks[remainder])
		drawn++
	}
	bar.WriteString(strings.Repeat(" ", width-drawn))
	bar.WriteString(colorReset)
	return bar.String()
}

// Width and truncation share the terminal library's grapheme rules, including
// combining accents, halfwidth kana, CJK punctuation and joined emoji.
func displayWidth(s string) int { return ansi.StringWidth(s) }

// Shrink the bar before the name column when a terminal is narrower than the
// full 24-cell bar layout, keeping 80-column terminals aligned without clipping
// size units while preserving the 24-cell bar on wider terminals.
func calculateBarWidth(termWidth int) int {
	if termWidth <= 0 {
		termWidth = 85
	}
	return min(barWidth, max(0, termWidth-61))
}

// calculateNameWidth computes name column width from terminal width.
func calculateNameWidth(termWidth int) int {
	if termWidth <= 0 {
		termWidth = 85
	}
	const fixedWithoutBar = 37
	return min(60, max(1, termWidth-fixedWithoutBar-calculateBarWidth(termWidth)))
}

func padName(name string, targetWidth int) string {
	currentWidth := displayWidth(name)
	if currentWidth >= targetWidth {
		return name
	}
	return name + strings.Repeat(" ", targetWidth-currentWidth)
}

// formatUnusedTime formats time since last access.
func formatUnusedTime(lastAccess time.Time) string {
	if lastAccess.IsZero() {
		return ""
	}

	duration := time.Since(lastAccess)
	days := int(duration.Hours() / 24)

	if days < 90 {
		return ""
	}

	months := days / 30
	years := days / 365

	if years >= 2 {
		return fmt.Sprintf(">%dyr", years)
	} else if years >= 1 {
		return ">1yr"
	} else if months >= 3 {
		return fmt.Sprintf(">%dmo", months)
	}

	return ""
}

func measurementErrorReason(err error) string {
	switch {
	case errors.Is(err, context.DeadlineExceeded):
		return "timed out"
	case errors.Is(err, context.Canceled):
		return "cancelled"
	case isPermissionFailure(err):
		return "access denied"
	}
	var duFailure *duError
	if errors.As(err, &duFailure) && duFailure.reason != "" {
		return duFailure.reason
	}
	if pathFailure, ok := errors.AsType[*os.PathError](err); ok {
		return pathFailure.Err.Error()
	}
	return "read error"
}

// Partial sizes are measured bytes, so '+' marks that additional bytes may be
// missing. An unavailable measurement must never look like a measured zero.
func measuredSizeLabel(size int64, state scanState) string {
	if state == scanUnavailable || (state == scanPartial && size == 0) {
		return "unknown"
	}
	label := humanizeBytes(size)
	if state == scanPartial {
		label += "+"
	}
	return label
}

// sizeColumn fills the 10-column size field with the partial marker in its
// own last column, so units line up whether or not a row is partial.
func sizeColumn(label string) string {
	if trimmed, partial := strings.CutSuffix(label, "+"); partial {
		return fmt.Sprintf("%9s+", trimmed)
	}
	return fmt.Sprintf("%9s ", label)
}

func scanSummary(size int64, state scanState) string {
	if state != scanComplete {
		return "Partial scan · " + measuredSizeLabel(size, state)
	}
	return "Scanned " + humanizeBytes(size)
}

```

### Core Architecture Module: `cmd/analyze/heap.go`
```
//go:build darwin

package main

// entryHeap is a min-heap of dirEntry used to keep Top N largest entries.
type entryHeap []dirEntry

// sizePathBefore is the ordering shared by selection and rendering.
func sizePathBefore(size int64, path string, otherSize int64, otherPath string) bool {
	if size != otherSize {
		return size > otherSize
	}
	return path < otherPath
}

func (h entryHeap) Len() int { return len(h) }

// The heap evicts its smallest item first. Equal sizes fall back to the path
// (the later path goes first), so the surviving rows and their pop order do
// not depend on which worker finished first.
func (h entryHeap) Less(i, j int) bool {
	return sizePathBefore(h[j].Size, h[j].Path, h[i].Size, h[i].Path)
}
func (h entryHeap) Swap(i, j int) { h[i], h[j] = h[j], h[i] }

func (h *entryHeap) Push(x any) {
	*h = append(*h, x.(dirEntry))
}

func (h *entryHeap) Pop() any {
	old := *h
	n := len(old)
	x := old[n-1]
	*h = old[0 : n-1]
	return x
}

// largeFileHeap is a min-heap for fileEntry.
type largeFileHeap []fileEntry

func (h largeFileHeap) Len() int { return len(h) }
func (h largeFileHeap) Less(i, j int) bool {
	return sizePathBefore(h[j].Size, h[j].Path, h[i].Size, h[i].Path)
}
func (h largeFileHeap) Swap(i, j int) { h[i], h[j] = h[j], h[i] }

func (h *largeFileHeap) Push(x any) {
	*h = append(*h, x.(fileEntry))
}

func (h *largeFileHeap) Pop() any {
	old := *h
	n := len(old)
	x := old[n-1]
	*h = old[0 : n-1]
	return x
}

```

### Core Architecture Module: `cmd/analyze/insights.go`
```
//go:build darwin

package main

import (
	"context"
	"errors"
	"os"
	"path/filepath"
	"strings"
	"sync"
	"syscall"
	"time"
)

// createInsightEntries returns the list of hidden-space insight entries
// to show in the overview screen alongside the standard directory entries.
func createInsightEntries() []dirEntry {
	home := os.Getenv("HOME")
	if home == "" {
		return nil
	}

	var entries []dirEntry

	// iOS Backups: ~/Library/Application Support/MobileSync/Backup
	backupPath := filepath.Join(home, "Library", "Application Support", "MobileSync", "Backup")
	if info, err := os.Stat(backupPath); err == nil && info.IsDir() {
		entries = append(entries, dirEntry{
			Name:  "iOS Backups",
			Path:  backupPath,
			IsDir: true,
			Size:  -1,
		})
	}

	// Old Downloads: ~/Downloads (files older than 90 days)
	downloadsPath := filepath.Join(home, "Downloads")
	if info, err := os.Stat(downloadsPath); err == nil && info.IsDir() {
		entries = append(entries, dirEntry{
			Name:  "Old Downloads (90d+)",
			Path:  downloadsPath,
			IsDir: true,
			Size:  -1,
		})
	}

	// Cleanable paths: things mo clean can remove or the user can safely delete.
	// System Caches (~Library/Caches) is intentionally omitted here because the
	// specific cache subdirectories below are already its children; listing both
	// would double-count the same bytes.
	cleanablePaths := []struct {
		name string
		path string
	}{
		// Universal (everyone has these)
		{"System Logs", filepath.Join(home, "Library", "Logs")},
		{"Homebrew Cache", filepath.Join(home, "Library", "Caches", "Homebrew")},

		// Developer-specific (only shown if path exists)
		{"Xcode DerivedData", filepath.Join(home, "Library", "Developer", "Xcode", "DerivedData")},
		{"Xcode Simulators", filepath.Join(home, "Library", "Developer", "CoreSimulator", "Devices")},
		{"Xcode Archives", filepath.Join(home, "Library", "Developer", "Xcode", "Archives")},
		{"Spotify Cache", filepath.Join(home, "Library", "Application Support", "Spotify", "PersistentCache")},
		{"JetBrains Cache", filepath.Join(home, "Library", "Caches", "JetBrains")},
		{"Docker Data", filepath.Join(home, "Library", "Containers", "com.docker.docker", "Data")},
		{"pip Cache", filepath.Join(home, "Library", "Caches", "pip")},
		{"uv Cache", filepath.Join(home, ".cache", "uv")},
		{"Gradle Cache", filepath.Join(home, ".gradle", "caches")},
		{"CocoaPods Cache", filepath.Join(home, "Library", "Caches", "CocoaPods")},
	}
	if matches, err := filepath.Glob(filepath.Join(home, "Library", "Group Containers", "*dev.orbstack", "data")); err == nil {
		for _, match := range matches {
			if info, statErr := os.Stat(match); statErr == nil && info.IsDir() {
				cleanablePaths = append(cleanablePaths, struct {
					name string
					path string
				}{"OrbStack Data", match})
				break
			}
		}
	}
	for _, c := range cleanablePaths {
		if info, err := os.Stat(c.path); err == nil && info.IsDir() {
			entries = append(entries, dirEntry{
				Name:  c.name,
				Path:  c.path,
				IsDir: true,
				Size:  -1,
			})
		}
	}

	return entries
}

// measureInsightSize measures the size of a path.
// Old Downloads is treated specially: only files older than 90 days are counted.
func measureInsightSize(ctx context.Context, path string) (int64, error) {
	return measureInsightSizeWithPublication(ctx, path, nil)
}

func measureInsightSizeWithPublication(ctx context.Context, path string, publication *scanPublication) (int64, error) {
	if isOldDownloadsOverviewPath(path) {
		return measureOldDownloads(ctx, path, 90)
	}

	return measureOverviewSizeWithPublication(ctx, path, publication)
}

func isOldDownloadsOverviewPath(path string) bool {
	if path == "" {
		return false
	}
	home := os.Getenv("HOME")
	return home != "" && filepath.Clean(path) == filepath.Join(filepath.Clean(home), "Downloads")
}

// measureOldDownloads calculates total size of files in a directory
// that haven't been modified in the given number of days.
func measureOldDownloads(ctx context.Context, dir string, daysOld int) (int64, error) {
	ctx, cancel := context.WithTimeout(ctx, overviewDuTimeout)
	defer cancel()
	var failures scanFailures
	cutoff := time.Now().AddDate(0, 0, -daysOld)
	var total int64
	var seen sync.Map
	var oldDirs []string

	entries, err := os.ReadDir(dir)
	if err != nil {
		return 0, err
	}
	rootDevice := scanDeviceOf(dir)

	for _, entry := range entries {
		if ctx.Err() != nil {
			failures.record(ctx.Err())
			break
		}
		// Skip hidden files.
		if strings.HasPrefix(entry.Name(), ".") {
			continue
		}

		info, err := entry.Info()
		if err != nil {
			failures.record(err)
			continue
		}

		if info.ModTime().Before(cutoff) {
			fullPath := filepath.Join(dir, entry.Name())
			if entry.IsDir() {
				// du -x on a mount point measures the mounted volume, which
				// is not part of Downloads.
				if rootDevice.isOtherDevice(fullPath, info) {
					continue
				}
				oldDirs = append(oldDirs, fullPath)
			} else {
				// Count each visible aged loose hardlink and APFS clone once.
				size, _ := countableFileSize(fullPath, info, &seen)
				total += size
			}
		}
	}

	if len(oldDirs) > 0 && ctx.Err() == nil {
		// Batch aged directories into one du -c invocation to avoid spawning a
		// subprocess per folder and to deduplicate hardlinks across folders.
		size, err := getDirectoriesSizeFromDu(ctx, dir, oldDirs, overviewDuTimeout)
		if err != nil && errors.Is(err, syscall.E2BIG) && ctx.Err() == nil {
			for _, oldDir := range oldDirs {
				if ctx.Err() != nil {
					failures.record(ctx.Err())
					break
				}
				dirSize, dirErr := getDirectoryLogicalSizeWithExclude(ctx, oldDir, "", nil)
				failures.record(dirErr)
				total += dirSize
			}
		} else {
			failures.record(err)
			total += size
		}
	}

	return total, failures.err()
}

```

### Core Architecture Module: `cmd/analyze/json.go`
```
//go:build darwin

package main

import (
	"context"
	"encoding/json"
	"errors"
	"fmt"
	"io"
	"os"
	"path/filepath"
	"sync"
	"sync/atomic"
	"time"
)

type jsonOutput struct {
	ScanStatus scanState       `json:"scan_status"`
	Path       string          `json:"path"`
	Overview   bool            `json:"overview"`
	Entries    []jsonEntry     `json:"entries"`
	LargeFiles []jsonFileEntry `json:"large_files,omitempty"`
	TotalSize  int64           `json:"total_size"`
	TotalFiles int64           `json:"total_files,omitempty"`
	DurationMs int64           `json:"duration_ms"`
}

type jsonEntry struct {
	ScanStatus scanState `json:"scan_status"`
	Name       string    `json:"name"`
	Path       string    `json:"path"`
	Size       int64     `json:"size"`
	IsDir      bool      `json:"is_dir"`
	Insight    bool      `json:"insight,omitempty"`
	Cleanable  bool      `json:"cleanable,omitempty"`
	LastAccess string    `json:"last_access,omitempty"`
}

type jsonFileEntry struct {
	Name string `json:"name"`
	Path string `json:"path"`
	Size int64  `json:"size"`
}

// jsonErrorOutput is the JSONL line for a target that could not be scanned in
// a multi-path run, so one bad path does not hide the paths after it.
type jsonErrorOutput struct {
	Path  string `json:"path"`
	Error string `json:"error"`
}

// errJSONTargetsFailed reports that a multi-path run already wrote an error
// line for each failed target; runJSONMode exits 1 without repeating them.
var errJSONTargetsFailed = errors.New("one or more paths failed to scan")

func runJSONMode(targets []string, isOverview bool) {
	if err := writeJSONResults(os.Stdout, targets, isOverview); err != nil {
		if !errors.Is(err, errJSONTargetsFailed) {
			fmt.Fprintln(os.Stderr, err)
		}
		os.Exit(1)
	}
}

func writeJSONResults(w io.Writer, targets []string, isOverview bool) error {
	encoder := json.NewEncoder(w)
	multi := len(targets) > 1
	if !multi {
		encoder.SetIndent("", "  ")
	}
	failed := false
	for _, target := range targets {
		var record any
		result, err := performScanForJSONE(target, isOverview)
		switch {
		case err == nil:
			record = result
		case multi:
			failed = true
			record = jsonErrorOutput{Path: target, Error: err.Error()}
		default:
			return fmt.Errorf("failed to scan directory: %w", err)
		}
		if err := encoder.Encode(record); err != nil {
			return fmt.Errorf("failed to encode JSON: %w", err)
		}
	}
	if failed {
		return errJSONTargetsFailed
	}
	return nil
}

func performScanForJSON(path string, isOverview bool) jsonOutput {
	result, err := performScanForJSONE(path, isOverview)
	if err != nil {
		fmt.Fprintf(os.Stderr, "failed to scan directory: %v\n", err)
		os.Exit(1)
	}
	return result
}

func performScanForJSONE(path string, isOverview bool) (jsonOutput, error) {
	start := time.Now()
	var result jsonOutput
	if isOverview {
		result = performOverviewScanForJSON(path)
	} else {
		var err error
		result, err = performDirectoryScanForJSONE(path)
		if err != nil {
			return jsonOutput{}, err
		}
	}
	result.DurationMs = time.Since(start).Milliseconds()
	return result, nil
}

func performDirectoryScanForJSON(path string) jsonOutput {
	result, err := performDirectoryScanForJSONE(path)
	if err != nil {
		fmt.Fprintf(os.Stderr, "failed to scan directory: %v\n", err)
		os.Exit(1)
	}
	return result
}

func performDirectoryScanForJSONE(path string) (jsonOutput, error) {
	var filesScanned, dirsScanned, bytesScanned int64
	currentPath := &atomic.Value{}
	currentPath.Store("")

	result, err := scanPathConcurrentAllEntries(context.Background(), path, &filesScanned, &dirsScanned, &bytesScanned, currentPath)
	if err != nil {
		return jsonOutput{}, err
	}

	return jsonOutput{
		Path:       path,
		ScanStatus: result.State,
		Overview:   false,
		Entries:    jsonEntriesFromDirEntries(result.Entries, false, nil),
		LargeFiles: jsonFileEntriesFromFileEntries(result.LargeFiles),
		TotalSize:  result.TotalSize,
		TotalFiles: result.TotalFiles,
	}, nil
}

func performOverviewScanForJSON(path string) jsonOutput {
	insightEntries := createInsightEntries()
	overviewEntries := createOverviewEntriesWithInsights(insightEntries)
	return performOverviewScanForJSONWithEntries(path, insightEntries, overviewEntries)
}

func performOverviewScanForJSONWithEntries(path string, insightEntries, overviewEntries []dirEntry) jsonOutput {
	insightPaths := make(map[string]bool, len(insightEntries))
	for _, insight := range insightEntries {
		insightPaths[insight.Path] = true
	}

	entries := make([]dirEntry, 0, len(overviewEntries))
	for _, entry := range measureOverviewEntriesForJSON(overviewEntries, insightPaths) {
		// Match the TUI: omit scanned insight/tool entries that ended up empty.
		if entry.Size == 0 && entry.State == scanComplete {
			continue
		}
		entries = append(entries, entry)
	}

	sortDirEntriesBySize(entries)

	return jsonOutput{
		Path:       path,
		ScanStatus: entryScanState(entries),
		Overview:   true,
		Entries:    jsonEntriesFromDirEntries(entries, true, insightPaths),
		TotalSize:  overviewTotalSize(entries),
	}
}

// The overview keeps every measured row, but a parent already accounts for
// its children. Home's measurement explicitly excludes Library.
func overviewTotalSize(entries []dirEntry) int64 {
	home := os.Getenv("HOME")
	cleanHome := ""
	library := ""
	if home != "" {
		cleanHome = filepath.Clean(home)
		library = filepath.Join(cleanHome, "Library")
	}
	var total int64
	for _, entry := range entries {
		covered := false
		for _, parent := range entries {
			if parent.Size <= 0 || parent.Path == entry.Path || !pathIsWithin(entry.Path, parent.Path) {
				continue
			}
			if cleanHome != "" && filepath.Clean(parent.Path) == cleanHome && pathIsWithin(entry.Path, library) {
				continue
			}
			covered = true
			break
		}
		if !covered {
			total += max(entry.Size, 0)
		}
	}
	return total
}

func measureOverviewEntriesForJSON(overviewEntries []dirEntry, insightPaths map[string]bool) []dirEntry {
	if len(overviewEntries) == 0 {
		return nil
	}

	type measurement struct {
		index int
		entry dirEntry
	}

	measured := make([]dirEntry, len(overviewEntries))
	sem := make(chan struct{}, maxConcurrentOverview)
	results := make(chan measurement, len(overviewEntries))

	var wg sync.WaitGroup
	for index, item := range overviewEntries {
		wg.Go(func() {
			sem <- struct{}{}
			defer func() { <-sem }()

			var (
				size int64
				err  error
			)

			if cached, state, cacheErr := loadOverviewCachedMeasurement(item.Path); cacheErr == nil && cached > 0 {
				size, item.State = cached, state
			} else {
				ctx, cancel := context.WithTimeout(context.Background(), duTimeout)
				defer cancel()
				if insightPaths[item.Path] {
					size, err = measureInsightSize(ctx, item.Path)
				} else {
					size, err = measureOverviewSize(ctx, item.Path)
				}
				item.State = measurementState(size, err)
			}

			item.Size = size
			results <- measurement{index: index, entry: item}
		})
	}

	wg.Wait()
	close(results)

	for result := range results {
		measured[result.index] = result.entry
	}
	return measured
}

func jsonEntriesFromDirEntries(entries []dirEntry, isOverview bool, insightPaths map[string]bool) []jsonEntry {
	output := make([]jsonEntry, 0, len(entries))
	for _, entry := range entries {
		item := jsonEntry{
			Name:       entry.Name,
			ScanStatus: entry.State,
			Path:       entry.Path,
			Size:       entry.Size,
			IsDir:      entry.IsDir,
			Cleanable:  entry.IsDir && isCleanableDir(entry.Path),
		}

		if isOverview {
			item.Insight = insightPaths[entry.Path]
		}

		if !entry.LastAccess.IsZero() {
			item.LastAccess = entry.LastAccess.UTC().Format(time.RFC3339)
		}

		output = append(output, item)
	}
	return output
}

func jsonFileEntriesFromFileEntries(files []fileEntry) []jsonFileEntry {
	output := make([]jsonFileEntry, 0, len(files))
	for _, f := range files {
		output = append(output, jsonFileEntry(f))
	}
	return output
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #2751** (2026-12-27): **macOS 15.8.5 更新后 M2 Pro 电池充电保护不可用，重装助手提示异常**
  *Symptoms*: ### Mole Mac app version  1.26.2 (450)  ### macOS version  15.8.5 (Sequoia)  ### Mac model  Mac14,10 (Apple M2 Pro)  ### Affected area  Other  ### What happened?  MacBook Pro（Apple M2 Pro，Mac14,10）更新到 macOS Sequoia 15.8.5 后，Mole 1.26.2（450）的“电池充电保护”选项不再显示开关，而显示“当前系统没有开放 Mole 可用的充电控制接口”。固件版本为 mBoot-20457.61.4。  已尝试在“风扇与充电助手 → 管理”中重新安装，界面曾提示“失败：没有获得管理员权限”。系统日志显示后续管理员授权实际成功，后台助手正常运行并能与 Mole 通信，签名验证通过；但重启 Mac、重新打开 Mole 后仍然无法控制充电。重启后应用的 SMC 检测日志明确显示 CHTE、CH0B、CH0C、BCLM 均不可读。  注意到 #1569 中已确认 Sequoia 15.8 固件导致部分机型充电接口不可用。这里补充 M2 Pro + 15.8.5 + 1.26.2 的复现数据，同时希望确认“重装助手失败/没有管理员权限”是否是独立的提示问题，或只是接口不可用所致。  ### Steps to reproduce  1. 在 M2 Pro MacBook Pro 上更新至 macOS 15.8.5（当前固件 mBoot-20457.61.4）。 2. 打开 Mole 1.26.2（450）→ 设置 → 工具 → 电池充电保护，看到“当前系统没有开放 Mole 可用的充电控制接口”。 3. 打开风扇与充电助手 → 管理 → 重新安装，按系统要求进行管理员授权。 4. 重新打开 Mole；重启 Mac 后再次检查，问题依旧，电池充电保护不可用。  ### Expected behavior  如果新固件仍有可用的充电控制接口，希望 Mole 能识别并恢复充电限制。若 Apple 固件已彻底移除相关接口，希望界面明确说明是固件兼容性限制（并在适用情况下提示 macOS 26.4+ 的系统原生充电上限），同时区分助手安装/授权错误与充电接口不可用，避免误导用户反复重装。谢谢！  ### Screenshots or safe logs  重启后 Mole 的 battery-care 日志，仅保留与问题相关、已脱敏的接口检测结果：  ```text availability mode=unsupported smc=open CHTE=unreadable,kernel:0x00000000,result:132,reply:80,size:0 CH0B=unreadable,kernel:0x00000000,result:132,reply:80,size:0 CH0C=unreadable,kernel:0x00000000,result:132,reply:80,size:0 BCLM=unreadable,kernel:0x00000000,result:132,reply:80,size:0 quit-restore-sync result=writeFailed("battery charge limit unsupported") ```  系统日志另确认管理员授权成功、后台助手处于运行状态，旧、新助手签名均有效。未附完整

- **Issue #2736** (2026-12-26): **[Mac App Bug]**
  *Symptoms*: ### Mole Mac app version  1.26.1 (449)  ### macOS version  27.3.1  ### Mac model  Mac17,3 (Apple M5)  ### Affected area  Other  ### What happened?  在Mac右上角状态栏中右键图标打开“设置”时闪退  ### Steps to reproduce  1. 打开mole 2. 右键右上角状态栏mole图标 3. 点击“设置” 4. 触发闪退  ### Expected behavior  修复闪退  ### Screenshots or safe logs  _No response_  ### Before submitting  - [x] I updated to the latest stable Mole Mac app, reopened it, and reproduced this problem (or this report explains why I cannot update). - [x] I did not include license keys, order numbers, or private data.
  **Post-Mortem & Fix Analysis**:
  > @hoshinora22 感谢反馈，这是 1.26.1 状态栏右键菜单的崩溃问题，已在 1.26.2 修复发布，请通过应用内检查更新或前往 mole.fit 升级到 1.26.2，如升级后仍有问题欢迎随时重新打开。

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

### Incident Patch 1: `80601cc2` (2026-12-30)
**Commit Message**: fix(purge): offer untouched node_modules installed by pnpm (#2828)

Exempt pnpm's post-record install files (.pnpm/lock.yaml, .pnpm-workspace-state-v1.json, and executable .bin shims) from the newer-than-marker check so untouched pnpm node_modules can be purged. Fixes #2827.

**File**: `.claude/rules/purge-installer.md` (modified, +1/-1)
```diff
@@ -25,7 +25,7 @@ paths:
   - **An artifact a user LaunchAgent references is protected (#2133).** `purge_artifact_launch_agent_protected` reads `~/Library/LaunchAgents` once into a snapshot of `Program`, `ProgramArguments`, `WorkingDirectory` and path variables; an unreadable folder or a timed-out plist answers unknown. Discovery pins one snapshot per filter pass. The review recheck, the delete loop and the final guard reuse the snapshot until one bounded `stat` fingerprint (`run_with_timeout`) over the folder and its plists (device, inode, path, nanosecond mtime, ctime `%Fc`, size; `stat -L` for existing plists and `stat` prefixed `L:` for dangling symlinks so one broken link does not defeat caching) differs, so a plist written or chmodded between review and removal is still seen and a stalled symlink target fails closed (status 2); rereading every plist once a second made each selected folder pay about 1 s per check on a Mac with 60 agents. Locked by `purge discovery scans LaunchAgent plists once per filter pass`, `purge removal checks reread LaunchAgent plists only after the folder changes`, `LaunchAgent fingerprint tracks chmod changes and tolerates dangling plist symlinks` and `purge fails closed when LaunchAgents directory is unreadable` in `tests/purge_guards.bats`.
   - A SwiftPM scratch root is `.build`, or a `--scratch-path` directory whose regular `CACHEDIR.TAG` names Swift Package Manager and whose name is no other purge target. Once it holds dependencies (non-empty `checkouts/` or `repositories/`), offering it whole trips the nested-repository guard and would force a network re-clone, so discovery offers its compiler and index outputs instead (`MOLE_SWIFTPM_BUILD_OUTPUT_DIRS`), one level further for an `index-build` that resolved its own dependencies, and leaves `checkouts/`, `repositories/`, `artifacts/`, `workspace-state.json` and other siblings alone. A file named `workspace-state.json` alone proves nothing, and a root with no dependencies stays one candidate. A whitelist entry on the scratch root also keeps its outputs: whitelist entries protect what they match and everything below it (#2307, `.claude/rules/clean.md` Whitelist), and the scratch root is still asked explicitly for the decomposed outputs. Each output passes authored-content checks plus project and `--scratch-path` process probes at discovery and at the final sink. Locked by `purge decomposes SwiftPM scratch roots with package checkouts into compiler output subdirs`, `purge never decomposes a non-SwiftPM target holding a workspace-state.json`, `purge keeps a dependency-free SwiftPM root as one candidate`, `purge decomposes an index-build holding its own checkouts`, `a whitelisted SwiftPM scratch root keeps its decomposed outputs` and `purge protects SwiftPM compiler output subdirs while project or scratch-path processes run` in `tests/purge_guards.bats`.
   - **Lake package builds are reached below the depth limit.** Lake (Lean 4) clones each dependency into `<workspace>/.lake/packages/<name>`, a Git checkout, and builds it into that package's own `.lake/build`; Mathlib's is about 7 GB. Those folders sit three levels below the workspace's `.lake/build`, so from a root like `~/git-repos` the six-level walk offered a TauCeti checkout's 0.2 GB build and never its 7.6 GB of package builds (2026-12-02). When discovery emits a workspace's `.lake/build`, `lake_package_build_dirs` reads `lake-manifest.json` with `/usr/bin/plutil` under the scan deadline (checking `packagesDir == .lake/packages`, verifying `packages` is an array via `-extract packages raw -expect array`, rejecting package names with control characters, and extracting `packages.<i>.name` one index at a time, never the top-level workspace `name`) and lists each `.lake/packages/<name>/.lake/build` when `lakefile.lean` or `lakefile.toml` sits beside it. A manifest read that times out partway lists none of the builds, not the names read so far. Symlinked folders, the checkouts, `.lake` itself and `.lake/config` are never offered, and a workspace under a cloud-synced root lists nothing, because the walk's online-only prune never looked below its depth there. A package build the walk also reaches is emitted once (`_purge_lake_emit_once`). Each passes the same protection, activity and final-sink checks as any other candidate, and `lake exe cache get` or `lake build` restores it. Never convert the whole `packages` array: real manifests (Mathlib's among them) hold `"subDir": null`, plutil refuses to turn an array holding null into a property list, so a null-free fixture passes while a real workspace lists nothing. Locked by `purge offers the Lake package builds its manifest names below the depth limit, once each` in `tests/purge_guards.bats`.
-  - `node_modules` also requires a readable project manifest, lockfile, and matching npm/pnpm/Yarn install record. Package files newer than that record remain protected, excluding the tool caches at the top of `node_modules`: the disposable
```

**File**: `docs/incidents.md` (modified, +1/-0)
```diff
@@ -354,3 +354,4 @@ when it was confirmed by reading the history, otherwise `unknown`.
 | I-319 | 2026-12-30 | A protected product's folder under Library was not recognized when spelled with capitals, as `Backblaze` is | unknown | 4c97f323 | unit | `should_protect_path keeps a protected product's folders as the product spells them` |
 | I-320 | 2026-12-30 | `mo clean` read a running app as closed when its process line named neither the vendor nor the bundle id, and cleaned the cache it was using | unknown | db81222a | unit | `cache owner probe finds a running app by its bundle id when the line names no vendor` |
 | I-321 | 2026-12-30 | A cache or a download in progress reached through a linked folder was not seen as in use | unknown | db81222a | review | `a linked parent folder cannot hide a live cache or a transfer in progress`, `the clean preview leaves out what a linked parent folder keeps in the real run` |
+| I-322 | 2026-12-30 | pnpm finished an install by writing `.pnpm/lock.yaml`, `.bin` shims and `.pnpm-workspace-state-v1.json` after `.modules.yaml`, so `mo purge` took every pnpm `node_modules` for hand-edited and never offered it (#2827) | unknown | b98ab9fe | review | `purge node_modules ignores the files pnpm writes after its install record` |
```

**File**: `lib/clean/project.sh` (modified, +32/-15)
```diff
@@ -552,6 +552,33 @@ _purge_node_modules_marker() {
     return 1
 }
 
+# Sets _PURGE_NOT_EDIT_EXPR: find tests that leave out files nobody edited when
+# looking in node_modules $1 for files newer than its install record $2. Those
+# are Finder view metadata and the tool caches kept at the top of node_modules:
+# .cache, Vite's cacheDir .vite (vitest keeps its results there), Vite's bundled
+# configs in .vite-temp, and vitest's module cache .vitest-cache. Running the
+# tests once must not keep the folder. pnpm also writes after its own record:
+# its current lockfile, the workspace state and the executable shims directly in
+# .bin, which are regular files where npm makes links (#2827).
+_purge_not_edit_expression() {
+    local find_path="$1" marker="$2"
+    find_path="${find_path//\\/\\\\}"
+    find_path="${find_path//\*/\\*}"
+    find_path="${find_path//\?/\\?}"
+    find_path="${find_path//\[/\\[}"
+    _PURGE_NOT_EDIT_EXPR=(
+        ! -name '.DS_Store'
+        ! -path "$find_path/.cache/*" ! -path "$find_path/.vite/*"
+        ! -path "$find_path/.vite-temp/*" ! -path "$find_path/.vitest-cache/*"
+    )
+    [[ "${marker##*/}" == ".modules.yaml" ]] || return 0
+    _PURGE_NOT_EDIT_EXPR+=(
+        ! -path "$find_path/.pnpm/lock.yaml"
+        ! -path "$find_path/.pnpm-workspace-state-v1.json"
+        ! \( -perm -u+x -path "$find_path/.bin/*" ! -path "$find_path/.bin/*/*" \)
+    )
+}
+
 purge_artifact_has_authored_content() {
     local path="${1%/}"
     local deadline="${2:-}"
@@ -590,16 +617,10 @@ purge_artifact_has_authored_content() {
         # Avoid -prune on the four disposable tool caches so nested .git
         # directories or keypairs inside them are still caught, while excluding
         # files under those caches from the -newer predicate.
-        local find_path="$path"
-        find_path="${find_path//\\/\\\\}"
-        find_path="${find_path//\*/\\*}"
-        find_path="${find_path//\?/\\?}"
-        find_path="${find_path//\[/\\[}"
+        _purge_not_edit_expression "$path" "$node_marker"
         evidence=$(run_with_timeout "$probe_timeout" /usr/bin/find "$path" \
             "${authored[@]}" -print -quit -o \
-            -type f ! -name '.DS_Store' -newer "$node_marker" \
-            ! -path "$find_path/.cache/*" ! -path "$find_path/.vite/*" \
-            ! -path "$find_path/.vite-temp/*" ! -path "$find_path/.vitest-cache/*" \
+            -type f -newer "$node_marker" "${_PURGE_NOT_EDIT_EXPR[@]}" \
             -print -quit 2> /dev/null) || probe_rc=$?
     else
         evidence=$(run_with_timeout "$probe_timeout" /usr/bin/find "$path" \
@@ -922,14 +943,10 @@ purge_node_modules_is_protected() {
     fi
     if [[ "${_PURGE_NODE_MODULES_NEWER_CLEAN:-}" != "$path" ]]; then
         probe_timeout=$(_mole_timeout_with_deadline "$MOLE_TIMEOUT_HINT_SCAN_SEC" "$deadline") || return 2
-        # Finder view metadata and the tool caches kept at the top of node_modules
-        # are not package edits: .cache, Vite's cacheDir .vite (vitest keeps its
-        # results there), Vite's bundled configs in .vite-temp, and vitest's module
-        # cache .vitest-cache. Running the tests once must not keep the folder.
+        _purge_not_edit_expression "$path" "$marker"
         evidence=$(run_with_timeout "$probe_timeout" /usr/bin/find "$path" \
-            -type d \( -path "$path/.cache" -o -path "$path/.vite" -o -path "$path/.vite-temp" \
-            -o -path "$path/.vitest-cache" \) -prune -o -type f ! -name '.DS_Store' \
-            -newer "$marker" -print -quit 2> /dev/null) || rc=$?
+            -type f -newer "$marker" "${_PURGE_NOT_EDIT_EXPR[@]}" \
+            -print -quit 2> /dev/null) || rc=$?
         [[ $rc -le 128 ]] || return "$rc"
         [[ $rc -eq 0 ]] || return 2
         [[ -z "$evidence" ]] || return 0
```

**File**: `tests/purge.bats` (modified, +66/-0)
```diff
@@ -223,6 +223,72 @@ EOF
     [[ "$output" == $'baseline=1\nvite-caches=1\nnested-vite-dir=0\nlook-alike-name=0\npackage-edit=0' ]] || { echo "$output"; return 1; }
 }
 
+@test "purge node_modules ignores the files pnpm writes after its install record" {
+    run env HOME="$HOME" PROJECT_ROOT="$PROJECT_ROOT" /bin/bash --noprofile --norc <<'EOF'
+set -euo pipefail
+source "$PROJECT_ROOT/lib/clean/project.sh"
+purge_artifact_in_use() { return 1; }
+purge_node_project_running() { return 1; }
+
+# Runs the full guard, then the node_modules check on its own walk.
+report_protection() {
+    local full=0 alone=0
+    is_protected_purge_artifact "$artifact" || full=$?
+    _PURGE_NODE_MODULES_NEWER_CLEAN=""
+    _PURGE_NODE_MODULES_NEWER_DIRTY=""
+    purge_node_modules_is_protected "$artifact" || alone=$?
+    printf '%s=%s,%s\n' "$1" "$full" "$alone"
+}
+install_project() {
+    artifact="$1/node_modules"
+    package="$artifact/.pnpm/example@1.0.0/node_modules/example"
+    mkdir -p "$package" "$artifact/.bin"
+    touch "$1/package.json" "$1/$2"
+    touch -t 202001010000 "$package/index.js"
+    touch -t 202001020000 "$artifact/$3"
+}
+after_record() { mkdir -p "$(dirname "$1")" && touch -t 202001020001 "$1"; }
+shim() { after_record "$1" && chmod +x "$1"; }
+
+# Brackets are glob characters to find -path.
+install_project "$HOME/www/pnpm[1]" pnpm-lock.yaml .modules.yaml
+# pnpm 9 writes the first two, pnpm 10 all three, pnpm 12 the first and last.
+after_record "$artifact/.pnpm/lock.yaml"
+shim "$artifact/.bin/example"
+after_record "$artifact/.pnpm-workspace-state-v1.json"
+report_protection install
+for edit in "$package/index.js" "$artifact/.pnpm/lock.yaml.bak" "$artifact/.bin/store/example/index.js" \
+    "$artifact/example/.bin/example" "$artifact/example/.pnpm-workspace-state-v1.json"; do
+    shim "$edit"
+    report_protection "${edit#"$artifact/"}"
+    touch -t 202001010000 "$edit"
+done
+after_record "$artifact/.bin/notes.txt"
+report_protection .bin/notes.txt
+touch -t 202001010000 "$artifact/.bin/notes.txt"
+report_protection restored
+
+# npm links its .bin entries, so a newer regular file there is not its own.
+install_project "$HOME/www/npm" package-lock.json .package-lock.json
+report_protection npm-install
+shim "$artifact/.bin/example"
+report_protection npm-bin
+EOF
+
+    [ "$status" -eq 0 ] || { echo "$output"; return 1; }
+    local expected='install=1,1
+.pnpm/example@1.0.0/node_modules/example/index.js=0,0
+.pnpm/lock.yaml.bak=0,0
+.bin/store/example/index.js=0,0
+example/.bin/example=0,0
+example/.pnpm-workspace-state-v1.json=0,0
+.bin/notes.txt=0,0
+restored=1,1
+npm-install=1,1
+npm-bin=0,0'
+    [[ "$output" == "$expected" ]] || { echo "$output"; return 1; }
+}
+
 @test "mole_purge_is_cloud_synced_path matches only exact cloud roots and descendants" {
 	run env HOME="$HOME" PROJECT_ROOT="$PROJECT_ROOT" /bin/bash --noprofile --norc <<'EOF'
 set -euo pipefail
```

---

### Incident Patch 2: `10053c2b` (2026-12-31)
**Commit Message**: perf(core): skip loading POSIX for non-terminal Perl timeouts on macOS (#2847)

Avoid loading POSIX.pm for non-TTY macOS probes in run_with_timeout by using Perl built-in setpgrp, Darwin WNOHANG, and direct wait status decoding.

**File**: `lib/core/timeout.sh` (modified, +38/-15)
```diff
@@ -277,8 +277,18 @@ run_with_timeout() {
         "$MO_TIMEOUT_PERL_BIN" -e '
             use strict;
             use warnings;
-            use POSIX qw(:sys_wait_h setpgid tcgetpgrp tcsetpgrp);
-            use Time::HiRes qw(time sleep);
+            use Time::HiRes ();
+
+            # Loading POSIX costs more than many of the commands we time.
+            # With no terminal to hand off, macOS can use the built-in
+            # setpgrp (calls setpgid) and the Darwin WNOHANG value from sys/wait.h.
+            my $tty_fd = -t STDIN ? fileno(STDIN) : undef;
+            my $darwin_probe = $^O eq "darwin" && !defined $tty_fd;
+            unless ($darwin_probe) {
+                require POSIX;
+                POSIX->import(qw(:sys_wait_h setpgid tcgetpgrp tcsetpgrp));
+            }
+            my $nohang = $darwin_probe ? 1 : POSIX::WNOHANG();
 
             my $duration = 0 + shift @ARGV;
             $duration = 1 if $duration <= 0;
@@ -292,7 +302,6 @@ run_with_timeout() {
             # dead process group. Mole then no longer owns the terminal and the
             # next prompt read stops on SIGTTIN (issue #1222/#1218).
             my $my_pgrp = getpgrp();
-            my $tty_fd = -t STDIN ? fileno(STDIN) : undef;
             my $original_pgrp;
             if (defined $tty_fd) {
                 $original_pgrp = tcgetpgrp($tty_fd);
@@ -310,9 +319,12 @@ run_with_timeout() {
                 # terminal so nested sudo inside the wrapped command can reuse
                 # the cached credential. setsid() would detach the tty and break
                 # brew cask uninstall scripts that call sudo (issue #1003).
-                # setpgid returns 0 on success (falsy in Perl), so it must not be
-                # guarded with `or exit`; a rare failure only degrades group-kill.
-                setpgid(0, 0);
+                # setpgid returns 0 on success. Never treat it as a Boolean.
+                if ($darwin_probe) {
+                    setpgrp(0, 0);
+                } else {
+                    setpgid(0, 0);
+                }
                 exec @ARGV;
                 exit 127;
             }
@@ -332,7 +344,11 @@ run_with_timeout() {
             # to read, however, so hand the terminal to the child while it runs.
             # Without this, nested sudo prints Password: and then stops on
             # SIGTTIN until the timeout expires (issue #1201).
-            setpgid($pid, $pid);
+            if ($darwin_probe) {
+                setpgrp($pid, $pid);
+            } else {
+                setpgid($pid, $pid);
+            }
             my $tty_handed_off = 0;
             if (defined $tty_fd && defined $original_pgrp) {
                 local $SIG{TTOU} = "IGNORE";
@@ -356,28 +372,35 @@ run_with_timeout() {
                 my $sent = kill "TERM", -$pid;
                 kill "TERM", $pid unless $sent;
 
-                my $grace_deadline = time() + 2;
-                while (time() < $grace_deadline) {
-                    my $result = waitpid($pid, WNOHANG);
+                my $grace_deadline = Time::HiRes::time() + 2;
+                while (Time::HiRes::time() < $grace_deadline) {
+                    my $result = waitpid($pid, $nohang);
                     return if $result == $pid || $result == -1;
-                    sleep 0.1;
+                    Time::HiRes::sleep(0.1);
                 }
 
                 $sent = kill "KILL", -$pid;
                 kill "KILL", $pid unless $sent;
                 waitpid($pid, 0);
             };
 
-            my $deadline = time() + $duration;
+            my $deadline = Time::HiRes::time() + $duration;
             # Short metadata probes should not each pay a 100ms polling wait.
             # Back off to the existing cadence for long-running commands.
             my $poll_interval = 0.01;
 
             while (1) {
-                my $result = waitpid($pid, WNOHANG);
+                my $result = waitpid($pid, $nohang);
                 if ($result == $pid) {
                     my $status = $?;
                     $restore_tty->();
+                    if ($darwin_probe) {
+                        # Perl puts the exit code in the high byte of $?.
+                        # The low seven bits are the signal, or 127 for a stop.
+                        my $signal = $status & 127;
+                        exit 1 if $signal == 127;
+                        exit($signal ? 128 + $signal : $status >> 8);
+                    }
                     if (WIFEXITED($status)) {
                         exit WEXITSTATUS($status);
                     }
@@ -397,13 +420,13 @@ run_with_timeout() {
                     exit $status;
                 }
 
-                if (time() >= $deadline) {
+                if (Time::HiRes::time() >= $deadline) {
                     $terminate_child->();
                     $restore_tty->();
                     exit 124;
                 }
 
-                sleep $poll_interval;
+          
```

**File**: `tests/core_performance.bats` (modified, +28/-0)
```diff
@@ -17,6 +17,34 @@ setup() {
     source "$PROJECT_ROOT/lib/core/base.sh"
 }
 
+@test "Perl timeout backend skips POSIX for non-terminal macOS probes" {
+    [[ "$(uname -s)" == Darwin && -x /usr/bin/perl ]] || skip "macOS Perl required"
+    run /bin/bash --noprofile --norc <<'EOF'
+set -euo pipefail
+export MO_TIMEOUT_INITIALIZED=1 MO_TIMEOUT_BIN="" MO_TIMEOUT_PERL_BIN=/usr/bin/perl
+source "$PROJECT_ROOT/lib/core/timeout.sh"
+
+# Catch module loads without imposing a wall-clock threshold on CI.
+printf '%s\n' 'die "unexpected POSIX load";' > "$BATS_TEST_TMPDIR/POSIX.pm"
+export PERL5LIB="$BATS_TEST_TMPDIR"
+rc=0
+run_with_timeout 5 /usr/bin/perl -e '
+    exit 1 unless getpgrp() == $$;
+    print "ran\n";
+    exit 42;
+' < /dev/null || rc=$?
+[[ $rc -eq 42 ]] || exit 1
+rc=0
+run_with_timeout 5 /bin/sh -c 'kill -TERM "$$"' < /dev/null || rc=$?
+[[ $rc -eq 143 ]] || exit 1
+rc=0
+run_with_timeout 0.2 /bin/sleep 5 < /dev/null || rc=$?
+[[ $rc -eq 124 ]]
+EOF
+    [ "$status" -eq 0 ] || { printf '%s\n' "$output"; return 1; }
+    [[ "$output" == "ran" ]]
+}
+
 @test "Perl timeout backend backs off short polls and preserves command status" {
     [[ -x /usr/bin/perl ]] || skip "Perl fallback unavailable"
     run /bin/bash --noprofile --norc <<'EOF'
```

---

### Incident Patch 3: `f7313ba9` (2026-12-31)
**Commit Message**: fix(uninstall): take the data of an app's own helper apps

Electron apps keep helper apps in Contents/Frameworks, and their caches, HTTP
storage, preferences and Darwin cache folder stayed after `mo uninstall`: only
helpers under LoginItems and Preferences were read.

A helper elsewhere in the bundle counts only when its id is `<bundle id>.helper`
or continues it, so an app that embeds another product whole never claims that
product's data.

Verified: ./scripts/check.sh and the full Bats suite; the new case fails on the
old code. Revert this commit to undo; removed data is in the Trash.

**File**: `.claude/references/uninstall-details.md` (modified, +4/-0)
```diff
@@ -21,6 +21,10 @@
 - The toolchain blocks in `find_app_files` (`lib/core/app_protection.sh`: Godot, Docker, Android Studio, JetBrains, VS Code, DevEco, Anki and the rest) key on the product's own bundle id or its publisher's exact id prefix, never on a word in the app name: `Godots`, a separate launcher, claimed `Application Support/Godot` with other games' saves, and `DockerBar` claimed `~/.docker`. Maestro Studio also accepts its exact name because its id is unconfirmed. Inside another app's shared folder, match the full publisher id (`raycast.*` and `tonka3000.raycast` in VS Code's `globalStorage`), never `*raycast*`. Locked by `find_app_files gives toolchain folders to the product's bundle id, never to a name that contains it`, `find_app_files keeps each toolchain product's own leftovers`, `find_app_files leaves the other VS Code channel's updater cache` and `find_app_files takes only Raycast's own VS Code extension storage` in `tests/uninstall_naming_variants.bats`. `Application Support/Godot` is also in the `--with-data` holdbacks, because `app_userdata/<Game>` keeps the saves of every Godot game on the Mac; locked by `--with-data holds back Godot's folder with the saves of every Godot game` in `tests/uninstall_review.bats`.
 - IDE product-prefix scans accept only the exact product or a glued four-digit year plus dotted version; similarly named tools and backup folders stay. Locked by `uninstall preserves shared engine roots while keeping exact app caches` and `versioned IDE leftovers exclude similarly named products and backups` in `tests/uninstall_safety.bats`.
 
+## Helper App Data
+
+- `_mole_uninstall_embedded_bundle_ids` also reads helper apps outside `LoginItems` and `Preferences` (Electron keeps them in `Frameworks`), only when the id is `<bundle id>.helper` or continues it: an app may embed another product whole. Their `Caches`, `HTTPStorages` and preferences stayed after `mo uninstall` (user report 2026-12-31). The Darwin cache folder is taken for any embedded id under the app's own prefix. Locked by `find_app_files takes the app's own helper data and no other embedded app's`.
+
 ## Code-Named Data Folders
 
 - Feishu and Lark keep their data in a folder named after the code name, never the app name or bundle id, so a 3.3 GB `LarkShell` outlived `mo uninstall` (user report 2026-12-31). `mole_lark_data_folder` maps the exact bundle id to the exact leaf under `Application Support` and `Caches`: `com.electron.lark` to `LarkShell`, `com.larksuite.larkApp` to `LarkInternational`, a company's private build `com.dancesuite.dance.ka.<company>.mac` to `LarkShell-ka-<company>`. Never a `LarkShell*` wildcard: the builds install side by side. The App Store builds use their containers.
```

**File**: `lib/core/app_protection.sh` (modified, +17/-2)
```diff
@@ -1768,7 +1768,8 @@ _mole_uninstall_embedded_bundle_ids() {
     fi
 
     local -a embedded_ids=()
-    local info bundle_root bundle_name ext embedded_id
+    local info bundle_root bundle_name ext embedded_id own_helper_only own_lower id_lower
+    mole_ascii_lowercase own_lower "$primary_bundle_id"
     while IFS= read -r -d '' info; do
         scanned=$((scanned + 1))
         [[ $scanned -le $max_info_plists ]] || break
@@ -1779,12 +1780,16 @@ _mole_uninstall_embedded_bundle_ids() {
         # Extensions are ASCII; an unexpected byte only fails the match below.
         mole_ascii_lowercase ext "${bundle_name##*.}"
 
+        # A helper app anywhere else (Electron keeps them in Frameworks) counts
+        # only under the app's own <bundle id>.helper name: an app may embed
+        # another product whole.
+        own_helper_only=false
         case "$ext" in
             xpc | appex) ;;
             app)
                 case "$bundle_root" in
                     "$app_path/Contents/Library/LoginItems/"* | "$app_path/Contents/Preferences/"*) ;;
-                    *) continue ;;
+                    *) own_helper_only=true ;;
                 esac
                 ;;
             *) continue ;;
@@ -1793,6 +1798,10 @@ _mole_uninstall_embedded_bundle_ids() {
         embedded_id=$(plutil -extract CFBundleIdentifier raw "$info" 2> /dev/null || true)
         mole_is_reverse_dns_bundle_id "$embedded_id" || continue
         [[ "$embedded_id" == "$primary_bundle_id" ]] && continue
+        if [[ "$own_helper_only" == true ]]; then
+            mole_ascii_lowercase id_lower "$embedded_id"
+            [[ "$id_lower" == "$own_lower.helper" || "$id_lower" == "$own_lower.helper."* ]] || continue
+        fi
         # Shared framework services are not owned by every app that embeds them.
         case "$embedded_id" in
             org.sparkle-project.*)
@@ -2648,6 +2657,12 @@ find_app_files() {
         fi
         while IFS= read -r embedded_id; do
             [[ -n "$embedded_id" ]] || continue
+            # The helper keeps a shader cache beside the app's in the user's
+            # Darwin cache root; the prefix keeps a shared service's out.
+            if [[ -n "${darwin_cache_root:-}" && "$embedded_id" == "$bundle_id".* &&
+                -e "$darwin_cache_root/$embedded_id" && ! -L "$darwin_cache_root/$embedded_id" ]]; then
+                files_to_clean+=("$darwin_cache_root/$embedded_id")
+            fi
             for embedded_candidate in \
                 "$HOME/Library/Application Scripts/$embedded_id" \
                 "$HOME/Library/Application Support/FileProvider/$embedded_id" \
```

**File**: `tests/uninstall_naming_variants.bats` (modified, +32/-0)
```diff
@@ -229,6 +229,38 @@ EOF
     [[ "$output" != *"tr forked"* ]]
 }
 
+@test "find_app_files takes the app's own helper data and no other embedded app's" {
+    local app="$HOME/Applications/Helped.app" id
+    for id in com.example.helped.helper com.example.helped.Helper.GPU com.example.helped.other com.other.product; do
+        mkdir -p "$app/Contents/Frameworks/$id.app/Contents"
+        printf '<?xml version="1.0" encoding="UTF-8"?><plist version="1.0"><dict><key>CFBundleIdentifier</key><string>%s</string></dict></plist>\n' \
+            "$id" > "$app/Contents/Frameworks/$id.app/Contents/Info.plist"
+        mkdir -p "$HOME/Library/Caches/$id" "$HOME/Library/HTTPStorages/$id" "$HOME/darwin/C/$id"
+        mkdir -p "$HOME/Library/Preferences"
+        : > "$HOME/Library/Preferences/$id.plist"
+    done
+    # A name alone proves nothing: this helper is not in the bundle.
+    mkdir -p "$HOME/Library/Caches/com.example.helped.helper.absent"
+
+    run env HOME="$HOME" APP="$app" PROJECT_ROOT="$PROJECT_ROOT" /bin/bash --noprofile --norc <<'EOF'
+set -euo pipefail
+source "$PROJECT_ROOT/lib/core/common.sh"
+mole_darwin_user_cache_root() { printf '%s\n' "$HOME/darwin/C"; }
+find_app_files "com.example.helped" "Helped" "$APP"
+EOF
+
+    [ "$status" -eq 0 ] || return 1
+    for id in com.example.helped.helper com.example.helped.Helper.GPU; do
+        grep -Fxq "$HOME/Library/Caches/$id" <<< "$output" || return 1
+        grep -Fxq "$HOME/Library/HTTPStorages/$id" <<< "$output" || return 1
+        grep -Fxq "$HOME/Library/Preferences/$id.plist" <<< "$output" || return 1
+        grep -Fxq "$HOME/darwin/C/$id" <<< "$output" || return 1
+    done
+    [[ "$output" != *"com.example.helped.other"* ]] || return 1
+    [[ "$output" != *"com.other.product"* ]] || return 1
+    [[ "$output" != *"helper.absent"* ]]
+}
+
 @test "find_app_files detects vendor-nested Application Support directories" {
     mkdir -p "$HOME/Library/Application Support/Avid/Sibelius"
     mkdir -p "$HOME/Library/Application Support/OtherVendor/Sibelius"
```

#### Recent Merged Pull Requests:
- **PR #2853** (2026-12-31): fix(analyze): refresh parent sizes after rescanning a folder on Windows (@taogezhizun)
- **PR #2847** (2026-12-31): perf(core): skip loading POSIX for non-terminal Perl timeouts on macOS (@vengveng)
- **PR #2846** (2026-12-31): perf(uninstall): skip tr when lowercasing names in the C locale (@vengveng)
- **PR #2844** (2026-12-31): perf(uninstall): scan up to four package receipts at a time (@vengveng)
- **PR #2843** (closed): feat(ai): add mo ai to audit and clean local AI tool caches, sessions, and stale daemons (@ctkqiang)
- **PR #2842** (2026-12-31): fix(analyze): refresh parent sizes after rescanning a folder on Linux (@taogezhizun)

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
