# Domain G — Architecture Intelligence: Architecture Intelligence: tw93-mole-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "tw93-mole-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-10T08:21:57.475Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-tw93-mole-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [tw93-mole-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-10T08:21:57.475Z`  
> **Learning ID**: `LEARN-EVO-tw93-mole-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), A (Human & Need Intelligence), H (Technical Construction Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), L (Deployment & Operations Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 62%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from tw93-mole-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/tw93-mole-learnings.md`  
> **Source**: github ([https://github.com/tw93/Mole](https://github.com/tw93/Mole))  
> **Source Version**: `729d13c1`  
> **License**: GPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-10T08:21:49.306Z  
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
> **Harvest Timestamp**: 2026-12-10T08:21:25.073Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `tw93/Mole`
- **Description**: 🐹 Open-source Mac and PC cleaner. Keep your machine clean, light, and running like new. Fast CLI, plus native Mac and Windows apps.
- **Primary Language / Ecosystem**: Shell
- **Discovered Manifests / Configurations**: go.mod, README.md
- **Stars / Engagement**: 77736 stars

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
// v16: full Home and ~/Library browse totals no longer populate overview caches.
// v17: folded directories include their file counts in TotalFiles.
const cacheSchemaVersion = 17

type overviewSizeSnapshot struct {
	Size          int64     `json:"size"`
	Partial       bool      `json:"partial,omitempty"`
	Filtered      bool      `json:"filtered,omitempty"`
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
	size, state, _, err := loadStoredOverviewSnapshot(path)
	return size, state, err
}

// loadUnfilteredOverviewMeasurement returns a stored overview snapshot only
// when it was measured without overview exclusions and the directory currently
// has no overview-ignored subtrees. Full-browse scanners use this guard so a
// filtered overview snapshot (e.g. ~/Library without CloudStorage) is never
// reused for full-directory accounting, even if the excluded folder was later
// renamed or moved.
func loadUnfilteredOverviewMeasurement(path string) (int64, scanState, error) {
	if overviewMeasurementExcludesSubtrees(path) {
		return 0, scanComplete, os.ErrNotExist
	}
	size, state, filtered, err := loadStoredOverviewSnapshot(path)
	if err != nil {
		return 0, scanComplete, err
	}
	if filtered {
		return 0, scanComplete, os.ErrNotExist
	}
	return size, state, nil
}

func loadStoredOverviewSnapshot(path string) (int64, scanState, bool, error) {
	if path == "" {
		return 0, scanComplete, false, fmt.Errorf("empty path")
	}
	path = filepath.Clean(path)
	overviewSnapshotMu.Lock()
	defer overviewSnapshotMu.Unlock()
	if err := ensureOverviewSnapshotCacheLocked(); err != nil {
		return 0, scanComplete, false, err
	}
	if overviewSnapshotCache == nil {
		return 0, scanComplete, false, fmt.Errorf("snapshot cache unavailable")
	}
	if snapshot, ok := overviewSnapshotCache[path]; ok && snapshot.Size > 0 {
		if stampWithin(time.Now(), snapshot.Updated, overviewCacheTTL) {
			if snapshot.Partial {
				return snapshot.Size, scanPartial, snapshot.Filtered, nil
			}
			return snapshot.Size, scanComplete, snapshot.Filtered, nil
		}
		return 0, scanComplete, false, fmt.Errorf("snapshot expired")
	}
	return 0, scanComplete, false, fmt.Errorf("snapshot not found")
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
		existing.Filtered == filtered &&
		stampWithin(time.Now(), existing.Updated, overviewCacheTTL/overviewRefreshDivisor) {
		return nil
	}
	overviewSnapshotCache[path] = overviewSizeSnapshot{
		Size:          size,
		Partial:       partial,
		Filtered:      filtered,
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
	for _, entry := range aged[:len(aged)-overviewCacheKeepEntr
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
				// Size files as the scanner does, so a sparse file counts its
				// allocated blocks, as du does for the directories above.
				total += getActualFileSize(filepath.Join(dir, entry.Name()), info)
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
- **Issue #2359** (2026-12-10): **[Mac App Bug] doesn't see your need to update mole**
  *Symptoms*: ### Mole Mac app version  1.24.0 (425)  ### macOS version  27.2.1  ### Mac model  Mac17,8 (Apple M5 Pro)  ### Affected area  Analyze  ### What happened?  I used updatest but i prefer mole - which I love.  However both apps listed the same apps that needed updating but Updatest listed mole and mole didn't list it.  When I clicked check for updates - there was one.  Might make sense to check yourself as part of the scan.  ### Steps to reproduce  just use it  ### Expected behavior  notifiy that it needed to be updated along with the other apps to be updated  ### Screenshots or safe logs  no need  ### Before submitting  - [x] I updated to the latest stable Mole Mac app, reopened it, and reproduced this problem (or this report explains why I cannot update). - [x] I did not include license keys, order numbers, or private data.

- **Issue #2356** (2026-12-09): **[Mac App Bug]Application Support/Microsoft目录分析不全**
  *Symptoms*: ### Mole Mac app version  1.24.0 (425)  ### macOS version  27.2.1  ### Mac model  Mac16,7 (Apple M4 Pro)  ### Affected area  Analyze  ### What happened?  <img width="2400" height="1544" alt="image" src="https://github.com/user-attachments/assets/7cc1f9fb-30ff-48f6-b225-ec1bd2ed57c1" />  <img width="1334" height="94" alt="image" src="https://github.com/user-attachments/assets/07d4bd34-3414-4bf0-ab02-a9bbe77c9d1a" />   ~/Library/Application\ Support/Microsoft/ 目录扫描出来的不全，edge已经早卸载了，计划是要清理EdgeUpdater的，分析里没扫出来  ### Steps to reproduce  1. 点击分析进入 ~/Library/Application\ Support/Microsoft/  2. 使用命令行查看ls ~/Library/Application\ Support/Microsoft/   ### Expected behavior  能够扫描出EdgeUpdater  ### Screenshots or safe logs  _No response_  ### Before submitting  - [x] I updated to the latest stable Mole Mac app, reopened it, and reproduced this problem (or this report explains why I cannot update). - [x] I did not include license keys, order numbers, or private data.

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

### Incident Patch 1: `7b0e91a1` (2026-12-08)
**Commit Message**: fix(clean): remove dangling symlinks in safe_remove and Trash cleanup (#2347)

Handle dangling symlinks in safe_remove and clean_trash while keeping safe_sudo_remove fail-closed on symlinks, and harden symlink target normalization across up to 40 hops.

**File**: `lib/clean/user.sh` (modified, +1/-1)
```diff
@@ -75,7 +75,7 @@ clean_trash() {
             # Each item is measured; one large folder takes over a second.
             start_section_spinner "Measuring Trash..."
             while IFS= read -r -d '' trash_item; do
-                [[ -e "$trash_item" ]] || continue
+                [[ -e "$trash_item" || -L "$trash_item" ]] || continue
                 if is_path_whitelisted "$trash_item" 2> /dev/null ||
                     (declare -f holds_compiled_model_cache > /dev/null 2>&1 &&
                         holds_compiled_model_cache "$trash_item" 2> /dev/null); then
```

**File**: `lib/core/file_ops.sh` (modified, +114/-12)
```diff
@@ -1251,6 +1251,108 @@ _mole_record_uninstall_refusal() {
     _MOLE_UNINSTALL_REFUSAL_REASONS+=("$2")
 }
 
+# Resolve a symlink target component-by-component from the symlink's physical
+# parent directory. Expands intermediate symlinks (including dangling ones) up
+# to a hop cap so symlink loops fail closed and chains like `middle/child`
+# (where `middle -> /etc/missing`) still trip protected-path checks. Preserves
+# literal trailing newlines via sentinels on pwd/readlink.
+_MOLE_RESOLVED_SYMLINK_TARGET=""
+_mole_resolve_symlink_target_path() {
+    local link_path="$1"
+    local link_target="$2"
+    _MOLE_RESOLVED_SYMLINK_TARGET=""
+
+    local -a stack=()
+    local depth=0
+    local pending=""
+
+    if [[ "$link_target" == /* ]]; then
+        pending="${link_target#/}"
+    else
+        local link_dir="${link_path%/*}"
+        [[ -n "$link_dir" ]] || link_dir="/"
+        local physical_link_dir=""
+        physical_link_dir=$(CDPATH='' cd -P -- "$link_dir" 2> /dev/null && pwd -P && printf x) || return 1
+        physical_link_dir="${physical_link_dir%$'\n'x}"
+
+        local init_rest="${physical_link_dir#/}"
+        local init_seg=""
+        while [[ -n "$init_rest" ]]; do
+            if [[ "$init_rest" == */* ]]; then
+                init_seg="${init_rest%%/*}"
+                init_rest="${init_rest#*/}"
+            else
+                init_seg="$init_rest"
+                init_rest=""
+            fi
+            [[ -n "$init_seg" ]] || continue
+            stack[depth]="$init_seg"
+            depth=$((depth + 1))
+        done
+        pending="$link_target"
+    fi
+
+    local hops=0
+    local max_hops=40
+    local segment="" cur_path="" next_path="" next_target="" i=0
+    while [[ -n "$pending" ]]; do
+        if [[ "$pending" == */* ]]; then
+            segment="${pending%%/*}"
+            pending="${pending#*/}"
+        else
+            segment="$pending"
+            pending=""
+        fi
+        case "$segment" in
+            "" | ".")
+                continue
+                ;;
+            "..")
+                if [[ $depth -gt 0 ]]; then
+                    depth=$((depth - 1))
+                    unset "stack[$depth]"
+                fi
+                continue
+                ;;
+        esac
+
+        cur_path=""
+        i=0
+        while [[ $i -lt $depth ]]; do
+            cur_path+="/${stack[i]}"
+            i=$((i + 1))
+        done
+        next_path="${cur_path}/${segment}"
+
+        if [[ -L "$next_path" ]]; then
+            hops=$((hops + 1))
+            [[ $hops -le $max_hops ]] || return 1
+            next_target=$(readlink -n -- "$next_path" 2> /dev/null && printf x) || return 1
+            next_target="${next_target%x}"
+            if [[ "$next_target" == /* ]]; then
+                stack=()
+                depth=0
+                pending="${next_target#/}${pending:+/$pending}"
+            else
+                pending="${next_target}${pending:+/$pending}"
+            fi
+            continue
+        fi
+
+        stack[depth]="$segment"
+        depth=$((depth + 1))
+    done
+
+    local normalized=""
+    i=0
+    while [[ $i -lt $depth ]]; do
+        normalized+="/${stack[i]}"
+        i=$((i + 1))
+    done
+    [[ -n "$normalized" ]] || normalized="/"
+    _MOLE_RESOLVED_SYMLINK_TARGET="$normalized"
+}
+
 # Validate path for deletion (absolute, no traversal, not system dir)
 # A refusal leaves its fixed operations-log reason in _MOLE_VALIDATION_REASON
 # so the sink that asked can record why the path stayed.
@@ -1297,23 +1399,23 @@ validate_path_for_deletion() {
 
     # Check symlink target if path is a symbolic link
     if [[ -L "$path" ]]; then
-        local link_target
-        link_target=$(readlink "$path" 2> /dev/null) || {
+        local link_target=""
+        link_target=$(readlink -n -- "$path" 2> /dev/null && printf x) || {
             log_error "Cannot read symlink: $path"
             return 1
         }
+        link_target="${link_target%x}"
 
-        # Resolve relative symlinks to absolute paths for validation
-        local resolved_target="$link_target"
-        if [[ "$link_target" != /* ]]; then
-            local link_dir
-            link_dir=$(dirname "$path")
-            resolved_target=$(cd "$link_dir" 2> /dev/null && cd "$(dirname "$link_target")" 2> /dev/null && pwd)/$(basename "$link_target") || resolved_target=""
+        if ! _mole_resolve_symlink_target_path "$policy_path" "$link_target"; then
+            log_error "Cannot resolve symlink target: $path -> $link_target"
+            return 1
         fi
+        local resolved_target="$_MOLE_RESOLVED_SYMLINK_TARGET"
 
         # Validate resolved target against protected paths
         if [[ -n "$resolved_target" ]]; then
-            resolved_target=$(_mole_normalize_deletion_policy_path "$resolved_target")
+            resolved_target=$(_mole_normalize_deletion_policy_path "$resolved_target" && printf x)
+            res
```

**File**: `tests/clean_user_core.bats` (modified, +110/-0)
```diff
@@ -1398,6 +1398,116 @@ EOF
     [[ "$output" == *"Trash · would empty, 3 items"* ]]
 }
 
+@test "clean_trash previews and removes dangling symlinks without leaving them behind" {
+    local test_home="$HOME/trash-dangling-symlink-home"
+    rm -rf "$test_home" # SAFE: reset this test's temporary HOME fixture
+    mkdir -p "$test_home/.Trash" "$test_home/keep_dir"
+    printf 'keep\n' > "$test_home/keep_dir/keep.txt"
+    ln -s "$test_home/nonexistent/target" "$test_home/.Trash/dangling_link"
+    ln -s "$test_home/keep_dir" "$test_home/.Trash/live_link"
+
+    run env HOME="$test_home" PROJECT_ROOT="$PROJECT_ROOT" /bin/bash --noprofile --norc << 'EOF'
+set -euo pipefail
+source "$PROJECT_ROOT/lib/core/common.sh"
+source "$PROJECT_ROOT/lib/clean/user.sh"
+eval "$(awk '/^register_dry_run_cleanup_target\(\)/,/^}/' "$PROJECT_ROOT/bin/clean.sh")"
+eval "$(awk '/^append_dry_run_cleanup_target\(\)/,/^}/' "$PROJECT_ROOT/bin/clean.sh")"
+eval "$(awk '/^record_dry_run_cleanup_target\(\)/,/^}/' "$PROJECT_ROOT/bin/clean.sh")"
+CLEAN_PREVIEW_LEDGER_FILE="$HOME/.ledger"
+: > "$CLEAN_PREVIEW_LEDGER_FILE"
+DRY_RUN=true
+stop_section_spinner() { :; }
+start_section_spinner() { :; }
+note_activity() { :; }
+is_path_whitelisted() { return 1; }
+clean_trash
+EOF
+
+    [ "$status" -eq 0 ] || {
+        echo "$output"
+        return 1
+    }
+    [[ "$output" == *"Trash · would empty, 2 items"* ]] || {
+        echo "$output"
+        return 1
+    }
+    [[ -L "$test_home/.Trash/dangling_link" ]] || {
+        echo "dry-run removed dangling_link"
+        return 1
+    }
+    [[ -L "$test_home/.Trash/live_link" ]] || {
+        echo "dry-run removed live_link"
+        return 1
+    }
+    tr '\0' '\n' < "$test_home/.ledger" > "$test_home/.ledger.lines"
+    grep -Fxq "$test_home/.Trash/dangling_link" "$test_home/.ledger.lines" || {
+        echo "dry-run ledger missed dangling_link"
+        return 1
+    }
+
+    run env HOME="$test_home" PROJECT_ROOT="$PROJECT_ROOT" /bin/bash --noprofile --norc << 'EOF'
+set -euo pipefail
+source "$PROJECT_ROOT/lib/core/common.sh"
+source "$PROJECT_ROOT/lib/clean/user.sh"
+DRY_RUN=false
+start_section_spinner() { :; }
+stop_section_spinner() { :; }
+start_inline_spinner() { :; }
+stop_inline_spinner() { :; }
+note_activity() { :; }
+is_path_whitelisted() { return 1; }
+debug_log() { :; }
+clean_trash
+EOF
+
+    [ "$status" -eq 0 ] || {
+        echo "$output"
+        return 1
+    }
+    [[ "$output" == *"Trash · emptied, 2 items"* ]] || {
+        echo "$output"
+        return 1
+    }
+    [[ ! -L "$test_home/.Trash/dangling_link" && ! -e "$test_home/.Trash/dangling_link" ]] || {
+        echo "dangling_link remained on disk"
+        return 1
+    }
+    [[ ! -L "$test_home/.Trash/live_link" && ! -e "$test_home/.Trash/live_link" ]] || {
+        echo "live_link remained on disk"
+        return 1
+    }
+    [[ -f "$test_home/keep_dir/keep.txt" ]] || {
+        echo "live_link target was damaged"
+        return 1
+    }
+
+    # A second pass must see an empty Trash rather than repeating "emptied, 1 item".
+    run env HOME="$test_home" PROJECT_ROOT="$PROJECT_ROOT" /bin/bash --noprofile --norc << 'EOF'
+set -euo pipefail
+source "$PROJECT_ROOT/lib/core/common.sh"
+source "$PROJECT_ROOT/lib/clean/user.sh"
+DRY_RUN=false
+start_section_spinner() { :; }
+stop_section_spinner() { :; }
+start_inline_spinner() { :; }
+stop_inline_spinner() { :; }
+note_activity() { :; }
+is_path_whitelisted() { return 1; }
+debug_log() { :; }
+clean_trash
+EOF
+
+    rm -rf "$test_home" # SAFE: test fixture HOME
+    [ "$status" -eq 0 ] || {
+        echo "$output"
+        return 1
+    }
+    [[ "$output" == "" ]] || {
+        echo "second pass unexpectedly reported: $output"
+        return 1
+    }
+}
+
 @test "clean_trash dry run stops when the final Trash validation times out" {
     rm -rf "$HOME/.Trash" # SAFE: reset this test's temporary HOME fixture before populating it
     mkdir -p "$HOME/.Trash"
```

**File**: `tests/file_ops_safe_remove_symlink.bats` (modified, +208/-0)
```diff
@@ -94,3 +94,211 @@ EOF
     [[ -L "$link" ]] || { echo "whitelisted link was deleted"; return 1; }
     [[ -d "$target" ]] || { echo "symlink target was damaged"; return 1; }
 }
+
+@test "safe_remove unlinks dangling symlinks including missing relative dirs" {
+    local abs_link="$SANDBOX/dangling_abs"
+    local rel_link="$SANDBOX/dangling_rel"
+    ln -s "$SANDBOX/nonexistent/target" "$abs_link"
+    ln -s "missing_dir/System" "$rel_link"
+
+    run /bin/bash --noprofile --norc <<EOF
+$(prelude)
+safe_remove "$abs_link" true
+safe_remove "$rel_link" true
+EOF
+
+    [ "$status" -eq 0 ] || { echo "$output"; return 1; }
+    [[ ! -L "$abs_link" && ! -e "$abs_link" ]] || { echo "absolute dangling link survived"; return 1; }
+    [[ ! -L "$rel_link" && ! -e "$rel_link" ]] || { echo "relative dangling link survived"; return 1; }
+}
+
+@test "safe_remove returns 0 cleanly for a non-existent path" {
+    local missing="$SANDBOX/does_not_exist"
+
+    run /bin/bash --noprofile --norc <<EOF
+$(prelude)
+safe_remove "$missing" true
+EOF
+
+    [ "$status" -eq 0 ] || { echo "$output"; return 1; }
+    [[ ! -e "$missing" && ! -L "$missing" ]] || { echo "unexpected path created"; return 1; }
+}
+
+@test "safe_remove unlinks a live symlink without touching its target" {
+    local target="$SANDBOX/live_dir"
+    local link="$SANDBOX/live_link"
+    mkdir -p "$target"
+    printf 'keep me' > "$target/data.txt"
+    ln -s "$target" "$link"
+
+    run /bin/bash --noprofile --norc <<EOF
+$(prelude)
+safe_remove "$link" true
+EOF
+
+    [ "$status" -eq 0 ] || { echo "$output"; return 1; }
+    [[ ! -L "$link" && ! -e "$link" ]] || { echo "live symlink survived"; return 1; }
+    [[ -d "$target" && -f "$target/data.txt" ]] || { echo "symlink target was damaged"; return 1; }
+}
+
+@test "safe_remove honours dry-run for a dangling symlink" {
+    local link="$SANDBOX/dry_dangling"
+    ln -s "$SANDBOX/missing_target" "$link"
+
+    run /bin/bash --noprofile --norc <<EOF
+$(prelude)
+export MOLE_DRY_RUN=1
+record_dry_run_cleanup_target() { printf 'RECORDED:%s\n' "\$1"; }
+safe_remove "$link" true
+EOF
+
+    [ "$status" -eq 0 ] || { echo "$output"; return 1; }
+    [[ "$output" == *"RECORDED:$link"* ]] || { echo "dry-run did not record dangling symlink: $output"; return 1; }
+    [[ -L "$link" ]] || { echo "dry-run deleted dangling symlink"; return 1; }
+}
+
+@test "safe_remove refuses a dangling symlink pointing into a protected system path" {
+    local abs_link="$SANDBOX/sys_dangling_abs"
+    local rel_link="$SANDBOX/sys_dangling_rel"
+    local rel_missing_prefix="$SANDBOX/sys_dangling_rel_missing_prefix"
+    ln -s "/System/Library/missing_dir/missing" "$abs_link"
+    ln -s "../../../../../../../../../../../../System/Library/missing_dir/missing" "$rel_link"
+    ln -s "missing_intermediate/../../../../../../../../../../../../System/Library/missing_dir/missing" "$rel_missing_prefix"
+
+    run /bin/bash --noprofile --norc <<EOF
+$(prelude)
+if safe_remove "$abs_link" true; then echo "ABS_ALLOWED"; exit 1; fi
+if safe_remove "$rel_link" true; then echo "REL_ALLOWED"; exit 1; fi
+if safe_remove "$rel_missing_prefix" true; then echo "REL_MISSING_ALLOWED"; exit 1; fi
+EOF
+
+    [ "$status" -eq 0 ] || { echo "$output"; return 1; }
+    [[ -L "$abs_link" ]] || { echo "absolute protected-target dangling symlink was deleted"; return 1; }
+    [[ -L "$rel_link" ]] || { echo "relative protected-target dangling symlink was deleted"; return 1; }
+    [[ -L "$rel_missing_prefix" ]] || { echo "relative missing-prefix protected-target dangling symlink was deleted"; return 1; }
+}
+
+@test "safe_remove resolves relative dangling symlinks from physical parent when parent is symlinked" {
+    local real_parent="$SANDBOX/real"
+    local deep_holder="$SANDBOX/a/b/c/d"
+    local sym_parent="$deep_holder/parent_link"
+    local special_dir="$SANDBOX/-dir with spaces [1]"
+    local special_sym_parent="$SANDBOX/special_parent_link"
+    mkdir -p "$real_parent" "$deep_holder" "$special_dir"
+    ln -s "$real_parent" "$sym_parent"
+    ln -s "$special_dir" "$special_sym_parent"
+
+    # Compute the exact depth of real_parent from / so the relative target hits
+    # /System/Library/missing_dir/missing from the physical parent, while a
+    # lexical resolution from sym_parent (4 levels deeper) would NOT reach /.
+    local physical_real_parent ups="" rest=""
+    physical_real_parent=$(CDPATH='' cd -P -- "$real_parent" && pwd -P)
+    rest="${physical_real_parent#/}"
+    while [[ -n "$rest" ]]; do
+        ups+="../"
+        if [[ "$rest" == */* ]]; then
+            rest="${rest#*/}"
+        else
+            rest=""
+        fi
+    done
+
+    ln -s -- "${ups}System/Library/missing_dir/missing" "$real_parent/to_system"
+    ln -s -- "-missing * dir/leaf [2]" "$special_dir/safe_special_link"
+
+    run /bin/bash --noprofile --norc <<EOF
+$(prelude)
+if safe_remove "$sym_parent/to_system" true; then
+    echo "SYMLINK_PARENT_TO_SYSTEM_AL
```

---

### Incident Patch 2: `db513adf` (2026-12-09)
**Commit Message**: fix(uninstall): match a Homebrew app by the cask token --list prints (#2358)

Fall back to reading installed Caskroom INSTALL_RECEIPT.json app artifacts and confirming get_brew_cask_name when mo uninstall <name> finds no display or directory match, keeping name matches first and refusing shared tokens cleanly.

**File**: `bin/uninstall.sh` (modified, +42/-0)
```diff
@@ -2126,6 +2126,48 @@ match_apps_by_name() {
             done
         fi
 
+        # `mo uninstall --list` prints the cask token as uninstall_name for
+        # Homebrew apps, so a token that names no app must still find its app.
+        if [[ "$found" == "false" ]]; then
+            local -a cask_indices=() cask_apps=()
+            local cask_app cask_line cask_app_path cask_token cask_rc
+            while IFS= read -r cask_line; do
+                [[ -n "$cask_line" ]] && cask_apps+=("$cask_line")
+            done < <(brew_cask_token_app_names "$search_lower")
+            if [[ ${#cask_apps[@]} -gt 0 ]]; then
+                idx=0
+                for app_data in "${apps_data[@]}"; do
+                    IFS='|' read -r _ cask_app_path _ <<< "$app_data"
+                    for cask_app in "${cask_apps[@]}"; do
+                        [[ "${cask_app_path##*/}" == "$cask_app" ]] || continue
+                        cask_rc=0
+                        cask_token=$(get_brew_cask_name "$cask_app_path" 2> /dev/null) || cask_rc=$?
+                        [[ $cask_rc -ge 128 ]] && return "$cask_rc"
+                        [[ $cask_rc -eq 0 && "$cask_token" == "$search_lower" ]] && cask_indices+=("$idx")
+                        break
+                    done
+                    idx=$((idx + 1))
+                done
+            fi
+            if [[ ${#cask_indices[@]} -gt 1 ]]; then
+                uninstall_warn_ambiguous_name "$search_term" "${cask_indices[@]}"
+                found=true
+            elif [[ ${#cask_indices[@]} -eq 1 ]]; then
+                idx="${cask_indices[0]}"
+                local already=false
+                local mi
+                for mi in "${matched_indices[@]+"${matched_indices[@]}"}"; do
+                    [[ -z "$mi" ]] && continue
+                    [[ "$mi" == "$idx" ]] && already=true && break
+                done
+                if [[ "$already" == "false" ]]; then
+                    selected_apps+=("${apps_data[$idx]}")
+                    matched_indices+=("$idx")
+                fi
+                found=true
+            fi
+        fi
+
         if [[ "$found" == "false" ]]; then
             # %s, not echo -e: a typed \c would cut the line short.
             printf '%b %s\n' "${YELLOW}Warning:${NC}" "No application found matching '$search_term'"
```

**File**: `lib/uninstall/brew.sh` (modified, +27/-0)
```diff
@@ -576,6 +576,33 @@ _detect_cask_via_brew_list() {
     return 1
 }
 
+# Print the .app names installed cask $1 recorded in its Homebrew install
+# receipt. A token that is no installed cask prints nothing and costs no
+# brew call.
+brew_cask_token_app_names() {
+    local token="$1" room receipt count i j name
+    [[ "$token" =~ ^[a-z0-9][a-z0-9@._+-]*$ ]] || return 1
+    is_homebrew_available || return 1
+    while IFS= read -r room; do
+        [[ -n "$room" && -d "$room/$token" && ! -L "$room/$token" ]] || continue
+        receipt="$room/$token/.metadata/INSTALL_RECEIPT.json"
+        [[ -f "$receipt" && ! -L "$receipt" ]] || continue
+        count=$(plutil -extract uninstall_artifacts raw -o - "$receipt" 2> /dev/null) || continue
+        [[ "$count" =~ ^[0-9]+$ ]] || continue
+        i=0
+        while [[ $i -lt $count ]]; do
+            j=0
+            while name=$(plutil -extract "uninstall_artifacts.$i.app.$j" raw -o - "$receipt" 2> /dev/null); do
+                [[ -n "$name" ]] && printf '%s\n' "${name##*/}"
+                j=$((j + 1))
+            done
+            i=$((i + 1))
+        done
+        return 0
+    done < <(_mole_brew_caskroom_roots)
+    return 1
+}
+
 # Get Homebrew cask name for an app
 # Uses multi-stage detection (fast to slow, deterministic to heuristic):
 #   1. Resolve symlinks fully, check if path is in Caskroom (fast, deterministic)
```

**File**: `tests/brew_uninstall.bats` (modified, +32/-0)
```diff
@@ -1408,3 +1408,35 @@ done
 BASH
     [ "$status" -eq 0 ] || { printf '%s\n' "$output"; return 1; }
 }
+
+@test "brew_cask_token_app_names reads the app names an installed cask recorded" {
+    local room="$HOME/token-caskroom"
+    mkdir -p "$room/two-apps/.metadata" "$room/no-receipt" "$room/real-target/.metadata"
+    printf '%s' '{"uninstall_artifacts":[{"uninstall":[{"quit":"com.example.one"}]},{"app":["One.app","Two.app"]},{"binary":["/usr/local/bin/one"]}]}' \
+        > "$room/two-apps/.metadata/INSTALL_RECEIPT.json"
+    printf '%s' '{"uninstall_artifacts":[{"app":["Linked.app"]}]}' > "$room/real-target/.metadata/INSTALL_RECEIPT.json"
+    ln -s "$room/real-target" "$room/linked-token"
+
+    run env HOME="$HOME" PROJECT_ROOT="$PROJECT_ROOT" ROOM="$room" /bin/bash --noprofile --norc << 'SCRIPT'
+set -euo pipefail
+source "$PROJECT_ROOT/lib/core/common.sh"
+source "$PROJECT_ROOT/lib/uninstall/brew.sh"
+is_homebrew_available() { return 0; }
+_mole_brew_caskroom_roots() { printf '%s\n' "$ROOM"; }
+echo "TWO=$(brew_cask_token_app_names two-apps | tr '\n' ',')"
+brew_cask_token_app_names no-receipt > "$HOME/no-receipt.out" || echo "NO_RECEIPT_RC=$?"
+echo "NO_RECEIPT_OUT=$(cat "$HOME/no-receipt.out")"
+brew_cask_token_app_names linked-token > /dev/null || echo "LINKED=refused"
+brew_cask_token_app_names "../two-apps" > /dev/null || echo "TRAVERSAL=refused"
+brew_cask_token_app_names "Two-Apps" > /dev/null || echo "UPPER=refused"
+brew_cask_token_app_names missing-token > /dev/null || echo "MISSING=refused"
+SCRIPT
+
+    [ "$status" -eq 0 ] || { echo "$output"; return 1; }
+    [[ "$output" == *"TWO=One.app,Two.app,"* ]] || { echo "$output"; return 1; }
+    [[ "$output" == *"NO_RECEIPT_RC=1"* && "$output" == *"NO_RECEIPT_OUT="$'\n'* ]] || { echo "$output"; return 1; }
+    [[ "$output" == *"LINKED=refused"* ]] || { echo "$output"; return 1; }
+    [[ "$output" == *"TRAVERSAL=refused"* ]] || { echo "$output"; return 1; }
+    [[ "$output" == *"UPPER=refused"* ]] || { echo "$output"; return 1; }
+    [[ "$output" == *"MISSING=refused"* ]] || { echo "$output"; return 1; }
+}
```

**File**: `tests/test_match_apps_helper.sh` (modified, +4/-0)
```diff
@@ -25,6 +25,10 @@ eval "$(
         -e '/^match_apps_by_name()[[:space:]]*{/,/^}$/p' "${_uninstall_script}"
 )"
 
+# The cask-token fallback lives in lib/uninstall/brew.sh; a test that does not
+# define it sees no installed cask.
+declare -F brew_cask_token_app_names > /dev/null || brew_cask_token_app_names() { return 1; }
+
 unset _test_helper_dir
 unset _repo_root
 unset _uninstall_script
```

**File**: `tests/uninstall_extended.bats` (modified, +69/-0)
```diff
@@ -4557,3 +4557,72 @@ EOF
         fi
     done
 }
+
+@test "match_apps_by_name finds a Homebrew app by the cask token --list prints" {
+    run /bin/bash --noprofile --norc << 'SCRIPT'
+set -euo pipefail
+selected_apps=()
+apps_data=(
+	"1000|/Applications/Visual Studio Code.app|Code|com.microsoft.VSCode|500 MB|1000000|512000"
+	"1001|/Volumes/Spare/Applications/Visual Studio Code.app|Code|com.microsoft.VSCode|500 MB|1000001|512000"
+	"1002|/Applications/Gemini.app|Gemini|com.google.Gemini|300 MB|1000002|307200"
+)
+source "$PROJECT_ROOT/tests/test_match_apps_helper.sh"
+brew_cask_token_app_names() { [[ "$1" == visual-studio-code ]] && echo "Visual Studio Code.app"; return 0; }
+get_brew_cask_name() { [[ "$1" == "/Applications/Visual Studio Code.app" ]] && echo visual-studio-code; }
+match_apps_by_name "visual-studio-code"
+echo "count=${#selected_apps[@]}"
+echo "match=${selected_apps[0]-}"
+SCRIPT
+
+    [ "$status" -eq 0 ] || { echo "$output"; return 1; }
+    [[ "$output" == *"count=1"* ]] || { echo "$output"; return 1; }
+    [[ "$output" == *"match=1000|/Applications/Visual Studio Code.app|"* ]] || { echo "$output"; return 1; }
+}
+
+@test "match_apps_by_name prefers a name match over a cask token" {
+    run /bin/bash --noprofile --norc << 'SCRIPT'
+set -euo pipefail
+selected_apps=()
+apps_data=(
+	"1000|/Applications/Foo.app|Foo|com.example.Foo|1 MB|1000000|1024"
+	"1001|/Applications/Bar.app|Bar|com.example.Bar|1 MB|1000001|1024"
+)
+source "$PROJECT_ROOT/tests/test_match_apps_helper.sh"
+brew_cask_token_app_names() { echo "CASK_PROBED:$1" >&2; echo "Bar.app"; }
+get_brew_cask_name() { echo foo; }
+match_apps_by_name "foo"
+echo "count=${#selected_apps[@]}"
+echo "match=${selected_apps[0]-}"
+SCRIPT
+
+    [ "$status" -eq 0 ] || { echo "$output"; return 1; }
+    [[ "$output" == *"count=1"* ]] || { echo "$output"; return 1; }
+    [[ "$output" == *"match=1000|/Applications/Foo.app|"* ]] || { echo "$output"; return 1; }
+    [[ "$output" != *"CASK_PROBED"* ]] || { echo "$output"; return 1; }
+}
+
+@test "match_apps_by_name skips a cask token several apps share and reports an unknown token" {
+    run /bin/bash --noprofile --norc << 'SCRIPT'
+set -euo pipefail
+selected_apps=()
+apps_data=(
+	"1000|/Applications/Tool.app|Tool|com.example.Tool|1 MB|1000000|1024"
+	"1001|$HOME/Applications/Tool.app|Tool|com.example.Tool|1 MB|1000001|1024"
+)
+mole_terminal_safe_text() { printf '%s' "$1"; }
+source "$PROJECT_ROOT/tests/test_match_apps_helper.sh"
+brew_cask_token_app_names() { [[ "$1" == shared-token ]] && echo "Tool.app"; return 0; }
+get_brew_cask_name() { echo shared-token; }
+match_apps_by_name "shared-token"
+echo "count=${#selected_apps[@]}"
+match_apps_by_name "no-such-token"
+echo "count2=${#selected_apps[@]}"
+SCRIPT
+
+    [ "$status" -eq 0 ] || { echo "$output"; return 1; }
+    [[ "$output" == *"'shared-token' matches 2 applications"* ]] || { echo "$output"; return 1; }
+    [[ "$output" == *"count=0"* ]] || { echo "$output"; return 1; }
+    [[ "$output" == *"No application found matching 'no-such-token'"* ]] || { echo "$output"; return 1; }
+    [[ "$output" == *"count2=0"* ]] || { echo "$output"; return 1; }
+}
```

---

### Incident Patch 3: `4dfb7935` (2026-12-08)
**Commit Message**: fix(installer): escape Info-ZIP wildcard characters in archive basename (#2345)

Prevent Info-ZIP zipinfo/unzip wildcard expansion on personal archives containing *, ?, [, ], or \ by resolving the ZIP binary path beforehand, entering the parent directory inside run_with_timeout, and escaping only the basename.

**File**: `bin/installer.sh` (modified, +89/-1)
```diff
@@ -64,6 +64,60 @@ elif command -v unzip > /dev/null 2>&1; then
     ZIP_LIST_CMD=(unzip -Z -1)
 fi
 
+# Info-ZIP zipinfo/unzip enable wildcard/backslash parsing for the whole archive
+# argument whenever *, ?, or [ appears anywhere in it (including parent dirs).
+# Escape only the basename (after cd into the parent directory when special
+# characters appear anywhere in the path) and guard leading hyphens with ./.
+_INSTALLER_ZIP_LIST_ARG_REPLY=""
+_installer_zip_escape_basename() {
+    local base="$1"
+    local arg="$base"
+    if [[ "$base" == *"["* || "$base" == *"*"* || "$base" == *"?"* ]]; then
+        local LC_ALL=C
+        local rest="$base" escaped="" ch=""
+        while [[ -n "$rest" ]]; do
+            ch="${rest:0:1}"
+            rest="${rest:1}"
+            case "$ch" in
+                \\) escaped+="\\\\" ;;
+                \[) escaped+='[[]' ;;
+                \*) escaped+='[*]' ;;
+                \?) escaped+='[?]' ;;
+                *) escaped+="$ch" ;;
+            esac
+        done
+        arg="$escaped"
+    fi
+    if [[ "$arg" == -* ]]; then
+        arg="./$arg"
+    fi
+    _INSTALLER_ZIP_LIST_ARG_REPLY="$arg"
+}
+
+# Resolve an external command to an absolute path before changing directories
+# so a relative PATH entry (such as ".") can never execute a decoy binary
+# inside an untrusted scan directory.
+_INSTALLER_CMD_PATH_REPLY=""
+_installer_resolve_cmd_path() {
+    local cmd="$1" resolved="" cmd_dir=""
+    if [[ "$cmd" != */* ]]; then
+        resolved=$(type -P -- "$cmd" 2> /dev/null) || return 1
+    else
+        resolved="$cmd"
+    fi
+    [[ -n "$resolved" ]] || return 1
+    if [[ "$resolved" != /* ]]; then
+        if [[ "$resolved" == */* ]]; then
+            cmd_dir="${resolved%/*}"
+            cmd_dir=$(CDPATH='' cd -P -- "./$cmd_dir" 2> /dev/null && pwd -P) || return 1
+        else
+            cmd_dir=$(pwd -P) || return 1
+        fi
+        resolved="${cmd_dir%/}/${resolved##*/}"
+    fi
+    _INSTALLER_CMD_PATH_REPLY="$resolved"
+}
+
 # Inspect the first N entries only after a complete ZIP listing.
 # Return 0 for an installer, 1 for an ordinary/unreadable/corrupt ZIP;
 # resource failures and timeout/signal statuses abort discovery.
@@ -75,7 +129,41 @@ is_installer_zip() {
     [[ ${#ZIP_LIST_CMD[@]} -gt 0 ]] || return 1
     duration=$(_mole_timeout_with_deadline "$MOLE_TIMEOUT_SHORT_QUERY_SEC" "$deadline") || return $?
     listing=$(create_temp_file) || return "$INSTALLER_EXIT_SCAN_FAILED"
-    run_with_timeout "$duration" "${ZIP_LIST_CMD[@]}" "$zip" > "$listing" 2> /dev/null || rc=$?
+    if [[ "$zip" == *"["* || "$zip" == *"*"* || "$zip" == *"?"* || "$zip" == *\\* || "$zip" == -* ]]; then
+        local base_arg="" dir=""
+        _installer_zip_escape_basename "${zip##*/}"
+        base_arg="$_INSTALLER_ZIP_LIST_ARG_REPLY"
+        if [[ "$zip" == */* ]]; then
+            dir="${zip%/*}"
+            if [[ -z "$dir" ]]; then
+                dir="/"
+            elif [[ "$dir" == "-" ]]; then
+                dir="./-"
+            fi
+            local zip_cmd_bin=""
+            if _installer_resolve_cmd_path "${ZIP_LIST_CMD[0]}"; then
+                zip_cmd_bin="$_INSTALLER_CMD_PATH_REPLY"
+                local -a zip_cmd=("$zip_cmd_bin")
+                if [[ ${#ZIP_LIST_CMD[@]} -gt 1 ]]; then
+                    zip_cmd+=("${ZIP_LIST_CMD[@]:1}")
+                fi
+                # Keep cd inside run_with_timeout so a stalled directory (e.g. a slow mount)
+                # shares the same timeout budget as the archive listing command.
+                # shellcheck disable=SC2016 # Evaluated by the bounded child shell.
+                run_with_timeout "$duration" /bin/bash -c '
+                    CDPATH="" cd -- "$1" > /dev/null 2>&1 || exit 1
+                    shift
+                    exec "$@"
+                ' bash "$dir" "${zip_cmd[@]}" "$base_arg" > "$listing" 2> /dev/null || rc=$?
+            else
+                rc=1
+            fi
+        else
+            run_with_timeout "$duration" "${ZIP_LIST_CMD[@]}" "$base_arg" > "$listing" 2> /dev/null || rc=$?
+        fi
+    else
+        run_with_timeout "$duration" "${ZIP_LIST_CMD[@]}" "$zip" > "$listing" 2> /dev/null || rc=$?
+    fi
     if [[ $rc -eq 0 ]]; then
         duration=$(_mole_timeout_with_deadline "$MOLE_TIMEOUT_SHORT_QUERY_SEC" "$deadline") || rc=$?
         if [[ $rc -eq 0 ]]; then
```

**File**: `tests/installer_zip.bats` (modified, +247/-0)
```diff
@@ -469,3 +469,250 @@ EOF
     ' bash "$PROJECT_ROOT/bin/installer.sh" "$BATS_TEST_TMPDIR/scan-output"
     [ "$status" -eq 0 ]
 }
+
+@test "is_installer_zip: escapes Info-ZIP wildcards in basename only across zipinfo and unzip" {
+    if ! require_zip_support; then
+        return 0
+    fi
+
+    local work="$BATS_TEST_TMPDIR/glob-edge"
+    mkdir -p "$work/app_src/MyApp.app" "$work/plain_src" "$work/dir[1]"
+    touch "$work/app_src/MyApp.app/binary" "$work/plain_src/readme.txt"
+
+    # Non-installer archives whose basenames would glob onto installer siblings without escaping.
+    (cd "$work/app_src" && zip -q -r "$work/notes1.zip" MyApp.app)
+    (cd "$work/plain_src" && zip -q -r "$work/notes[1].zip" readme.txt)
+
+    (cd "$work/app_src" && zip -q -r "$work/nega.zip" MyApp.app)
+    (cd "$work/plain_src" && zip -q -r "$work/neg[!x].zip" readme.txt)
+
+    (cd "$work/app_src" && zip -q -r "$work/axb1c\\d1.zip" MyApp.app)
+    (cd "$work/plain_src" && zip -q -r "$work/a*b?c\\d[1].zip" readme.txt)
+
+    (cd "$work/plain_src" && zip -q -r "$work/broken[name.zip" readme.txt)
+    (cd "$work/app_src" && zip -q -r "$work/MyApp[2].zip" MyApp.app)
+
+    # Literal backslash without wildcard trigger must stay untouched for Info-ZIP.
+    (cd "$work/app_src" && zip -q -r "$work/a\\b.zip" MyApp.app)
+    (cd "$work/app_src" && zip -q -r "$work/plainb.zip" MyApp.app)
+    (cd "$work/plain_src" && zip -q -r "$work/plain\\b.zip" readme.txt)
+
+    # Parent directory containing [...] must NOT enable backslash unescaping in basename.
+    (cd "$work/app_src" && zip -q -r "$work/dir[1]/MyApp.zip" MyApp.app)
+    (cd "$work/app_src" && zip -q -r "$work/dir[1]/MyApp[2].zip" MyApp.app)
+    (cd "$work/app_src" && zip -q -r "$work/dir[1]/notes1.zip" MyApp.app)
+    (cd "$work/plain_src" && zip -q -r "$work/dir[1]/notes[1].zip" readme.txt)
+    (cd "$work/app_src" && zip -q -r "$work/dir[1]/foobar.zip" MyApp.app)
+    (cd "$work/plain_src" && zip -q -r "$work/dir[1]/foo\\bar.zip" readme.txt)
+
+    # Leading-hyphen basenames (both inside wildcard parent dirs and bare relative names).
+    (cd "$work/app_src" && zip -q -r "$work/-dash.zip" MyApp.app)
+    (cd "$work/app_src" && zip -q -r "$work/dir[1]/-dashbar.zip" MyApp.app)
+    (cd "$work/plain_src" && zip -q -r "$work/dir[1]/-dash\\bar.zip" readme.txt)
+    (cd "$work/app_src" && zip -q -r "$work/dir[1]/-dash1.zip" MyApp.app)
+    (cd "$work/plain_src" && zip -q -r "$work/dir[1]/-dash[1].zip" readme.txt)
+
+    local -a backends=()
+    if command -v zipinfo > /dev/null 2>&1; then
+        backends+=("zipinfo")
+    fi
+    if command -v unzip > /dev/null 2>&1; then
+        backends+=("unzip")
+    fi
+
+    local backend
+    for backend in "${backends[@]}"; do
+        # shellcheck disable=SC2016 # The child shell expands its positional arguments.
+        run /bin/bash -euo pipefail -c '
+            export MOLE_TEST_MODE=1
+            source "$1"
+            work="$2"
+            backend="$3"
+            if [[ "$backend" == "zipinfo" ]]; then
+                ZIP_LIST_CMD=(zipinfo -1)
+            else
+                ZIP_LIST_CMD=(unzip -Z -1)
+            fi
+
+            expect_zip() {
+                local path="$1" want="$2" got="NOT_INSTALLER"
+                if is_installer_zip "$path"; then
+                    got="INSTALLER"
+                fi
+                if [[ "$got" != "$want" ]]; then
+                    printf "%s %s: want=%s got=%s\n" "$backend" "$path" "$want" "$got" >&2
+                    return 1
+                fi
+            }
+
+            expect_zip "$work/notes[1].zip" NOT_INSTALLER
+            expect_zip "$work/notes1.zip" INSTALLER
+            expect_zip "$work/neg[!x].zip" NOT_INSTALLER
+            expect_zip "$work/a*b?c\d[1].zip" NOT_INSTALLER
+            expect_zip "$work/broken[name.zip" NOT_INSTALLER
+            expect_zip "$work/MyApp[2].zip" INSTALLER
+            expect_zip "$work/a\b.zip" INSTALLER
+            expect_zip "$work/plain\b.zip" NOT_INSTALLER
+            expect_zip "$work/dir[1]/MyApp.zip" INSTALLER
+            expect_zip "$work/dir[1]/MyApp[2].zip" INSTALLER
+            expect_zip "$work/dir[1]/notes[1].zip" NOT_INSTALLER
+            expect_zip "$work/dir[1]/notes1.zip" INSTALLER
+            expect_zip "$work/dir[1]/foo\bar.zip" NOT_INSTALLER
+            expect_zip "$work/dir[1]/foobar.zip" INSTALLER
+            expect_zip "$work/dir[1]/-dash\bar.zip" NOT_INSTALLER
+            expect_zip "$work/dir[1]/-dash[1].zip" NOT_INSTALLER
+            (cd -- "$work" && expect_zip "-dash.zip" INSTALLER)
+        ' bash "$PROJECT_ROOT/bin/installer.sh" "$work" "$backend"
+        [ "$status" -eq 0 ] || { echo "$backend: $output"; return 1; }
+    done
+}
+
+@test "scan_installers_in_path: does not misclassify wildcard-named personal ZIPs alongside installers" {
+    if ! require_zip_support; then
+        return 0
+    fi
+
+    local work="$BATS_TEST_TMPDIR/scan-glob"
+    mkdir -p "$work/app_
```

#### Recent Merged Pull Requests:
- **PR #2360** (2026-12-09): fix(safety): keep licence caches under var/folders out of the /private allowlist (@evergreen0x1)
- **PR #2358** (2026-12-09): fix(uninstall): match a Homebrew app by the cask token --list prints (@Yuxin-Qiao)
- **PR #2357** (2026-12-09): fix(uninstall): stop listing a symlink to an app already in a scan root (@Yuxin-Qiao)
- **PR #2354** (2026-12-09): perf(clean): skip unreadable sandbox caches before listing them (@Yuxin-Qiao)
- **PR #2350** (2026-12-09): fix(status): reject a stray argument instead of dropping the flags after it (@Dev-next-gen)
- **PR #2349** (2026-12-08): fix(status): parse multi-battery Bluetooth levels without malformed prefixes (@taogezhizun)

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

## X. clean): remove dangling symlinks in safe_remove and Trash cleanup

**RULE**:
When implementing operations in `lib/clean/user.sh`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in tw93/Mole. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `7b0e91a1`: clean): remove dangling symlinks in safe_remove and Trash cleanup. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Shell data structures, boundary deserialization, API parsing, or resource lifecycles matching `lib/clean/user.sh`.

**VERIFIED IMPLEMENTATION PATTERN**:
```shell
// Verified production-grade fix pattern:
                [[ -e "$trash_item" || -L "$trash_item" ]] || continue
```

**NEGATIVE CONSTRAINT**:
```shell
// Induced defect failure mode:
                [[ -e "$trash_item" ]] || continue
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `7b0e91a1` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
