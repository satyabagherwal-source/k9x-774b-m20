# Domain G — Architecture Intelligence: Architecture Intelligence: tw93-mole-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "tw93-mole-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-11-30T21:06:30.417Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-tw93-mole-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [tw93-mole-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-11-30T21:06:30.417Z`  
> **Learning ID**: `LEARN-EVO-tw93-mole-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), A (Human & Need Intelligence), H (Technical Construction Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), L (Deployment & Operations Intelligence), I (Content & Information Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 60%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from tw93-mole-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/tw93-mole-learnings.md`  
> **Source**: github ([https://github.com/tw93/Mole](https://github.com/tw93/Mole))  
> **Source Version**: `7e6c7545`  
> **License**: GPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-11-30T21:06:17.716Z  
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
> **Harvest Timestamp**: 2026-11-30T21:06:17.711Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `tw93/Mole`
- **Description**: 🐹 Open-source Mac and PC cleaner. Keep your machine clean, light, and running like new. Fast CLI, plus native Mac and Windows apps.
- **Primary Language / Ecosystem**: Shell
- **Discovered Manifests / Configurations**: go.mod, README.md
- **Stars / Engagement**: 76709 stars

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
const cacheSchemaVersion = 14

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
	_ = storeOverviewMeasurement(path, cacheEntry.TotalSize, cacheEntry.State != scanComplet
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
	colorGray       = "\033[0;38;5;244m"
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

func coloredProgressBar(value, maxValue int64, percent float64) string {
	if value <= 0 || maxValue <= 0 {
		return strings.Repeat(" ", barWidth)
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
	// value * barWidth * 8 overflows int64 at 42.7 PB and wraps negative, which
	// reaches strings.Repeat with a negative count and panics. float64 carries
	// far more precision than 192 distinct lengths need.
	eighths := max(int64(math.Round(float64(value)/float64(maxValue)*float64(barWidth)*8)), 0)
	full := int(eighths / 8)
	remainder := int(eighths % 8)
	if full >= barWidth {
		return barColor + strings.Repeat("█", barWidth) + colorReset
	}

	if full == 0 && remainder == 0 {
		// Under an eighth of a cell there is no honest length left to draw, but
		// the row still holds a real value and an empty column reads as a
		// rendering fault. A gray tick holds the place without competing with
		// the bars above it, which is what the old colored sliver did: stacked
		// down a long tail it formed a bright vertical rule over the least
		// significant rows.
		return colorGray + subCellBlocks[1] + strings.Repeat(" ", barWidth-1) + colorReset
	}

	var bar strings.Builder
	bar.WriteString(barColor)
	bar.WriteString(strings.Repeat("█", full))
	drawn := full
	if remainder > 0 {
		bar.WriteString(subCellBlocks[remainder])
		drawn++
	}
	bar.WriteString(strings.Repeat(" ", barWidth-drawn))
	bar.WriteString(colorReset)
	return bar.String()
}

// Width and truncation share the terminal library's grapheme rules, including
// combining accents, halfwidth kana, CJK punctuation and joined emoji.
func displayWidth(s string) int { return ansi.StringWidth(s) }

// calculateNameWidth computes name column width from terminal width.
func calculateNameWidth(termWidth int) int {
	const fixedWidth = 61
	available := termWidth - fixedWidth

	if available < 24 {
		return 24
	}
	if available > 60 {
		return 60
	}
	return available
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
- **Issue #2139** (2026-11-28): **[BUG] mo uninstall lists applications from another macOS volume**
  *Symptoms*: I have two macOS installations on my internal storage: 	•	macOS Sequoia 	•	macOS 27 When I run mo uninstall while booted into macOS 27, Mole also lists applications that are installed on the Sequoia volume and are not installed in the currently running system.  Expected behavior: mo uninstall should only list applications belonging to the currently running macOS installation, or clearly distinguish applications installed on other macOS volumes.  Actual behavior: Applications from the other macOS installation are included in the uninstall list. This could lead to accidentally uninstalling applications from an inactive macOS installation.  Environment: 	•	macOS: 27 	•	Internal storage: two macOS volumes (Sequoia and macOS 27) 	•	Mole version: 1.75.0
  **Post-Mortem & Fix Analysis**:
  > @kde31 You can check which apps Mole found on the Sequoia volume before selecting anything. With `jq` installed, this read-only command lists the bundle paths on mounted volumes:  ```sh mo uninstall --list | jq -r '.[] | select(.path | startswith("/Volumes/")) | .path' ```  I traced this to [application discovery in 1.75.0](https://github.com/tw93/Mole/blob/V1.75.0/bin/uninstall.sh#L532-L562). It includes each readable `/Volumes/*/Applications` directory. I tested the duplicate filter with three synthetic rows: two copies of Shared.app collapsed to the copy in `/Applications`, while OnlyThere.app on the Sequoia volume stayed in the list. The interactive picker has the path available but leaves it out of the displayed row.  I suggest showing the volume name on those rows, for example `OnlyThere (Sequoia)`. That would also help people who deliberately keep apps on another disk, and would preserve the existing scan that protects shared leftovers when a second copy exists. 
  > @kde31 Thanks for reporting this. Mole looks for apps in the `Applications` folder of every mounted volume, for people who keep apps on an external disk, and it did not tell a second macOS installation apart from such a disk. It now skips a volume that holds another macOS system, so only the apps of the Mac you are booted into are listed, while apps on an ordinary external disk still show up.  It is on main: `mo update --nightly`, or `brew uninstall mole && brew install --HEAD mole` if Homebrew installed it. Please reopen if the Sequoia apps still appear in `mo uninstall` after that. 

- **Issue #2130** (2026-11-30): **[BUG] Takes forever on orphaned system services, times out**
  *Symptoms*: ## Before submitting  Run `mo update` to install the latest stable version, then check `mo --version`. Reproduce the problem with that version. If updating itself fails, report that failure and your installed version.  - [x] I updated and reproduced the problem, or this report explains why I cannot update.  ## Describe the bug  Orphaned system services always times out. I manually removed the timeout and found that it takes about 5 minutes, only to come back and say it removed nothing (with 3 'protected' services).  ## Steps to reproduce  1. Run command: `mo clean` 2. Wait for it to get to orphaned system services 3. Watch it time out  ## Expected behavior  It shouldn't take this long—I'm not sure why it does.  Please do let me know if you need more info on my system, since I'm really not sure what the cause of this is.  ## Debug logs  <details> <summary>Debug output</summary>  ```text ➤ App leftovers   ⠖ Scanning installed apps...[DEBUG] Using cached app list, age: 264s [DEBUG] Found 246 active/installed apps [DEBUG] PERF [cleanup step: clean_orphaned_app_data] 0.331s   ⠲ Scanning orphaned system services...[DEBUG] Found 6 orphaned system services   ⠴ Checking orphaned system services...Path validation: protected path skipped: /Library/LaunchDaemons/com.adobe.ARMDC.SMJobBlessHelper.plist [DEBUG] Skipped sudo remove for protected path: /Library/LaunchDaemons/com.adobe.ARMDC.SMJobBlessHelper.plist [DEBUG] Skipping protected orphaned service: /Library/LaunchDaemons/com.adobe.AR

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

### Incident Patch 1: `01cb7ab9` (2026-11-30)
**Commit Message**: fix(clean): refresh changed launchd registration references (#2147)

The orphaned-service reference memo from 2e2f3342 keyed entries on whole-second mtime and the registration path, so a same-size rewrite within one second or a changed symlink target could reuse an old Program value before a sudo removal. It now uses subsecond times, reads linked registrations afresh, confirms the file stayed stable while it was read, and reuses the helper identity within one scan.

Verified: the three re-read regressions fail before this change; the clean_apps area and the full suite with this batch.
Rollback: git revert this commit.

**File**: `lib/clean/apps.sh` (modified, +31/-26)
```diff
@@ -1915,14 +1915,9 @@ clean_orphaned_system_services() {
         orphaned_count=$((orphaned_count + 1))
     }
 
-    # What each registration names as its program, remembered for this run
-    # under the plist's path and identity (device, inode, mtime, size). Every
-    # helper asks about every registration, at listing and again before
-    # removal, and each answer is two or more sudo PlistBuddy reads: three
-    # Adobe helpers on a Mac with many registrations ran the whole step to its
-    # 60 second limit and removed nothing (#2130). A registration that is new,
-    # replaced or rewritten has another identity and is read again, so the
-    # scan still sees every change; only conclusive answers are remembered.
+    # Every helper asks about every registration at preview and removal.
+    # Re-reading each unchanged plist repeatedly exhausted the section's
+    # 60-second budget (#2130), so memoize conclusive, stable reads per run.
     _ORPHAN_REFERENCE_MEMO_KEYS=()
     _ORPHAN_REFERENCE_MEMO_VALUES=()
 
@@ -1935,6 +1930,11 @@ clean_orphaned_system_services() {
         local deadline="$2"
         local service_cleanup_deadline="$deadline"
         local reference_scan_file=""
+        local helper_identity=""
+        # A same-size rewrite can keep the same whole-second mtime. A
+        # symlink's metadata does not describe what PlistBuddy reads.
+        local registration_stat_format='%d:%i:%Fm:%Fc:%z:%HT'
+        local regular_registration_identity='^[0-9]+:[0-9]+:-?[0-9]+\.[0-9]{9}:-?[0-9]+\.[0-9]{9}:[0-9]+:Regular File$'
 
         if ! reference_scan_file=$(create_temp_file 2> /dev/null); then
             return 2
@@ -1975,8 +1975,10 @@ clean_orphaned_system_services() {
                 local referenced_binary=""
                 local binary_rc=0
                 local memo_key="" memo_identity="" memo_index=0 memo_hit=false
-                memo_identity=$(/usr/bin/stat -f '%d:%i:%m:%z' "$plist" 2> /dev/null) || memo_identity=""
-                if [[ -n "$memo_identity" ]]; then
+                memo_identity=$(LC_ALL=C "$STAT_BSD" -f "$registration_stat_format" "$plist" 2> /dev/null) || memo_identity=""
+                # Only reuse a regular file with a subsecond change time.
+                if [[ "$memo_identity" =~ $regular_registration_identity &&
+                    ! "$memo_identity" =~ \.000000000:[0-9]+:Regular\ File$ ]]; then
                     memo_key="$plist|$memo_identity"
                     for ((memo_index = 0; memo_index < ${#_ORPHAN_REFERENCE_MEMO_KEYS[@]}; memo_index++)); do
                         if [[ "${_ORPHAN_REFERENCE_MEMO_KEYS[memo_index]}" == "$memo_key" ]]; then
@@ -1987,7 +1989,6 @@ clean_orphaned_system_services() {
                     done
                 fi
                 if [[ "$memo_hit" == "true" ]]; then
-                    # Remembered as naming no absolute program.
                     [[ -n "$referenced_binary" ]] || continue
                 else
                     referenced_binary=$(_plist_binary_path "$plist") || binary_rc=$?
@@ -1997,10 +1998,8 @@ clean_orphaned_system_services() {
                     break
                 fi
                 if [[ $binary_rc -ne 0 ]]; then
-                    # Distinguish a valid plist with no absolute Program from a
-                    # read failure. Re-read the key after proving the document
-                    # parses so a transient failed probe cannot become absence
-                    # evidence. Any still-inconclusive document keeps helpers.
+                    # A readable plist can lack an absolute program. Retry
+                    # the keys after proving the document can be read.
                     local readable_rc=0
                     _plist_document_is_readable "$plist" || readable_rc=$?
                     if mole_rc_timeout_or_signal "$readable_rc"; then
@@ -2019,24 +2018,30 @@ clean_orphaned_system_services() {
                     elif [[ $binary_rc -ne 0 && $binary_rc -ne 1 ]]; then
                         reference_scan_rc=2
                         break
-                    elif [[ $binary_rc -eq 1 ]]; then
-                        if [[ -n "$memo_key" ]]; then
-                            _ORPHAN_REFERENCE_MEMO_KEYS+=("$memo_key")
-                            _ORPHAN_REFERENCE_MEMO_VALUES+=("")
-                        fi
-                        continue
                     fi
                 fi
-                if [[ "$memo_hit" != "true" && -n "$memo_key" && -n "$referenced_binary" ]]; then
+                if [[ "$memo_hit" != "true" && -n "$memo_key" ]]; then
+                    local confirmed_identity=""
+                    confirmed_identity=$(LC_ALL=C "$STAT_BSD" -f "$registration_stat_format" "$plist" 2> /dev/null) || confirmed_identity=""
+                    if [[ "$confirmed_identity" != "$memo_identity" ]]; then
+                        reference_scan_rc=2
+                        break
+                    fi
                  
```

**File**: `tests/clean_apps.bats` (modified, +151/-5)
```diff
@@ -3764,7 +3764,9 @@ bundle_has_installed_app() { return 1; }
 
 tmp_dir=$(mktemp -d)
 count_file="$tmp_dir/reads"
+identity_count_file="$tmp_dir/helper-identities"
 : > "$count_file"
+: > "$identity_count_file"
 plists=()
 for i in 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20; do
     plist="$tmp_dir/com.example.other$i.plist"
@@ -3774,7 +3776,8 @@ done
 # The three registrations that name the helpers sit last, the slow order.
 for name in one two three; do
     plist="$tmp_dir/com.example.helper-$name.plist"
-    /usr/libexec/PlistBuddy -c "Add :Program string /Library/PrivilegedHelperTools/com.example.$name" "$plist" > /dev/null
+    : > "$tmp_dir/helper-$name"
+    /usr/libexec/PlistBuddy -c "Add :Program string $tmp_dir/helper-$name" "$plist" > /dev/null
     plists+=("$plist")
 done
 reference_scan=false
@@ -3801,10 +3804,25 @@ clean_orphaned_system_services
 reference_scan=true
 service_cleanup_deadline=$((SECONDS + 30))
 reads() { wc -l < "$count_file" | tr -d ' '; }
+candidate_under_check=""
+fail_first_helper_lookup=false
+fixture_stat() {
+    if [[ "${*: -1}" == "$candidate_under_check" ]]; then
+        printf 'lookup\n' >> "$identity_count_file"
+        if [[ "$fail_first_helper_lookup" == "true" && ! -e "$tmp_dir/lookup-retried" ]]; then
+            # Let both stat forms fail on the first identity lookup.
+            [[ "$1" == "-L" ]] || : > "$tmp_dir/lookup-retried"
+            return 1
+        fi
+    fi
+    /usr/bin/stat "$@"
+}
+STAT_BSD=fixture_stat
 # Called directly, never in a command substitution: the memo lives in this shell.
 check() {
     r=0
-    _orphan_service_helper_is_unreferenced "/Library/PrivilegedHelperTools/com.example.$1" "$service_cleanup_deadline" || r=$?
+    candidate_under_check="$tmp_dir/helper-$1"
+    _orphan_service_helper_is_unreferenced "$candidate_under_check" "$service_cleanup_deadline" || r=$?
 }
 
 check one; [[ "$r" == "1" ]] || { echo "one: $r"; exit 1; }
@@ -3815,7 +3833,8 @@ after_three=$(reads)
 # A second pass, as before removal, over unchanged registrations.
 for name in one two three; do check "$name"; [[ "$r" == "1" ]] || { echo "again $name: $r"; exit 1; }; done
 second_pass=$(reads)
-printf 'READS first=%s three=%s again=%s\n' "$first" "$after_three" "$second_pass"
+helper_identity_checks=$(wc -l < "$identity_count_file" | tr -d ' ')
+printf 'READS first=%s three=%s again=%s helper_identities=%s\n' "$first" "$after_three" "$second_pass" "$helper_identity_checks"
 # One helper reads up to its own registration; the next two add only the two
 # registrations not yet read, and the second pass reads nothing.
 [[ "$after_three" -le $((first + 6)) ]] || { echo "later helpers re-read the inventory"; exit 1; }
@@ -3824,17 +3843,144 @@ printf 'READS first=%s three=%s again=%s\n' "$first" "$after_three" "$second_pas
 check four; [[ "$r" == "0" ]] || { echo "four: $r"; exit 1; }
 # A registration rewritten to name it has another identity and is read again.
 sleep 1
-/usr/libexec/PlistBuddy -c "Set :Program /Library/PrivilegedHelperTools/com.example.four" "${plists[0]}" > /dev/null
+/usr/libexec/PlistBuddy -c "Set :Program $tmp_dir/helper-four" "${plists[0]}" > /dev/null
 check four; [[ "$r" == "1" ]] || { echo "a rewritten registration was not re-read: $r"; exit 1; }
 # So is a new one.
 plist="$tmp_dir/com.example.new.plist"
-/usr/libexec/PlistBuddy -c "Add :Program string /Library/PrivilegedHelperTools/com.example.five" "$plist" > /dev/null
+/usr/libexec/PlistBuddy -c "Add :Program string $tmp_dir/helper-five" "$plist" > /dev/null
 plists+=("$plist")
 check five; [[ "$r" == "1" ]] || { echo "a new registration was not read: $r"; exit 1; }
+# A different path to the same binary still claims it.
+: > "$tmp_dir/helper-six"
+ln -s "$tmp_dir/helper-six" "$tmp_dir/helper-alias"
+/usr/libexec/PlistBuddy -c "Add :Program string $tmp_dir/helper-alias" "$tmp_dir/alias.plist" > /dev/null
+plists+=("$tmp_dir/alias.plist")
+check six; [[ "$r" == "1" ]] || { echo "the program's alias was not recognized: $r"; exit 1; }
+fail_first_helper_lookup=true
+check six
+[[ -f "$tmp_dir/lookup-retried" ]] || { echo "the simulated lookup did not fail"; exit 1; }
+[[ "$r" == "1" ]] || { echo "a temporary stat failure hid the program's alias: $r"; exit 1; }
+[[ "$helper_identity_checks" -eq 6 ]] || { echo "expected one helper identity query per scan"; exit 1; }
 EOF
 
     [ "$status" -eq 0 ] || { echo "$output"; return 1; }
     [[ "$output" == *"READS first="* ]] || { echo "$output"; return 1; }
+    printf '%s\n' "$output"
+}
+
+run_orphan_service_registration_recheck() {
+    run env HOME="$BATS_TEST_TMPDIR/home" PROJECT_ROOT="$PROJECT_ROOT" RECHECK_CASE="$1" \
+        MOLE_TEST_MODE=0 MOLE_TEST_NO_AUTH=0 SYSTEM_CLEAN=true \
+        /bin/bash --noprofile --norc <<'EOF'
+set -euo pipefail
+source "$PROJECT_ROOT/lib/core/common.sh"
+source "$PROJECT_ROOT/lib/clean/apps.sh"
+
+start_section_spinner() { :; }
+stop_section_spinner() { :; }
+note_activity() { :; }
+d
```

---

### Incident Patch 2: `a0128c03` (2026-11-30)
**Commit Message**: fix: run the installer probes and the clean preview on the system perl (#2151)

A plenv, asdf or perlbrew shim first in PATH exits 127, which stopped install.sh and mo update at the sw_vers probe and made mo clean --dry-run total nothing. Both sites now prefer /usr/bin/perl, as the timeout backend does since c6d3bb4d. Closes #2149.

Verified: the two #2149 regressions, check.sh --no-format and the full no-auth suite on main plus this batch.
Rollback: git revert this commit.

**File**: `bin/clean.sh` (modified, +7/-2)
```diff
@@ -303,8 +303,13 @@ emit_deduplicated_dry_run_ledger() {
         return 0
     fi
 
-    local perl_bin=""
-    perl_bin=$(command -v perl 2> /dev/null || true)
+    # The system perl first, as lib/core/timeout.sh resolves it: a PATH perl
+    # can be a plenv, asdf or perlbrew shim that exits 127 with no version
+    # selected, and the preview then counted nothing and said "already clean".
+    local perl_bin="${MO_TIMEOUT_PERL_BIN:-}"
+    if [[ -z "$perl_bin" || ! -x "$perl_bin" ]]; then
+        perl_bin=$(command -v perl 2> /dev/null || true)
+    fi
     if [[ -n "$perl_bin" && -x "$perl_bin" ]]; then
         # shellcheck disable=SC2016  # Embedded Perl uses Perl variables inside single quotes.
         "$perl_bin" -e '
```

**File**: `install.sh` (modified, +8/-1)
```diff
@@ -251,8 +251,15 @@ run_install_probe_with_timeout() {
     # Stock macOS has no timeout utility, but it does ship Perl. Supervise the
     # probe from outside its process group so a shell wrapper and every child
     # holding inherited output descriptors are terminated at the deadline.
+    # The system perl first, as lib/core/timeout.sh does: a PATH perl can be a
+    # plenv, asdf or perlbrew shim that exits 127 with no version selected, and
+    # check_requirements then read the unstarted sw_vers probe as a failure.
     local perl_bin=""
-    perl_bin=$(command -v perl 2> /dev/null || true)
+    if [[ -x /usr/bin/perl ]]; then
+        perl_bin="/usr/bin/perl"
+    else
+        perl_bin=$(command -v perl 2> /dev/null || true)
+    fi
     [[ -n "$perl_bin" ]] || return 125
     # shellcheck disable=SC2016 # Perl source is intentionally single-quoted.
     "$perl_bin" -MPOSIX=:sys_wait_h,setpgid -MTime::HiRes=time,sleep -e '
```

**File**: `tests/clean_core.bats` (modified, +31/-0)
```diff
@@ -1561,6 +1561,8 @@ mkdir -p "$child" "$sibling" "$unknown_child" "$early_child" "$dup_child" "$newl
 
 for engine in perl bash; do
     if [[ "$engine" == "bash" ]]; then
+        # No perl at all: neither the system perl timeout.sh resolved nor a PATH one.
+        MO_TIMEOUT_PERL_BIN=""
         command() {
             if [[ "${1:-}" == "-v" && "${2:-}" == "perl" ]]; then
                 return 1
@@ -1667,6 +1669,8 @@ render_case() {
 }
 render_case perl mixed
 render_case perl covered
+# No perl at all: neither the system perl timeout.sh resolved nor a PATH one.
+MO_TIMEOUT_PERL_BIN=""
 command() {
     if [[ "${1:-}" == "-v" && "${2:-}" == "perl" ]]; then
         return 1
@@ -1698,6 +1702,33 @@ EOF
     [[ "$output" == *"MIXED_PREVIEW_EQUAL"* ]] || return 1
 }
 
+@test "dry-run ledger runs the system perl, not a broken PATH shim (#2149)" {
+    # A plenv shim with no version selected: it never runs anything.
+    mole_test_fake_command perl 'echo "plenv: perl: command not found" >&2; exit 127'
+
+    run env HOME="$HOME" PROJECT_ROOT="$PROJECT_ROOT" MOLE_TEST_NO_AUTH=1 \
+        /bin/bash --noprofile --norc << 'EOF'
+set -euo pipefail
+# Resolve the perl backend again with the shim first in PATH, as a fresh run does.
+unset MO_TIMEOUT_INITIALIZED MO_TIMEOUT_BIN MO_TIMEOUT_PERL_BIN
+source "$PROJECT_ROOT/bin/clean.sh"
+
+DRY_RUN=true
+CLEAN_PREVIEW_FINAL_FILE="$HOME/perl-shim-preview.txt"
+prepare_clean_preview_file
+printf '%s\0%s\0%s\0%s\0%s\0%s\0' "path:/p" 100 1 true "Section" "/p" \
+    >> "$CLEAN_PREVIEW_LEDGER_FILE"
+render_clean_preview_from_ledger
+printf 'TOTAL_KB=%s ITEMS=%s\n' "$total_size_cleaned" "$files_cleaned"
+EOF
+
+    [ "$status" -eq 0 ] || {
+        echo "$output"
+        return 1
+    }
+    [[ "$output" == *"TOTAL_KB=100 ITEMS=1"* ]]
+}
+
 @test "dry-run preview propagates live-cache and SQLite safety timeouts" {
     run env HOME="$HOME" PROJECT_ROOT="$PROJECT_ROOT" MOLE_TEST_NO_AUTH=1 \
         bash --noprofile --norc << 'EOF'
```

**File**: `tests/install_checksum.bats` (modified, +30/-0)
```diff
@@ -917,6 +917,36 @@ EOF
 	[[ "$output" != *"UNEXPECTED_PROBE_SUCCESS"* ]]
 }
 
+@test "installer probes run the system perl, not a broken PATH shim (#2149)" {
+	# A plenv shim with no version selected: it never runs anything.
+	mole_test_fake_command perl 'echo "plenv: perl: command not found" >&2; exit 127'
+
+	run env HOME="$HOME" PROJECT_ROOT="$PROJECT_ROOT" /bin/bash --noprofile --norc << 'EOF'
+set -euo pipefail
+mole_source_installer
+# Stock macOS has no timeout binary, so every probe takes the perl branch.
+command() {
+	if [[ "${1:-}" == "-v" && ("${2:-}" == "gtimeout" || "${2:-}" == "timeout") ]]; then
+		return 1
+	fi
+	builtin command "$@"
+}
+probe_rc=0
+run_install_probe_with_timeout 5 /bin/echo PROBE_RAN || probe_rc=$?
+printf 'PROBE_RC=%s\n' "$probe_rc"
+EOF
+
+	[ "$status" -eq 0 ] || {
+		echo "$output"
+		return 1
+	}
+	[[ "$output" == *"PROBE_RAN"* ]] || {
+		echo "$output"
+		return 1
+	}
+	[[ "$output" == *"PROBE_RC=0"* ]]
+}
+
 @test "standalone installer cleans source temp under trailing-slash TMPDIR" {
 	local tmp_root="$HOME/installer-tmp"
 	mkdir -p "$tmp_root"
```

---

### Incident Patch 3: `f4a3d316` (2026-11-30)
**Commit Message**: docs(rules): judge Mole CLI (Linux) changes by its CI, not the devbox

The linux Test workflow already runs shellcheck, the Go tests and the full
bats suite as the user mole, plus a release install, on arch and aarch64.
The maintainer asked to rely on it; the devbox stays for interactive, sudo
and tool-version checks CI cannot run.

**File**: `.claude/rules/github.md` (modified, +1/-1)
```diff
@@ -29,7 +29,7 @@ paths:
 - **Small mechanical fixes on a contributor PR belong on the contributor's branch, not in a review comment.** Contributor-branch edits and pushes need maintainer authorization; a review alone does not authorize them. Confirm `gh pr view <num> --json maintainerCanModify` and the exact fork/head branch before editing. Preserve the contributor's original commits and attribution, but author maintainer fixes as `tw93`, never impersonate the contributor or add AI trailers. Stay on the current branch unless a checkout change is explicitly authorized. Before an authorized push, verify `branch.<name>.pushRemote` and the destination ref; `git push origin HEAD` can land an unrelated branch on this repo without updating the PR. When `maintainerCanModify` is false, or the change is a design choice, a refactor, or work only the author can test, it stays a review comment.
   - A squash merge gives the PR a new commit, so a `docs/incidents.md` row or `SYNC.md` entry that names the branch's own commit stops resolving and `scripts/audit_incidents.py` fails on `main` (#1993, 2026-11-15). Rewrite that hash to the merge commit in the same turn as the merge, then rerun the audit.
   - Push a maintainer fix from a detached worktree to the fork's own URL, `git push https://github.com/<fork-owner>/<repo>.git HEAD:<head-branch>`, so no local branch or remote is created, and confirm with `git ls-remote` on that URL: `gh pr view --json headRefOid` lags the push by a while and read as a failed push on 2026-11-21.
-  - Mole CLI (Linux) pull requests: focused fixes with tests are reviewed, verified on the devbox with any other open `linux` PRs merged together, and squash merged like any other (maintainer 2026-11-21). That branch records merged work in its own `docs/ledger.md` rather than `docs/incidents.md`.
+  - Mole CLI (Linux) pull requests: focused fixes with tests are reviewed, judged by the PR's own `Test` checks (`arch` and `aarch64`: shellcheck, Go tests and the full `bats tests/` as the user `mole`, plus a release install and removal), and squash merged like any other (maintainer 2026-11-21; CI instead of the devbox, maintainer 2026-11-30). When two open `linux` PRs touch the same files, merge one and let the other's checks rerun on the updated base before merging it. The devbox is only for what CI cannot run: interactive screens, sudo prompts, or a user's tool versions. That branch records merged work in its own `docs/ledger.md` rather than `docs/incidents.md`.
   - Two CI traps on these PRs: `gh pr ready` starts nothing, because every `pull_request` trigger here uses the default `[opened, synchronize, reopened]` types and excludes `ready_for_review`; an authorized close/reopen can retrigger it. First-time contributor runs can sit at `action_required` until approved through `repos/<owner>/<repo>/actions/runs/<id>/approve`.
 
 ## Announcements
```

**File**: `.claude/skills/weekly-audit/SKILL.md` (modified, +4/-2)
```diff
@@ -183,8 +183,10 @@ up before it is trusted on new code.
   so PowerShell that has never run on Windows is not pushed for CI to judge:
   run both hosts on the VM, or on the ThinkPad when the VM's host is leased
   (the route is in the `windows` branch's `docs/development-pitfalls.md`),
-  then push. Linux: the complete `bats tests/`, the Go tests and shellcheck on
-  the devbox as the user `mole` before pushing `linux`. When the test reaches into a
+  then push. Linux: push the fix to a scratch branch, run
+  `gh workflow run test.yml --ref <branch>` and push `linux` only after its
+  `arch` and `aarch64` jobs pass, then delete the branch; the devbox is only
+  for what that workflow cannot run (maintainer 2026-11-30). When the test reaches into a
   helper the fix introduced (Pester extracting a function from the script),
   restoring the old file fails the whole test file at discovery, which proves
   nothing; break only the judged condition in the new code instead and check
```

#### Recent Merged Pull Requests:
- **PR #2166** (2026-11-30): fix(uninstall): find Antigravity leftover caches and optional user data (#2165) (@Yuxin-Qiao)
- **PR #2164** (closed): fix(purge): refresh process holders before each removal (@Yuxin-Qiao)
- **PR #2163** (2026-11-30): fix(analyze): ignore generic backup-exclusion tags on Windows (@Yuxin-Qiao)
- **PR #2162** (2026-11-30): fix(analyze): ignore generic backup-exclusion tags on Linux (@Yuxin-Qiao)
- **PR #2159** (2026-11-30): fix(purge): ignore Finder metadata timestamps on Linux (@Yuxin-Qiao)
- **PR #2158** (2026-11-30): fix(purge): ignore Finder metadata timestamps (@Yuxin-Qiao)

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

## X. clean): refresh changed launchd registration references

**RULE**:
When implementing operations in `lib/clean/apps.sh`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in tw93/Mole. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `01cb7ab9`: clean): refresh changed launchd registration references. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Shell data structures, boundary deserialization, API parsing, or resource lifecycles matching `lib/clean/apps.sh`.

**VERIFIED IMPLEMENTATION PATTERN**:
```shell
// Verified production-grade fix pattern:
    # Every helper asks about every registration at preview and removal.
    # Re-reading each unchanged plist repeatedly exhausted the section's
    # 60-second budget (#2130), so memoize conclusive, stable reads per run.
        local helper_identity=""
        # A same-size rewrite can keep the same whole-second mtime. A
        # symlink's metadata does not describe what PlistBuddy reads.
        local registration_stat_format='%d:%i:%Fm:%Fc:%z:%HT'
        local regular_registration_identity='^[0-9]+:[0-9]+:-?[0-9]+\.[0-9]{9}:-?[0-9]+\.[0-9]{9}:[0-9]+:Regular File$'
                memo_identity=$(LC_ALL=C "$STAT_BSD" -f "$registration_stat_format" "$plist" 2> /dev/null) || memo_identity=""
                # Only reuse a regular file with a subsecond change time.
                if [[ "$memo_identity" =~ $regular_registration_identity &&
                    ! "$memo_identity" =~ \.000000000:[0-9]+:Regular\ File$ ]]; then
                    # A readable plist can lack an absolute program. Retry
                    # the keys after proving the document can be read.
                if [[ "$memo_hit" != "true" && -n "$memo_key" ]]; then
                    local confirmed_identit
```

**NEGATIVE CONSTRAINT**:
```shell
// Induced defect failure mode:
    # What each registration names as its program, remembered for this run
    # under the plist's path and identity (device, inode, mtime, size). Every
    # helper asks about every registration, at listing and again before
    # removal, and each answer is two or more sudo PlistBuddy reads: three
    # Adobe helpers on a Mac with many registrations ran the whole step to its
    # 60 second limit and removed nothing (#2130). A registration that is new,
    # replaced or rewritten has another identity and is read again, so the
    # scan still sees every change; only conclusive answers are remembered.
                memo_identity=$(/usr/bin/stat -f '%d:%i:%m:%z' "$plist" 2> /dev/null) || memo_identity=""
                if [[ -n "$memo_identity" ]]; then
                    # Remembered as naming no absolute program.
                    # Distinguish a valid plist with no absolute Program from a
                    # read failure. Re-read the key after proving the document
                    # parses so a transient failed probe cannot become absence
                    # evidence. Any still-inconclusive document keeps helpers.
                    elif [[ $binary_rc -eq 1 ]]; then
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `01cb7ab9` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
