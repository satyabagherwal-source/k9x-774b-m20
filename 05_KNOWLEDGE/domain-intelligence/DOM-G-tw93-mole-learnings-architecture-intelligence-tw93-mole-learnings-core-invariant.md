# Domain G — Architecture Intelligence: Architecture Intelligence: tw93-mole-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "tw93-mole-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-02T05:44:23.060Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-tw93-mole-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [tw93-mole-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-02T05:44:23.060Z`  
> **Learning ID**: `LEARN-EVO-tw93-mole-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), H (Technical Construction Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), L (Deployment & Operations Intelligence), I (Content & Information Intelligence), B (Product Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 69%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from tw93-mole-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/tw93-mole-learnings.md`  
> **Source**: github ([https://github.com/tw93/Mole](https://github.com/tw93/Mole))  
> **Source Version**: `37861845`  
> **License**: GPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-02T05:44:08.120Z  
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
> **Harvest Timestamp**: 2026-12-02T05:44:08.114Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `tw93/Mole`
- **Description**: 🐹 Open-source Mac and PC cleaner. Keep your machine clean, light, and running like new. Fast CLI, plus native Mac and Windows apps.
- **Primary Language / Ecosystem**: Shell
- **Discovered Manifests / Configurations**: go.mod, README.md
- **Stars / Engagement**: 76849 stars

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
- **Issue #2176** (2026-12-01): **[Mac App Bug] 风扇与充电助手安装失败**
  *Symptoms*: ### Mole Mac app version  1.21.0 (392)  ### macOS version  15.2.0 (Sequoia)  ### Mac model  Mac15,12 (Apple M3)  ### Affected area  Other  ### What happened?  风扇与充电助手，点击安装按钮，提示：“失败：助手安装没能成功” 电池充电保护打开，提示“需要管理员确认”  ### Steps to reproduce  1、设置-工具-风扇与充电助手 2、点击安装按钮 3、输入密码 4、提示：“失败：助手安装没能成功”  ### Expected behavior  电池充电保护能够正常使用，充电上限可设置为80%  ### Screenshots or safe logs  _No response_  ### Before submitting  - [x] I updated to the latest stable Mole Mac app, reopened it, and reproduced this problem (or this report explains why I cannot update). - [x] I did not include license keys, order numbers, or private data.

- **Issue #2174** (2026-12-01): **[Mac App Bug]「整個磁碟」文件合計 238.33 GB，磁碟已用 428 GB，差額在圖中無法辨識**
  *Symptoms*: ### Mole Mac app version  1.22.0 (410)  ### macOS version  27.0.1  ### Mac model  Mac13,1 (Apple M1 Max)  ### Affected area  Analyze  ### What happened?  同一畫面的右上角顯示「文件合计 238.33 GB · 已用 428 / 494 GB」，相差約 189.67 GB。左側只有 5 項，最大的 Users 顯示「≥ 157.48 GB · 66%」。因此很難從面積圖判斷其餘約 190 GB 在哪裡，或哪些目錄還能繼續分析。  退出並重新開啟 Mole，再按「整個磁碟」右上角的刷新後，仍看到「文件合计 236.09 GB · 已用 428 / 494 GB」，Users、Library 與 tmp 帶有 ≥。另一次相近時間的 diskutil 取樣顯示，內建 APFS 容器總容量 494.38 GB，已配置約 429.10 GB。  工具提示有說明，受保護或還在計算的項目可能未列入。目前無法從主畫面分辨這次差額有多少來自未掃完的目錄、被略過的路徑或其他 APFS 卷宗。  版本補充：本機已啟用測試版更新，實測版本為 1.22.0 (410)。回報時官方穩定版更新來源列出的最新版為 1.21.0 (392)，低於已安裝版本，所以重啟和重掃是在 1.22.0 上驗證。  ### Steps to reproduce  1. 在內建 APFS 磁碟的 Mac 上退出並重新開啟 Mole。 2. 前往「分析」→「整个磁盘」，按右上角的刷新。 3. 比對「文件合计」、同列的「已用」與左側各目錄的佔比；留意帶 ≥ 的目錄。  ### Expected behavior  希望能在整個磁碟的總覽直接看到已列出檔案涵蓋多少已用空間，以及還有多少容量未涵蓋。若目錄仍在估算，請將合計標示為下限，並指出可以繼續掃描的目錄；若差額由系統卷宗、權限或統計口徑造成，也希望能從同一畫面查看說明。請協助確認本例的差距是否符合預期。  ### Screenshots or safe logs  <img width="1253" height="848" alt="mole-analyze-whole-disk" src="https://github.com/user-attachments/assets/ff456d78-0cf6-47c9-a774-851793869221" />  ### Before submitting  - [x] I updated to the latest stable Mole Mac app, reopened it, and reproduced this problem (or this report explains why I cannot update). - [x] I did not include license keys, order numbers, or private data.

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

### Incident Patch 1: `70538d85` (2026-12-01)
**Commit Message**: fix(clean): size the go clean budget to the cache it resets (#2180)

* fix(clean): size the go clean budget to the cache it resets

`go clean -modcache` unlinks every file in the module cache, so the time
it needs grows with the cache, but Mole gave it the flat 20 s package
cleanup budget. On an Intel Mac (macOS 12.7.6) a 2.86 GB module cache
with 96,649 files took 31.1 s, and a user's 2.3 GB cache ended every
`mo clean` as "Go module cache · stopped (timed out)": part of it was
removed, none of that was counted, and the next run started over.

Both Go rows now give `go clean` 30 MB/s of the size they already
measure before running it, under a third of the measured rate, and never
less than MOLE_TIMEOUT_PKG_CLEANUP_SEC. A dry run and an unmeasured size
keep the flat budget.

Same Mac, same 2.7 GB cache, real `go`: origin/main stopped at 20 s with
2,808 of 96,649 files left and nothing counted; this change cleaned it
in 27 s and reported 2.94 GB.

* fix(clean): cap scaled go clean budget at 300s

---------

Co-authored-by: Tw93 <[REDACTED_EMAIL]>

**File**: `.claude/rules/clean-dev.md` (modified, +1/-0)
```diff
@@ -45,6 +45,7 @@ General clean target policy, including the owner-command rule, is in `.claude/ru
 - Jupyter runtime connection files are live session state. Keep `~/.jupyter/runtime` out of the Python cleanup producer and protect its root and children at the shared clean boundary; explicit uninstall retains its separate policy. Locked by the two `Jupyter runtime` cases in `tests/clean_developer_state.bats`.
 
 - **Classify cleanup by recovery contract, not by directory name or download cost.** Re-downloading is a real cost but not an automatic veto when the user explicitly runs `clean`: Go's module cache is owner-documented, machine-resolvable, and independently whitelistable, so it is reset through `go clean -modcache`. Every `go clean` call runs with `GOFLAGS=-modcacherw`: Go applies GOFLAGS to it, so a `-modcache` or `-fuzzcache` exported or kept with `go env -w` would empty a cache whose root was never checked or listed, and an empty value does not override a saved one, which is why a harmless flag is pinned. Locked by `clean_dev_go pins GOFLAGS so a saved flag cannot widen go clean` (real `go`) and the command strings in `clean_dev_go uses owner dry-run for the same cache roots`.
+- **`go clean` gets a budget sized to the root it resets** (`_owner_clean_budget_sec`): 30 MB/s of the size the row measured first, never below `MOLE_TIMEOUT_PKG_CLEANUP_SEC` and capped at 300 s; an unmeasured size and a dry run keep that flat budget. A reset unlinks every file, so its time grows with the cache: on an Intel Mac (macOS 12.7.6) a 2.86 GB, 96,649-file module cache took 31.1 s right after the row's size walk, and the flat 20 s stopped a user's 2.3 GB cache on every run, leaving part of it and counting none of what went. No kill point tried (4, 5, 5.5, 6, 8 and 20 s into `go clean -modcache`) left a module Go trusts while files are missing: APFS orders `cache/` (the `.ziphash` records) ahead of the large hosts, so Go re-extracts what remains; a kill inside a host listed before `cache/` could still leave one, which is why the budget follows the work instead of cutting it short. Locked by `clean_dev_go sizes the go clean budget to the cache it measured` and `owner cleanup budget keeps the flat floor for small, unmeasured and fractional cases` in `tests/clean_dev_caches.bats`.
 - Directly consumed or mixed-state stores still stay: `registry/src`, Cargo `git`, `$DENO_DIR`, `~/.ivy2/cache`, `~/.m2/repository`, `~/.nuget/packages`, `~/.cabal/packages`, and `~/.cpan/sources`. Cargo's compressed `registry/cache` is redundant with extracted sources, while Cargo 1.88+ owns age-aware GC for sources and git dependencies.
 - Downloaded model and experiment roots (`~/.cache/huggingface`, `~/.cache/torch`, `~/.cache/tensorflow`, `~/.cache/wandb`) and toolchain payloads (`~/.sbt/boot`, `~/.sbt/launchers`, `~/.stack/programs`) stay off the blanket delete path. `DENO_DIR` is review-only because the owner command removes the entire root, including origin storage and downloaded runtime payloads.
 - A default whitelist row is not protection once the user saves a custom file, so fix the delete path itself and remove whitelist inventory entries for targets Mole no longer deletes. Each inventory row names a path a cleanup actually consults, and `package-manager whitelist rows protect the paths their cleaners delete` and `whitelist inventory has no row for a path no cleanup consults` in `tests/manage_whitelist.bats` run the real `clean_dev_*` cleaners for pip, Yarn, RubyGems and Podman against their rows. The Ollama default lives only in `DEFAULT_WHITELIST_PATTERNS`, and a saved line for a dropped or respelled row stays as a custom pattern (`saved lines for dropped whitelist rows survive a menu save and keep protecting`).
```

**File**: `lib/clean/dev.sh` (modified, +38/-3)
```diff
@@ -48,6 +48,37 @@ _owner_cache_size_kb() {
     echo "$size_kb"
 }
 
+# Seconds an owner command may take to reset a cache it just measured. A reset
+# unlinks every file, so the time it needs grows with the cache: on an Intel Mac
+# (macOS 12.7.6) `go clean -modcache` took 31.1s for 2.86GB in 96,649 files,
+# right after a size walk like the one this row runs first, while the flat 20s
+# budget stopped a user's 2.3GB module cache about halfway on every run. The
+# budget allows 30MB/s, under a third of that measured rate, bounded between
+# MOLE_TIMEOUT_PKG_CLEANUP_SEC and 300s so a very large or wedged cache still
+# cannot hang unbounded; an unmeasured size ($1 empty) keeps that flat budget.
+_owner_clean_budget_sec() {
+    local size_kb="${1:-}"
+    local floor="$MOLE_TIMEOUT_PKG_CLEANUP_SEC"
+    local min_kb_per_sec=30720
+    local max_sec=300
+    if [[ ! "$size_kb" =~ ^[0-9]+$ ]]; then
+        printf '%s\n' "$floor"
+        return 0
+    fi
+    local scaled=$(((size_kb + min_kb_per_sec - 1) / min_kb_per_sec))
+    if [[ $scaled -gt $max_sec ]]; then
+        scaled=$max_sec
+    fi
+    # The floor may be fractional when overridden; compare whole seconds.
+    local floor_whole="${floor%%.*}"
+    [[ "$floor_whole" =~ ^[0-9]+$ ]] || floor_whole=0
+    if [[ $scaled -gt $((10#$floor_whole)) ]]; then
+        printf '%s\n' "$scaled"
+    else
+        printf '%s\n' "$floor"
+    fi
+}
+
 clean_tool_cache() {
     local description="$1"
     local cache_path="$2"
@@ -1141,6 +1172,7 @@ _run_go_cache_clean_bound() {
     local cache_kind="$9"
     local clean_flag="${10}"
     local owner_dry_run="${11}"
+    local clean_budget="${12:-$MOLE_TIMEOUT_PKG_CLEANUP_SEC}"
 
     _MOLE_GO_CACHE_BOUND_REASON=""
 
@@ -1181,7 +1213,7 @@ _run_go_cache_clean_bound() {
         command_args+=(-n)
     fi
     command_args+=("$clean_flag")
-    run_with_timeout "$MOLE_TIMEOUT_PKG_CLEANUP_SEC" "${command_args[@]}" > /dev/null 2>&1
+    run_with_timeout "$clean_budget" "${command_args[@]}" > /dev/null 2>&1
 }
 
 clean_go_cache_root() {
@@ -1263,11 +1295,14 @@ clean_go_cache_root() {
         fi
         [[ $size_rc -eq 0 ]] || size_before_kb=""
     fi
+    # A dry run's `go clean -n` deletes nothing and keeps the flat budget.
+    local clean_budget=""
+    clean_budget=$(_owner_clean_budget_sec "$size_before_kb")
     _run_go_cache_clean_bound \
         "$cache_root" "$physical_root" \
         "$lexical_parent" "$lexical_parent_id" "$lexical_target_id" \
         "$physical_parent" "$physical_parent_id" "$physical_target_id" \
-        "$cache_kind" "$clean_flag" "$DRY_RUN" || command_status=$?
+        "$cache_kind" "$clean_flag" "$DRY_RUN" "$clean_budget" || command_status=$?
     # Record the completed cleanup before measuring the remaining cache.
     if [[ "$DRY_RUN" != "true" && $command_status -eq 0 ]]; then
         log_operation "${MOLE_CURRENT_COMMAND:-clean}" "REMOVED" "$cache_root" "owner command: $display_name"
@@ -1309,7 +1344,7 @@ clean_go_cache_root() {
         # Go may already have removed part of the root, so say it stopped.
         echo -e "  ${GRAY}${ICON_WARNING}${NC} ${display_name} · stopped (timed out)"
         note_activity
-        log_warning_to_file "$display_name timed out after ${MOLE_TIMEOUT_PKG_CLEANUP_SEC}s and was skipped: go clean $clean_flag $physical_root"
+        log_warning_to_file "$display_name timed out after ${clean_budget}s and was skipped: go clean $clean_flag $physical_root"
         return 0
     fi
     if mole_rc_signal "$command_status"; then
```

**File**: `tests/clean_dev_caches.bats` (modified, +95/-0)
```diff
@@ -3866,6 +3866,101 @@ EOF
     rm -rf "$module_root" "$build_root"
 }
 
+@test "clean_dev_go sizes the go clean budget to the cache it measured" {
+    # A 2.86GB module cache needed 31.1s to reset on an Intel Mac, so the flat
+    # 20s budget stopped it halfway on every run. The budget now allows 30MB/s
+    # of the size the row measured first, never under the flat 20s; a dry run
+    # measures nothing and keeps 20s.
+    local module_root="$HOME/go-module-budget"
+    local build_root="$HOME/go-build-budget"
+    local trace="$HOME/go-clean-budget.trace"
+    mkdir -p "$module_root" "$build_root"
+
+    local mode
+    for mode in false true; do
+        rm -f "$trace"
+        run env HOME="$HOME" PROJECT_ROOT="$PROJECT_ROOT" TEST_DRY_RUN="$mode" \
+            GO_MODULE_ROOT="$module_root" GO_BUILD_ROOT="$build_root" GO_TRACE="$trace" \
+            /bin/bash --noprofile --norc <<'EOF'
+set -euo pipefail
+source "$PROJECT_ROOT/lib/core/common.sh"
+source "$PROJECT_ROOT/lib/clean/dev.sh"
+DRY_RUN="$TEST_DRY_RUN"
+MOLE_CURRENT_COMMAND=clean
+go() { :; }
+run_with_timeout() {
+    local budget="$1"
+    shift
+    if [[ "$1" == "go" && "$2" == "env" ]]; then
+        if [[ "$3" == "GOMODCACHE" ]]; then
+            printf '%s\n' "$GO_MODULE_ROOT"
+        else
+            printf '%s\n' "$GO_BUILD_ROOT"
+        fi
+        return 0
+    fi
+    printf '%s %s\n' "$budget" "$*" >> "$GO_TRACE"
+}
+# 2,858,708KB is the module cache that took 31.1s; 4,096KB is a small build cache.
+_owner_cache_size_kb() {
+    case "$1" in
+        "$GO_MODULE_ROOT") printf '2858708\n' ;;
+        *) printf '4096\n' ;;
+    esac
+}
+is_path_whitelisted() { return 1; }
+should_protect_path() { return 1; }
+go_cache_process_state() { return 1; }
+note_activity() { :; }
+clean_dev_go
+EOF
+        [ "$status" -eq 0 ] || { echo "$output"; return 1; }
+        if [[ "$mode" == false ]]; then
+            grep -qFx "94 env GOFLAGS=-modcacherw GOMODCACHE=$module_root go clean -modcache" "$trace" || { cat "$trace"; return 1; }
+            grep -qFx "20 env GOFLAGS=-modcacherw GOCACHE=$build_root go clean -cache" "$trace" || { cat "$trace"; return 1; }
+        else
+            grep -qFx "20 env GOFLAGS=-modcacherw GOMODCACHE=$module_root go clean -n -modcache" "$trace" || { cat "$trace"; return 1; }
+            grep -qFx "20 env GOFLAGS=-modcacherw GOCACHE=$build_root go clean -n -cache" "$trace" || { cat "$trace"; return 1; }
+        fi
+    done
+    rm -f "$trace"
+    rm -rf "$module_root" "$build_root"
+}
+
+@test "owner cleanup budget keeps the flat floor for small, unmeasured and fractional cases" {
+    run env PROJECT_ROOT="$PROJECT_ROOT" /bin/bash --noprofile --norc <<'EOF'
+set -euo pipefail
+source "$PROJECT_ROOT/lib/core/common.sh"
+source "$PROJECT_ROOT/lib/clean/dev.sh"
+for size in "" abc 0 614400 614401 2858708 20971520; do
+    printf '%s=%s\n' "${size:-empty}" "$(_owner_clean_budget_sec "$size")"
+done
+EOF
+    [ "$status" -eq 0 ] || { echo "$output"; return 1; }
+    [[ "$output" == $'empty=20\nabc=20\n0=20\n614400=20\n614401=21\n2858708=94\n20971520=300' ]] || { echo "$output"; return 1; }
+
+    # An overridden floor below one second still yields whole scaled seconds.
+    run env PROJECT_ROOT="$PROJECT_ROOT" MOLE_TIMEOUT_PKG_CLEANUP_SEC=0.5 /bin/bash --noprofile --norc <<'EOF'
+set -euo pipefail
+source "$PROJECT_ROOT/lib/core/common.sh"
+source "$PROJECT_ROOT/lib/clean/dev.sh"
+printf '%s %s\n' "$(_owner_clean_budget_sec "")" "$(_owner_clean_budget_sec 100)"
+EOF
+    [ "$status" -eq 0 ] || { echo "$output"; return 1; }
+    [ "$output" = "0.5 1" ] || { echo "$output"; return 1; }
+
+    # A malformed override never reaches shell arithmetic; a measured cache
+    # still gets its scaled seconds.
+    run env PROJECT_ROOT="$PROJECT_ROOT" MOLE_TIMEOUT_PKG_CLEANUP_SEC=abc /bin/bash --noprofile --norc <<'EOF'
+set -euo pipefail
+source "$PROJECT_ROOT/lib/core/common.sh"
+source "$PROJECT_ROOT/lib/clean/dev.sh"
+printf '%s\n' "$(_owner_clean_budget_sec 100)"
+EOF
+    [ "$status" -eq 0 ] || { echo "$output"; return 1; }
+    [ "$output" = "1" ]
+}
+
 @test "clean_dev_go treats an errno-derived go clean exit as a failure, not an interrupt" {
     # An owner command can exit above 127 without a signal (npm's 243 is an
     # errno), which is an ordinary failure: only a status that names a signal
```

---

### Incident Patch 2: `b64160f2` (2026-12-01)
**Commit Message**: Bound project cache scans and fix owner review hints (#2167)

* Bound configured project cache scans and fix owner review hints

* Record cache and owner-review regression coverage

* Make split-scan test assertions fail on Bash 3.2

* Use the shared classifier for project scan timeouts

* fix(clean): tighten fallback timeout status, simctl hint, and symlink checks

---------

Co-authored-by: Tw93 <[REDACTED_EMAIL]>

**File**: `lib/clean/caches.sh` (modified, +206/-81)
```diff
@@ -273,77 +273,85 @@ discover_project_cache_roots() {
     local -a seen_identities=()
     local root
 
-    for root in "${MOLE_PURGE_DEFAULT_SEARCH_PATHS[@]}"; do
-        [[ -d "$root" ]] && roots+=("$root")
-    done
-
+    # Match purge and the artifact hint: a nonempty explicit scope replaces
+    # default and auto-discovered roots, even when a listed root is offline.
+    local configured=false
     while IFS= read -r root; do
+        [[ -n "$root" ]] || continue
+        configured=true
         [[ -d "$root" ]] && roots+=("$root")
     done < <(mole_purge_read_paths_config "$HOME/.config/mole/purge_paths" 2> /dev/null)
 
-    local _indicator_tmp
-    _indicator_tmp=$(create_temp_file)
-    local -a _indicator_pids=()
-    local _max_jobs
-    _max_jobs=$(get_optimal_parallel_jobs scan)
-    if ! [[ "$_max_jobs" =~ ^[0-9]+$ ]] || [[ "$_max_jobs" -lt 1 ]]; then
-        _max_jobs=1
-    elif [[ "$_max_jobs" -gt 8 ]]; then
-        _max_jobs=8
-    fi
+    if [[ "$configured" == "false" ]]; then
+        for root in "${MOLE_PURGE_DEFAULT_SEARCH_PATHS[@]}"; do
+            [[ -d "$root" ]] && roots+=("$root")
+        done
 
-    local dir
-    local base
-    for dir in "$HOME"/*/; do
-        [[ -d "$dir" ]] || continue
-        dir="${dir%/}"
-        base="${dir##*/}"
+        local _indicator_tmp
+        _indicator_tmp=$(create_temp_file)
+        local -a _indicator_pids=()
+        local _max_jobs
+        _max_jobs=$(get_optimal_parallel_jobs scan)
+        if ! [[ "$_max_jobs" =~ ^[0-9]+$ ]] || [[ "$_max_jobs" -lt 1 ]]; then
+            _max_jobs=1
+        elif [[ "$_max_jobs" -gt 8 ]]; then
+            _max_jobs=8
+        fi
 
-        case "$base" in
-            .* | Library | Applications | Movies | Music | Pictures | Public)
-                continue
-                ;;
-        esac
+        local dir
+        local base
+        for dir in "$HOME"/*/; do
+            [[ -d "$dir" ]] || continue
+            dir="${dir%/}"
+            base="${dir##*/}"
 
-        (project_cache_has_indicators "$dir" 5 && echo "$dir" >> "$_indicator_tmp") < /dev/null &
-        _indicator_pids+=($!)
+            case "$base" in
+                .* | Library | Applications | Movies | Music | Pictures | Public)
+                    continue
+                    ;;
+            esac
 
-        if [[ ${#_indicator_pids[@]} -ge $_max_jobs ]]; then
-            local completed_pid="" indicator_slot wait_rc=0
-            mole_wait_for_any_worker completed_pid "${_indicator_pids[@]}" || wait_rc=$?
-            if [[ $wait_rc -ge 128 ]]; then
-                for _pid in "${_indicator_pids[@]}"; do
-                    kill "$_pid" 2> /dev/null || true
-                done
-                for _pid in "${_indicator_pids[@]}"; do
-                    wait "$_pid" 2> /dev/null || true
+            (project_cache_has_indicators "$dir" 5 && echo "$dir" >> "$_indicator_tmp") < /dev/null &
+            _indicator_pids+=($!)
+
+            if [[ ${#_indicator_pids[@]} -ge $_max_jobs ]]; then
+                local completed_pid="" indicator_slot wait_rc=0
+                mole_wait_for_any_worker completed_pid "${_indicator_pids[@]}" || wait_rc=$?
+                if [[ $wait_rc -ge 128 ]]; then
+                    for _pid in "${_indicator_pids[@]}"; do
+                        kill "$_pid" 2> /dev/null || true
+                    done
+                    for _pid in "${_indicator_pids[@]}"; do
+                        wait "$_pid" 2> /dev/null || true
+                    done
+                    rm -f "$_indicator_tmp"
+                    return "$wait_rc"
+                fi
+                for indicator_slot in "${!_indicator_pids[@]}"; do
+                    if [[ "${_indicator_pids[$indicator_slot]}" == "$completed_pid" ]]; then
+                        unset '_indicator_pids[indicator_slot]'
+                        break
+                    fi
                 done
-                rm -f "$_indicator_tmp"
-                return "$wait_rc"
             fi
-            for indicator_slot in "${!_indicator_pids[@]}"; do
-                if [[ "${_indicator_pids[$indicator_slot]}" == "$completed_pid" ]]; then
-                    unset '_indicator_pids[indicator_slot]'
-                    break
-                fi
+        done
+        # bash 3.2 under nounset treats "${arr[@]}" on an empty array as unbound, and
+        # the loop above leaves the array empty whenever $HOME has no scannable
+        # project dir (every test home, and any real home whose top level is all
+        # Library/Applications/dot dirs).
+        if [[ ${#_indicator_pids[@]} -gt 0 ]]; then
+            for _pid in "${_indicator_pids[@]}"; do
+                wait "$_pid" 2> /dev/null || true
             done
         fi
-    done
-    # bash 3.2 under nounset treats "${arr[@]}" on an empty array as unbound, and
-    # the loop above leaves the array empty whenever $HOME has no scannable
-    # project dir (every te
```

**File**: `lib/clean/dev.sh` (modified, +22/-19)
```diff
@@ -202,7 +202,7 @@ clean_corepack_cache() {
     # and the command looks frozen until the timeout fires (seen on a Node setup
     # where corepack is installed; machines without corepack take the else
     # branch and never hit this).
-    if command -v corepack > /dev/null 2>&1 && COREPACK_ENABLE_DOWNLOAD_PROMPT=0 run_with_timeout "$MOLE_TIMEOUT_QUICK_DETECT_SEC" corepack --version > /dev/null 2>&1; then
+    if command -v corepack > /dev/null 2>&1 && COREPACK_ENABLE_NETWORK=0 COREPACK_ENABLE_DOWNLOAD_PROMPT=0 run_with_timeout "$MOLE_TIMEOUT_QUICK_DETECT_SEC" corepack --version > /dev/null 2>&1; then
         COREPACK_ENABLE_DOWNLOAD_PROMPT=0 clean_tool_cache "Corepack cache" "$corepack_home" run_with_timeout "$MOLE_TIMEOUT_PKG_CLEANUP_SEC" corepack cache clean || return $?
     else
         safe_clean "$corepack_home"/* "Corepack cache"
@@ -670,12 +670,15 @@ list_installed_pnpm_binaries() {
     fi
 }
 
+_MOLE_PNPM_STORE_PATHS=()
+
 # Prune every distinct pnpm store generation reachable through an already
 # installed matching pnpm binary. Owner command only (plain `store prune`,
 # no --force, no raw directory delete). Dedupes by store path so two
 # binaries that resolve to the same generation run once (issue #1370).
 # shellcheck disable=SC2329
 clean_pnpm_stores() {
+    _MOLE_PNPM_STORE_PATHS=()
     local pnpm_default_store="$HOME/Library/pnpm/store"
 
     if pnpm_process_blocks_prune; then
@@ -701,17 +704,17 @@ clean_pnpm_stores() {
 
     local -a seen_stores=()
     local pruned_any=false
-    local pnpm_bin store_path store_seen store_entry
+    local pnpm_bin store_path store_identity
     for pnpm_bin in "${pnpm_bins[@]}"; do
-        # Usable binary only; never prompt Corepack to download another major.
-        if ! COREPACK_ENABLE_DOWNLOAD_PROMPT=0 run_with_timeout \
+        # Corepack may download without prompting. Allow installed versions only.
+        if ! COREPACK_ENABLE_NETWORK=0 COREPACK_ENABLE_DOWNLOAD_PROMPT=0 run_with_timeout \
             "$MOLE_TIMEOUT_QUICK_DETECT_SEC" "$pnpm_bin" --version > /dev/null 2>&1; then
             debug_log "Skipping unusable pnpm binary: $pnpm_bin"
             continue
         fi
 
         start_section_spinner "Checking pnpm store path..."
-        store_path=$(COREPACK_ENABLE_DOWNLOAD_PROMPT=0 run_with_timeout \
+        store_path=$(COREPACK_ENABLE_NETWORK=0 COREPACK_ENABLE_DOWNLOAD_PROMPT=0 run_with_timeout \
             "$MOLE_TIMEOUT_QUICK_DETECT_SEC" "$pnpm_bin" store path 2> /dev/null) || store_path=""
         stop_section_spinner
 
@@ -721,22 +724,15 @@ clean_pnpm_stores() {
         fi
         store_path="${store_path%/}"
 
-        store_seen=false
-        for store_entry in "${seen_stores[@]+"${seen_stores[@]}"}"; do
-            if [[ "$store_entry" == "$store_path" ]]; then
-                store_seen=true
-                break
-            fi
-        done
-        if [[ "$store_seen" == "true" ]]; then
+        store_identity=$(mole_path_identity "$store_path")
+        if [[ ${#seen_stores[@]} -gt 0 ]] && mole_identity_in_list "$store_identity" "${seen_stores[@]}"; then
             debug_log "pnpm store already scheduled: $store_path"
             continue
         fi
-        seen_stores+=("$store_path")
+        seen_stores+=("$store_identity")
+        _MOLE_PNPM_STORE_PATHS+=("$store_path")
 
-        COREPACK_ENABLE_DOWNLOAD_PROMPT=0 clean_tool_cache "pnpm cache" "$store_path" \
-            run_with_timeout "$MOLE_TIMEOUT_PKG_CLEANUP_SEC" \
-            env COREPACK_ENABLE_DOWNLOAD_PROMPT=0 "$pnpm_bin" store prune || return $?
+        COREPACK_ENABLE_NETWORK=0 COREPACK_ENABLE_DOWNLOAD_PROMPT=0 clean_tool_cache "pnpm cache" "$store_path" run_with_timeout "$MOLE_TIMEOUT_PKG_CLEANUP_SEC" env COREPACK_ENABLE_NETWORK=0 COREPACK_ENABLE_DOWNLOAD_PROMPT=0 "$pnpm_bin" store prune || return $?
         pruned_any=true
     done
 
@@ -2946,6 +2942,7 @@ _simctl_accept_developer_dir() {
 # silently switch the caller to a different Xcode installation.
 _resolve_simctl_developer_dir() {
     _MOLE_SIMCTL_DEVELOPER_DIR=""
+    _MOLE_SIMCTL_NEEDS_DEVELOPER_DIR=false
     _MOLE_SIMCTL_RESOLUTION_STATUS="unavailable"
 
     if [[ -n "${DEVELOPER_DIR:-}" ]]; then
@@ -3010,6 +3007,7 @@ _resolve_simctl_developer_dir() {
 
     if [[ ${#candidates[@]} -eq 1 ]]; then
         _simctl_accept_developer_dir "${candidates[0]}" || return 1
+        _MOLE_SIMCTL_NEEDS_DEVELOPER_DIR=true
         debug_log "Using detected Xcode for simctl: ${candidates[0]%/Contents/Developer}"
         return 0
     fi
@@ -3182,15 +3180,20 @@ check_orphaned_simulator_runtimes() {
     # only absence of evidence.
     [[ "$device_json" == *'"devices"'* ]] || return 0
 
-    local id platform version build size_bytes size_note build_note
+    local id platform version build size_bytes size_note build_note command_hint
     # Rows print below the caller's spinner line, so clear it first.
     stop_section_spinner
     while IFS=$'\t' read -r id platform vers
```

**File**: `lib/clean/user.sh` (modified, +22/-2)
```diff
@@ -3691,6 +3691,23 @@ docker_df_review_segment() {
 # instead of adding up; rows still print one by one in their usual order.
 # The report takes a row's result from here when it was queued and measures
 # inline otherwise, so a row missing from this list is only slower.
+# Include old generations alongside the owner-resolved store. The Library
+# default can exist without any installed binary resolving to it.
+_mole_pnpm_review_paths() {
+    local path identity
+    local -a seen=()
+    for path in "$HOME/Library/pnpm/store" "${_MOLE_PNPM_STORE_PATHS[@]+"${_MOLE_PNPM_STORE_PATHS[@]}"}"; do
+        [[ "${path##*/}" =~ ^v[0-9]+$ ]] && path="${path%/*}"
+        [[ "$path" != "/" && -d "$path" && ! -L "$path" ]] || continue
+        identity=$(mole_path_identity "$path")
+        if [[ ${#seen[@]} -gt 0 ]] && mole_identity_in_list "$identity" "${seen[@]}"; then
+            continue
+        fi
+        seen+=("$identity")
+        printf '%s\n' "$path"
+    done
+}
+
 _large_prefetch_queue_rows() {
     local android_avd_root="$HOME/.android/avd"
     [[ "${ANDROID_AVD_HOME:-}" == /* ]] && android_avd_root="$ANDROID_AVD_HOME"
@@ -3729,7 +3746,6 @@ _large_prefetch_queue_rows() {
         "$HOME/.ivy2/cache" \
         "$HOME/.nuget/packages" \
         "$deno_module_cache" \
-        "$HOME/Library/pnpm/store" \
         "$HOME/.conda/pkgs" \
         "$HOME/anaconda3/pkgs" \
         "$HOME/.gradle/caches" \
@@ -3741,6 +3757,7 @@ _large_prefetch_queue_rows() {
         [[ -d "$path" && ! -L "$path" ]] || continue
         printf '%s\n' "$path"
     done
+    _mole_pnpm_review_paths
 }
 
 # Measure the queued rows before the report runs, at most four at a time,
@@ -4245,7 +4262,10 @@ _check_large_file_candidates_body() {
     if deno_module_cache=$(mole_deno_cache_root 2> /dev/null); then
         _report_large_or_stop "Deno module cache" "$deno_module_cache" || return $?
     fi
-    _report_large_or_stop "pnpm store" "$HOME/Library/pnpm/store" "" stores || return $?
+    local pnpm_store
+    while IFS= read -r pnpm_store; do
+        _report_large_or_stop "pnpm store" "$pnpm_store" "" stores || return $?
+    done < <(_mole_pnpm_review_paths)
     _report_large_or_stop "Conda packages" "$HOME/.conda/pkgs" || return $?
     _report_large_or_stop "Anaconda packages" "$HOME/anaconda3/pkgs" || return $?
     # ~/.gradle/caches holds modules-2, the dependency store builds resolve
```

**File**: `tests/clean_dev_caches.bats` (modified, +1/-0)
```diff
@@ -599,6 +599,7 @@ EOF
     mkdir -p "$HOME/bin"
     cat > "$HOME/bin/pnpm" <<'SCRIPT'
 #!/bin/bash
+[[ "${COREPACK_ENABLE_NETWORK:-}" == 0 ]] || exit 44
 case "${1:-}" in
     --version) echo "11.0.0"; exit 0 ;;
     store)
```

**File**: `tests/clean_orphaned_runtimes.bats` (modified, +26/-2)
```diff
@@ -17,7 +17,7 @@ set -euo pipefail
 source "$PROJECT_ROOT/lib/core/common.sh"
 source "$PROJECT_ROOT/lib/clean/dev.sh"
 _MOLE_SIMCTL_RESOLUTION_STATUS=ready
-_MOLE_SIMCTL_DEVELOPER_DIR=/fake
+_MOLE_SIMCTL_DEVELOPER_DIR="/fake Xcode"
 note_activity() { :; }
 run_with_timeout() {
     shift
@@ -77,11 +77,35 @@ DEVICES='{
     [[ "$output" == *"Orphaned simulator runtime"* ]] || { echo "$output"; return 1; }
     [[ "$output" == *"iOS 18.4 (22E238)"* ]] || { echo "$output"; return 1; }
     [[ "$output" == *"8.80GB"* ]] || { echo "$output"; return 1; }
-    [[ "$output" == *"xcrun simctl runtime delete 70DF9A83-C8CF-458E-B463-356D557B8D2D"* ]] || { echo "$output"; return 1; }
+    [[ "$output" == *"remove with "*"xcrun simctl runtime delete 70DF9A83-C8CF-458E-B463-356D557B8D2D"* ]] || { echo "$output"; return 1; }
+    [[ "$output" != *"DEVELOPER_DIR="* ]] || { echo "$output"; return 1; }
     # The in-use runtime must never appear.
     [[ "$output" != *"26.5"* ]] || { echo "$output"; return 1; }
 }
 
+@test "prefixes DEVELOPER_DIR when Xcode was discovered outside xcode-select" {
+    run env PROJECT_ROOT="$PROJECT_ROOT" RT_OUT="$RUNTIMES" DEV_OUT="$DEVICES" \
+        /bin/bash --noprofile --norc <<'EOF'
+set -euo pipefail
+source "$PROJECT_ROOT/lib/core/common.sh"
+source "$PROJECT_ROOT/lib/clean/dev.sh"
+_MOLE_SIMCTL_RESOLUTION_STATUS=ready
+_MOLE_SIMCTL_DEVELOPER_DIR="/fake Xcode"
+_MOLE_SIMCTL_NEEDS_DEVELOPER_DIR=true
+note_activity() { :; }
+run_with_timeout() {
+    shift
+    case "$*" in
+        *"runtime list"*) printf '%s\n' "$RT_OUT" ;;
+        *"list devices"*) printf '%s\n' "$DEV_OUT" ;;
+    esac
+}
+check_orphaned_simulator_runtimes
+EOF
+    [ "$status" -eq 0 ]
+    [[ "$output" == *"env DEVELOPER_DIR=/fake\\ Xcode xcrun simctl runtime delete 70DF9A83-C8CF-458E-B463-356D557B8D2D"* ]] || { echo "$output"; return 1; }
+}
+
 @test "a point-release image whose devices exist is never called orphaned (#1505)" {
     # `runtime list` heads this image "iOS 26.4.1" while `list devices` groups
     # its simulators under "iOS 26.4". Joining on the printed name reported a
```

**File**: `tests/clean_system_caches.bats` (modified, +70/-2)
```diff
@@ -2433,7 +2433,7 @@ EOF
 
 @test "scan_project_cache_root prunes build outputs and package stores" {
     local name
-    for name in target .build .build-worktree .gradle Index.noindex _cacache; do
+    for name in target dist .build .build-worktree .gradle Index.noindex _cacache; do
         mkdir -p "$HOME/Projects/app/$name/sub/__pycache__"
         touch "$HOME/Projects/app/$name/sub/__pycache__/mod.pyc"
     done
@@ -2454,7 +2454,7 @@ cat "$output_file"
 EOF
     [ "$status" -eq 0 ]
     [[ "$output" == *"app/__pycache__"* ]] || return 1
-    for name in target .build .build-worktree .gradle Index.noindex _cacache; do
+    for name in target dist .build .build-worktree .gradle Index.noindex _cacache; do
         [[ "$output" != *"/$name/"* ]] || return 1
     done
 
@@ -2508,3 +2508,71 @@ EOF
     [[ "$output" == *"HINT_RC=0"* ]] || { echo "$output"; return 1; }
     [[ "$output" == *"$root/other"* ]] || { echo "$output"; return 1; }
 }
+
+@test "project cache discovery respects configured scope over default and automatic roots" {
+    mkdir -p "$HOME/.config/mole" "$HOME/Code/demo" "$HOME/Documents/demo" "$HOME/Library/CloudStorage/demo" "$HOME/selected root"
+    touch "$HOME/Code/demo/pyproject.toml" "$HOME/Documents/demo/pyproject.toml"
+    printf '%s\n' "$HOME/selected root" "$HOME/offline" > "$HOME/.config/mole/purge_paths"
+    run env PROJECT_ROOT="$PROJECT_ROOT" /bin/bash --noprofile --norc <<'BASH'
+source "$PROJECT_ROOT/lib/core/common.sh"
+source "$PROJECT_ROOT/lib/clean/caches.sh"
+discover_project_cache_roots
+BASH
+    [ "$status" -eq 0 ]
+    [ "$output" = "$HOME/selected root" ]
+}
+
+@test "a timed-out project cache root keeps completed sibling units and reports partial coverage" {
+    mkdir -p "$HOME/Projects/good/__pycache__" "$HOME/Projects/slow/__pycache__" "$HOME/Projects/node_modules/pkg/__pycache__"
+    touch "$HOME/Projects/good/pyproject.toml" "$HOME/Projects/good/__pycache__/good.pyc"
+    touch "$HOME/Projects/slow/__pycache__/slow.pyc" "$HOME/Projects/node_modules/pkg/__pycache__/ignored.pyc"
+    run env PROJECT_ROOT="$PROJECT_ROOT" /bin/bash --noprofile --norc <<'BASH'
+source "$PROJECT_ROOT/lib/core/common.sh"
+source "$PROJECT_ROOT/lib/clean/caches.sh"
+discover_project_cache_roots() { printf '%s\n' "$HOME/Projects"; }
+run_with_timeout() {
+    shift
+    case "$*" in
+        *" -maxdepth 9 -mount "*) printf '%s\n' "$HOME/Projects/slow/__pycache__"; return 124 ;;
+        *"/slow -maxdepth 8 -mount "*) printf '%s\n' "$HOME/Projects/slow/__pycache__"; return 124 ;;
+    esac
+    "$@"
+}
+process_project_cache_matches() { cat "$1"; }
+clean_project_caches
+BASH
+    [ "$status" -eq 0 ]
+    [[ "$output" == *"$HOME/Projects/good/__pycache__"* ]] || return 1
+    [[ "$output" != *"$HOME/Projects/slow/__pycache__"* ]] || return 1
+    [[ "$output" != *"node_modules"* ]] || return 1
+    [[ "$output" == *"Project caches · partial coverage in 1 root scan"* ]]
+}
+
+@test "a timed-out project cache root keeps timeout status when no child unit completes" {
+    mkdir -p "$HOME/Projects/foreign/__pycache__"
+    run env PROJECT_ROOT="$PROJECT_ROOT" /bin/bash --noprofile --norc <<'BASH'
+source "$PROJECT_ROOT/lib/core/common.sh"
+source "$PROJECT_ROOT/lib/clean/caches.sh"
+run_with_timeout() {
+    shift
+    case "$*" in
+        *" -maxdepth 9 -mount "*) return 124 ;;
+    esac
+    "$@"
+}
+STAT_BSD=fake_stat
+fake_stat() {
+    if [[ "$3" == "$HOME/Projects" ]]; then
+        printf '100\n'
+    else
+        printf '200\n'
+    fi
+}
+out_file="$HOME/matches"
+rc=0
+scan_project_cache_root_with_fallback "$HOME/Projects" "$out_file" || rc=$?
+printf 'rc=%s\n' "$rc"
+BASH
+    [ "$status" -eq 0 ]
+    [[ "$output" == *"rc=124"* ]] || { echo "$output"; return 1; }
+}
```

**File**: `tests/clean_user_core.bats` (modified, +15/-0)
```diff
@@ -5574,3 +5574,18 @@ EOF
         done
     done
 }
+
+@test "pnpm review includes distinct owner-resolved store roots and older generations" {
+    mkdir -p "$HOME/Library/pnpm/store/v10" "$HOME/custom pnpm/store/v11" "$HOME/custom pnpm/store/v10"
+    ln -s "$HOME/custom pnpm" "$HOME/pnpm-alias"
+    run env PROJECT_ROOT="$PROJECT_ROOT" /bin/bash --noprofile --norc <<'BASH'
+source "$PROJECT_ROOT/lib/core/common.sh"
+source "$PROJECT_ROOT/lib/clean/user.sh"
+_MOLE_PNPM_STORE_PATHS=("$HOME/custom pnpm/store/v11" "$HOME/pnpm-alias/store/v10")
+_mole_pnpm_review_paths
+BASH
+    [ "$status" -eq 0 ]
+    [ "${#lines[@]}" -eq 2 ]
+    [ "${lines[0]}" = "$HOME/Library/pnpm/store" ]
+    [ "${lines[1]}" = "$HOME/custom pnpm/store" ]
+}
```

---

### Incident Patch 3: `10efa3d1` (2026-12-01)
**Commit Message**: chore(deps): bump github.com/charmbracelet/x/ansi from 0.11.10 to 0.12.0 (#2170)

* chore(deps): bump github.com/charmbracelet/x/ansi from 0.11.10 to 0.12.0

Bumps [github.com/charmbracelet/x/ansi](https://github.com/charmbracelet/x) from 0.11.10 to 0.12.0.
- [Commits](https://github.com/charmbracelet/x/compare/ansi/v0.11.10...ansi/v0.12.0)

---
updated-dependencies:
- dependency-name: github.com/charmbracelet/x/ansi
  dependency-version: 0.12.0
  dependency-type: direct:production
  update-type: version-update:semver-minor
...

Signed-off-by: dependabot[bot] <[REDACTED_EMAIL]>

* chore(nix): update vendorHash for charmbracelet/x/ansi 0.12.0

---------

Signed-off-by: dependabot[bot] <[REDACTED_EMAIL]>
Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
Co-authored-by: Tw93 <[REDACTED_EMAIL]>

**File**: `go.mod` (modified, +1/-1)
```diff
@@ -8,7 +8,7 @@ require (
 	github.com/cespare/xxhash/v2 v2.3.0
 	github.com/charmbracelet/bubbletea v1.3.10
 	github.com/charmbracelet/lipgloss v1.1.0
-	github.com/charmbracelet/x/ansi v0.11.10
+	github.com/charmbracelet/x/ansi v0.12.0
 	github.com/ebitengine/purego v0.11.2
 	github.com/shirou/gopsutil/v4 v4.26.10
 	golang.org/x/sys v0.50.0
```

**File**: `go.sum` (modified, +2/-2)
```diff
@@ -8,8 +8,8 @@ github.com/charmbracelet/colorprofile v0.4.1 h1:a1lO03qTrSIRaK8c3JRxJDZOvhvIeSco
 github.com/charmbracelet/colorprofile v0.4.1/go.mod h1:U1d9Dljmdf9DLegaJ0nGZNJvoXAhayhmidOdcBwAvKk=
 github.com/charmbracelet/lipgloss v1.1.0 h1:vYXsiLHVkK7fp74RkV7b2kq9+zDLoEU4MZoFqR/noCY=
 github.com/charmbracelet/lipgloss v1.1.0/go.mod h1:/6Q8FR2o+kj8rz4Dq0zQc3vYf7X+B0binUUBwA0aL30=
-github.com/charmbracelet/x/ansi v0.11.10 h1:GjcX3+rAk+8wDX/jY0XwrZstxkjRcLkYU3TvwzZWiRA=
-github.com/charmbracelet/x/ansi v0.11.10/go.mod h1:DG/hpOnaI2QJ/KMMqLL2h0KVhluuJLazf8973P+Vy5w=
+github.com/charmbracelet/x/ansi v0.12.0 h1:jnU2i7TOTBWrXQdkkQ8JUEDUkQDIR+ED2zRlh+XqcC0=
+github.com/charmbracelet/x/ansi v0.12.0/go.mod h1:DG/hpOnaI2QJ/KMMqLL2h0KVhluuJLazf8973P+Vy5w=
 github.com/charmbracelet/x/cellbuf v0.0.14 h1:iUEMryGyFTelKW3THW4+FfPgi4fkmKnnaLOXuc+/Kj4=
 github.com/charmbracelet/x/cellbuf v0.0.14/go.mod h1:P447lJl49ywBbil/KjCk2HexGh4tEY9LH0/1QrZZ9rA=
 github.com/charmbracelet/x/term v0.2.2 h1:xVRT/S2ZcKdhhOuSP4t5cLi5o+JxklsoEObBSgfgZRk=
```

**File**: `package.nix` (modified, +1/-1)
```diff
@@ -33,7 +33,7 @@ buildGo126Module {
     ];
   };
 
-  vendorHash = "sha256-mc9pPXqIyGk+Zi480mdgLVJMCwXIw+DcV4CkxbwC0xI=";
+  vendorHash = "sha256-7CVAbIiT5qwGbH9Ai/Kc75TZkvvvKRixZYMKz3WmiSM=";
 
   subPackages = [
     "cmd/analyze"
```

#### Recent Merged Pull Requests:
- **PR #2182** (2026-12-01): feat(clean): list JetBrains caches no installed IDE uses (@HaraldNordgren)
- **PR #2181** (2026-12-01): feat(clean): clear micromamba's download index and package archives (@HaraldNordgren)
- **PR #2180** (2026-12-01): fix(clean): size the go clean budget to the cache it resets (@HaraldNordgren)
- **PR #2179** (2026-12-01): fix(installer): list and stop without a terminal instead of drawing the menu (@divya0795)
- **PR #2173** (2026-12-01): feat(clean): point to mo analyze when the disk stays critical (@HaraldNordgren)
- **PR #2172** (2026-12-01): fix(core): step up to 1.0MB and 1.00GB instead of 1000KB and 1000.0MB on Linux (@NotAFlightRisk)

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

## X. clean): size the go clean budget to the cache it resets

**RULE**:
When implementing operations in `.claude/rules/clean-dev.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in tw93/Mole. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `70538d85`: clean): size the go clean budget to the cache it resets. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Shell data structures, boundary deserialization, API parsing, or resource lifecycles matching `.claude/rules/clean-dev.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```shell
// Verified production-grade fix pattern:
- **`go clean` gets a budget sized to the root it resets** (`_owner_clean_budget_sec`): 30 MB/s of the size the row measured first, never below `MOLE_TIMEOUT_PKG_CLEANUP_SEC` and capped at 300 s; an unmeasured size and a dry run keep that flat budget. A reset unlinks every file, so its time grows with the cache: on an Intel Mac (macOS 12.7.6) a 2.86 GB, 96,649-file module cache took 31.1 s right after the row's size walk, and the flat 20 s stopped a user's 2.3 GB cache on every run, leaving part of it and counting none of what went. No kill point tried (4, 5, 5.5, 6, 8 and 20 s into `go clean -modcache`) left a module Go trusts while files are missing: APFS orders `cache/` (the `.ziphash` records) ahead of the large hosts, so Go re-extracts what remains; a kill inside a host listed before `cache/` could still leave one, which is why the budget follows the work instead of cutting it short. Locked by `clean_dev_go sizes the go clean budget to the cache it measured` and `owner cleanup budget keeps the flat floor for small, unmeasured and fractional cases` in `tests/clean_dev_caches.bats`.
```

**NEGATIVE CONSTRAINT**:
```shell
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `70538d85` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
