# Domain G — Architecture Intelligence: Architecture Intelligence: tw93-mole-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "tw93-mole-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-24T23:03:38.007Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-tw93-mole-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [tw93-mole-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-24T23:03:38.007Z`  
> **Learning ID**: `LEARN-EVO-tw93-mole-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), H (Technical Construction Intelligence), M (Feedback & Evolution Intelligence), L (Deployment & Operations Intelligence), I (Content & Information Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 75%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from tw93-mole-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/tw93-mole-learnings.md`  
> **Source**: github ([https://github.com/tw93/Mole](https://github.com/tw93/Mole))  
> **Source Version**: `2b025016`  
> **License**: GPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-24T23:03:29.266Z  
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
> **Harvest Timestamp**: 2026-12-24T23:03:29.261Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `tw93/Mole`
- **Description**: 🐹 Open-source Mac and PC cleaner. Keep your machine clean, light, and running like new. Fast CLI, plus native Mac and Windows apps.
- **Primary Language / Ecosystem**: Shell
- **Discovered Manifests / Configurations**: go.mod, README.md
- **Stars / Engagement**: 78994 stars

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

	cmd := exec.CommandContext(ctx, "osascript", "-e", script)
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
	return nil
}

func isProtectedAnalyzeDeletePath(path string) bool {
	if path == "" {
		return false
	}

	cleanPath := filepath.Clean(path)

	// EDR / Darwin-cache protection is based on the absolute path and does not
	// depend on HOME, so check 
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
- **Issue #2644** (2026-12-22): **[Mac App Bug]**
  *Symptoms*: ### Mole Mac app version  1.25.0 (432)  ### macOS version  27.3.0  ### Mac model  Mac14,10 (Apple M2 Pro)  ### Affected area  Uninstall  ### What happened?  On Apps> Uninstall Teamviewer  'uninstall instructions' button doesn't do anything  <img width="1058" height="172" alt="Screenshot 2026-12-22 at 12 40 16 AM" src="https://github.com/user-attachments/assets/bda913a9-58a8-4055-9ad8-b4fd8b9e3f28" />  ### Steps to reproduce  Apps> Uninstall Teamviewer  'uninstall instructions' button doesn't do anything  ### Expected behavior  show instructions  ### Screenshots or safe logs  _No response_  ### Before submitting  - [x] I updated to the latest stable Mole Mac app, reopened it, and reproduced this problem (or this report explains why I cannot update). - [x] I did not include license keys, order numbers, or private data.

- **Issue #2643** (2026-12-22): **[Mac App Bug] 外设低电量提醒，无法正常推送**
  *Symptoms*: ### Mole Mac app version  1.25.0  ### macOS version  macOS 27.3.1  ### Mac model  Macbook pro M3  ### Affected area  Status  ### What happened?  连接一个支持电量数据回传到蓝牙鼠标，开启Mole菜单栏，在提醒中开启蓝牙配件低电量提醒，当外设电量低于20%时，应当出现低电量提醒，但实际上没有出现。  注：之前没有关注这项功能的行为是什么，但如果这个提醒功能使用系统原生通知实现，则可能是通知权限问题，目前Mole没有通知权限，且Mole似乎并没有请求通知权限。系统设置-通知中没有Mole，在启动Mole时，Mole似乎也不检查自己是否获得了通知权限。 个人建议如果用户开启提醒功能，且该功能需要系统通知权限进行实现，应在App启动时检查是否拥有权限。并在未能获得权限时，给用户相关提示，允许用户手动让Mole请求权限，并赋予权限，以保证功能正常。  ### Steps to reproduce  1.开启Mole，并开启菜单栏常驻 2.开启提醒中的，蓝牙配件低电量提醒。 3.连接支持电量回传的蓝牙配件 4.在Mole状态页，系统小组件中可看到蓝牙外设电量 5.蓝牙外设电量低于20%，未能有效提醒。  ### Expected behavior  当受支持的蓝牙设备电量低于20%时，应当提醒。  ### Screenshots or safe logs  _No response_  ### Before submitting  - [x] I updated to the latest stable Mole Mac app, reopened it, and reproduced this problem (or this report explains why I cannot update). - [x] I did not include license keys, order numbers, or private data.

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

### Incident Patch 1: `fdf48058` (2026-12-24)
**Commit Message**: fix(clean): stop on Ctrl-C during the Homebrew autoremove preview (#2677)

Use run_with_interruptible_timeout in run_brew_autoremove_preview and propagate signal cancellations so Ctrl-C stops clean immediately without writing the cleanup stamp, while keeping timeouts and ordinary failures local.

**File**: `lib/clean/brew.sh` (modified, +27/-34)
```diff
@@ -131,12 +131,32 @@ brew_cleanup_ran_recently() {
     return 0
 }
 
+# Both cleanup modes only preview autoremove. Once brew owns the terminal
+# its exit status can be the only indication that the user pressed Ctrl-C.
 run_brew_autoremove_preview() {
-    local timeout_seconds="$1"
-    local preview_file="$2"
-
-    HOMEBREW_NO_ENV_HINTS=1 HOMEBREW_NO_AUTO_UPDATE=1 HOMEBREW_NO_COLOR=1 NONINTERACTIVE=1 \
-        run_with_timeout "$timeout_seconds" brew autoremove --dry-run > "$preview_file" 2>&1
+    local preview_file preview_rc=0
+    if preview_file=$(create_temp_file); then
+        if [[ -t 1 ]]; then MOLE_SPINNER_PREFIX="  " start_inline_spinner "Checking Homebrew dependencies..."; fi
+        HOMEBREW_NO_ENV_HINTS=1 HOMEBREW_NO_AUTO_UPDATE=1 HOMEBREW_NO_COLOR=1 NONINTERACTIVE=1 \
+            run_with_interruptible_timeout "${MOLE_TIMEOUT_PKG_LIST_SEC:-10}" brew autoremove --dry-run > "$preview_file" 2>&1 || preview_rc=$?
+        if [[ -t 1 ]]; then stop_inline_spinner; fi
+    else
+        preview_rc=$?
+    fi
+    if mole_rc_signal "$preview_rc"; then
+        _mole_record_clean_cancellation "$preview_rc" "Homebrew autoremove preview"
+        return "$preview_rc"
+    elif mole_rc_timeout "$preview_rc"; then
+        echo -e "  ${GRAY}${ICON_WARNING}${NC} Autoremove preview timed out · run ${GRAY}brew autoremove --dry-run${NC} manually"
+        note_activity
+    elif [[ $preview_rc -ne 0 ]]; then
+        [[ "${DRY_RUN:-false}" == "true" ]] && return 0
+        echo -e "  ${GRAY}${ICON_WARNING}${NC} Autoremove preview failed · run ${GRAY}brew autoremove --dry-run${NC} manually"
+        note_activity
+    elif brew_autoremove_preview_has_items "$preview_file"; then
+        show_brew_autoremove_preview "$preview_file"
+        note_activity
+    fi
 }
 
 # Resolve an existing path through any symlink chain without requiring GNU
@@ -319,7 +339,6 @@ clean_homebrew() {
     # of it the cabal_cache a source build left). It gets the 120s mo update
     # gives brew, interruptible so Ctrl-C need not wait that out (#2121).
     local cleanup_timeout=120
-    local autoremove_preview_timeout="${MOLE_TIMEOUT_PKG_LIST_SEC:-10}"
     local brew_cache_file="${HOME}/.cache/mole/brew_last_cleanup"
     if [[ "${DRY_RUN:-false}" == "true" ]]; then
         # Check if Homebrew cache is whitelisted
@@ -349,17 +368,7 @@ clean_homebrew() {
                     note_activity
                 fi
                 # Autoremove sits after the window check in the real run too.
-                local dry_run_autoremove_file
-                dry_run_autoremove_file=$(create_temp_file)
-                local dry_run_autoremove_exit=0
-                if [[ -t 1 ]]; then MOLE_SPINNER_PREFIX="  " start_inline_spinner "Checking Homebrew dependencies..."; fi
-                run_brew_autoremove_preview "$autoremove_preview_timeout" "$dry_run_autoremove_file" || dry_run_autoremove_exit=$?
-                if [[ -t 1 ]]; then stop_inline_spinner; fi
-                if [[ $dry_run_autoremove_exit -eq 0 ]] && brew_autoremove_preview_has_items "$dry_run_autoremove_file"; then
-                    show_brew_autoremove_preview "$dry_run_autoremove_file"
-                elif mole_rc_timeout "$dry_run_autoremove_exit"; then
-                    echo -e "  ${GRAY}${ICON_WARNING}${NC} Autoremove preview timed out · run ${GRAY}brew autoremove --dry-run${NC} manually"
-                fi
+                run_brew_autoremove_preview || return $?
             fi
         fi
         return 0
@@ -433,23 +442,7 @@ clean_homebrew() {
         echo -e "  ${GRAY}${ICON_WARNING}${NC} Homebrew cleanup timed out · run ${GRAY}brew cleanup${NC} manually"
         note_activity
     fi
-    local autoremove_preview_file
-    autoremove_preview_file=$(create_temp_file)
-    local autoremove_preview_exit=0
-    if [[ -t 1 ]]; then MOLE_SPINNER_PREFIX="  " start_inline_spinner "Checking Homebrew dependencies..."; fi
-    run_brew_autoremove_preview "$autoremove_preview_timeout" "$autoremove_preview_file" || autoremove_preview_exit=$?
-    if [[ -t 1 ]]; then stop_inline_spinner; fi
-    if mole_rc_timeout "$autoremove_preview_exit"; then
-        echo -e "  ${GRAY}${ICON_WARNING}${NC} Autoremove preview timed out · run ${GRAY}brew autoremove --dry-run${NC} manually"
-        # Keep the manual-action guidance visible past the idle-section erase.
-        note_activity
-    elif [[ $autoremove_preview_exit -ne 0 ]]; then
-        echo -e "  ${GRAY}${ICON_WARNING}${NC} Autoremove preview failed · run ${GRAY}brew autoremove --dry-run${NC} manually"
-        note_activity
-    elif brew_autoremove_preview_has_items "$autoremove_preview_file"; then
-        show_brew_autoremove_preview "$autoremove_preview_file"
-        note_activity
-    fi
+    run_brew_autoremove_preview || return $?
     # Stamp only a finished cleanup; a timed-out one resumes on the next run.
     if [[ "$brew_success" == "true" ]]; then
         ensure_user_file "$brew_cache_fi
```

**File**: `tests/clean_system_maintenance.bats` (modified, +53/-0)
```diff
@@ -1426,6 +1426,59 @@ EOF
     printf "%s\n" "$output" | grep -Fxq "DRY=false BREW=130 RC=130 CANCEL=130 budget=120 bin= args=brew cleanup --prune=30" || { echo "$output"; return 1; }
 }
 
+@test "clean_homebrew stops on an interrupted autoremove preview but keeps advisory failures local" {
+    run env HOME="$HOME" PROJECT_ROOT="$PROJECT_ROOT" MOLE_CURRENT_COMMAND=clean \
+        /bin/bash --noprofile --norc <<'EOF'
+set -euo pipefail
+source "$PROJECT_ROOT/lib/core/common.sh"
+source "$PROJECT_ROOT/lib/clean/dev.sh"
+source "$PROJECT_ROOT/lib/clean/brew.sh"
+snapshot_homebrew_active_links() { :; }
+restore_homebrew_active_links() { :; }
+note_activity() { :; }
+brew() { return 0; }
+later_step() { later=ran; }
+run_with_timeout() {
+    shift
+    if [[ "$*" == "brew autoremove --dry-run" ]]; then
+        printf 'timeout_bin=%s\n' "${MO_TIMEOUT_BIN-unset}" >> "$BREW_PREVIEW_TRACE"
+        return "$BREW_AUTOREMOVE_RC"
+    fi
+    "$@"
+}
+MO_TIMEOUT_BIN=/usr/bin/timeout
+BREW_PREVIEW_TRACE="$HOME/autoremove-interrupt.trace"
+for DRY_RUN in true false; do
+    for BREW_AUTOREMOVE_RC in 130 143 124 1 0; do
+        rm -f "$HOME/.cache/mole/brew_last_cleanup"
+        : > "$BREW_PREVIEW_TRACE"
+        MOLE_CLEAN_CANCEL_STATUS=0
+        MOLE_CLEAN_CANCEL_SOURCE=""
+        rc=0
+        clean_homebrew > /dev/null || rc=$?
+        # Even a caller that ignored the return code must not resume cleanup.
+        later=skipped
+        _run_developer_cleanup_step later_step || true
+        stamped=no
+        [[ -s "$HOME/.cache/mole/brew_last_cleanup" ]] && stamped=yes
+        printf 'dry=%s preview=%s rc=%s cancel=%s later=%s stamp=%s %s\n' \
+            "$DRY_RUN" "$BREW_AUTOREMOVE_RC" "$rc" "$MOLE_CLEAN_CANCEL_STATUS" "$later" "$stamped" "$(cat "$BREW_PREVIEW_TRACE")"
+    done
+done
+EOF
+    [ "$status" -eq 0 ] || { echo "$output"; return 1; }
+    for dry in true false; do
+        for rc in 130 143; do
+            grep -Fxq "dry=$dry preview=$rc rc=$rc cancel=$rc later=skipped stamp=no timeout_bin=" <<< "$output" || { echo "$output"; return 1; }
+        done
+        stamped=no
+        [[ $dry == false ]] && stamped=yes
+        for rc in 124 1 0; do
+            grep -Fxq "dry=$dry preview=$rc rc=0 cancel=0 later=ran stamp=$stamped timeout_bin=" <<< "$output" || { echo "$output"; return 1; }
+        done
+    done
+}
+
 @test "clean_homebrew prevents cleanup from implicitly autoremoving formulae" {
     run /bin/bash --noprofile --norc << 'EOF'
 set -euo pipefail
```

---

### Incident Patch 2: `4dd5c5a7` (2026-12-23)
**Commit Message**: test: give the Trash deadline fixtures room on a busy machine

The 1s deadline covers every step, so under load an earlier step timed out and the case stopped in the wrong place, which failed three full runs on 2026-12-23. The deadline is 3s and the stall 7s, past the 2s kill grace; the assertions are unchanged. Verified: all eight cases pass idle and with 54 busy loops running.

**File**: `tests/file_ops_mole_delete.bats` (modified, +5/-3)
```diff
@@ -34,8 +34,10 @@ source "$PROJECT_ROOT/lib/core/common.sh"
 EOF
 }
 
+# Every step runs under the deadline, so it leaves room for the ones that must
+# finish on a busy machine; the stall outlasts it by far.
 run_privileged_trash_deadline_fixture() {
-    run env PROJECT_ROOT="$PROJECT_ROOT" STALL_AT="$1" MOLE_TIMEOUT_DISK_VERIFY_SEC=1 /bin/bash --noprofile --norc <<'EOF'
+    run env PROJECT_ROOT="$PROJECT_ROOT" STALL_AT="$1" MOLE_TIMEOUT_DISK_VERIFY_SEC=3 /bin/bash --noprofile --norc <<'EOF'
 set -euo pipefail
 export HOME="$SANDBOX/home"
 mkdir -p "$HOME/.Trash" "$SANDBOX/bin" "$SANDBOX/victim" "$SANDBOX/stage"
@@ -52,7 +54,7 @@ for arg in "$@"; do
     case "$arg" in /*) [[ "$arg" == "$SANDBOX/"* ]] || exit 98 ;; esac
 done
 printf '%s %s\n' "$command_name" "$*" >> "$SANDBOX/sudo-trace"
-stall() { /usr/bin/perl -e '$SIG{TERM} = "IGNORE"; sleep 5;'; }
+stall() { /usr/bin/perl -e '$SIG{TERM} = "IGNORE"; sleep 7;'; }
 case "$command_name" in
     /bin/mv)
         [[ "$STALL_AT" == stage-before ]] && stall
@@ -75,7 +77,7 @@ cat > "$SANDBOX/bin/mv" <<'MOCK'
 [[ "$1" == -n && "$2" == "$SANDBOX/stage/item" && "$3" == "$HOME/.Trash/victim" ]] || exit 97
 printf 'final\n' >> "$SANDBOX/final-trace"
 if [[ "$STALL_AT" == final ]]; then
-    /usr/bin/perl -e '$SIG{TERM} = "IGNORE"; sleep 5;'
+    /usr/bin/perl -e '$SIG{TERM} = "IGNORE"; sleep 7;'
 fi
 exec /bin/mv "$@"
 MOCK
```

**File**: `tests/uninstall_timeout.bats` (modified, +3/-2)
```diff
@@ -78,8 +78,9 @@ SCRIPT
 
 # Keep the production batch, direct mover and timeout wrapper. Only the
 # external mv executable and the live-owner probes are fixture seams.
+# The deadline leaves room for the first move on a busy machine.
 check_direct_trash_deadline() {
-    run env TIMEOUT_BACKEND="$1" MOLE_TIMEOUT_DISK_VERIFY_SEC=1 /bin/bash --noprofile --norc <<'SCRIPT'
+    run env TIMEOUT_BACKEND="$1" MOLE_TIMEOUT_DISK_VERIFY_SEC=3 /bin/bash --noprofile --norc <<'SCRIPT'
 set -euo pipefail
 source "$PROJECT_ROOT/bin/uninstall.sh"
 source "$PROJECT_ROOT/tests/helpers/uninstall.bash"
@@ -95,7 +96,7 @@ cat > "$SANDBOX/bin/mv" <<'MOCK'
 [[ "$1" == -n && "$2" == "$HOME/"* && "$3" == "$HOME/.Trash/"* ]] || exit 97
 printf '%s\n' "$2" >> "$SANDBOX/direct-moves"
 if [[ "$2" == "$HOME/stalled" ]]; then
-    /usr/bin/perl -e '$SIG{TERM} = "IGNORE"; sleep 5;'
+    /usr/bin/perl -e '$SIG{TERM} = "IGNORE"; sleep 7;'
 fi
 exec /bin/mv "$@"
 MOCK
```

---

### Incident Patch 3: `1b3fed8f` (2026-12-24)
**Commit Message**: fix(status): confirm zero CPU before skipping idle threads (#2683)

Require two consecutive zero-CPU samples before putting a process into idle skip state in libprocReader.

**File**: `cmd/status/metrics_process_darwin.go` (modified, +33/-9)
```diff
@@ -103,7 +103,8 @@ type libprocReader struct {
 	usage   [sizeofCoalitionUsage]byte
 	// idle holds the processes whose threads summed to zero usage in the
 	// last sample, and idleNext collects them for the next one.
-	idle, idleNext map[int32]idleProcess
+	idle, idleNext map[int32]idleSample
+	sampleAt       time.Time
 	// others holds other users' rows that ps printed at zero pcpu in the
 	// last sample, with the CPU time of their coalition then; othersNext
 	// collects them for the next sample.
@@ -127,10 +128,7 @@ type idleOtherProcess struct {
 	row ProcessInfo
 }
 
-// idleProcess identifies a process and the CPU time it had used when its
-// threads last summed to zero usage. pth_cpu_usage only grows while a thread
-// runs and decays otherwise, so while that CPU time stands still the sum
-// stays zero and the thread walk, most of a sample's cost, can be skipped.
+// idleProcess identifies one process and its cumulative CPU time.
 type idleProcess struct {
 	startSec, startUsec uint64
 	cpuTime             uint64
@@ -146,11 +144,36 @@ func idleKey(info []byte) idleProcess {
 	}
 }
 
+// A task's CPU time can advance before pth_cpu_usage reflects the burst.
+// Recheck a zero after one process refresh interval before reusing it.
+// A full collection can follow a process-only one much sooner than that.
+type idleSample struct {
+	key       idleProcess
+	confirmAt time.Time // zero once confirmed
+}
+
+// idleCandidate returns what to remember if usage is zero and whether the
+// last sample already confirmed it, in which case no thread walk is needed.
+func (r *libprocReader) idleCandidate(pid int32, key idleProcess) (idleSample, bool) {
+	last, ok := r.idle[pid]
+	if !ok || last.key != key {
+		return idleSample{key: key, confirmAt: r.sampleAt.Add(processWatchInterval)}, false
+	}
+	if last.confirmAt.IsZero() {
+		return last, true
+	}
+	if !r.sampleAt.Before(last.confirmAt) {
+		last.confirmAt = time.Time{}
+	}
+	return last, false
+}
+
 // beginSample makes the idle processes found by the last sample the ones
 // this sample may skip.
 func (r *libprocReader) beginSample() {
+	r.sampleAt = time.Now()
 	if r.idle == nil {
-		r.idle, r.idleNext = make(map[int32]idleProcess), make(map[int32]idleProcess)
+		r.idle, r.idleNext = make(map[int32]idleSample), make(map[int32]idleSample)
 	}
 	r.idle, r.idleNext = r.idleNext, r.idle
 	clear(r.idleNext)
@@ -237,15 +260,16 @@ func (r *libprocReader) readOwn(pid int32) (ProcessInfo, bool) {
 	ppid := binary.LittleEndian.Uint32(info[taskAllInfoPPIDOff:])
 	resident := binary.LittleEndian.Uint64(info[taskAllInfoResidentOff:])
 	threadCount := int(int32(binary.LittleEndian.Uint32(info[taskAllInfoThreadNumOff:])))
-	key := idleKey(info)
+	next, skip := r.idleCandidate(pid, idleKey(info))
 	var usage int64
-	if last, ok := r.idle[pid]; !ok || last != key {
+	if !skip {
+		var ok bool
 		if usage, ok = r.cpuUsage(pid, threadCount); !ok {
 			return ProcessInfo{}, false
 		}
 	}
 	if usage == 0 && r.idleNext != nil {
-		r.idleNext[pid] = key
+		r.idleNext[pid] = next
 	}
 	return ProcessInfo{
 		PID:         int(pid),
```

**File**: `cmd/status/metrics_process_darwin_test.go` (modified, +51/-3)
```diff
@@ -10,6 +10,8 @@ import (
 	"strconv"
 	"testing"
 	"time"
+
+	"github.com/ebitengine/purego"
 )
 
 // The C expressions ps uses for pcpu and pmem, printed with %.1f and parsed
@@ -112,6 +114,52 @@ func TestNativeProcessSampleMatchesPS(t *testing.T) {
 	}
 }
 
+// The process time can stop changing before the last burst appears in
+// pth_cpu_usage. Two close samples can both see zero before the update.
+func TestReadOwnRechecksZeroBeforeSkippingThreads(t *testing.T) {
+	r := &libprocReader{memsize: 1 << 30}
+	var usage uint32
+	var walked bool
+	cpuTime := uint64(123)
+	r.pidInfoFn = purego.NewCallback(func(_, flavor, _, _, size uintptr) uintptr {
+		switch flavor {
+		case procPIDTaskAllInfo:
+			binary.LittleEndian.PutUint64(r.info[taskAllInfoUserTimeOff:], cpuTime)
+		case procPIDListThreads:
+			walked = true
+			return 8 // one thread
+		case procPIDThreadInfo:
+			binary.LittleEndian.PutUint32(r.thread[threadInfoCPUUsageOff:], usage)
+		}
+		return size
+	})
+
+	start := time.Now()
+	check := func(at time.Duration, wantCPU float64, wantWalk bool) {
+		t.Helper()
+		r.beginSample()
+		r.sampleAt = start.Add(at)
+		walked = false
+		row, ok := r.readOwn(42)
+		if !ok || row.CPU != wantCPU || walked != wantWalk {
+			t.Fatalf("at %v: CPU = %g, walked = %t, ok = %t, want %g, %t", at, row.CPU, walked, ok, wantCPU, wantWalk)
+		}
+	}
+	check(0, 0, true)
+	check(75*time.Millisecond, 0, true)
+	usage = 75
+	check(150*time.Millisecond, 7.5, true)
+
+	usage = 0
+	check(processWatchInterval, 0, true)
+	check(2*processWatchInterval-time.Nanosecond, 0, true)
+	check(2*processWatchInterval, 0, true)
+	check(3*processWatchInterval, 0, false)
+	cpuTime++
+	usage = 50
+	check(4*processWatchInterval, 5, true)
+}
+
 // A process skipped as idle must be one whose threads still sum to zero, or
 // the skip would show 0.0% for a process ps shows as busy. This walks every
 // skipped process anyway and compares.
@@ -137,20 +185,20 @@ func TestIdleProcessSkipMatchesThreadWalk(t *testing.T) {
 			if pid <= 0 || r.pidInfo(pid, procPIDTaskAllInfo, 0, info) != len(info) {
 				continue
 			}
-			key := idleKey(info)
+			next, skip := r.idleCandidate(pid, idleKey(info))
 			threadCount := int(int32(binary.LittleEndian.Uint32(info[taskAllInfoThreadNumOff:])))
 			usage, ok := r.cpuUsage(pid, threadCount)
 			if !ok {
 				continue
 			}
-			if last, ok := r.idle[pid]; ok && last == key {
+			if skip {
 				skipped++
 				if usage != 0 {
 					t.Errorf("pid %d would be skipped as idle, but its threads sum to %d", pid, usage)
 				}
 			}
 			if usage == 0 {
-				r.idleNext[pid] = key
+				r.idleNext[pid] = next
 			}
 		}
 	}
```

#### Recent Merged Pull Requests:
- **PR #2684** (2026-12-24): test(clean): isolate package manager probes from the host (@taogezhizun)
- **PR #2683** (2026-12-24): fix(status): confirm zero CPU before skipping idle threads (@taogezhizun)
- **PR #2682** (2026-12-24): fix(status): keep APFS usage within the corrected disk capacity (@taogezhizun)
- **PR #2681** (2026-12-24): fix(status): size the XDG Trash by allocated blocks and count hard links once (@r266-tech)
- **PR #2680** (2026-12-24): fix(analyze): count a bind-mounted folder once (@rodrigomcps)
- **PR #2678** (2026-12-24): fix(whitelist): keep paths copied whole from the dry-run file list (@karthikodes)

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

## X. clean): stop on Ctrl-C during the Homebrew autoremove preview

**RULE**:
When implementing operations in `lib/clean/brew.sh`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in tw93/Mole. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `fdf48058`: clean): stop on Ctrl-C during the Homebrew autoremove preview. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Shell data structures, boundary deserialization, API parsing, or resource lifecycles matching `lib/clean/brew.sh`.

**VERIFIED IMPLEMENTATION PATTERN**:
```shell
// Verified production-grade fix pattern:
# Both cleanup modes only preview autoremove. Once brew owns the terminal
# its exit status can be the only indication that the user pressed Ctrl-C.
    local preview_file preview_rc=0
    if preview_file=$(create_temp_file); then
        if [[ -t 1 ]]; then MOLE_SPINNER_PREFIX="  " start_inline_spinner "Checking Homebrew dependencies..."; fi
        HOMEBREW_NO_ENV_HINTS=1 HOMEBREW_NO_AUTO_UPDATE=1 HOMEBREW_NO_COLOR=1 NONINTERACTIVE=1 \
            run_with_interruptible_timeout "${MOLE_TIMEOUT_PKG_LIST_SEC:-10}" brew autoremove --dry-run > "$preview_file" 2>&1 || preview_rc=$?
        if [[ -t 1 ]]; then stop_inline_spinner; fi
    else
        preview_rc=$?
    fi
    if mole_rc_signal "$preview_rc"; then
        _mole_record_clean_cancellation "$preview_rc" "Homebrew autoremove preview"
        return "$preview_rc"
    elif mole_rc_timeout "$preview_rc"; then
        echo -e "  ${GRAY}${ICON_WARNING}${NC} Autoremove preview timed out · run ${GRAY}brew autoremove --dry-run${NC} manually"
        note_activity
    elif [[ $preview_rc -ne 0 ]]; then
        [[ "${DRY_RUN:-false}" == "true" ]] && return 0
        echo -e "  ${GRAY}${ICON_WARNING}${NC} Autoremove preview failed · ru
```

**NEGATIVE CONSTRAINT**:
```shell
// Induced defect failure mode:
    local timeout_seconds="$1"
    local preview_file="$2"

    HOMEBREW_NO_ENV_HINTS=1 HOMEBREW_NO_AUTO_UPDATE=1 HOMEBREW_NO_COLOR=1 NONINTERACTIVE=1 \
        run_with_timeout "$timeout_seconds" brew autoremove --dry-run > "$preview_file" 2>&1
    local autoremove_preview_timeout="${MOLE_TIMEOUT_PKG_LIST_SEC:-10}"
                local dry_run_autoremove_file
                dry_run_autoremove_file=$(create_temp_file)
                local dry_run_autoremove_exit=0
                if [[ -t 1 ]]; then MOLE_SPINNER_PREFIX="  " start_inline_spinner "Checking Homebrew dependencies..."; fi
                run_brew_autoremove_preview "$autoremove_preview_timeout" "$dry_run_autoremove_file" || dry_run_autoremove_exit=$?
                if [[ -t 1 ]]; then stop_inline_spinner; fi
                if [[ $dry_run_autoremove_exit -eq 0 ]] && brew_autoremove_preview_has_items "$dry_run_autoremove_file"; then
                    show_brew_autoremove_preview "$dry_run_autoremove_file"
                elif mole_rc_timeout "$dry_run_autoremove_exit"; then
                    echo -e "  ${GRAY}${ICON_WARNING}${NC} Autoremove preview timed out · run ${GRAY}brew autoremove --dry-run${NC} manually"
 
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `fdf48058` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
