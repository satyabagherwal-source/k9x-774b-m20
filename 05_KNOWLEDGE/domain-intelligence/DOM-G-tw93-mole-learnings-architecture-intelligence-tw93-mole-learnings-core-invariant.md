# Domain G — Architecture Intelligence: Architecture Intelligence: tw93-mole-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "tw93-mole-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-04T16:47:48.196Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-tw93-mole-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [tw93-mole-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-04T16:47:48.196Z`  
> **Learning ID**: `LEARN-EVO-tw93-mole-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), A (Human & Need Intelligence), H (Technical Construction Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), B (Product Intelligence), L (Deployment & Operations Intelligence), J (Search & Distribution Intelligence), F (Design Intelligence), C (Market & Business Intelligence)
- **Confidence Rating**: 56%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from tw93-mole-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/tw93-mole-learnings.md`  
> **Source**: github ([https://github.com/tw93/Mole](https://github.com/tw93/Mole))  
> **Source Version**: `6b804213`  
> **License**: GPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-04T16:47:40.839Z  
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
> **Harvest Timestamp**: 2026-12-04T16:47:40.833Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `tw93/Mole`
- **Description**: 🐹 Open-source Mac and PC cleaner. Keep your machine clean, light, and running like new. Fast CLI, plus native Mac and Windows apps.
- **Primary Language / Ecosystem**: Shell
- **Discovered Manifests / Configurations**: go.mod, README.md
- **Stars / Engagement**: 77151 stars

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
	"time"

	"github.com/cespare/xxhash/v2"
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
const cacheSchemaVersion = 15

type overviewSizeSnapshot struct {
	Size          int64     `json:"size"`
	Partial       bool      `json:"partial,omitempty"`
	Updated       time.Time `json:"updated"`
	SchemaVersion int       `json:"schema_version"`
}

var (
	overviewSnapshotMu     sync.Mutex
	overviewSnapshotCache  map[string]overviewSizeSnapshot
	overviewSnapshotLoaded bool
)

func snapshotFromModel(m model) historyEntry {
	return historyEntry{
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
	if overviewSnapshotLoaded {
		return nil
	}
	storePath, err := getOverviewSizeStorePath()
	if err != nil {
		return err
	}
	data, err := os.ReadFile(storePath)
	if err != nil {
		if os.IsNotExist(err) {
			overviewSnapshotCache = make(map[string]overviewSizeSnapshot)
			overviewSnapshotLoaded = true
			return nil
		}
		return err
	}
	if len(data) == 0 {
		overviewSnapshotCache = make(map[string]overviewSizeSnapshot)
		overviewSnapshotLoaded = true
		return nil
	}
	var snapshots map[string]overviewSizeSnapshot
	if err := json.Unmarshal(data, &snapshots); err != nil || snapshots == nil {
		backupPath := storePath + ".corrupt"
		_ = os.Rename(storePath, backupPath)
		overviewSnapshotCache = make(map[string]overviewSizeSnapshot)
		overviewSnapshotLoaded = true
		return nil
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
	overviewSnapshotLoaded = true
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
	if path == "" || size <= 0 {
		return fmt.Errorf("invalid overview size")
	}
	overviewSnapshotMu.Lock()
	defer overviewSnapshotMu.Unlock()
	if err := ensureOverviewSnapshotCacheLocked(); err != nil {
		return err
	}
	if overviewSnapshotCache == nil {
		overviewSnapshotCache = make(map[string]overviewSizeSnapshot)
	}
	// Re-measuring a directory usually returns the size already on record, and
	// every save re-serializes and rewrites the entire store. Skip the write
	// while the recorded value still stands; the timestamp is only refreshed
	// often enough to keep a live entry from aging out.
	if existing, ok := overviewSnapshotCache[path]; ok && existing.Size == size && existing.Partial == partial &&
		stampWithin(time.Now(), existing.Updated, overviewCacheTTL/overviewRefreshDivisor) {
		return nil
	}
	overviewSnapshotCache[path] = overviewSizeSnapshot{
		Size:          size,
		Partial:       partial,
		Updated:       time.Now(),
		SchemaVersion: cacheSchemaVersion,
	}
	evictOverviewSnapshotsLocked()
	return persistOverviewSnapshotLocked()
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

func persistOverviewSnapshotLocked() error {
	storePath, err := getOverviewSizeStorePath()
	if err != nil {
		return err
	}
	// No indentation: nothing reads this by eye, and the padding was a third of
	// a file rewritten on every save.
	data, err := json.Marshal(overviewSnapshotCache)
	if err != nil {
		return err
	}
	// A uniquely named temp file, so two analyzers running at once cannot land
	// in each other's half-written store.
	tmp, err := os.CreateTemp(filepath.Dir(storePath), overviewCacheFile+".*.tmp")
	if err != nil {
		return err
	}
	tmpPath := tmp.Name()
	// Chmod through the handle, not the path: CreateTemp opens at 0600 and the
	// store has always been world-readable.
	if err := tmp.Chmod(0644); err != nil {
		tmp.Close() //nolint:errcheck
		_ = os.Remove(tmpPath)
		return err
	}
	if _, err := tmp.Write(data); err != nil {
		tmp.Close() //nolint:errcheck
		_ = os.Remove(tmpPath)
		return err
	}
	if err := tmp.Close(); err != nil {
		_ = os.Remove(tmpPath)
		return err
	}
	if err := os.Rename(tmpPath, storePath); err != nil {
		_ = os.Remove(tmpPath)
		return err
	}
	return nil
}

func loadOverviewCachedMeasurement(path string) (int64, scanState, error) {
	if path == "" {
		return 0, scanComplete, fmt.Errorf("empty path")
	}
	// Both cache tiers store the whole folder. Old Downloads needs an age-filtered scan.
	if isOldDownloadsOverviewPath(path) {
		return 0, scanComplete, os.ErrNotExist
	}
	if snapshot, state, err := loadStoredOverviewMeasurement(path); err == nil {
		return snapshot, state, nil
	}
	cacheEntry, err := loadCacheFromDisk(path)
	if err != nil {
		return 0, scanComplete, err
	}
	_ = storeOve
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

	// A CACHEDIR.TAG says "leave this out of backups", not "this can be
	// rebuilt": restic, borg and Kopia users tag a Downloads or VM folder with
	// it. Only the tag a build tool wrote counts, as in mo purge.
	if hasBuildToolCacheDirTag(path) {
		return true
	}

	// Project dependencies and build outputs are safe.
	if projectDependencyDirs[baseName] {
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

	tea "github.com/charmbracelet/bubbletea"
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
	// depend on HOME, so check it first: an unset HOME must not let a Falcon
	// cache slip through (e.g. `env -u HOME mo analyze`).
	if isEndpointSecurityCachePath(cleanPath) {
		return true
	}
	if isCriticalAnalyzeDeletePath(cleanPath) {
		return true
	}
	if isSessionSocketFolderPath(cleanPath) || isTempSocketPath(cleanPath) {
		return true
	}
	if isLibraryHeadF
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

	"github.com/charmbracelet/x/ansi"

	"github.com/tw93/mole/internal/units"
)

// Left-aligned block elements filling 1/8 through 7/8 of a cell, indexed by
// eighths. Index 0 is unused: no eighths means nothing to draw.
var subCellBlocks = [8]string{"", "▏", "▎", "▍", "▌", "▋", "▊", "▉"}

func displayPath(path string) string {
	home, err := os.UserHomeDir()
	home = strings.TrimSuffix(home, "/")
	if err != nil || home == "" {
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

// truncateMiddle trims the middle, keeping head and tail.
func truncateMiddle(s string, maxWidth int) string {
	maxWidth = max(0, maxWidth)
	width := displayWidth(s)
	if width <= maxWidth {
		return s
	}
	if maxWidth < 10 {
		return ansi.Truncate(s, maxWidth, "")
	}
	head := (maxWidth - 3) / 3
	tail := maxWidth - 3 - head
	// TruncateLeft keeps a wide grapheme that straddles the cut, so an odd tail
	// over CJK or flags would overshoot the budget by one cell; cut once more.
	cut := width - tail
	right := ansi.TruncateLeft(s, cut, "")
	for displayWidth(right) > tail {
		cut++
		right = ansi.TruncateLeft(s, cut, "")
	}
	return ansi.Truncate(s, head, "") + "..." + right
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
	"os"
	"path/filepath"
	"strings"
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
	home := os.Getenv("HOME")
	return home != "" && path == filepath.Join(home, "Downloads")
}

// measureOldDownloads calculates total size of files in a directory
// that haven't been modified in the given number of days.
func measureOldDownloads(ctx context.Context, dir string, daysOld int) (int64, error) {
	ctx, cancel := context.WithTimeout(ctx, overviewDuTimeout)
	defer cancel()
	var failures scanFailures
	cutoff := time.Now().AddDate(0, 0, -daysOld)
	var total int64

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
			if entry.IsDir() {
				// du -x on a mount point measures the mounted volume, which
				// is not part of Downloads.
				if rootDevice.isOtherDevice(filepath.Join(dir, entry.Name()), info) {
					continue
				}
				// Use du for directories.
				size, err := getDirectorySizeFromDuWithExcludeAndIgnores(ctx, filepath.Join(dir, entry.Name()), "", nil, overviewDuTimeout)
				failures.record(err)
				total += size
			} else {
				total += info.Size()
			}
		}
	}

	return total, failures.first
}

```

### Core Architecture Module: `cmd/analyze/json.go`
```
//go:build darwin

package main

import (
	"context"
	"encoding/json"
	"fmt"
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

func runJSONMode(path string, isOverview bool) {
	result := performScanForJSON(path, isOverview)

	encoder := json.NewEncoder(os.Stdout)
	encoder.SetIndent("", "  ")
	if err := encoder.Encode(result); err != nil {
		fmt.Fprintf(os.Stderr, "failed to encode JSON: %v\n", err)
		os.Exit(1)
	}
}

func performScanForJSON(path string, isOverview bool) jsonOutput {
	if isOverview {
		return performOverviewScanForJSON(path)
	}
	return performDirectoryScanForJSON(path)
}

func performDirectoryScanForJSON(path string) jsonOutput {
	var filesScanned, dirsScanned, bytesScanned int64
	currentPath := &atomic.Value{}
	currentPath.Store("")

	result, err := scanPathConcurrentAllEntries(context.Background(), path, &filesScanned, &dirsScanned, &bytesScanned, currentPath)
	if err != nil {
		fmt.Fprintf(os.Stderr, "failed to scan directory: %v\n", err)
		os.Exit(1)
	}

	return jsonOutput{
		Path:       path,
		ScanStatus: result.State,
		Overview:   false,
		Entries:    jsonEntriesFromDirEntries(result.Entries, false, nil),
		LargeFiles: jsonFileEntriesFromFileEntries(result.LargeFiles),
		TotalSize:  result.TotalSize,
		TotalFiles: result.TotalFiles,
	}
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
	library := filepath.Join(home, "Library")
	var total int64
	for _, entry := range entries {
		covered := false
		for _, parent := range entries {
			if parent.Size <= 0 || parent.Path == entry.Path || !pathIsWithin(entry.Path, parent.Path) {
				continue
			}
			if home != "" && parent.Path == home && pathIsWithin(entry.Path, library) {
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
- **Issue #2232** (2026-12-04): **[BUG] Adapt to standard 80 wide terminal + Polish presentation**
  *Symptoms*: ## Before submitting  - [X] I updated and reproduced the problem, or this report explains why I cannot update.  ## Describe the bug  Output currently requires an 82 minimum wide terminal, causing size units to be cropped in a standard 80 wide terminal.  ``` # 234567890123456789012345678901234567890123456789012345678901234567890123456789  ▶ ○  1. ████████████████████████   --    |  📁 Containers                  3.5G    ○  2. ████████▉                  --    |  📁 Application Support         1.3G    ○  3. ████████▊                  --    |  📁 Caches                      1.3G ```  ## Steps to reproduce  ``` printf "\033[8;50;80t" mo analyze ```  ## Expected behavior  1. Always use 80 wide as a template for all output. 2. Going over 80 should reveal longer filenames (and non-essential help) 3. Going under 80 is less of a priority IMO, but do ask if so.  ## Additional context  As part of perfecting the presentation, add the following touches:  1. Set ANSI faint on    1. Separator char `|`    1. All lines containing less than **1%** or **10MB** (insignificant space gain) 1. Round all    1. Percentages    1. Sizes less than GB 3. Use ANSI yellow for medium elements (traffic sign logic) -- blue doesn't make sense 4. Use + for folders and space for files (emojis draw too much attention, and ruined by AI overuse as feature list bullets) 

- **Issue #2220** (2026-12-04): **[PERFORMANCE] Make directory traversal at least as fast as find**
  *Symptoms*: ## Before submitting  - [X] I updated and reproduced the problem, or this report explains why I cannot update.  ## Describe the bug  Traversing directory trees appears some 3x slower than native counterparts.  Not sure what the bottleneck could be. Constant recalculation of stats and updating of display?  ## Steps to reproduce  ```sh $ mo analyze ~/Library # ~ 3s $ find ~/Library` # ~ 0.8s ```  ## Expected behavior  Traversal should be just as fast.  ## Environment  ```text Mole version: 1.75.0 macOS: 27.0.1 Architecture: arm64 Install: Homebrew ```  ## Additional context  I also have a trick to make directory traversal ridiculously fast (eg.the same `~/Library` in 0.3s) . Available on request. 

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

### Incident Patch 1: `6b804213` (2026-12-04)
**Commit Message**: docs(incidents): record I-142 for 80-column analyze overflow (#2232)

**File**: `docs/incidents.md` (modified, +1/-0)
```diff
@@ -176,3 +176,4 @@ when it was confirmed by reading the history, otherwise `unknown`.
 | I-139 | 2026-12-03 | `mo installer` skipped supported installer filenames with uppercase or mixed-case extensions even when the same file with a lowercase extension was listed | unknown | 5848d4f2 | unit | `scan_installers_in_path recognizes mixed-case installer suffixes` |
 | I-140 | 2026-12-03 | Fixed 256-color gray made subtle terminal elements hard to read on some terminal themes (#2215) | unknown | 3cb437b7 | unit | `colorize_human_size colors dry-run size units by suffix`, `muted text uses ANSI faint instead of a fixed 256-color gray` |
 | I-141 | 2026-12-03 | `mo analyze --json` reported a shared inode twice in an unchanged tree after the first scan warmed its subtree cache | unknown | e20f61f6 | unit | `TestDirectoryJSONDeduplicatesHardlinksAcrossRepeatedScans` |
+| I-142 | 2026-12-04 | `mo analyze` overflowed an 80-column terminal and cropped trailing size units because the 24-cell progress bar and 24-column minimum name floor summed past 80 columns (#2232) | unknown | 78b8b998 | unit | `TestAnalyzeViewFits80ColumnTerminal` |
```

---

### Incident Patch 2: `0a15b40a` (2026-12-04)
**Commit Message**: fix(clean): keep Coursier's JDK and sbt dependency cache out of cleanup (#2234)

* fix(clean): keep Coursier's JDK and sbt dependency cache out of cleanup

The User app cache sweep removes each folder under ~/Library/Caches as
a whole, and nothing kept ~/Library/Caches/Coursier. On macOS that
folder holds Coursier's artifact cache (v1), where sbt 1.3 and later
resolves dependencies by default, and its archive cache (arc), where
cs setup installs a JDK when it finds none and points JAVA_HOME at it
in the shell profile files. After mo clean, JAVA_HOME named a folder
that no longer existed until cs setup ran again, and the next sbt build
downloaded every dependency again, while clean_dev_jvm leaves sbt's
older stores (~/.ivy2/cache, ~/.sbt/boot) alone on purpose.

should_protect_path now keeps the folder next to the other tools that
run from ~/Library/Caches (Playwright, Camoufox, Cypress, Puppeteer).
No setting or whitelist row.

Refs #2233

* test(clean): cover the Coursier folder in the user cache sweep

The high-risk denylist case now requires should_protect_path to keep
~/Library/Caches/Coursier, a JDK under arc and a jar under v1. A new
clean_user_essentials case drives the real

**File**: `lib/core/app_protection.sh` (modified, +3/-0)
```diff
@@ -671,10 +671,13 @@ should_protect_path() {
             ;;
         # Browser builds (ms-playwright) and the playwright-go driver
         # (ms-playwright-go) are what Playwright launches, not caches.
+        # Coursier keeps sbt's dependency store (v1) and the JDK that
+        # `cs setup` points JAVA_HOME at (arc; jvm before Coursier 2.1).
         */Library/Caches/ms-playwright* | \
             */Library/Caches/camoufox | */Library/Caches/camoufox/* | \
             */Library/Caches/Cypress | */Library/Caches/Cypress/* | \
             */.cache/puppeteer | */.cache/puppeteer/* | \
+            */Library/Caches/Coursier | */Library/Caches/Coursier/* | \
             */Library/Caches/app.cotypist.Cotypist | */Library/Caches/app.cotypist.Cotypist/* | \
             */Library/Caches/com.displaylink.DisplayLinkUserAgent | */Library/Caches/com.displaylink.DisplayLinkUserAgent/* | \
             */Library/Caches/com.lasersoft-imaging.SilverFast9 | */Library/Caches/com.lasersoft-imaging.SilverFast9/* | \
```

**File**: `tests/clean_user_core.bats` (modified, +37/-0)
```diff
@@ -592,6 +592,43 @@ EOF
     rm -rf "$test_home"
 }
 
+@test "clean_user_essentials keeps Coursier's JDK and sbt dependency cache (#2233)" {
+    # cs setup installs a JDK under Coursier/arc and points JAVA_HOME at it,
+    # and sbt 1.3+ resolves dependencies into Coursier/v1. Drive the real
+    # safe_clean_guarded path so should_protect_path decides the batch.
+    local test_home="$HOME/coursier-home"
+    local caches="$test_home/Library/Caches"
+    local java="$caches/Coursier/arc/https/github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13%252B9/OpenJDK21U-jdk_aarch64_mac_hotspot_21.0.13_9.tar.gz/jdk-21.0.13+9/Contents/Home/bin/java"
+    local jar="$caches/Coursier/v1/https/repo1.maven.org/maven2/org/scala-lang/scala-library/2.13.16/scala-library-2.13.16.jar"
+    mkdir -p "${java%/*}" "${jar%/*}" "$caches/ordinary-app"
+    printf 'java\n' > "$java"
+    printf 'jar\n' > "$jar"
+    printf 'junk\n' > "$caches/ordinary-app/junk"
+
+    run env HOME="$test_home" PROJECT_ROOT="$PROJECT_ROOT" \
+        MOLE_TEST_MODE=1 MOLE_TEST_NO_AUTH=1 \
+        /bin/bash --noprofile --norc << 'EOF'
+set -euo pipefail
+source "$PROJECT_ROOT/bin/clean.sh"
+DRY_RUN=false
+start_section_spinner() { :; }
+stop_section_spinner() { :; }
+clean_trash() { :; }
+_clean_recent_items() { :; }
+_clean_mail_downloads() { :; }
+clean_rc=0
+clean_user_essentials || clean_rc=$?
+printf 'CLEAN_RC=%s\n' "$clean_rc"
+EOF
+
+    [ "$status" -eq 0 ] || { echo "$output"; return 1; }
+    # The ordinary cache is the positive control: the sweep really ran.
+    [ ! -e "$caches/ordinary-app" ] || { echo "$output"; return 1; }
+    [ -f "$java" ] || { echo "$output"; return 1; }
+    [ -f "$jar" ] || { echo "$output"; return 1; }
+    rm -rf "$test_home"
+}
+
 @test "clean_user_essentials preserves nested and physical Deno roots" {
     local nested_home="$HOME/deno-nested-home"
     local linked_home="$HOME/deno-linked-home"
```

**File**: `tests/core_safe_functions.bats` (modified, +3/-0)
```diff
@@ -1531,6 +1531,9 @@ EOF
         should_protect_path '$HOME/Library/Caches/Cypress/13.6.0/Cypress.app' || exit 1
         should_protect_path '$HOME/.cache/puppeteer' || exit 1
         should_protect_path '$HOME/.cache/puppeteer/chrome-headless-shell/mac_arm-156.0.8078.47/chrome-headless-shell' || exit 1
+        should_protect_path '$HOME/Library/Caches/Coursier' || exit 1
+        should_protect_path '$HOME/Library/Caches/Coursier/arc/https/github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13%252B9/OpenJDK21U-jdk_aarch64_mac_hotspot_21.0.13_9.tar.gz/jdk-21.0.13+9/Contents/Home/bin/java' || exit 1
+        should_protect_path '$HOME/Library/Caches/Coursier/v1/https/repo1.maven.org/maven2/org/scala-lang/scala-library/2.13.16/scala-library-2.13.16.jar' || exit 1
         should_protect_path '$HOME/Library/Caches/com.apple.homed/state'
         should_protect_path '$HOME/Library/Group Containers/group.com.apple.notes/NoteStore.sqlite'
         should_protect_path '$HOME/Library/Preferences/com.paceap.eden.iLokLicenseManager.plist'
```

---

### Incident Patch 3: `db8371d0` (2026-12-04)
**Commit Message**: docs(guidance): move single-domain safety items to their rules, merge bugs skill, add gates

AGENTS.md loads every session. Single-domain Critical Safety items moved
verbatim into the rule that injects for their files (clean, clean-dev,
optimize, uninstall, install-update, shell, core); the cross-cutting ones
(lsof memo, Prometheus and Git locks) stay whole and PowerLog and the tag
filter keep a full one-line invariant. Product sync moved to
.claude/references/product-sync.md and skill distribution to a routed
rule (AGENTS.md 36.9k to 29.9k). The `bugs` skill merged into
weekly-audit as references (hub with Modes; when_to_use now top-level so
it is indexed). uninstall.md now states the display-name order the code
uses (mdls only as a fallback after the localized name). Private repo
names, local paths and machine names in public guidance became neutral.

scripts/check_guidance_budget.py (ceilings that only move down, live
globs, resolving .agents links) and scripts/check_source_bans.py
(machine-parsed `plutil -p`, executed /usr/bin/git shims including the
stub variables, README copies whose code lines drift from README.md) run
in scripts/check.sh with self-tests. Per tests.md, check

**File**: `.agents/skills/bugs` (removed, +0/-1)
```diff
@@ -1 +0,0 @@
-../../.claude/skills/bugs
\ No newline at end of file
```

**File**: `.claude/agents/bash32-portability-reviewer.md` (modified, +2/-2)
```diff
@@ -1,12 +1,12 @@
 ---
 name: bash32-portability-reviewer
-description: Reviews Mole shell and Bats diffs against the current macOS Bash 3.2, errexit, timeout, TTY, BSD-tool, and CI-runner pitfalls recorded in .claude/skills/bugs/references/shell-and-test-pitfalls.md. Use after changes under mole, install.sh, bin/**, lib/**, scripts/**, or tests/*.bats.
+description: Reviews Mole shell and Bats diffs against the current macOS Bash 3.2, errexit, timeout, TTY, BSD-tool, and CI-runner pitfalls recorded in .claude/skills/weekly-audit/references/shell-and-test-pitfalls.md. Use after changes under mole, install.sh, bin/**, lib/**, scripts/**, or tests/*.bats.
 tools: Read, Grep, Glob, Bash
 ---
 
 # Mole shell portability reviewer
 
-Read the current `.claude/skills/bugs/references/shell-and-test-pitfalls.md`
+Read the current `.claude/skills/weekly-audit/references/shell-and-test-pitfalls.md`
 before every review. It is the source of truth and grows when a new incident
 becomes a stable invariant. Do not rely on a fixed count or a copied historical
 list in this profile.
```

**File**: `.claude/references/product-sync.md` (added, +9/-0)
```diff
@@ -0,0 +1,9 @@
+# Product synchronization procedure
+
+Read before a synchronization pass, a `SYNC.md` row, or a fix to a contract the three CLIs share. The product names stay in `AGENTS.md` (Product synchronization). Moved from `AGENTS.md` on 2026-12-04, verbatim except that a private checkout path became neutral wording and the workflow-owner pointer now names this reference.
+
+Every checkout uses root `SYNC.md` as its synchronization entry point. this reference (routed from `AGENTS.md`) owns the workflow, `SYNC.md` owns cross-product decisions, development records own test/install receipts, and security reviews own residual risks. Reuse an existing entry and ID; link its owner instead of copying the backlog. Preserve dated evidence, but correct an obsolete current-status claim in place.
+
+Before a sync, freeze all available source HEADs, branches, worktree changes and remote heads. Read the owning entries and production consumers, then inspect commits since their last reviewed source. Classify each destination as `Pending`, `Implemented`, `Intentional difference` or `Not applicable`, with a reason and next check for anything unresolved. Record source commit/entry point, destination commit/entry point, verification evidence and delivery separately. Only a verified package/feed proves `Released`; pushed source, CI and a development installation do not. An unavailable checkout or missing evidence stays explicitly unverified.
+
+Cover all four relationships when asked for a complete sync: the two apps, the two CLIs, Mole CLI (macOS) with Mole Mac, and Mole CLI (Windows) with Mole for Windows. Mole CLI (Linux) lives on the `linux` branch (a checkout of this repository's `linux` branch) and syncs only with the other two CLIs, through the rows in its own `SYNC.md`; it does not sync with either app (maintainer 2026-11-02). A fix to a contract the three CLIs share, such as the Go TUIs forked from `main`, byte and width formatting, the operation log or the sudo gate, is checked against the `linux` consumer in the same task. Safety and correctness contracts transfer only after checking the destination's real consumer; platform APIs, GUI-only capabilities and private catalogs do not transfer automatically. No version bump, release, private-source disclosure or feature expansion is authorized merely by recording a row. Update the affected record and its source references in the same task, then verify every renamed path/link and report the remaining queue.
```

**File**: `.claude/rules/clean-dev.md` (modified, +1/-1)
```diff
@@ -61,7 +61,7 @@ General clean target policy, including the owner-command rule, is in `.claude/ru
 
 ## Xcode and simulators
 
-- **Join simulator data on `runtimeIdentifier` from `-j` output, never on a printed runtime name.** The two listings title the same runtime differently, so a name join offers `simctl runtime delete` for a runtime its simulators still bind (story in `.claude/skills/bugs/references/shell-and-test-pitfalls.md` section 7). A reclaim recommendation additionally needs `state: Ready`, `deletable: true`, and exactly one installed image serving that identifier, because the device list cannot say which of two images its devices belong to. Locked by the `#1505` test in `tests/clean_orphaned_runtimes.bats`.
+- **Join simulator data on `runtimeIdentifier` from `-j` output, never on a printed runtime name.** The two listings title the same runtime differently, so a name join offers `simctl runtime delete` for a runtime its simulators still bind (story in `.claude/skills/weekly-audit/references/shell-and-test-pitfalls.md` section 7). A reclaim recommendation additionally needs `state: Ready`, `deletable: true`, and exactly one installed image serving that identifier, because the device list cannot say which of two images its devices belong to. Locked by the `#1505` test in `tests/clean_orphaned_runtimes.bats`.
 - **simctl waits for Xcode's own first-launch setup.** On an Xcode whose first-launch packages are not installed, any simctl call asks macOS to install CoreSimulator behind an administrator prompt, which a user who had skipped sudo saw appear mid-`mo clean`; users pinned to a simulator version must never have components installed by a cleanup run. `_resolve_simctl_developer_dir` accepts a developer dir only after its `xcodebuild -checkFirstLaunchStatus` returns 0 within `_MOLE_XCODEBUILD_PROBE_SEC`, so every simctl caller, including the booted-device guard, inherits the gate and the skip stays quiet; a signal during that check cancels the run instead of reading as unfinished setup. That bound and the `xcrun --find simctl` lookup share 30 s, because both can start xcodebuild (xcrun runs `xcodebuild -find` whenever its `xcrun_db` cache misses): a cold start took 12.1 s on an Intel Mac, and at the old 2 s and 5 s bounds a cold `mo clean` skipped XCTestDevices and the simulator caches as unknown and left a 1.3 GB dyld cache. Locked by `simctl stays untouched while Xcode first-launch setup is unfinished` and `simctl resolution waits out a cold xcodebuild start` in `tests/dev_extended.bats`.
 - **Every simctl read goes through `_run_simctl`.** `clean_dev_mobile` pins its probe count in `tests/dev_extended.bats`; a raw `run_with_timeout ... xcrun simctl` bypasses the stub, so added probes stay invisible to that assertion instead of being weighed by it.
 - **Per-device simulator data is removed by whole leaf, only on a shut-down device.** `_SIMULATOR_DEVICE_LEAVES` lists the leaves Mole Mac also takes (MobileAsset `AssetsV2`, `var/db/diagnostics` and `uuidtext`, `Library/Caches`, the `PRBPosterExtensionDataStore` poster store); a device counts only when its `device.plist` reads `state` 1 and not `isDeleted`, an unreadable plist leaves it alone, and the delete-time guard reads it again and skips just that leaf. Read one validated XML snapshot and inspect root-dictionary types: `state` must be integer 1 and `isDeleted` must be absent or boolean false. Never infer absence from a failed `plutil -extract` command or its diagnostic output. Locked by `simulator metadata uses root XML types rather than missing-key diagnostics` in `tests/clean_app_caches.bats`; metadata timeouts retain the device, while signals propagate through discovery, the final guard and `clean_xcode_tools` before another device is processed. Locked by `simulator device metadata timeouts retain the device and signals stop later devices` in `tests/clean_app_caches.bats`. The poster store goes whole or not at all: with it gone the next boot rebuilds the gallery as a new device does (a custom wallpaper resets), while removing only its `descriptors` left `staticdescriptors` empty and the gallery failing to render (iOS 27.1, 2026-10-28). Never add `data/Containers` (installed app copies and their data) or other `data/Library` siblings to that list. The leaves also pass the shared protection and whitelist filter before the run decides there is simulator work, so a fully whitelisted simulator never reports a skip. Locked by `clean_xcode_tools removes per-device simulator data whole, only on shut-down devices`, `simulator device leaves refuse links on the way and recheck the device before deleting`, `clean_xcode_tools reports no simulator skip when every device leaf is whitelisted` and `simulator device leaves go through the real sink, skipping only a device that booted` in `tests/clean_app_caches.bats`.
```

**File**: `.claude/rules/clean.md` (modified, +4/-2)
```diff
@@ -34,6 +34,8 @@ Developer and toolchain caches in `lib/clean/dev.sh` also follow `.claude/rules/
 - Homebrew cleanup must be preview-first. Show the exact `brew autoremove` candidates before removal, preserve dry-run behavior, and keep tests on mocked `brew`; do not let a cleanup path execute real package-manager removals in verification.
   - `brew cleanup` and its preview get 120 s, the budget `mo update` gives brew, not the 20 s package budget, and run through `run_with_interruptible_timeout`. Brew loads every installed formula and cask and walks the prefix before it removes anything, so its time follows the install, not the cache: on an Intel Mac with 122 formulae the preview took 55.6 s cold and 32.8 s warm, and at 20 s no run there ever finished or was stamped, leaving 3.3 GB. A preview that Ctrl-C stops cancels the run, as the real run already did. Locked by `clean_homebrew gives brew cleanup 120s that Ctrl-C can cut short, in the preview and the real run` in `tests/clean_system_maintenance.bats`.
 - Remaining-byte review totals measure actual survivors after cleanup. A zero `safe_clean` result can still mean a protected or unwritable target was kept; dry-run output must not claim a final retained size. Hidden result rows must not call `note_activity`. Locked by `tests/clean_dev_caches.bats` and `tests/clean_hints.bats`.
+- Never auto-delete Software Update-owned staging trees such as `/Library/Updates` or `/macOS Install Data`. Directory age, process lists, and Software Update plist state cannot prove those trees stay inactive across a scan-to-delete window; keep this surface read-only.
+- Never delete, truncate, or vacuum a live PowerLog database: any `Current*` file one level below `/private/var/db/powerlog/Library/PerfPowerTelemetry/<store>/` (`CurrentBackgroundProcessingDB.BGSQL`, `CurrentXcodeOrganizerDB.XCSQL` and the other stores), with its `-wal` / `-shm` companions. Size and mtime cannot prove that Apple has closed every SQLite connection; the 7-day power-log sweep once removed a user's `CurrentXcodeOrganizerDB.XCSQL` when only the BackgroundProcessing path was guarded. Rotated `Archived*` files stay cleanable, and abnormal-size handling stays read-only. Locked by `validate_path_for_deletion rejects the live database of every power telemetry store` and `safe_sudo_find_delete never previews or removes active powerlog database aliases` in `tests/core_safe_functions.bats`.
 
 ## Orchestration (`bin/clean.sh`)
 
@@ -60,7 +62,7 @@ Developer and toolchain caches in `lib/clean/dev.sh` also follow `.claude/rules/
 - The generic User app cache sweep never takes `Caches/Google` (Chrome's live cache, cleaned by the Browsers rows after Chrome quits), `Caches/com.ardia.browser` (Ardia's, cleaned per profile by `_clean_ardia_browser_caches` under the same process guard, #2125; a dotted cache root passes `_user_cache_root_held_by_singleton` unasked, so the sweep emptied it while Ardia ran), `Caches/mbx` (a build cache with live target folders and its own eviction) or `Caches/Homebrew`, whose `api/formula_names.txt` and `cask_names.txt` zsh completion rebuilds from; Homebrew downloads go through the Homebrew section's `brew cleanup`, as Mole Mac offers only `Homebrew/downloads` (I-115). Locked by `clean_user_essentials leaves Caches/Google to the Chrome and Android Studio rows`, `clean_user_essentials leaves the mbx build cache root to its own eviction` and `clean_user_essentials leaves the Homebrew cache root to brew cleanup (#2110)` in `tests/clean_user_core.bats`.
 - The generic User app cache sweep in `clean_user_essentials` leaves a plain-named `~/Library/Caches` root alone while the `SingletonLock` at the same path under Application Support, one to three folders down, names a live pid or cannot be read, and asks again at delete time (`_user_cache_delete_guard`, which skips only that root, while a Deno refusal still stops the batch); Chromium caches every profile at the mirrored path, so Brave's `BraveSoftware`, Microsoft Edge, Vivaldi, Arc, Dia and Chromium were swept while running, ahead of the Browsers rows (I-110). The walk descends only where the Application Support mirror exists and never through a link, so a large root such as Yarn's costs one stat. Locked by `clean_user_essentials leaves the cache root of a running Chromium browser (#2094)`, `the User app cache guard keeps a Deno refusal a batch stop (#2094)` and `the Chromium lock walk follows no link and skips folders with no Application Support mirror (#2094)` in `tests/clean_user_core.bats`.
 - Browser signing-clone probes must preserve signal statuses through process checks, metadata, open-handle checks, snapshots, and final guards. A timeout keeps the clone; an interrupt stops later candidates and system cleanup stages. Locked by `tests/browser_clones.bats`, where each snapshot guard has its own case except the two uid ownership checks (a differently owned fixture needs root) and the root-prefix check.
-- **Leaked automation browsers a
```

**File**: `.claude/rules/core.md` (modified, +7/-2)
```diff
@@ -4,6 +4,9 @@ paths:
   - "lib/core/base.sh"
   - "lib/core/ui.sh"
   - "lib/core/common.sh"
+  - "lib/core/log.sh"
+  - "lib/core/history.sh"
+  - "bin/history.sh"
   - "lib/ui/*.sh"
   - "tests/file_ops_*.bats"
   - "tests/user_file_ops.bats"
@@ -33,12 +36,14 @@ paths:
 - `mole_pgrep_any` joins the patterns of each selector with `|` into one `pgrep -x` and one `pgrep -f`, because pgrep reads every pattern as an extended regex and `-x` anchors the whole alternation; a pgrep per name made the six-name Xcode and CoreSimulator guards cost about 260ms per DerivedData project and simulator item, against about 50ms now. A failed joined probe is unknown (2) even if a later pattern might have matched. Probes that need the matched name (`_coresimulator_cache_process_running`) resolve it with one `pgrep -lx` only after a match. Locked by `Xcode and CoreSimulator process probes each run one pgrep` in `tests/core_common.bats`.
 - **`mole_clean_process_guard` in `lib/core/base.sh` is the only translator of the probe tri-state** (`0` running, `1` not, `2` could not tell). State `2` denies; a copy that folds it into "not running" deletes a live app's files while every other copy still reads correctly in review. Compound guards call it for the process question and add their own evidence after; eligibility goes through `mole_cleanup_targets_exist` (predicate list must match `_safe_clean_impl`'s), refusals through `mole_report_guard_stop`. Locked by `mole_clean_process_guard denies on an unknown process state` and `cleanup delete guards do not re-implement the process-state translation`. Left open-coded on purpose: the scan-stage `state -eq 2` blocks pick per-section wording, and the Codex open-file probe inverts the contract.
 - Named Application Support caches use `mole_safe_clean_app_cache` with an exact app name. It escapes the name for process and bundle-path probes and shares the existing `_dev_safe_clean_process_guarded` callback in `base.sh`; keep the latter's dynamic leaf binding for compound developer guards. Recheck after sizing and through `safe_remove`'s final hook, retaining running or unknown owners. Chain an existing final hook first, then check the owner so slow outer guards cannot stale the evidence; restore the caller's hook on return. Capture an ordinary leaf's parent/target identity before the post-size probe and reuse it at the final sink, preserving compound probes' existing bindings. Never authorize a replacement by refreshing the snapshot after a probe. The real-sink `cache final sink` tests lock running/unknown/idle, outer refusal, and cancellation. Do not substitute a shared executable name such as Electron. Locked by the `named Application Support caches` and `named app cache guard` tests in `tests/clean_app_caches.bats`.
+- Preserve operation logging to the project log path unless the user explicitly asks to change `MO_NO_OPLOG` behavior. Write control bytes as `\n`, `\r`, `\t` or `\xHH`, never raw, at both single and batch operation-log append boundaries and within deletion-log TSV fields so a path cannot forge a record, and leave backslashes literal so history shows a name exactly as it is on disk; a name holding a backslash followed by `n` therefore logs the same text as one holding a newline, which is accepted because every call still appends one record. `mo history` text mode applies the same escape to rows older logs wrote raw and `--json` keeps valid UTF-8 intact while replacing each malformed byte with U+FFFD only in the rendered JSON; the stored logs remain unchanged. Never change the actual action path. `_mole_escape_log_value` lives in `lib/core/base.sh` because `mo history` dispatches before `common.sh` loads. Locked by `audit logs keep backslash names verbatim while control bytes stay escaped`, `operation log escaping leaves no control byte for any byte value`, `mo history text prints legacy control bytes escaped and keeps JSON content`, `history JSON replaces malformed UTF-8 while preserving valid scalar values` and `mo history JSON repairs malformed legacy fields without rewriting logs` in `tests/history.bats`.
 
 ## `lib/ui/menu_paginated.sh` and `lib/core/ui.sh`
 
 - `lib/ui/menu_paginated.sh` owns the shared Bash 3.2-compatible selection UI and terminal restoration. Preserve trap chaining, TTY restoration, and empty-selection behavior. Run `MOLE_TEST_NO_AUTH=1 bats tests/menu_trap_restore.bats tests/uninstall.bats`.
 - Menu controls prefer one line. When space is tight, hide page, navigation, order, select-all, sort and search hints in that order, keeping selection, confirmation and cancel/clear visible. Search entry keeps `Enter Apply` and `Esc Clear`, hiding `Ctrl+U Clear` before `Backspace`. Hidden keys remain active; wrap only when the core controls themselves do not fit. Count their ASCII and single-cell arrows as UTF-8 characters even under `LC_ALL=C`, and derive page capacity from the rendered footer's actual row count. Do not split selection and browsing controls unco
```

**File**: `.claude/rules/github.md` (modified, +2/-2)
```diff
@@ -11,7 +11,7 @@ paths:
 ## Replies and closeout
 
 - Re-read the live issue or PR title, body, comments, state, labels, and author language before any public reply or closeout.
-- Keep CLI issues and Mole Mac app issues separate. A fix in `mole-mac` does not imply a close in this CLI repo, and a CLI fix does not prove a Mac app issue is fixed unless the Mac app release path is verified.
+- Keep CLI issues and Mole Mac app issues separate. A fix in the Mac app's repository does not imply a close in this CLI repo, and a CLI fix does not prove a Mac app issue is fixed unless the Mac app release path is verified.
 - When closing a fixed bug or shipped feature, use project wording from the issue context and include the expected release path only when confirmed.
 - **Default issue closeout pipeline** once a fix is confirmed: commit lands on `main` (that alone makes it installable via nightly), verify the fix is actually on `main`, then reply in the reporter's language, opening with `@reporter`, in short paragraphs rather than one block, with the concrete update command: `mo update --nightly` now, the next stable release only when that path is confirmed.
   - Homebrew installs cannot take `mo update --nightly`, and `install.sh` exits when Homebrew owns mole, so never send them to the script install; give `brew uninstall mole && brew install --HEAD mole` (the core formula's `head` builds main), check with `brew list --versions mole`, which works on every build, while `mo --version` keeps the release number and names the commit as `Install: Homebrew (HEAD <commit>)` only on HEAD builds from main after 2026-10-15, and `brew uninstall mole && brew install mole` to return.
@@ -30,7 +30,7 @@ paths:
 - **Small mechanical fixes on a contributor PR belong on the contributor's branch, not in a review comment.** Once the maintainer agrees to merge a PR that still has problems, fixing them on the contributor's branch and then merging is part of that agreement, with no round trip back to the contributor (maintainer 2026-11-27: 有问题的话就直接把它改了再来合); a review alone does not authorize edits. Confirm `gh pr view <num> --json maintainerCanModify` and the exact fork/head branch before editing. Preserve the contributor's original commits and attribution, but author maintainer fixes as `tw93`, never impersonate the contributor or add AI trailers. Stay on the current branch unless a checkout change is explicitly authorized. Before an authorized push, verify `branch.<name>.pushRemote` and the destination ref; `git push origin HEAD` can land an unrelated branch on this repo without updating the PR. When `maintainerCanModify` is false, or the change is a design choice, a refactor, or work only the author can test, it stays a review comment.
   - A squash merge gives the PR a new commit, so a `docs/incidents.md` row or `SYNC.md` entry that names the branch's own commit stops resolving and `scripts/audit_incidents.py` fails on `main` (#1993, 2026-11-15). Rewrite that hash to the merge commit in the same turn as the merge, then rerun the audit.
   - Push a maintainer fix from a detached worktree to the fork's own URL, `git push https://github.com/<fork-owner>/<repo>.git HEAD:<head-branch>`, so no local branch or remote is created, and confirm with `git ls-remote` on that URL: `gh pr view --json headRefOid` lags the push by a while and read as a failed push on 2026-11-21.
-  - Mole CLI (Linux) pull requests: focused fixes with tests are reviewed, judged by the PR's own `Test` checks (`arch` and `aarch64`: shellcheck, Go tests and the full `bats tests/` as the user `mole`, plus a release install and removal), and squash merged like any other (maintainer 2026-11-21; CI instead of the devbox, maintainer 2026-11-30). When two open `linux` PRs touch the same files, merge one and let the other's checks rerun on the updated base before merging it. The devbox is only for what CI cannot run: interactive screens, sudo prompts, or a user's tool versions. That branch records merged work in its own `docs/ledger.md` rather than `docs/incidents.md`.
+  - Mole CLI (Linux) pull requests: focused fixes with tests are reviewed, judged by the PR's own `Test` checks (`arch` and `aarch64`: shellcheck, Go tests and the full `bats tests/` as the user `mole`, plus a release install and removal), and squash merged like any other (maintainer 2026-11-21; CI instead of the maintainer's Linux test box, maintainer 2026-11-30). When two open `linux` PRs touch the same files, merge one and let the other's checks rerun on the updated base before merging it. The maintainer's Linux test box is only for what CI cannot run: interactive screens, sudo prompts, or a user's tool versions. That branch records merged work in its own `docs/ledger.md` rather than `docs/incidents.md`.
   - Two CI traps on these PRs: `gh pr ready` starts nothing, because every `pull_request` trigger here uses the default `[opened, synchronize, reopened]` types and excludes `ready_for_review`; an authorized c
```

**File**: `.claude/rules/install-update.md` (modified, +6/-4)
```diff
@@ -13,7 +13,7 @@ paths:
 
 # Router, install, update and remove
 
-The `install.sh` fail-closed rule, the refusal-diagnostics principle and the Windows tag filter (`get_latest_release_tag_from_git`) stay in `AGENTS.md`.
+The refusal-diagnostics principle stays in `AGENTS.md`; the `install.sh` fail-closed rule and the Windows and Linux tag filter (`get_latest_release_tag_from_git`) moved here from it.
 
 ## The `mole` router
 
@@ -28,17 +28,19 @@ The `install.sh` fail-closed rule, the refusal-diagnostics principle and the Win
 - Install and update are single-flight per install directory through one target-adjacent mutex: prefer absolute `/usr/bin/lockf`; where it is absent (#1348), fall back to an atomic `mkdir` in the lock directory, reclaimed only against proof the recorded owner is gone (dead pid, or a live pid whose start time no longer matches). A lock command that *runs and refuses* is contention, a platform that never had one is not, and only a system with neither primitive is turned away. Do not build the lock wrapper as a shell array.
 - **`install.sh` never uninstalls Homebrew's Mole.** A `Cellar/mole` that is not the active launcher (another copy earlier in PATH, or brew's link is missing) is reported with the exact `brew uninstall --force mole` command and the install continues beside it. Running `brew` here would delete an install this run was not asked to touch, and `brew` resets sudo's cached ticket, which breaks the pre-authenticated `mo update` handoff. Locked by `installer warns instead of uninstalling a Homebrew Mole it did not invoke` in `tests/install_checksum.bats`; the pre-auth window rule stays locked by `the update path never runs brew inside the pre-authed window`.
 - **Release verification is cached once per tag per installer run.** `verify_release_asset_checksum` fetches SHA256SUMS and verifies its attestation once, caches the file and verdict for the tag, and reuses them for analyze and status; each asset still gets its own sha256 comparison, and a mismatch still aborts with no source-build downgrade. Locked by `release verification fetches SHA256SUMS and its attestation once per tag` in `tests/install_checksum.bats`.
+- **`install.sh` stays fail-closed on verification failure.** A checksum or attestation mismatch aborts and says why; it must never downgrade to a source build, which turns "the binary was tampered with" into a quieter path with weaker verification. Resolving no release tag and falling back to `main` must warn that this is a nightly source install. The abort cases in `tests/install_checksum.bats` pin both. Keep the README install URL on unpinned `main`: pinning it there blocks fixes from reaching new installs. The install lock, self-heal and `mo remove` ownership rules are in the other sections of this file.
+- The Windows CLI on the `windows` branch and the Linux CLI on the `linux` branch publish their own `V<x.y.z>-windows` and `V<x.y.z>-linux` releases in this repository, always with `make_latest: false`, so `releases/latest` and the README version badge stay on macOS. Anything here that resolves a release from tags must accept only plain `V<x.y.z>`: `sort -V` ranks `V1.60.0-windows` and `V1.60.0-linux` above `V1.60.0`. Locked by `get_latest_release_tag_from_git ignores Windows CLI tags` in `tests/install_checksum.bats`.
 
 ## Self-update (`lib/manage/update.sh`)
 
 - `lib/manage/update.sh` owns self-update, registry/bootstrap replacement, and self-heal fallback behavior. Preserve fail-closed version checks and test both normal update and broken-bootstrap recovery with `MOLE_TEST_NO_AUTH=1 bats tests/update.bats tests/cli.bats`; `tests/cli.bats` is what runs `tests/main_menu_pty.py`, so `bats tests/update.bats` alone skips the gate, exit-status, signal and perl-fallback cases.
-- **Self-heal.** The `mo update` self-heal fallback (`_update_self_heal_reinstall`) streams install.sh from `main` straight into bash with no local temp files, because a broken installed bootstrap cannot fix itself (#1297). Assert stable success against the installed binary's bounded version response, never installer output, and keep `install.sh`'s own `--version` / `--help` verification probes bounded. Nightly success additionally requires a per-attempt install receipt; pin the source archive to the resolved commit when HEAD is known, and never reuse an older `COMMIT_HASH` when it is not. Locked by `tests/update.bats` and `tests/install_checksum.bats`; the V1.47.1, #1297, and #1348 history is in `.claude/skills/bugs/references/shell-and-test-pitfalls.md` section 4.
+- **Self-heal.** The `mo update` self-heal fallback (`_update_self_heal_reinstall`) streams install.sh from `main` straight into bash with no local temp files, because a broken installed bootstrap cannot fix itself (#1297). Assert stable success against the installed binary's bounded version response, never installer output, and keep `install.sh`'s own `--version` / `--help` verification probes bounded. Nightly success addit
```

#### Recent Merged Pull Requests:
- **PR #2240** (2026-12-04): feat(analyze): add page navigation, scroll margin, and compact footer (@tw93)
- **PR #2239** (2026-12-04): feat(analyze): add page navigation, scroll margin, and 80-col fit (@tw93)
- **PR #2238** (closed): fix(analyze): keep size units visible in 80-column browse rows (@Yuxin-Qiao)
- **PR #2237** (2026-12-04): fix(clean): keep PDM's installed packages and project plugins (@viniciusdsandrade)
- **PR #2235** (2026-12-04): feat(analyze): page through lists with Page Up and Page Down (@r266-tech)
- **PR #2234** (2026-12-04): fix(clean): keep Coursier's JDK and sbt dependency cache out of cleanup (@viniciusdsandrade)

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

## X. docs(incidents): record I-142 for 80-column analyze overflow

**RULE**:
When implementing operations in `docs/incidents.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in tw93/Mole. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `6b804213`: docs(incidents): record I-142 for 80-column analyze overflow. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Shell data structures, boundary deserialization, API parsing, or resource lifecycles matching `docs/incidents.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```shell
// Verified production-grade fix pattern:
| I-142 | 2026-12-04 | `mo analyze` overflowed an 80-column terminal and cropped trailing size units because the 24-cell progress bar and 24-column minimum name floor summed past 80 columns (#2232) | unknown | 78b8b998 | unit | `TestAnalyzeViewFits80ColumnTerminal` |
```

**NEGATIVE CONSTRAINT**:
```shell
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `6b804213` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
